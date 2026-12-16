# dspdm-mcp 分析:架构、流程与 DB 表 / 字段

**来源:** 直接读源码 `AI-PROJECTS/3-AI-agents/dspdm-mcp-dev/dspdm-mcp-dev`(2026-12-02):`server.py`、`tools/query.py`、`tools/sql_guard.py`、`tools/entities.py`、`tools/glossary.py`、`infra/*`、`deploy/sql/001_tenant_isolation.sql`、`evaluate/BASELINE.md`,以及仓库自带的 `README.md`、`AGENTS.md`、`docs/ARCHITECTURE.md`。
**相关文档:**
- [dspdm-mcp.md](../../api/mcp/dspdm-mcp.md):此前的摘要说明,**只读了项目文档、没读源码**。本文在它之上补源码级的表、字段、SQL 与流程图,不重复它的工具说明。
- [dspdm-services-analysis.md](api-流程传过-dspdm-services-analysis.md):后端服务分析,格式参照它。
- [dspdm-repositories-framework.md](pdm-框架结构-dspdm-repositories-framework.md):仓库地图。

**验证程度:** 只读代码,**没有运行服务、没有连库、没有跑测试**。表名与字段取自代码里的 SQL 文本,可信度高。库里视图的真实定义不在这个仓库,标「未核对」。

## 1. 先说结论

1. **它不调用 dspdm-services。** 两者是完全独立的两条路,不要混用:

   | | dspdm-services | dspdm-mcp |
   |---|---|---|
   | 语言 | Java(MSP / JAX-RS) | Python(MCP,Streamable HTTP) |
   | 访问数据的方式 | REST 接口,经元数据驱动的通用 DAO | **直接连 Postgres,执行 LLM 生成的 SELECT** |
   | 读写 | 读写都有 | **只读** |
   | 访问对象 | 业务表(WELL、FACILITY…),按 `BUSINESS_OBJECT` 元数据 | **`vw_*` 视图**(`vw_well_basic_info` 等),按目录库里的视图描述 |
   | 租户隔离 | JWT 租户 + `app.current_tenant` 会话变量(靠库内 RLS) | JWT 租户 + **SQL 里注入 `TENANT_ID` 谓词**(库内 RLS 对它无效,见第 8 节) |
   | 调用方 | 前端、WPO、business-api | Harmony Agent |

   两者在本仓库里**没有任何代码引用对方**。`vw_*` 视图是否建在 dspdm-services 同一套数据之上,我在 `AAA-data-web-pdm` 下搜 `vw_well_basic_info`、`dfs_ai` 都没有命中,**未核对**。
2. **三个只读工具:** `query_database`(自然语言转 SQL)、`resolve_entity`(名字校验)、`get_entity_card`(井 / 油田 / 资产卡片)。
3. **连 3 个 Postgres 库**(同一台服务器上的不同库):

   | 库 | 配置键 | 内容 | 读写 |
   |---|---|---|---|
   | 目录库 | `DSPDM_AI_DB_NAME`(`harmony_dfs`) | `dfs_ai.view_schema`、`dfs_ai.sql_example`、`dfs_ai.mcp`(含 pgvector 向量) | 只读 |
   | 执行库 | `DSPDM_DB_NAME`(`dspdm_model`) | 生产数据视图 `vw_*` | 只读(见发现 2:连接角色其实有写权限) |
   | `dfs_solution` | 无独立连接 | 三个视图通过 `postgres_fdw` 读它(wim、wpo schema) | 间接 |
4. **一次 `query_database` 的核心是:检索 → LLM 写 SQL → 解析并加固 → 成本预检 → 只读执行 → 按行数分层返回。** SQL 守卫(`sql_guard.py`)是租户边界的**全部**,不是纵深防御之一。
5. **"元数据驱动"在这里指另一件事。** dspdm-services 的元数据是 `BUSINESS_OBJECT` / `BUSINESS_OBJECT_ATTR`;dspdm-mcp 的"元数据"是目录库里的 `view_schema`(每个视图的用途、列定义、示例问题、路由信息)和 `sql_example`(已验证的示例 SQL)。LLM 靠这些描述去选视图,**不靠硬编码的表结构**。

## 2. 模块与调用关系

