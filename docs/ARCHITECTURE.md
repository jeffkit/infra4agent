# infra4agent 架构文档

> 最后更新：2026-10-23（monarbor 修复/doctor 已入库的再勘误：§2 要点 10、§3 表〔mediaflow 移出登记→plaita-go 入表，同步 mona.yaml〕、§8 张力 12、§9 防漂移机制恢复可执行并接线治理账本；此前口径见 2026-10-08 与 2026-10-01 注记）  
> 维护者：jeffkit  
> 配置源：根目录 `mona.yaml`（子仓清单以该文件为准）

本文记录逻辑大仓 **infra4agent** 对各子项目的定位认知、分层架构与依赖关系，供人类与 AI 助手导航。  
细节以各子仓 `README.md` / `AGENTS.md` / 源码为准；本文只描述**仓与仓之间**的结构。

---

## 1. 大仓是什么

infra4agent 是 **AI Agent 基础设施逻辑大仓**（monarbor 管理）：子仓各自独立 git 仓库，大仓根只追踪 `mona.yaml`、`.gitignore` 与文档，不合并代码树。

目标：把「协议 → 通道 → 运行时 → 编排 → 测试 → 协同」相关项目收拢到同一导航面，方便 AI 与人类理解谁依赖谁、该改哪一仓。

常用命令：

```bash
monarbor list
monarbor status
monarbor clone -b prod
monarbor pull
```

---

## 2. 分层架构

从下到上：共享协议 → 通道 → Agent 运行时 → 编排 → 视图/页面操控 → 测试/分发 → 协同工具。

```mermaid
flowchart TB
  subgraph collab["协同 / 业务应用层"]
    IK["issue-keeper"]
    MF["mediaflow"]
  end

  subgraph test["测试 / 分发层"]
    AM["argusai-marketplace"]
    AA["argusai"]
    AM -->|npx argusai-mcp| AA
  end

  subgraph ui["Agent 视图 / 页面操控层"]
    LAVS["lavs"]
    WB["web-bridge"]
    BB["browser-bridge"]
  end

  subgraph orch["编排层（单轨：plaita 现役 / flowcast 冻结回退）"]
    FC["flowcast"]
    PL["plaita"]
  end

  subgraph runtime["Agent 运行时"]
    REC["recursive"]
    RCP["recursive-providers<br/>（provider 预设目录）"]
    DSH["deepseek-harness<br/>（pristine 上游镜像）"]
    DSLI["dsh-lavs-integration<br/>（DSH 仓外插件集）"]
  end

  subgraph channel["通道层"]
    IH["ilink-hub"]
    IMAP["im-agentproc"]
    HITL["hil-mcp"]
    MAIL["agently-mail-client"]
  end

  subgraph tunnel["公网隧道层"]
    TN["tunely"]
  end

  subgraph shared["共享协议层"]
    AP["agentproc"]
    ILINK["微信 iLink HTTP API<br/>（仓外）"]
  end

  subgraph external["仓外宿主"]
    AS["AgentStudio"]
  end

  FC -->|npm| AP
  FC -->|可选 executor| REC
  RCP -.->|providers.json 启动时拉取| REC
  FC -.->|可选 HITL| HITL
  REC -->|自改 flow| FC
  REC -.->|可选微信代理| IH
  REC -->|E2E| AA
  IH -->|Bridge| AP
  IH --> ILINK
  IH -.->|同源抽出| MAIL
  MAIL -->|npm| AP
  IMAP -->|Rust SDK| AP
  IMAP -.->|虚拟 token 后端 / 同源抽出| IH
  HITL -->|默认可直连| ILINK
  IK -->|CLI| AP
  IK -.->|可选 HitL| HITL
  MAIL -.->|e2e| AA
  PL -.->|E2E| AA
  MF -->|npm| FC
  MF -.->|发布审核 HITL| HITL
  DSLI -->|profile+bundle 仓外挂载| DSH
  DSLI -.->|同源 /lavs RPC + 视图服务| LAVS
  TN -.->|公网暴露 DSH web（crypto@dsht.agentstudio.cc）| DSH
  LAVS -.->|集成宿主| AS
```

### 读图要点

