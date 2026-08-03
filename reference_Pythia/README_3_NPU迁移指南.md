# README 3 — 迁移为 NPU 仿真器 + RL 调度器的步骤指南

> 前置阅读：[README 1](./README_1_存储子系统架构.md)（架构与 CPU/GPU/NPU 对比）、[README 2](./README_2_代码详解.md)（代码对应关系）。本文档给出"从 Pythia 出发，改造成 NPU 仿真器"的具体、分步骤的迁移方案，并标注哪些代码可以整体复用、哪些必须重写。

---

## 0. 先明确一个判断：你要解决的是"哪一类"NPU 存储问题

按 README1 的结论，NPU 里访存模式**大部分是编译期可静态确定的**（GEMM/Conv 的 tiling 顺序），这部分根本不需要 RL——你需要的是一个**编译期 tiling 调度 + 运行时 DMA 时序仿真器**，这部分和 Pythia 的"预测"无关，但和 Pythia 的"存储层级建模"高度相关，可以大量复用其代码骨架。

RL 真正该出手的，是下面几类**运行时才能确定**的场景，建议你先选一个具体场景作为迁移的第一个里程碑，而不是想着"全量复刻 Pythia"：

| 场景 | 对应的 State/Action/Reward 直觉 | 和 Scooby 的相似度 |
|---|---|---|
| **KV-cache 分页预取/换出**（LLM 推理） | State≈(层号,序列位置,最近访问的 KV block 历史)；Action≈"预取未来第 k 个 KV block / 换出哪个 block"；Reward≈"是否赶在计算单元需要前到达" | 极高，几乎是 Scooby 的直接映射（page↔KV block，offset↔block 内 token 偏移） |
| **MoE 专家路由后的权重预取** | State≈(当前 token 的路由决策历史，专家使用频率)；Action≈"预取哪个专家的权重"；Reward≈"该专家权重是否被后续 token 用到" | 中高，"page"变成"专家 ID"，其余框架不变 |
| **稀疏 attention / 图神经网络的不规则 gather** | State≈(访问历史的稀疏 pattern 签名)；Action≈"预取哪些邻居/哪些 KV 块" | 中，需要重新设计签名（Scooby 的 delta 签名假设"规则跨步"，稀疏场景需要不同的签名函数） |
| **多路 DMA/多个 tensor 流对片上 SRAM 容量的动态分配** | State≈(各流的 SRAM 占用、HBM 带宽等级)；Action≈"给流 i 分配多少 buffer / 提前搬多远" | 中，reward 需要从"预取准确率"改成"计算单元利用率/吞吐" |

下文的步骤以 **KV-cache 预取**为主线举例（因为它和 Scooby 的对应关系最直接），但每一步都会指出其它场景怎么改。

---

## 1. 迁移路线图（建议的开发顺序）

```
Step 0  跑通原版 Pythia，理解 IPC / prefetch accuracy·coverage·timeliness 等指标含义
Step 1  从 Pythia 中"抽基础设施层"：MEMORY / PACKET / PACKET_QUEUE / MEMORY_CONTROLLER
Step 2  写 NPU 的"访存请求生成器"替代 ooo_cpu.cc（把算子 tiling 顺序转成访存请求流）
Step 3  重新设计存储层级拓扑：scratchpad(显式管理) + 可选 cache(不规则数据) + HBM 控制器
Step 4  把 Scooby + LearningEngine 原封不动接上，先跑一个 no-op 策略验证接口打通
Step 5  重新定义 State / Action / Reward（本文档第 3 节），只改 Scooby 层，不改 LearningEngine 层
Step 6  复用/微调 DRAM→HBM 时序模型，接入带宽反馈
Step 7  复刻 knobs/ini 超参数系统 + 统计输出，支持批量超参数扫描做消融实验
```

---

## 2. 逐组件的"保留 / 改造 / 重写"判断

