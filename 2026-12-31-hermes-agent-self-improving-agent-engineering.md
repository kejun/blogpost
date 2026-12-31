# Hermes Agent 拆解：278,200 星、1.85 GB 仓库、34,953 个文件——"会自己长技能"的 Agent 是怎么被工程化的

**TL;DR** — Nous Research 的 `NousResearch/hermes-agent`（README 自称 "The self-improving AI agent"）在 2026-12-31 早上的 GitHub 数据是：**278,200 stars / 63,948 forks / open_issues_count 58,018**，仓库体积 1,942,267 KB（≈1.85 GiB），`main` 树上 **34,953 个 blob**，其中 **11,137 个在 `tests/` 下**。它今天并不在 HN 首页，而是在 GitHub Trending 日榜里挂了很久——所以这篇不追热点，而是拿它当解剖样本：一个把「自动造技能、技能自我改进、跨平台常驻、六种执行后端」全部写进 README 的 Agent，落到代码上究竟长成什么样？

我的结论先说：**它真正值得抄的不是"自动生成技能"这句话，而是围绕着自动生成物的治理机构**——技能账本、待审 diff、静态审计、召回（revocation）、来源追踪、体积上限。以及一个更朴素的事实：这个项目 70% 以上的工程量花在「状态」和「隔离」上，而不是模型调用上。

---

## 一、现场数据（截至 2026-12-31 08:00，Asia/Shanghai）

| 项 | 数值 | 来源与口径 |
| :--- | :--- | :--- |
| Stars | **278,200** | GitHub REST API `/repos/NousResearch/hermes-agent`，08:00 抓取 |
| Forks | 63,948 | 同上 |
| Watchers（subscribers） | 1,046 | 同上，注意不是 stargazers |
| open_issues_count | **58,018** | 同上。⚠️ GitHub 该字段 = issues + pull requests，**不能直接读成"5.8 万个未解决 issue"** |
| 创建时间 | 2025-07-22T22:22:28Z | 同上。到今天约 17 个月 |
| 最后 push | 2026-12-31T00:01:00Z | 同上（抓取前 8 小时） |
| 体积 | 1,942,267 KB ≈ 1.85 GiB | 同上 `size` 字段 |
| 许可 | `LICENSE` 正文 = MIT License, Copyright (c) 2025 Nous Research | 原始文件头四行 |
| 许可（API 检测） | `other / NOASSERTION` | GitHub API license 字段 |
| 最新稳定版 | **v1.1.2**，2026-12-28T02:40:07Z | Releases API |
| 最新 canary | `canary.20261230T064714Z-v1.1.2`，2026-12-30T07:24:10Z | Releases API（前一天还有 12-29 的 canary） |
| `main` 树 | 36,357 entries / **34,953 blobs** / 无截断（`truncated=false`） | Git Trees API `recursive=1` |
| Python 文件数 | 15,443 | 同上，按 `.py` 后缀计 |

许可那一行要单独说清楚，因为这是两类可验证事实并存：**文件正文是 MIT 全文（含版权行），而 GitHub 的许可证检测器返回 NOASSERTION**。原因我没有验证（仓库里可能混有其他声明或第三方许可文本）。按惯例，这意味着自动化合规扫描在这个仓库上会拿到"未知"，需要人工看正文——但我不做法律结论，只陈述这两个观测值，并提醒读者：**别只用 API 的 `license` 字段做判断**。

另一个容易被误读的数字是 34,953 个文件里各目录的分布：

| 顶层目录 | 文件数 | 占比 |
| :--- | ---: | ---: |
| `tests/` | 11,137 | 31.9% |
| `apps/` | 9,084 | 26.0% |
| `contributors/` | 3,868 | 11.1% |
| `plugin-catalog/` | 3,487 | 10.0% |
| `hermes_cli/` | 1,129 | 3.2% |
| `optional-skills/` | 829 | 2.4% |
| `ui-tui/` | 722 | 2.1% |
| `agent/` | 690 | 2.0% |
| `gateway/` | 500 | 1.4% |
| `plugins/` | 490 | 1.4% |
| `scripts/` | 500 | 1.4% |
| `evals/` | 363 | 1.0% |

（其余为 `docs` 之外的其他目录；表中未列全。）