```mermaid
flowchart LR
    H["Harmony Agent 服务<br/>MCP /mcp · Bearer 用户 JWT"]

    subgraph SRV ["dspdm-mcp 进程 · server.py · 端口 2040"]
        A["ForwardTokenAuth<br/>ASGI 中间件"]
        S["MCPServer dspdm<br/>3 个工具 readOnlyHint"]
        Q["tools/query.py<br/>query_database"]
        E["tools/entities.py<br/>resolve_entity · get_entity_card"]
        G["tools/sql_guard.py<br/>sqlglot 语法树守卫"]
        GL["tools/glossary.py<br/>domain_glossary.json"]
        X["tools/excel_export.py<br/>infra/file_client.py"]
        TS["infra/tenant_session.py<br/>bind_tenant"]
        TT["infra/tenant_settings.py<br/>租户级参数 60 秒缓存"]
        RC["infra/request_context.py<br/>ContextVar 租户 + token"]
        RM["infra/remote_config.py<br/>启动时合并 DSIS 配置"]
    end

    KC["Keycloak JWKS"]
    LLM["Harmony LLM 代理<br/>嵌入 + 生成 SQL"]
    CAT[("目录库 harmony_dfs<br/>dfs_ai.view_schema<br/>dfs_ai.sql_example<br/>dfs_ai.mcp")]
    EXE[("执行库 dspdm_model<br/>vw_* 视图")]
    FDW[("dfs_solution<br/>wim · wpo<br/>postgres_fdw")]
    FM["File Manager"]
    DSIS["DSIS Config Service"]

    H --> A --> S
    A -.验签.-> KC
    A --> RC
    S --> Q
    S --> E
    Q --> GL
    Q --> G
    Q --> TT
    Q --> TS
    Q --> X
    Q -->|"嵌入 / 生成"| LLM
    Q -->|"检索视图与示例"| CAT
    TT -->|"读租户参数"| CAT
    Q -->|"受守卫的 SELECT"| EXE
    E --> TS
    E -->|"固定 SQL"| EXE
    EXE -.三个视图.-> FDW
    X -->|"用用户 token 上传"| FM
    RM -.启动.-> DSIS

    classDef srv fill:#dbeafe,stroke:#2563eb
    classDef db fill:#ffedd5,stroke:#ea580c
    classDef ext fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    class A,S,Q,E,G,GL,X,TS,TT,RC,RM srv
    class CAT,EXE,FDW db
    class H,KC,LLM,FM,DSIS ext
```

| 文件 | 行数 | 职责 |
|---|---|---|
| `server.py` | 317 | 加载远程配置、注册 3 个工具、`ForwardTokenAuth` 中间件、建 ASGI 应用 |
| `tools/query.py` | 1556 | `query_database` 全流程:检索(BM25 + 向量 + RRF)、提示词、生成与修复、执行、分层、遥测 |
| `tools/sql_guard.py` | 478 | 对模型写的 SQL 做语法树校验与改写 |
| `tools/entities.py` | 710 | 实体解析与实体卡片,**固定 SQL**,不经 LLM |
| `tools/glossary.py` + `domain_glossary.json` | 140 | 用户用语映射到规范术语,并提取"层级 / 指标 / 时间"意图 |
| `infra/` | 约 300 | 请求上下文、租户会话、租户参数、远程配置、File Manager 客户端 |
| `tests/` | 约 3500 | 17 个测试文件加手动冒烟脚本 `check_client.py`,含 SQL 守卫 524 行、实体 424 行、遥测 310 行 |

## 3. 工具一览

| 工具 | 参数 | 是否用 LLM | 访问的库 | 备注 |
|---|---|---|---|---|
| `query_database` | `question` | 是(嵌入 + 生成 SQL) | 目录库 + 执行库 | `question` 必须自包含,工具看不到对话 |
| `resolve_entity` | `name`、`declared_type` | 否 | 执行库 | 返回状态:`resolved` / `ambiguous_type` / `type_mismatch` / `fuzzy_suggest` / `not_found` |
| `get_entity_card` | `entity_type`(well / field / asset)、`entity_id` | 否 | 执行库 | 返回前端渲染用的卡片块 |

三个工具都标了 `readOnlyHint=True`,Harmony 因此不会为每次调用挂起等待人工批准。

## 4. 认证与租户:一次请求怎么确定"你是谁"

```mermaid
sequenceDiagram
    participant H as Harmony
    participant A as ForwardTokenAuth
    participant K as Keycloak JWKS
    participant R as ContextVar
    participant T as 工具

    H->>A: HTTP 请求(任意方法)
    A->>R: set_user_token(Bearer)
    A->>R: set_user_tenant("")  先清空,防串租户
    alt 非 POST 或未配置 JWKS
        A->>T: 直接放行(租户为空)
    else POST
        A->>A: 缓冲请求体,判断是否含 tools/call
        alt 不是 tools/call 如 initialize、tools/list
            A->>T: 放行,无需 token
        else tools/call
            A->>K: PyJWKClient 取签名公钥
            A->>A: 校验 RS256 签名 + exp,issuer 仅在配置时校验,不校验 audience
            A->>A: 读 tenantid claim,为空则 401
            A->>R: set_user_tenant(tenant)
            A->>T: 放行,重放请求体
        end
    end
    T->>R: current_user_tenant()
    Note over T: 租户为空则拒绝<br/>Database query failed: no tenant
```

要点:
- 租户**只来自已验签 token 的 `tenantid` claim**(可由 `DSPDM_TENANT_JWT_CLAIM` 改名),工具参数里没有租户或用户。
- 只有 `tools/call` 被校验,`tools/list` 与 `initialize` 开放,是为了让 Harmony 在建库时发现工具。
- 中间件还把原始 Bearer token 存进 `ContextVar`,导出 Excel 时用它以**用户身份**调用 File Manager。
- 与 `rag-mcp` 同一模式(文档自述)。

## 5. `query_database` 主流程

