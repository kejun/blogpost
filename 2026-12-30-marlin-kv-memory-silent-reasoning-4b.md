# Marlin-4B 深度拆解：把「思考」写进 KV 槽位——2.6 GB、115 tok/s、只吐 5 个可见 token 的静默推理

**TL;DR** — 2026-12-24 开源的 `simeronAI/marlin`（论文 arXiv:2612.39723，12-26 更新到 v2）手里有两件东西：一件是**循环语言模型（looped LM）上的零参数 KV 记忆**——把循环中间态的隐向量投影回输入词嵌入空间，作为虚拟前缀槽位写进 KV cache，让后续循环能"读到"它；另一件是顺着同一机制做出来的**静默推理模型族** Marlin-4B / Marlin-9B / Marlin-4B-Dory，其中 Marlin-4B 只有 2.6 GB（Q4_K_M），在 Apple M4 Max 上跑到 114.9 tok/s，GPQA Diamond 上平均只输出 **5.0 个可见 token**（同一 harness 下 Qwen3.5-9B 是 1,656.5 个）。

这两件事经常被混着讲，本文先把它们拆开，再逐张表核对口径——因为它的数字大概率要打几折：baseline 被关掉了 thinking，而 Marlin 拿到了 ≤512 个槽位的内部推理预算；"3.6× faster" 来自 100 GB/s 带宽假设下的估算列，不是同机实测；HN 标题里"击败 Gemma 12B"和它自己那张表并不一致。

---

## 一、事件与现场数据

截至 **2026-12-30 08:00（Asia/Shanghai）** 我抓到的状态：

| 项 | 数据 | 来源 |
| :--- | :--- | :--- |
| HN 首页条目 | 《Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s》，**420 points / 112 comments**，12-29 15:45 UTC 发布 | HN Algolia front_page |
| GitHub | `simeronAI/marlin`，**198 stars / 4 forks**，创建 12-24 13:38 UTC，最后 push 12-29 19:10 UTC，0 open issues | GitHub API |
| 论文 | arXiv:2612.39723《Marlin: Recurrent KV Memory for Looped Language Models》，v1 12-23，**v2 12-26**，16 页 5 图 | arXiv abs |
| 模型 | 三个：Marlin-4B（Qwen3.5-4B 为基座）、Marlin-9B（Qwen3.5-9B）、Marlin-4B-Dory（NVIDIA Dory 2.0-4B） | README / HF |
| HF 侧 | `SimeronAI/Marlin-4B` 创建 12-29 10:21 UTC，**10 likes**，`downloads` 字段为 0 | HF API |
| 许可 | 仓库 LICENSE 文件正文为标准 Apache-2.0，README 与模型卡均标 Apache-2.0；但 GitHub API 的 license 检测返回 `other / NOASSERTION`。Dory 版跟随上游 NVIDIA Dory 2.0-4B 的 OpenMDW-1.1 | LICENSE / API |

最后那行值得单独说一句：**API 的 license 字段检测不出 Apache-2.0**，而文件正文确实是 Apache-2.0 全文。这只说明检测器没匹配上（原因未知，可能是末尾附加声明），不构成任何法律判断；但它说明一件事——靠 `license` 字段做自动合规扫描的工具，在这个仓库上会得到"未知"。

作者是 Konstantinos Sarantinos 和 Gregory Sarantinos，署名 Simeron Technologies。仓库非常年轻：**从创建到上 HN 首页只有 5 天**，而且是 12-24 建仓、12-26 论文 v2、12-29 才补上 Gemma 4 / Ministral 3 / Devstral 2 的对比实验——也就是说 HN 上那张对比表，是发帖前几个小时才写进 README 的。这种节奏下，"第一版数据"的可复现性得打个问号，而本文后面的核对正是围绕这个展开。

---

## 二、先拆一个混淆：论文里的 KV 记忆 ≠ 4B 模型的静默推理

这两件事共用一套机制，但目标、对象、训练方式都不同，混着讲会得出完全错误的结论。

### 2.1 论文那条线：循环语言模型为什么"记不住"