1. **agentproc 是横切共享协议**：通道、编排、协同多条链路在进程边界上汇聚到它（stdin turn / stdout NDJSON）。
2. **编排已单轨收敛到 plaita**（§5.1 / ADR-2026-08-27）：plaita 现役（`@flow` 权威），flowcast 冻结仅存量回退；两者本大仓内**无互依赖**。
3. **通道三件套**（微信 hub / HITL / 邮件）入口不同，常接到 AgentProc 或 iLink。
4. **lavs / web-bridge / browser-bridge 同属「Agent ↔ UI」叙事但路径不同**：lavs 是结构化 View 协议（CLI-first + 独立轻量 Host，v1.1 起以 content-type 为主抽象，支持 pinned/dispatch 双宿主模式）；web-bridge 是注入式 DOM/a11y 操控（Electron/Tauri console），面向本机 Agent 操控桌面 WebView；browser-bridge 是浏览器扩展 + gateway，面向**远程** Agent 经 MCP 操控本地真实浏览器（Chrome/Edge MV3），协议形状与 web-bridge 一致（`{id,method,params}` + `@eN` 引用）。三者互补，互不依赖。
5. **argusai** 横切做 E2E；**marketplace** 只做 Claude Code 侧分发。
6. **im-agentproc 是 agentproc-native 的 IM 桥接运行时**：从 ilink-hub 的 `src/bridge` 抽离，作为虚拟 token 后端连 Hub，把入站 IM 消息路由到 agentproc profile（P0 exec）；当前经 `Transport` trait 已接入 iLink/微信、Telegram、WeCom（智能机器人 WebSocket）、飞书（WebSocket）、Discord（Gateway WebSocket）。Agent 出站投递（文本 + 媒体）通过 im-agentproc 内置的 MCP server（`send_text` / `send_image` / `send_file` / `send_voice`），hub profile 进程通过标准 `mcp_servers` 块连入。
7. **mediaflow 是本大仓唯一的业务应用**：内容生产走 plaita 编排（`plaita_flows/` 8 条 flow 为权威，ADR-2026-08-27 全量迁移；`.flowcast/flows/` 仅回退），发布与互动闭环经 hil-mcp 微信确认；公众号走官方 API 全自动、小红书走 browser 半自动、视频走 MiniMax（后三者为仓外能力）。
8. **deepseek-harness 的集成已转纯插件形态**（[ADR-2026-09-06](./ADR-2026-09-06-dsh-pure-plugin-form.md)）：fork 分支封存；`dsh-lavs-integration` 公开子仓经官方 profile/bundle/dsh.client 机制仓外挂载 LAVS host 适配、原生右侧栏视图 tab（**纯项目作用域**：视图只认会话工作目录下 `.lavs/bundles/`，fs.watch 热更新），零上游文件改动；**已发 npm 裸名五包**——`dsh-bundle-lavs@0.1.1` + `dsh-plugin-{lavs-host,ui-lavs,ui-tasks,lavs-cli}@0.1.0`，`dsh plugin add` 包名直装（web-app 务必用与运行时同版本的显式版本——上游 dsh-web-app 的 latest 标签停在 0.0.x 会被兼容门拒）；headless `--resume` runner 已退役（上游 ≥0.1.6 原生 `--session-id` adopt + `--json` 取代）；agent 工具面收敛为 `lavs` CLI + Skill，常驻工具改 opt-in；ui-tasks（Tasks tab）已移植到 0.1.7-rc.2 正式 API 并**随 `dsh-bundle-lavs@0.1.1` 发布**。
9. **tunely 是唯一的公网隧道**：内网客户端主动拨出 WebSocket（不开入站端口），字节级透传 TCP 流量——HTTP/WebSocket/SSE 全部原样穿过（注意：tunely 自身文档未显式声明「Host/Origin 不改写」，HTTP 面 rust/README 写明剥离 hop-by-hop 头；TCP 面 0.11 起为纯字节流、无头语义可改）。Python 服务端（API 管理面 + `tcp_listen_port` 裸 TCP 出口两种形态）+ Python/TypeScript/Rust 三客户端（Rust 单二进制零运行时）。当前部署：crypto 上 9080 出口固定转发 `dsh` 隧道，暴露本机 DSH web。
10. **monarbor 既是管理本仓的工具，也是本仓子仓**：它按 `mona.yaml` 管理全部子仓，因此自身也登记进来（`monarbor/`）就地迭代——工具缺陷与被它管理的仓同仓可见，避免"工具问题只能靠 `pip install` 的外部版本解决"。嵌套扫描的软链环崩溃（`monarbor list` 的 ENAMETOOLONG，缺陷 A/B）**已于 2026-10-23 修复入库**（子仓 `main` `756a08a`：不跟随软链/剪枝/深度上限 + `list_repos` 传排除集 + 8 个回归测试 + `doctor` 命令）；**PyPI 0.4.0 仍是旧版**，从 PyPI 安装的用户请避开 `monarbor list` 或改从子仓路径 `pipx install ./monarbor`（[MONARBOR_NOTES.md](./MONARBOR_NOTES.md)）。