```mermaid
flowchart TD
    Q(["question 自包含的自然语言"]) --> T0{"有租户?"}
    T0 -->|否| E0(["no_tenant<br/>Database query failed: no tenant"])
    T0 -->|是| S1["_effective_settings<br/>读 dfs_ai.mcp 租户参数 + 环境默认"]
    S1 --> G1["expand_query 词表扩展<br/>追加规范术语 + 提取 level / metric / time"]
    G1 --> EM["_embed 一次嵌入<br/>LLM 代理 text-embedding-3-small"]
    EM --> R1["检索视图 view_schema<br/>BM25 + 向量 → RRF"]
    EM --> R2["检索示例 sql_example<br/>BM25 + 向量 → RRF<br/>失败可跳过"]
    R1 --> NS{"有候选视图?"}
    NS -->|否| FA["读该租户全部视图<br/>作为兜底"]
    NS -->|是| P
    FA --> P["_render_schema_block<br/>视图列定义 + routing_metadata + 示例块"]
    P --> EC{"目录为空?"}
    EC -->|是| O1(["empty_catalogue<br/>Sorry, I could not find related information"])
    EC -->|否| L1["_generate_sql<br/>LLM 返回 SELECT / NO_MATCH / CLARIFY"]
    L1 --> L2{"返回类型"}
    L2 -->|NO_MATCH| O2(["no_match"])
    L2 -->|CLARIFY| O3(["clarify<br/>__NEED_CLARIFICATION__"])
    L2 -->|SELECT| LOOP

    subgraph LOOP ["执行循环 · 最多 1 + DSPDM_SQL_REPAIR_ATTEMPTS 轮"]
        GU["guard 语法树校验与改写<br/>SqlGuardError"]
        BT["bind_tenant<br/>set_config app.current_tenant 事务级"]
        ST["set_config statement_timeout 事务级"]
        CO["EXPLAIN FORMAT JSON 未加行数上限的查询<br/>超过 max_plan_cost 则拒绝"]
        EX["执行 probe SQL<br/>LIMIT query_max_rows + 1"]
        GU --> BT --> ST --> CO --> EX
    end

    EX --> TIER{"行数分层"}
    TIER -->|0 行| O4(["no_rows"])
    TIER -->|"≤ 200"| O5(["rows 内联 JSON 给模型"])
    TIER -->|"≤ 5000 且有 FILE_MANAGER_URL 和用户 token"| O6(["export<br/>__AUTO_EXPORT__ 模型看不到行"])
    TIER -->|更多或无法导出| O7(["too_large<br/>__QUERY_TOO_LARGE__"])

    GU -.拒绝.-> RP
    CO -.太贵.-> RP
    EX -.执行失败.-> RP["修复轮<br/>带原因让 LLM 重写"]
    RP -.回到.-> GU
    RP -->|次数用尽| O8(["guard_rejected / too_expensive / exec_error"])

    R1 -.读.-> D1[("dfs_ai.view_schema")]
    R2 -.读.-> D2[("dfs_ai.sql_example")]
    S1 -.读.-> D3[("dfs_ai.mcp")]
    EX -.读.-> D4[("执行库 vw_* 视图")]

    classDef ok fill:#dcfce7,stroke:#16a34a
    classDef warn fill:#fef3c7,stroke:#d97706
    classDef bad fill:#fee2e2,stroke:#dc2626
    classDef db fill:#ffedd5,stroke:#ea580c
    class O4,O5,O6 ok
    class O1,O2,O3,O7 warn
    class E0,O8 bad
    class D1,D2,D3,D4 db
```

### 5.1 检索:混合排序

| 项 | 内容 |
|---|---|
| 向量检索 | `1 - (embedding <=> CAST(:vec AS <schema>.vector))`,pgvector 余弦;`<schema>` 由 `DSPDM_VECTOR_TYPE_SCHEMA` 指定(默认 `public`,该目录库里实际在 `harmony`) |
| 关键词检索 | 把该租户的全部 `is_active=true` 的视图 / 示例读入内存,自建 BM25(k1=1.5, b=0.75) |
| 融合 | RRF(k=60);候选池 `DSPDM_CANDIDATE_POOL` 默认 20 |
| 语料缓存 | 按租户缓存 BM25 语料,缓存键为 `count(*)` + `max(coalesce(row_changed_date, row_created_date))`,TTL 60 秒;改了视图描述下一个问题就生效 |
| 相似度口径 | `similarity` 只放真实余弦,仅关键词命中时为 `None`;RRF 分数不当作相似度;`rank` 单独给 |
| 默认参数 | 视图 top-k 5、阈值 0.1;示例 top-k 3、最小分 0.5、"强示例"分 0.7(且需 `verified`) |
| 视图白名单 | `_fetch_view_names`:该租户全部活动视图名,**不受排名截断限制**,供守卫的表白名单使用 |

### 5.2 词表扩展(glossary)

`domain_glossary.json` 5 类共 88 条:`entity_levels` 4、`metrics` 28、`time_dimensions` 5、`attributes` 28、`business_phrases` 23。`expand_query` 做**词边界子串匹配**(容忍复数 s),把规范术语**追加到问题末尾**再做嵌入,并产出一行意图提示给 LLM(`level / metric / time / phrases`)。

`time_dimensions` 按文件顺序匹配、先中先得,所以更具体的条目放前面(如 `integrity_test` 在 `well_test` 前)。