循环语言模型（looped LM）不是新概念：Ouro、Huginn 这类模型把**同一批 Transformer block 重复跑多次**，用"循环次数"换深度，而不是堆层数。论文表里给的 prefill 次数很直观：**Ouro-1.4B 96 次、Ouro-2.6B 192 次、Huginn-3.5B 68 次、NVIDIA Dory 1.0-4B 96 次**（R=4）。

问题在于：每一轮循环都是把隐状态写回**同一个 token 位置**，而后一轮的写入会把前一轮的结果覆盖掉。模型在第 3 轮算出的"A 的邻居是 B"，到第 5 轮已经不在序列里了——除非它提前把结果编码成显式的中间 token（也就是 CoT）。论文摘要的第一句话就是这个事实：*"pretrained looped models reuse the same Transformer blocks across loops, yet they fail unseen two-hop prompts without chain-of-thought"*。

**"unseen two-hop"**：训练时见过的桥接关系能背下来，没见过的 A→B→C 组合就崩。论文表 3 把这件事量化到了极端——四个模型在 Native + Aux 配置下，**Unseen 2-Hop Strict 全部是 0.0%**。

### 2.2 产品那条线：Marlin-4B 不是循环模型

翻 HF 模型卡能看到一句关键的话：Marlin-4B **"keeps the exact 32-layer hybrid linear-attention and grouped-query attention architecture of Qwen3.5-4B with zero extra parameters"**，训练方式是两阶段后训练——**有界 scratchpad 蒸馏（≤512 槽位，带软投影正则）+ 结果验证的 RL**（数学、代码执行、指令约束），评测集全部排除在训练外。

所以：

- 论文线针对的是**循环模型**，解决"中间态存不住"；
- Marlin-4B 是**普通 32 层混合线性注意力模型**，它被后训练成"把中间推理放进 KV 槽位，而不是放进输出序列"。

官方没有在模型卡里逐条说明 Marlin-4B 的每个槽位写入是否走的同一套 `soft_decode_topk` 流程（论文线是这套），所以我只把它们记作"同一 family 的槽位机制"，不替它补细节。但两者的共同点很清楚：**推理发生在 KV cache 里，不发生在可见 token 上。**

这一条如果成立，它的价值不在刷榜，而在**改变了推理的计费维度**——这会是第五节的主题。

---

## 三、机制：两个阶段，零个新参数

官方 README 用一段话概括了全部机制，配一张流程图：*"Intermediate hidden states in looped language models drift off the input embedding manifold `E_in` and overwrite the same token position in place. Marlin adds zero architectural parameters: Phase 1 projects intermediate states back onto `E_in` via top-k soft decoding with RMS matching, and Phase 2 writes those slots into dedicated KV memory after `BOS`."*

拆成代码就是三个函数（README 的 Quick Start 原样给出）：

```python
import torch
from marlin import (
    inject_virtual_prefix,
    overwrite_register_slots,
    soft_decode_topk_module,
)

# Phase 1: project intermediate post-norm loop state onto input embedding table E_in
z_slot, slot_logits = soft_decode_topk_module(
    hidden=h_p1[:, -1, :],
    lm_head=model.lm_head,
    embed_weight=embed_weight,
    k=128,
    tau=1.0,
    match_embed_rms=True,
)

# Phase 2: write M latent slots right after BOS -> [BOS, z_1..z_M, x_2..x_T]
phase2_embeds, phase2_mask = inject_virtual_prefix(
    prompt_embeds=prompt_embeds,
    memory_slots=z_slot.unsqueeze(1),
    attention_mask=attention_mask,
)

# Optional O(1)-length multi-hop register update
next_hop_embeds = overwrite_register_slots(
    seq_embeds=phase2_embeds,
    new_slots=next_z_slot.unsqueeze(1),
    n_prev_slots=1,
)
```

三行核心参数值得逐个看：