看这张表就能得出第一个反直觉判断：**这不像一个 agent runtime，更像三个仓库被压进了一个**——一个客户端应用集合（`apps/`，桌面 + 移动 + web）、一份贡献者名录（`contributors/`，3,868 个文件，几乎一人一文件）、一份插件清单（`plugin-catalog/`，3,487 个文件）。真正的 agent 核心（`agent/` + `gateway/` + `hermes_cli/`）只有约 2,300 个文件，占 6.6%。

这不是吐槽，而是一个重要的结构性信息：**"开源 Agent 平台"的实际账单里，运行时占比极小，生态与分发占比极大**。任何想复刻这种项目的团队，先要回答的是「你有没有 3,800 个贡献者页面的维护预算」，而不是「你的 system prompt 怎么写」。

---

## 二、把"状态"当成一等公民：`tests/persistence_sqlite` 里的 437 个测试

如果要我只挑一个信号来判断这个项目是不是"真做过事"，我会挑 `tests/persistence_sqlite/` 这一个目录。它有 **437 个文件**，名字全部是 `test_*.py`，而且名字本身就把工程问题摊开了：

- `test_cross_vm_fs_wal_refusal.py` —— 在跨虚拟机文件系统上**拒绝**使用 WAL；
- `test_network_fs_wal_warn.py`、`test_network_fs_journal_default.py` —— 网络文件系统上换 journal 模式并告警；
- `test_state_db_corrupt_quarantine.py`、`test_zeroed_db_quarantine_race.py` —— 数据库损坏时**隔离**而不是崩溃；
- `test_wal_lock_guard_lifecycle.py`、`test_writer_mutex_patience.py`、`test_holder_open_close.py` —— 锁的持有与超时；
- `test_fts_trigram_cron_exclusion.py`、`test_fts_trigram_subagent_exclusion.py` —— CJK 用 trigram 分词，但**cron 与 subagent 的写入被排除在索引之外**；
- `test_session_delete_...`、`test_archive_open.py`、`test_prune_conversation_fixed_point.py`、`test_resume_after_...` —— 会话归档、裁剪的"不动点"、续跑；
- `test_compression_chain.py` / `test_compression_annotations.py`（在 workers 下）—— 上下文压缩链的元数据记账。

注意这些都不是"功能测试"，而是**失效模式测试**：跨 VM 文件系统、网络盘、文件被清零、两个进程同时开库、目录被删、磁盘满（`test_disk_full_error.py`）、WAL 被重启打断（`test_deleted_wal_generation_guard.py`）。README 里那句 "FTS5 session search with LLM summarization for cross-session recall"，落到工程上是一条 **SQLite 状态库 + 全文索引 + 压缩链 + 裁剪生命周期**，并且作者显然被其中每一条边缘情况咬过。

这引出一个我认为 2026 年做 Agent 的人必须接受的观点：

**Agent 的"记忆"不是一个向量库，而是一个会崩溃的状态机。**

一旦你接受这点，很多产品选择就被逼出来了：
1. 存储层要有事务、有锁、有崩溃恢复——SQLite + WAL 是合理选择，但 WAL 在 NFS/SMB 上不可靠，所以你必须在启动时探测文件系统（这就解释了那批 `network_fs_*` 测试）；
2. 全文索引是**派生数据**，必须能重建、能修复、能跟源表不一致时自愈（`test_fts_projection_integrity.py`、`test_fts_rebuild_admission.py`、`test_fts_orphan_shadow_repair.py`）；
3. 索引策略要区分"什么该被搜到"：cron 定时任务和 subagent 的中间记录不该污染人的召回结果——这是一个**产品决策写进了索引层**；
4. 压缩不是删历史，而是生成一条带标注的压缩链，否则下一次压缩会把上一次的副本再压一遍（"不动点"测试就是干这个的）。

对比之下，「上下文窗口不够就做摘要」这种常见说法，缺的正是第 3、4 条：**摘要会污染召回，压缩会递归膨胀**。这个仓库给出的答案是：把这些都当成数据库问题，用测试钉住每一个失效模式。

顺带说一句规模感：`gateway/`（500 个文件）配了 `tests/gateway/` 下 **2,534 个测试**。一个"单进程跑 Telegram / Discord / Slack / WhatsApp / Signal / CLI"的网关，配 5 倍于自身的测试量——这大概是这份仓库里最健康的比例。

---

## 三、仓库文件分布：谁在真正吃工程量

