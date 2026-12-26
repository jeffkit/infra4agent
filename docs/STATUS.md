# 大仓状态（STATUS）

> 给人和 agent 的「现在是什么状态」一页纸。接手任何跨仓工作前先读这里，再读 `docs/ARCHITECTURE.md`。
> 最近更新：2026-12-26 午后（issue-keeper 金丝雀在跑；tunely#21 那一轮的教训见「2026-12-26」一节）。本页记**结论与入口**；过程与证据在各链接的 issue / PR 里。

## 一句话

派发管线（issue-keeper → plaita console → `self-improve-v2`）自 2026-10-12 全停后，于 **2026-12-25 重启**：先以金丝雀态（仅 tunely、并发 1、手动触发）跑 tunely#22，第三轮 第三轮走通全链路（实现 → 门禁 → 评审 → **直接落主干** `6022bec` → keeper 收尾回评 → 提报方验收关单；评审阶段有一次人工介入，见下）。当前范围 = **tunely 单仓、并发 1、定时派发**（`keeper-dispatch.timer` 每 3 分钟）；今晚只放行 #26、#24 两张小单，其余五张挂 `keeper-ignore` 待 jeffkit 放开；其余 13 个管线仓配额为 0，**没有放量**。Langfuse / ClickHouse 整栈已下线。

**2026-12-26 更新**：tunely 的 #24 / #26 已落地并验收关单；#21 放行后落地了，但带着一处认证回归、验收不通过（见下面「2026-12-26」一节），由此定了规矩：**鉴权、发布链路上的单在评审加强之前不交给管线**。issue-keeper 的金丝雀 #36 **没有通过**：两轮都卡在「实现 agent 等自己派出的子智能体」，各撞一次 30 分钟执行总预算，什么都没落地；过程中还查出 **agent 读得到生产 keeper 的密钥**（issue-keeper#38）。该仓的派发配额已在 14:14 收回为 0，管线回到空转。

## 什么在跑、什么停着

| 组件 | 位置 | 状态（2026-12-25） | 备注 |
|---|---|---|---|
| plaita console | tcloud_gz `:8323` | 运行，main `19c3cca`（v0.6.3） | DB 迁移到 `0004_outbox_drift_count`；前端产物未重建 |
| plaita flow worker | tcloud_gz `plaita-flow-worker@tcg1` | 运行，并发 1，队列 `plaita:flow:queue:v2`，已设开机自启 | 拒跑名单 `recursive, ilink-hub, im-agentproc, agentproc, plaita-nodes` |
| issue-keeper 守护进程 | tcloud_gz `issue-keeper-worker` | 运行，main `6222867` | 派发权在 flow（`pipeline_dispatch_owner: flow`），自身只轮询与收尾 |
| issue-keeper HTTP API | tcloud_gz `:8324` | 运行 | 未改动 |
| 派发触发器 | tcloud_gz `keeper-dispatch.timer` | **运行**（已设开机自启） | 每 3 分钟触发 `keeper-dispatch.service` → `run-keeper-dispatch.sh` |
| schedule service | tcloud_gz `plaita-schedule-service` | **停用** | 定时 flow（值守族）不跑 |
| Langfuse / ClickHouse | tcloud_gz `~/langfuse-v4/` | **已下线** | compose 只剩 postgres + redis；⚠️ 这两个容器寄存 console 与 keeper 的库，**不可 `down -v`、不可删卷** |
| 值守自动化 | Mac（ZCode automation）与 `*.disabled-pipeline-stop-20261012` | **停用** | 10-12 停线时一并停的 duty-escalation / patrol / Mac 本地 keeper，未恢复 |
| 零模型看护 | tcloud_gz cron | 运行 | `watchdog.sh`（keeper 卡轮重启）+ `pipeline_watch.py`（每 10 分钟，四服务拉起 + 读数落盘）+ `cache_warm.py`（每日依赖缓存预热） |
| 心跳巡检 | ZCode automation「每12小时管线心跳巡检」 | 运行 | 空转期每 12 小时（09:00 / 21:00）；管线有活动时改回每 3 小时（jeffkit 12-26 批准）。读同一份读数做判读，记录写到 `local/status-live.md`（不入库） |

