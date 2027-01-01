# 大仓状态（STATUS）

> 给人和 agent 的「现在是什么状态」一页纸。接手任何跨仓工作前先读这里，再读 `docs/ARCHITECTURE.md`。
> 最近更新：2027-01-01（Super Loop 的「完成」改为要经环自己的检查——查出假完成的成因并回放验证；顺带查出 12-26～12-30 基准的模型标签不实并已修；见「2027-01-01」一节。上一轮 12-30：做通「给项目设计一次、反复跑、看结果改环」，量了「回合内委派省不省」；见「2026-12-27 晚 ～ 12-30」一节。管线侧：12-27 凌晨两项结构修复上线、issue-keeper 仓去向已定；当晚沙箱执行能力恢复到生产 worker，**已部署、还没拿真实单跑过**，第一次实跑等 jeffkit 点头，见「2026-12-27 晚：沙箱执行能力」一节；tunely#21 那一轮的教训见「2026-12-26」一节）。本页记**结论与入口**；过程与证据在各链接的 issue / PR 里。

## 一句话

派发管线（issue-keeper → plaita console → `self-improve-v2`）自 2026-10-12 全停后，于 **2026-12-25 重启**：先以金丝雀态（仅 tunely、并发 1、手动触发）跑 tunely#22，第三轮 第三轮走通全链路（实现 → 门禁 → 评审 → **直接落主干** `6022bec` → keeper 收尾回评 → 提报方验收关单；评审阶段有一次人工介入，见下）。当前范围 = **tunely 单仓、并发 1、定时派发**（`keeper-dispatch.timer` 每 3 分钟）；今晚只放行 #26、#24 两张小单，其余五张挂 `keeper-ignore` 待 jeffkit 放开；其余 13 个管线仓配额为 0，**没有放量**。Langfuse / ClickHouse 整栈已下线。

**2026-12-26 更新**：tunely 的 #24 / #26 已落地并验收关单；#21 放行后落地了，但带着一处认证回归、验收不通过（见下面「2026-12-26」一节），由此定了规矩：**鉴权、发布链路上的单在评审加强之前不交给管线**。issue-keeper 的金丝雀 #36 **没有通过**：两轮都卡在「实现 agent 等自己派出的子智能体」，各撞一次 30 分钟执行总预算，什么都没落地；过程中还查出 **agent 读得到生产 keeper 的密钥**（issue-keeper#38）。该仓的派发配额已在 14:14 收回为 0，管线回到空转。

**2026-12-27 更新**：管线的两个结构性问题已处理——agent 不再带后台子智能体工具（管线里绕开，根因仍在 recursive），执行总预算从 30 分钟放宽到 2 小时；issue-keeper 仓的去向已定：**继续停派，重开条件是有一个真正的执行边界**（recursive 的 `--sandbox policy` 查过，不是读取边界）。密钥轮换 jeffkit 定了暂时不做。**当晚**把这条边界所需的能力部署到了生产 worker：沙箱执行子系统 + 腾讯云 AGS driver（plaita-nodes PR #25）——**已部署、契约套件真跑通过，但还没有拿一张真实单跑过**；12-28 查实第一次实跑只能是 plaita，等 jeffkit 点头（见「2026-12-27 晚：沙箱执行能力」一节）。管线当前仍是 **tunely 单仓、空转**。

## 什么在跑、什么停着

| 组件 | 位置 | 状态（2026-12-25） | 备注 |
|---|---|---|---|
| plaita console | tcloud_gz `:8323` | 运行，进程加载的是 main `19c3cca`（v0.6.3）；⚠️ VM 检出 12-25 起停在 PR #358 的分支上，下次重启会带上它（见「2026-12-27 晚：沙箱执行能力」一节末） | DB 迁移到 `0004_outbox_drift_count`；前端产物未重建 |
| plaita flow worker | tcloud_gz `plaita-flow-worker@tcg1` | 运行，并发 1，队列 `plaita:flow:queue:v2`，已设开机自启；执行总预算 7200s（drop-in `deadline.conf`，12-27 起）；plaita-nodes `976565c`（含沙箱子系统，四个 driver：ags / docker / krunvm / ssh，12-27 20:28 起） | 拒跑名单 `recursive, ilink-hub, im-agentproc, agentproc, plaita-nodes`（按仓名生效，不分宿主流还是沙箱流）；agent 档案的工具白名单不含后台子智能体（12-27 起）；沙箱路径已部署但未经真实执行 |
| issue-keeper 守护进程 | tcloud_gz `issue-keeper-worker` | 运行，main `6222867` | 派发权在 flow（`pipeline_dispatch_owner: flow`），自身只轮询与收尾 |
| issue-keeper HTTP API | tcloud_gz `:8324` | 运行 | 未改动 |
| 派发触发器 | tcloud_gz `keeper-dispatch.timer` | **运行**（已设开机自启） | 每 3 分钟触发 `keeper-dispatch.service` → `run-keeper-dispatch.sh` |
| schedule service | tcloud_gz `plaita-schedule-service` | **停用** | 定时 flow（值守族）不跑 |
| Langfuse / ClickHouse | tcloud_gz `~/langfuse-v4/` | **已下线** | compose 只剩 postgres + redis；⚠️ 这两个容器寄存 console 与 keeper 的库，**不可 `down -v`、不可删卷** |
| 值守自动化 | Mac（ZCode automation）与 `*.disabled-pipeline-stop-20261012` | **停用** | 10-12 停线时一并停的 duty-escalation / patrol / Mac 本地 keeper，未恢复 |
| 零模型看护 | tcloud_gz cron | 运行 | `watchdog.sh`（keeper 卡轮重启）+ `pipeline_watch.py`（每 10 分钟，四服务拉起 + 读数落盘）+ `cache_warm.py`（每日依赖缓存预热） |
| 心跳巡检 | ZCode automation「每N小时管线心跳巡检」 | 运行 | 有活动时每 3 小时（12-27 00:15 起）；空转期每 12 小时（09:00 / 21:00）。读同一份读数做判读，记录写到 `local/status-live.md`（不入库） |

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

