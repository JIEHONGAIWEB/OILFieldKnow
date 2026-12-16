# 新建 DFS Application:流程与必需信息(基于 Config Manager MCP)

**来源:** 整理自 config-manager-mcp-dev 的 `skill_apis.py`、`agent-skill/skills/*/SKILL.md`、`harmony-extension/workflows/duplicate-dsis-app`(2026-12-02)。
相关文档:[config-manager-mcp-overview.md](mcp价值-新租户新房间-使用场景-config-manager-mcp-overview.md)、[config-manager-mcp-architecture-zh.md](mcp-架构图展示-config-manager-mcp-architecture-zh.md)

## 1. 先说结论

代码里**没有**单独的 "create application" 接口。新建一个 DFS Application 要跨 3 个 MCP tool 组合完成,各层使用不同的标识符:

| 层 | MCP tool | 后端 | 标识符 |
|---|---|---|---|
| ① DSIS 配置 | `dsis_config_api` | DSIS Config Service | `app_name` |
| ② UI 元数据 | `app_ui_api` | Solution Manager | `app_id` |
| ③ 租户接入 | `application_onboarding_api` | Tenant Manager / Application Manager | `application_id` |

> skill 明确要求:不要把一个 tool 的 selector 用到另一个 tool 上;不要绕过 MCP 直接调 REST。

## 2. 流程图

```mermaid
flowchart TD
    A([新建 Application]) --> B{创建方式}

    B -->|从零创建| C1
    B -->|复制已有 App| D1

    subgraph S1 [① DSIS 配置层 · dsis_config_api → DSIS Config Service]
        C1[import-configs<br/>app_name + import_data/input_file] --> C2[自动 PUT 创建 app]
        C2 --> C3[自动 PUT 创建每个 collection]
        C3 --> C4[PUT 每个 config key=value<br/>value 做 base64]
        D1[duplicate-app<br/>app_name + target_app_name] --> D2{校验}
        D2 -->|源不存在 / 目标已存在 / 同名| X1([报错终止])
        D2 -->|通过| D3[export-configs 到 temp/*.json]
        D3 --> D4[import-configs 改顶层 key 为新名]
        D4 --> D5[导出新 app 比对层级一致]
    end

    C4 --> E1
    D5 --> E1

    subgraph S2 [② UI 元数据层 · app_ui_api → Solution Manager]
        E1[create entry<br/>resource=entry + payload] --> E2[create module<br/>resource=module + payload]
        E2 --> E3[query-by-appid 校验]
    end

    E3 --> F1

    subgraph S3 [③ 租户接入层 · application_onboarding_api → Tenant Manager + Application Manager]
        F1[list-applications / list-tenants<br/>确认 application_id、tenant_id] --> F2{用户确认}
        F2 --> F3[onboard<br/>application_id + tenant_id]
        F3 --> F4{用户确认}
        F4 --> F5[initialize<br/>application_id + tenant_id<br/>+ 可选 step_options]
        F5 -->|失败| F6[initialize-logs<br/>可选 timezone]
        F5 -->|成功| F7[可选: import-package /<br/>import-global-filter]
    end

    F7 --> G([完成])

    %% 后端 Service(虚线 = 该步骤实际调用的后端)
    BE_DSIS[(DSIS Config Service<br/>/dsis/applications/...)]
    BE_SOL[(Solution Manager<br/>apps/remote-entries · modules)]
    BE_TM[(Tenant Manager<br/>/applications · /tenants · onboarding)]
    BE_AM[(Application Manager<br/>/v1/applications/.../initialize · package)]
    BE_REG[(service-info 注册表<br/>Tenant Manager /service-info)]

    C2 -.-> BE_DSIS
    C3 -.-> BE_DSIS
    C4 -.-> BE_DSIS
    D3 -.-> BE_DSIS
    D4 -.-> BE_DSIS
    D5 -.-> BE_DSIS
    E1 -.-> BE_SOL
    E2 -.-> BE_SOL
    E3 -.-> BE_SOL
    F1 -.-> BE_TM
    F3 -.-> BE_TM
    F5 -.-> BE_AM
    F6 -.-> BE_AM
    F7 -.-> BE_AM
    BE_REG -.->|未配置 URL 时发现地址| BE_AM
    BE_REG -.->|未配置 URL 时发现地址| BE_SOL

    %% 每个 Service 一种颜色(后端节点 + 调用它的步骤同色)
    classDef dsis fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef sol fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef tm fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef am fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-width:2px
    classDef reg fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-width:2px,stroke-dasharray:4 3

    class BE_DSIS,C1,C2,C3,C4,D1,D3,D4,D5 dsis
    class BE_SOL,E1,E2,E3 sol
    class BE_TM,F1,F3 tm
    class BE_AM,F5,F6,F7 am
    class BE_REG reg

    style S1 fill:#eff6ff,stroke:#2563eb,stroke-dasharray:4 3
    style S2 fill:#f0fdf4,stroke:#16a34a,stroke-dasharray:4 3
    style S3 fill:#fffbeb,stroke:#9ca3af,stroke-dasharray:4 3
```

