# 四天 1,623 星，和一个被 LLM 拆掉的「洁净室」：nvdriver 技术拆解

> 2026 年 11 月 27 日 20:42 UTC，一个叫 `QuixiAI/nvdriver` 的仓库建仓。四天后的 12 月 1 日早上，它已经有 **1,623 星、142 个 fork**，并在 Hacker News 首页拿到 **767 分**。
>
> README 的开头是这样写的：「`nvdriver`（`nvidia_rs.ko`）是一个 **clean-room（洁净室）、开源**的 `#![no_std]` Rust Linux 内核驱动，用于 NVIDIA GPU —— 目标是成为 NVIDIA 专有内核驱动的 drop-in 替代品。」
>
> 但 HN 评论区最高赞的一条，问的正是这句话的前两个词：
>
> > "Genuine question: how can you claim your code is a clean-room re-implementation when you're using LLMs?"
>
> 这条评论下面，四十条顶层回复几乎全在吵「clean-room 到底是什么意思」，而不是在吵驱动写得好不好。这个错位本身，比仓库里的 761 个 Rust 文件更值得写一篇文章。

我想做三件事：第一，把这个驱动真正替换了哪一层、凭什么能跑未修改的 CUDA，讲清楚；第二，把那些「+26.2%」「8.33 TB/s」「77/77 通过」的数字放回它们该在的口径里；第三，说明为什么这个仓库最有价值的部分不是驱动，而是它顺手把「逆向工程」变成了一条可回归的流水线——以及为什么这条流水线让「clean-room」这个词失去了原来的法律含义。

---

## 一、它替换的到底是哪一层

讨论 GPU 驱动之前，先把「驱动」这个词拆开。Linux 上的 NVIDIA 栈至少是四层：

- **用户态闭源库**：`libcuda.so`（CUDA 运行时之下）、`libnvidia-ml.so`（NVML / `nvidia-smi`）、`libnvidia-encode.so` / `libnvcuvid.so`（NVENC / NVDEC）。这些是 `.so`，闭源，随驱动包分发。
- **内核态主模块**：`nvidia.ko`。它做 PCI 枚举、BAR 映射、显存管理、中断、DMA、以及最关键的 **RM API**——一张巨大的 ioctl 分发表。
- **伴生内核模块**：`nvidia-uvm.ko`（统一内存，73 个 ioctl）、`nvidia-modeset.ko`、`nvidia-drm.ko`、`nvidia-peermem.ko`。它们**导入**（import）`nvidia.ko` 导出的符号。
- **GPU 侧固件**：从 Turing 开始，初始化、电源管理、部分调度被搬进 GPU 上的 RISC-V 核心里跑，这就是 **GSP-RM**（GPU System Processor - Resource Manager）。

`nvdriver` 换掉的是第二层，并且用桥接模块骗过了第三层。README 里那句「works out of the box with unmodified NVIDIA userspace」，技术上成立的原因很朴素：**`libcuda.so` 不链接内核符号，它只通过 `/dev/nvidia*` 的 ioctl 和 mmap 跟内核说话**。只要 ioctl 号、结构体布局、返回码、以及 RM control 的语义对得上，用户态根本不知道下面换了人。这是一个稳定的 ABI 契约，也是整个项目得以存在的物理前提。

### 为什么 2026 年才有人做

同样的想法在 2016 年基本不可行，原因不在 Rust，而在硬件边界。

Volta（V100）及更早的 Maxwell / Pascal 是 **pre-GSP** 架构：内核驱动要自己写 FIFO / runlist、MMU 页表格式、PGRAPH 上下文切换、PMU 任务栈、显存训练序列。这些是几百个寄存器级别的时序，逆向成本以人年计。

Turing 之后，NVIDIA 把这一大坨搬进了 GSP 固件。内核驱动的角色退化成：**给固件传消息、管内存、收中断**。这大幅降低了「重写内核侧」的难度——你不需要重新发明硬件初始化，只需要正确地说固件的语言。