**配置要点**（`tcloud_gz:~/.issue-keeper/config.yaml`，改动前的备份在 `~/backups/pipeline-restart-20261225/`）：
`pipeline_default_agent: glm53-flash`；`pipeline_max_in_flight: 1`；`pipeline_repo_limits` 为 `jeffkit/tunely: 1`、`jeffkit/issue-keeper: 0`（12-26 14:14 从 1 收回，见「下午」一节），其余为 0；`pipeline_priority_issues` 仍钉着 `jeffkit/issue-keeper#36`，但该单已挂 `keeper-ignore`；`console_transient_retry_max: 3`（新增：限流 / 网络类瞬态错误的自动重派上限）；tunely 与 issue-keeper 走宿主流 `self-improve-v2`（其余仓仍绑沙箱流 `self-improve-v2-sbx`）；issue-keeper 没有锁文件，它的门禁和自测都用部署 venv（`~/.venvs/issuekeeper/bin/python -m pytest tests/ -q`，全量 644 项约 77 秒）；screener 走 GLM coding 面（通用面报 1113 余额不足）。

**模型额度**：管线用的 GLM key 与 jeffkit 的 ZCode 用量共享额度（jeffkit 12-25 确认，接受）。429 会周期性出现，属既定条件——管线要能扛限流，不要为它换模型。

**agent 命令超时**：recursive 的 Bash 工具超时用默认 300 秒（`~/.recursive/config.toml` 未设）。当日曾抬到 900 秒后撤回，原因见「金丝雀」第三轮第 4 点。

## 怎么看实时状态

```bash
ssh tcloud_gz cat ~/.issue-keeper/status/live.txt        # 看护脚本 10 分钟一更的读数（OK / WARN / 是否 PAUSED）
tail -n 40 local/status-live.md                          # 心跳巡检记录（不入库）
ssh tcloud_gz 'tail -n 5 ~/.issue-keeper/keeper.log'     # keeper 轮次
```

`~/.issue-keeper/PAUSED` 是 jeffkit 的暂停标记：存在时看护只观测不拉起、心跳只记录。该标记已于 12-25 20:02 移到 `~/backups/pipeline-restart-20261225/PAUSED.removed-*`，管线恢复为有人看护下的自动派发。 `~/.issue-keeper/pipeline-watch.log` 只在看护脚本记录异常或动作时才会出现。

## 派发

```bash
# 定时派发由 keeper-dispatch.timer 驱动；要手动补一次，用同一个入口
ssh tcloud_gz 'sudo systemctl start keeper-dispatch.service'
ssh tcloud_gz 'python3 -c "import json;d=json.load(open(\"/home/ubuntu/.issue-keeper/shadow/latest.json\"));print(d[\"dispatch\"][\"dispatched\"], d[\"dispatch\"][\"skipped\"])"
```

核对「将会派出谁」：`ssh tcloud_gz 'bash ~/.issue-keeper/run-keeper-dispatch.shadow.sh'`（纯影子，`dispatch_repos=[]`，零派发）刷新候选判定，再跑只读演练 `ssh tcloud_gz 'python3 ~/.issue-keeper/probes/dispatch_dryrun.py'`。12-25 开闸前这一步拦住了一次：不加标签时下一张就是 #3。关键输出被遮挡时换方式重读，不要凭残缺内容行动。

## 2026-12-26 下午：issue-keeper 金丝雀没过，还露出一个隔离缺口

jeffkit 批准把 issue-keeper 作为下一仓（并发 1、金丝雀 #36「成功收尾的回评不带落地提交号」）。放行前按检查清单核对过，另做了三件事：门禁命令钉到部署在用的解释器并写进 `AGENTS.md`（issue-keeper PR #37）；12 条 10 月遗留的管线尝试分支改名归档；keeper 配置加绑定（带 `triage_notes`「只改源码与测试，不要动部署」与 `review_notes`「失败不得发带『已收尾』语义的回评、路径与密钥打码」）。