> 配色:🔵 蓝 = DSIS Config Service;🟢 绿 = Solution Manager;🟠 橙 = Tenant Manager;🟣 紫 = Application Manager;⚪ 灰 = service-info 注册表。判断/终止节点(菱形、圆角)不着色。

> 图中 `import-package` / `import-global-filter` 走 Application Manager;`export-menu` 不在主流程内,它调用 Solution Manager。

### 2.1 带 DB 表 / 字段的流程图

在上图基础上,把每一步实际读写的表和字段标出来。依据见第 7 节(读后端源码,未连库验证)。

- 方框 = MCP 步骤;圆柱 = 数据库表;**实线** = 流程顺序;**虚线** = 读写,标 `INSERT` / `UPDATE` / `SELECT`。
- 红色边框的 `G1` 是**后端要求但 MCP 没覆盖**的一步(第 7.5 节发现 1)。
- 表名只有带 `@TypeAlias` 的是确认的,其余按实体类名推断;DSIS 存储结构未确认。

```mermaid
flowchart TD
    A([新建 Application]) --> B{创建方式}
    B -->|从零创建| C1
    B -->|复制已有 App| D1

    C1[① import-configs] --> C2[PUT app / collection / config]
    D1[① duplicate-app] --> D2[export → 改名 → import]
    C2 --> E1
    D2 --> E1

    E1[② create entry] --> E2[② create module]
    E2 --> E3[② query-by-appid 校验]
    E3 --> G1

    G1["G1 ⚠ MCP 未覆盖<br/>Tenant Manager POST /application"]
    G1 --> F1

    F1[③ list-applications / list-tenants] --> F3[③ onboard]
    F3 --> F5[③ initialize]
    F5 -->|失败| F6[③ initialize-logs]
    F5 -->|成功| F7[③ import-package /<br/>import-global-filter]
    F6 --> F7
    F7 --> Z([完成])

    %% ---------- DB 表 ----------
    DB_DSIS[("DSIS 存储 · 未确认<br/>INSERT/UPSERT<br/>app → collection → config key<br/>value = base64")]

    DB_ENTRY[("app_remote_entry<br/>INSERT<br/>entry_id · app_id · entry_name<br/>entry_host · entry_path<br/>remote_entry · route_map · child_mfe_map")]
    DB_MODULE[("app_module<br/>INSERT<br/>module_id · tenant_id · app_id<br/>entry_id · entry_name · module_name<br/>module_technology · route<br/>secondary_route · use_exist_entry<br/>remote_entry · exposed_module")]

    DB_APPS[("tenant_apps<br/>INSERT<br/>app_id · app_name · description<br/>is_active · dsis_app_name<br/>row_created_date")]
    DB_APPS_R[("tenant_apps<br/>SELECT<br/>app_id · app_name · is_active<br/>description · dsis_app_name")]
    DB_TINFO[("tenant_info<br/>SELECT<br/>tenant_id · tenant_name · is_active<br/>expired_date · gcp_tenant_id<br/>过期时 UPDATE is_active=false")]

    DB_TIA[("tenant_initiated_apps<br/>INSERT → UPDATE<br/>app_init_id · tenant_id · app_id<br/>app_init_status · reg_service_id<br/>service_init_status · service_init_result<br/>is_active · row_created_date")]
    DB_HIST[("tenant_onboarding_history<br/>INSERT 每次尝试一行<br/>history_id · run_id · tenant_id · app_id<br/>reg_service_id · reg_service_name<br/>service_init_seq · operation_type<br/>status · attempt_no · response_code<br/>response_body · error_message<br/>event_time · row_created_date")]
    DB_REGSVC[("tenant_register_services<br/>SELECT<br/>下游服务及回调地址<br/>字段未逐个核对")]
    DB_TIW[("tenant_initiated_workflows<br/>INSERT/UPDATE<br/>tenant_id · app_id · workflow 名<br/>字段未逐个核对")]

    DB_SSET[("solution_setting<br/>INSERT 经 Solution Manager<br/>setting_id · tenant_id · setting_name<br/>template_type · permission_policy_id<br/>attribute_map_string · is_default")]
    DB_SHELP[("solution_help<br/>INSERT 经 Solution Manager<br/>help_id · tenant_id · help_name<br/>template_type · help_page_url<br/>help_page_path · permission_policy_id<br/>is_default")]
    DB_SMENU[("solution_menu<br/>INSERT 经 Solution Manager<br/>字段未逐个核对")]
    DB_ENT[("entity_type · entity_filter_criteria<br/>SELECT 参考数据<br/>entity_type_id · entity_type<br/>filter_criteria_name · display_name")]
    EXT[("外部系统 · 非本库<br/>Keycloak: role / policy<br/>P7: workspace / user / workflow<br/>PDM: facility type / org unit type / hierarchy")]

    DB_SLOG[("service_log<br/>SELECT initialize-logs<br/>service_name · endpoint · status_code<br/>service_duration_time · log_level<br/>message · message_detail<br/>app_id · tenant_id<br/>row_created_by · row_created_date")]

    DB_GF[("global_filter · global_filter_level<br/>global_filter_level_criteria<br/>INSERT import-global-filter<br/>global_filter_id · global_filter_name · app_id<br/>hierarchy_id · tenant_id · is_active<br/>level: entity_type_id · display_name · sequence_num<br/>criteria: entity_filter_criteria_id · sequence_num")]
    DB_WRC[("workflow_runtime_config<br/>INSERT/UPDATE import-package · 推断<br/>config_key · config_name · is_readonly<br/>is_active · status_check_endpoint<br/>app_id · tenant_id")]

    %% ---------- 步骤 → 表 ----------
    C2 -.-> DB_DSIS
    D2 -.-> DB_DSIS
    E1 -.-> DB_ENTRY
    E2 -.-> DB_MODULE
    E3 -.->|SELECT by app_id| DB_ENTRY
    E3 -.->|SELECT by app_id| DB_MODULE
    G1 -.-> DB_APPS
    F1 -.-> DB_APPS_R
    F1 -.-> DB_TINFO
    F3 -.-> DB_REGSVC
    F3 -.-> DB_TIA
    F3 -.-> DB_HIST
    F3 -.-> DB_TIW
    F5 -.-> DB_SSET
    F5 -.-> DB_SHELP
    F5 -.-> DB_SMENU
    F5 -.-> DB_ENT
    F5 -.-> EXT
    F6 -.-> DB_SLOG
    F7 -.-> DB_GF
    F7 -.-> DB_WRC

    %% ---------- 配色(与上图一致) ----------
    classDef dsis fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef sol fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef tm fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef am fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-width:2px
    classDef ext fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-width:2px,stroke-dasharray:4 3
    classDef gap fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:3px

    class C1,C2,D1,D2,DB_DSIS dsis
    class E1,E2,E3,DB_ENTRY,DB_MODULE,DB_SSET,DB_SHELP,DB_SMENU sol
    class F1,F3,DB_APPS,DB_APPS_R,DB_TINFO,DB_TIA,DB_HIST,DB_REGSVC,DB_TIW tm
    class F5,F6,F7,DB_ENT,DB_SLOG,DB_GF,DB_WRC am
    class EXT ext
    class G1 gap
```

