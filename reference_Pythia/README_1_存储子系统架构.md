# README 1 — Pythia 存储子系统架构与 CPU / GPU / NPU 对比

> 本系列共 4 份 README，建议按顺序阅读，也可以互相跳转对照：
> - **README 1（本文档）**：存储子系统整体架构长什么样，以及和 GPU / NPU 的架构差异
> - [README 2](./README_2_代码详解.md)：本文档提到的每一个架构组件，对应到 Pythia 里的哪个类 / 哪个文件 / 哪一行代码
> - [README 3](./README_3_NPU迁移指南.md)：把这套架构迁移成你自己的 NPU 仿真器时，逐步该怎么改
> - [README 4](./README_4_目录结构.md)：整个仓库的目录和文件一览表

---

## 1. Pythia 是什么："CPU 存储子系统 + 强化学习预取器" 的仿真器

Pythia 建立在 **ChampSim**（trace-driven、cycle-level 的 x86 乱序 CPU 模拟器）之上。它本身不建模计算（没有真实的指令译码执行单元，只重放 trace 里记录好的指令流），**核心工作全部在"存储子系统"上**：

- 一整套 cache 层级（TLB → L1 → L2 → LLC）
- 一个简化但足够真实的 DRAM 控制器（channel/rank/bank/row buffer 时序模型）
- 挂在各级 cache 上的**预取器（prefetcher）插件框架**，其中最重要的插件就是用强化学习实现的 **Scooby**（论文里叫 Pythia）

所以你可以把 Pythia 理解成两层：

1. **地基层**：一个可扩展的、面向对象的存储层级模拟器（本 README 的主角）
2. **智能层**：跑在地基层之上、观察访存状态、决定"要不要 / 该不该预取哪一行数据"的 RL 智能体

你做 NPU 仿真器 + RL 调度器，本质上是在复刻这两层，只是把"地基层"换成 NPU 的存储层级（scratchpad / HBM / tile 搬运），"智能层"的框架可以大量复用。

---

## 2. 存储层级总览图

```
┌──────────────────────────────── Core 0 ───────────────────────────────┐
│                                                                        │
│   ITLB(16set/8way) ──┐                                                │
│                       ├─► STLB(128set/12way) ──► Page Table Walk       │
│   DTLB(16set/4way) ──┘                                                │
│                                                                        │
│   L1I(64set/8way,64KB) ─┐                                             │
│                          ├─► L2C(512set/8way,2MB, 私有)                │
│   L1D(64set/8way,64KB) ─┘         │  ▲                                │
│        ▲   PQ 挂 prefetcher       │  │ PQ 挂 prefetcher(可放 Scooby)   │
└────────┼───────────────────────────┼──┼───────────────────────────────┘
         │ (乱序核心 load/store)      │  │
         │                            ▼  │
         │                    ┌──────────────────┐
         │                    │   LLC (共享，     │  ← PQ 挂 prefetcher(常见放 Scooby)
         │                    │ NUM_CPUS*2048set  │
         │                    │ 16way)             │
         │                    └─────────┬──────────┘
         │                              │
         │                              ▼
         │                 ┌────────────────────────────┐
         │                 │  MEMORY_CONTROLLER (DRAM)   │
         │                 │  channel→rank→bank→row      │
         │                 │  row-buffer 命中/未命中时序  │
         │                 │  read/write 模式切换         │
         │                 │  带宽统计 → bw_level 反馈给RL│
         │                 └────────────────────────────┘
```

关键设计点（细节代码位置见 README 2）：