| 环节 | 结果 |
|---|---|
| 首轮（13:12:07–13:42:11） | 实现 agent 用 13 分钟取证、写方案、叫两个评审子智能体，13:25 把实现交给一个子智能体后开始等；**撞 30 分钟执行总预算**。时间去向：等模型 456 秒、跑命令 106 秒、**等子智能体 1239 秒**。工作树里只有一份方案文档，没有一行源码改动 |
| 续跑（13:46:26–） | keeper 按预期续跑（第 1 次，断点步进）。续跑的 agent 4 分钟走了 150 步，13:50:33 起又在等一个子智能体，直到 14:16 再撞一次 |
| keeper 的处置 | 14:20:34 落账 `engine_error`，14:20:36 安排 **5 分钟后自动重试**（连续第 1 次，退避 300 秒）。没有让它第三次跑：14:14 已把该仓配额收回为 0，14:21 给 #36 挂了 `keeper-ignore`（keeper 14:21:16「带 opt-out 标签，完全跳过」）；14:27 核实自动重试时刻已过、console 执行数仍是 11、无残留进程。 |
| 验收 / 部署 | 没有东西可验收；VM 上跑的仍是 `6222867`（主干已到 `34e7260`，未部署） |

**两轮的共同特征**：进程零文件写入、零子进程、零 CPU，一条到模型服务商的连接保持 ESTABLISHED——它在等一个不会回来的请求。强推断是 recursive 的 `agent` 子智能体调用没有超时（子智能体的会话记录不在 `~/.recursive` 下，它卡在哪**未证实**）。两次都发生在「实现」这个角色的子智能体上。

**隔离缺口（issue-keeper#38，P1）**：跑 issue-keeper 仓的 worker 就是生产 VM，agent 以生产同用户身份运行。回看它的工具调用：多次 `grep` / `sed` 读 `~/.issue-keeper/config.yaml`，其中第 116 号 `sed -n 620,632p` 打印了 `shadow_console` 段——**`api_key` 是 64 位字面值（第 628 行），console 管理密钥因此进了它的上下文与会话记录，并发往了模型服务商**。它随后想拿这把密钥调 console 接口，提取失败、返回未认证，没有越权访问。配置里字面值的密钥共 3 处（第 605 / 619 / 628 行），其余已是 `${VAR}` 引用。

**处置**：14:14 把 `pipeline_repo_limits` 里 issue-keeper 从 1 改回 0（备份 `config.yaml.before-issue-keeper-pause-*`），keeper worker 已重启，影子核对 `dispatched=[]`；#36、#38 都挂了 `keeper-ignore`。心跳巡检改为每 12 小时。

**两条新规矩**：

1. **放量一个仓之前，先问 agent 在哪台机器、以哪个用户跑，读不读得到生产凭据。** 12-26 放行 issue-keeper 时我核对了门、CI、分支、解释器，漏了这一条。源码仓就是生产系统本体的仓尤其要紧。
2. 模型自己把活转包给子智能体时，子智能体的时间全算在预算里，而引擎和台账都看不到它在做什么——这类卡死的签名是「零文件、零子进程、零 CPU + 一条 ESTABLISHED 连接」，不是「模型慢」。

## 2026-12-26：tunely#21 那一轮与它留下的规矩

jeffkit 12-26 把五张挂起单的去留交给值守判断。逐张读正文并核对主干后只放行了 #21（登录限流 + scrypt 入线程池；其余四张早已实现、要人定取舍、或在管线环境里复现不了）。

| 环节 | 结果 |
|---|---|
| 执行 `296bf70f…`（09:12–09:44） | 实现 1008 秒 → 门禁一次全过 → 评审一次通过 → 直推主干 `2ddf8df` |
| 代码级验收 | **不通过**。①认证回归：被禁用的账号用源码里的固定占位口令能登录（200；改动前 `94ef2ab` 同一请求是 401，两个提交上都实跑对照过）。②按 IP 的限流桶取自可伪造的 `X-Forwarded-For` 首跳 |
| 处置 | ①热修 tunely PR #34（合并为 `cfa0b9e`）；②另提 tunely#35（修复 PR #38）；#21、#35 挂回 `keeper-ignore` |
| 生产 | 没有中招。生产上的 tunely 是 10-01 装的本地构建（0.12.0），进程此后没再重启；管线直落主干不会自动进生产。反过来，#21 的修复生产上也没有 |

**评审为什么没拦住**（落地成功时评审原文不落盘，是从 agent 会话记录里翻出来的）：评审 agent 读完 diff、跑了全量测试，还列出了三条真问题，但全归为「不阻断」；对禁用账号那条分支它的推理是错的。

**留下的规矩**：