> 配色沿用第 2 节:🔵 DSIS、🟢 Solution Manager、🟠 Tenant Manager、🟣 Application Manager。`initialize` 步骤 F5 用紫色,但其中 `solution_setting` / `solution_help` / `solution_menu` 三张表由 Application Manager **转调 Solution Manager** 写入,所以表节点用绿色。

## 3. 各阶段必需信息

| 阶段 | Tool / action | 必需 | 可选 |
|---|---|---|---|
| ① 从零创建 | `dsis_config_api` / `import-configs` | `app_name` + (`import_data` 或 `input_file`,二选一) | – |
| ① 复制创建 | `dsis_config_api` / `duplicate-app` | `app_name`(源)、`target_app_name`(目标,必须不存在、不能与源同名) | – |
| ② UI 元数据 | `app_ui_api` / `create` | `resource`(`entry` 或 `module`)、`payload` | – |
| ③ 查询目录 | `application_onboarding_api` / `list-applications`、`list-tenants` | 无 | – |
| ③ 接入租户 | `onboard` | `application_id`、`tenant_id` | – |
| ③ 初始化 | `initialize` | `application_id`、`tenant_id` | `step_options`(`[{step, strategy}]`) |
| ③ 初始化日志 | `initialize-logs` | `application_id`、`tenant_id` | `timezone`(默认 `GMT+00:00`) |
| ③ 包/全局过滤器导入 | `import-package` / `import-global-filter` | `application_id`、`input_file` | – |
| ③ 包/全局过滤器导出 | `export-package` / `export-global-filter` | `application_id`、`output_file` | `overwrite` |
| ③ 菜单导出 | `export-menu` | `application_id`、`output_file` | `setting_name`、`help_name`、`overwrite` |

## 4. 行为细节

- **import-configs:** app / collection 不存在时自动创建(PUT),已存在则 upsert;config value 以 base64 作为 `text/plain` 提交。传 `app_name` 覆盖名称时,JSON 必须恰好只有一个顶层 app,且必须用 `input_file`。
- **duplicate-app:** 先校验(源存在、目标不存在、两者不同名),再导出到 `temp/dsis-duplicate-<src>-to-<dst>.json`,以新名导入,最后重新导出新 app 并与源比对,不一致则报错。Harmony 工作流 `duplicate-dsis-app` 做同样的事并逐 collection/key 校验。
- **确认要求:** `onboard`、`initialize`、`import-package`、`import-global-filter` 执行前必须用户明确确认;`app_ui_api` 的 create/update/delete 同样需要确认。
- **推荐顺序(来自 skill 指引):** onboard 之后建议 initialize;initialize 失败后调用 initialize-logs。
- **没有 menu import**,只有 export-menu。
- **认证与 URL 由 MCP 服务处理**(`SERVICE_CONFIG_AUTH_TOKEN`、`ONBOARDING_API_TOKEN`、`TENANT_MANAGER_SERVICE_URL`、`SOLUTION_MANAGER_SERVICE_URL`、`APPLICATION_MANAGER_SERVICE_URL`、`DSIS_CONFIG_SERVICE_URL` 等),用户无需提供。

