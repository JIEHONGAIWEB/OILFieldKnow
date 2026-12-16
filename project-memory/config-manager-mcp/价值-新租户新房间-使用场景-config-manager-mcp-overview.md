# Config Manager MCP:结构化速览

**来源:** 整理自 [config-manager-mcp-architecture-zh.md](mcp-架构图展示-config-manager-mcp-architecture-zh.md)(2026-12-01);细节、全部流程图与环境变量以原文为准。

## 1. 它解决什么问题

- DFS 配置管理 REST API 分散在 TenantManager、SolutionManager、ApplicationManager、PDM 与各业务服务中(十几个接口)。Agent 直接调用会遇到:路由选择复杂、鉴权不统一、破坏性操作无保护、多步流程(如复制 DSIS 应用)易做到一半失败、不懂 PDM 表/列/枚举导致查询出错。
- 方案:做一个 MCP Server(`configmanager-mcp`),收敛成 **6 个业务工具**,通过 Streamable HTTP 提供给 Harmony 上的 Config Manager Agent(本地可用 stdio 调试)。

## 1.1 使用场景:解决了哪些问题、用到哪些工具

> 场景由原文的工具能力与流程归纳而来,示例话术为示意,非原文逐字内容。

| # | 场景(用户怎么说) | 以前的痛点 | 现在怎么做 | 用到的工具 / action |
|---|---|---|---|---|
| 1 | **复制一个 DSIS 应用**:"把 app A 复制成 app B" | 要手工导出、改顶层 key、逐条导入、再核对,中途失败不知断在哪 | 一次调用,自动校验 → 导出 → 换 key → 导入 → 验证;失败带阶段 | `dsis_config_api` / `duplicate-app` |
| 2 | **查看/排查 DSIS 配置**:"列出 app X 的 collection""查某 key 的值" | 需知道 TenantManager 的路径与层级 | 按 App → Collection → Key 逐层查询或搜索 | `dsis_config_api` / `list-apps` `list-collections` `get-configs` `query-configs` |
| 3 | **修改/删除 DSIS 配置** | 误删、误改无保护 | 先确认再执行;删除需 `confirm_delete`;可事后读回验证 | `dsis_config_api` / `upsert-config` `delete-config` |
| 4 | **环境间迁移配置**:导出、导入配置层级 | 手工搬运易漏 | 不给 `output_file` 返回结构化数据;给了则写入 MCP 本地文件,覆盖需 `overwrite` | `dsis_config_api` / `export-configs` `import-configs` |
| 5 | **新租户上线应用**:"给租户 T 上线应用 A 并初始化" | 流程分散在多个服务,步骤顺序易错 | 查应用 → 查租户 → onboard → initialize,每个变更步骤确认 | `application_onboarding_api` / `list-applications` `list-application-tenants` `onboard` `initialize` |
| 6 | **初始化失败排查** | 日志入口难找 | 直接读初始化日志(时区默认 GMT+00:00) | `application_onboarding_api` / `initialize-logs` |
| 7 | **应用包、全局过滤器、菜单迁移** | 跨环境搬运无统一入口 | 导出/导入包与全局过滤器,导出菜单 | `application_onboarding_api` / `export-package` `import-package` `export-global-filter` `import-global-filter` `export-menu` |
| 8 | **注册/调整前端微应用**:新增、修改、删除 Remote Entry 与 Module | 需直接调 SolutionManager | 按 `resource`(entry / module)增删改查 | `app_ui_api` / `list` `query-by-appid` `create` `update` `delete` |
| 9 | **查看与修改某个服务的运行配置** | 要先找到服务地址,再调各自的 `/service-configs` | 服务 URL 自动解析;支持读取、校验、搜索、更新、热加载 | `service_config_api` / `get-config` `validate-config` `query-config` `update-config` `reload-config` |
| 10 | **找出服务对应的 DSIS 配置位置** | 不清楚服务配置落在哪个 app / collection | 从服务配置推导 DSIS 目标,再交给 DSIS 工具 | `service_config_api` / `resolve-dsis-target` → `dsis_config_api` |
| 11 | **维护服务注册表** | 注册信息分散 | 列出与登记服务 | `service_config_api` / `list-services` `register-services` |
| 12 | **线上问题诊断**:"这个服务是什么版本""临时把日志调到 DEBUG" | 要逐个服务找 `/home/service-info`、`/log-level` | 查构建信息,动态读/改日志级别(改动需确认) | `service_debug_api` / `get-build-info` `get-log-level` `set-log-level` |
| 13 | **MML 错误码查询**:拉取错误定义清单 | 错误定义散在各服务 | 获取或下载错误列表 | `service_debug_api` / `get-error-list` `download-error-list` |
| 14 | **用业务语言查 PDM 数据**:"某井上月产量" | 不懂表/列/枚举,查询易写错 | 先用领域知识 Skill 映射业务词;有歧义先让用户选;再构造 payload 执行 | `dfs-pdm-domain-knowledge` → `pdm_api` / `common` |
| 15 | **写入/删除 PDM 数据** | 写删无保护 | 先确认再执行 | `pdm_api` / `save` `delete` |
| 16 | **本地调试 MCP / Agent** | 依赖平台才能联调 | stdio + `.vscode/mcp.json`,用 Keycloak 密码授权取 Token | 全部工具 |

