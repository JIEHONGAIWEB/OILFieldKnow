# Config Manager MCP: Detailed Documentation (English)

**来源:** `config-manager-mcp-dev/docs/ARCHITECTURE.md`(2026-12-01 收录;以仓库文档为准)
**关联:** [中文版](mcp-架构图展示-config-manager-mcp-architecture-zh.md)


## 1. What It Is

`configmanager-mcp` is an **MCP (Model Context Protocol) server**. It consolidates the configuration-management REST APIs that are spread across several DFS backend microservices into **six business tools**. The tools are exposed over Streamable HTTP to the Config Manager Agent on the Harmony platform. For local debugging in VS Code, the server can also run over stdio.

| Value | Description |
| --- | --- |
| Single entry point | The agent calls 6 MCP tools instead of many DFS REST endpoints |
| Unified authentication | Forwards the user's Bearer token; falls back to a Keycloak password grant for local runs |
| Unified safety | Confirmation flags for destructive operations, `overwrite` for file replacement, redacted error responses |
| Business encapsulation | Multi-step flows (e.g. DSIS app duplication) are wrapped into one atomic action |
| Domain knowledge | PDM metadata and enums ship in the image to help the agent build correct PDM queries |

---

## 2. The Six Tools

| Tool | Backend | action / operation | Purpose |
| --- | --- | --- | --- |
| `app_ui_api` | SolutionManager | `list` `query-by-appid` `create` `update` `delete` (`resource`: entry / module) | Manage frontend Remote Entry and Module metadata |
| `application_onboarding_api` | TenantManager / ApplicationManager / SolutionManager | `list-applications` `list-tenants` `list-application-tenants` `onboard` `initialize` `initialize-logs` `export-package` `import-package` `export-global-filter` `import-global-filter` `export-menu` | Application/tenant discovery, tenant onboarding, initialization and logs, package/global-filter transfer, menu export |
| `dsis_config_api` | TenantManager `/msp/dsis` | `list-apps` `list-collections` `get-configs` `query-configs` `upsert-config` `delete-config` `import-configs` `export-configs` `duplicate-app` | CRUD on the DSIS `App → Collection → Key/Value` hierarchy, import/export, whole-app duplication |
| `service_config_api` | Target service `/service-configs`, `/service-info` | `get-config` `validate-config` `query-config` `update-config` `reload-config` `resolve-dsis-target` `list-services` `register-services` | Read, validate, search, update, and reload service configuration; resolve DSIS targets; maintain the service registry |
| `service_debug_api` | Service `/home/service-info`, `/log-level`, `/mml-error` | `get-build-info` `get-log-level` `set-log-level` `get-error-list` `download-error-list` | Runtime diagnostics: build info, dynamic log levels, MML error definitions |
| `pdm_api` | PDM Service | `common` (read) `save` `delete` | Execute prepared PDM read/write/delete payloads |

### Notable Capabilities

- **`duplicate-app`**: one call validates source/target, exports, rewrites the top-level app key, imports, and verifies. Failures report the stage (export / import / verify).
- **`resolve-dsis-target`**: derives the DSIS app and collection from a service's configuration, to be used with `dsis_config_api`.
- **Automatic service URL resolution**: `service_url` argument → `TARGET_SERVICE_URL` → `/service-info` registry lookup → `SERVICE_BASE_URL` + `TARGET_SERVICE_NAME`.
- **Two export modes**: without `output_file` the result is returned as structured data; with it, the file is written to the MCP container's filesystem (not visible in Harmony `/workspace`).

---

## 3. Overall Architecture

