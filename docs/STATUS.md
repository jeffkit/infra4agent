# 大仓状态（STATUS）

> 给人和 agent 的「现在是什么状态」一页纸。接手任何跨仓工作前先读这里，再读 `docs/ARCHITECTURE.md`。
> 最近更新：2026-12-25（金丝雀结论）。本页记**结论与入口**；过程与证据在各链接的 issue / PR 里。

## 一句话

派发管线（issue-keeper → plaita console → `self-improve-v2`）自 2026-10-12 全停后，于 **2026-12-25 重启为金丝雀态**：只对 tunely 手动派发，其余 13 个管线仓配额为 0。链路已打通到评审节点，但**金丝雀尚未通过**（评审节点被模型限流打断，见下），**没有放量**。Langfuse / ClickHouse 整栈已下线。

## 什么在跑、什么停着

| 组件 | 位置 | 状态（2026-12-25） | 备注 |
|---|---|---|---|
| plaita console | tcloud_gz `:8323` | 运行，main `19c3cca`（v0.6.3） | DB 迁移到 `0004_outbox_drift_count`；前端产物未重建 |
| plaita flow worker | tcloud_gz `plaita-flow-worker@tcg1` | 运行，并发 1，队列 `plaita:flow:queue:v2` | 未设开机自启；拒跑名单 `recursive, ilink-hub, im-agentproc, agentproc, plaita-nodes` |
| issue-keeper 守护进程 | tcloud_gz `issue-keeper-worker` | 运行，main `3b294ee` | 派发权在 flow（`pipeline_dispatch_owner: flow`），自身只轮询与收尾 |
| issue-keeper HTTP API | tcloud_gz `:8324` | 运行 | 未改动 |
| 派发触发器 | tcloud_gz `keeper-dispatch.timer` | **停用** | 金丝雀期间手动触发；金丝雀通过前不启用 |
| schedule service | tcloud_gz `plaita-schedule-service` | **停用** | 定时 flow（值守族）不跑 |
| Langfuse / ClickHouse | tcloud_gz `~/langfuse-v4/` | **已下线** | compose 只剩 postgres + redis；⚠️ 这两个容器寄存 console 与 keeper 的库，**不可 `down -v`、不可删卷** |
| 值守自动化 | Mac（ZCode automation）与 `*.disabled-pipeline-stop-20261012` | **停用** | 10-12 停线时一并停的 duty-escalation / patrol / Mac 本地 keeper，未恢复 |
| 零模型看护 | tcloud_gz cron | 运行 | `watchdog.sh`（keeper 卡轮重启）+ `pipeline_watch.py`（每 10 分钟，四服务拉起 + 读数落盘）+ `cache_warm.py`（每日依赖缓存预热） |
| 心跳巡检 | ZCode automation「每3小时管线心跳巡检」 | 运行 | 读同一份读数做判读，记录写到 `local/status-live.md`（不入库） |

**配置要点**（`tcloud_gz:~/.issue-keeper/config.yaml`，改动前的备份在 `~/backups/pipeline-restart-20261225/`）：
`pipeline_default_agent: glm53-flash`；`pipeline_max_in_flight: 1`；`pipeline_repo_limits` 除 `jeffkit/tunely: 1` 外全为 0；`pipeline_priority_issues` 仍钉着 `jeffkit/tunely#22`；tunely 走宿主流 `self-improve-v2`（其余仓仍绑沙箱流 `self-improve-v2-sbx`）；screener 走 GLM coding 面（通用面报 1113 余额不足）。

## 怎么看实时状态

```bash
ssh tcloud_gz cat ~/.issue-keeper/status/live.txt        # 看护脚本 10 分钟一更的读数（OK / WARN / 是否 PAUSED）
tail -n 40 local/status-live.md                          # 心跳巡检记录（不入库）
ssh tcloud_gz 'tail -n 5 ~/.issue-keeper/keeper.log'     # keeper 轮次
```

`~/.issue-keeper/PAUSED` 存在 = jeffkit 的暂停标记：看护只观测不拉起，心跳只记录。`~/.issue-keeper/pipeline-watch.log` 只在看护脚本记录异常或动作时才会出现。

## 手动派发一次（金丝雀期间的做法）