`evaluate/BASELINE.md` 实测(2026-11-05,36 个用例,目录库 12 个活动视图、103 个已嵌入示例):

| 变体 | top-1 | top-3 |
|---|---|---|
| 不用词表 | 86.1% | 94.4% |
| **词表扩展(生产)** | **97.2%** | **97.2%** |
| 只在关键词侧扩展 | 88.9% | 97.2% |

## 6. SQL 守卫流程(租户边界的全部)

`guard(sql, tenant_id, allowed_tables)` 在 sqlglot(postgres 方言)的语法树上依次做:

```mermaid
flowchart TD
    A["模型生成的 SQL"] --> B["_parse<br/>必须恰好 1 条语句<br/>且根节点是 SELECT"]
    B --> C["_reject_forbidden_nodes<br/>遍历整棵树"]
    C --> C1["写 / DDL / 锁<br/>Insert Update Delete Drop Alter Create<br/>Grant Truncate Merge Copy Set Command Into Lock"]
    C --> C2["WITH 子句 CTE"]
    C --> C3["Anonymous 函数不在白名单<br/>nextval setval pg_sleep set_config<br/>lo_import dblink 及用户自定义函数"]
    C1 & C2 & C3 -->|命中| X(["SqlGuardError<br/>带具体原因回到修复轮"])
    C --> D["_collect_tables<br/>表必须在租户视图目录内<br/>schema 只允许 public"]
    D -->|"不在目录 / pg_catalog / information_schema"| X
    D --> E["_reject_foreign_tenant<br/>SQL 钉了别的租户则拒绝<br/>而不是静默相交为空"]
    E -->|命中| X
    E --> F["_inject_tenant_predicate<br/>每个 SELECT 范围 · 每个关系<br/>各 AND 一次 alias.TENANT_ID = 租户<br/>无条件注入,不判断是否已有"]
    F --> G["_ensure_ordering<br/>缺 ORDER BY 则取第一个日期类输出列<br/>没有则标记 unordered"]
    G --> H(["GuardedQuery<br/>可按不同行数上限渲染<br/>probe / 导出 / count"])

    classDef bad fill:#fee2e2,stroke:#dc2626
    classDef ok fill:#dcfce7,stroke:#16a34a
    class X bad
    class H ok
```

关键设计(来自代码注释):
- **函数用白名单**,而不是黑名单。旧的 20 个名字的黑名单曾放过 `func_bulkinsertrdata1(...)`,该函数会写库;另有三个会写的函数连接角色也能执行。现在只有 sqlglot 识别为 SQL 内置的函数(实测 52 个常见分析函数中 43 个)和 `_ALLOWED_ANONYMOUS_FUNCTIONS` 里列出的才放行。
- **谓词无条件注入**,因为"已有谓词"也可能无效,如 `TENANT_ID='x' OR 1=1`。
- **每个关系单独注入并带别名**:一个范围读两个租户表时都必须约束,否则 JOIN 可能把不同租户的行配对;不带别名则在 JOIN 里歧义,Postgres 报错。
- **行数上限只加在最外层 SELECT**,不放宽模型自己写的更严格上限。
- 与提示词的呼应:系统提示要求模型"不要用 CTE、写一条平铺 SELECT、必须带 `WHERE TENANT_ID = '{tenant_id}'`",守卫是兜底。

## 7. 实体工具:固定 SQL 与涉及的视图 / 字段

实体工具**不经 LLM**,SQL 写死在 `tools/entities.py` 里,全部按 `tenant_id = :tid` 过滤,并先 `bind_tenant`。

| 工具 / 场景 | 视图 | 读取的字段 | 过滤与排序 |
|---|---|---|---|
| 井卡片·基本信息 | `vw_well_basic_info` | `well_name`、`well_id`、`field_name`、`reservoir_name`、`well_type`、`product_type`、`well_status`、`production_method`、`spud_date`、`completion_date`、`production_start_date`、`deepest_depth` | `LOWER(well_name)=LOWER(:name)`,限 1 行 |
| 井卡片·实时 KPI | `vw_well_realtime_data` | `oil_rate`、`water_rate`、`gas_rate`、`liquid_rate`、`water_cut`、`gor`、`whp`、`wht`、`choke_size`、`measurement_time` | `well_id`,`measurement_time <= now`,取最新 1 行 |
| 井卡片·事件 | `vw_well_event` | `start_time`、`end_time`、`event_reason`、`event_category` | `well_name`,取最近 5 条 |
| 井卡片·告警 | `vw_well_alarm` | `alarm_date_time`、`alarm_type`、`alarm_level`、`alarm_status`、`alarm_severity`、`alarm_description` | `well_name`,取最近 5 条 |
| 井卡片·试井 | `vw_well_test_data` | `start_date`、`oil_rate`、`water_rate`、`gas_rate`、`water_cut`、`gas_oil_ratio` | `well_name`,取最近 6 条 |
| 井卡片·日产量趋势 | `vw_well_daily_production` | `volume_date`、`oil_vol`、`water_vol`、`gas_vol`、`oil_loss` | `well_id`,最近 90 天 |
| 油田卡片·聚合 | `vw_well_basic_info` | `COUNT(*)`、按 `well_status ILIKE` 统计在产、`string_agg(DISTINCT reservoir_name)`、`production_method` | 按 `field_name` 分组 |
| 油田卡片·井名册 | `vw_well_basic_info` | `well_name`、`well_type`、`well_status` | 最多 50 口 |
| 油田卡片·事件 | `vw_well_event` | 同井事件,多一个 `well_name` | `LOWER(field_name)`,最近 5 条 |
| 油田卡片·产量趋势 | `vw_field_daily_production` | `volume_date`、`oil_vol`、`water_vol`、`gas_vol`、`oil_loss` | `LOWER(field_name)`,90 天 |
| 资产卡片 | `vw_well_basic_info` + `vw_field_daily_production` | 各油田井数;全部油田日产量按天求和 | 最多 100 个油田 |
| `resolve_entity` | well / field → `vw_well_basic_info`(`well_name` / `field_name`);facility → `vw_facility_daily_production`(`facility_name`) | `SELECT DISTINCT <名字列>` 做精确与模糊匹配 | 模糊候选上限 5 |