## 2027-01-01：Super Loop「完成要被检查」；基准的模型标签查实不实并已修

jeffkit 令「继续」。`super-loop/` 主干 `a265ea0`（232 个测试过；该仓没有 CI，依据是本地测试与真实模型实跑），三个 PR：

- **假完成是怎么发生的（查实，#14）**。把 12-27～12-30 扇出修复任务 `p1_fanout_calc4` 的 25 次运行从 agent 转录重建最终工作区：6 次假完成里 5 次是同一种机制——leader 记错「哪个函数在哪个文件」并写进子任务描述，worker 把工作区改成与描述一致（函数被写进别的文件，有一次 `rm -rf calc/` 重建），leader 再按自己记错的布局「验证通过」后报完成。没人说谎，是一致的错误图景，而环手里没有一条自己查出的事实。claude CLI 原生的队友工具（`SendMessage` / `ListAgents`）50 次里只出现 5 次、其中 4 次解出，不是主因。
- **完成现在要过两道不经过 agent 信念的检查**（`super_loop/acceptance.py`）。①**工作的形状**：任务树开工时记下工作区「定义了什么」（Python 走 ast，Go/Rust/TS 匹配首行；仓库里由 git 说了算），完成时有定义离开所在文件 / 定义过东西的文件没了 / 原本能解析的文件坏了 → 当场拒绝并把事实告诉 agent（`calc/c.py 不再定义 is_leap（现在定义的是 sign）`）；`LoopSpec.preserve_structure` 默认开。②**项目的检查命令**（`Project.check_command`，如 `pytest -q`）：在干活的目录里由环来跑，根任务完成时不通过就拒绝，命令 / 退出码 / 输出尾进时间线。拒绝理由回到 agent：任务工具协议在回合内，JSON 协议进下一轮。
- **证据**。对那 25 次已录运行离线回放（`python -m bench.replay_workspace`，工具已入库）：22 次可重建，5 次「挪了代码还报完成」全被拒、17 次正确的零误拒。合并后第一次真跑就撞上：**leader 自己**把 `mean` 写进 a.py、`clamp` 写进 b.py，被拒后 8 秒写回原位、隐藏测试 1.0。之后的对照（`p1_fanout_calc4` 三方各 5 次、新任务 `p3_misleading_brief` 两方各 5 次）当天没再撞上、零拒绝——**实跑对照没有量出效果，只记下「没造成伤害」**；量出效果的是回放与那一次。另：Brief 故意说反文件并不会让 Loop 挪代码（leader 都先读了文件），这条记为负结果。
- **顺带查出：12-26～12-30 所有经 agentproc 的基准运行，模型标签不实（#15 修）**。Hub 的 `claude-code` profile 把 `CLAUDE_MODEL` 放在注释行里，agentproc 只传 profile `env` 块里列出的变量——基准设的 `glm-5.3-flash` 从没到过 claude CLI，每次请求写的都是 CLI 默认别名 `claude-sonnet-5`（端点确认是 GLM：open.bigmodel.cn，自报 Z.ai；GLM 把这个别名映射到哪个模型没有记录）。**组间对比（同一模型）仍成立；绝对数字只能说「GLM 默认别名」**，受影响的记录已加更正。这也是默认路径的真缺陷：agent 设了模型也不生效。现在补丁把两行打开、带版本号，基准结果记录每一步请求的模型名（`models`）。合并后在 main 上真跑一次：`models` 记到 `glm-5.3-flash`、解出、72 秒——**#15 之后的数字才真的跑在 glm-5.3-flash 上，与 12-26～12-30 的基线不可直接比**（这次验证的头一回撞了 GLM 的 `[1302]` 速率限制，几分钟后重跑即过）。
- **拿到任务工具的 agent 默认禁用 claude CLI 自己的子智能体工具**（#16：`Agent` / `SendMessage` / `ListAgents` 等）。不经 `task_delegate` 的委派对环不可见——不在树里、不受树界约束、失败不归因。真 CLI 实测：名单传到之后，同样的请求得到「没有 Agent / SendMessage 这两个工具」，而此前同一请求已经派出了一个子智能体。

