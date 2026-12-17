# CI 门禁清单

| 项 | 内容 |
|---|---|
| 日期 | 2026-12-17 |
| 状态 | 清单与缺口记录；本轮不改任何 workflow |
| 取证 | 各仓 main 上的 `.github/workflows/*.yml` 与是否有 pre-commit 配置（`git ls-tree origin/main`） |
| 范围 | dsh-platform、dsh-matrix-gateway、lingtong、dsh-deploy、dsh-sdk-python、dsh-design；librechat-dsh 为冻结仓，只列现状 |

## 1 必需门禁与触发时机

| 门禁 | 内容 | PR（指向批次分支或 main） | main 合入后 | 镜像 |
|---|---|---|---|---|
| lint | 各仓既有 lint 命令 | 必跑 | 必跑 | — |
| 类型检查 | TS 仓 `tsc --noEmit` 或等价；Python 仓 mypy/pyright | 必跑 | 必跑 | — |
| 单测 | 各仓测试框架，全量通过 | 必跑 | 必跑 | — |
| 契约测试 | 对 dsh-design 契约冻结登记表里的接口、事件 schema 做样例校验（valid / degraded / invalid） | 必跑 | 必跑 | — |
| 构建或镜像检查 | 只构建不推送：`docker build` 或包构建，验证 Dockerfile 与构建上下文可用 | 必跑 | 必跑 | **不推送** |
| 依赖审计 | 锁文件漏洞扫描（`pnpm audit` / `npm audit` / `pip-audit`） | 必跑 | 必跑 | — |
| 镜像构建并推送 | 推送到 `-test` 仓库名 | **不跑** | **不跑** | **只在批次头手动触发** |

口径：PR 阶段不构建镜像、不推送镜像；测试镜像只推 `-test` 仓库名；批次头手动触发构建。

## 2 各仓现状

| 仓库 | 现有 workflow | 触发 | 已有门禁 | 镜像行为 |
|---|---|---|---|---|
| dsh-platform | `ci.yml` | PR 与 push 到 `batch/**` | 运行时依赖守卫、命令信封 schema 校验 v1/v2（样例 6/6、3/3）、lint、类型检查（`pnpm build`）、单测 | 无 |
| dsh-platform | `build.yml` | push 到 `main`、`feat/**` | — | 构建并推送 `dsh-agent/*` 镜像 |
| dsh-matrix-gateway | `ci.yml` | PR 与 push 到 `main`、`batch/**` | 类型检查、lint、单测 | `image` 作业只在 push `batch/mg12-image` 时构建并推 GHCR |
| dsh-matrix-gateway | `release.yml` | push 到 `main`、`batch/**`；`workflow_dispatch` | 先跑类型检查与单测 | push 即构建并推 ACR `dsh-matrix-gateway-test`（arm64 + amd64） |
| lingtong | `ci.yml` | PR 与 push 到 `main` | lint（`node --check` 全部跟踪的 `.js`）、构建检查（`docker build` element-web，不推送） | 无 |
| dsh-deploy | 无 | — | 无 | 无 |
| dsh-sdk-python | `ci.yml` | PR 与 push 到 `main` | 单测（Python 3.12 / 3.13） | 无 |
| dsh-design | 无 | — | 无 | 无 |
| librechat-dsh（冻结） | `build.yml` | push 到 `main`、`feat/**` | — | 构建并推送门户镜像；冻结仓的合并须带 `[skip ci]` |

另有：dsh-matrix-gateway 有 `.github/CODEOWNERS`；其余仓未核实是否配置分支保护与必需检查。

## 3 缺口

| # | 仓库 | 缺口 | 影响 | 建议动作（未执行） |
|---|---|---|---|---|
| G-1 | dsh-platform | `ci.yml` 只对 `batch/**` 触发，直接向 `main` 提的 PR（`chore/repo-*`、`docs/*` 等）没有任何门禁 | 仓库整理类改动可以不经 lint、类型检查、单测直接进 main（本轮 S4 即如此，只能本机补跑） | `ci.yml` 增加 `pull_request: branches: [main]` 触发；分支保护把 lint、类型检查、单测设为必需检查 |
| G-2 | dsh-deploy | 没有 CI | 发布清单、k8s 清单、compose 文件的语法错误只能到部署时才发现 | 加 `ci.yml`：YAML 语法校验、`docker compose config`、`kubectl apply --dry-run=client`（不构建镜像） |
| G-3 | 全部仓 | 契约测试未建立 | dsh-design 契约冻结登记表里的接口、事件没有代码级校验；只有 dsh-platform 对命令信封 schema 做样例校验 | 以 dsh-platform 的 `validate-command-envelope.mjs` 为样板，按登记表逐条加样例校验；样例放 dsh-design 或各仓 `docs/`，PR 必跑 |
| G-4 | 全部仓 | 没有 pre-commit 钩子 | 格式、密钥、令牌误提交只能靠 CI 事后发现 | 各仓加 pre-commit（或 husky /lefthook）：格式化、`gitleaks` 类密钥扫描、大文件拦截 |
| G-5 | 全部仓 | 依赖审计未建立 | 锁文件漏洞无人看 | CI 加 `pnpm audit` / `npm audit` / `pip-audit`，先告警不阻断 |
| G-6 | dsh-matrix-gateway | `release.yml` 在 push `main` 与 `batch/**` 时自动构建并推送镜像；`ci.yml` 的 `image` 作业在 push `batch/mg12-image` 时自动构建并推 GHCR | 与"镜像只在批次头手动触发"的规则冲突；合入 main 即产生测试镜像 | **等用户裁决（待裁决项 B）**，本轮只记录不改 |
| G-7 | dsh-platform | `build.yml` 在 push `main` 时自动构建并推送镜像 | 合入 main 即构建镜像，仓库整理类合入只能靠 `[skip ci]` 避开 | 同 G-6，一并裁决是否改为仅手动触发 |
| G-8 | lingtong | 没有单测、没有类型检查（纯 JS） | 前端叠加逻辑（`patch.js`）只靠 `node --check` | 为 `patch.js` 的纯函数补单测；类型检查待引入构建工具后再评估 |
| G-9 | dsh-sdk-python | 没有 lint、类型检查、依赖审计；1 个失败用例（`test_set_new_plugin_appends_with_package`）在本机 macOS 复现，CI 通过 | 失败原因未定位 | 加 ruff + mypy + pip-audit；定位该用例的平台差异 |
| G-10 | dsh-design | 没有 CI | 文档内链失效无人发现 | 可加 markdown 链接检查（可选，优先级低） |
| G-11 | 全部仓 | 分支保护与必需检查的配置未核实 | 门禁即使存在也可能被绕过 | 逐仓核对 branch protection，把第 1 节的门禁设为必需检查 |

## 4 未核实

- 除 dsh-matrix-gateway 外各仓的 CODEOWNERS 与分支保护配置。
- dsh-platform `ci.yml` 在 GitHub runner 上的单测全量结果（本机缺 `/workspace`，51 个用例无法在本机复现通过）。
- 各仓依赖审计的实际漏洞数（未运行审计工具）。
