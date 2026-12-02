# Config Manager MCP:详细文档(中文)

**来源:** `config-manager-mcp-dev/docs/ARCHITECTURE.zh-CN.md`(2026-12-01 收录;以仓库文档为准)
**关联:** [英文版](config-manager-mcp-architecture.md)


## 1. 它是什么

`configmanager-mcp` 是一个 **MCP (Model Context Protocol) Server**,把 DFS 平台里分散在多个后端微服务中的"配置管理类"REST API,收敛成 **6 个业务工具**,通过 Streamable HTTP 暴露给 Harmony 平台上的 Config Manager Agent(也可用 stdio 在 VS Code 本地调试)。

核心价值:

| 价值 | 说明 |
| --- | --- |
| 统一入口 | Agent 不再直接调用十几个 DFS 服务的 REST,只调 6 个 MCP 工具 |
| 统一鉴权 | 透传用户 Bearer Token;本地调试回退到 Keycloak 密码授权 |
| 统一安全 | 破坏性操作需确认标志、文件覆盖需 `overwrite`、错误响应自动脱敏 |
| 业务封装 | 把多步流程(如 DSIS 应用复制)封装成一个原子动作 |
| 领域知识 | 随镜像打包 PDM 元数据与枚举,辅助 Agent 构造正确的 PDM 查询 |

---

## 2. 六个工具做了什么

| 工具 | 后端服务 | action / operation | 作用 |
| --- | --- | --- | --- |
| `app_ui_api` | SolutionManager | `list` `query-by-appid` `create` `update` `delete`(`resource`: entry / module) | 管理前端微应用的 Remote Entry 与 Module 元数据 |
| `application_onboarding_api` | TenantManager / ApplicationManager / SolutionManager | `list-applications` `list-tenants` `list-application-tenants` `onboard` `initialize` `initialize-logs` `export-package` `import-package` `export-global-filter` `import-global-filter` `export-menu` | 应用目录与租户发现、租户上线(onboarding)、初始化及日志、包/全局过滤器导入导出、菜单导出 |
| `dsis_config_api` | TenantManager `/msp/dsis` | `list-apps` `list-collections` `get-configs` `query-configs` `upsert-config` `delete-config` `import-configs` `export-configs` `duplicate-app` | DSIS 三层配置 `App → Collection → Key/Value` 的 CRUD、层级导入导出、整应用复制 |
| `service_config_api` | 目标服务 `/service-configs`、`/service-info` | `get-config` `validate-config` `query-config` `update-config` `reload-config` `resolve-dsis-target` `list-services` `register-services` | 读取/校验/搜索/修改/热加载服务配置;解析 DSIS 目标;服务注册表维护 |
| `service_debug_api` | 各服务 `/home/service-info`、`/log-level`、`/mml-error` | `get-build-info` `get-log-level` `set-log-level` `get-error-list` `download-error-list` | 运行时诊断:构建信息、动态调整日志级别、MML 错误定义 |
| `pdm_api` | PDM Service | `common`(读) `save` `delete` | 执行已构造好的 PDM 读/写/删 payload |

### 特色能力

- **`duplicate-app`**:一次调用完成 校验源/目标 → 导出 → 替换顶层 app key → 导入 → 校验。失败会带上阶段(export / import / verify)。
- **`resolve-dsis-target`**:从服务配置推导出 DSIS 的 app + collection,再交给 `dsis_config_api` 使用。
- **服务 URL 自动解析**:优先 `service_url` 参数 → `TARGET_SERVICE_URL` → 通过 `/service-info` 注册表查找 → `SERVICE_BASE_URL + TARGET_SERVICE_NAME`。
- **导出的两种形态**:不给 `output_file` 返回结构化数据;给了则写入 MCP 容器本地文件系统(Harmony `/workspace` 不可见)。

---

## 3. 整体架构