**教训两条（都写进了记录）**：基准任务的**标题会进 agent 提示词**——我在新任务标题里写了「下面这份 Brief 有两个说反了」，等于剧透，首轮 15 次作废；以及**测量口径要自己核**——「跑的是哪个模型」之前一直是按「我设了什么」写的，不是按「转录里记了什么」。

**待 jeffkit 定**（不变）：`claude` 预设（裸 `claude -p`）是否默认免权限。

## 2026-12-27 晚 ～ 12-30：Super Loop 做通「给项目设计一次、反复跑、看结果改环」

jeffkit 令按设计评估的五步建议实施并合并，又令「有新优化点就继续」。`super-loop/` 主干 `ff81419`（211 个测试过；该仓没有 CI，依据是本地测试与真实模型冒烟）：

- **环是给项目设计一次的**：`Project` 带工作区、约定、绑定的环与任务集，任务进项目就跑项目的环；引擎把每次 agent 调用的节点、会话时间三分与 token 记进运行记录，台账按环版本并排比较。
- **agent 一律经 agentproc 启动，默认走任务工具**。Hub 的 `claude-code` profile 没有 MCP 配置的位置、环境也只有三层，所以用 `agentproc hub install` 取本地副本打补丁（`super_loop/agentproc_profile.py`，上游变了就拒绝打补丁）。两个上游缺口已提：`jeffkit/agentproc#39`（没有 MCP 位置）、`#40`（`--raw` 把失败原因整个丢掉——真实跑时 GLM 的 429 因此被当成永久失败、没有重试；现在用 `--no-stream`）。
- **委派默认在回合内完成**（`delegation_mode: in_turn`；可设 `end_turn`）：`task_delegate` 后 leader 等着，子任务就地跑完把结果交回；任务树有深度 / 数量 / 并发 / 时间四个上限。**量过了**（两个扇出任务 × 各 5 次，`bench/baselines/2026-12-27-fanout-ab`）：回合内委派与「回合结束再唤起」**token 和模型步数一样**（一个常驻会话做的步数正好等于两个冷会话之和），**快约 20 秒**（9 组配对里 7 组更快）；之前「少一次冷启动所以更省」的推断在 token 上是错的。量出的真问题：leader 只拿到「子任务都做完了」时会自己去翻文件、甚至重写 worker 改过的文件（一次 24 步、460 秒）——现在工具返回值直接带每个子任务的结果并明说不要重做，leader 自己的 token 少约 24%，多数运行委派后一步收尾，但没有根除。
- **改环有一道门**：诊断 → 提议 → 在项目任务集上与现版对照回放 → 不差于现版才采纳，可回滚；修复默认只提议、有预算、有记录。
- **真实模型（GLM-5.3-flash）**：工具协议 2 任务×2 模式 4/4 解出，每次 1 次 agent 调用、14–15 秒；整条闭环走通一次（诊断 4 条发现 → 提议 1 个操作 → 回放 2/2 对 2/2 → 采纳为 v2）。**没有证明的**：采纳后的 v2 是否更好（任务集只有 2 个任务各跑 1 次）；各 5 次的规模下，几种委派方式的结果好坏分不出差异，修复型扇出任务上每种方式都偶尔「假完成」。
- 合并时踩的坑：叠放 PR 逐个 squash 合时，合了底层**不要删它的分支**——GitHub 会把叠在上面的 PR 自动关闭且不可重开；#6 因此被关，以 #10 取代。
- 测量时踩的坑：GLM 有 **5 小时用量上限**（429、错误码 1308，到点才重置），一天的实验跑过额后再跑就全是这个错；引擎现在把这类 429 归为「额度用尽」、不重试，错误里带着重置时间。

**待 jeffkit 定**：`claude` 预设（裸 `claude -p`）是否默认免权限。现在默认的 agentproc 路径已是无人值守，这条只影响显式用 `claude` 预设的环。

## 2026-12-27 凌晨：两项结构修复上线；issue-keeper 仓的去向已定

jeffkit 12-26 晚：「C 的密钥轮换暂时不需要，其他的你来决定」。据此做了下面这些，细节在 `local/status-live.md`。