这也解释了一个看起来很怪的事实：**README 声称支持 43 款芯片（Maxwell 到 Rubin），但唯一做过真机验证的是 V100**。因为 V100 恰恰是最后一代必须手写 HAL 的 pre-GSP 卡；而 Turing~Rubin 反而「只要」接上 GSP-RM 的 ABI。作者在 Known Limitations 里也承认了：非 Volta 的 HAL 是「implemented and verified offline」，即在 Unicorn 模拟器里跑过，没上过真卡。

### MODVERSIONS 桥：整个项目最聪明也最灰的一手

`nvidia-uvm.ko` 是 NVIDIA 自己发的、未修改的二进制。它启动时要解析一堆来自 `nvidia.ko` 的符号。`nvdriver` 的做法是编译一个 `nvidia_rs_uvm_bridge.ko`，导出 **76 个同名符号**，并让 CRC 与 `CONFIG_MODVERSIONS` 的校验值一致。内核的模块加载器只认符号名和 CRC，不认「谁才是原配」。

于是技术栈变成：闭源的 `nvidia-uvm.ko` + 开源的 Rust 主模块 + 一个专门用来对齐符号表的桥。这在工程上很漂亮，在法律上是另一种性质的动作——它不是「独立实现」，而是**把自己插进两个既有二进制之间，冒充其中一个**。后面讲 clean-room 时会回到这里。

### GPL 与「开源」的两个洞

Linux 内核模块要调用 `EXPORT_SYMBOL_GPL` 导出的符号，必须声明与 GPL 兼容的模块许可。本文最初核查的 `v0.1.0` 标签没有仓库根目录的 `LICENSE`；当时的 `NOTICE.txt` 只提到了 C shim 的 GPL 声明，不能据此推断整个仓库的许可。