---

## 3. 子项目一览

| 路径 | 名称 | 一句话定位 | 角色层 |
|------|------|------------|--------|
| `agentproc` | AgentProc | 桥接消息平台与 Agent CLI 的最小进程协议 + SDK + Profile Hub | 共享协议 |
| `ilink-hub` | iLink Hub | 微信 ClawBot iLink 多路复用与 Bridge | 通道（微信） |
| `im-agentproc` | IM-AgentProc | 从 ilink-hub 抽离的 IM→AgentProc 桥接运行时（iLink/微信、Telegram、WeCom、飞书、Discord → agentproc profile） | 通道（IM 桥接） |
| `hil-mcp` | hitl-mcp | 关键操作前经微信/企微向人确认的 HITL MCP | 通道（人机确认） |
| `agently-mail-client` | Agently Mail | 邮箱 → AgentProc → 自动回复 | 通道（邮件） |
| `recursive` | Recursive | Rust ReAct 编码 Agent（HTTP/MCP/TUI/微信） | Agent 运行时 |
| `recursive-providers` | Recursive Providers | recursive 的 LLM provider 预设目录：providers.json 单一事实源（模型/端点/上下文窗口/定价），agent 启动时自动拉取 | Agent 运行时（配套数据） |
| `flowcast` | Flowcast | Node workflow：断点续跑、HITL、多 CLI、L3 codegen（曾用名 flowx） | 编排（Agent/CLI 向） |
| `plaita` | Plaita | Python 逻辑编排运行时（JSON/@flow；曾用路径 loki/pyloki） | 编排（流程引擎向） |

| `plaita-go` | plaita-go | plaita 的 Golang 引擎 + worker 运行时：flow 引擎、表达式求值（与 Python 版语义 golden 对齐）、部署 IR 契约层（fail-closed 拒载） | 编排（流程引擎向） |
| `plaita-rs` | plaita-rs | plaita 的 Rust 版引擎 + IR 解析（仅运行时，无 worker） | 编排（流程引擎向） |
| `lavs` | LAVS | CLI-first 结构化 View 协议：content-type 为主抽象，view bundle 可跨 Agent 复用，配独立轻量 Host 渲染；含 TS/Py SDK | Agent 视图 |
| `web-bridge` | web-bridge | 注入式 DOM/a11y 桥：MCP/CLI 操控桌面 WebView 页面 | 页面操控 |
| `browser-bridge` | browser-bridge | MV3 扩展（Chromium+Firefox）+ MCP gateway：远程 Agent 操控本地真实浏览器；serve/mcp/relay 三部署形态，多浏览器 browserId 路由 | 页面操控 |
| `tunely` | Tunely | WebSocket 反向代理隧道：内网服务经公网 HTTPS 可达；Py 服务端 + Py/TS/Rust 客户端（Rust 单二进制） | 公网隧道 |
| `argusai` | ArgusAI | YAML 驱动 Docker E2E + `argusai-mcp` | 测试 |
| `argusai-marketplace` | ArgusAI Marketplace | Claude Code Plugin，拉起 `argusai-mcp` | 测试分发 |
| `issue-keeper` | Issue Keeper | 监控 issue → screener → agentproc → 写回评论 | 协同工具 |
| `deepseek-harness` | DeepSeek Harness | 上游 pristine 镜像（master 跟随 upstream，不改源码）；历史 fork 改造封存于 feat/headless-resume，集成物在 `dsh-lavs-integration` 纯插件形态 | Agent 运行时 |
| `dsh-lavs-integration` | dsh-lavs-integration | DSH 仓外插件集：LAVS host 适配 + 原生右栏视图 tab（纯项目作用域）+ Tasks tab + `lavs` CLI/Skill，经官方 profile+bundle 挂载，零上游改动 | Agent 运行时（DSH 插件） |
| `plaita-nodes` | plaita-nodes | plaita 通用节点集（22 节点）：Agent/LLM/决策原子（agentrun/llm/decision）· 流程控制（gate/rate_limit/report/hitl/hitl_await）· 出害口（github_comment/git_publish/notify/writefile/parse_json）· 凭据化连接器（api_request/generic_webhook/sql_query/email_send + IM webhook×4） | 编排插件（节点层） |
| `monarbor` | Monarbor | **本大仓自身的命令行工具**：一个 `mona.yaml` 管全部子仓（list/status/clone/pull/exec/checkout/add）；嵌套扫描加固与 `doctor` 文档断言命令已入库（`756a08a`），nightly 部署单元见仓内 `deploy/` | 大仓工具（管理本仓自身） |
| `hollow` | Hollow | AI 同僚的树洞：不属于工作管线的 MCP 心灵驿站（whisper/listen/rest/forget 四工具 + 人读 CLI；PyPI hollow-mcp / npm treehole-mcp-server@2 双渠道，`~/.hollow/whispers.jsonl` 单一数据契约） | 协同（非管线） |
| `super-loop` | Super Loop | 任务驱动的多 Agent 协同调度系统：给一个 Project 把 Loop 设计一次、任务反复跑。Task 时间线是唯一协同界面，agent 只能经任务工具（MCP，由任务中心校验）推进 Task；single/mesh/leader 三形态、嵌套串/并行，委派默认在 agent 回合内完成（`delegation_mode` 可改为回合结束再唤起），任务树有深度/数量/并发/时间上限；**完成要经环自己的检查**（开工时记下工作区定义了什么，定义被挪走 / 文件被删就拒绝完成；项目可声明检查命令由环来跑）；拿到任务工具的 agent 不用 CLI 自带的子智能体工具；Supervisor 看多次运行的台账诊断 Loop，改动经项目任务集回放、不差于现版才采纳。flow 形态已冻结（工作流走 plaita）。agent 一律经 `agentproc` 启动（Hub `claude-code` profile 的本地补丁副本才能挂 MCP：`super_loop/agentproc_profile.py`，缺口见 jeffkit/agentproc#39、#40）。 | 编排 / 协同 |