## 5. 涉及的后端 Service 清单

新建 Application 流程共涉及 **4 个后端 service**(Tenant Manager、DSIS Config、Solution Manager、Application Manager),另有 service-info 注册表用于地址发现,不算独立业务 service。

| # | 后端 Service | 被哪个 MCP tool 调用 | 在本流程中的作用 | 主要接口 | 地址环境变量(未配置时的兜底) |
|---|---|---|---|---|---|
| 1 | **Tenant Manager** | `application_onboarding_api` | 应用目录、租户列表、租户接入(onboard) | `GET /applications`、`GET /tenants`、`GET /application/{app}/tenants`、`POST /tenant/{tenant}/application/{app}/onboarding` | `TENANT_MANAGER_SERVICE_URL`(或 `CONFIG_MANAGER_BASE_URL`;再兜底 `SERVICE_HOST` + `/services/tenantmanager/msp`) |
| 2 | **DSIS Config Service** | `dsis_config_api` | 应用/collection/配置项的创建、导入导出、复制 | `/dsis/applications/{app}`、`/collections/{c}`、`/configurations/{key}`(PUT/GET/DELETE) | `DSIS_CONFIG_SERVICE_URL`(自动补 `/dsis`);未配置时挂在 Tenant Manager msp 基址的 `/dsis` 下 |
| 3 | **Solution Manager** | `app_ui_api`、`application_onboarding_api`(export-menu) | UI 元数据(remote entry、module)的增删改查;菜单导出 | `apps/remote-entries`、`modules`、`GET /solution/app/menu/export` | `SOLUTION_MANAGER_SERVICE_URL`;`app_ui_api` 必须配置,`export-menu` 未配置时按 `solutionmanager` 去 service-info 查 |
| 4 | **Application Manager** | `application_onboarding_api` | 应用初始化及日志、应用包导入导出、全局过滤器导入导出 | `/v1/applications/{app}/tenants/{tenant}/initialize`、`.../initialize/logs`、`.../package/import|export`、`/v1/global-filter/applications/{app}/config/import|export` | `APPLICATION_MANAGER_SERVICE_URL`;未配置时按 `applicationmanager` 去 service-info 查 |

辅助:

| 项 | 说明 |
|---|---|
| service-info 注册表 | Tenant Manager 基址下的 `GET /service-info`,按服务名/URL 关键字匹配 `serviceName`、`serviceUrl`,仅在 Solution Manager / Application Manager 地址未显式配置时使用 |
| 鉴权 | `application_onboarding_api` 只使用 `ONBOARDING_API_TOKEN`;其余 tool 使用 `SERVICE_CONFIG_AUTH_TOKEN`(或 `ONBOARDING_API_TOKEN`) |

### 按 MCP tool 反查

| MCP tool | 调用的后端 service |
|---|---|
| `dsis_config_api` | DSIS Config Service(1 个) |
| `app_ui_api` | Solution Manager(1 个) |
| `application_onboarding_api` | Tenant Manager、Application Manager、Solution Manager(仅 export-menu),再加 service-info 发现(3 个) |

### 不在本流程内的 service

`config-manager-mcp` 的其余工具会调用 PDM Service 和各业务服务(`service_config_api`、`service_debug_api`、`pdm_api`),与新建 Application 无关,此处不计入。

## 6. 未确认事项

- `app_ui_api` 的 `payload` 具体字段在代码中未定义,由 Solution Manager 后端校验;需查后端接口文档或看实际报错。
- `step_options` 中 `step`、`strategy` 的合法取值由 Application Manager 后端决定。
- ①→②→③ 的顺序是根据 skill 指引推断,代码并不强制;本文基于代码阅读,未实际调用 MCP 验证。

## 7. 数据库视角:哪一层动到哪张表、哪些字段

**依据:** 直接读后端源码(`AI-PROJECTS/2-backend-serves/` 下 tenantmanager、applicationmanager、solutionmanager)和本地 Maven 缓存里的 modulemanager jar(2026-12-02)。MCP 本身不碰数据库,下面都是后端 service 落库的内容。

> **表名可信度:** 实体用 `@TypeAlias("xxx")` 的(`service_log`、`global_filter` 等)表名是确认的;其余是按实体类名转 snake_case 推断的(实际映射在 `utils-general` 的 `DataService` 里,本地没有源码)。字段名取自实体类的字段。

### 7.1 总览图

