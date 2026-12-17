# AGENTS 规则母本（DSH 全仓通用硬约束）

| 项 | 内容 |
|---|---|
| 用途 | 各代码仓 `AGENTS.md` 的规则母本。代码仓只抄"猜不到的规则"，其余以本文为准；本文与代码仓规则冲突时以本文为准，并先修代码仓 |
| 适用范围 | `BuleFACE` 名下全部 dsh- 前缀仓库、`lingtong`、`librechat-dsh`（冻结仓另见其冻结声明） |
| 状态 | 现行（2026-12-17 随仓库整理入仓）。改已拍板条款前先报用户 |

## 1 派单与文件所有权

- 一个 issue 不超过 0.5 人日，文件所有权互斥，依赖成 DAG。一子智能体一 issue。
- 同一文件的第二次派单（文件所有权二次写入）必须先报批，不许先斩后奏。
- 批次白名单放宽必须先报用户批准，不得自行批准。

## 2 分支与 PR

- 分支模型 `main` / `batch-NN` / `issue-NN-Ixx`；一批对应一个分支，PR 一律指向批次分支。
- 仓库整理类改动（结构迁移、瘦身、冻结声明）不属于功能批次，走 `chore/repo-*` 分支直接向 `main` 提 PR，一次一步，不与功能开发混批。
- PR 阶段不构建镜像；测试镜像只推 `-test` 仓库名；批次头手动触发构建。镜像只用 GitHub Actions 构建。
- 台账与回执必须随 PR 入仓，禁止攒在本机工作树。
- 不 force-push。不删除远端分支和 tag；删远端分支前必须先打 `archive/<分支名>-<日期>` tag。不删除仓库，退役用 GitHub archive。

## 3 发布与部署

- `deploy/releases/latest.yaml`（现位于 `dsh-deploy`）内容不动；改它须先报用户。
- 拉镜像前先查磁盘余量（测试机根盘单盘承载 docker + containerd + Harbor，kubelet 可用低于 15% 即驱逐）。
- 镜像命名统一 `dsh-` 前缀；发布以 `dsh-deploy` 的发布清单为准。

## 4 契约与设计

- 设计基线、契约冻结登记表、架构决策只在本仓（`dsh-design`）维护；代码仓按固定版本引用，不复制改写。
- 白名单放宽、破坏性契约变更须先报用户批准；改已拍板条款前先报用户。
- 动态本体只负责业务语义与规则建模，不控制流程状态与行为触发；流程状态由流程运行时服务持有。

## 5 如实记录

- 未核实的事项写"未核实"，不推断补齐。
- 每份回执、评审、盘点表注明取证时间、取证对象（仓库@提交）与操作边界。

## 6 仓库地图（2026-12-17 仓库整理后）

| 仓库 | 装什么 | 状态 |
|---|---|---|
| `dsh-platform` | DSH Agent 运行时代码：platform-core、engine-bridge、agentd、shared、插件、会话持久化；各服务 Dockerfile；本仓台账与回执 | 现行 |
| `dsh-matrix-gateway` | 聊天网关：gateway、im-bridge、behavior、im-mcp、message-session（骨架）、room-sense（骨架） | 现行 |
| `dsh-deploy` | 整栈 compose、平台侧 k8s 清单、依赖件（PG/NATS/MinIO/Mongo/Gitea）、发布清单、VM 脚本、镜像版本表 | 现行（私有） |
| `dsh-sdk-python` | Python SDK 与 CLI | 现行（私有） |
| `dsh-design` | 设计基线、契约冻结登记表、架构决策、组件规格、研究报告、流程规范与提示词、作战计划、规则母本 | 现行（私有） |
| `lingtong` | 令通桌面壳、Element 叠加层、Synapse 等服务端清单与部署脚本、离线包脚本、审批页 | 现行 |
| `librechat-dsh` | 存量会话门户（冻结：只允许薄代理路由，不加页面；新页面只进 dsh-console；远期退役） | 冻结 |
| `dsh-room-sense` | 已归档；文档在 `dsh-design/components/room-sense/`，实现落点为 `dsh-matrix-gateway/packages/room-sense` | 归档 |
| `dsh-flowcore` | FlowCore 流程引擎（TS + PG），随 FlowCore 立项 | 待建 |
| `dsh-console` | 运维管理中心前端的唯一落点 | 待建 |