```
┌─────────────────────────────┬───────────────────────────────────────────┬──────────┐
│ Pythia 组件                  │ 迁移到 NPU 仿真器后的对应物                   │ 处理方式  │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ MEMORY (抽象基类)             │ 保持不变：所有存储层级（scratchpad/HBM控制器）  │ 保留      │
│  add_rq/add_wq/add_pq/operate│ 仍然继承它，虚函数接口不用动                    │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ PACKET (cache line 请求)     │ 扩展为 "Tile 请求"：加 tensor_id/tile_shape/  │ 改造      │
│                              │ stride 等字段；或新增 DMA_DESCRIPTOR 类，     │           │
│                              │ PACKET 仅用于不规则(单元素)访问                │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ PACKET_QUEUE (WQ/RQ/PQ/MSHR) │ 队列骨架保留；MSHR 的"同地址缺失合并"逻辑     │ 部分保留  │
│                              │ 在 NPU 里意义变弱(重复搬同一 tile 少见)，     │           │
│                              │ 可简化为"tile 依赖等待"队列                    │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ CACHE (TLB/L1/L2/LLC 共用类)  │ 拆成两种：① SCRATCHPAD 类(显式alloc/free，   │ 重写      │
│                              │ 无替换策略，由调度器/编译器决定驻留)           │           │
│                              │ ② 可选 CACHE 类(给权重复用/embedding 用，     │ 保留      │
│                              │ 复用原 LRU 替换逻辑)                          │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ handle_read/handle_fill 等   │ SCRATCHPAD 版本换成"tile 到达/tile 释放"事件, │ 改造      │
│ 4 阶段流水线                  │ demand miss 变成"计算单元等 tile 未到 stall"  │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ prefetcher_operate 系列钩子   │ 钩子位置从"cache 命中/未命中时"变成          │ 改造      │
│ (耦合点①)                    │ "调度器决定下一个要搬的 tile/KV block 之前"   │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ register_fill (耦合点②)      │ 换成"tile DMA 搬运完成写入 scratchpad"事件；  │ 保留概念   │
│                              │ 仍用来判定 timely / untimely                  │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ MEMORY_CONTROLLER (DRAM)     │ HBM 控制器：channel/bank/row 时序模型基本可用, │ 保留大部分 │
│ schedule/process              │ 需调整 burst 粒度(tile级而非 line级)、        │           │
│                              │ 多 DMA 引擎并发仲裁                            │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ 带宽/命中率统计→bw_level        │ 概念直接保留：HBM 带宽利用率反馈给 RL 状态       │ 保留      │
│ (耦合点③)                    │ 变成"计算单元利用率/SRAM 占用率"等新增反馈信号  │ +扩展     │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ Prefetcher 接口                │ 换名为 TileScheduler/PrefetchPolicy 接口，   │ 保留结构   │
│ (invoke_prefetcher/dump_stats)│ 方法签名按你的 Action 定义改，其余不变          │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ Scooby (state/预测/reward/train)│ 整体保留 SARSA + tracker 延迟训练的骨架，   │ 改造      │
│                              │ 重写 State 字段、Actions[]数组、reward 分类    │ (第3节)   │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ LearningEngineBasic/Featurewise│ 完全通用，不涉及任何存储/CPU概念，            │ 直接复用   │
│ + FeatureKnowledge (Q-learning)│ 只要 State::value()/get_hash() 改好就能跑    │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ ooo_cpu.cc (乱序核心驱动访存)   │ 换成"算子调度器"：按 tiling 顺序/依赖图        │ 重写      │
│                              │ 产生 tile 请求流(通常远比乱序流水线简单)        │           │
├─────────────────────────────┼───────────────────────────────────────────┼──────────┤
│ knobs.h/ini.cc + config/*.ini │ 参数系统与硬件无关，整体照搬，改参数名即可      │ 直接复用   │
└─────────────────────────────┴───────────────────────────────────────────┴──────────┘
```

---

## 3. State / Action / Reward 的重新设计（以 KV-cache 预取为例）

对照 README2 第5节 Scooby 的定义，逐字段替换：

| Scooby 字段 (`scooby_helper.h::State`) | NPU/KV-cache 版本建议 |
|---|---|
| `pc`（触发访问的指令地址） | `layer_id` 或 `attention_head_id`（触发访问的"逻辑位置"） |
| `page`（4KB 虚拟页） | `sequence_id` 或 `kv_block_id` 所在的更大分组（比如每 N 个 block 一组） |
| `offset`（页内 64B block 偏移，0~63） | `block_index_in_group`（组内第几个 KV block） |
| `delta`（上一次预测的 offset 增量） | `block_stride`（最近访问的 KV block 间隔，衡量是否连续访问） |
| `local_pc_sig/local_delta_sig`（页内历史签名） | `recent_access_pattern_sig`（这个序列最近 N 次 KV block 访问历史的签名，复用 `Scooby_STEntry` 的签名生成逻辑即可） |
| `bw_level`（DRAM 带宽等级） | `hbm_bw_level`（HBM 带宽等级，逻辑完全不变） |
| `acc_level`（cache 预取准确率等级） | `sram_hit_level` 或 `prefetch_accuracy_level`（预取准确率反馈，逻辑不变） |

`Actions[]` 数组（`config/pythia.ini` 里 `scooby_actions`）：Scooby 用的是"offset 增量"，KV-cache 版本建议直接用"未来第 k 个 block"的 k 值集合，例如 `{1,2,3,4,-1,0}`（`0`=不预取，`-1`=可以表示"换出最久未用的 block"这类特殊动作，如果你想让同一个动作空间同时管"预取"和"换出"）。