```mermaid
flowchart LR
    subgraph L1 [① dsis_config_api]
        S1[DSIS Config Service]
        T1[(DSIS app / collection / config<br/>存储结构未确认)]
        S1 --> T1
    end

    subgraph L2 [② app_ui_api]
        S2[Solution Manager]
        T2a[(app_remote_entry)]
        T2b[(app_module)]
        S2 --> T2a
        S2 --> T2b
    end

    subgraph L3 [③ application_onboarding_api]
        S3a[Tenant Manager]
        T3a[(tenant_apps)]
        T3b[(tenant_initiated_apps)]
        T3c[(tenant_onboarding_history)]
        T3d[(tenant_initiated_workflows)]
        S3a --> T3a
        S3a --> T3b
        S3a --> T3c
        S3a --> T3d

        S3b[Application Manager]
        T3e[(service_log)]
        T3f[(global_filter / _level / _level_criteria)]
        S3b --> T3e
        S3b --> T3f
        S3b -.->|initialize 转调| S3c[Solution Manager]
        T3g[(solution_setting)]
        T3h[(solution_help)]
        T3i[(solution_menu)]
        S3c --> T3g
        S3c --> T3h
        S3c --> T3i
    end

    S3a -.->|onboard 时回调 Application Manager| S3b

    classDef dsis fill:#dbeafe,stroke:#2563eb
    classDef sol fill:#dcfce7,stroke:#16a34a
    classDef tm fill:#ffedd5,stroke:#ea580c
    classDef am fill:#f3e8ff,stroke:#9333ea
    class S1,T1 dsis
    class S2,T2a,T2b,S3c,T3g,T3h,T3i sol
    class S3a,T3a,T3b,T3c,T3d tm
    class S3b,T3e,T3f am
```

### 7.2 按层级:动哪张表、哪些字段

| 层 | 动作(MCP) | 后端 | 表 | 读/写 | 涉及字段 |
|---|---|---|---|---|---|
| ① | `import-configs` / `duplicate-app` | DSIS Config Service | **未确认**(本地无该服务源码) | 写 | 逻辑层级 app → collection → config key = base64 value |
| ② | `app_ui_api` create `entry` | Solution Manager(modulemanager 库) | `app_remote_entry` | 写 | `entry_id`、`app_id`、`entry_name`、`entry_host`、`entry_path`、`remote_entry`、`route_map`、`child_mfe_map` |
| ② | `app_ui_api` create `module` | Solution Manager(modulemanager 库) | `app_module` | 写 | `module_id`、`tenant_id`、`app_id`、`entry_id`、`entry_name`、`module_name`、`module_technology`、`route`、`secondary_route`、`use_exist_entry`、`remote_entry`、`exposed_module` |
| ③ | `list-applications` | Tenant Manager | `tenant_apps` | 读 | `app_id`、`app_name`、`is_active`、`description`、`dsis_app_name` |
| ③ | `list-tenants` | Tenant Manager | `tenant_info` | 读 | `tenant_id`、`tenant_name`、`is_active`、`expired_date`、`gcp_tenant_id`(读取时若已过期,**会回写** `is_active=false`) |
| ③ | `onboard` | Tenant Manager | `tenant_initiated_apps` | 写 | `app_init_id`、`tenant_id`、`app_id`、`app_init_status`、`reg_service_id`、`service_init_status`、`service_init_result`、`is_active`、`row_created_date` |
| ③ | `onboard` | Tenant Manager | `tenant_onboarding_history` | 写(每次尝试一行) | `history_id`、`run_id`、`tenant_id`、`app_id`、`reg_service_id`、`reg_service_name`、`service_init_seq`、`operation_type`、`status`、`attempt_no`、`response_code`、`response_body`、`error_message`、`event_time`、`row_created_date` |
| ③ | `onboard` | Tenant Manager | `tenant_register_services` | 读 | 注册的下游服务(含 Application Manager)及回调地址,字段未逐个核对 |
| ③ | `onboard`(含 workflow 发布) | Tenant Manager | `tenant_initiated_workflows` | 读/写 | 按 `tenant_id`+`app_id`+workflow 名记录,失败也记 `Failed`;字段未逐个核对 |
| ③ | `initialize-logs` | Application Manager | `service_log` | 读 | 按 `app_id`、`tenant_id`、方法名过滤;字段 `service_name`、`endpoint`、`status_code`、`service_duration_time`、`log_level`、`message`、`message_detail`、`app_id`、`tenant_id`、`row_created_by`、`row_created_date` |
| ③ | `initialize` → settings 步骤 | Application Manager → Solution Manager `/settings` | `solution_setting` | 写 | `setting_id`、`tenant_id`、`setting_name`、`template_type`、`permission_policy_id`、`attribute_map_string`、`is_default` |
| ③ | `initialize` → help 步骤 | Application Manager → Solution Manager `/helps` | `solution_help` | 写 | `help_id`、`tenant_id`、`help_name`、`template_type`、`help_page_url`、`help_page_path`、`permission_policy_id`、`is_default` |
| ③ | `initialize` → menu 步骤 | Application Manager → Solution Manager `/solution/defaultmenu/init`、`/solution/app/menu/import` | `solution_menu` | 写 | 字段定义在共享库 `com.hal.dfs.service.share.entity.SolutionMenu`,未逐个核对 |
| ③ | `initialize` → filter 步骤 | Application Manager | `entity_type`、`entity_filter_criteria`(读);PDM 服务(写 facility type、org unit type、hierarchy) | 读 + 外部写 | 读 `entity_type_id`、`entity_type`、`filter_criteria_name`、`display_name` |
| ③ | `import-global-filter` | Application Manager | `global_filter`、`global_filter_level`、`global_filter_level_criteria` | 写 | 见 7.3 |
| ③ | `import-package` | Application Manager | 部分写 `workflow_runtime_config` | 写 | 见 7.3 |