### 通用问题的收敛

| 通用问题 | 怎么被解决 |
|---|---|
| Agent 选错工具或编造操作 | 硬路由规则 + `action` 枚举约束 |
| 越权或 Token 串用 | 透传用户 Token,`ContextVar` 按请求隔离,不缓存 |
| 误操作破坏数据 | 变更前确认、`confirm_delete`、`overwrite` |
| 报错泄露敏感信息 | 错误响应脱敏并截断 |
| 多步流程半途失败 | 封装为原子动作并报告失败阶段 |
| 业务词与表结构对不上 | 随镜像打包 PDM 元数据与枚举 |

## 2. 工具是什么

| 工具 | 后端 | 作用 |
|---|---|---|
| `app_ui_api` | SolutionManager | Remote Entry / Module 元数据管理 |
| `application_onboarding_api` | TenantManager / ApplicationManager / SolutionManager | 应用与租户发现、上线、初始化及日志、包/全局过滤器导入导出、菜单导出 |
| `dsis_config_api` | TenantManager `/msp/dsis` | DSIS `App → Collection → Key/Value` 增删改查、导入导出、整应用复制 |
| `service_config_api` | 目标服务 | 服务配置读取/校验/搜索/修改/热加载,解析 DSIS 目标,维护服务注册表 |
| `service_debug_api` | 各服务 | 构建信息、动态日志级别、MML 错误定义 |
| `pdm_api` | PDM Service | 执行已构造好的 PDM 读/写/删 payload |

配套 `agent-skill/`:Agent 定义 + 7 个 Skill(含 `dfs-pdm-domain-knowledge`,把业务词映射到表/列/枚举)。

## 3. 理念

- **统一入口**:Agent 只面对 6 个工具。
- **统一鉴权**:透传用户 Bearer Token,不跨请求缓存;仅本地回退 Keycloak 密码授权。
- **安全优先**:变更需用户确认;删除传 `confirm_delete`,覆盖文件传 `overwrite`;错误响应脱敏。
- **业务封装**:多步流程做成原子动作,失败报出阶段。
- **约束 Agent**:`action` 用 `Literal` 枚举限定 + 硬路由规则,不能编造操作。
- **知识随镜像**:PDM 元数据与枚举打包,先查元数据再构造查询。

## 4. 原理(四层)

1. **接口层** `server.py`:声明 6 个工具、枚举约束 `action`,工具描述即给 LLM 的 schema。
2. **业务层** `skill_apis.py`:action 分发、URL 拼装、参数校验、确认标志检查、文件读写、多步编排。
3. **运行时层** `api_runtime.py`:只读环境变量;`ApiClient` 发 HTTP、解析 Token;响应 `code` 不在 `{0,200}` 抛 `ApiError`;错误脱敏并截断到 8192 字符。
4. **上下文层** `request_context.py`:`ForwardTokenMiddleware` 把 Bearer Token 存入 `ContextVar`,每请求隔离。

- **Token 解析**:有请求上下文且非空 → 用转发 Token(不缓存);上下文内为空 → 抛错;无上下文(本地/stdio)→ 缓存 → 静态环境变量 Token → Keycloak 密码授权。
- **服务 URL 解析**:`service_url` 参数 → `TARGET_SERVICE_URL` → `/service-info` 注册表 → `SERVICE_BASE_URL + TARGET_SERVICE_NAME`。

## 5. 步骤

**一次工具调用**:用户提需求 → Agent 按硬路由选工具与 action → POST `/mcp`(带 Bearer)→ 中间件存 Token → `skill_apis` 经 `ApiClient` 调 DFS 后端 → 校验 code、`unwrap_data` → 返回结构化结果 → 中间件重置 Token → Agent 表格化总结。

**工具路由顺序**:复制整个 DSIS 应用 → 远程入口/模块 → 应用上线/租户/包/菜单 → DSIS 配置 → 服务配置 → 构建/日志/MML 诊断 → PDM 数据(元数据已验证);都不符则追问一个澄清问题。

**变更操作**:只读与 `duplicate-app` 直接执行;其余先请求明确确认;确认后调用(删除类传 `confirm_delete=true`);可再用读操作验证。

**整应用复制 `duplicate-app`**:校验源存在且目标不存在 → 导出到 MCP 本地 JSON → 替换顶层 app key → 逐 collection/key 导入 → 重新读取目标比对 → 返回文件路径、导入报告、验证摘要;任一步失败标明阶段(校验/export/import/verify)。

**应用上线**:`list-applications` → `list-application-tenants` → `onboard`(需确认)→ `initialize`(需确认)→ 失败看 `initialize-logs`,成功可 `export-menu` / `export-package`。

**PDM 查询**:领域知识 Skill 映射业务词 → 有歧义则让用户选 → 构造 `common` payload(`language=en`、`tz=GMT+00:00`、`writeNullValues=true`)→ `pdm_api` 执行 → 返回结果、假设、未映射项;`save` / `delete` 先确认。

**部署**:GitLab CI(test → build → deploy)→ Docker 镜像(python:3.12-slim + uv + tini)→ Kubernetes(Service 80 → 容器 8080)。本地:`uv sync` → 设环境变量 → `uv run python server.py`。

**已知风险**:`CICD/value_msp.yaml` 含测试凭据,生产前须改为 Secret 引用。