Reward 分类完全可以照抄 Scooby 的 5 类（`correct_timely/correct_untimely/incorrect/none/out_of_bounds`），语义分别对应：
- `correct_timely`：预取的 KV block 在计算单元真正需要它之前就已经搬到 SRAM
- `correct_untimely`：确实用到了，但来晚了（计算单元发生了 stall 等待）
- `incorrect`：预取的 block 从未被用到，白白占用了 SRAM/带宽
- `none`：本该预取却没有预取到（如果你把"是否预取"也纳入统计）
- `out_of_bounds`：预测的 block 越界（比如超过了当前序列长度）

训练时机（`train()`/`Scooby_PTEntry` 淘汰驱动 SARSA）**完全不用改**——只要你依然维护一个"预取跟踪表"（谁被预取了、有没有被用到、什么时候被淘汰），Scooby 的延迟训练逻辑就能直接套用。

---

## 4. 关于"要不要保留乱序流水线相关的类"

`inc/ooo_cpu.h`、`CORE_BUFFER`(ROB)、`LOAD_STORE_QUEUE`——这些都是为了精确建模 x86 乱序执行而存在的，NPU 仿真器**几乎不需要**（除非你还想建模标量控制核心/DSP 的乱序前端）。建议：

- 如果你的 NPU 仿真器只关心"张量引擎+存储子系统"的行为，可以完全跳过这些类，直接写一个更简单的"tile 请求发生器"（可以是从算子的循环嵌套/tiling 方案静态展开，也可以是逐 cycle 模拟一个简单的状态机）
- 如果你的 NPU 还有一个通用标量核心负责控制流/地址生成（很多 DSA 都有），可以参考 `ooo_cpu.h` 的接口风格（它如何持有自己的 L1I/L1D/L2C 并把请求送进 `add_rq`），但内部实现建议大幅简化

---

## 5. 一个容易被低估的坑：粒度不匹配

Pythia 里"一个 `PACKET` = 一条 64B cache line"这个假设贯穿了几乎所有代码（`BLOCK_SIZE`、地址位切分、MSHR 合并逻辑等）。NPU 的 tile 通常远大于 64B（KB 级甚至更大），如果你直接沿用 64B 粒度会导致：

- 请求数量爆炸（一个 tile 拆成几十上百个 `PACKET`），仿真变慢且状态设计被迫退化回"逐 cache line"视角，失去了"tile 是一个整体决策单位"的语义
- DRAM 行缓冲命中率的计算方式需要相应调整（tile 内部通常是连续地址，行命中率会天然很高，不能直接套用 Pythia 论文里针对不规则 CPU workload 调出来的参数）

**建议做法**：在 `PACKET`/`DMA_DESCRIPTOR` 层面就用 tile 做基本单位（一个描述符描述一整块搬运的 shape+stride+起始地址），只有在需要精确算 HBM 时序时，才在 `MEMORY_CONTROLLER::schedule/process` 内部把一个 tile 描述符拆解成若干次 burst 访问——也就是说，**"RL 决策的粒度"和"HBM 时序仿真的粒度"可以是两层不同的抽象**，不需要像 Pythia 一样合二为一。

---

## 6. 复用清单一览（帮你快速定位可以直接拷贝的文件）

| 直接复用（改动极小） | 需要重写 |
|---|---|
| `inc/learning_engine_base.h/.cc` | `inc/cache.h/.cc`（换成 SCRATCHPAD/CACHE 两个类） |
| `inc/learning_engine_basic.h/.cc` | `inc/scooby_helper.h`（State/STEntry 字段） |
| `inc/learning_engine_featurewise.h/.cc` | `prefetcher/scooby.cc`（predict/reward 里的地址计算逻辑） |
| `inc/feature_knowledge.h/.cc`（FeatureType 列表可增删） | `src/main.cc`（拓扑装配、完全按你的 NPU 层级重写） |
| `inc/prefetcher.h`（接口极简，直接用) | `inc/ooo_cpu.h/.cc`（换成 tile 请求生成器） |
| `inc/knobs.h/.cc` + `inc/ini.h/.cc` + `config/*.ini` 的机制 | `inc/block.h` 里的 `PACKET`（扩展/新增 DMA 描述符字段） |
| `inc/memory_class.h`（`MEMORY` 基类） | |
| `inc/dram_controller.h/.cc` 的行为为主体框架 | |

---

继续阅读 [README 4 — 目录结构](./README_4_目录结构.md)，了解整个仓库的文件是怎么组织、怎么编译出可执行文件的。