- **每一级都是同一个抽象基类 `MEMORY` 的子类**：`CACHE`（TLB/L1I/L1D/L2C/LLC 共用同一个类，只是构造参数不同）和 `MEMORY_CONTROLLER`（DRAM）。这意味着"添加一级新的存储"在这个框架里非常轻量——这也是你迁移到 NPU 时最值得保留的设计。
- **统一的请求队列模型**：`WQ`(写队列)/`RQ`(读队列)/`PQ`(预取队列)/`MSHR`(未完成缺失缓冲)，四个队列都是 `PACKET_QUEUE`，携带的请求单位都是 `PACKET`（一条 cache line 粒度的访存请求）。
- **预取器是"旁路观察者"**：每次 cache 处理 demand 访问时，会顺手调用 `xxx_prefetcher_operate()`，把地址/PC/命中状态告诉挂载在这一级的预取器列表（`vector<Prefetcher*>`），预取器可以据此往 `PQ` 里塞新的预取请求，但**不改变 demand 访问本身的路径**。这是一个很干净的"observe-then-inject"模式。
- **DRAM 是唯一"物理时序"很重的模块**：row buffer 命中（同一 row 打开着，只需要 `tCAS`）vs 未命中（需要 `tRP+tRCD+tCAS` 重新开行），以及读写模式切换的 turn-around time，这些都会被换算成一个 `bw_level`（0~3 挡位）持续反馈给 Scooby 作为强化学习的状态特征之一（高带宽压力时，Pythia 会主动收敛预取激进度）。

---

## 3. RL 智能层是怎么"挂"在存储子系统上的

Pythia（代码里类名叫 `Scooby`）实现了 `Prefetcher` 接口，可以像 stride/SMS/SPP/Bingo 等传统预取器一样，被 `l2c_prefetcher_initialize()` 按配置文件实例化并塞进某一级 cache 的 `prefetchers` 向量里（默认放在 L2C，`config/pythia.ini` 里对应 `l2c_prefetcher_types = scooby`）。

它每次被调用 `invoke_prefetcher(pc, address, cache_hit, type, pref_addr)` 时做的事情，可以概括成强化学习里经典的 **感知(State) → 决策(Action) → 反馈(Reward) → 学习(Learn)** 闭环：

| RL 概念 | Pythia 里的实现 |
|---|---|
| **State（状态）** | 当前 demand 访问的 PC、page、offset、上一次的 delta，以及基于"最近若干次 PC/offset/delta"算出来的签名（signature），再加上系统级信号：DRAM 带宽等级 `bw_level`、IPC、cache 预取准确率等级 `acc_level` |
| **Action（动作）** | 一个固定的、可配置的**offset 增量集合**：`{1,3,4,5,10,11,12,22,23,30,32,-1,-3,-6,0}`（`0` 表示"不预取"），预测出的地址 = 当前 page 内 offset + 该增量 |
| **Reward（奖励）** | 按照"这次预取后来的 demand 访问是否命中了它、命中时是否已经填充完成"分成 5 类：完全正确且及时 / 正确但太晚 / 完全错误 / 从没被用到 / 越界，且在高带宽场景下奖励值会被单独调制（惩罚更狠，鼓励更保守） |
| **Learn（学习）** | 使用 **SARSA** 更新规则：`Q(s,a) += α (r + γ·Q(s', a') − Q(s,a))`，既支持传统的**表格型 Q-table**（`LearningEngineBasic`），也支持更适合高维/连续状态的**瓦片编码（tile coding / CMAC）featurewise Q 近似**（`LearningEngineFeaturewise` + `FeatureKnowledge`），后者会对多个特征维度分别学习再加权融合，这是 Pythia 论文里"可插拔多特征学习引擎"的核心创新点 |

这个"感知-决策-反馈-学习"闭环和存储子系统的耦合点只有 3 个：

1. cache 处理 demand 读命中/未命中时调用一次 `invoke_prefetcher`（感知+决策入口）
2. cache 真正把预取回来的数据 **filled 进阵列**时调用 `register_fill`（决定 reward 是否"及时"的关键时间点）
3. DRAM 控制器每个 epoch 算出的带宽等级、cache 命中率统计，通过 `broadcast_bw` / `broadcast_acc` 广播进来作为状态特征

**这 3 个耦合点，就是你在 NPU 仿真器里需要重新定义"在哪里插入 RL 观察点"的地方**，详见 README 3。

---

## 4. CPU / GPU / NPU 存储架构对比

这是理解"为什么 NPU 移植不是简单地把 cache 参数改一改"的核心。