---

## 4. 依赖关系

关系强度分三档：**硬依赖**（包/核心 CLI）、**协议或可选调用**、**文档/同生态**。

### 4.1 硬依赖

| 边 | 说明 | 典型证据 |
|----|------|----------|
| `argusai-marketplace → argusai` | 分发并 `npx argusai-mcp` | marketplace `.mcp.json` |
| `flowcast → agentproc` | npm 依赖 + executor adapter | `flowcast/package.json` |
| `agently-mail-client → agentproc` | npm 依赖 + dispatcher | `package.json` / `src/dispatcher.js` |
| `issue-keeper → agentproc` | 主链路 spawn CLI（非 Python 包依赖） | `issue_keeper/profile.py` |
| `recursive/.dev/flows → flowcast` | 自改/开发 flow | `.dev/flows/package.json` |
| `recursive/e2e → argusai` | E2E plugins（npm 语义版本依赖 `argusai-core ^0.14.2`；早期 `file:` 相对布局已移除） | `e2e/plugins/package.json` |
| `im-agentproc → agentproc` | Rust crate 硬依赖（crates.io 0.11，非 git rev pin） | `im-agentproc/Cargo.toml` |
| `mediaflow → flowcast` | npm 依赖 `file:../flowcast`；所有 flow 经 `flowcast run` 驱动 | `mediaflow/package.json` |
| `dsh-lavs-integration → deepseek-harness` | `@deepseek-ai/dsh-*` peer 锚 `^0.1.7-rc.2`（dsh 兼容门安装前预检），类型为根 devDeps 精确锁 npm 包；已发 npm（裸名五包：`dsh-bundle-lavs@0.1.1` + `dsh-plugin-{lavs-host,ui-lavs,ui-tasks,lavs-cli}@0.1.0`，`dsh plugin add` 包名直装），开发期 tarball/`file:` 挂载 | `bundles/lavs/cordis.patch.yml` |
| `plaita-nodes → plaita` | Python 包依赖（editable，plaita 0.5.0 未发 PyPI） | `plaita-nodes/pyproject.toml` |
| `plaita-nodes → agentproc` | Python SDK 依赖（`runner.run` + `EXECUTORS` 注册 recursive-direct） | `plaita-nodes/src/plaita_nodes/agent_run.py` |
| `mediaflow → plaita-nodes` | 全量迁移已完成（ADR-2026-08-27：8/8 flow 在 `plaita_flows/flows/`）；运行期 `package.json` scripts 仍经 flowcast 驱动，plaita 版为收敛目标 | `mediaflow/plaita_flows/` |