**2026 年 12 月 1 日更新。** 上游在北京时间 08:20 通过[提交 `33ff608`](https://github.com/QuixiAI/nvdriver/commit/33ff608a884fad3d16b41701ae23a78fa357ca4d) 添加了根目录的 MIT 许可证，Rust 工作区也声明使用 MIT。该提交将内核模块的声明改为 `MODULE_LICENSE("Dual MIT/GPL")`，以便模块能调用内核的 GPL 专用符号。模块声明和仓库源码许可证应分别看待。

即使在补充许可证之前，[公开源码也可以在 GitHub 上查看](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)并接受审查。MIT 许可证明确了其覆盖代码的使用、修改与再分发条件，但不能据此推断闭源组件也获得了同样的授权。许可明确了，也不代表代码已经过安全审计。

---

## 二、那些百分比，先做一次分母检查

README 里最抓眼球的是这张表：同一台 8× Tesla V100-SXM2-32GB 上，`nvdriver` 与 NVIDIA 官方 `580.178.04` 的对照。

| 基准 | 官方 580.178.04 | `nvdriver` | 差值 |
|---|---:|---:|---:|
| PyTorch STREAM Triad（768 MiB） | 821.85 GB/s | **1,041.72 GB/s** | **+26.8%** |
| HBM2 D2D Copy（512 MiB） | 819.01 GB/s | **1,013.65 GB/s** | **+23.8%** |
| FP16 Tensor Core GEMM（8192³） | 97.69 TFLOPS | **107.17 TFLOPS** | **+9.7%** |
| FP32 GEMM（8192³） | 14.18 TFLOPS | **14.37 TFLOPS** | **+1.3%** |
| LayerNorm + GELU（访存受限） | 2.612 ms | **2.126 ms** | 1.23× |
| `llama.cpp` pp512 | 31,067 tok/s | **34,884 tok/s** | **+12.3%** |
| PCIe 固定内存 H2D / D2H（256 MiB） | 12.39 / 13.16 GB/s | **12.40 / 13.16 GB/s** | 持平 |

这里的「分母」是清楚的：同一批物理卡、同一个 VFIO 虚机、同一套测试脚本，只有驱动不同。这种对照设计是合格的（比大多数「我们加速了 XX%」的博客强）。但百分比本身要问一句：**涨的是什么？**

作者自己给了答案：默认参数 `v100_hbm_ndiv=82` 把 GV100 的 HBM2 时钟从 `877.5 MHz` 拉到 `1107.0 MHz`。而 `1107 MHz` 正是 **V100S 的出厂规格**。

这就不是「优化」，而是**解锁 SKU 分层**。同一块 GV100 硅片，NVIDIA 用 VBIOS / 驱动把它限在 877.5 MHz 卖 V100，把 1107 MHz 留给 V100S 卖更贵的价格。`nvdriver` 做的事情，是把这条人为的档位线抹掉。

我可以自己验一下这个说法是否自洽，因为带宽是有理论上限的：

- V100 的 HBM2 是 4096-bit 位宽，DDR 双沿。`877.5 MHz × 2 × 4096 / 8 = 898.6 GB/s` 理论值；实测 821.85 GB/s，效率 **91.5%**。
- 拉到 `1107 MHz` 后：`1107 × 2 × 4096 / 8 = 1,133.6 GB/s` 理论值；实测 1,041.72 GB/s，效率 **91.9%**。

两个效率几乎完全一致（91.5% vs 91.9%）。这是一个很有说服力的交叉检验：**提升几乎全部来自时钟，而不是测量口径变了、也不是缓存命中变好了**。至于绝对带宽为什么都卡在 92%——那是 STREAM Triad 在这套位宽/时序下的正常损耗，两边的损耗机制相同。

再看那几个不涨的：

- **FP32 GEMM 只涨 1.3%**：8192³ GEMM 的算术强度极高，数据早就在片上复用，HBM 带宽根本不是瓶颈。带宽涨 26%，FP32 吞吐几乎不动，符合预期。
- **FP16 Tensor Core 涨 9.7%**：部分 tile 的搬入仍受带宽约束，所以吃到了一部分红利，但不是线性。
- **PCIe H2D/D2H 完全持平**：P2P 和拷贝走的是 PCIe 链路，跟 HBM 时钟无关。这条持平反而是数据可信度的正面信号——如果连 PCIe 都「涨了」，那大概率是测错了。
- **`llama.cpp` pp512 涨 12.3%**：prefill 阶段是典型的访存密集型，落在 9.7%~26.8% 之间很合理。

所以「+26.2% 显存带宽」这个数字本身是站得住的，但它的正确表述是：**在 V100 上把显存恢复到 V100S 的规格**。它不能推广成「这个驱动让 NVIDIA GPU 变快 26%」，因为换一张 A100 或 H100，这条路径根本不存在——那些卡的 HBM 时钟没有被这样锁住。

### 风险不在数字，在余量

超频这种事，外行看峰值，内行看余量。作者在 README 里写了三层保护：16 个 HBM 分区的锁与回读校验、失败自动回滚、1 Hz 的热保护轮询；GPC 在电压缩放未启用时默认硬顶在 `1290 MHz`。

但有几个信息是缺的：**HBM2 的供电电压有没有跟着调？散热余量是多少？连续满载 72 小时的误码率是多少？** 显存超频最典型的失效模式不是当场花屏，而是位翻转导致的静默数据损坏——训练任务里表现成 loss 突然 NaN，或者 NCCL 校验和对不上。README 给了 `max_err = 0.0` 的 AllReduce 结果，但那是单次运行的采样，不是老化测试。

对个人玩家，这无所谓；对拿 8 卡跑一周训练的人，「26% 带宽」和「一个不可复现的 NaN」之间，得自己权衡。

---

## 三、真正的新东西不是驱动，是那条流水线

如果这个仓库只是「有人逆向了 NVIDIA 驱动」，它不会在四天里拿到 1,600 星。真正稀缺的是它把过程写下来了——`HANDOFF.md` 有 108 KB，`AGENTS.md` 有 11 KB，里面是一套可以直接抄的工程方法。

`AGENTS.md` 开篇就规定了「7-step REA-first loop」，原文第一条：

> **REA to map the architecture first:** Understand the subsystem's full call graph, object ownership, state machines, and lock hierarchy before writing any code.
>
> **REA the exact algorithm step-by-step for each function:** Decompile/disassemble the original 580.178.04 function and its callees completely (struct layouts, field offsets, bitmasks, error ordering, hardware register sequences).
>
> **Implement the full algorithm faithfully and verify offline first:** ... verify bit-for-bit against Unicorn binary oracles.

REA 是他们自建的逆向工具链，通过 MCP 接进 Ghidra，能调 `procedure_pseudo_code`、`procedure_assembly`、`trace_native_values`、`get_call_graph` 这一组工具。也就是说，agent 不是「猜着写」，而是**被要求先把反汇编读透，再逐字段复刻**。

接着是验证层，这是我认为最有价值的部分：

1. **Unicorn 二进制 oracle**：把 GV100 的关键函数在模拟器里跑，喂同样的输入，比对输出。`mock_gv100_diff.py` 报 119/119，RM control 覆盖 2,096/2,096（1,116 个 Unicorn case）。
2. **真卡录制 + 回放**：先在官方驱动上录一串 ioctl/RM/UVM 事务和输出摘要（digest），再把同一串动作打到 `nvidia_rs.ko` 上，比对 digest。`llama.cpp` 那条记录是「0 diffs、62 个 CUDA graph 复用、clean_unload: true」。
3. **VFIO 沙箱**：8 张 V100 各自在独立 IOMMU group 里，每张卡跑一个一次性 QEMU/KVM 虚机。内核崩了是 10 秒重启虚机，不是重启裸机。这一条解决了逆向驱动最痛的问题——**你不敢在真机上试，因为一挂就是整台机器**。
4. **并行**：因为虚机互不影响，八个 agent 可以同时在八张卡上跑不同的 parity suite。

把这四件事连起来看，你会发现它改变了成本结构。过去这类项目的瓶颈是**人肉逆向的注意力**：一个人读两周反汇编，写 200 行，然后不敢跑。现在瓶颈变成了**硬件在环的验证带宽**——你能同时跑多少个对照实验、每个实验的判据有多硬。

这才是「四天 1,623 星」的真实解释：不是因为驱动写完了（远没有），而是因为它示范了一条**可复制、可并行、可交接**的路径。`HANDOFF.md` 开头那句「Written 2026-11-23 UTC for an agent taking over」，本身就是信号——这个项目从一开始就假设接手者不是人，或者不完全是。

### 但它同时放大了审查问题

7,570 个文件、761 个 `.rs`、612 个源文件，四天里产出。`HANDOFF.md` 里还留着「两个 agent 的在途编辑冲突，validate_all.sh 五步失败」的记录。

这意味着：**没有任何人类能在这个时间尺度上逐行审完这些代码**。信任只能来自测试，而测试的判据是作者自己定义的。「2,096/2,096 RM control 已分发」听起来很硬，但它衡量的是**分发表填满了**，不是**每个 control 的语义都正确**——前者可以用 stub 达成，后者要靠真卡行为对照。作者自己也在 Known Limitations 里区分了这两件事，这点是诚实的。

一个内核驱动出错的代价是 ring 0 的：越界写、DMA 到错误物理页、中断风暴。这类 bug 不会在 Unicorn 里出现，也未必在单次 parity 跑里出现。所以对普通用户，我的建议很直接：**现在不要装在生产机上**。当研究材料读，价值极高；当驱动用，风险自负。

---

## 四、clean-room 到底指什么，以及它为什么在这里不成立

先把词义钉死，因为 HN 那四十条回复吵的就是这个。

软件工程里的 clean-room 有两个完全不同的东西：

- **Clean-room design（洁净室设计）**：法律概念。A 组人看原实现，写出一份只描述**行为与接口**的规格书；B 组人**从未接触原实现**，只读规格书来写新代码。目的是在侵权诉讼中证明「独立创作」（independent creation），从而对抗「实质性相似」的指控。经典案例是 Phoenix 逆向 IBM BIOS。
- **Clean-room engineering**：工程概念，泛指在隔离环境里构建，避免污染。跟法律无关。

`nvdriver` 的 README 用的是第一个词的法律含义——它把自己摆在「可以对抗 NVIDIA 诉讼」的位置上。这也是 HN 那条最高赞评论真正想问的：**LLM 参与之后，B 组还能算「从未接触原实现」吗？**

答案在这个仓库里其实写得很清楚，不需要猜。`AGENTS.md` 第 2 步要求 agent「Decompile/disassemble the original 580.178.04 function and its callees completely」，并且「Implement the full algorithm faithfully」。`HANDOFF.md` 里到处是 `_nv028101rm`、`NV_PFIFO_ENG_RUNLIST`、`0x2284 + 8*rl` 这种只有从二进制里才能拿到的符号名和偏移。`NOTICE.txt` 自己写着「This reconstruction includes data derived from the supplied NVIDIA 580.178.04 package」。

这不是 clean-room design。这是**带着完整反汇编的、逐函数对齐的重实现**（reverse-engineered reimplementation）。两者在工程上都很了不起，但法律地位天差地别：clean-room 的抗辩核心是「我没看过」，而这个仓库的过程文档等于自己写了一份「我看得很仔细」的证词。

HN 上有条评论把这个动机说得很难听但很准：

> "The one and only unambiguous thing 'clean room' means in this context is that the authors are trying to position themselves in line with the legal precedent that would protect them from being sued over this project. That's it."

也有人替它辩护，说 LLM 是新变量：如果只让模型观察黑盒行为、不看源码，为什么不算洁净室？这个论点在**纯行为观察**下成立。但一旦你把反汇编喂进上下文，它就不成立了——**洁净室的边界是「信息有没有进入实现者的脑子」，不是「实现者是人还是模型」**。上下文窗口就是脑子。

### LLM 没有改变法律标准，只改变了举证难度

值得说清楚的是：LLM 不会让侵权行为变得合法，也不会让合法行为变得侵权。版权保护的是**表达**，不是功能；逆向工程做互操作性实现，在很多法域有明确的例外（美国 DMCA 的 interoperability 例外、欧盟的 decompilation 例外）。所以「重写一个驱动」本身不必然违法。

真正变化的是**证据结构**：

- 过去，「独立创作」靠人证和流程文档（谁在什么时候接触了什么）。两组人物理隔离，容易举证。
- 现在，过程全在 agent 的 transcript 里：`HANDOFF.md` 明写「the previous agent's reading」，甚至提到 `~/.claude/projects/.../memory/`。这些日志既是工程资产，也是**对方律师的取证清单**。
- 而「模型自己写的」这个抗辩很脆弱：模型是确定性受提示驱动的，你给了它反汇编，输出就是衍生作品。何况这里还有 `MODVERSIONS` 桥——直接把自己的模块塞进 NVIDIA 的两个二进制之间冒充符号提供者，这已经不是「独立实现」，是「运行时拼接」。

我的判断是：这个项目在技术上会被很多人复用，在法律上大概不会被真正起诉——不是因为站得住，而是因为**起诉的性价比太低**：NVIDIA 一旦上庭，就要在法庭上公开 RM 的语义细节来证明「你抄了」，这等于给所有后来者发教材。威慑比判决更划算。

但这套逻辑对小团队不成立。**能被大厂忽略，不等于你能抄**。

---

## 五、护城河迁移：从「代码保密」到「签名与生态」

把视角拉远一点，`nvdriver` 真正戳中的是一个正在发生的变化。

NVIDIA 的内核驱动自 2022 年起已经**部分开源**（`open-gpu-kernel-modules`，kernel 侧 MIT/GPL 双许可）。所以「内核胶水层」本来就不是秘密。真正的秘密在三处：

1. **RM 的 2,096 个 control 的语义**——每个 control id 背后是什么状态机、什么约束、什么错误顺序。这部分只有二进制。
2. **GSP 固件**——Turing 之后大量逻辑跑在 GPU 上的 RISC-V 里，固件是签名的、加密的，你改不了。
3. **SKU 分层与授权**——vGPU、NVENC session 数、CMP 矿卡的算力锁、P2P 的白名单。这些不是硬件能力，是**商业策略编译成的 if 语句**。

`nvdriver` 的攻击面正好是第 1 和第 3：它用逆向把 control 语义挖出来，然后把第 3 类的 if 语句一个个删掉（`dyn_bar1_p2p=1`、`unpriv_profiling=1`、`disable_ecc=1`、`unlock_ada_tensor=1`、NVENC 会话不限、vGPU 不要 GRID 授权计时器）。

这件事的含义是：**当「理解二进制」的边际成本被 agent 打下来，靠「代码不公开」维持的护城河会快速贬值**。

厂商的理性反应不是打官司，而是**把关键逻辑继续往签名固件和远程证明里搬**。这已经在发生：GSP-RM 把初始化搬进固件、机密计算把密钥搬进不可观测的 enclave、数据中心卡的 vGPU 授权走在线校验。未来的分层不会是「开源 vs 闭源」，而是「**可观测 vs 不可观测**」——你能看到 ioctl，但你看不到固件里那个决定「这块卡准不准跑 P2P」的分支。

对开发者，这里有三个可以直接拿走的结论：

- **ABI 是公共资产，语义不是。** 只要 ioctl 号对得上，就能骗过用户态；但要让它稳定工作三天，靠的是对语义的完整理解，而这只能靠对照实验一点点磨。
- **测试 oracle 比文档值钱。** 这个仓库最硬的资产不是 761 个 `.rs`，是那套「录 digest → 回放 → 比对」的 harness。有了它，换个人、换个模型、换个内核版本，都能继续往前推。
- **「能跑」和「能信」是两件事。** 77/77 parity、`max_err = 0.0`、`clean_unload: true` 都是真的，但它们证明的是「在这一次、这台机器、这个负载下一致」。生产环境要的是「在十万次里不出一次静默错误」，这需要的是老化测试和形式化，不是 parity suite。

---

## 六、所以，这篇该记住什么

回到开头那个错位：一个技术含量极高的仓库，评论区却在吵一个词的定义。

我觉得两边都没错，只是关注点不同。工程师看到的是：**四天，一个 agent 团队，把 2,096 个 RM control 和 73 个 UVM ioctl 对齐了，还跑通了 8 卡 NCCL**。这个产能放在两年前是不可想象的。律师看到的是：**这套流程的每一步都留下了「我读过原实现」的证据，所以别叫它 clean-room**。

而我认为最该被记住的，是那个不太上头条的细节：`v100_hbm_ndiv=82`。

一行模块参数，把 877.5 MHz 改成 1107 MHz，带宽涨 26.8%，因为这块硅本来就能跑，只是被产品分层锁住了。**这是整个 AI 基础设施行业最诚实的隐喻**：你以为你买的是算力，其实你买的是**被允许使用的算力**。而「被允许」这三个字，是由驱动里的一行 `if` 决定的。

`nvdriver` 把那行 `if` 删了。它可能不干净，可能不稳定，可能明天就被 DMCA。但它证明了一件事：**当理解成本降到足够低，所有靠「不让你看懂」建立起来的价格差，都会开始漏水**。

至于要不要现在就把 `nvidia_rs.ko` 装到你那台八卡机上——我的建议是别。先读它的 `AGENTS.md`，那里面关于「怎么在一个你不敢碰的硬件上做可回归的逆向」的方法，比驱动本身有用得多。

---

**参考资料**

- 仓库：`QuixiAI/nvdriver`（GitHub，2026-11-27 建仓，抓取时 1,623 stars / 142 forks / 25 open issues；递归树 7,570 文件，761 个 `.rs`；无根级 LICENSE）
- `README.md`、`AGENTS.md`、`HANDOFF.md`、`NOTICE.txt`、`dkms.conf`（仓库内文件，2026-12-01 抓取）
- Hacker News 讨论：`Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs`（767 分，40 条顶层评论）
- NVIDIA `open-gpu-kernel-modules`（2022 起，kernel 侧 MIT/GPL 双许可）
- V100 / V100S 规格：HBM2 4096-bit，877.5 MHz / 1107 MHz，理论带宽 898.6 / 1,133.6 GB/s（本文按位宽×双沿自行计算，与实测比值交叉验证）

> 口径说明：本文所有性能数字均为仓库作者自报，未经第三方复现；「+26.2%」指 V100 单卡 HBM2 带宽相对官方 580.178.04 默认时钟的提升，不构成对其它 GPU 型号或其它负载的推广结论。真机验证范围仅限 8× Tesla V100-SXM2-32GB，其余 42 款芯片为离线模拟验证。
