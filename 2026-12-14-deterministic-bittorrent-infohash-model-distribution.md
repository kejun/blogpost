# 同一个模型，两种 infohash：BitTorrent 内容寻址在开源权重分发上的真问题

> 2026 年 12 月 14 日。Hacker News 首页上出现了一个叫 pirateface 的项目，标题是「Deterministic BitTorrent Infohashes for Open-Weight Models」，截至 2026-12-14 00:01 UTC 拿到 234 分。GitHub 仓库 `pirateface/pirateface_cli`（MIT，2026-10-11 创建，2026-12-13 23:26 UTC 最后一次 push，100 星 / 12 fork）干的是一件听起来很朴素的事：**让两个互相不知道对方存在的工具，把同一个模型目录打包出同一个 infohash。**
>
> 评论区一半人在骂这是「AI 味十足的重新发明轮子」，另一半人在担心它的站点名会惹上 AUP（可接受使用政策）麻烦。两边都有道理，但都绕开了真正的技术问题：当模型权重从几十 MB 变成几百 GB，分发就从「下载」变成了「基础设施」，而基础设施的第一性问题是**身份**——你怎么知道两拨人交换的是同一份字节。
>
> 这篇文章拆它的打包规范（我本地复现了它的测试向量）、它的 DHT 索引设计、它没解决好的地方，以及这件事对做 AI 基础设施的人意味着什么。

---

## 一、被忽略的前提：infohash 不是内容哈希

大部分人把 BitTorrent 的 infohash 当成「文件内容的哈希」。严格说不是。infohash 是 `info` 字典的 bencode 编码的 SHA-1（v1，即 `btih`），或者 SHA-256（v2，即 `btmh`）。而 `info` 字典里除了文件哈希，还塞着一堆**实现者可以自由选择的字段**：

- `piece length`：分块大小，谁定谁算；
- `files` 列表的**顺序**；
- 文件在目录里的**路径表示**；
- BEP 47 的 padding 文件叫什么名字、有几个；
- 是否带 v2 的 `file tree`、`meta version` 是 1 还是 2。

只要两个人在这几项上做了不同选择，**同样的字节会得到不同的 infohash**。而 BitTorrent 的 peer 发现（tracker、DHT、PEX）全部以 infohash 为键：两个 infohash 就是两个互不相通的 swarm，谁也看不见谁的 seeder。

这在 2005 年不是问题——那时一个 torrent 就是一个发布组的产物，一个人打包，其他人下载。但在 2026 年，同一个模型会被至少五类工具打包：Hugging Face 的镜像脚本、公司内部的制品库、社区的 GGUF 量化工具、去中心化索引站、个人自建 seedbox。它们各自用 libtorrent、Transmission、qBittorrent 或自己写的 Python 打包器，**没人规定过 piece size 怎么选**。

结果就是碎片化：一个 992 GB 的模型可能有七个 infohash，每个 swarm 里只有一两个 seeder。P2P 的可用性随 seeder 数线性甚至超线性增长，碎成七份之后，每一份都比完整的一份更接近「死种」。

这就是 pirateface 那份 `PACKING_SPEC.md`（v1）想解决的问题。它的做法不是发明新协议，而是**把协议里留白的地方全部钉死**，钉到「同一份输入 → 逐字节相同的 `info` → 同一个 infohash」。

## 二、规范拆解：六个 key，每一步都是为了让哈希收敛

规范的目标很明确：`info` 字典必须与参考实现（`seed/hybrid.py` @ `e1c7dcc`）的输出**逐字节相同**。为此它做了六件事。

### 2.1 bencode 规范化

bencode 本身有歧义空间：字典 key 必须按字节序排序，整数不能有前导零。规范把这些写死：

- 整数 `i<decimal>e`，禁前导零；
- 字节串 `<length>:<bytes>`，文本按 UTF-8 编码；
- 字典 key 按**原始 UTF-8 字节**字典序排列（不是按 Unicode 码点、不是按 locale）。

第三条是关键。Python 的 `sorted()` 对 str 按码点排序，对含非 ASCII 的 key 与按 UTF-8 字节排序的结果在绝大多数情况下一致（UTF-8 保持码点序），但一旦有人用 `str.lower()` 或归一化做 key，就会分叉。规范用「raw UTF-8 bytes」这句话把口子堵上了。

### 2.2 永远是多文件布局

