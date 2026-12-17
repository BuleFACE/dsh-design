# Room Sense 设计文档存档（迁入 dsh-design 待入料）

## 来源

- 来源仓库：`BuleFACE/dsh-room-sense`（公开仓，已归档前快照）
- 来源提交：`2824acfec8b9d8730112da484336fdb0667210ce`（2026-12-08 16:39，提交信息「docs: V1.4/V2.4/V1.1 接入核对修正（B33-C07）与架构图 v1.4」）
- 复制方式：逐文件原样复制，文件名与目录结构保持不变；与取证克隆逐文件 `cmp` 校验一致。
- 本目录只作迁入前暂存；正式落点为 dsh-design 组件规格 `components/room-sense/`（dsh-design 仓本轮不在本分区触碰）。

## 文件清单与版本号

| 路径 | 文档编号 / 版本 | 说明 |
|---|---|---|
| `README.md` | — | 仓内自述：设计阶段已完成、28 个 issue 未派单、无代码 |
| `docs/01-设计基线.md` | DSH-B32-BL-001，**V1.4** | 设计基线（部署边界、账号 namespace、事件流、会话链路、密级、动作类型等契约） |
| `docs/02-技术方案.md` | DSH-B32-TS-002，**V2.4** | 技术方案（sidecar 同进程、PG 独立库 `dsh_room_sense` 等） |
| `docs/03-快速上手手册.md` | DSH-B32-HB-003，**V1.1** | 快速上手手册 |
| `docs/90-设计评审意见.md` | 评审对象：BL-001 V1.2 / TS-002 V2.2 | 设计评审意见记录 |
| `docs/91-阻断闭合方案.md` | DSH-B32-BL-001-CR01，**V1.0** | 阻断问题闭合方案 |
| `diagrams/架构图-2560x1600.html` | 架构图 v1.4 | 架构图 HTML 源文件 |
| `diagrams/架构图-2560x1600.png` | 架构图 v1.4 | 架构图 PNG |

## 已知缺失契约（迁入 dsh-design 时须标注为未闭合项）

依据五仓勘测记录 §2.5（F5.10–F5.12），源仓全文检索无命中：

1. **m.file 双向文件传递**：全仓无 `m.file` / 附件 / 文件指针 / 双向文件传递契约；文件如何复用 Synapse 暂存、指针如何传递未定。
2. **cardType 卡片边界**：全仓无 `cardType` / 卡片事件 / 动态前端界面契约；图表、表单、动态前端界面是否复用现有卡片事件机制、`room.send` 与 cardType 的职责边界未定。
3. **组织 / 管家 / 成员信息来源**：全仓无绑定表 / 成员目录 / 组织接口 / 组织视图 / 自主发现契约；文中「管家」仅指 AS 身份角色，无组织身份模型；组织、管家、成员信息经何接口获取未定。

## pr-1/ 目录：外部贡献者 open PR 快照

- PR：`#1`「合并V1版本的功能，同时完善文件和代码传输能力，重新进行设计」，贡献者 `zhenchua`，head 分支 `docs/room-sense-v1.5`（fork `zhenchua/dsh-room-sense`），base `BuleFACE:main`（`2824acf`）。
- 状态：open，`mergeable=true`，未合并、未关闭（本轮护栏：不合并该 PR）。
- 快照内容：
  - `metadata.json`：API 元数据（标题、head/base、提交、增删行数、文件数、URL）。
  - `pull-1-files-p1.json` / `pull-1-files-p2.json`：变更文件清单 API 分页结果（共 167 个文件，+27984/−0）。
  - `pull-1.diff`：REST diff 接口返回的 406 `too_large` 报文（diff 超过 20000 行上限，接口未返回正文）；**逐行 diff 未获取，未核实**。
- 该 PR 分支内容是否已被后续设计基线覆盖：**未核实**，迁入时需另行评审。