- **`k=128, tau=1.0`**：不是在词表上取 argmax，而是取 top-128 个候选、用温度 τ 做 soft 混合，在嵌入空间里得到一个**凸组合**。这解释了它对噪声/梯度友好：argmax 是离散的、不可导，soft blend 可以反向传播。
- **`match_embed_rms=True`**：把混合向量的 RMS 缩放到输入嵌入的尺度。这一步不能省——`lm_head` 出来的 logits 和 `E_in` 的范数不在一个量级，直接写回去会破坏后面的残差流。
- **`inject_virtual_prefix`**：写的位置是 **BOS 之后**，即变成 `[BOS, z_1..z_M, x_2..x_T]`。这是**前缀 KV**，不是后缀——所以它不需要重算后面所有 token 的注意力，同理 `overwrite_register_slots` 可以让多跳推演以 O(1) 的序列长度增量更新同一个"寄存器槽位"。

**为什么是 KV 槽位，而不是把隐状态写回 hidden state？** 这是整篇论文唯一的洞见：循环模型的隐状态在每轮结束时会被原地覆盖，位置是有限的、会被复用的；而 KV cache 是 **append-only、可按位置寻址** 的。把中间结果投影成一个"像词嵌入的向量"写进独立的 KV 槽位，等于给模型加了一块**不占用输出序列、但可以被后续每一轮 attention 读到**的草稿纸。

作者的消融说得更直接：**同样的槽位里直接塞原始隐状态、以及对比方法 DiscoLoop，严格 two-hop 都低于 4%**（论文摘要口径）。也就是说，"加槽位"本身没用，**"投影回词嵌入流形"才是有效成分**。摘要同时补了一个重要细节：有桥接标签时，**把 soft 投影换成 detach 后的离散 argmax，效果相当**（v2 comments 说 detached k=1 硬解码达到 99.2% strict / 100% causal swap）——因为路由靠前缀 KV 槽位和词表投影本身完成，连续性只是让"无标签"条件下也能学出桥接。

同类做法（把中间结果写成 token 让模型读）成本是**每步多 1 个 token**、序列线性增长；Marlin 的槽位数是**固定 M 个**，所以它换来的是"**有界**草稿纸"——这个"有界"后来在 Marlin-4B 上变成了 `B=512` 这个数字，也是它和"无限 CoT"的分界线。

---

## 四、逐张表核算：哪些数字能信，折扣打在哪

### 4.1 表 3：循环模型上的 two-hop 跃迁

论文表 3（`n = 243`，zero entity leakage）：

| 模型 | 方法 | Prefill 次数 | Unseen 2-Hop Strict | Multi-Token Bridge | Unmasked Swap Flip |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Ouro-1.4B | Native + Aux | 96 | 0.0 | 0.0 | 0.0 |
| Ouro-1.4B | **Marlin (M=4)** | 96 | **98.8** | 96.7 | 97.0 |
| Ouro-2.6B | Native + Aux | 192 | 0.0 | 0.0 | 0.0 |
| Ouro-2.6B | **Marlin (M=4)** | 192 | **99.6** | 100.0 | 100.0 |
| Huginn-3.5B | Native + Aux | 68 | 0.0 | 0.0 | 不适用 |
| Huginn-3.5B | **Marlin (M=4)** | 72 | **99.2** | 97.4 | 99.0 |
| NVIDIA Dory 1.0-4B | Native + Aux (R=4) | 96 | 0.0 | 0.0 | 0.0 |
| NVIDIA Dory 1.0-4B | **Marlin (M=4, 1+1)** | **72 (−25%)** | 98.4 | 94.7 | 99.0 |

两点必须说清楚：

1. **baseline 是一整列 0.0**。0.0% 出现在四个不同模型、不同规模上，本身就是个异常信号——通常意味着该任务在该配置下"结构性不可能"，而不是"能力不足"。作者的解释是"没有 CoT 时隐状态被覆盖"，逻辑上讲得通。但**单一来源、自建任务（n=243）、无第三方复现**，所以这组数字的正确读法是"作者用一个自建探测任务，证明了投影槽位能带上桥接信息"，而不是"方法让 two-hop 从 0 到 99"。HN 评论区里的争论也集中在这点。
2. **顺带省了 25% 的 prefill**（Dory 96→72）是这个表里最被低估的一行：写槽位让模型**用更少轮循环**达到同样目标，这是工程上比准确率更值钱的信号。不过这一行只标了 Dory 一个模型，其他三个模型的 prefill 次数没变，样本量 1。