`info.name` 取目录或 repo 的 basename：`author/model` → `model`，**不是** `author--model`。

然后是那条容易被忽略的规则：**混合 torrent（`meta version: 2`）一律使用多文件布局（`files` + `file tree`），即使只有一个文件，也不使用根级 `length`。**

为什么？因为单文件布局和多文件布局的 `info` 结构不同，哈希必然不同。一个 20 GB 的 GGUF 单文件，如果 A 工具按单文件打包、B 工具按「目录里放一个文件」打包，两者 infohash 就不一样。强制多文件等于强制所有人都走同一条路径——代价是单文件 torrent 稍微大几十字节，收益是消除了一个分叉维度。

### 2.3 路径排序：按组件、按字节

排序键是**逐组件的 UTF-8 字节**，不是拼接后的整串：

```python
key = [part.encode() for part in parts]   # ["a", "b"] -> [b"a", b"b"]
```

规范自己给了反例：整串排序下 `a.txt` 会排在 `a/b` 前面，因为 `.`（0x2E）小于 `/`（0x2F）；逐组件排序下 `a/b` 在前。差别只有一条记录，但足以让整份 `info` 的字节序变化，两个 infohash 就此分家。

这类「看起来吹毛求疵」的规则，正是内容寻址系统里最贵的那部分：**任何一处不确定，都会被哈希放大成全网分裂。**

### 2.4 piece size 只由总大小决定

`piece_length()` 的输入只有一个数：真实文件大小之和（不含 padding）。逻辑是「目标 2000 个 piece」，从 256 KiB 起每翻倍一次，直到总大小除以 piece size 不超过 2000：

```python
BLOCK = 16384
MIN_EXP, MAX_EXP, TARGET_PIECES, MAX_PIECES = 18, 26, 2000, 57_000

def piece_length(total_size):
    exp = MIN_EXP
    while exp < MAX_EXP and total_size / (1 << exp) > TARGET_PIECES:
        exp += 1
    while total_size / (1 << exp) > MAX_PIECES and exp < MAX_EXP + 2:
        exp += 1
    return 1 << exp
```

阶梯长这样：

| piece length | 覆盖的总字节数 | 直观上限 |
| --- | --- | --- |
| 256 KiB | 0 – 524,288,000 | 500 MiB |
| 1 MiB | 1,048,576,001 – 2,097,152,000 | 2,000 MiB |
| 16 MiB | 16,777,216,001 – 33,554,432,000 | 32,000 MiB |
| 64 MiB | 67,108,864,001 – 3,825,205,248,000 | 3,562.5 GiB |
| 256 MiB | 7,650,410,496,001 – 无上限 | — |

两个上限（2000 与 57,000）不是随手写的。57,000 个 piece 乘以「20 字节 v1 SHA-1 + 32 字节 v2 哈希」约 3 MB，正好压在站点对 `.torrent` 上传体积的限制上；而 2000 是下载端 piece 请求与磁盘随机读的平衡点。换句话说，**这条「纯函数」背后是两个工程约束**：torrent 文件不能太大，piece 不能太碎。

### 2.5 BEP 47 padding：为了「每个文件从 piece 边界开始」

v1 的 piece 哈希是对**所有文件拼成的一条连续字节流**做的。如果文件 A 是 100 MiB、piece 是 64 MiB，那么 A 的尾部会和 B 的头部共享一个 piece——这意味着你只想下 B 的时候，必须先下 A 的尾巴。对模型权重这种「一个目录里几十个 shard」的场景，这是致命的：单文件选择性下载会失效。

BEP 47 的解法是给每个文件尾部补零，补到 piece 边界，并按约定生成 pad 条目：

- pad 长度 `pad = (-size) % plen`；
- pad 条目只出现在 `files` 里，**不**出现在 `file tree`（v2 不需要它，v2 每个文件独立建树）；
- 只在文件数 > 1 时启用；单文件 torrent 不补零，最后一块按实际长度哈希。

这里有个值得记录的工程细节。BEP 47 建议 pad 文件名用 `.pad/<length>`（只带长度）。但如果有两个文件需要同样的 padding 长度，路径就重复了。pirateface 的代码注释写得很直白：

> BEP 47 recommends the bare `.pad/<length>`, but two files needing the same padding would then share a path, and Transmission rejects a torrent with duplicate paths (it logs `duplicate path [.pad/135008]`, the add fails with `unrecognized info`); libtorrent 2.1.1 accepts and seeds the same torrent.