### 7.3 Application Manager 自有表的字段

| 表 | 主键 | 其余字段 |
|---|---|---|
| `global_filter` | `global_filter_id` | `global_filter_name`、`app_id`、`hierarchy_id`、`tenant_id`、`remark`、`is_active`、`row_created_by/date`、`row_changed_by/date` |
| `global_filter_level` | `global_filter_level_id` | `global_filter_id`、`entity_type_id`、`entity_sub_type_id`、`display_name`、`sequence_num`、`tenant_id`、`remark`、`is_active`、审计字段 |
| `global_filter_level_criteria` | `global_filter_level_criteria_id` | `global_filter_level_id`、`entity_filter_criteria_id`、`filter_criteria_display_name`、`sequence_num`、`is_active`、`remark`、`tenant_id`、审计字段 |
| `entity_type`(参考数据) | `entity_type_id` | `entity_type`、`description` |
| `entity_filter_criteria`(参考数据) | `entity_filter_criteria_id` | `entity_type_id`、`filter_criteria_name`、`display_name`、`is_selected` |
| `workflow_runtime_config` | `workflow_runtime_config_id` | `config_key`、`config_name`、`is_readonly`、`is_active`、`description`、`status_check_endpoint`、`app_id`、`tenant_id`、审计字段 |
| `service_log` | (无 `@Id`,以日志行写入) | 见 7.2 |

### 7.4 不落在这三个库里的写入

`initialize` 还会写这些外部系统,不属于 Tenant / Application / Solution Manager 的表:

| 步骤 | 目标 | 内容 |
|---|---|---|
| role / permission | Keycloak | client 的 role、policy、给用户分配角色 |
| workspace / workflow | P7(pSeven) | 创建 workspace、tenant admin 用户、上传并发布 workflow |
| filter | PDM Service | facility type、org unit type、hierarchy |
| general-settings / unit-setting | Application Manager 自身 | `InitGeneralSettingStep`、`InitApplicationUnitSettingStep` 的落库位置未核对 |

### 7.5 关键发现

1. **`tenant_apps` 里要先有这个 application,`onboard` 才能成功。** 后端的 `getTenantApp(applicationId)` 找不到会报错。它的创建接口是 Tenant Manager 的 `POST /application`(写 `app_id`、`app_name`、`description`、`is_active`、`dsis_app_name`),但 **MCP 的三个 tool 都没有调用它**。所以第 2 节流程图里 ①→②→③ 之间缺这一步,实际可能需要手工或另一个渠道先创建。
2. **三层之间靠字段关联:**
   - ① 的 `app_name` ↔ `tenant_apps.dsis_app_name`
   - ② 的 `app_id` ↔ `tenant_apps.app_id`
   - ③ 的 `application_id` = `tenant_apps.app_id`
   前面文档说"不要混用 selector"的原因就在这里:`dsis_app_name` 是唯一把 DSIS 名字和 app_id 连起来的字段。
3. **`initialize` 的写入大部分不在 Application Manager 自己的库里**,而是转调 Solution Manager、PDM、P7、Keycloak。排查初始化失败时要看 `service_log`(`initialize-logs`),而不是只查 Application Manager 的表。
4. **`list-tenants` 不是纯读**:`TenantmanagerDao.getTenantInfos()` 发现租户过期会回写 `tenant_info.is_active=false`,并且活跃租户列表有进程内缓存(清缓存要重启服务)。

### 7.6 本章未确认事项

- DSIS Config Service 的存储结构:本地没有它的源码。
- 除 `@TypeAlias` 标出的表外,其余表名是推断值。
- `tenant_register_services`、`tenant_initiated_workflows`、`solution_menu` 的字段没有逐个核对。
- `service_log` 具体由哪一步写入没有追到(读取在 `AppInitializeLogService`)。
- `app_module` 的 `@TypeAlias` 是从 jar 常量池读出的 `app_module`,`app_remote_entry` 同理,可信度高于推断值。

## 8. 各层后端服务的主要责任

**依据:** 三个后端的 README / `doc/MICROSERVICE_DESIGN.md`、REST 路径清单、onboarding 与 init step 源码(2026-12-02)。DSIS Config Service 本地没有源码,其职责只能从 MCP 的调用方式反推,已单独标注。

### 8.1 一句话总览