**修复①：管线 agent 不再带后台子智能体。** recursive 0.8.3 的注册表里没有叫 `agent` 的工具，派子智能体走的是 `run_background` / `check_background` 这一对；它只提供白名单旗标 `--allow-tools`（名单外的工具在 run 之前从注册表移除），没有黑名单，也没有等价的环境变量。所以分两步：

- plaita-nodes PR #23（`5673e96`）：`recursive-direct` 执行器把 agent 档案 env 里的 `RECURSIVE_ALLOW_TOOLS` 透传成 `--allow-tools`（与 `RECURSIVE_MODEL` / `RECURSIVE_MAX_STEPS` 同构，run 与 resume 两条路径都受限）。
- VM `~/.plaita/agents.json`：两个 recursive 档案（`glm53-flash`、`deepseek-flash`）各加 20 个工具的白名单。流程定义（源码在 recursive 仓）没有动。

上线前实测（VM 临时目录）：带白名单让模型去派子智能体，它回答「本会话没有 `agent` 工具……没有可委派的工具」，几秒内正常返回。**`recursive tools` 子命令不反映白名单**——它打印的是未过滤的注册表，验证要看真跑的进程参数。

**修复②：执行总预算 30 分钟 → 2 小时。** worker drop-in `/etc/systemd/system/plaita-flow-worker@.service.d/deadline.conf`：`PLAITA_EXECUTION_DEADLINE_SECONDS=7200`。没有往更高抬：已观测的正常运行最长 47 分钟；keeper 给各节点的超时之和是 9300 秒，卡死由节点自己的超时先管；台账里若出现「撞预算线」的运行再凭证据上调。

**第一轮验证：tunely#37**（TS 客户端 UDP 转发，00:16:29 派出，execution `7363ce4e…`）。管线拉起的 recursive 进程已带 `--allow-tools`。结局：00:59:02 completed，全程 **42.5 分钟**——按旧的 30 分钟预算，它会在评审阶段被掐掉。实现分两个会话（第一个 200 步、1193 秒，到单会话步数上限被停；第二个 183 步、953 秒接着做完），门禁通过，评审 340 秒通过；第一次推主干被拒（我在它跑的时候合了一个 dependabot PR，主干前进了），流程自己 rebase、重跑门禁后直推成功（`f57f4e8`，15 个文件，+1083 / −25）。台账里三个会话等子智能体的时间都是 0，工具调用没有 `run_background` / `check_background`。

**已验收关单**：逐条对照四条验收条件都成立——vitest 154 个全过（本机与生产 VM 各跑一遍）、`tsc --noEmit` 通过（VM）、端到端实跑通过（真实 py 服务端 × 真实 TS 客户端，三种载荷往返逐字节一致）、`0x03` 帧的跨语言已知向量与 python 编码逐字节一致。验收时发现三处小瑕疵（CHANGELOG 日期写错、一个未用常量、一处缺换行），PR #50 修。keeper 的收尾回评仍不带提交号（issue-keeper#36 那个问题）。

**issue-keeper 仓的去向：继续停派，重开条件 = 有一个真正的执行边界。** 查过 recursive 自带的沙箱档位，结论是不能拿来当解法：

- `--sandbox policy` **不是读取边界**——只是进程内对 shell 命令串做子串黑名单，路径白名单默认为空，文件系统不受限，命令仍以同一系统用户在宿主上执行（源码自己的注释也说主边界是 OS 级沙箱）。
- `container` / `microvm` 才挡得住，但要非默认的编译特性（发布构建不含），再加本机 Docker 或远端 E2B。
- 仓里有一条现成但没走通的路：沙箱流 `self-improve-v2-sbx`（13 个仓的绑定还指着它）+ plaita-nodes 的沙箱 driver 子系统——后者就是 plaita-nodes PR #4（`feat/sandbox-drivers`，10 月起一直开着没合），main 上的 `_execute_sandboxed` 是缺 driver 的半截。**重开 issue-keeper 的具体门槛 = 这条路在当前 worker 上合入、部署并实跑验证过。**（12-27 晚：合入与部署已做——实际合的是 PR #25 而不是 PR #4，见下一节；**实跑验证还没做**，所以本仓仍不派。）

在边界到位之前，其他仓继续在这台 VM 上跑，接受「agent 读得到生产配置」这个残余风险——依据是 jeffkit 对密钥暴露的判断；**源码仓就是生产系统本体的仓不在此列**。#36 不人工做掉，留作该仓重开时的金丝雀。

**顺手了结的**