```bash
# 与 keeper-dispatch.timer 同款入口，只是把白名单收窄到单仓；钉单靠 pipeline_priority_issues
ssh tcloud_gz 'bash ~/.issue-keeper/run-keeper-dispatch.canary-tunely22.sh'
ssh tcloud_gz 'python3 -c "import json;d=json.load(open(\"/home/ubuntu/.issue-keeper/shadow/latest.json\"));print(d[\"dispatch\"][\"dispatched\"], d[\"dispatch\"][\"skipped\"])"`
```

首次真实派发前先用影子模式（`dispatch_repos=[]`）核对「将会派出谁」；关键输出被遮挡时换方式重读，不要凭残缺内容行动。

## 这次重启修掉的东西（2026-12-25）

- **issue-keeper#24**（PR #25）`pipeline_priority_issues` 按单插队自上线起从未生效——`Config` 未建模、排序读不到标记。实机复验：修复后同配置派出的是钉住的那张单。
- **issue-keeper#26**（PR #27）三个编译产物（inflight-watch / disk-hygiene / issue-pipeline）落后源码，三笔修复从未进入运行产物；产物新鲜度测试此前只覆盖 2/10，现覆盖全部。全量 607 passed。
- **门禁契约**：tunely 的 `ts-typecheck` 门命令引用了仓库里从未有过的 `typecheck` 脚本（#30）；argusai 的基线分支指向已不存在的 `develop`。只读审计脚本 `local/bin/gate_contract_audit.py` 现为 45 门 0 漂移。
- 部署拉平：plaita、plaita-nodes、issue-keeper 三仓快进；plaita-nodes 的 editable 安装元数据补齐；console 管理密钥与 keeper 配置同步。
- 速赢：recursive-providers#7、plaita-go#94/#95、tunely 十个 dependabot PR、flowcast#2/#3（废弃声明）。
- 已修未关的单对账：8 张验收关闭，4 张写明余量保持开启。

## 金丝雀（tunely#22）——结论：未通过

选单 `jeffkit/tunely#22`（一行日志修复，用 `pipeline_priority_issues` 钉住）。当天共三次执行：

| 轮次 | execution | 结局 |
|---|---|---|
| 误派 | `df53c460…` | 钉单未生效，按单号派出了 #3；人工取消（→ issue-keeper#24） |
| 第一轮 | `1d6cc855…` | ts-typecheck 门引用不存在的脚本而红，修复 agent 往 `package.json` 加脚本迎合门禁；人工取消（→ #30） |
| 第二轮 | `d612e212…` | 实现 ✓ 门禁 ✓ **评审节点 ✗**（模型接口 429，节点重试 4 次仍失败），未走到发布 |

**已验证打通的环节**：console → 队列 → worker → recursive（glm-5.3-flash）→ 结果落库；`self-improve-v2` 1.0.8 在新版本组合下解析期无代差（9 种节点全注册、100 节点零失败）；preflight setup 热缓存下 4 秒；实现 agent 开工 9 秒即完成修复且改动面正确；python-test 门 488 passed；评审 agent 能正确审读 diff；keeper 收尾（落账、`needs-human` 标签、升级评论）按设计动作。

**第二轮暴露的问题**（按影响排序）：

1. **限流即终局**：评审会话约 16:20 起每次模型调用都返回 429，recursive 自身重试用尽后退出；流程在节点级又重试 4 次（每次新会话第一步即 429），16:25 判 `error`。keeper 随即记 `engine_error`，与第一轮的人工取消拼成「连续 2 次，升级人工」。429 的来源未证实——管线 key 与值守会话是否共用同一订阅额度，无法从指纹比对。
2. **门禁把不相关的门也跑了**（issue-keeper#31，修复待合并）：`gate_runner.changed_files` 在「分支上没有提交」时误退本地 `main`；镜像克隆的本地 `main` 落后 origin/main 22 个提交，于是 rust-test、ts-typecheck 被一行 Python 改动触发。第一轮那条坏门正是这样被拉起的。
3. **升级评论三处失真**（issue-keeper#32 / #33）：worktree 报成旧布局路径并称「不存在」（真实 worktree 连同未提交的修复仍在 `.flowcast/runs/pipeline-22-*/worktree`）；防丢 wip 快照拍在空路径上；错误摘录取的是头截断后的中段，看不出失败节点与重试次数；「节点重试已耗尽」在控制台路径上不被识别。
4. **agent 自测撞工具超时**：recursive 的 Bash 工具默认 300 秒超时，tunely 全量 python 测试约 2–5 分钟。实现 agent 开工 9 秒就改完了，之后 25 分钟在反复重跑 perf 测试（6 次，全部被超时截断），会话最终异常结束、由 keeper 断点续起第二个会话才收尾；评审 agent 同样先跑了一次全量测试白等 5 分钟。旋钮是 `RECURSIVE_SHELL_TIMEOUT_SECS`（或 `~/.recursive/config.toml` 的 `[agent] shell_timeout_secs`），worker 上未设。
5. **工具超时不杀进程树**：三次超时各留下一个孤儿 `pytest`（空闲挂住，CPU 十来秒、存活一小时以上），其中两个已清，评审留下的那个（`pytest python/tests/ -x -q`）仍在。属 recursive 侧，此处只登记。

**当前遗留**：tunely#22 带 `needs-human`；VM 上 `.flowcast/runs/pipeline-22-*/worktree` 与分支 `v2-pipeline-22-*` 仍在（续跑逻辑会继承它）；keeper 的 `pipeline_priority_issues` 仍钉着 #22。