| 层 | 后端 | 一句话职责 | 它**不**负责什么 |
|---|---|---|---|
| ① | DSIS Config Service | 存放应用的配置树(app → collection → config key) | 不管租户、不管 UI、不管初始化 |
| ② | Solution Manager | 管 DFS 前端消费的 UI 元数据:菜单树、页面、help、setting、homepage/dashboard、微前端 entry/module | 不管租户接入流程;不决定"谁该初始化" |
| ③a | Tenant Manager | 租户与应用的**登记册 + 接入编排者**:知道有哪些 app、tenant、下游服务,按顺序回调各服务完成 onboarding | 自己不创建菜单/角色/workflow,只触发并记录结果 |
| ③b | Application Manager | 应用级资源的**执行者**:把一个 app 的菜单、角色、权限、过滤器、workflow 等落到某个租户上 | 不决定何时执行,由 Tenant Manager 回调触发 |

### 8.2 ① DSIS Config Service(职责为推断)

- **主要职责:** 以 `应用 → collection → 配置项` 三级结构保存应用配置,配置值是 `text/plain` 的 base64。接口形态为 `/dsis/applications/{app}`、`/collections/{c}`、`/configurations/{key}` 的 PUT/GET/DELETE。
- **在新建应用流程中的角色:** 提供"应用是什么、怎么配置"的**配置源**。`duplicate-app` 的本质就是把这棵树整体拷贝。
- **与其他层的衔接:** 通过 Tenant Manager 的 `tenant_apps.dsis_app_name` 字段关联到 `app_id`。除此之外它与 ②③ 没有代码层依赖。
- **未确认:** 存储结构、鉴权方式、是否按租户隔离。本地没有源码,以上只来自 MCP 的调用方式。

### 8.3 ② Solution Manager

README 定义:DFS(DecisionSpace)solution/menu 管理微服务,管理 DSIS 菜单树(groups/pages)、homepage board、dashboard 及前端消费的 UI 配置。

| 职责域 | 代表接口 | 落库(表) | 与新建应用的关系 |
|---|---|---|---|
| 微前端注册 | `apps/remote-entries`、`modules`(来自 modulemanager 库) | `app_remote_entry`、`app_module` | **②层的核心**:让前端知道新 app 的入口和路由 |
| 菜单树 | `/menu`、`/menuTree`、`/user/menu`、`/solution/app/menu/import|export`、`/solution/defaultmenu/init` | `solution_menu` | `initialize` 的 menu 步骤调用 |
| Setting / Help | `/settings`、`/helps` | `solution_setting`、`solution_help` | `initialize` 的 setting / help 步骤调用 |
| 用户侧体验 | `/favorites`、`/activities`、`/user-preferences`、`/user/menu/*` | 对应 favorite / activity 等表 | 与新建流程无关 |
| 首页与看板 | `/homepage`、`/board`、`/dashboard/*`、`/v1/landing-pages` | board / dashboard / layout / component / dataset 等表 | 与新建流程无关 |
| 权限联动 | `/permissions`、`/role/{roleId}/policy` | – | 菜单权限与 Keycloak 角色的映射 |

**要点:** Solution Manager 被**两条路径**调用——MCP 的 `app_ui_api` 直接调(②层),以及 Application Manager 在 `initialize` 时转调(③层)。同一个服务、不同入口、写不同的表。

### 8.4 ③a Tenant Manager

接口分组:`/applications`、`/application/{id}/...`、`/tenants`、`/tenant/{id}/...`、`/tenants/{id}/packages`、`/onboarding/progress`、`/onboarding/result`、`/workflows/sync`、`/service-info` 类。

| 职责 | 说明 | 落库(表) |
|---|---|---|
| **应用登记册** | 维护应用目录(`POST/GET /application`),含与 DSIS 的对应名 `dsis_app_name` | `tenant_apps` |
| **租户登记册** | 维护租户、有效期、GCP tenant 映射;过期自动置为非活跃 | `tenant_info` |
| **下游服务注册** | 记录每个应用要接入哪些下游服务及回调地址(`/application/{id}/service`) | `tenant_register_services` |
| **onboarding 编排** | 对租户 + 应用,按注册顺序逐个回调下游服务(包括 Application Manager);每次尝试记一行;收到 `onboarding/result` 回调后再触发下一个服务;失败则停止后续服务 | `tenant_initiated_apps`、`tenant_onboarding_history` |
| **进度查询** | `onboarding/progress` 汇总同一次 run 里各服务最新状态 | 读 `tenant_onboarding_history` |
| **workflow 同步** | 把应用的 workflow 发布给租户并记录成败 | `tenant_initiated_workflows` |
| **Keycloak 客户端初始化** | 新建租户时创建 privilege client、角色、给 service account 授 DSIS config 角色 | Keycloak(非本库) |
| **租户包管理** | `/tenants/{id}/packages` 及 members | `tenant_packages`、`tenant_package_instances` |
| **服务地址发现** | `/service-info`,MCP 在未配置 URL 时用它找 Solution/Application Manager | – |

**要点:** 它是**协调者**,自己几乎不做业务落地。`onboard` 做的是"登记 + 触发 + 记账",真正干活的是被它回调的服务。