1. 鉴权、发布链路上的单，在评审加强之前不交给管线。评审要加强的三点：鉴权改动要求评审**实跑**反向用例（禁用账号、不存在账号）；评审的非阻断备注要带回 issue；给评审一条「什么算阻断」的底线。这三点都在 recursive 仓的流程里，已记到 `local/revive-20261225-notes.md` 的「递给 recursive 线的实证」。
2. 「落地」不等于「通过」：提报方的代码级验收这一步不能省。
3. 生产上要不要跟进（发版、部署）由 jeffkit 定；管线只负责落到主干。

## 这次重启修掉的东西（2026-12-25）

- **issue-keeper#24**（PR #25）`pipeline_priority_issues` 按单插队自上线起从未生效——`Config` 未建模、排序读不到标记。实机复验：修复后同配置派出的是钉住的那张单。
- **issue-keeper#26**（PR #27）三个编译产物（inflight-watch / disk-hygiene / issue-pipeline）落后源码，三笔修复从未进入运行产物；产物新鲜度测试此前只覆盖 2/10，现覆盖全部。
- **issue-keeper#31**（PR #34）gate_runner 在分支无提交时误退本地 `main`，不相关的门被拉起；现按 `origin/<base>` → 本地 `<base>` 回落。生产位实测：同一工作树的改动集由 13 个文件变为 `['python/tunely/server.py']`。
- **issue-keeper#32 / #33**（PR #35）控制台路径的收尾失真：worktree 路径改按 run 目录推导，防丢快照取真实 worktree；错误摘录保留首尾并带 `failed_node` / `node_retries`；识别「节点内重试已耗尽」直接升级而不计连击。**同时新增瞬态错误处理**：限流、5xx、网络连接类失败走退避重派（7 分钟 → 1 小时 → 6 小时，上限 `console_transient_retry_max`），超限才升级人工。全量 644 passed。
- **门禁契约**：tunely 的 `ts-typecheck` 门命令引用了仓库里从未有过的 `typecheck` 脚本（#30）；argusai 的基线分支指向已不存在的 `develop`。只读审计脚本 `local/bin/gate_contract_audit.py` 现为 45 门 0 漂移。
- 部署拉平：plaita、plaita-nodes、issue-keeper 三仓快进；plaita-nodes 的 editable 安装元数据补齐；console 管理密钥与 keeper 配置同步。
- 速赢：recursive-providers#7、plaita-go#94/#95、tunely 十个 dependabot PR、flowcast#2/#3（废弃声明）。
- 已修未关的单对账：8 张验收关闭，4 张写明余量保持开启。
- **tunely#32** `CLAUDE.md` 改为 `uv sync` / `uv run pytest`（背景见「agent 自测陷阱」）。

## 金丝雀（tunely#22）——第三轮通过

选单 `jeffkit/tunely#22`（一行日志修复，用 `pipeline_priority_issues` 钉住）。当天执行：

| 轮次 | execution | 结局 |
|---|---|---|
| 误派 | `df53c460…` | 钉单未生效，按单号派出了 #3；人工取消（→ issue-keeper#24） |
| 第一轮 | `1d6cc855…` | ts-typecheck 门引用不存在的脚本而红，修复 agent 往 `package.json` 加脚本迎合门禁；人工取消（→ #30） |
| 第二轮 | `d612e212…` | 实现 ✓ 门禁 ✓ **评审节点 ✗**（模型接口 429，节点重试 4 次仍失败），未走到发布 |
| 第三轮 | `2207d902…` | 实现 ✓（962s）门禁 ✓（36s）**评审 ✓ → 直接落主干 `6022bec`** → keeper 收尾回评（19:53）→ 提报方代码级验收关单。评审节点 1741s，其中约 25 分钟耗在自测卡死上（见下第 1 点，含一次人工介入） |

**已验证打通的环节**：console → 队列 → worker → recursive（glm-5.3-flash）→ 结果落库；`self-improve-v2` 1.0.8 在新版本组合下解析期无代差（9 种节点全注册、100 节点零失败）；preflight setup 热缓存下 4–6 秒；实现 agent 开工不到一分钟即完成修复，改动面正确（仅 `python/tunely/server.py`）；python-test 门全绿（36–48 秒）；评审 agent 能正确审读 diff；落主干：`land_push` → 主干有新提交时 `land_rebase` 重放并重跑门禁 → `land_push2`；keeper 收尾回评与状态落账（`processed: true`、在途清零）；提报方代码级验收。

**第二轮的问题与处置**：