- Super Loop 三个 PR 按叠放顺序合入（#3 底分支 → #1 运行台账 → #2 任务工具协议；主干 `a20f631`，129 个测试过）。该仓没有 CI，合并依据只有本地测试。（后续见「2026-12-27 晚 ～ 12-30」一节。）
- tunely dependabot：8 个全绿的 squash 合入（actions/checkout、setup-uv、tokio、toml、@types/node、undici-types、typescript、ws，其中 undici-types 的 #43 与 #47 撞了锁文件、由 dependabot 变基后再合）。合不了的三个都有明确原因：#40（setup-buildx-action）改了 workflow 文件，本机 `gh` 令牌没有 `workflow` 权限，被 GitHub 拒绝；#48（undici 8）要 Node ≥22.19，而 CI 的 TypeScript 作业在 Node 20；#14 / #8（rust 的 rand 0.10、tokio-tungstenite 0.30）编译不过，要专门迁移，不交给自动化。#28 关（被 #48 取代）。合并后主干 CI（test / docker / pypi）全绿。另：管线落地提交触发的 `pypi` 工作流没有发新版本（PyPI 仍是 0.12.0，版本比对门起作用）。
- tunely#33 关单（not planned）：环境问题，不是仓库缺陷——锁定环境单跑 8 次 0 挂，系统 python 下 8 挂 4。
- tunely#23 的事实更正：正文写「PyPI 最新 0.10.0、0.12 无 tag」是错的（当时用本机 pip 查，走的是同步滞后的内网镜像）。官方接口显示 PyPI 0.12.0 于 10-22 上传、`python-v0.12.0` 一直在。`ROLLING_UPGRADE.md` §4.3 按现状修订（PR #49）。
- 心跳改回每 3 小时（有活动期）。

## 2026-12-27 晚：沙箱执行能力恢复到生产 worker（已部署，未实跑；12-28 上午补查）

jeffkit 12-27 晚：「沙箱 + 本机 worker 都恢复」；验证方式选的是「在 VM 上独立跑一遍再合」。结果：沙箱这一半已部署到生产 worker，**还差拿一张真实单跑过**；本机 worker 那一半没动（原因见本节末）。

**生产用的是哪条代码**：生产沙箱流 `self-improve-v2-sbx` 的沙箱注册表项是 `driver: "ags"`（腾讯云 AGS，模板 `ags-agent-stack`）。仓里从 10 月一直开着的 PR #4（`feat/sandbox-drivers`）只有 docker / krunvm / ssh 三个 driver——合了它，生产照样报「driver 未注册」。真正跑过的代码在另一条从没开过 PR 的分支 `feat/ags-driver` 上（PR #4 的超集，再叠了 AGS driver、`SANDBOX_AGENT` 节点、门禁下沉沙箱与生命周期修复，10-13 止）。

**做了什么**

- `feat/ags-driver` 变基到主干后以 **plaita-nodes PR #25**（`976565c`，33 个提交）合入；PR #4 关闭并注明被取代。
- 顺手补了一个缺口：凌晨加的工具白名单（`RECURSIVE_ALLOW_TOOLS` → `--allow-tools`）在两条沙箱路径上没有转发——agent 一进沙箱，档案里剔除的后台子智能体工具就会回来。两处都补了，各带一条行为测试。
- **VM 上独立复验**（临时克隆 + 生产 worker 的 venv）：docker driver 契约 6/6；docker 端到端 2 过 1 跳（跳的是「容器回连宿主 git daemon」，Linux 原生 docker 没有那个主机名；git 数据面在契约套件里另有覆盖且过）；**AGS 契约套件真跑 4 过 2 跳**（跳过是能力差异）；AGS 单测 41 过。
- 部署：`git pull` + editable 重装（只 pull 不会更新 entry point 元数据，worker 会找不到 `SANDBOX_AGENT` 节点类型）+ 重启 worker。20:28 起运行正常，在跑的沙箱数 0。

**对宿主直跑流程的影响**（逐处核过）：`gate.py` 相对原主干纯新增（`sandbox` / `ws_key` 可选字段，填了才走沙箱）；`agent_run.py` 的改动都在 `_execute_sandboxed` 内；`config.py` 只给 cursor 执行器加了模型翻译。

**沙箱流程不用重新发布，keeper 载荷也不用改**：console 上的 `self-improve-v2-sbx` 1.2.0（10-11）比仓里编译产物的最后改动还新；`sbx_spec` / `sbx_wt` 是流程写死在子流程调用里的（13 个门禁子流程 + 10 个 `sandbox_agent` 节点），派沙箱流与宿主流是同一套载荷，区别只在绑定里的 `console_flow_id`。

**AGS 沙箱实探**（用生产模板建实例 → 读环境 → 销毁；12-27 初探、12-28 复探）：约 5 秒建出；`ags-agent-stack` 是 10 月为 plaita 做的 python 镜像——2 核 / 3G、Debian 13、Python 3.12 + pip，PyPI 可达；预装 `recursive 0.8.3` / `agentproc` / `pytest` / `httpx` 等 18 个包；**没有** `node` / `npm` / `pnpm` / `uv` / `cargo` / `gh`，也**没有** `ruff` / `pytest-cov` / plaita 及其依赖。