于是它选了带序号的 `.pad/<n>-<length>`（n 从 1 开始）。代价是：这**偏离了 libtorrent `create_torrent` 的默认输出**，也就偏离了「和 libtorrent 一致」这个更大的生态目标。规范的处理方式是承认并显式记录——以及那 1.78 GB 的零填充：

Qwen4-35B-A3B-GGUF 的测试向量里，真实文件 992,164,357,110 字节、61 个文件、64 MiB piece。纯数学算是 ⌈992,164,357,110 / 67,108,864⌉ = **14,785** 个 piece；规范里写的是 **14,811** 个，差 26 个 piece。这 26 个 piece 就是 61 个文件按 64 MiB 对齐产生的零填充——大约 **1.78 GB** 的 pad 字节进入了 v1 哈希流。它们不携带信息，但必须被哈希，也必须被校验。

### 2.6 v2 的 merkle 树：每个文件自己的哈希树

BEP 52 的 v2 把「一条哈希流」换成了「每个文件一棵树」，最小单位是 16 KiB 的 block：

- 叶子 = `SHA-256(block)`，最后一块可以短；
- 树用零哈希补齐到 2 的幂，然后 `SHA-256(left || right)` 一路合并到 32 字节根；
- 根写进 `file tree` 的叶子节点（key 为 `""`），空文件不写根；
- 文件大于一个 piece 时，piece 根列表再建一层树，`piece layers[pieces_root]` 存未补齐的 piece 根拼接，**放在 `info` 外面**。

`piece layers` 放在外面是个精细的设计：它不影响 infohash，所以 v1/v2 混合 torrent 的 `info` 可以只有六个 key，而 piece 层的校验数据仍能随 `.torrent` 分发。

混合 torrent 的意义在评论区被问到过——「为什么要 v1/v2 混合？是为了 DHT 吗？」回答是「Yes」。这是个容易忽略的历史包袱：**纯 v2 的 infohash（`btmh`）不在主line DHT 的地址空间里**。主line DHT 的 get_peers 查询键是 20 字节的 SHA-1，而 v2 用 32 字节 SHA-256。只有混合 torrent 才同时拥有 `btih` 和 `btmh`，既能被老客户端和 DHT 找到，又能享受 v2 的每文件 merkle 校验和「按文件下载」。

### 2.7 我复现了它的测试向量

规范给了一段 25 行的离线校验脚本：两个文件（`["a","b"]` = 16385 个 `x`，`["a.txt"]` = `hello`），root name `golden`，piece 256 KiB。我把它原样跑了一遍：

```
442  d43217e5af66216a8e48ce8c10d05fd9d2aa1909
     d32a8c1e6387e894af6f1edea849b007500cd690e549a847f52abc1355b2df98
```

长度 442 字节、两个哈希与规范断言**完全一致**。这是我认为这份规范值得认真读的原因：它给了可执行的测试向量，而不是一段「我们保证确定性」的说明。一个 16385 字节的文件被切成 1 个完整 block 加 1 个 1 字节 block，这个尺寸是刻意选的——它同时覆盖了「最后一块不满」「pad 长度不整齐」「单 piece 内多 block」三种边界。

顺带说，复现过程也暴露了这类规范的真正门槛：你要自己实现 bencode（key 排序、整数格式）、merkle（补齐到 2 的幂）、piece 切分，任何一处写错，得到的都是「看起来像哈希的随机十六进制」。规范把参考实现钉在某个 commit（`e1c7dcc`）上，这个做法是对的，但也意味着**规范的可执行性依赖那一个 Python 文件**——它不是 RFC，它是「以代码为准」的说明文档。

## 三、第二个问题：infohash 确定了，怎么找到它

确定性解决了「同一份字节只有一种身份」，但没解决「我怎么知道这个 repo id 对应哪个 infohash」。这正是所有 P2P 分发的死穴：**内容寻址擅长验证，不擅长发现。**

pirateface 的做法是把「repo id → magnet」做成一条可签名的 DHT 可变记录（BEP 44）：