单位在代码里**写死**(`UNIT_OIL_RATE = "stb/d"`、`UNIT_GAS_RATE = "Mscf/d"`、`UNIT_PRESSURE = "psia"`、`UNIT_DEPTH = "ft"` 等),卡片不做单位换算,也不读用户单位设置。这与 dspdm-services 的单位体系(`USER_UNIT_SETTINGS`、`units_db`)是两套,**不一致**,见发现 5。

`resolve_entity` 判定逻辑:对 well / field / facility 三种类型各查一次精确与模糊匹配。有 `declared_type` 时只认该类型;无时按"在几种类型下存在精确匹配"决定 `resolved`(1 种)或 `ambiguous_type`(多种);都没有精确匹配则 `fuzzy_suggest` 或 `not_found`。

## 8. 租户隔离:库内行级安全为什么对它无效

**依据:** `docs/ARCHITECTURE.md` 与 `deploy/sql/001_tenant_isolation.sql` 里的实测记录(2026-11-05),我没有重新测量。

| 数据库 | 基表 | 启用 RLS | 策略数 | `FORCE` | 对本服务是否生效 |
|---|---|---|---|---|---|
| `dspdm_model`(执行库) | 302 | 292 | 792 | 0 | **否** |
| `dfs_solution`(wim + wpo,经 fdw) | 121 | 85 | 86 | 0 | **否** |
| `harmony_dfs`(目录库) | 56 | 0 | 0 | 0 | 不适用 |

```mermaid
flowchart LR
    SVC["dspdm-mcp<br/>连接角色 postgres"] -->|"set_config app.current_tenant<br/>事务级"| VIEW["vw_* 视图<br/>owner = postgres"]
    VIEW --> TBL["基表<br/>owner = postgres<br/>RLS 已启用,无 FORCE"]
    TBL -.策略 tenant_id = current_setting.-> POL["792 条策略"]
    POL -. "owner 绕过自己的策略" .-x SVC

    APP["真实 DSPDM 应用<br/>角色 dspdm_multi_tenant<br/>不是 owner,无 BYPASSRLS"] -->|策略生效| TBL

    GUARD["sql_guard 注入<br/>TENANT_ID = 字面量"] -->|"这才是边界"| VIEW

    classDef bad fill:#fee2e2,stroke:#dc2626
    classDef ok fill:#dcfce7,stroke:#16a34a
    class POL bad
    class GUARD,APP ok
```

原因链:
1. 所有启用 RLS 的表和全部 16 个视图都归 `postgres` 所有。
2. 没有表设置 `FORCE ROW LEVEL SECURITY`。
3. 本服务以 `postgres` 连接,表所有者绕过自己的策略。
4. PostgreSQL 14.24 没有 `security_invoker`(15 才有),视图底层访问按**视图所有者**判断。所以光换连接角色不够,还得把视图改归一个不拥有基表的角色。

实测:绑定某租户后 `SELECT count(*) FROM vw_well_basic_info` 仍返回 2724 行(5 个租户),其中属于该租户的是 518 行。

**结论:租户边界就是 SQL 里的字面量谓词**,`bind_tenant` 现在是空操作(代码保留,为将来 `FORCE RLS` 生效时直接可用)。`bind_tenant` 的写法是对的:`set_config(..., true)` 事务级(不会随连接回池泄漏),租户为空时设为空串而不是不设(不设会让个别 `OR tenant_id IS NULL` 的策略漏出空租户行)。

三个外部表视图 `vw_well_anomaly`、`vw_well_risk_rank_history`、`vw_wfm_test_history`(读 13 张 fdw 外部表):即使迁移完成,RLS 也覆盖不了,因为 `postgres_fdw` 不转发 GUC。它们**永远只靠字面量谓词**,且字面量能被下推到远端,`current_setting(...)` 不能(`EXPLAIN` 实测)。

**迁移脚本 `deploy/sql/001_tenant_isolation.sql` 搁置中:** 要把 9 个视图改归一个只读角色,需要 `CREATE ROLE`,目前没有这个权限。文档明确说"不要围绕它落地来做计划"。三个可选请求(由便宜到贵):① 给 `CREATE ROLE`;② 让 schema 所有者替我们跑 9 条 `ALTER VIEW`;③ 在基表上 `FORCE ROW LEVEL SECURITY`(不需新角色,但会改变所有以 `postgres` 连接的应用的行为)。