```mermaid
flowchart LR
    U[用户] --> H[Harmony 平台<br/>Config Manager Agent]
    H -- "Streamable HTTP<br/>Authorization: Bearer 用户Token" --> M

    subgraph M[configmanager-mcp 容器 :8080/mcp]
        direction TB
        MW[ForwardTokenMiddleware<br/>提取 Bearer → ContextVar]
        S[server.py<br/>MCPServer + 6 个 @mcp.tool]
        SA[skill_apis.py<br/>业务逻辑 / 路径拼装 / 校验]
        AR[api_runtime.py<br/>RuntimeConfig / ApiClient<br/>Token 解析 / 错误脱敏]
        RC[request_context.py<br/>ContextVar 用户Token]
        MW --> S --> SA --> AR
        MW -.set.-> RC
        AR -.get.-> RC
    end

    AR --> TM[TenantManager<br/>/msp /dsis /service-info]
    AR --> SM[SolutionManager]
    AR --> AM[ApplicationManager]
    AR --> PDM[PDM Service]
    AR --> TS[目标服务<br/>/service-configs /log-level /mml-error]
    AR -. 本地/stdio .-> KC[Keycloak<br/>password grant]

    K[(agent-skill/<br/>Agent 定义 + 7 Skills<br/>+ PDM 元数据)] -. 打包进镜像,指导 Agent 路由 .-> H
```

---

## 4. 代码框架(目录)

```
config-manager-mcp-dev/
├── server.py              # 入口:MCPServer、6 个工具声明(Literal 枚举约束 action)、
│                          #   ForwardTokenMiddleware、build_app()、main()(http / stdio)
├── skill_apis.py          # 业务实现:6 个 execute 函数 + 辅助(_dsis_base、_target_service_url、
│                          #   _write_binary、_multipart_file ...)
├── api_runtime.py         # 基础设施:RuntimeConfig(仅读环境变量)、ApiClient(HTTP、Token、
│                          #   code 校验)、unwrap_data、错误脱敏与截断
├── request_context.py     # ContextVar:每请求隔离的用户 Token
├── agent-skill/
│   ├── agents/config-manager.agent.md   # Agent 定义:硬路由规则、确认规则、结果格式
│   └── skills/
│       ├── dfs-app-ui-manager/                  → app_ui_api
│       ├── dfs-application-onboarding-manager/  → application_onboarding_api
│       ├── dfs-dsis-config-manager/             → dsis_config_api
│       ├── dfs-service-config-info-reader/      → service_config_api
│       ├── dfs-service-debug-manager/           → service_debug_api
│       ├── dfs-pdm-domain-knowledge/            → 业务词→表/列/枚举 (metadata/*.csv, reference-knowledge/)
│       └── dfs-pdm-common-query/                → pdm_api (已备好 payload / 写删)
├── harmony-extension/agents/config-manager/     # Harmony 侧 Agent 配置 + system_prompt
├── CICD/value_msp.yaml    # Helm values:端口与各 DFS 服务 URL
├── Dockerfile / docker-compose.yml / .gitlab-ci.yml
├── .vscode/mcp.json       # stdio 本地调试
└── tests/                 # test_server / test_skill_apis / test_api_runtime / test_agent_skills / test_deployment
```

### 分层职责

```mermaid
flowchart TB
    A["接口层 server.py<br/>参数声明 · 枚举约束 · 工具描述 (给 LLM 看的 schema)"]
    B["业务层 skill_apis.py<br/>action 分发 · URL 拼装 · 参数校验 · 确认标志 · 文件读写 · 多步编排"]
    C["运行时层 api_runtime.py<br/>配置读取 · HTTP 调用 · Token 获取 · 响应 code 校验 · 脱敏"]
    D["上下文层 request_context.py<br/>每请求 Token 隔离"]
    A --> B --> C --> D
```

---

## 5. 关键流程

### 5.1 一次工具调用的端到端流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant AG as Config Manager Agent
    participant MW as ForwardTokenMiddleware
    participant T as MCP Tool (server.py)
    participant B as skill_apis.py
    participant C as ApiClient
    participant DFS as DFS 后端服务

    U->>AG: "列出 app X 的 collection"
    AG->>AG: 按硬路由规则选工具 + 选 action
    AG->>MW: POST /mcp (Bearer Token)
    MW->>MW: set_user_token (ContextVar)
    MW->>T: 调用 dsis_config_api(list-collections, app_name)
    T->>B: execute_dsis(...)
    B->>C: request(GET .../applications/X/collections)
    C->>C: _resolve_token()
    C->>DFS: HTTP + Authorization
    DFS-->>C: {code, data}
    C->>C: 校验 code ∉ {0,200} → ApiError(脱敏)
    C-->>B: payload
    B-->>T: unwrap_data(payload)
    T-->>AG: 结构化结果
    MW->>MW: reset_user_token
    AG-->>U: 表格化总结