```mermaid
flowchart LR
    U[User] --> H[Harmony platform<br/>Config Manager Agent]
    H -- "Streamable HTTP<br/>Authorization: Bearer user token" --> M

    subgraph M[configmanager-mcp container :8080/mcp]
        direction TB
        MW[ForwardTokenMiddleware<br/>extract Bearer → ContextVar]
        S[server.py<br/>MCPServer + 6 @mcp.tool]
        SA[skill_apis.py<br/>business logic / paths / validation]
        AR[api_runtime.py<br/>RuntimeConfig / ApiClient<br/>token resolution / error redaction]
        RC[request_context.py<br/>ContextVar user token]
        MW --> S --> SA --> AR
        MW -.set.-> RC
        AR -.get.-> RC
    end

    AR --> TM[TenantManager<br/>/msp /dsis /service-info]
    AR --> SM[SolutionManager]
    AR --> AM[ApplicationManager]
    AR --> PDM[PDM Service]
    AR --> TS[Target service<br/>/service-configs /log-level /mml-error]
    AR -. local/stdio .-> KC[Keycloak<br/>password grant]

    K[(agent-skill/<br/>agent definition + 7 skills<br/>+ PDM metadata)] -. packaged in image, guides agent routing .-> H
```

---

## 4. Code Structure

```
config-manager-mcp-dev/
├── server.py              # Entry: MCPServer, 6 tool declarations (Literal-constrained actions),
│                          #   ForwardTokenMiddleware, build_app(), main() (http / stdio)
├── skill_apis.py          # Business logic: 6 execute functions + helpers (_dsis_base,
│                          #   _target_service_url, _write_binary, _multipart_file, ...)
├── api_runtime.py         # Infrastructure: RuntimeConfig (env vars only), ApiClient (HTTP,
│                          #   token, code check), unwrap_data, error redaction/truncation
├── request_context.py     # ContextVar: per-request user token
├── agent-skill/
│   ├── agents/config-manager.agent.md   # Agent definition: hard routing, confirmation, output format
│   └── skills/
│       ├── dfs-app-ui-manager/                  → app_ui_api
│       ├── dfs-application-onboarding-manager/  → application_onboarding_api
│       ├── dfs-dsis-config-manager/             → dsis_config_api
│       ├── dfs-service-config-info-reader/      → service_config_api
│       ├── dfs-service-debug-manager/           → service_debug_api
│       ├── dfs-pdm-domain-knowledge/            → business terms → tables/columns/enums
│       └── dfs-pdm-common-query/                → pdm_api (prepared payloads, writes/deletes)
├── harmony-extension/agents/config-manager/     # Harmony-side agent settings + system prompt
├── CICD/value_msp.yaml    # Helm values: port and DFS service URLs
├── Dockerfile / docker-compose.yml / .gitlab-ci.yml
├── .vscode/mcp.json       # stdio local debugging
└── tests/                 # test_server / test_skill_apis / test_api_runtime / test_agent_skills / test_deployment
```

### Layers

```mermaid
flowchart TB
    A["Interface layer – server.py<br/>parameters · enum constraints · tool descriptions (the schema the LLM sees)"]
    B["Business layer – skill_apis.py<br/>action dispatch · URL building · validation · confirmation flags · file IO · multi-step orchestration"]
    C["Runtime layer – api_runtime.py<br/>config · HTTP · token acquisition · response code check · redaction"]
    D["Context layer – request_context.py<br/>per-request token isolation"]
    A --> B --> C --> D
```

---

## 5. Key Flows

### 5.1 End-to-end tool call

```mermaid
sequenceDiagram
    participant U as User
    participant AG as Config Manager Agent
    participant MW as ForwardTokenMiddleware
    participant T as MCP Tool (server.py)
    participant B as skill_apis.py
    participant C as ApiClient
    participant DFS as DFS backend

    U->>AG: "List collections of app X"
    AG->>AG: apply hard routing, pick tool + action
    AG->>MW: POST /mcp (Bearer token)
    MW->>MW: set_user_token (ContextVar)
    MW->>T: dsis_config_api(list-collections, app_name)
    T->>B: execute_dsis(...)
    B->>C: request(GET .../applications/X/collections)
    C->>C: _resolve_token()
    C->>DFS: HTTP + Authorization
    DFS-->>C: {code, data}
    C->>C: code not in {0,200} → ApiError (redacted)
    C-->>B: payload
    B-->>T: unwrap_data(payload)
    T-->>AG: structured result
    MW->>MW: reset_user_token
    AG-->>U: tabular summary
```

### 5.2 Token resolution