## 9. 目录库:表与字段

本服务**只读**这三张表,表结构与写入不在本仓库(目录由 `ai-assistant/scripts/` 等外部流程维护,文档提到 `refresh_column_values.py`)。

```mermaid
erDiagram
    VIEW_SCHEMA {
        string view_schema_id PK
        string tenant_id
        string table_name "对应执行库里的 vw_* 视图名"
        string business_purpose
        jsonb schema_definition "列定义,含列的合法取值 values"
        jsonb related_questions
        jsonb routing_metadata
        vector embedding
        bool is_active
        ts row_created_date
        ts row_changed_date
    }
    SQL_EXAMPLE {
        string sql_example_id PK
        string tenant_id
        string question
        string sql_template
        string view_name "指向 VIEW_SCHEMA.table_name"
        jsonb params
        bool verified
        vector embedding
        bool is_active
        ts row_created_date
        ts row_changed_date
    }
    MCP {
        string tenant_id
        string mcp_name "本服务固定为 dspdm"
        jsonb config_metadata "租户级调优参数"
        bool is_deleted
    }
    VIEW_SCHEMA ||--o{ SQL_EXAMPLE : "view_name = table_name"
```

> 以上三张表的 schema 均为 `dfs_ai`。字段取自 `tools/query.py` 与 `infra/tenant_settings.py` 里的 SELECT。类型(如 jsonb、vector)是按用途推断的,**未核对**;`view_schema_id`、`sql_example_id` 的类型也未核对。`schema_definition` 的内部结构(列名、类型、描述、`values`)是推断,依据是 `AGENTS.md` 说"`_render_schema_block` 已序列化列列表,列上的任何东西都会进提示词"。

### 9.1 `dfs_ai.mcp` 的租户参数

读取方式:`SELECT config_metadata FROM dfs_ai.mcp WHERE tenant_id=:t AND mcp_name='dspdm' AND is_deleted IS NOT TRUE`。60 秒进程内缓存;查不到、值非法、查询失败都回落到环境默认,且失败不缓存。

| 键 | 类型 | 合法范围 | 环境默认 |
|---|---|---|---|
| `query_max_rows` | int | 1–10,000 | 200 |
| `export_max_rows` | int | 1–100,000 | 5,000 |
| `view_top_k` | int | 1–50 | 5 |
| `view_score_threshold` | float | 0–1 | 0.1 |
| `example_top_k` | int | 1–50 | 3 |
| `example_min_score` | float | 0–1 | 0.5 |
| `example_strong_score` | float | 0–1 | 0.7 |
| `sql_repair_attempts` | int | 0–2 | 1 |
| `statement_timeout_ms` | int | 1,000–120,000 | 30,000 |
| `max_plan_cost` | float | 0–10⁹ | 200,000 |
| `sql_deployment` | 字符串 | `[A-Za-z0-9._-]{1,64}` | `gpt-4o-mini-dev-dt` |

### 9.2 执行库里代码直接引用的视图

目录里的活动视图(约 12 个)不在代码里列出,下表只含**代码里明写**的:

| 视图 | 被谁用 | 粒度 |
|---|---|---|
| `vw_well_basic_info` | 井 / 油田 / 资产卡片、`resolve_entity` | 井(带 `field_name`、`reservoir_name`) |
| `vw_well_realtime_data` | 井卡片 | 井 · 实时 |
| `vw_well_daily_production` | 井卡片 | 井 · 日 |
| `vw_field_daily_production` | 油田 / 资产卡片 | 油田 · 日 |
| `vw_facility_daily_production` | `resolve_entity`(facility) | 设施 · 日 |
| `vw_well_event`、`vw_well_alarm`、`vw_well_test_data` | 井 / 油田卡片 | 井 · 事件 / 告警 / 试井 |
| `vw_well_anomaly`、`vw_well_risk_rank_history`、`vw_wfm_test_history` | 经 LLM 生成的 SQL(见架构文档) | 外部表视图(fdw) |

所有视图都带 `tenant_id` 列(文档说"每个执行库视图都带这一列")。

## 10. 结果分层与导出

```mermaid
flowchart TD
    A["probe SQL<br/>LIMIT query_max_rows + 1"] --> B{"返回行数"}
    B -->|0| N(["no_rows<br/>Query executed successfully but returned no rows"])
    B -->|"≤ query_max_rows"| R(["rows<br/>JSON 数组直接给模型"])
    B -->|"超出"| C{"FILE_MANAGER_URL 且有用户 token?"}
    C -->|是| D["_fetch_for_export<br/>LIMIT export_max_rows + 1<br/>一次查询同时得到总数与数据"]
    D --> E{"≤ export_max_rows?"}
    E -->|是| F["build_excel<br/>upload_file 以用户 token 上传<br/>metadata tenant_id + app_id = dfs ai"]
    F -->|成功| X(["export<br/>__AUTO_EXPORT__ + download_url<br/>模型看不到行数据"])
    F -->|失败| T
    E -->|否| T
    C -->|否| T["_count_rows 精确总数"]
    D -->|查询失败| T
    T --> Z(["too_large<br/>__QUERY_TOO_LARGE__ + 总数 + 建议加过滤"])

    F -.POST.-> FM["File Manager /upload<br/>返回 fileId + versionId"]
    X -.下载链接.-> DL["/download?fileId=...&versionId=..."]

    classDef ok fill:#dcfce7,stroke:#16a34a
    classDef warn fill:#fef3c7,stroke:#d97706
    class R,X ok
    class N,Z warn
```