## 已知未决（按优先级）

**issue-keeper**
- #32（P1）控制台路径 engine_error 收尾对 v2 run 失真：worktree 路径是旧布局、防丢快照拍空、错误摘录取中段。
- #28（P1）`.github` 禁改双闸（#11）在现役派发路径上**没有消费者**：`self-improve-v2` 不收 `allow_github_paths`，发布节点直接 `git add -A`。现只剩评审 agent 与人工合并两道闸。
- #30（P1）PRECHECK 不识别「脚本不存在」类契约漂移，坏门禁被当成代码失败送进 fix-loop，agent 会改仓库去迎合门禁。
- #31（P1，修复已写、待合并）gate_runner 在分支无提交时误退本地 base，不相关的门被拉起。
- #33（P2）控制台路径不识别「节点内重试已耗尽」，宿主已判终局的失败被当普通崩溃计连击。
- #29（P2）旧 issue-pipeline flow 的 guard 看不到未跟踪的新文件。
- #22（看门狗自动处置）代码与仓内产物已就位，但 console 上已发布的 `inflight-watch` 仍是旧版，需重新发布后才生效。
- #21（门禁预检）部分通过，余量见单内回评。

**self-improve-v2 / recursive（源码在 recursive 仓，由其 owner 处理；此处只登记）**
- 续跑逻辑会把「零领先的空壳尝试分支」当成半成品继承，导致基线落后 origin/main（已把 tunely 克隆里的 6 条空壳分支改名归档规避）。
- 系统提示词硬编码 cargo 三门自检，对 Rust 不在根目录的仓是误导。
- Bash 工具超时后不杀进程树，留下孤儿测试进程；节点级 4 次重试是即时重试，遇持续数分钟的限流必然耗尽。

**放量前必须面对**
- 其余 13 仓仍绑沙箱流 `self-improve-v2-sbx`，而当前 worker 上的 plaita-nodes（main，v0.8.0）不含沙箱 driver——要么逐仓改走宿主流 `self-improve-v2`，要么先恢复沙箱路径。
- console 上已发布的值守族 flow（`inflight-watch`、`disk-hygiene` 等）普遍早于仓内产物，需重新发布。
- VM 直连 PyPI 只有 ~23KB/s，冷缓存下 `uv sync --locked` 塞不进 preflight 的 900 秒预算；换镜像会破坏 `--locked`（锁文件记录的是官方源）。现靠每日缓存预热规避，首个放量的仓要先手工预热一次（`CACHE_WARM_IGNORE_PAUSED=1 python3 ~/.issue-keeper/cache_warm.py`）。

**待 jeffkit 拍板**
- 金丝雀重跑的时机与前提：#31 修复合并部署、#32/#33 是否先修、429 成因、是否给 worker 设 `RECURSIVE_SHELL_TIMEOUT_SECS`。
- tunely#22 现为 `needs-human`：清掉遗留 worktree 后重跑，还是人工收尾这张单。
- super-loop：创建远端仓 `jeffkit/super-loop`、合并登记分支（本地 bundle 备份在 `~/backups/infra4agent-20261225/`）。
- lavs#24（changesets 发版 PR，合并即发 npm）、ilink-hub#25（与 main 冲突）。
- 是否恢复值守自动化（ZCode 三班 + `*.disabled-pipeline-stop-20261012` 那一组）。
- 放量顺序与范围；tunely 之后下一仓是谁。

## 放量到下一仓的检查清单

1. `local/bin/gate_contract_audit.py` 0 漂移（在 VM 的 issue-keeper 检出下用其 venv 跑）；基线分支在远端存在。
2. 该仓的 setup 与各门命令在 VM 的临时 worktree 里预跑通过；依赖缓存已热（先跑一次 `cache_warm.py`）。
3. `console_flow_id` 指向当前 worker 上能跑的 flow。
4. 镜像克隆里没有遗留的 `v2-pipeline-N-*` / `wip-pipeline-N-*` 空壳分支，也没有带未提交改动的遗留 worktree（两者都会被当半成品续跑）；主克隆 `main` 干净。
5. `pipeline_repo_limits` 从 0 调到 1，用 `pipeline_priority_issues` 钉一张小而明确的单；**首次真实派发前先用影子模式核对「将会派出谁」**。
6. 首单全程盯：preflight → impl → gates → review → 发布 → reaper 收尾回评。坏门禁会让 agent 改仓库迎合门禁（#30），门禁一红先看是契约漂移还是代码问题；带 #31 修复之前，不相关的门也会跑。
7. 收尾后核对 issue 上的升级/收尾评论与实际一致——#32 修好之前，评论里的 worktree 路径与错误摘录不可信，以 `git worktree list` 和 console 的 execution 记录为准。