```

### 5.2 Token 解析策略

```mermaid
flowchart TD
    S([ApiClient._resolve_token]) --> Q{当前请求上下文<br/>有 ContextVar?}
    Q -- "有,Token 非空" --> F[使用转发的用户 Token<br/>不缓存]
    Q -- "有,但为空" --> E[/抛 ApiError:<br/>缺少 bearer token/]
    Q -- "无(stdio/本地)" --> C1{已缓存 token?}
    C1 -- 是 --> R[返回缓存]
    C1 -- 否 --> C2{环境变量中<br/>有静态 Token?}
    C2 -- 是 --> R2[使用并缓存]
    C2 -- 否 --> C3{允许 Keycloak?}
    C3 -- 否 --> N[无 Token]
    C3 -- 是 --> K[Keycloak password grant<br/>KEYCLOAK_* 环境变量]
    K --> R3[获取 access_token 并缓存]
```

### 5.3 Agent 的工具路由(硬规则)

```mermaid
flowchart TD
    Q[用户请求] --> D1{复制/克隆整个<br/>DSIS 应用?}
    D1 -- 是 --> T0[dsis_config_api<br/>duplicate-app]
    D1 -- 否 --> D2{远程入口 / 应用模块<br/>/ 路由?}
    D2 -- 是 --> T1[app_ui_api]
    D2 -- 否 --> D3{应用目录 / 租户 / 上线 /<br/>初始化 / 包 / 菜单?}
    D3 -- 是 --> T2[application_onboarding_api]
    D3 -- 否 --> D4{DSIS app / collection /<br/>key-value?}
    D4 -- 是 --> T3[dsis_config_api]
    D4 -- 否 --> D5{服务配置 / 校验 / 重载 /<br/>注册表?}
    D5 -- 是 --> T4[service_config_api]
    D5 -- 否 --> D6{构建信息 / 日志级别 /<br/>MML 错误?}
    D6 -- 是 --> T5[service_debug_api]
    D6 -- 否 --> D7{PDM 数据<br/>且元数据已验证?}
    D7 -- 是 --> T6[pdm_api]
    D7 -- 否 --> ASK[追问一个澄清问题<br/>或先用 PDM 领域知识 Skill]
```

### 5.4 变更类操作的确认流程

```mermaid
flowchart TD
    I[识别意图] --> R{只读?}
    R -- 是 --> X[立即执行]
    R -- 否 --> DUP{duplicate-app?}
    DUP -- 是 --> X
    DUP -- 否 --> CF[向用户请求明确确认]
    CF --> OK{确认?}
    OK -- 否 --> STOP([终止])
    OK -- 是 --> FLAG{删除类?}
    FLAG -- 是 --> CD[传 confirm_delete=true]
    FLAG -- 否 --> X2[按 schema 调用<br/>不额外编造确认参数]
    CD --> X2
    X --> V[可选:调用读操作验证]
    X2 --> V
```

需确认的操作:App UI 增改删、onboard / initialize / import、DSIS upsert / import / delete、服务配置 update / reload / register、`set-log-level`、PDM save / delete;覆盖已有输出文件需 `overwrite=true`。

### 5.5 DSIS 整应用复制 `duplicate-app`

```mermaid
flowchart TD
    A([source_app, target_app]) --> B{源存在 且<br/>目标不存在?}
    B -- 否 --> Z1[/失败: 校验阶段/]
    B -- 是 --> C[export-configs → MCP 本地 JSON]
    C -- 失败 --> Z2[/失败: export 阶段/]
    C --> D[替换文件顶层 app key → target]
    D --> E[逐 collection / key 导入<br/>PUT configurations/key]
    E -- 失败 --> Z3[/失败: import 阶段/]
    E --> F[重新读取目标<br/>比对 collection / key / value]
    F -- 不一致 --> Z4[/失败: verify 阶段/]
    F --> G([返回文件路径 + 导入报告 + 验证摘要])
```

### 5.6 应用上线与初始化

```mermaid
flowchart LR
    L1[list-applications] --> L2[list-application-tenants]
    L2 --> O[onboard<br/>需确认]
    O --> I[initialize<br/>step_options 可选 · 需确认]
    I --> OK{成功?}
    OK -- 是 --> M[export-menu / export-package 等]
    OK -- 否 --> LG[initialize-logs<br/>timezone 默认 GMT+00:00]