```mermaid
flowchart TD
    S([ApiClient._resolve_token]) --> Q{ContextVar set<br/>for this request?}
    Q -- "yes, non-empty" --> F[Use forwarded user token<br/>never cached]
    Q -- "yes, empty" --> E[/ApiError: missing bearer token/]
    Q -- "no (stdio / local)" --> C1{Cached token?}
    C1 -- yes --> R[Return cached]
    C1 -- no --> C2{Static token<br/>in env?}
    C2 -- yes --> R2[Use and cache]
    C2 -- no --> C3{Keycloak allowed?}
    C3 -- no --> N[No token]
    C3 -- yes --> K[Keycloak password grant<br/>KEYCLOAK_* env vars]
    K --> R3[Obtain access_token and cache]
```

### 5.3 Agent tool routing (hard rules)

```mermaid
flowchart TD
    Q[User request] --> D1{Duplicate/clone/copy<br/>a whole DSIS app?}
    D1 -- yes --> T0[dsis_config_api<br/>duplicate-app]
    D1 -- no --> D2{Remote entries / modules<br/>/ routes?}
    D2 -- yes --> T1[app_ui_api]
    D2 -- no --> D3{App catalog / tenants / onboarding /<br/>initialization / packages / menu?}
    D3 -- yes --> T2[application_onboarding_api]
    D3 -- no --> D4{DSIS app / collection /<br/>key-value?}
    D4 -- yes --> T3[dsis_config_api]
    D4 -- no --> D5{Service config / validate /<br/>reload / registry?}
    D5 -- yes --> T4[service_config_api]
    D5 -- no --> D6{Build info / log level /<br/>MML errors?}
    D6 -- yes --> T5[service_debug_api]
    D6 -- no --> D7{PDM data with<br/>verified metadata?}
    D7 -- yes --> T6[pdm_api]
    D7 -- no --> ASK[Ask one clarifying question<br/>or use the PDM domain-knowledge skill first]
```

### 5.4 Confirmation flow for mutations

```mermaid
flowchart TD
    I[Identify intent] --> R{Read-only?}
    R -- yes --> X[Execute immediately]
    R -- no --> DUP{duplicate-app?}
    DUP -- yes --> X
    DUP -- no --> CF[Ask the user for explicit confirmation]
    CF --> OK{Confirmed?}
    OK -- no --> STOP([Stop])
    OK -- yes --> FLAG{Delete?}
    FLAG -- yes --> CD[Pass confirm_delete=true]
    FLAG -- no --> X2[Call per schema<br/>no invented confirmation args]
    CD --> X2
    X --> V[Optional: verify with a read action]
    X2 --> V
```

Operations requiring confirmation: App UI create/update/delete, onboard/initialize/import, DSIS upsert/import/delete, service config update/reload/register, `set-log-level`, PDM save/delete. Replacing an existing output file requires `overwrite=true`.

### 5.5 DSIS whole-app duplication (`duplicate-app`)

```mermaid
flowchart TD
    A([source_app, target_app]) --> B{Source exists and<br/>target does not?}
    B -- no --> Z1[/Fail: validation stage/]
    B -- yes --> C[export-configs → MCP-local JSON]
    C -- fails --> Z2[/Fail: export stage/]
    C --> D[Rewrite top-level app key → target]
    D --> E[Import per collection / key<br/>PUT configurations/key]
    E -- fails --> Z3[/Fail: import stage/]
    E --> F[Re-read target and compare<br/>collections / keys / values]
    F -- mismatch --> Z4[/Fail: verify stage/]
    F --> G([Return file path + import report + verified summary])
```

### 5.6 Application onboarding and initialization

```mermaid
flowchart LR
    L1[list-applications] --> L2[list-application-tenants]
    L2 --> O[onboard<br/>confirmation required]
    O --> I[initialize<br/>optional step_options · confirmation required]
    I --> OK{Success?}
    OK -- yes --> M[export-menu / export-package ...]
    OK -- no --> LG[initialize-logs<br/>timezone default GMT+00:00]
```

### 5.7 Target service URL resolution (`service_config_api`)