1. 限流即终局：评审会话每次模型调用都返回 429，节点级 4 次即时重试全部耗尽。→ 已加瞬态错误退避重派（PR #35）；429 来源已由 jeffkit 确认（共享额度）。
2. 门禁把不相关的门也跑了（issue-keeper#31）→ PR #34。
3. 升级评论三处失真（issue-keeper#32 / #33）→ PR #35。

**第三轮暴露的问题**（按影响排序）：

1. **agent 自测陷阱（本轮耗时的大头）**：实现与评审 agent 进仓后都用系统 python 跑全量测试（仓内 `CLAUDE.md` 当时写的就是裸 `pytest`）。VM 系统 python 的用户目录里有一套 2026-10-07 `pip install --user` 装的包，比 tunely `uv.lock` 新（starlette 1.7.0 / anyio 4.15.1 / fastapi 0.142.2，对 0.50.0 / 4.12.1 / 0.128.0）；`tests/test_server_072_version.py` 在该解释器下**间歇卡死**在 `TestClient.__exit__`（单跑 8 次挂 4 次，锁定环境 0 次）。每个卡住的命令要等满工具超时：实现节点 962 秒里约 15 分钟耗在这上面；评审 agent 两次自测卡死（900 秒超时 + 自套的 `timeout 600`），第三次卡死时**人工结束了那个挂死的 pytest 进程**（对 agent 等同超时结果，省了约 13 分钟），它随后自己跑子集、定位到卡死的文件并给出通过结论。**所以第三轮不是纯无人值守的通过**——实现、门禁、落主干、收尾无人干预，评审阶段有人推了一把。
   - 处置：tunely#32 让 `CLAUDE.md` 指向 `uv run pytest`（recursive 自动加载工作目录根部的 `AGENTS.md`，没有则读 `CLAUDE.md`）——属规避；卡死本身是 tunely#33。
   - 用户目录那套包不是管线装的，`~/.local/bin` 的 agentproc / pytest / mutmut / alembic 入口依赖它，**未动**，去留待 jeffkit。
2. **工具超时的报错误导 agent**：超时被写成「transient transport failure — retrying may succeed」，两个 agent 都原样重试卡死的命令。
3. **工具超时不杀进程树**：每次超时留下一个孤儿 `pytest`（空闲挂住）；本轮留下的一个已清。属 recursive 侧，此处只登记。
4. **超时旋钮的一次误判**：第二轮后把 agent 的 Bash 工具超时从 300 秒抬到 900 秒，依据是「全量测试 2–5 分钟」。第三轮证明测试本身只要 36 秒，超时全是第 1 点的卡死，900 秒只是让每次多白等 10 分钟。已恢复默认 300 秒。

**当前遗留**：无。本轮 worktree / 本地分支 / run 目录已清；远端分支 `v2-pipeline-22-1225190247` 是流程自己推的，与早先的 `v2-pipeline-20-*` 一样留着。

## 当前放行范围（2026-12-26 更新）

`self-improve-v2` 的发布形制是**评审通过、门禁通过后直接落 `main`**，不是开 PR。push main 会刷新 Docker 的 `main` 标签镜像；`pyproject` 版本号变了才发 PyPI（有版本比对门）。所以放进管线 = 允许它无人值守地改主干。

**tunely**：#3、#4 已关（早在 09-29 就实现了，当时挂起是因为只看了标题；TS 客户端的 UDP 拆成 #37）。#21、#35 已关（修复分别是 PR #34、PR #38，合并为 `cfa0b9e`、`9194ab3`）。现在挂 `keeper-ignore` 的是 #23、#33、#37。

**issue-keeper**：**已暂停（配额 0）**。12-26 只放过 #36（P2，收尾回评不带落地提交号）作金丝雀，没过；#16、#21、#22、#28、#29、#30、#38 都挂着。在 agent 的运行环境与生产隔离之前不要再派这个仓。放量前按下面「放量到下一仓的检查清单」逐项核对过，另外做了三件事：仓里说明文件的测试命令改成用部署 venv（issue-keeper PR #37）；镜像克隆里 10 月遗留的 12 条管线尝试分支改名归档到 `archive-stale-20261226/`；只读演练确认定时器口径下只会派出 #36。这个仓没有 CI，推主干不触发任何东西；keeper 的部署是手工的（到部署目录 `git pull` 后重启服务）。