**还差的一步：拿一张真实单跑过。** 没有派任何东西。12-28 上午把「拿哪张单」查成了可执行的结论：

- **只能是 plaita。** 13 个绑沙箱流的仓里，门禁只依赖 python 的只有 plaita 与 plaita-nodes；其余要 node / npm / pnpm（agently-mail-client、agentproc、argusai、browser-bridge、web-bridge）、uv + pnpm（hitl-mcp、lavs）或 cargo（ilink-hub、im-agentproc、recursive）。而 VM worker 的拒跑名单按**仓名**在领单时生效、不分宿主流还是沙箱流，plaita-nodes 在名单里（Mac worker 停着，名单上的 5 个重仓现在没有 worker）。plaita 现有 8 张可派单；候选 #350（http_callback 的 HTTP 入口，后端 + 测试，验收清楚）或 #347（文档决策页，零运行风险但含生成脚本与 CI 断言）。#345 已有 PR #358 待合，别派。
- **不用为第一次实跑改模板，但要让门禁在沙箱里自己装依赖。** 已发布的沙箱流程里，绑定的 `setup_command` 只在 worker 宿主跑；门禁是 `python3 gate_runner.py --spec … --cwd .` 在沙箱里跑——干净沙箱里没有 ruff / pytest-cov / plaita 的依赖，任何仓的门禁都过不了。做法：把 plaita 的 `tests` 门改成先 `python3 -m pip install -q -e . ruff pytest-cov &&`（keeper 配置里的门命令；`gate_runner` 经 shell 执行，`&&` 可用）。其余仓要上沙箱流得另做镜像（10 月给 recursive 做过带 rust 的 `ags-agent:v4r`，没切上去）。
- **实跑前的三件准备**：①清 keeper 状态里 6 个 10-12 的陈旧在途锚（`~/.issue-keeper/pipeline/plaita-{55,68,69,86,87,88}/`，flow_id 全是沙箱流）；②门禁加安装前缀；③`pipeline_repo_limits[jeffkit/plaita]` 从 0 调到 1，用 `pipeline_priority_issues` 钉单。
- **未证实**：plaita 全量测试（带覆盖率，门限 1800 秒）在 2 核 / 3G 里跑不跑得完——10 月那几单（#86 / #87 / #88）只走到预检就停线了，没验证过。

实跑时要核的三件事：agent 在沙箱里确实带 `--allow-tools`（没有 `run_background`）；门禁子流程在同一沙箱实例、同一棵树上跑完且结果回得来；终态后沙箱被释放（在跑数回到 0）。**issue-keeper 仓的重开门槛仍是这一条**：实跑通过后，才把配额从 0 调到 1、拿 #36 作金丝雀。

**本机 Mac worker（`plaita-worker-mac`）还没恢复**（12-28 核实，更正 12-27 的说法）：路径亲和**不是**障碍——keeper 项目表里的仓路径是 `/Users/kong/projects/...`（10 月 D-0019 的修复仍在），VM 靠软链 `/Users/kong/projects → /home/ubuntu/projects` 同样解析，本机 15 个仓的克隆都在，两端都亲和。本机侧真正差的四项：plaita-nodes 从 `5673e96` 拉到 `976565c` 并 editable 重装进 `plaita/.venv`（否则没有沙箱 driver）；plaita 克隆对齐主干（现在 `14ed4d16`，且有 6 处未提交改动）；`~/.plaita/agents.json` 的两个 recursive 档案补工具白名单（结构修复①没同步到本机）；重新启用 launchd 项。**要 jeffkit 定的只有一件**：本机是否只跑沙箱流——做法是给本机 worker 设 `PLAITA_WORKER_DENY_REPOS=tunely,issue-keeper`，因为这两个仓走宿主流，宿主流的 agent 会以 jeffkit 的用户身份在他本机上跑。

**VM 的 plaita 检出停在一条未合并的分支上**（12-28 发现）：12-25 15:14 从 main 切到 `fix/345-queued-aged-gaps`、15:17 在上面提交了 `adb1f87`（PR #358，未合并）。console 进程是 13:52 启动的，内存里还是 main；worker 12-27 20:28 重启后加载的是这个分支——差异 4 个文件都在 `plaita-console/backend` 与 docs-site，`flow_worker.py` 不导入，所以运行行为与 main 一致。风险是**下次 console 重启会把未合并分支带上线**：合并 #358 后把检出快进回 main，或把检出切回 main。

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

## 当前放行范围（2026-12-27 更新）

`self-improve-v2` 的发布形制是**评审通过、门禁通过后直接落 `main`**，不是开 PR。push main 会刷新 Docker 的 `main` 标签镜像；`pyproject` 版本号变了才发 PyPI（有版本比对门）。所以放进管线 = 允许它无人值守地改主干。

