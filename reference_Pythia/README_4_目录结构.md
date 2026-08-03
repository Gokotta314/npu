# README 4 — 仓库目录与文件结构说明

> 承接 [README 1~3](./README_1_存储子系统架构.md)。本文档解释整个 Pythia 仓库的目录组织，重点解释 `inc/` 下每个头文件的角色（对应 README2 里提到过的类都会在这里再列一遍速查表），并说明这个仓库特有的"编译期插件替换"机制。

仓库根目录（你磁盘上的 `Pythia/Pythia/`）结构：

```
Pythia/
├── inc/            全部头文件 (.h)，声明所有类和接口 —— 本文档重点
├── src/            核心引擎的实现 (.cc)：cache/dram_controller/memory_class的.cc、
│                   main.cc(仿真主循环+拓扑装配)、learning_engine_*.cc、knobs/ini.cc 等
├── prefetcher/     所有预取器实现，以及"多选一"的插件切换文件（见下文机制说明）
├── replacement/    LLC 替换策略实现（lru/srrip/drrip/ship），同样是多选一机制
├── branch/         分支预测器实现（bimodal/gshare/perceptron/hashed_perceptron），多选一机制
├── tracer/         生成 ChampSim trace 文件的独立小工具（champsim_tracer.cpp），
│                   和仿真器本身是两个独立可执行文件
├── config/         每种预取器/整体实验的 .ini 超参数文件，pythia.ini 是本项目最关键的一份
├── libbf/          第三方 Bloom Filter 库（部分预取器如 DSPatch 依赖），需要单独 clone+编译
├── scripts/        实验脚本：批量生成任务(create_jobfile.pl)、下载 trace(download_traces.pl)、
│                   汇总结果(rollup.pl/rollup.py)，工程性的辅助工具，和存储架构本身无关
├── traces/         存放 ChampSim trace 文件（默认可能是空的，需要用 scripts 下载）
├── experiments/    示例的实验配置/结果目录
├── patches/        对第三方代码的补丁
├── docs/           GitHub Pages 文档源文件（index.md，内容和主 README 大同小异）
├── bin/            build_champsim.sh 编译产物（最终可执行文件）存放处
├── obj/            编译中间产物 (.o)
├── .git/           版本控制
├── Makefile, build_champsim.sh, build_champsim_highcore.sh, setvars.sh, wrapper.sh
│                   构建与运行相关脚本
├── MICRO21_1C.exp / MICRO21_1C.tlist   （仓库上层目录里）MICRO'21 论文单核实验的配置清单
└── README.md       项目总说明（论文引用、安装步骤等）
```

---

## 1. `inc/` 逐文件速查表（本仓库的核心）

按 README1/README2 的分类归纳如下：

### 存储层级骨架
| 文件 | 内容 |
|---|---|
| `champsim.h` | 全局宏（CPU/Cache/DRAM 尺寸参数）、`RANDOM` 类 |
| `memory_class.h` | `MEMORY` 抽象基类、`BANK_REQUEST`（DRAM bank 状态机） |
| `block.h` | `BLOCK`（cache line）、`PACKET`（请求包）、`PACKET_QUEUE`、`CORE_BUFFER`（ROB）、`LSQ_ENTRY`/`LOAD_STORE_QUEUE` |
| `cache.h` | `CACHE : public MEMORY`，TLB/L1I/L1D/L2C/LLC 共用此类；各级尺寸宏也在此文件 |
| `dram_controller.h` | `MEMORY_CONTROLLER : public MEMORY`，DRAM 时序/地址映射相关声明 |
| `uncore.h` | 全局 `UNCORE`（持有共享的 `LLC`+`DRAM`） |
| `ooo_cpu.h` | 每核心的乱序流水线：私有 `ITLB/DTLB/STLB/L1I/L1D/L2C`、ROB、LQ/SQ |
| `set.h` | `fastset`：一个针对小集合优化的位图/有序数组混合数据结构，被 `PACKET`/`LSQ_ENTRY` 用来记录"哪些 ROB 条目依赖我" |
| `instruction.h` | trace 里一条指令的结构定义（`ooo_model_instr`），乱序核心用 |

### 预取器框架与传统预取器
| 文件 | 内容 |
|---|---|
| `prefetcher.h` | `Prefetcher` 抽象基类（3 个纯虚函数），所有预取器的公共接口 |
| `next_line.h` / `stride.h` / `streamer.h` / `sms.h` / `bop.h` / `ampm.h` / `bakshalipour_framework.h` / `bingo.h` / `bitmap.h` / `dspatch.h` / `mlop.h` / `ipcp_L1.h`/`ipcp_L2.h`/`ipcp_vars.h` / `pref_power7.h` / `ppf_dev.h`/`ppf_dev_helper.h` / `spp_dev2.h`/`spp_dev2_helper.h` / `sandbox.h` | 一系列**传统（非RL）预取器**的实现，均实现 `Prefetcher` 接口，是对比 baseline，NPU 迁移时通常不需要逐个理解，除非你想对比"规则算法 vs RL"的效果 |