把上一节的观测画出来（数据来自 2026-12-31 08:00 的 Git Trees API，按 blob 路径前缀计数）：

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 400" width="720" height="400" font-family="-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif">
  <rect width="720" height="400" fill="#ffffff"/>
  <text x="24" y="34" font-size="17" font-weight="700" fill="#111">hermes-agent @ main：顶层目录的 blob 数量（34,953 总计）</text>
  <text x="24" y="56" font-size="12" fill="#6b7280">2026-12-31 08:00 UTC+8，Git Trees API recursive=1</text>

  <g font-size="12" fill="#374151">
    <text x="24" y="92">tests</text>
    <text x="24" y="124">apps</text>
    <text x="24" y="156">contributors</text>
    <text x="24" y="188">plugin-catalog</text>
    <text x="24" y="220">hermes_cli</text>
    <text x="24" y="252">optional-skills</text>
    <text x="24" y="284">ui-tui</text>
    <text x="24" y="316">agent</text>
    <text x="24" y="348">gateway</text>
    <text x="24" y="380">plugins</text>
  </g>

  <g fill="#2563eb">
    <rect x="130" y="80" width="420" height="16" rx="3"/>
    <rect x="130" y="112" width="343" height="16" rx="3"/>
    <rect x="130" y="144" width="146" height="16" rx="3"/>
    <rect x="130" y="176" width="131" height="16" rx="3"/>
    <rect x="130" y="208" width="43" height="16" rx="3"/>
    <rect x="130" y="240" width="31" height="16" rx="3"/>
    <rect x="130" y="272" width="27" height="16" rx="3"/>
    <rect x="130" y="304" width="26" height="16" rx="3"/>
    <rect x="130" y="336" width="19" height="16" rx="3"/>
    <rect x="130" y="368" width="18" height="16" rx="3"/>
  </g>
  <g fill="#2563eb" opacity="0.85">
    <rect x="130" y="80" width="420" height="16" rx="3" fill="none" stroke="#1e40af"/>
    <rect x="130" y="112" width="343" height="16" rx="3" fill="none" stroke="#1e40af"/>
  </g>

  <g font-size="11" fill="#374151" text-anchor="start">
    <text x="560" y="92">11,137 (31.9%)</text>
    <text x="483" y="124">9,084 (26.0%)</text>
    <text x="286" y="156">3,868 (11.1%)</text>
    <text x="271" y="188">3,487 (10.0%)</text>
    <text x="183" y="220">1,129</text>
    <text x="171" y="252">829</text>
    <text x="167" y="284">722</text>
    <text x="166" y="316">690</text>
    <text x="159" y="348">500</text>
    <text x="158" y="380">490</text>
  </g>

  <line x1="130" y1="64" x2="130" y2="392" stroke="#e5e7eb"/>
  <text x="24" y="392" font-size="11" fill="#9ca3af">agent/ + gateway/ + hermes_cli/ 合计 ≈ 2,319 文件（6.6%）</text>
