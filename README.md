# dsh-design — DSH 设计仓

DSH Agent（AgentCore 运行时面 + ServiceCore 组织服务面）及编组智原生中台外围组件的**设计与契约唯一正本**：设计基线、契约冻结登记表、架构决策、组件规格、研究报告、流程规范与提示词、作战计划。代码仓按固定版本引用本仓，不复制改写。

- 可见性：私有。规则母本见 [AGENTS-规则母本.md](AGENTS-规则母本.md)；本仓规则见 [AGENTS.md](AGENTS.md)。
- 不构建镜像、不部署。

## 索引

| 目录 | 装什么 | 现行文件 |
|---|---|---|
| `design/` | 设计基线（系统级分层、命名、归属、边界与不变量） | [编组智原生中台设计基线 v3.13](design/编组智原生中台设计基线-v3.13.md)（草案） |
| `contracts/` | 契约冻结登记表；`drafts/` 为条款草稿 | [契约冻结登记表](contracts/契约冻结登记表.md)、[条款草稿总览 G-28～G-40](contracts/drafts/条款草稿总览-G-28～G-40.md) |
| `decisions/` | 架构决策记录 | [决策包 D-87 起](decisions/决策包-D-87起.md)、[基线修订包 00 修订总纲](decisions/基线修订包-00-修订总纲-v0.1.md) |
| `components/` | 组件规格（对外边界与契约） | [room-sense](components/room-sense/)（含外部 PR #1 文件清单快照） |
| `diagrams/` | 架构图（对齐基线 v3.13）：三张图的 html 源与 png 成图、术语矫正对照表、v3.5→v3.13 差异清单 | [diagrams/README.md](diagrams/README.md) |
| `worklist/` | 落地工作清单（issue 拆单依据） | [im-mcp 与 FlowCore 落地工作清单 v0.1](worklist/im-mcp与FlowCore落地工作清单-v0.1.md) |
| `research/` | 勘测记录、研究与设计报告、代码事实复核 | [五仓勘测记录](research/五仓勘测记录.md)、[研究与设计报告-流程状态与挂起、principal映射与查询接口、本体组织隔离](research/研究与设计报告-流程状态与挂起、principal映射与查询接口、本体组织隔离.md) |
| `reviews/` | 评审报告与评审底稿（时点证据，入仓后不改写） | [评审发现清单-一致性与合理性](reviews/评审发现清单-一致性与合理性.md) 等共 11 份 |
| `process/` | 流程规范、提示词、CI 门禁清单 | [process/README.md](process/README.md)、[process/CI门禁清单.md](process/CI门禁清单.md)、`process/prompts/` |
| `plan/` | 作战计划模板与示例、作战计划、盘点表、整理回执 | [作战计划模板](plan/作战计划模板.md)、[作战计划示例](plan/作战计划示例-仓库整理v0.2前3条.md)、 [仓库整理作战计划 v0.2](plan/仓库整理作战计划-v0.2.md)（含执行回填与待裁决项）、[S0 盘点表](plan/S0-盘点表.md)、`plan/仓库整理回执/`（S2–S4、S5–S8 报告，S9 分支清理清单） |
| `archive/` | 从代码仓移出的只读存档 | [archive/README.md](archive/README.md) |

## 仓库地图

| 仓库 | 装什么 |
|---|---|
| `dsh-platform` | DSH Agent 运行时代码（platform-core、engine-bridge、agentd、shared、插件、会话持久化） |
| `dsh-matrix-gateway` | 聊天网关（gateway、im-bridge、behavior、im-mcp、message-session、room-sense） |
| `dsh-deploy` | 整栈编排、平台侧 k8s 清单、依赖件、发布清单、VM 脚本、镜像版本表 |
| `dsh-sdk-python` | Python SDK 与 CLI |
| `dsh-design` | 本仓 |
| `lingtong` | 令通桌面壳、Element 叠加层、Synapse 部署脚本、离线包 |
| `librechat-dsh` | 存量会话门户（冻结，远期退役） |
| `dsh-room-sense` | 已归档（文档在本仓 `components/room-sense/`） |

## 怎么用

1. 开工前先读 [AGENTS-规则母本.md](AGENTS-规则母本.md)，再读对应条款；基线是长期设计，"首期"只是首个交付范围。
2. 派单：在代码仓用 `worklist/` 的工作项建 issue，一个 issue 不超过 0.5 人日，文件所有权互斥。
3. 改设计：走 PR；改已拍板条款、放宽白名单、破坏性契约变更，先用"设计或契约变更"issue 模板报批。