**tunely**：#3、#4、#21、#35 已关（修复分别是 PR #34、#38）；#33 已关（环境问题，12-27）。tunely 现在**没有开放的单**（#37 于 12-27 00:15 放行作结构修复后的第一轮验证，已落地并验收关单）。

**issue-keeper**：**继续停派（配额 0）**。12-26 只放过 #36（P2，收尾回评不带落地提交号）作金丝雀，没过；#16、#21、#22、#28、#29、#30、#36、#38 都挂着。**重开条件 = 有一个真正的执行边界**（见「2026-12-27 凌晨」一节），在那之前不要派这个仓。放行前做过的准备仍然有效：门禁命令钉到部署 venv 并写进仓里的 `AGENTS.md`（issue-keeper PR #37），镜像克隆里 10 月遗留的 12 条管线尝试分支已改名归档到 `archive-stale-20261226/`。这个仓没有 CI，推主干不触发任何东西；keeper 的部署是手工的（到部署目录 `git pull` 后重启服务）。

挂 `keeper-ignore` 的单摘掉标签即恢复派发（issue-keeper 还要先把配额改回 1）；**鉴权、发布链路上的单在评审加强之前不要摘**（理由见上一节）。

```bash
gh issue edit <N> -R jeffkit/tunely --remove-label keeper-ignore   # 放开某一单
```

## 已知未决（按优先级）

**tunely**
- #35（P1）登录限流按 IP 的桶可伪造、反代后全体共用：修复 PR #38（应用层只认连接对端、回环对端跳过来源维度、计数表设上限）。合并后 #21 才能重新验收。
- ~~#33~~ 已关（12-27，not planned）：环境问题——锁定环境不挂，系统 python 下挂；不排期二分。
- #23：发布链 fail-open 已修（PR #36）。正文两处事实 12-27 已更正（PyPI 早已是 0.12.0、`python-v0.12.0` tag 一直在），`docs/ROLLING_UPGRADE.md` §4.3 按现状修订（PR #49）。留给 jeffkit 的只有可选项：PyPI 0.10.0 要不要 yank、rust 0.5.0 要不要补 tag（推 `rust-v*` tag 会触发发布 workflow）。
- ~~#37~~ 已落地并验收关单（12-27，`f57f4e8`）。结局：00:59:02 completed，全程 **42.5 分钟**——按旧的 30 分钟预算，它会在评审阶段被掐掉。实现分两个会话（第一个 200 步、1193 秒，到单会话步数上限被停；第二个 183 步、953 秒接着做完），门禁通过，评审 340 秒通过；第一次推主干被拒（我在它跑的时候合了一个 dependabot PR，主干前进了），流程自己 rebase、重跑门禁后直推成功（`f57f4e8`，15 个文件，+1083 / −25）。台账里三个会话等子智能体的时间都是 0，工具调用没有 `run_background` / `check_background`。

**已验收关单**：逐条对照四条验收条件都成立——vitest 154 个全过（本机与生产 VM 各跑一遍）、`tsc --noEmit` 通过（VM）、端到端实跑通过（真实 py 服务端 × 真实 TS 客户端，三种载荷往返逐字节一致）、`0x03` 帧的跨语言已知向量与 python 编码逐字节一致。验收时发现三处小瑕疵（CHANGELOG 日期写错、一个未用常量、一处缺换行），PR #50 修。keeper 的收尾回评仍不带提交号（issue-keeper#36 那个问题）。

**issue-keeper**
- #38（P1）管线 agent 与生产 keeper 同机同用户，取证时读出了 console 管理密钥的字面值。**12-27 决定**：轮换暂不做（jeffkit）；本仓继续停派，重开条件是有一个真正的执行边界（AGS 沙箱流，或独立系统用户的 worker）。recursive 的 `--sandbox policy` 不是读取边界，不能当解法。
- #36（P2，金丝雀）收尾回评不带落地提交号。**12-26 两轮都没落地**（见「下午」一节）。**12-27 决定：不人工做掉，留作本仓重开时的金丝雀。**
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
- ~~执行总预算是引擎的默认值 30 分钟~~ **已处理（12-27）**：worker drop-in `deadline.conf` 把 `PLAITA_EXECUTION_DEADLINE_SECONDS` 设为 7200。流程自己不声明总预算这一点仍在（源码在 recursive 仓），只是不再卡在 30 分钟。
- **`agent` 子智能体调用没有超时**（强推断，证据见「下午」一节）：子智能体的模型请求不返回时，主 agent 一直等到执行总预算把它掐掉。管线侧已绕开（12-27）：agent 档案的工具白名单剔除 `run_background` / `check_background`（plaita-nodes#23）；根因未证实，仍在 recursive。