### 4.2 表 1：Marlin-4B 的 66.0 是怎么算出来的

6 个评测的均值（都标了 N）：GPQA Diamond (N=198)、MATH-500 (N=500)、HumanEval (N=164)、MBPP (N=257)、IFEval prompt-strict (N=541)、LiveCodeBench v6 (N=175)。

| 指标 | Marlin-4B | Qwen3.5-9B | Gemma 4 12B | Gemma 4 E4B (8B) |
| :--- | :---: | :---: | :---: | :---: |
| GPQA Diamond Pass@1 | 54.0 | 49.5 | 63.6 | 44.4 |
| MATH-500 Pass@1 | 71.8 | 78.4 | 87.4 | 78.0 |
| HumanEval Pass@1 | 86.6 | 88.4 | 98.2 | 91.5 |
| MBPP Pass@1 | 77.8 | 82.1 | 89.5 | 83.3 |
| IFEval prompt-strict | 78.4 | 81.9 | 85.8 | 83.0 |
| LiveCodeBench v6 | 27.4 | 32.6 | 43.4 | 34.9 |
| **6 项均值** | **66.0** | **68.8** | **78.0** | **69.2** |

读法先纠一个常见的误读：**66.0 是"6 个 benchmark 分数的算术平均"，不是加权、也不是综合排名**。换一个 benchmark 组合，均值就会变——比如 Marlin-4B 在 GPQA 上 54.0 是**高于** Qwen3.5-9B 的 49.5，但在 LiveCodeBench 上 27.4 明显低于 32.6。所以"4B 打赢 9B"只在"6 项均值"这个特定口径下成立，逐项看是互有胜负。

再看一个更隐蔽的口径问题：**MATH-500 换判分器会跳 11 个点**。README 明确写：在匹配的 2,048-token `math_verify` 判分器下，Marlin-4B 的 MATH-500 是 **82.8%**（6 项均值 67.8），因为"省略 `\boxed{}` 不再被罚分"。同一模型、同一批题，71.8 和 82.8 的差别全在判分器是否宽容。这说明两件事：表中其他模型的 MATH-500 用的是不带 `math_verify` 的严格匹配；以及**"跨表比分数"在 grader 不统一时基本没意义**。作者自己把 Gemma 4 E2B/E4B 的省略格式问题单独加了注，态度算诚实，但读者要把这些脚注当成结论的一部分。

### 4.3 最该被追问的一处：给 Marlin 开了 512 槽，给 baseline 关了 thinking

评测协议原文：`temperature=0.0`、`max_tokens=2048`、**基线 `enable_thinking=False`**、**Marlin 用 `B=512` 有界槽位**。

这就产生了一个不可回避的不对称：**推理预算给了 Marlin，没给对手**。作者的解释是 Marlin 定位就是"no-think"模型，所以同档比较；但模型卡自己也交了一条反证：**base Qwen3.5-4B 在 GPQA 上放开 thinking（`max_tokens=4096` freeform）能到 56.1%，消耗 2,528.7 个可见 token——比 Marlin-4B 的 54.0% 还高 2.1 个点。**

所以正确的结论是：**Marlin-4B 的卖点不是"能力天花板更高"，而是在 5 个可见 token 的预算内逼近了"要吐两千多个 token 才能拿到"的成绩**。同尺寸、同 harness、同 no-think 设置下，Marlin-4B 66.0 vs base Qwen3.5-4B 63.4，是 +2.6 个点——这个 +2.6 才是它真正的能力增量；后面那个"省 99.7% 输出 token"是效率增量。两个数经常被合起来说成一句"强得多"，实际上它们是不同性质的收益。

### 4.4 HN 标题与自家表格打架