### RL 预取器（本项目重点，见 README2 第5节）
| 文件 | 内容 |
|---|---|
| `scooby.h` | `Scooby : public Prefetcher`，RL 预取器主体 |
| `scooby_helper.h` | `State`、`Scooby_STEntry`（签名表）、`Scooby_PTEntry`（预取跟踪表）、`ScoobyRecorder`（纯统计） |
| `learning_engine_base.h` | `LearningEngineBase` 抽象基类，`Policy`/`LearningType` 枚举 |
| `learning_engine_basic.h` | 表格型 Q-learning 引擎 |
| `learning_engine_featurewise.h` | 瓦片编码多特征 Q 近似引擎 |
| `feature_knowledge.h` | 单个特征维度的瓦片编码 Q 表实现，`FeatureType` 枚举（20种特征） |

### 基础设施 / 工具
| 文件 | 内容 |
|---|---|
| `knobs.h` | 命令行/配置文件解析入口声明 |
| `ini.h` | 第三方 inih 库的接口 |
| `util.h` | 杂项工具函数 |
| `debug.h` | 空文件（调试预留） |

---

## 2. "编译期插件替换"机制（这是本仓库最容易让人困惑的地方）

你会在 `prefetcher/`、`replacement/`、`branch/` 目录里看到大量**没有 `.cc` 后缀、而是自定义后缀**的文件，例如：

- `prefetcher/no.l1d_pref`、`prefetcher/multi.l1d_pref`（对应 L1D 预取器）
- `prefetcher/no.l2c_pref`、`prefetcher/multi.l2c_pref`（对应 L2C 预取器，Scooby 默认挂在这里）
- `replacement/lru.llc_repl`、`replacement/ship.llc_repl`、`replacement/srrip.llc_repl`、`replacement/drrip.llc_repl`
- `branch/bimodal.bpred`、`branch/gshare.bpred`、`branch/perceptron.bpred`、`branch/hashed_perceptron.bpred`

这些文件其实**都是完整的 C++ 源文件**，只是故意不用 `.cc` 后缀，避免被 Makefile 一次性全部编译进去。真正参与编译的是 `build_champsim.sh` 脚本执行时，用 `cp`（脚本里可以看到类似 `cp prefetcher/${L2C_PREFETCHER}.l2c_pref prefetcher/l2c_prefetcher.cc` 的逻辑）把你在命令行指定的那一个变体，**拷贝/重命名成真正的 `.cc` 文件**（如 `prefetcher/l2c_prefetcher.cc`、`branch/branch_predictor.cc`、`replacement/llc_replacement.cc`），然后再 `make`。

这就是为什么你会同时看到 `prefetcher/l1d_prefetcher.cc`（当前生效、被复制出来的版本）和 `prefetcher/multi.l1d_pref` / `no.l1d_pref`（备选源，尚未生效）。

编译示例：
```bash
./build_champsim.sh multi multi no 1
#                    ^l1d  ^l2c ^llc ^核心数
```
表示 L1D 和 L2C 都用"多插件分发器"（会根据 `.ini` 里的 `l1d_prefetcher_types`/`l2c_prefetcher_types` 决定实例化谁，比如 `scooby`），LLC 不挂预取器，单核编译。

**这个机制对你做 NPU 仿真器的启示**：与其在运行时用一堆 `if/else` 或虚函数分发做插件切换（会有轻微开销，且不利于编译器内联优化），可以考虑保留这种"编译期选择实现文件"的思路——尤其是如果你的 NPU 仿真器需要做大量消融实验（对比不同调度策略），这套机制能让每个变体都被单独编译、性能更干净。当然更现代的做法是用 CMake option/宏开关，效果类似。

---

## 3. 参数配置文件：`config/*.ini`

每个 `.ini` 对应一种预取器的默认超参数（`ampm.ini`/`bingo.ini`/`bop.ini`/`dspatch.ini`/`mlop.ini`/`next_line.ini`/`sms.ini`/`spp_dev2.ini`/`spp_ppf_dev.ini`/`streamer.ini`/`stride.ini`/`power7.ini`/`sandbox.ini`/`nopref.ini`），运行仿真器时通过命令行 `-config <file>` 指定加载（解析逻辑见 README2 第6节）。

**`pythia.ini` 是你最需要精读的一份**——它包含了 Scooby 本身的所有超参数（学习率、折扣因子、探索率、动作集合、5类 reward 数值、动态预取度数配置）以及两种学习引擎（尤其是 featurewise 引擎的瓦片编码相关）的全部配置项。做 NPU 迁移时，建议照抄这份文件的组织方式，为你自己的 RL 调度器新增一份 `.ini`。

---

## 4. 与 README 1~3 的交叉参照速查

| 你想找的内容 | 去哪份 README |
|---|---|
| 存储层级整体长什么样、和 GPU/NPU 有什么本质区别 | README 1 |
| 某个类/函数具体在哪个文件、干什么 | README 2（本文档补充"文件在哪个目录"） |
| 迁移到 NPU 时这个类该保留/改造/重写 | README 3 第2节的对照表 |
| `inc/` 里某个头文件是干嘛的 | 本文档第1节 |
| 为什么 `prefetcher/` 目录下文件后缀很奇怪 | 本文档第2节 |
| RL 相关的超参数怎么配置 | 本文档第3节 + README2第6节 |

至此，四份 README 应该能支撑你完整地：**看懂 Pythia 的存储子系统 → 看懂它的 RL 预取框架 → 规划你自己 NPU 仿真器的迁移方案 → 在仓库里快速定位任何一份代码**。祝迁移顺利！