挂 `keeper-ignore` 的单摘掉标签即恢复派发（issue-keeper 还要先把配额改回 1）；**鉴权、发布链路上的单在评审加强之前不要摘**（理由见上一节）。

```bash
gh issue edit <N> -R jeffkit/tunely --remove-label keeper-ignore   # 放开某一单
```

## 已知未决（按优先级）

**tunely**
- #35（P1）登录限流按 IP 的桶可伪造、反代后全体共用：修复 PR #38（应用层只认连接对端、回环对端跳过来源维度、计数表设上限）。合并后 #21 才能重新验收。
- #33（P2）`test_server_072_version` 在比 `uv.lock` 新的 starlette / anyio 下间歇卡死在 `TestClient.__exit__`。真实部署收到关停信号时是否同样卡住**未证实**。先在能复现的环境二分出是哪个包的版本差，再决定谁修。
- #23：发布链 fail-open 已修（PR #36）；追溯 tag、PyPI 旧版本是否 yank 待 jeffkit。
- #37：TS 客户端 UDP 支持（从 #4 拆出）。

**issue-keeper**
- #38（P1）管线 agent 与生产 keeper 同机同用户，取证时读出了 console 管理密钥的字面值。要：轮换密钥、3 处字面值改环境变量引用、这个仓改派到隔离的 worker 或另一系统用户。
- #36（P2，金丝雀）收尾回评不带落地提交号。**12-26 两轮都没落地**（见上面「下午」一节），没有可验收的东西；是等管线修好再跑、还是先人工做掉，待定。
- #28（P1）`.github` 禁改双闸（#11）在现役派发路径上**没有消费者**：`self-improve-v2` 不收 `allow_github_paths`，发布节点直接 `git add -A`。现只剩评审 agent 与人工合并两道闸。
- #30（P1）PRECHECK 不识别「脚本不存在」类契约漂移，坏门禁被当成代码失败送进 fix-loop，agent 会改仓库去迎合门禁。
- #29（P2）旧 issue-pipeline flow 的 guard 看不到未跟踪的新文件。
- #22（看门狗自动处置）代码与仓内产物已就位，但 console 上已发布的 `inflight-watch` 仍是旧版，需重新发布后才生效。
- #21（门禁预检）部分通过，余量见单内回评。

**self-improve-v2 / recursive（源码在 recursive 仓，由其 owner 处理；此处只登记）**
- 续跑逻辑会把「零领先的空壳尝试分支」当成半成品继承，导致基线落后 origin/main（已把 tunely 克隆里的 6 条空壳分支改名归档规避）。
- 系统提示词硬编码 cargo 三门自检，对 Rust 不在根目录的仓是误导。
- Bash 工具超时后不杀进程树，留下孤儿测试进程；节点级 4 次重试是即时重试，遇持续数分钟的限流必然耗尽。
- Bash 工具超时的报错标成「瞬态传输失败，重试可能成功」，诱导 agent 重试一个卡死的命令。
- **执行总预算是引擎的默认值 30 分钟**：plaita 在没人显式给超时时补 `execution_deadline_ms=1800000`，`self-improve-v2` 给实现节点配的 7200 秒因此够不着。读代码多的任务（tunely#26 两轮、issue-keeper#36 两轮）都撞在这条线上。
- **`agent` 子智能体调用没有超时**（强推断，证据见上面「下午」一节）：子智能体的模型请求不返回时，主 agent 一直等到执行总预算把它掐掉。

**放量前必须面对**
- 其余 13 仓仍绑沙箱流 `self-improve-v2-sbx`，而当前 worker 上的 plaita-nodes（main，v0.8.0）不含沙箱 driver——要么逐仓改走宿主流 `self-improve-v2`，要么先恢复沙箱路径。
- console 上已发布的值守族 flow（`inflight-watch`、`disk-hygiene` 等）普遍早于仓内产物，需重新发布。
- VM 直连 PyPI 只有 ~23KB/s，冷缓存下 `uv sync --locked` 塞不进 preflight 的 900 秒预算；换镜像会破坏 `--locked`（锁文件记录的是官方源）。现靠每日缓存预热规避，首个放量的仓要先手工预热一次（`CACHE_WARM_IGNORE_PAUSED=1 python3 ~/.issue-keeper/cache_warm.py`）。
- plaita 仓有 6 个 2026-10-12 遗留的陈旧在途锚（`console-exec.json`，对应 issue 55 / 68 / 69 / 86 / 87 / 88），放量到 plaita 前要清。
- **agent 的运行环境读不读得到生产凭据**（`~/.issue-keeper/`、`~/.plaita-console/`、`/etc/plaita/`）。现在生产 VM 上的 worker 以生产用户跑 agent，全读得到。
- 进仓 agent 会照仓内说明文件里的命令自测。放量的仓若说明文件写的是裸 `python` / `pytest`，agent 可能落到系统 python（见「agent 自测陷阱」）——放量前逐仓看一眼说明文件与 `.venv` / `uv` 约定。