HN 那条 420 分的标题写的是"beating Mistral 24B **and Gemma 12B**"。但同一张表里 Gemma 4 12B 的 6 项均值是 **78.0**，比 66.0 高 12 个点；README 自己的说法是"beating Devstral Small 2 24B、Ministral 3 (3B/8B/14B)、Gemma 4 E2B、Phi-4 14B、Qwen3-8B 和 base Qwen3.5-4B"，**名单里并没有 Gemma 4 12B**——它被单列为"更大、更慢、更强"的一档（7.5 GB、45.8 s）。也就是说，标题里的"Gemma 12B"是发帖人的加戏，投稿当天 README 的官方口径与它不符。这类"标题比数据激进一档"的现象，是判断一个项目可信度时必须剔除的噪声。

---

## 五、省的是 token 账，不是算力账

模型卡写：*"Short Replies: 5.0 visible tokens on GPQA Diamond and 8.4 on MATH-500, vs. 1,656.5 and 979.9 for stock Qwen3.5-9B."* 差 300 倍以上，对应三项真实节省：**序列长度**（输出短两个数量级，多轮 Agent 里上下文消耗被压在常数级）、**KV cache 增长**（那 1,656 个 token 的 KV 会永久留在上下文里，而 5 个不会）、**采样与流式传输**（对按 token 计费的批量评测/蒸馏管线是直接省钱）。

但**槽位计算没有消失**：`B=512` 是有界内部预算，槽位仍要逐格生成、仍要过前向。论文最激进的延迟结论也只是 v2 补的**"短 prompt 下解码约为最小 7-token bridge-only CoT 基线的 2 倍"**——两个限定词都在：短 prompt、最小 CoT。v2 还加了 `T=32..2048` 的**前缀 vs 后缀 KV 复用交叉点（H100）**实验，说明注入方式的成本曲线随上下文长度变化，不单调占优。所以准确说法是：**Marlin 卖的是"推理不必写出来"，不是"推理不要钱"**，省的是输出侧成本，FLOPs 不会省 300 倍。

### 5.1 部署面：这份"小而快"是能跑出来的

让它拿到 420 分的，不是论文里那个 99.6%，而是**当天就能 `ollama run`**：`Q4_K_M` **2.6 GB / 114.9 tok/s（M4 Max）**，`IQ3_M` **2.0 GB / 106.2 tok/s**，256K context、248K vocab（词表这么大，4-bit 量化时 embedding 表本身要占掉可观一块）。Ollama 一行 `ollama run hf.co/SimeronAI/Marlin-4B --hidethinking`；llama.cpp 需 `>= 1.2.0 (build 13368+)` 才有融合的 `ssm_beta_alpha` 张量，官方示例堆了 `-fa on`、`-ctk/-ctv q8_0`、`--reasoning-budget 512`（对应 B=512）、`--spec-type ngram-simple`（零显存 n-gram 投机）；vLLM 侧用 `--reasoning-parser deepseek_r1`，说明它的思考段格式**复用 DeepSeek-R1 的约定**，不是新协议。

顺手做个自洽性粗算：114.9 tok/s × 2.6 GB ≈ **300 GB/s** 等效权重读取带宽，M4 Max 内存带宽在 500 GB/s 量级，即约一半利用率——与"无非批处理、Q4 权重、有投机解码"这组条件大致吻合（这是我的量级校验，非官方口径）。而表 1 那列 **"4-Bit Size / Est. Decode (100 GB/s)"** 是另一回事：它是按 100 GB/s 假设做的归一化估算，2.6 GB→11.2 s、5.3 GB→40.8 s，比值 3.64 正好对上"3.6× faster than Qwen3.5-9B"。**这一列不是实测**，只回答"如果两条流都被 100 GB/s 卡住谁先跑完"。把它和 M4 Max 的 114.9 tok/s 并排读，很容易被当成两次独立验证——其实只有一次是测量。

---

## 六、局限：作者自己列的和没人验证的

论文摘要最后一句相当坦诚，值得原样引用：**"Fixed slots still saturate on GSM8K and CRUXEval, and Phase 2 overfits on 60 low-resource Greek chains."** 翻成工程语言：**固定槽位会饱和**（GSM8K、CRUXEval 上再加槽位也没用，这与 LiveCodeBench 只有 27.4 对得上）；**Phase 2 在 60 条低资源希腊语链上过拟合**（样本量 60、单一语言，作者主动画了红线）；另有 **unmasked swap 落后 DiscoLoop**，即并非全面碾压。