**放量前必须面对**
- ~~其余 13 仓仍绑沙箱流，而 worker 不含沙箱 driver~~ → 12-27 晚已恢复沙箱路径（plaita-nodes PR #25，worker 上四个 driver，见「2026-12-27 晚：沙箱执行能力」一节），**但还没拿真实单跑过**；AGS 模板里没有 node / uv / pnpm / cargo，门禁用到这些工具链的仓在沙箱里跑不了；干净沙箱里也没有 ruff / pytest-cov / 各仓自己的依赖——门禁要先在沙箱里装依赖；拒跑名单上的 5 个重仓在本机 worker 恢复前没有 worker。放量到任何一个绑沙箱流的仓之前，先完成一次实跑验证。
- console 上已发布的值守族 flow（`inflight-watch`、`disk-hygiene` 等）普遍早于仓内产物，需重新发布。
- VM 直连 PyPI 只有 ~23KB/s，冷缓存下 `uv sync --locked` 塞不进 preflight 的 900 秒预算；换镜像会破坏 `--locked`（锁文件记录的是官方源）。现靠每日缓存预热规避，首个放量的仓要先手工预热一次（`CACHE_WARM_IGNORE_PAUSED=1 python3 ~/.issue-keeper/cache_warm.py`）。
- plaita 仓有 6 个 2026-10-12 遗留的陈旧在途锚（`console-exec.json`，对应 issue 55 / 68 / 69 / 86 / 87 / 88），放量到 plaita 前要清。
- **agent 的运行环境读不读得到生产凭据**（`~/.issue-keeper/`、`~/.plaita-console/`、`/etc/plaita/`）。现在生产 VM 上的 worker 以生产用户跑 agent，全读得到。12-27 的取舍：其他仓继续在这台 VM 上跑，接受这个残余风险（jeffkit 认为密钥暴露暂时可接受）；源码仓就是生产系统本体的仓（issue-keeper）不在其列。
- 进仓 agent 会照仓内说明文件里的命令自测。放量的仓若说明文件写的是裸 `python` / `pytest`，agent 可能落到系统 python（见「agent 自测陷阱」）——放量前逐仓看一眼说明文件与 `.venv` / `uv` 约定。

**待 jeffkit 拍板**
- **沙箱流程的第一次实跑**：只能是 plaita（理由与候选单见「2026-12-27 晚：沙箱执行能力」一节）——要不要按建议的 #350 / #347 钉单；三件准备（清陈旧在途锚、门禁加安装前缀、配额 0→1）由谁做。跑通之后 issue-keeper 才谈得上重开。
- **本机 Mac worker 是否只跑沙箱流**（用拒跑名单把 tunely / issue-keeper 挡在本机之外）；其余四项准备是纯技术动作。
- **VM 的 plaita 检出**停在 PR #358 的分支上（12-25 起）：下次 console 重启会把未合并分支带上线——合并 #358 后快进回 main，或把检出切回 main。
- issue-keeper 之后放哪个仓；鉴权、发布链路上的单何时恢复无人值守（前提是评审加强，见「2026-12-26」一节）。
- tunely 的几个小决定：PyPI 0.10.0 要不要 yank、rust 0.5.0 要不要补 tag；undici 8（PR #48）要不要把 TS 客户端的 Node 下限抬到 22.19；rust 的 rand 0.10 / tokio-tungstenite 0.30（dependabot #14 / #8）要不要迁。
- VM 用户目录那 81 个包的去留（归属不明；tunely#33 已按环境问题关单，不再有「等定位」的理由）。
- ~~五张 `keeper-ignore` 放不放、super-loop 远端仓与登记~~ → 12-26 已处理（#21 放行后验收不通过；#3 / #4 已关；远端仓 `jeffkit/super-loop` 已建、大仓 PR #20 已合）。
- lavs#24（changesets 发版 PR，合并即发 npm）、ilink-hub#25（与 main 冲突）。
- 是否恢复值守自动化（ZCode 三班 + `*.disabled-pipeline-stop-20261012` 那一组）。
- ~~密钥轮换~~ → 12-27 jeffkit：暂时不需要。密钥暴露的记录仍在（12-25 两次误露；12-26 console 管理密钥被管线 agent 读出发往模型服务商，issue-keeper#38）。
- ~~issue-keeper 仓的派发去向、#36 怎么收~~ → 12-27 已定：继续停派，重开条件 = 真边界；#36 留作金丝雀。
- ~~管线的两个结构性修复~~ → 12-27 已上线（见「2026-12-27 凌晨」一节）。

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
12. agent 有没有子智能体工具。**管线 agent 现在没有了**（12-27 起：agent 档案的工具白名单剔除了 `run_background` / `check_background`）。换 agent 档案、升级 recursive 或新增执行环境后要复核——看真跑的进程参数里有没有 `--allow-tools`，别看 `recursive tools`（它打印的是未过滤的注册表）。盯的时候看到「零文件、零子进程、零 CPU + 一条 ESTABLISHED 连接」，就是在等一个不会回来的请求。