- 先查导出档(多 1 行),这一次查询既能判断"装得下",又拿到了数据,避免旧版"先 COUNT 再重跑"的三次执行。
- `__AUTO_EXPORT__` 与 `download_url` 是被前端 `chatbot-ui`(`thought-chain.ts`)读取的**代码级契约**,键名与结构不能随意改。
- 导出失败不会抛异常,会降级为 `too_large`。

## 11. 成本预检

| 项 | 内容 |
|---|---|
| 做法 | 对**未加行数上限**的查询执行 `EXPLAIN (FORMAT JSON)`,总成本大于 `max_plan_cost`(默认 200,000)则拒绝 |
| 为什么量未加上限的 | 有行数上限时规划器可能提前停止,自连接的笛卡尔积估成本 344,比 110 个合法模板都便宜;不加上限是 72,229,121,合法模板最大约 25,310 |
| 实测锚点(代码注释) | 两视图交叉连接 468,639;自交叉连接 72,229,121;三视图交叉连接 80,519,058 |
| 拒绝后 | 先进入修复轮;用尽后返回 `__QUERY_TOO_LARGE__`(带 `estimated: true`、`estimated_cost`),Agent 提示词无需新增分支 |
| 超时 | 事务级 `statement_timeout`,默认 30,000 毫秒,不影响连接池里的全局设置 |

三种限制管的是不同的东西:**超时管时间,行数上限管返回量,成本预检管查询描述的工作量**。

## 12. 启动与配置

```mermaid
flowchart TD
    A([进程启动]) --> B["load_remote_config<br/>在任何模块读配置之前"]
    B --> B1["Keycloak client_credentials 取 token"]
    B1 --> B2["GET DSIS_CONF_URL/dsis-config/api/v1/applications/<app>/collections/<collection>/configurations"]
    B2 --> B3["合并进 os.environ<br/>setdefault:Pod 或 .env 里已设置的优先"]
    B3 --> C["import tools.query / tools.entities<br/>此时才读取各种 DSPDM_* 配置"]
    C --> D["构建 JWKS 地址<br/>显式 DSPDM_JWT_JWKS_URL<br/>或 KC_ROOT_URL + KC_DSIS_REALM"]
    D --> E{"有 JWKS?"}
    E -->|是| F(["验签开启"])
    E -->|否| G(["开发模式:不验签"])
    F --> H["uvicorn 0.0.0.0:2040 路径 /mcp"]
    G --> H

    B -.失败只告警.-> C

    classDef warn fill:#fef3c7,stroke:#d97706
    class G warn
```

配置分三类,详见 `README.md`:
- **启动引导**(只能由部署提供,不会从远程配置读):`DSIS_CONF_URL`、`DSIS_CONF_AI_ASSISTANT_APP`、`KC_ROOT_URL`、`KC_DSIS_REALM`、`KC_DSIS_CLIENT_ID`、`KC_DSIS_CLIENT_SECRET` 等。
- **DB 连接:** `DSPDM_URL`(host 或 host:port 或完整 URL,只取主机端口)+ `DSPDM_USERNAME` / `DSPDM_PASSWORD`(百分号编码进 DSN)+ 两个库名;或直接给完整 DSN(`DSPDM_CATALOG_DB_DSN` / `DSPDM_DB_DSN`)。
- **调优:** 见 9.1,租户级覆盖环境级。

## 13. 可观测性:遥测与 outcome

每次调用输出一行 `dspdm_query` JSON(INFO),`outcome` 是聚合键。代码里出现的取值:

| outcome | 含义 |
|---|---|
| `rows` / `no_rows` | 正常返回 / 查询成功但无数据 |
| `export` | 超出内联上限,已导出 Excel |
| `too_large` | 超出导出上限或无法导出 |
| `no_match` / `empty_catalogue` / `unparsable_reply` / `no_schema` | 找不到视图 / 目录为空 / LLM 回复不是 SELECT / 兜底哨兵 |
| `clarify` | 层级歧义,反问用户 |
| `guard_rejected` / `too_expensive` / `exec_error` | 三类失败,经修复轮仍失败后记录 |
| `no_tenant` / `unexpected_error` | 缺租户 / 未预期异常 |

另有字段:`repairs`、`embed_ms`、`retrieve_ms`、`gen_ms`、`exec_ms`、`total_ms`、`views`、`top_similarity`、`top_example_similarity`、`strong_example`、`intent`。问题文本、SQL、错误默认写入日志(`DSPDM_TELEMETRY_LOG_TEXT` 默认开),SQL 截断 2000 字符。