Marlin-4B-Dory 那张表里还藏着两处折扣：6 项均值 51.8→61.1 的同时，**K=2 平均总 token 从 256.2 涨到 444.2（+73%）**，IFEval 从 74.5 掉到 70.8/71.2，LiveCodeBench 持平在 25.7——**涨幅几乎全在 MATH-500（21.4→70.0）**。这是数学专项强训，不是"全面变强"。

其余是未经第三方复现的风险：仓库只有 5 天、12-29 19:10 UTC 还在"Simplify README charts"，变量仍在动；所有 baseline 分数由同一团队、同一批脚本跑出，Mistral/Devstral 用 `mistral_common` 模板、Gemma 用 `math_verify` 判分——**模板与判分器差异是最经典的跨模型污染源**，作者把脚注写清楚了（这是加分项），但没有独立复现（这只是加分，不是证明）；HF `downloads` 为 0，热度还停在 HN/GitHub 层。

**我的判断**：机制上有真东西——把循环模型的中间态投影回嵌入流形、再以 KV 槽位方式存起来，是对"隐状态被原地覆盖"的一个干净解法，而且"零新增参数"在代码里是真的（复用 `lm_head` 与 `embed_weight`，没有新张量）。数字要打折——"vs Gemma 12B"这个比较不存在，"3.6×"是估算列的比值，能力增量本身只有 +2.6 个点（同尺寸同 harness）。

---

## 七、三个可以带走的判断

1. **KV cache 正在从"缓存"变成"草稿纸"**。过去我们优化 KV 是为了省显存；Marlin 把 KV 当可寻址的寄存器用（`overwrite_register_slots` 就是 O(1) 更新某个槽位）。这个方向和"更长 CoT"是正交的：一个加长度，一个加可写的槽。对推理框架的含义是——**KV 布局、槽位回收、前缀缓存复用策略会变成模型能力的一部分**，不再只是性能参数。
2. **"静默推理"的真正代价是可观测性**。5 个可见 token 意味着审计、拒答、纠错、蒸馏全部失去抓手：你拿不到"它为什么这么答"，只能拿到答案。论文自己也承认槽位会饱和、会在小语料上过拟合——**这是拿可解释性换成本/延迟的明确交易**，在 Agent 里做工具调用校验、在合规场景里做归因时，这笔交易是要付利息的。
3. **小模型战场已经从"参数效率"转到"token 效率"**。Marlin-4B 用 2.6 GB 打了 66.0 的 6 项均值，比它强的模型要么 2 倍内存、要么多 12 个点以上。它不在"最强的 4B"这条赛道上——它在"**每 GB、每输出 token 的得分**"这条赛道上，而且这条赛道目前的评测规范还很粗糙（自选 6 项均值、判分器不统一、baseline 关 thinking）。**看这类项目，先问分母，再看结论。**

---

**参考与数据来源（截至 2026-12-30 08:00 Asia/Shanghai）**

- Hacker News 首页（HN Algolia `front_page`）：《Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s》，420 points / 112 comments，2026-12-29 15:45 UTC
- GitHub API `repos/simeronAI/marlin`：198 stars / 4 forks，created 2026-12-24T13:38:43Z，pushed 2026-12-29T19:10:52Z，license `other/NOASSERTION`；`/contents/LICENSE` 正文为 Apache License 2.0
- arXiv:2612.39723（v1 2026-12-23，v2 2026-12-26）《Marlin: Recurrent KV Memory for Looped Language Models》
- 仓库 README（`raw.githubusercontent.com/simeronAI/marlin/main/README.md`，12-30 抓取）：机制、表 1/2/3、评测协议、Quick Start
- Hugging Face `SimeronAI/Marlin-4B` 模型卡（12-30 抓取）：10 likes、downloads 0、长回答 token 对比、两阶段后训练说明
- 相关前作：[2026-11-22 Inkling 2 Mini 深度拆解](2026-11-22-inkling-2-mini-looped-transformer.md)（循环 Transformer 的另一种路线：架构层面而非 KV 层面）