- key 由 repo id 派生，value 是紧凑 JSON（`{"v":1,"repo":...,"t":[entries]}`），**bencoded 后不超过 1000 字节**——这是 BEP 44 的硬上限；
- 一条记录最多 4 个条目（`_MAX_ENTRIES = 4`），每个条目只保留 `ih`（v1）、`ih2`（v2）、`n`（name）、`sz`、`f`（文件数）、`at`、`note`，name 截到 255 字节、note 截到 80 字节；
- 用 ed25519 签名，读者用 repo id 派生的公钥验签，所以中间节点无法伪造「repo X 的 magnet 是 Y」；
- 每 30 分钟重发一次，因为 **DHT 节点大约 2 小时后会丢弃条目**（代码注释：`_REPUBLISH = 30 * 60  # DHT nodes drop an item after about 2 hours`）。

这条链路把信任从「站点」挪到了「密钥 + DHT」。站点挂了，只要你手上有 repo id 和缓存，仍能从 DHT 解析出 magnet；再退一步，站点每周会把全量 magnet 索引导出成分片（`$PF_CACHE/index/shards/`），离线也能查。

值得强调的是它的校验顺序：下载走 P2P，但**文件在落盘前先和 Hugging Face 的 SHA-256 比对**；HF 不可达时，才退回用 torrent 自己的 piece 哈希。这个顺序是对的——torrent 校验只能保证「你拿到的和打包者打进去的一致」，不能保证「打包者打进去的就是原始权重」。信任根仍然需要 HF 那份指纹。

## 四、真正有意思的设计：per-file swarm

规范之外，README 里有一条默认开启的行为：`--per-file`，**为每个 ≥1 MiB 的文件单独建一个 swarm**。

这个决定比 infohash 确定性更能说明作者理解模型分发的痛点。一个 992 GB 的模型目录有 61 个文件：有人只要 Q4_K_M 那一个 gguf，有人要 tokenizer，有人只缺第 37 个 shard。整目录一个 swarm 时，这些人都得先拿整个 `info` 的文件列表，再去请求自己需要的那几块——协议上支持，但 peer 的「稀有块优先」策略会把带宽摊到没人要的权重上。

拆成 per-file swarm 之后，一个文件一个 infohash，选择性下载变成一等问题：你只加入你需要的那个 swarm，seeder 也只为你需要的文件供种。

代价也很清楚：

| 维度 | 整目录 swarm | per-file swarm |
| --- | --- | --- |
| 选择性下载 | 协议支持，但 peer 策略不友好 | 天然支持 |
| 小文件效率 | 高（一次握手带走所有） | 低（N 个文件 N 次握手、N 份 overhead） |
| 冷启动发现 | 一个 infohash 找全部 | 需要索引层把 N 个 infohash 映射回 repo |
| 部分可用性 | 缺一个 shard 就不可用 | 缺 shard 时其他文件仍可下 |

最后一行是关键：模型目录里 60 个 shard 缺一个，整目录 swarm 就是废的；per-file 之后，缺失被局部化了。这也是为什么它需要第三节那套索引——per-file 把发现成本推给了索引层，索引层必须足够可靠。

顺带提一下它的 Hugging Face 集成：装一个 hook 之后，`transformers`、`diffusers`、`hf download` 的下载请求会先尝试走 swarm，失败或 peer 卡住再回落到 HF（`PF_HF_FIRST=1` 可反转顺序）。这是很务实的落地姿势——不要求用户改代码，也不要求模型发布者配合，只在 HTTP 传输层做一次「旁路」。

从经济角度看，这动了 HF 的成本结构。模型托管的大头从来不是存储，是**出口带宽**：一个 992 GB 的权重被下载一万次，就是 9.9 PB 的流量。P2P 把这份成本摊给愿意供种的用户，HF 退回「权威指纹 + 社交发现」的角色。评论区有人说得很准：「HF 可以继续做参考注册表和社交网络，这个项目负责分发。」这句话既是它的机会，也是它的风险——参考注册表一旦开始对分发收费，这个项目的价值主张会立刻变强。

## 五、最尖锐的批评：确定性 ≠ 规范性

HN 上那条被顶得最高的技术质疑值得完整引用：

> 「把 model card 这类可变元数据包含进来，不正好破坏了规范打包吗？完全相同的权重会被拆成不同 swarm。为什么不把权重、架构、元数据的身份分开？」

这句话打在要害上，而且它区分了两个被我前面混用的词：

- **确定性（deterministic）**：给定同一个目录，任何工具算出同一个 infohash。规范做到了。
- **规范性（canonical）**：给定同一份**权重**，无论附带什么元数据，都映射到同一个身份。规范**没有**做到，也不打算做。