**待 jeffkit 拍板**
- issue-keeper 之后放哪个仓；鉴权、发布链路上的单何时恢复无人值守（前提是评审加强，见「2026-12-26」一节）。
- tunely#23 的余项：补哪些追溯 tag、PyPI 旧版本是否 yank。
- VM 用户目录那 81 个包的去留（先留着，等 tunely#33 定位完再清）。
- ~~五张 `keeper-ignore` 放不放、super-loop 远端仓与登记~~ → 12-26 已处理（#21 放行后验收不通过；#3 / #4 已关；远端仓 `jeffkit/super-loop` 已建、大仓 PR #20 已合）。
- lavs#24（changesets 发版 PR，合并即发 npm）、ilink-hub#25（与 main 冲突）。
- 是否恢复值守自动化（ZCode 三班 + `*.disabled-pipeline-stop-20261012` 那一组）。
- **密钥轮换**：12-25 两次误露（console `providers.json` 的 apiKey、`/etc/plaita/secrets.env`，涉及 E2B、GLM、console 管理密钥、Redis 口令）；12-26 console 管理密钥又被管线 agent 读出发往模型服务商（issue-keeper#38）。
- issue-keeper 仓的派发去向（隔离 worker / 另一系统用户），以及 #36 怎么收。
- 管线的两个结构性修复怎么排：`self-improve-v2` 显式设置执行总预算；recursive 的子智能体调用加超时或在管线里禁用子智能体。

## 放量到下一仓的检查清单

1. `local/bin/gate_contract_audit.py` 0 漂移（在 VM 的 issue-keeper 检出下用其 venv 跑）；基线分支在远端存在。
2. 该仓的 setup 与各门命令在 VM 的临时 worktree 里预跑通过；依赖缓存已热（先跑一次 `cache_warm.py`）。
3. `console_flow_id` 指向当前 worker 上能跑的 flow。
4. 镜像克隆里没有遗留的 `v2-pipeline-N-*` / `wip-pipeline-N-*` 空壳分支，也没有带未提交改动的遗留 worktree（两者都会被当半成品续跑）；主克隆 `main` 干净。
5. 仓内说明文件（`AGENTS.md` / `CLAUDE.md`）里的测试命令指向锁定的环境（`uv run` / `.venv`），不是裸 `python` / `pytest`。
6. `pipeline_repo_limits` 从 0 调到 1，用 `pipeline_priority_issues` 钉一张小而明确的单；**首次真实派发前先核对「将会派出谁」**。
7. 首单全程盯：preflight → impl → gates → review → 发布 → reaper 收尾回评。坏门禁会让 agent 改仓库迎合门禁（#30），门禁一红先看是契约漂移还是代码问题。
8. 看清该仓 push main 会触发什么（镜像、发版、部署）——管线直接落主干。
9. 收尾后核对 issue 上的收尾评论与实际是否一致。成功的落主干执行评论里只有 `status=done` 与落地方式，不带提交号，以 `git log origin/main` 和 console 的 execution 记录为准。
10. 盯一下 agent 的自测命令：若出现「同一个命令反复超时」，先查是不是环境陷阱（落到了系统解释器），不要先调超时。
11. **agent 在哪台机器、以哪个用户跑，读不读得到生产凭据**（`~/.issue-keeper/`、`~/.plaita-console/`、`/etc/plaita/`）。读得到就不要派，或者先隔离。源码仓就是生产系统本体的仓尤其要紧。
12. agent 有没有子智能体工具。有的话，它转包出去的时间算在预算里，而引擎和台账看不到子智能体在做什么；盯的时候看到「零文件、零子进程、零 CPU + 一条 ESTABLISHED 连接」，就是在等一个不会回来的请求。