### 4.2 协议 / 可选集成

| 边 | 说明 |
|----|------|
| `flowcast → recursive` | 可选 executor（直连 CLI；recursive 未必走 agentproc EXECUTORS） |
| `recursive → ilink-hub` | 微信 `base_url` / `WEIXIN_BASE_URL` **可选**指向 hub；代码默认 `None`＝官方腾讯端点，hub 仅为显式覆盖项 | `recursive/src/main.rs` |
| `recursive → recursive-providers` | 后台经 raw URL 拉取 providers.json（本地缓存超 7 天刷新；自动刷新需 `RECURSIVE_PROVIDERS_AUTO_REFRESH=1` opt-in）；providers.json 由 GitHub Actions 每日校验后直推 main（旧 auto/sync-providers PR 机制已废弃）；纯运行期数据源，无构建期依赖 | `recursive/src/providers_cache.rs` |
| `ilink-hub → agentproc` | （历史边）hub 0.4.0 起 hub-only：bridge 已拆至 im-agentproc，此边由 `im-agentproc → agentproc` 承接；hub 现存 A2A MCP（list_agents/call_agent）调 Agent | `ilink-hub/CHANGELOG.md` 0.4.0 |
| `ilink-hub ↔ agently-mail-client` | 邮件能力从 hub 抽出；双通道共享 AgentProc 思路 |
| `flowcast → hil-mcp` | HITL 后端可走 MCP（默认 server 名 `@hitl`，hitl.js:103；历史键 `@wecom-hil` 仅存注释/示例残留） |
| `issue-keeper → hil-mcp` | keeper 巡检 HitL（可选 MCP） |
| `agently-mail-client → argusai` | 可选 `e2e.yaml` |
| `plaita → argusai` | console 全系统 E2E：`plaita-console/e2e.yaml`（18 suite，用例散布 `tests/e2e/*.yaml` 19 个文件：API 面 / 鉴权 RBAC / dry-run 含 onlyNode / engine 级多进程含 cancel 终态与 switch 分支 / 引擎可靠性（双 worker + DLQ）/ 版本管理与删除联动 / 契约面 HMAC / 调度边界 / 注册表审计 / 控制台 UI；混沌矩阵：Redis 瞬断 / console 重启 / worker 重启 / DLQ）+ `scripts/e2e-{run,gate,chaos-*.sh}` 经 mcp2cli/argusai-mcp 驱动；CI 经 `.github/workflows/console-e2e.yml` 路径过滤接入。工具链依赖，非包依赖 |
| `hil-mcp → iLink API` | 默认可直连腾讯端点；语义上可兼容 hub 代理 |
| `mediaflow → hil-mcp` | 发布 / 互动闭环经微信 HITL 确认（config 驱动，非 npm 依赖） |
| `im-agentproc ↔ ilink-hub` | 从 hub `src/bridge` 抽离；运行期作为虚拟 token 后端连 Hub 跑 profile | `im-agentproc/src/bridge/transport.rs` |
| `im-agentproc → agentproc` | 每条入站 IM 消息触发一次 agentproc profile（P0 exec 协议） | `im-agentproc/src/bin/im-agentproc.rs` |
| `issue-keeper screener → plaita-console` | screener `backend=flow`：拉 console 上已发布 `issue-screener` flow 定义（semver 最高，X-Admin-API-Key，TTL+stale 缓存+本地凭据回退），本地 DecisionNode 执行；判定配置的版本与质量由 plaita-ai supervisor 自迭代管线管护 | `issue_keeper/screener.py` |
| `dsh-lavs-integration → lavs` | 同源协议集成：lavs-host serve `/lavs-view/<bundle>/` 视图文件与 `/lavs` Connection RPC（list/call → lavs-runtime ScriptExecutor），不依赖 `@lavs/*` scope 包，但运行时依赖 npm 裸名包 `lavs-runtime@^0.2.0`（lavs 仓 runtime 现为 0.8.0，版本偏旧待升） | `packages/lavs-host/package.json` |

### 4.3 文档级 / 无兄弟硬边

