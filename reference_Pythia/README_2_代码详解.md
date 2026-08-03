# README 2 — 存储架构对应的代码详解

> 承接 [README 1](./README_1_存储子系统架构.md) 的架构图。本文档逐层把架构图里的每个方块对应到 `inc/*.h` + `src/*.cc`（部分预取器实现在 `prefetcher/*.cc`）里的具体类、函数、字段。
> 阅读完本文档，你应该能在 Pythia 源码里"按图索骥"，也为 [README 3](./README_3_NPU迁移指南.md) 里"哪些代码可以直接复用、哪些必须重写"打基础。

所有路径均相对仓库根目录 `Pythia/`（即你磁盘上 `...\Pythia\Pythia\` 这一层）。

---

## 1. 全局参数与基础数据类型

### `inc/champsim.h`
仿真器的"全局宏定义表"，是理解一切尺寸的起点：

- CPU/页面参数：`NUM_CPUS`(=1)、`CPU_FREQ`(4000MHz)、`PAGE_SIZE`(4096)
- Cache 参数：`BLOCK_SIZE`(=64B，也就是"一个 PACKET 对应的粒度")、`MAX_READ_PER_CYCLE`、`MAX_FILL_PER_CYCLE`
- DRAM 组织参数：`DRAM_CHANNELS`/`DRAM_RANKS`/`DRAM_BANKS`/`DRAM_ROWS`/`DRAM_COLUMNS`，以及由此算出的 `DRAM_SIZE`
- `FILL_L1/FILL_L2/FILL_LLC/FILL_DRC/FILL_DRAM`：用位掩码标记一个请求最终要打到哪一级（对应 README1 图里箭头的终点）

### `inc/block.h`
存储子系统里流动的"数据结构"：

| 类 | 作用 |
|---|---|
| `BLOCK` | 一条 cache line 的状态：`valid/dirty/prefetch/used`、`lru`（替换状态）、`tag/data/address` |
| `PACKET` | **一次访存请求**，在各级之间传递的最小单元。含 `type`(LOAD/RFO/PREFETCH/WRITEBACK，见 `memory_class.h`)、`address/full_addr`、`fill_level`、`event_cycle`（何时该被处理）、`pf_metadata`（预取器可以夹带的自定义信息） |
| `PACKET_QUEUE` | `WQ/RQ/PQ/MSHR` 的通用实现：定长环形队列 + `head/tail/occupancy` + `check_queue/add_queue/remove_queue` |
| `CORE_BUFFER` | 乱序核心的 ROB（重排序缓冲），NPU 迁移时大概率不需要 |
| `LSQ_ENTRY`/`LOAD_STORE_QUEUE` | Load/Store Queue，同上，NPU 侧一般也用不到 |

### `inc/memory_class.h`
```cpp
class MEMORY {
  public:
    MEMORY *upper_level_icache[NUM_CPUS], *upper_level_dcache[NUM_CPUS], *lower_level, *extra_interface;
    PACKET_QUEUE WQ, RQ, PQ, MSHR;
    virtual int  add_rq(PACKET*) = 0;
    virtual int  add_wq(PACKET*) = 0;
    virtual int  add_pq(PACKET*) = 0;
    virtual void return_data(PACKET*) = 0;
    virtual void operate() = 0;
    ...
};
```
**这是整个存储层级唯一的抽象基类**——`CACHE` 和 `MEMORY_CONTROLLER` 都继承它。`lower_level`/`upper_level_*` 指针就是 README1 图里那些箭头的字面实现：每一级只需要知道"我的上一级是谁、下一级是谁"，通过虚函数 `add_rq/add_wq/add_pq` 互相投递请求，`operate()` 是每级"每周期推进一步"的入口。

`BANK_REQUEST` 类同样定义在这里，是 DRAM 里每个 bank 的状态机（见第 3 节）。

---

## 2. Cache 层级：`inc/cache.h` + `src/cache.cc`

### 一个类打天下
`ITLB/DTLB/STLB/L1I/L1D/L2C/LLC` **全部是同一个 `CACHE` 类**的实例，区别只在构造函数传入的参数不同（组大小/路数/队列大小），例如：
```cpp
// inc/uncore.h
CACHE LLC{"LLC", LLC_SET, LLC_WAY, LLC_SET*LLC_WAY, LLC_WQ_SIZE, LLC_RQ_SIZE, LLC_PQ_SIZE, LLC_MSHR_SIZE};
```
所有尺寸宏（`L1D_SET/L1D_WAY/...`）都定义在 `inc/cache.h` 顶部。这是 README1 里"添加一级新存储很轻量"这句话的代码证据——**你在 NPU 里增加/删减 scratchpad 层级，同样应该只是改构造参数，而不是新写一个类**。

### 流水线四阶段
`CACHE::operate()`（`src/cache.cc`）每周期依次调用：
1. `handle_fill()`（约 L84 起）——处理 MSHR 里已经从下一级拿到数据、要写回本级 array 的请求
2. `handle_writeback()` ——处理 WQ
3. `handle_read()`（约 L562 起）——处理 RQ：命中就直接返回数据+更新替换状态+**顺便驱动预取器**；未命中就查/建 MSHR，转发给 `lower_level`
4. `handle_prefetch()` ——处理 PQ（预取请求，优先级低于 demand）

`handle_read()` 里最关键的两行（约 L613-624）：
```cpp
if (RQ.entry[index].type == LOAD) {
    if (cache_type == IS_L1D) l1d_prefetcher_operate(...);
    else if (cache_type == IS_L2C) l2c_prefetcher_operate(...);
    else if (cache_type == IS_LLC) llc_prefetcher_operate(...);
}
```
**这就是 README1 说的"耦合点 1"**：每次 demand load 命中，都会调用挂在这一级的预取器。

### 预取器是"可插拔"的，通过一份份小 `.cc` 文件切换实现
`cache.h` 里声明了 `l1d_prefetcher_operate/l2c_prefetcher_operate/llc_prefetcher_operate` 等一整套函数，但**函数体不在 `cache.cc` 里**，而是在 `prefetcher/` 目录下几份**互斥的**小文件里，编译时只选一份链接：

- `prefetcher/no.l1d_pref`、`prefetcher/no.l2c_pref`：空实现（不装任何预取器）
- `prefetcher/multi.l1d_pref`、`prefetcher/multi.l2c_pref`：真正的"分发器"实现，读取 `knob::l1d_prefetcher_types`/`knob::l2c_prefetcher_types`（来自 config 文件），`new` 出对应的 `Prefetcher` 子类塞进 `l1d_prefetchers`/`prefetchers` 向量，然后在 `xxx_prefetcher_operate()` 里遍历调用每个插件的 `invoke_prefetcher(...)`

例如 `prefetcher/multi.l2c_pref` 里会认识字符串 `"scooby"`，对应 `new Scooby("scooby")`。**这是你 NPU 迁移时最值得复用的"插件注册表"模式**——见 README3。

### `inc/prefetcher.h`：所有预取器的公共接口
```cpp
class Prefetcher {
  public:
    virtual void invoke_prefetcher(uint64_t pc, uint64_t address, uint8_t cache_hit, uint8_t type, vector<uint64_t>& pref_addr) = 0;
    virtual void dump_stats() = 0;
    virtual void print_config() = 0;
};
```
只有 3 个纯虚函数，极简。Stride/SMS/Bingo/SPP/DSPatch/MLOP/IPCP 等传统预取器，以及本文重点的 **Scooby**，都实现这同一个接口——从存储子系统的视角看，RL 预取器和最简单的 next-line 预取器毫无区别。

### 预取数据"真正到达"时的回调（耦合点 2）
`CACHE::prefetcher_cache_fill()`/`register_fill` 系列函数，在预取数据真正写入 cache array 时被调用，`Scooby::register_fill(address)`（`inc/scooby.h` L183）就是靠这个回调，把 `Scooby_PTEntry::is_filled` 标记为 `true`，从而在之后算 reward 时区分"及时(correct_timely)"还是"命中了但太晚才到(correct_untimely)"——这是 Pythia reward 设计里最精妙的一点，也是纯队列时序的产物，NPU 迁移时必须找到等价的"数据到达 buffer"事件。

---

## 3. DRAM 控制器：`inc/dram_controller.h` + `src/dram_controller.cc`

`MEMORY_CONTROLLER : public MEMORY`，核心状态：

```cpp
DRAM_ARRAY dram_array[DRAM_CHANNELS][DRAM_RANKS][DRAM_BANKS];
BANK_REQUEST bank_request[DRAM_CHANNELS][DRAM_RANKS][DRAM_BANKS];
PACKET_QUEUE WQ[DRAM_CHANNELS], RQ[DRAM_CHANNELS];
```

三个关键函数：

- **`dram_get_channel/rank/bank/row/column(address)`**：把物理地址按位切片映射到 channel/rank/bank/row/column（地址映射策略），对应 README1 里 "channel→rank→bank→row" 那一串箭头
- **`schedule(PACKET_QUEUE*)`**（约 L140）：调度器，两阶段选择——第一遍优先找"同一个 bank 里 row 已经打开（row buffer hit）"的最老请求（延迟只需 `tCAS`），找不到才退化为任意 bank 空闲的最老请求（延迟 `tRP+tRCD+tCAS`，即先关行再开新行）。这段代码就是 README1 表格里"行缓冲命中/未命中时序"的字面实现
- **`process(PACKET_QUEUE*)`**（约 L291）：请求真正完成时的收尾（返回数据给上一级、维护统计）
- **`operate()`**（约 L86）：处理读写模式切换（写队列堆积到高水位就切到写模式，处理完切回读模式，中间加 `DRAM_DBUS_TURN_AROUND_TIME` 总线换向开销）

带宽统计（`main.cc` 里 `uncore.DRAM.bw` 的计算逻辑，约 L964-978）：每个 epoch 统计 RQ 入队数量相对于总线最大处理能力（`DRAM_DBUS_MAX_CAS`）的比例，分成 4 档 `bw_level`，再通过 `uncore.LLC.broadcast_bw(uncore.DRAM.bw)` 一路广播到每一级 cache 挂的预取器——**这是 README1 说的"耦合点 3"**，`Scooby::update_bw()` 接住这个广播，写入 `state->bw_level`，直接影响 reward 计算（`compute_reward` 里 `high_bw` 分支）。

---

## 4. 拓扑装配：`inc/uncore.h` + `inc/ooo_cpu.h` + `src/main.cc`

- `inc/uncore.h`：全局单例 `UNCORE uncore`，持有共享的 `LLC` 和 `DRAM`（因为 `NUM_CPUS` 个核心共享同一个 LLC/DRAM）
- `inc/ooo_cpu.h`：每个 `OOO_CPU` 对象私有持有 `ITLB/DTLB/STLB/L1I/L1D/L2C`（每核心一份）
- `src/main.cc`（约 L741-793）：**手工把上面这些对象的 `lower_level`/`upper_level_*` 指针连起来**，例如：
  ```cpp
  ooo_cpu[i].L1I.lower_level = &ooo_cpu[i].L2C;
  ooo_cpu[i].L1D.lower_level = &ooo_cpu[i].L2C;
  ooo_cpu[i].L2C.lower_level = &uncore.LLC;
  uncore.LLC.upper_level_dcache[i] = &ooo_cpu[i].L2C;
  uncore.LLC.lower_level = &uncore.DRAM;
  ```
  这就是 README1 那张图的"接线图"来源——**整个存储层级的拓扑不是配置文件描述的，而是 `main.cc` 里一段命令式代码手工 `new` 出来再连指针**。你做 NPU 仿真器时，这一段"装配代码"完全需要重写（拓扑不同），但 `MEMORY` 基类提供的"指针+虚函数"连接方式值得保留。

---

## 5. RL 预取器本体：Scooby

### 状态与轨迹记录：`inc/scooby_helper.h`

| 类 | 作用 |
|---|---|
| `State` | RL 的状态向量：`pc/address/page/offset/delta`、局部签名 `local_delta_sig/local_delta_sig2/local_pc_sig/local_offset_sig`，全局信号 `bw_level/is_high_bw/acc_level`。`value()` 把这些打包成一个整数索引（给 tabular Q-table 用），`get_hash()` 提供可配置的哈希方式 |
| `Scooby_STEntry` | **per-page 的"签名表"条目**：记录这一页最近若干次访问的 pc/offset/delta 队列，`bmp_real/bmp_pred` 用位图记录页内 64 个 block 里哪些被真实访问/预测访问过，`get_delta_sig()/get_pc_sig()/get_offset_sig()` 从这些历史算出局部签名，供 `State` 使用 |
| `Scooby_PTEntry` | **预取跟踪表（prefetch tracker）条目**：一次预取发出后创建，记录 `(address, state, action_index)`，`is_filled`/`pf_cache_hit`/`reward`/`reward_type`/`has_reward` 这些字段就是"这条预取最终算不算数"的全部依据 |

### 主逻辑：`inc/scooby.h` + `prefetcher/scooby.cc`

`Scooby::invoke_prefetcher()`（`scooby.cc` L298）是每次入口，顺序做 5 件事：

```cpp
reward(address);                                  // ①对之前发出的预取，看demand是否命中它，结算reward
recorder->record_access(...);                     // ②纯统计，不影响预取逻辑
update_global_state(...);                         // ③(留空未实现)
Scooby_STEntry *stentry = update_local_state(...); // ④更新/创建这一页的签名表条目
State *state = new State(); state->pc=...; ...    // ⑤组装当前State
predict(address, page, offset, state, pref_addr); // ⑥调用RL引擎选动作、生成预取地址
```

`predict()`（L386）：调用 `brain_featurewise->chooseAction(...)` 或 `brain->chooseAction(...)` 得到 `action_index`，查 `Actions[]` 表得到实际 offset 增量，越界/重复命中 tracker 都有专门分支（并且都会走 `assign_reward` 给一个惩罚，鼓励智能体少犯这类错误）。

`reward(uint64_t address)`（L619）：demand 访问到来时，去 `prefetch_tracker` 里找有没有一个待定的预取条目命中了这个地址，命中且 `is_filled==true` → `correct_timely`；命中但还没填完 → `correct_untimely`。

`reward(Scooby_PTEntry*)`（L667，"eviction 版本"）+ `train()`（L757）：当一个 `Scooby_PTEntry` 从 tracker 里被淘汰、却始终没等到 demand 命中时，说明这条预测大概率是错的（`incorrect`）或者本来就没预取（`none`），在淘汰时补一个 reward，然后立刻拿"上一条被淘汰的 (S,A,R)"和"这一条刚被淘汰的 (S',A')"去调用 `learn()`——**这是经典的 SARSA 异步、延迟训练模式**：训练不是逐步在线做的，而是靠 tracker 淘汰节奏驱动的。

`compute_reward()`（L717）：一张纯查表函数，5 种 `RewardType` 分别对应 `config/pythia.ini` 里的 `scooby_reward_correct_timely=20` 等超参数，且高带宽下（`is_high_bw()`）会切到 `scooby_reward_hbw_*` 这组更激进的惩罚系数。

### 学习引擎（可插拔，两选一）

**`inc/learning_engine_base.h`**：抽象基类，定义 `chooseAction/learn` 的通用参数（`alpha/gamma/epsilon/actions/states/policy/type`），当前只实现了 `EGreedy` 策略 + `SARSA` 更新类型。

**`inc/learning_engine_basic.h` + `src/learning_engine_basic.cc`**：**表格型 Q-learning**。
- `qtable[state][action]` 是一个二维 `float**` 数组，大小由 `scooby_state_num_bits` 决定的状态空间（`m_states = 2^num_bits`）
- `chooseAction()`：epsilon-greedy，`m_action_counter < m_early_exploration_window` 时强制探索（冷启动阶段多探索）
- `learn()`：标准 SARSA 更新 `Qsa1 += alpha*(reward + gamma*Qsa2 - Qsa1)`

**`inc/learning_engine_featurewise.h` + `src/learning_engine_featurewise.cc` + `inc/feature_knowledge.h` + `src/feature_knowledge.cc`**：**瓦片编码（tile coding / CMAC）多特征 Q 近似**，这是 Pythia 论文的核心创新：
- 预先定义 20 种 `FeatureType`（`F_PC`、`F_Offset`、`F_PC_Path`、`F_PC_Delta`……见 `feature_knowledge.h` L8-32），每种代表一种"看状态的角度"
- 每个启用的 `FeatureType` 对应一个独立的 `FeatureKnowledge` 对象，内部是 `m_num_tilings` 组瓦片，每组瓦片是一张小 Q 表（`m_qtable[tiling][tile][action]`），通过 hash 把 State 映射到某个 tile（`get_tile_index`），这样即使状态空间理论上很大，也能用有限内存做泛化
- `LearningEngineFeaturewise::chooseAction()` 会把所有启用特征各自查出来的 Q 值加权（`m_weight`）求平均/池化（`le_featurewise_pooling_type`），得到最终决策，还统计"多少特征意见一致（consensus）"，用于动态调节每个特征的权重（`adjust_feature_weights`）——即"如果某个特征长期和大多数特征意见相左，就降低它的权重"

`config/pythia.ini` 里 `scooby_enable_featurewise_engine=true` 时默认走这条路径，且 `le_featurewise_active_features = 0,10` 表示只启用了 `F_PC` 和 `F_PC_Offset_Delta` 两种特征（可自行增删）。

---

## 6. 超参数系统：`inc/knobs.h`/`src/knobs.cc` + `inc/ini.h`/`src/ini.cc` + `config/*.ini`

- `src/ini.cc` 是第三方 [inih](https://github.com/benhoyt/inih) 库，负责纯粹的 ini 文件文本解析（section/name/value 三元组）
- `src/knobs.cc` 定义了一个巨大的 `namespace knob { ... }`，几乎每一个可调参数都是这里的一个全局变量（如 `scooby_alpha`、`le_featurewise_num_tilings`），`parse_knobs()` 回调函数用一长串 `MATCH(section,name)` 把 ini 文件里的键值对填进对应变量
- `config/pythia.ini` 就是 Scooby + 两种学习引擎的全部超参数（学习率 `scooby_alpha`、折扣因子 `scooby_gamma`、探索率 `scooby_epsilon`、动作集合 `scooby_actions`、5 类 reward 数值、瓦片编码参数等），运行时通过命令行 `--config` 指定加载

**这一套"knob 命名空间 + ini 解析"的参数系统是通用基础设施，和存储架构无关，NPU 迁移时可以整体照搬**，只需要往 `knobs.cc` 里加你自己的参数名。

---

继续阅读 [README 3 — NPU 迁移指南](./README_3_NPU迁移指南.md)，看看上面这些类具体应该保留、改造还是重写。