差别在于 `files` 里放什么。`info` 覆盖整个目录的文件列表，所以你在模型目录里改一个 `README.md`、补一个 `chat_template.jinja`，`piece length` 不变但文件列表和 v1 字节流变了，infohash 就变了（注意：`pf submit` 的暂存流程会剔除 dotfile，所以加 `.gitattributes` 未必生效——但这也意味着「同一个目录在不同流程下打包」本身就可能有差异）——而 99.9% 的字节（那几十个 safetensors）完全没动。

这正是规范自己想消灭的分裂，只是换了个触发条件：以前是「不同工具打包不同」，现在是「同一个人改了文档就分裂」。

公平地说，per-file swarm 大幅缓解了这个问题。权重文件的字节没变、路径没变，它自己那个 torrent 的 infohash 就不变；只有那份「整目录周包」会跟着元数据漂移。而且 v2 的每文件 merkle 根本来就提供了「权重级身份」的原语——如果要做得更彻底，正确分层应该是：

1. **权重层**：每个权重文件的 v2 merkle 根（不含 README、不含 config）；
2. **清单层**：一份签名的 manifest，列出「哪些权重根 + 哪些元数据」构成这个 repo 的某个 revision（revision 天然是不可变指针）；
3. **传输层**：torrent 只承载第 1 层，元数据走普通 HTTP 或另一个小 swarm。

这样「改文档」只会产生新的 manifest，不会动权重的 swarm。现在这个设计把三层压进了 `info` 一层，简单、可立即落地，但把可变性带进了本该不可变的地方。这是典型的「先能跑，再分层」，不是错误，但用的人要知道边界在哪。

### 5.1 Unicode 归一化：一个真实存在的分叉源

规范说路径按「原始 UTF-8 字节」排序，但**没有要求做 Unicode NFC 归一化**。评论区有人指出了这一点，我认为这是目前规范里最实际的一个漏洞：

- macOS 的 HFS+ 会把文件名归一化成 NFD（分解形式）；
- 同一份中文/日文/带重音的文件名，在 Linux 上是 NFC、经过老 macOS 拷贝后可能变 NFD；
- 两者字节不同 → 排序不同 → `info` 不同 → infohash 不同。

而模型目录里带非 ASCII 文件名并不罕见（社区上传的 GGUF 常有中文名）。修法很简单：打包输入阶段强制 NFC，检测到非 NFC 直接报错，而不是静默归一化——**静默归一化会让「本地看到的文件名」和「torrent 里的路径」不一致，反而制造新的困惑。**

### 5.2 DHT 指针不提供真实性，这是设计而非疏忽

我读了 `keep/key.py`，实现比想象中更坦诚：

```python
def repo_seed(repo):
    """HKDF-SHA256 (RFC 5869, no salt) of the normalized repo id: the same 32 bytes for everyone."""
```

也就是说，**repo id 的私钥是全网可推导的**：任何知道 `author/model` 的人都能算出同一个 ed25519 密钥对，往同一个 DHT key 写入自己的记录。代码自己的告警写得很清楚：

> `"pointer from the DHT; anyone can write it; your download is checked against this infohash"`

所以这里的签名不是身份认证，只是「格式正确的写入」。真实信任链是：HF 的 SHA-256 指纹 + 站点提供的 witness（`/api/provenance`）交叉印证。这是个合理的取舍（否则要为每个 repo 管理密钥），但如果你以为「有签名 = 可验证发布者」，那就错了。它更像 DNS 而不是 PKI：**指针谁都能改，内容校验兜底。**

## 六、那 HN 说的「AI slop」呢

评论区最狠的一条说：这份规范只是把 BitTorrent 规范重述了一遍，而且写得更差；附带的 Python 脚本「什么也没算，只是下载两个 torrent 然后和硬编码的哈希比对」。

我得说句公道话，也说句不公道的。

**公道的那半**：文档确实有明显的拼装痕迹——章节编号、语气、重复的解释，像是一个人在和模型来回改稿；而且它在讨论进行中提交了 `77ff38d`（维护者自己说「把 HN 的建设性反馈写进文档」）。这种「边被批评边改文档」的节奏，很难让人不怀疑它是 AI 辅助生成的。README 里那些过度解释的句子也确实降低可读性。