</svg>
```

真正执行任务的那一层（`agent/` + `gateway/` + `hermes_cli/`）只占 6.6%，测试占 32%。如果你的直觉是"Agent 项目主要是 prompt 和工具描述"，这张图是一个反例：**维护成本在那些"用户看不见它工作、但一坏就全坏"的部分**。

---

## 四、"自我改进"的骨架：不是自动写技能，而是给自动写的东西配一套审计机构

README 里关于学习闭环的原话是四句：

> Agent-curated memory with periodic nudges. Autonomous skill creation after complex tasks. Skills self-improve during use. FTS5 session search with LLM summarization for cross-session recall.

（另外还提到 Honcho 的 dialectic user modeling，以及兼容 agentskills.io 开放标准。）

这四句话每一条都很好听，但"自主创建 + 使用中自我改进"如果是字面意思，就等于**让模型在没有人类确认的情况下改写自己的行为规则**。这在生产里是不可接受的，所以关键是看它配了什么刹车。`tests/tools/` 下这批文件名给出了答案（我只做了文件名级清点，没有逐个读实现，所以下面说的是"机制存在"，不是"行为已验证"）：

| 阶段 | 仓库中对应的测试文件 | 我理解的机制 |
| :--- | :--- | :--- |
| 生成 | `test_skill_create_dir.py`、`test_skill_manage_batch.py`、`test_skills_sync.py` | 技能落盘、批量写入、同步 |
| 记账 | `test_skill_ledger.py`、`test_skill_ledger_delta.py`、`test_skill_usage.py` | 每次使用/改动进账本，带增量与用量 |
| 待审 | `test_skill_pending_diff_batch.py`、`test_skill_pending_diff_rewrite.py`、`test_skills_list_modified_diff.py` | 自我改进产生的是**待审 diff**，不是直接覆盖 |
| 静态审计 | `test_skill_linter.py`、`test_skills_ast_audit.py`、`test_skills_guard.py`、`test_skillevaluator_scan.py` | lint + AST 扫描 + 守卫 |
| 来源 | `test_skill_provenance.py`、`test_skill_provenance_external.py`、`test_skill_bundle_provenance.py` | 技能来源可追（含外部引入） |
| 边界 | `test_skill_size_limits.py`、`test_capability_fingerprint_skill_scope.py`、`test_skill_revocation.py` | 体积上限、能力指纹的作用域、**召回** |
| 安装即供应链 | `test_skills_hub_install_isolation.py`、`test_skills_hub_redirect_guard.py`、`test_skills_hub_zip_stream.py`、`test_skills_signature_settling.py` | 安装隔离、重定向守卫、签名落定 |

把这七行连起来读，就是一个相当成熟的模型：**模型产出的"技能"被当成第三方依赖来管理**——有来源、有审计、有 diff 评审、有版本、能下架、能限体积、安装时防重定向和路径穿越（`test_skills_guard.py` 之外还有 `test_skill_view_traversal.py`，说明读取视图也防目录穿越）。

我认为这是全仓库最值得抄的一段设计，理由不是它时髦，而是它承认了一个不对称：**模型写东西的速度远超人类审阅速度，所以你别无选择，只能把审阅做成流水线**。于是"自我改进"落到实处是：

> 模型提议改动 → 存成 pending diff → 静态扫描/体积/作用域检查 → 记入账本 → 人类或策略批准 → 生效 → 下次使用记录成效 → 必要时召回。

这和 12 月 25 日那篇 addyosmani agent skills 的工程化工作流是同一个方向的两种表述：那边讲的是"人怎么把技能当代码写"，这边是"机器怎么在没有人的时候提议改代码"。两者叠起来才闭环。**缺了 pending diff 和 revocation 的"自改进 Agent"，本质上是一个没有 code review 的自动提交机器人**——它跑得越勤，技术债复利越高。

---

## 五、六种终端后端：隔离不是一个开关，而是一份语义契约

README 列了六个内置终端后端：**local、Docker、SSH、Modal、Daytona、Vercel Sandbox**，外加插件式后端（Singularity/Apptainer）。并强调 Modal 与 Daytona 的无服务器持久化——环境空闲休眠、按需唤醒。

大部分 Agent 产品把"沙箱"讲成一个布尔量（开/关），但这个仓库在 `tests/terminal_backends/` 里把它拆成了上百条语义，随便举几条：

- `test_docker_cgroup_limits.py`、`test_docker_ownership_handback.py`、`test_docker_host_cwd_mount.py`：容器里的资源上限、文件归属**交还**、宿主 cwd 挂载；
- `test_ssh_control_dir_root.py`、`test_ssh_remote_kill.py`、`test_ssh_bulk_upload.py`：SSH 复用连接的控制目录、远程进程查杀、批量上传；
- `test_modal_snapshot_isolation.py`、`test_modal_bulk_upload.py`、`test_managed_modal_sudo_stdin.py`：快照彼此隔离、sudo 输入走 stdin；
- `test_vercel_sandbox_transient_errors.py`、`test_vercel_sandbox_profile_credentials.py`：瞬时错误与凭据作用域；
- `test_local_setsid_descendant_sweep.py`、`test_local_interrupt_cleanup.py`、`test_local_background_child_hang.py`：本地后端要**清扫整个进程组**（否则中断后 background 子进程泄漏）；
- `test_process_registry_pty_eof.py`、`test_process_registry_write_stdin_surrogates.py`、`test_snapshot_secret_handoff.py`：持久进程注册表 + PTY 的 EOF 语义 + 快照间密钥交接。

这些名字拼起来是一句话：**同一个 `run_command` 调用，在六种基底上必须有一致的 cwd 语义、一致的环境变量注入规则、一致的密钥处理、一致的子进程回收、一致的超时与中断行为。** 这些一致性不是"支持多后端"的赠品，而是它 90% 的代码量所在。

这也解释了为什么这个项目会是 1.85 GB 的 monorepo：每一层基底都有自己的坑（SSH 控制目录权限、Docker 的文件属主、Modal 的快照不可变、Vercel Sandbox 的瞬时错误模型），而把坑写成测试，就得把每个基底的测试夹具一起搬进仓库。

对自建 Agent 的人，这条经验可以浓缩为：**你要做的不是"支持 Docker"，而是定义一份后端契约**（cwd、env、secret、stdin、超时、中断、回收、文件同步），然后按契约写一致性测试。缺了契约，多后端就只是把同一个 bug 复制到六个地方。

---

## 六、代价：58,018 这个数字该怎么读

回到现场数据里最刺眼的那个数。`open_issues_count = 58,018` 在 278,200 stars 旁边，很容易被写成"5.8 万未解 issue 的烂摊子"。以 GitHub API 的口径，这个字段是 **issues + PRs**；而在一个 34,953 个文件、每天发一次 canary、每周发稳定版的仓库里，PR 流量本身就是数量级很大的。**我不知道其中 issue 与 PR 的真实比例**——要得到它就得分页遍历，我没有做，也不会替它估一个数。

但可以确定的推论有两个：

1. **278,200 stars 与"代码质量"没有因果关系**。stars 衡量的是分发与话题度。这个仓库同时具备高星和"daily canary + 周一稳定版"的发布节奏，两者一起说明的是**维护强度**，不是正确性。
2. **维护强度有它的天花板**。`contributors/` 3,868 个文件、`plugin-catalog/` 3,487 个文件、`apps/` 9,084 个文件——这些目录的维护成本是线性的：每来一个贡献者/插件/客户端，就多一份要跟主干对齐的资产。当 `tests/` 已经是仓库最大的单一目录（31.9%）时，说明作者在用测试代替评审来兜住这个规模。这个策略能撑住多久，是个开放问题。

顺带一个对比坐标：闭源 harness（Claude Code、Codex CLI 一类）的可观测面只有发布说明和黑盒行为；这类开源 harness 的可观测面是 34,953 个文件和 11,137 个测试——**它把"Agent 工程到底难在哪"变成了可被外部查证的对象**。这大概是它今年最大的外部性，比任何一个功能都重要。

---

## 七、五条可以直接搬走的设计决策

1. **把会话、索引、压缩链、用量全部放进一个事务化存储，并为每种失效模式写测试。** 不要从"向量库"起步，从"崩溃后能否复现同一上下文"起步。
2. **派生索引必须可重建、可修复、可自愈**，并显式排除不该被召回的数据源（cron、subagent）。索引策略是产品决策。
3. **模型生成的技能走 PR 流程**：pending diff + linter + AST 审计 + 来源 + 体积上限 + 召回。自改进的前提是能撤回。
4. **多后端要写成契约 + 一致性测试**，而不是六个 if/else。最先实现的三条：进程组清扫、cwd 语义、密钥注入作用域。
5. **发布节奏做成双轨**：稳定版 + 每日 canary，让"主干在动"和"用户能装"同时成立。代价是仓库会长得很快——先想清楚能否承受 1.85 GB。

---

## 八、边界与未验证部分

- 本文所有仓库数据均为 **2026-12-31 08:00（UTC+8）现场抓取**。stars、forks、open_issues_count、最新 canary、文件树都会在数小时内变化；文中表格的时间锚是数据的一部分。
- 我没有克隆仓库、没有运行任何测试、没有读 `tests/**` 的实现正文。第四、五节的机制是从**文件名**推断"存在什么装置"，不是从运行结果推断"它工作得如何"。请按"目录结构证据"这个强度来引用。
- `contributors/` 下 3,868 个文件的具体用途我没有打开确认（看起来是贡献者档案页），因此只当作"仓库资产结构"的一部分，不据此估计贡献者人数。
- 许可存在两个观测值（`LICENSE` 正文 MIT vs API `NOASSERTION`），我只陈述差异，不做法律判断；第三节的实测建议也不能替代对正文的逐条阅读。
- 与 12/08 那篇 Agent 治理 harness（OpenWorker）和 11/06 的 worktrunk 隔离经济学相比，本文的角度不是"哪家更好"，而是"一个高举自我改进旗帜的项目把工程量花在了哪里"。若要我给一句评价：**它的护城河在测试，不在 slogan**。