```

### 5.7 服务目标 URL 解析(`service_config_api`)

```mermaid
flowchart TD
    S([需要目标服务 URL]) --> A{参数 service_url?}
    A -- 有 --> U[使用]
    A -- 无 --> B{TARGET_SERVICE_URL?}
    B -- 有 --> U
    B -- 无 --> C{CONFIG_MANAGER_BASE_URL?}
    C -- 有 --> R[从 /service-info 注册表<br/>按 TARGET_SERVICE_NAME 匹配]
    C -- 无 --> D{SERVICE_BASE_URL +<br/>TARGET_SERVICE_NAME?}
    D -- 有 --> P[拼接 → 替换 tenantmanager 段]
    D -- 无 --> X[/失败: 无法解析目标/]
    R --> U
    P --> U
```

### 5.8 PDM 查询(领域知识 → 执行)

```mermaid
flowchart LR
    Q[业务问题<br/>如: 某井上月产量] --> K[dfs-pdm-domain-knowledge<br/>metadata: tables/columns/relations<br/>reference enums]
    K --> AMB{存在歧义?}
    AMB -- 是 --> ASK[向用户列出候选]
    AMB -- 否 --> P[构造 common payload<br/>language=en, tz=GMT+00:00,<br/>writeNullValues=true]
    P --> API[pdm_api operation=common]
    API --> R[结果 + 假设 + 未映射项]
    W[save / delete] --> CF[确认] --> API
```

---

## 6. 安全与可靠性设计

| 机制 | 实现 |
| --- | --- |
| Token 隔离 | `ContextVar` 按请求隔离;转发的用户 Token **不跨请求缓存** |
| 无 Token 拒绝 | HTTP 请求缺少 Bearer 时在调用下游前直接拒绝 |
| 配置来源 | 只读进程环境变量,**不读 `.env`** |
| 错误脱敏 | 失败响应中含 `authorization/cookie/credential/password/secret/token` 的字段替换为 `[REDACTED]`,并截断到 8192 字符 |
| 业务码校验 | 响应体 `{code,data}` 的 code 不在 `{0,200}` 即抛 `ApiError` |
| 枚举约束 | 每个工具的 `action` 用 `Literal` 限定,Agent 无法编造操作 |
| 确认标志 | `confirm_delete`、`overwrite` 显式参数 |
| 超时 | 下游 60 s、Keycloak 30 s |
| 路径安全 | `_segment()` 对路径片段编码;导出文件限定在 `DFS_WORKSPACE_ROOT` 下 |
| 已知风险 | `CICD/value_msp.yaml` 目前含测试凭据,生产前须改为 Secret 引用 |

---

## 7. 运行配置速查

| 类别 | 变量 |
| --- | --- |
| 启动 | `MCP_TRANSPORT`(streamable-http / stdio)、`MCP_HOST`、`PORT`(8080)、`MCP_PATH`(/mcp)、`LOG_LEVEL`、`DFS_WORKSPACE_ROOT` |
| 后端 | `CONFIG_MANAGER_BASE_URL`、`TENANT_MANAGER_SERVICE_URL`、`SOLUTION_MANAGER_SERVICE_URL`、`APPLICATION_MANAGER_SERVICE_URL`、`DSIS_CONFIG_SERVICE_URL`、`PDM_SERVICE_URL`、`PRIVILEGE_SERVICE_URL`、`WF_SCHEDULER_SERVICE_URL`、`MODEL_MANAGER_SERVICE_URL`、`FILE_MANAGER_SERVICE_URL`、`TARGET_SERVICE_URL`、`TARGET_SERVICE_NAME`、`SERVICE_BASE_URL`、`SERVICE_HOST` |
| 本地认证 | `KEYCLOAK_TOKEN_URL`、`KEYCLOAK_CLIENT_ID`、`KEYCLOAK_USERNAME`、`KEYCLOAK_PASSWORD`、可选 `KEYCLOAK_CLIENT_SECRET`、`KEYCLOAK_SCOPE` |

## 8. 部署形态

```mermaid
flowchart LR
    G[GitLab CI<br/>test → build → deploy] --> IMG[Docker 镜像<br/>python:3.12-slim + uv + tini]
    IMG --> K8S[Kubernetes<br/>harmony-configmanager-mcp<br/>Service 80 → 容器 8080]
    HV[CICD/value_msp.yaml<br/>端口 + DFS 服务 URL] --> K8S
    HA[Harmony Agent<br/>http://harmony-configmanager-mcp/mcp<br/>forward_user_token] --> K8S
```

本地开发:`uv sync` → 设置环境变量 → `uv run python server.py`;stdio 调试用 `.vscode/mcp.json`;测试 `uv run pytest -q`。