| 维度 | CPU（Pythia 建模的对象） | GPU | NPU / DSA（你要做的） |
|---|---|---|---|
| **访存发起者** | 乱序执行核心，指令级别、地址在运行时才动态算出，充满不确定性（分支、依赖链） | 成千上万线程（warp/wavefront）并发发起，靠**海量线程切换**掩盖延迟，而不是靠预测 | 数据流/张量运算引擎（脉动阵列、向量引擎），访问顺序**在编译期基本可静态确定**（GEMM/Conv 的循环 tiling 顺序），运行时不确定性主要来自动态 shape、稀疏、控制流（MoE 路由、attention mask） |
| **片上存储的角色** | **隐式管理的 cache**：硬件自动决定放哪、换出谁（LRU/替换策略），程序员/编译器不直接可见 | 也有 cache（L1/L2/纹理缓存），但更依赖**显式管理的 shared memory / register file** 做 tiling 复用 | 以**显式管理的 scratchpad（SRAM/global buffer）**为主，tile 何时搬入搬出由编译器/运行时静态或半静态调度（双缓冲 double buffering），cache 通常只用于不规则数据（权重复用、embedding、KV-cache） |
| **"预取"的含义** | 硬件预取器**猜测**未来会访问什么地址，赌错了有代价（浪费带宽/挤出有用数据）——这正是 Pythia 要解决的问题 | 更依赖**并行度**掩盖延迟；预取存在但重要性低于 CPU | 大部分常规算子（dense GEMM/Conv）**不需要"猜"**——访问模式编译期已知，直接生成 DMA 描述符即可，不确定性只出现在动态场景（见下方"RL 在 NPU 里用在哪"） |
| **请求粒度** | Cache line（本仓库里是 64B），一个 `PACKET` 对应一行 | Cache line + warp 级合并访存（memory coalescing） | 通常是**张量 tile / burst**（例如 128B~KB 级的一块连续或跨步数据），一次 DMA 搬运可能对应成百上千个 cache line |
| **一致性/并发** | 单核视角相对简单，Pythia 目前主要建模单核（`NUM_CPUS=1`）+ 共享 LLC | 大规模 SIMT 并发、bank conflict 是核心矛盾 | 多个计算单元/多个 DMA 引擎并发抢占片上 SRAM 容量和片外 HBM 带宽，**资源分配问题**比"猜地址"更突出 |
| **DRAM/HBM 时序模型** | Pythia：channel/rank/bank/row，行缓冲命中(`tCAS`)/未命中(`tRP+tRCD+tCAS`) | 类似，但通道数、突发长度、带宽量级都大得多（GDDR/HBM） | 同样是 channel/bank/row 模型，但**带宽通常是瓶颈**（roofline 模型里的"memory-bound"区），所以"什么时候该预取、该预取多少"往往要跟"计算单元是否算得过来"联合决策 |
| **强化学习的用武之地** | 预测下一个 demand 地址（本仓库的 Scooby） | 较少见，学术界有一些用于线程调度/warp 调度的 RL 尝试 | 更适合用在：①动态/稀疏访问模式预测（MoE 专家选择、attention 稀疏 pattern、embedding lookup）；②片上 SRAM 容量在多个 tensor/多个 stream 间的动态分配；③KV-cache 分页换入换出策略——这几类问题的"状态-动作-奖励"结构和 Pythia 高度相似，可以直接复用其 RL 框架（见 README 3） |

一句话总结：**CPU 的存储子系统天生就是"猜"的战场（cache 替换、预取都是猜），GPU 靠"并行度暴力掩盖"绕开了猜的问题，而 NPU 的常规算子因为访存模式可静态推导，大部分时候根本不需要猜——RL 真正有用武之地的，是 NPU 里那些"静态调度失效"的动态场景。** 这决定了你迁移时不能照抄 Pythia 的 state/action/reward 定义，而要先想清楚"我的 NPU 仿真器里，究竟哪个决策点是不确定的、值得用 RL 学习的"。

---

继续阅读 [README 2 — 代码详解](./README_2_代码详解.md)，看看上面这张架构图里的每一格对应到具体哪份代码。