约定:**新增失败类型要加新 outcome,不能复用旧值**,并在 `tests/test_telemetry.py` 钉住。

## 14. 发现与风险

1. **开发模式下"不验签"并不等于"可以查询"。** `ARCHITECTURE.md` 写"无 JWKS 时服务接受未认证的 `tools/call`"。代码层面确是放行,但 `ForwardTokenAuth` 在每个请求开头把租户置空,只有验签成功才设置租户;没有 JWKS 就永远不设置。所以 `query_database`、`resolve_entity` 会返回 "no tenant" 的失败文本。文档与行为不完全一致,本地调试需要自己想办法带上租户。我没有运行验证,只读了 `server.py`、`request_context.py`、`query.py` 开头的租户判断。
2. **连接角色权限过大。** 执行库以 `postgres` 连接:不是超级用户、没有 `BYPASSRLS`,但拥有所有表并带写权限。守卫挡的是模型写的 SQL;一旦守卫有洞,影响面包含写入。文档已把它列为已知限制。
3. **目录库没有任何 RLS。** 56 张表中 46 张有 `tenant_id` 列,43 张在 `harmony` schema,全部无保护。本服务的目录查询都用带绑定参数的手写 SQL,所以当前安全,但没有库层兜底。
4. **租户谓词的字面量注入依赖 sqlglot 解析正确。** 守卫的所有结论建立在语法树之上,sqlglot 版本升级或方言差异可能改变节点类型(如函数从 Anonymous 变为有类型节点后自动被信任)。测试 `test_sql_guards.py` 是主要保护,升级 sqlglot 时应先跑它。
5. **与 dspdm-services 的口径不一致(推断)。** 两者对"单位"处理不同:dspdm-services 有用户单位模板和换算;dspdm-mcp 的实体卡片单位写死(如产量 `stb/d`、气 `Mscf/d`),LLM 生成的 SQL 直接返回视图里的原始值。对同一口井,通过两条路径看到的数值单位可能不同。视图里值的单位是什么我**没有核对**。
6. **模型示例数量口径不一。** 架构文档里写 "all 110 curated templates",守卫注释里写 "114 curated templates",基线文档写 "103 embedded SQL examples"。三处是不同时间的统计,不是矛盾,但引用时要指明日期。
7. **`.env.example` 含看起来真实的主机信息。** `AGENTS.md` 明确禁止把其中的值抄进代码、文档或提交。本文没有引用任何其中的值。
8. **端口默认值不一致:** 服务默认 2040,`tests/check_client.py` 默认 `http://localhost:2051/mcp`(`AGENTS.md` 已说明),跑冒烟测试要显式设 `MCP_URL`。
9. **Dockerfile 的构建上下文要求在 `dfs-ai` 根目录。** 构建命令是 `docker build -f mcp/dspdm/Dockerfile`,也就是这份代码只是更大仓库 `dfs-ai` 的子目录 `mcp/dspdm`。单独在当前目录构建会失败(推断自文档,未实际构建)。

## 15. 与前面仓库文档的对照

[dspdm-repositories-framework.md](pdm-框架结构-dspdm-repositories-framework.md) 第 4.3 节与第 5 节写的是:"`dspdm-mcp` 直接用 SQL 读库,与 Config Manager MCP 的 `pdm_api` 走 PDM Service 的读写是两条路"。**源码证实了这一点:**
- 在 `.py`、`.toml`、`.txt` 里搜 `dspdmservice`、`/common`、`dspdm-services`、`BusinessAPI`,没有任何调用点,只有 `entities.py` 注释里提到的 `pymsp_plugin`(DFS 插件)。
- 它的数据入口是目录库里登记的 `vw_*` 视图,不是 `BUSINESS_OBJECT` 元数据。
- 写入能力完全没有(守卫拒绝一切非 SELECT),所以它不会触发 dspdm-services 的审计表(`USER_PERFORMED_OPR`、`BUS_OBJ_ATTR_CHANGE_HISTORY`)。同样,**它的查询在 DSPDM 一侧没有审计痕迹**,只有它自己的 `dspdm_query` 日志。

## 16. 未确认事项

- `dfs_ai.view_schema`、`dfs_ai.sql_example`、`dfs_ai.mcp` 的完整 DDL 与字段类型;`schema_definition`、`routing_metadata` 的内部结构。
- 执行库里各 `vw_*` 视图的定义、列清单与单位;"16 个视图""9 个视图"的具体名单(迁移脚本里有一部分,我只读了前 70 行)。
- `vw_*` 视图与 dspdm-services 管理的业务表之间的对应关系(是否同一套数据)。
- `view_schema` 与 `sql_example` 的维护流程(`ai-assistant/scripts/` 不在本仓库)。
- `_ALLOWED_ANONYMOUS_FUNCTIONS` 的完整名单(只读了开头)。
- `tools/excel_export.py` 的格式细节、`infra/file_client.py` 的上传请求体(只看了接口)。
- 测试是否全部通过:没有运行。
- `CICD/value_msp.yaml`、`docker-compose.yml`、`.gitlab-ci.yml` 的部署细节。
- 提示词里 `_render_schema_block`、`_format_routing`、`_normalise_enum` 的完整渲染规则(只看了函数名和注释)。