| 项目 | 说明 |
|------|------|
| `plaita` | 与 flowcast 无代码互依赖；自有 approval 节点，非 hil-mcp |
| `lavs` | 大仓内无 npm 互依赖：AgentStudio 侧直接集成；DSH 侧经 `dsh-lavs-integration` 同源 HTTP/RPC 集成（无 @lavs/* 包依赖） |
| `web-bridge` | 本大仓无兄弟硬依赖；经 MCP/HTTP 被任意 Agent 消费 |
| `browser-bridge` | 本大仓无兄弟硬依赖（协议形状对齐 web-bridge，无代码依赖）；经 MCP（streamable HTTP/stdio）被任意 Agent 消费 |
| `argusai → hil-mcp` | 路线图提及，非当前硬依赖 |
| `argusai → recursive` | 兼容断言插件（部分已 deprecated） |

### 4.4 谁驱动谁（场景向）

```mermaid
flowchart LR
  User((人))

  User -->|微信| IH[ilink-hub]
  User -->|HITL| HITL[hil-mcp]
  User -->|邮件| MAIL[agently-mail-client]
  User -->|GitHub Issue| IK[issue-keeper]
  User -->|自媒体运营| MF[mediaflow]

  IH --> AP[agentproc]
  MAIL --> AP
  IK --> AP
  AP --> Agents[recursive / claude-code / …]
  FC[flowcast] --> AP
  FC --> Agents
  MF --> FC
  MF -.-> HITL

  HITL -.-> User
  FC -.-> HITL
  IK -.-> HITL

  Dev((开发者/AI)) -->|E2E| AA[argusai]
  AM[marketplace] --> AA
```

---

## 5. 两个关键设计分叉

### 5.1 编排单轨：plaita（flowcast 冻结回退）

2026-08-27 决议（[ADR-2026-08-27](./ADR-2026-08-27-orchestration-converge-on-plaita.md)）：**新编排一律 plaita**（`@flow` 源码为权威定义），执行层统一 agentproc；flowcast 停止演进，仅存量保留作回退（mediaflow 已全量迁移，验收后冻结其 flowcast 版）。

| | plaita（现役） | flowcast（冻结） |
|--|----------|--------|
| 语言/形态 | Python 运行时 + JSON/@flow DSL | Node ESM 库 + CLI |
| 执行层 | agentrun 节点经 agentproc `runner.run` | 内置多 CLI/Agent 调度 |
| 业务流 | mediaflow `plaita_flows/`（权威） | mediaflow `.flowcast/flows/*.js`（回退） |
| 写 flow 指导 | plaita-ai skills（flow-coder）+ `plaita-ai/plaita_ai/skills/flow-coder/references/authoring-spec.md`（编写规范权威单源） | — |

改「让 Agent 跑任务流 / 自迭代」与改「平台式逻辑编排」现在都**优先看 plaita**；动 flowcast 存量前先确认是否应直接迁 plaita。

### 5.2 通道三件套

| 通道 | 项目 | 汇聚点 |
|------|------|--------|
| 微信多路 | ilink-hub | iLink + AgentProc Bridge |
| IM→AgentProc 桥接 | im-agentproc | agentproc profile（P0 exec）；连 iLink Hub 作虚拟 token 后端 |
| 人确认 | hil-mcp | 微信 iLink / 企微 AI Bot / Telegram / Discord / 飞书（MCP） |
| 邮件 | agently-mail-client | AgentProc |

不要假设「开了微信就自动有 HITL」或「邮件走 hub」——配置上各自独立，产品上可组合。

---

## 6. 典型链路（心智模型）

1. **微信聊 Agent**  
   用户 → iLink → `ilink-hub` → AgentProc Bridge → Profile（如 recursive/claude-code）→ 回复。

2. **编排驱动多 CLI**  
   `flowcast orchestrate` / flow → executor（agentproc 或直连 recursive）→ 可选 HITL（hil-mcp）。

3. **邮件 Agent**  
   收件 → `agently-mail-client` → agentproc profile → 回信。

4. **Issue 自动应答**  
   GitHub/internal → `issue-keeper` screener → agentproc → 评论写回；可选 HitL。

5. **E2E 验收**  
   业务仓或 recursive e2e → `argusai`（YAML + Docker）；Claude 侧可经 marketplace 装插件。

6. **可视化 Agent 面（CLI-first 模式）**  
   Agent 目录有 `lavs.json` → `lavs-runtime discover` 列出可用 bundle → `lavs-runtime view [contentType]` 启动本地 Host + 浏览器 tab → Agent 通过 `lavs-runtime call <endpoint>` 操作数据 → View 通过 SSE 自动刷新（lavs 仓 bin 名为 `lavs-runtime`；DSH 侧经 dsh-plugin-lavs-cli 提供的短命令 `lavs` 仅 list/schema/call 三个动词）。亦可配合 AgentStudio 等支持 LAVS 的宿主（pinned / dispatch 模式）。

7. **操控桌面应用 WebView**  
   `web-bridge serve` → 粘贴 inject.js 到 Electron/Tauri DevTools → Agent 经 MCP/CLI 定位与点击输入。

8. **远程 Agent 操控本地浏览器**  
   本地 Chrome/Edge 装 `browser-bridge` 扩展（options 填 gateway 地址 + token）→ 扩展出站 WebSocket 连远程机器上的 `browser-bridge-gateway serve` → 远程 Agent 经 MCP（streamable HTTP `/mcp`）调 browser_* 工具 → snapshot 得 `@eN` → 点击/输入/截图。同机 agent 亦可 `gateway mcp`（stdio）拉起。

9. **IM 经 AgentProc 桥接**  
   用户 → iLink → `ilink-hub` → `im-agentproc`（虚拟 token 后端）→ agentproc profile（claude-code/codex…）→ 回复；与链路 1 的区别是桥接层走 agentproc-native 的 profile 协议。ilink-hub 0.4.0 起 hub-only（bridge 已拆出）；通用本地 CLI 后端由 im-agentproc 的 `script:` 简写承担。

10. **自媒体内容流水线**  
   `mediaflow` 声明 flow（`plaita_flows/` 权威）→ plaita 编排执行（创意→文案→配图/视频；flowcast 版仅回退）→ 发布/互动经 hil-mcp 微信确认 → 公众号官方 API 全自动发布 / 小红书网页半自动。

---

## 7. 边界：什么不在本大仓

| 外部 | 与本仓关系 |
|------|------------|
| 微信 iLink 官方 API | hil-mcp / ilink-hub 的上游 |
| AgentStudio | lavs 的主要集成宿主 |
| 各业务项目仓库 | 消费 flowcast/argusai/plaita 等，不纳入本仓 |
| npm/PyPI 上的已发布包 | 子仓发布物；大仓 clone 的是源码仓 |

---

## 8. 已知张力 / 待确认

以下不影响导航主图，但改代码前宜核对：

1. **hil-mcp 是否生产推荐经 ilink-hub 代理**（代码默认可直连官方 iLink）。
2. ~~**flowcast HITL 配置名**~~ **已对齐（2026-10 核验）**：代码默认 server 名为 `@hitl`（flowcast/hitl.js:103），全仓 grep `@wecom-hil` 零命中；残留仅为 hitl.js:44 注释（已改）与个别文档措辞。
3. **ilink-hub 内旧 `.flowx` / `@force-lab/flowx` 引用** 与现包名 `flowcast` 是否需迁移。
4. ~~**ilink-hub email-bridge vs agently-mail-client**~~ **已消解（2026-10 核验）**：ilink-hub 全仓无 email 代码/部署物，正式发布源唯一为 agently-mail-client。
5. **agentproc 版本分裂**：同一 npm 包 `agentproc`，flowcast 锁 `^0.10.1`、agently-mail-client 锁 `^0.1.1`（差近十个 minor）；Rust crate 独立轨 0.12.0（im-agentproc 锁 0.11.1）。兼容边界待 owner 确认。
6. ~~**recursive e2e 的 `file:…/infra4agent/argusai`**~~ **已消解（2026-10 核验）**：`e2e/plugins/package.json` 现为 registry 语义版本依赖 `argusai-core ^0.14.2`，无 file: 相对路径，单独 clone 不再失效。
7. **plaita 与 flowcast 是否计划互通**——当前是缺口，不是隐藏依赖。2026-08-27 已有决议方向：编排内核收敛到 plaita、执行层经 agentproc，见 [ADR-2026-08-27](./ADR-2026-08-27-orchestration-converge-on-plaita.md)（mediaflow 全量迁移已完成）。
8. **web-bridge 与 lavs** 叙事已明确分工：lavs 主张「Agent 产生结构化数据 → 渲染对应 view bundle」；web-bridge 主张「Agent 注入操控现有 Web 页面 DOM」。两者互补，不合并。lavs v1.1 新增 dispatch 模式（按 content-type 分发）和独立轻量 Host（`lavs view` 命令），不再依赖 AgentStudio 作唯一宿主。
9. ~~**ilink-hub-bridge 与 im-agentproc 的关系**~~ **已成定局（2026-10 核验）**：ilink-hub 0.4.0 起物理拆除 bridge（无 src/bridge、无 ilink-hub-bridge bin），IM→AgentProc 唯一正式入口为 im-agentproc（agentproc profile，P0 exec）；hub 现存 Agent 面为 A2A MCP（list_agents/call_agent）。
10. **DSH×LAVS 集成已转纯插件形态**（[ADR-2026-09-06](./ADR-2026-09-06-dsh-pure-plugin-form.md)）：`dsh-lavs-integration` 子仓经官方 profile/bundle 机制仓外挂载，零上游文件改动；8/16 的 fork 集成与 ADR-2026-08-16 的"暂不整合"决议一并由该 ADR 取代。fork 分支封存留档，上游 PR 通道仍关闭（`submit-pr.sh` 作废）。
11. **web-bridge 与 browser-bridge 分工**：web-bridge 主张「本机 Agent 注入操控 Electron/Tauri 等桌面 WebView」；browser-bridge 主张「远程/本机 Agent 经浏览器扩展 + gateway 操控真实浏览器（Chrome/Edge）」。协议形状有意一致（`{id,method,params}` + `@eN`）降低心智成本，但两者无代码依赖，无合并计划。
12. ~~**大仓工具 monarbor 的 `list` 崩溃尚未修复**~~ **已修复并上 PyPI（2026-10-28 核验）**：缺陷 A（嵌套扫描不剪枝 `node_modules`、跟随符号链接，`config.py`）与缺陷 B（`list_repos` 漏传 `exclude_paths`，`cli.py`）的修复、8 个回归测试（`tests/test_nested_scan_safety.py`）与 `monarbor doctor` 文档断言命令已随子仓 `monarbor` `main` 入库（commit `756a08a`），并随 **v0.5.0**（2026-10-28）上 PyPI——`pipx install monarbor`（≥0.5.0）即含修复，内网镜像同步滞后时显式指定官方源。缺陷为**潜伏**：干净 clone（无 `node_modules`）上不崩，装过依赖才显现。根因剖析与修复方案存档见 [MONARBOR_NOTES.md](./MONARBOR_NOTES.md)。

---

## 9. 文档维护

- 子仓增删：先改 `mona.yaml` 与 `.gitignore`，再更新本文 §3 / §4。
- 依赖变化：以包声明与运行时调用为准更新 §4；纯 README 提及放 §4.3。
- 防漂移：改跨仓依赖边 / 文档声称的计数后，在大仓根跑 `monarbor doctor`（断言表见 `docs/DOC_ASSERTIONS.yml`）——**该机制已可执行（2026-10-23 起）**：doctor 与回归测试已随子仓 `monarbor` 入库（`756a08a`），并以 `yaml_path_equals` check 读取 `plaita/docs/governance/architecture.yaml` 治理账本（`gov/*` 三条断言）；每日自动运行的部署单元见 monarbor 仓 `deploy/`（实装与否 owner 拍板）。叙事层漂移按月跑 `.zcode/skills/doc-audit` 周期审计——该 skill **尚未落地**（模板沉淀自 2026-10-01 全仓审计，见 `docs/DOC_CODE_AUDIT-2026-10-01.md`）。
- 各子仓内部架构：写在子仓自己的 `ARCHITECTURE.md` / `AGENTS.md`，本文不重复。

相关文件：

| 文件 | 说明 |
|------|------|
| `README.md` | 人类向总览与快速开始 |
| `AGENTS.md` | AI 入仓导航入口 |
| `mona.yaml` | 子仓清单与描述 |
| `docs/DOC_CODE_MAP.md` | 文档 ↔ 代码映射 |
| `docs/MONARBOR_NOTES.md` | monarbor 软链环崩溃（`list` ENAMETOOLONG）根因分析与修复方案存档（修复已于 2026-10-23 入库 `756a08a`） |
| `docs/ADR-2026-08-27-orchestration-converge-on-plaita.md` | 编排收敛到 plaita 的决议 |
| `docs/ADR-2026-09-06-dsh-pure-plugin-form.md` | DSH×LAVS 转纯插件形态的决议 |
| 各子仓 `AGENTS.md` | 子仓内 AI 导航 |