```mermaid
flowchart TD
    S([Need target service URL]) --> A{service_url argument?}
    A -- yes --> U[Use it]
    A -- no --> B{TARGET_SERVICE_URL?}
    B -- yes --> U
    B -- no --> C{CONFIG_MANAGER_BASE_URL?}
    C -- yes --> R[Look up /service-info registry<br/>by TARGET_SERVICE_NAME]
    C -- no --> D{SERVICE_BASE_URL +<br/>TARGET_SERVICE_NAME?}
    D -- yes --> P[Compose; replace the tenantmanager segment]
    D -- no --> X[/Fail: cannot resolve target/]
    R --> U
    P --> U
```

### 5.8 PDM query (domain knowledge → execution)

```mermaid
flowchart LR
    Q[Business question<br/>e.g. last month's production for a well] --> K[dfs-pdm-domain-knowledge<br/>metadata: tables/columns/relations<br/>reference enums]
    K --> AMB{Ambiguity?}
    AMB -- yes --> ASK[List candidates for the user]
    AMB -- no --> P[Build common payload<br/>language=en, tz=GMT+00:00,<br/>writeNullValues=true]
    P --> API[pdm_api operation=common]
    API --> R[Result + assumptions + unmapped inputs]
    W[save / delete] --> CF[Confirm] --> API
```

---

## 6. Safety and Reliability

| Mechanism | Implementation |
| --- | --- |
| Token isolation | Per-request `ContextVar`; forwarded user tokens are **never cached across requests** |
| Reject missing token | HTTP calls without a Bearer token are rejected before any downstream request |
| Config source | Process environment variables only; **no `.env` file** |
| Error redaction | Failure payload fields containing `authorization/cookie/credential/password/secret/token` become `[REDACTED]`; output truncated at 8192 chars |
| Business code check | Response `{code,data}` with code not in `{0,200}` raises `ApiError` |
| Enum constraints | Each tool's `action` is a `Literal`, so the agent cannot invent operations |
| Confirmation flags | Explicit `confirm_delete` and `overwrite` parameters |
| Timeouts | 60 s downstream, 30 s Keycloak |
| Path safety | `_segment()` encodes path segments; exports resolve under `DFS_WORKSPACE_ROOT` |
| Known risk | `CICD/value_msp.yaml` currently contains test credentials; replace with Secret references before production |

---

## 7. Runtime Configuration Quick Reference

| Category | Variables |
| --- | --- |
| Startup | `MCP_TRANSPORT` (streamable-http / stdio), `MCP_HOST`, `PORT` (8080), `MCP_PATH` (/mcp), `LOG_LEVEL`, `DFS_WORKSPACE_ROOT` |
| Backends | `CONFIG_MANAGER_BASE_URL`, `TENANT_MANAGER_SERVICE_URL`, `SOLUTION_MANAGER_SERVICE_URL`, `APPLICATION_MANAGER_SERVICE_URL`, `DSIS_CONFIG_SERVICE_URL`, `PDM_SERVICE_URL`, `PRIVILEGE_SERVICE_URL`, `WF_SCHEDULER_SERVICE_URL`, `MODEL_MANAGER_SERVICE_URL`, `FILE_MANAGER_SERVICE_URL`, `TARGET_SERVICE_URL`, `TARGET_SERVICE_NAME`, `SERVICE_BASE_URL`, `SERVICE_HOST` |
| Local auth | `KEYCLOAK_TOKEN_URL`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_USERNAME`, `KEYCLOAK_PASSWORD`, optional `KEYCLOAK_CLIENT_SECRET`, `KEYCLOAK_SCOPE` |

## 8. Deployment

```mermaid
flowchart LR
    G[GitLab CI<br/>test → build → deploy] --> IMG[Docker image<br/>python:3.12-slim + uv + tini]
    IMG --> K8S[Kubernetes<br/>harmony-configmanager-mcp<br/>Service 80 → container 8080]
    HV[CICD/value_msp.yaml<br/>port + DFS service URLs] --> K8S
    HA[Harmony agent<br/>http://harmony-configmanager-mcp/mcp<br/>forward_user_token] --> K8S
```

Local development: `uv sync` → set environment variables → `uv run python server.py`. For stdio debugging use `.vscode/mcp.json`. Run tests with `uv run pytest -q`.