### 8.5 ③b Application Manager

README 定义:集中管理应用级 onboarding 资源;由 Tenant Manager 在 onboarding 时调用,执行 initialize / export / import,并记录初始化日志。

**`initialize` 是一条步骤流水线**(`InitializationExecutor`,每步独立容错,单步失败不阻断后续步骤;每步可配 `SKIP_IF_EXISTS` 等 strategy,对应 MCP 的 `step_options`):

| 步骤类 | 落地到哪 | 内容 |
|---|---|---|
| `InitApplicationMenuStep` | Solution Manager | 初始化默认菜单、导入应用菜单 |
| `InitApplicationHelpStep` | Solution Manager | 创建 help |
| `InitApplicationSettingStep` | Solution Manager | 创建 setting |
| `InitApplicationRoleStep` | Keycloak | 创建 client role,给用户分配角色 |
| `InitApplicationPermissionStep` | Keycloak | 创建权限 / policy |
| `InitApplicationFilterStep` | PDM Service | 创建 facility type、org unit type、hierarchy;读 `entity_type`、`entity_filter_criteria` |
| `InitApplicationWorkspaceStep` | P7 | 创建 workspace、租户管理员用户 |
| `InitApplicationWorkflowStep` | P7 | 上传并发布 workflow |
| `InitGeneralSettingStep`、`InitApplicationUnitSettingStep` | 落库位置未核对 | 通用设置、单位设置 |

其余职责:

| 职责 | 接口 | 落库(表) |
|---|---|---|
| 初始化日志 | `/initialize/logs` | `service_log` |
| 同租户同应用的并发保护 | `AppInitializeService` 的 in-flight 守卫(key = `tenantId::applicationId`) | 内存,不落库 |
| 应用包导入导出 | `/package/import|export` | 含 `workflow_runtime_config`(推断) |
| 全局过滤器 | `/global-filter/applications/{id}/config|import|export|data|hierarchies` | `global_filter`、`global_filter_level`、`global_filter_level_criteria` |
| workflow 运行时配置 | `/workflow-runtime-config/*` | `workflow_runtime_config` |
| 通用设置 | `/general-settings` | 未核对 |

**要点:** 它是**执行者 + 适配层**:对外屏蔽 Keycloak、P7、PDM、Solution Manager 四种不同系统,对 Tenant Manager 只暴露一个 `initialize`。设计文档把"新增资源类别 = 新增一个独立 step"作为扩展策略。

### 8.6 责任边界与协作关系

```mermaid
flowchart LR
    MCP[Config Manager MCP]

    DSIS[DSIS Config Service<br/>配置源]
    SOL[Solution Manager<br/>UI 元数据]
    TM[Tenant Manager<br/>登记册 + 编排者]
    AM[Application Manager<br/>执行者 + 适配层]

    KC[Keycloak]
    P7[P7 Workflow]
    PDM[PDM Service]

    MCP -->|① dsis_config_api| DSIS
    MCP -->|② app_ui_api| SOL
    MCP -->|③ list / onboard| TM
    MCP -->|③ initialize / logs / package| AM

    TM -->|onboarding 回调| AM
    AM -->|menu / help / setting| SOL
    AM --> KC
    AM --> P7
    AM --> PDM
    TM -->|创建 privilege client| KC
    TM -->|workflow 发布| P7
    AM -->|onboarding/result 回调| TM

    classDef dsis fill:#dbeafe,stroke:#2563eb
    classDef sol fill:#dcfce7,stroke:#16a34a
    classDef tm fill:#ffedd5,stroke:#ea580c
    classDef am fill:#f3e8ff,stroke:#9333ea
    classDef ext fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    class DSIS dsis
    class SOL sol
    class TM tm
    class AM am
    class KC,P7,PDM,MCP ext
```

- **MCP 同时直连 Tenant Manager 和 Application Manager**:`onboard` 走 Tenant Manager,`initialize` 直接走 Application Manager。后端设计里 Application Manager 的主调用方是 Tenant Manager,MCP 的 `initialize` 是绕过编排者直接触发,所以 `tenant_initiated_apps` 的状态不一定随之更新(未验证,需要实测)。
- **回调是双向的**:Tenant Manager 调 Application Manager,Application Manager 再通过 `onboarding/result` 回调 Tenant Manager 报结果。
- **职责分离的好处**:加一种新资源只需在 Application Manager 加一个 step;加一个新下游服务只需在 Tenant Manager 注册。

### 8.7 本节未确认事项

- DSIS Config Service 的内部职责:无源码,全是推断。
- 上一条"MCP 直连 `initialize` 是否会更新 Tenant Manager 的状态表"没有读代码验证,需要看 Application Manager 的 `initialize` 完成后是否回调 `onboarding/result`。
- `InitGeneralSettingStep`、`InitApplicationUnitSettingStep` 的落库位置。
- Application Manager 设计文档写的是 Java 11,README 与 AGENTS 写 JDK 17,版本描述不一致,不影响本节结论。