**不公道的那半**：测试向量不是「没算东西」。我按那段脚本独立实现并跑通，得到完全一致的 442 字节 `info` 和两个哈希——这恰恰是规范类文档最难伪造的部分。硬编码哈希只有在**别人能复现**时才有价值；不能复现的哈希叫「愿望」。而且 `.pad` 命名与 Transmission 拒绝重复路径那段分析，是真正踩过坑才会写出来的细节，不是从 BEP 里抄得到的。

我的判断标准很简单：**规范的价值在于「照它做能否得到同一个字节序列」，不在于文风。** 按这个标准，它是合格的；按「能否成为生态标准」这个更高的标准，它差得远——没有 RFC 流程、没有多实现互操作测试、没有版本兼容承诺，而且核心参考实现是一个 Python 文件。

## 七、给做 AI 基础设施的人：五条可迁移的经验

不管这个项目最后成不成，它踩的坑对任何做制品分发的人都有用。

**1. 内容寻址系统的身份必须只由内容决定。** 任何「打包参数」进入身份（piece size、排序、pad 命名），都会变成分裂源。如果不能消除参数，就把它变成纯函数，并在文档里给出可执行测试向量。

**2. 不可变层与可变层要尽早分开。** 权重不可变，元数据天天变。把两者塞进同一个哈希，等于让文档更新触发全量重新分发。manifest 模式（内容哈希列表 + 可变指针）几乎是唯一解。

**3. 选择性下载是模型分发的第一需求，不是优化项。** 一个 992 GB 的仓库，用户通常只要其中 4–8 GB。整包 swarm 再快，也快不过「只下我要的」。per-file swarm 的索引成本，比整包传输的浪费便宜。

**4. 信任根不要自己造。** 这个项目没有试图成为权威，它把校验锚定在 HF 的 SHA-256 上，自己只做传输。这是它能被接受的原因之一；反过来，任何声称「我们的哈希就是真相」的 P2P 分发方案，都会在第一次内容争议时失去信任。

**5. 名字是基础设施的一部分。** 「pirate」这个词在个人用户眼里是态度，在企业采购、法务、transit provider 眼里是 AUP 风险清单上的一行。维护者在 HN 上说「这个名字有助于传播」，这可能是真的，但代价是把一整个 ToB 场景关在门外。技术项目命名从来不只是审美问题。

## 八、结论：它解决的是真问题，只是还早

把这件事放回 2026 年的语境：开源权重的体积已经从 7B 的 14 GB 走到 35B-A3B 的 992 GB（GGUF 全量化集），下载一次的成本以小时和几百 GB 流量计；中心化托管的带宽账单在指数增长；而「模型能不能自由流通」正在从技术问题变成政策问题。

在这个背景下，一份「让所有工具打包出同一个 infohash」的规范，价值不在于它现在有多完善，而在于它把问题正确地命名了：**分发的基础是身份，身份的基础是确定性。**

它现在的状态是一个 100 星、12 fork、规范与实现同仓、注释比文档更诚实的早期项目。它有三个明确的缺口（元数据进入身份、Unicode 未归一化、DHT 指针无真实性保证），有一个聪明的设计（per-file swarm），有一个务实的落地姿势（HF hook 旁路 + 指纹校验兜底）。

值不值得用？如果你在跑模型镜像站、内部制品库，或者要给一堆 edge 节点分发权重——**值得读它的规范，不一定要用它的实现**。那 442 字节的测试向量，比任何「去中心化分发」的口号都更有说服力。

---

**参考与数据来源**

- `pirateface/pirateface_cli`，GitHub API 读取于 2026-12-14 00:01 UTC：100 stars、12 forks、MIT、创建于 2026-10-11T15:10:20Z、最后 push 2026-12-13T23:26:07Z
- `docs/PACKING_SPEC.md`（v1）与 `src/pirateface/seed/hybrid.py`（参考实现 `/ @ e1c7dcc`）
- Hacker News 讨论「Deterministic BitTorrent Infohashes for Open-Weight Models」，2026-12-14 00:01 UTC 时 234 分
- BEP 47（padding files）、BEP 44（mutable items）、BEP 52（BitTorrent v2）
- 测试向量由本文作者本地独立实现复现（bencode + merkle + piece 切分），输出 442 字节 `info`，`btih=d43217e5…1909`，`btmh=d32a8c1e…2df98`
- Qwen4-35B-A3B-GGUF 测试向量的 piece 数差异（14,785 → 14,811）为按 BEP 47 规则自行推算，非上游文档给出
