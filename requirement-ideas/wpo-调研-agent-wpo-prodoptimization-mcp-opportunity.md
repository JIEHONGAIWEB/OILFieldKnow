# WPO ProdOptimization Service:能做什么 MCP

**来源:** 读 `AI-PROJECTS/2-backend-serves/wpo-prodoptimization-service` 的 Controller、mapper、README、GET-API-DOCS,对照 [config-manager-mcp-architecture-zh.md](mcp-架构图展示-config-manager-mcp-architecture-zh.md) 的设计方法(2026-12-02)。
**性质:** 方案设计,**没有写任何 MCP 代码,也没有实际调用过 WPO 接口**。

## 1. 先说结论

1. WPO 适合做 MCP,而且**读多写少**:68 个接口里 53 个是读(含用 POST 传大批量参数的读),15 个是写(都是计算结果回写)。
2. 建议先做一个**只读的 WPO Insights MCP**,约 5 个业务工具,覆盖约 50 个读接口。
3. **15 个写接口先不开放**。它们是 workflow 引擎把计算结果写回 WPO 的通道,让 Agent 直接调有污染结果表的风险。
4. **配置与诊断类需求不用新做 MCP**,复用现有 Config Manager MCP 的 `service_config_api`、`service_debug_api`、`dsis_config_api`、`pdm_api`。前提是 WPO 注册进 service-info(见第 6 节)。
5. 最有业务价值的是几个**封装动作**,而不是 1:1 包 REST:统一参数口径(第 4 节)、`well-diagnosis` 单井诊断、`top-opportunities` 机会排名。

## 2. WPO 服务是什么

| 项    | 内容                                                                                                      |
| ---- | ------------------------------------------------------------------------------------------------------- |
| 定位   | Well Production Optimization:ESP 概览、地图可视化、workflow 集成、井机会(opportunity)API                               |
| 技术   | Java 17,JAX-RS,MSP/Grizzly 运行时,MyBatis,Postgres                                                         |
| 基础路径 | `/v1/wpo`,服务地址形如 `/services/{env}-wpo-prodoptimization-service/msp`                                     |
| 数据来源 | 一部分来自 PDM(经 DSPDM / BusinessAPI,代码在 `pdm/*Query.java`);一部分来自自己的 Postgres schema(`wpo`),主要是 workflow 结果表 |
| 兄弟服务 | 环境变量里还有 `WPO_ERL_SERVICE_URL`(esprunlife)、`WPO_WPE_SERVICE_URL`(perfevaluation),本地没有它们的源码,本文不覆盖         |
| 配置   | DSIS 模式(`DSIS_CONF_WPO_APP=dev-wpo-app` 拉 `app-service-config`)或 Env 模式                                 |

### 2.1 接口分组(按 Controller)

| Controller | 基础路径 | 读 | 写 | 用途 |
|---|---|---|---|---|
| `AlarmController` | `/wpo/smart-alarms` | 5 | 0 | 告警类型、最新激活告警、实时告警、模型告警(GET 与 POST 两版) |
| `ESPOverviewController` | `/wpo/wells/...` | 10 | 0 | ESP 产量汇总、产油对比、增油潜力、油藏指南合规、系统性能、气举性能异常 |
| `WPOOverviewController` | `/wpo/wells/...` | 8 | 0 | 产量汇总、性能概览、状态概览、机会列表、产量目标、系统性能、泵充满度 |
| `WellsOverviewController` | `/wpo/wells/performance/by-production-method` | 1 | 0 | 按举升方式的井性能概览 |
| `WellPerformanceOpportunityController` | `/wpo/wells/{well-id}/optimizations/...` | 13 | 0 | 单井优化:性能、可用日期、操作包络线、井身示意、流入/泵/气举/IPR 曲线、梯度图、数据分析、分析参数 |
| `SRPWellAnalysisController` | `/wpo/srp/...` | 10 | 1 | 有杆泵:告警、动力卡片(当前/历史/详情/点位/按标签)、管柱、设备;**写**:`results/dynacard-new` |
| `MapVisualizationController` | `/wpo/wells/...` | 2 | 0 | 地图图层分类与坐标、ESP 地图 |
| `UserNotesController` | `/wpo/wells/user-notes/latest` | 1 | 0 | 最新用户备注 |
| `WellActivityController` | `/wpo/wells/well-activity/event-logs` | 1 | 0 | 井事件日志 |
| `WorkflowWPOController` | `/wpo/wells/...results...` | 2 | 14 | workflow 计算结果:**读** `results`、`model-qualities`;**写** 14 个 `results/*`(见 5.2) |
| 合计 | | **53** | **15** | |

> 读写统计来自 `@GET` / `@POST` 注解计数(39 GET + 29 POST = 68),再按用途区分:POST 里除 15 个结果回写外,其余 14 个是"参数太多用 POST 传的查询"。

## 3. 能做什么 MCP:总体方案

```mermaid
flowchart LR
    U[用户] --> H[Harmony<br/>WPO Agent]
    H -- "Streamable HTTP<br/>Bearer 用户 Token" --> M

    subgraph M[wpo-mcp 容器]
        direction TB
        T1[wpo_overview_api]
        T2[wpo_well_optimization_api]
        T3[wpo_alarm_api]
        T4[wpo_esp_srp_api]
        T5[wpo_activity_api]
        N[参数规范化层<br/>日期 / lift type / well id]
        T1 --> N
        T2 --> N
        T3 --> N
        T4 --> N
        T5 --> N
    end

    N --> W[wpo-prodoptimization-service<br/>/v1/wpo]
    W --> PDM[PDM / DSPDM / BusinessAPI]
    W --> DB[(Postgres wpo schema)]

    H -. 配置 / 诊断 .-> CM[Config Manager MCP<br/>已有 6 个工具]
    CM -. service_config_api · service_debug_api<br/>dsis_config_api · pdm_api .-> W

    classDef new fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    classDef old fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    class T1,T2,T3,T4,T5,N new
    class CM old
```

沿用 Config Manager MCP 的做法:Bearer Token 透传、`action` 用 `Literal` 枚举约束、错误响应脱敏、服务 URL 来自环境变量。

### 3.1 一次请求的处理流程(方案设计,未实现)

```mermaid
flowchart TD
    A([Agent 发起工具调用<br/>tool + action + 参数]) --> B{"action 在枚举内?<br/>Literal 校验"}
    B -->|否| E1([返回错误<br/>列出可用 action])
    B -->|是| C{"需要写入?"}
    C -->|"是: 15 个结果回写类"| E2([拒绝<br/>首期不开放写入])
    C -->|否| N

    subgraph NORM ["参数规范化层 · 4.3"]
        N["规范化入口"] --> N1["lift_type → 目标接口的举升方式 ID<br/>及 productType"]
        N1 --> N2["日期 ISO 8601 → 各接口格式<br/>MM/dd/yyyy · MM/dd/yyyy HH:mm · yyyy-MM-dd HH:mm:ss"]
        N2 --> N3{"传入井名?"}
        N3 -->|是| N4["resolve-well<br/>井名 → 整数 ID 或 well1 格式"]
        N3 -->|否| N5["按接口格式转换井 ID"]
        N4 --> N6["timezone 缺省取 WPO_DEFAULT_TIMEZONE"]
        N5 --> N6
        N6 --> N7{"井数量大?"}
        N7 -->|"是: 井列表长"| N8["选 POST 版本"]
        N7 -->|否| N9["选 GET 版本"]
    end

    N8 --> R["调用 WPO /v1/wpo<br/>透传用户 Bearer Token"]
    N9 --> R
    R --> S{"调用成功?"}
    S -->|否| E3([脱敏后的错误响应])
    S -->|是| O

    subgraph OUT ["输出控制 · 4.4"]
        O{"结果过大?<br/>曲线 · 动力卡片点位 · 梯度图"}
        O -->|否| O1["按 fields 投影 · max_items 截断"]
        O -->|是| O2["返回统计摘要<br/>极值 · 拐点 · 点数"]
        O2 --> O3["可选 output_file<br/>文件在 MCP 容器内,Harmony /workspace 看不到"]
    end

    O1 --> Z([返回给 Agent])
    O3 --> Z

    W[("wpo-prodoptimization-service")] -.-> R
    PDM[("PDM / DSPDM / BusinessAPI")] -.-> W
    DB[("Postgres wpo schema")] -.-> W

    classDef check fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef norm fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef be fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef err fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef out fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-width:2px
    class N,N1,N2,N4,N5,N6,N8,N9 norm
    class R,W,PDM,DB be
    class E1,E2,E3 err
    class O1,O2,O3 out
    style NORM fill:#f0fdf4,stroke:#16a34a,stroke-dasharray:4 3
    style OUT fill:#faf5ff,stroke:#9333ea,stroke-dasharray:4 3
```

> 配色:🔵 蓝 = 校验判断;🟢 绿 = 参数规范化;🟠 橙 = 后端服务;🟣 紫 = 输出控制;🔴 红 = 错误 / 拒绝。

## 4. 建议的工具(只读,5 个)

### 4.1 工具与 action 对照

| 工具 | action | 对应后端接口 | 解决的问题 |
|---|---|---|---|
| `wpo_overview_api` | `production-summaries` `performances-overview` `status-overview` `opportunities` `production-targets` `system-performance` `pump-fillage` `wells-by-production-method` | `WPOOverviewController` 8 个 + `WellsOverviewController` 1 个 | 全局视角:哪些井状态异常、产量对目标差多少、机会有哪些 |
| `wpo_well_optimization_api` | `performance` `unavailable-date` `operating-envelope` `well-schematics` `inflow` `gradient-plots` `pump` `gas-lift` `ipr` `data-analyses` `aggregated-data-analyses` `analysis-parameters` `results` `model-qualities` | `WellPerformanceOpportunityController` 13 个 + `WorkflowWPOController` 2 个读 | 单井深入:曲线、包络线、分析参数、workflow 结果 |
| `wpo_alarm_api` | `alarm-types` `latest-active` `latest-realtime` `model-based` | `AlarmController` 5 个 + `SRPWellAnalysisController` 的 `well/alarms` | 告警查询与过滤 |
| `wpo_esp_srp_api` | ESP:`esp-production-summaries` `oil-rate-comparison` `oil-gain-potential` `reservoir-guideline-compliance` `esp-performances-system` `gas-lift-performance-exception`;SRP:`dynacard` `dynacard-history` `dynacard-detail` `dynacard-points` `dynacard-by-label` `tubular` `equipment` `acquisition-time` | `ESPOverviewController` 10 个 + `SRPWellAnalysisController` 其余读接口 | 按举升方式的专项分析 |
| `wpo_activity_api` | `event-logs` `user-notes-latest` `map-layers` `esp-map` | `WellActivityController`、`UserNotesController`、`MapVisualizationController` | 辅助上下文:事件、备注、地图 |

> 5 个而不是 50 个:按 Config Manager MCP 的经验,工具太多会让 Agent 路由变差,所以用 `action` 收拢。`wpo_esp_srp_api` 如果觉得太杂,可以拆成 `wpo_esp_api` 和 `wpo_srp_api`,代价是工具数变 6 个。

### 4.2 封装动作(比 1:1 包 REST 更有价值)

这是 MCP 层该加的业务逻辑,类似 `duplicate-app` 把多步流程做成一个动作。

| 动作                  | 所在工具                        | 做什么                                         | 组合的后端调用                                                                                                          |
| ------------------- | --------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `well-diagnosis`    | `wpo_well_optimization_api` | 给一口井,一次返回:最新告警 + 当前性能 + 机会 + 模型质量 + 最近事件与备注 | `latest-active` + `performances/well` + `opportunities` + `model-qualities` + `event-logs` + `user-notes/latest` |
| `top-opportunities` | `wpo_overview_api`          | 按增油潜力排序,返回前 N 口井及原因                         | `opportunities` + `oil-gain-potential`(必要时 + `status-overview`)                                                  |
| `compare-to-target` | `wpo_overview_api`          | 产量 vs 目标,按举升方式汇总差距                          | `production/summaries` + `production/targets`                                                                    |
| `resolve-well`      | 内部辅助                        | 把用户说的井名或 `well1` 转成接口要的整数 ID                | 见 4.3                                                                                                            |

#### 封装动作流程图

```mermaid
flowchart LR
    subgraph WD ["well-diagnosis · 单井诊断"]
        direction TB
        W0([输入: 井名或井 ID]) --> W1["resolve-well"]
        W1 --> W2["latest-active<br/>最新告警"]
        W1 --> W3["performances/well<br/>当前性能"]
        W1 --> W4["opportunities<br/>机会"]
        W1 --> W5["model-qualities<br/>模型质量"]
        W1 --> W6["event-logs + user-notes/latest<br/>最近事件与备注"]
        W2 --> W7["汇总为一份诊断摘要"]
        W3 --> W7
        W4 --> W7
        W5 --> W7
        W6 --> W7
    end

    subgraph TO ["top-opportunities · 机会排名"]
        direction TB
        T0([输入: N · 举升方式 · 日期]) --> T1["opportunities"]
        T0 --> T2["oil-gain-potential"]
        T1 --> T3["按增油潜力排序"]
        T2 --> T3
        T3 --> T4{"需要过滤状态?"}
        T4 -->|是| T5["+ status-overview 过滤"]
        T4 -->|否| T6["前 N 口井及原因"]
        T5 --> T6
    end

    subgraph CT ["compare-to-target · 产量对目标"]
        direction TB
        C0([输入: 日期范围]) --> C1["production/summaries"]
        C0 --> C2["production/targets"]
        C1 --> C3["按举升方式汇总差距"]
        C2 --> C3
    end

    classDef inp fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef rdcall fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef outp fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    class W0,T0,C0 inp
    class W1,W2,W3,W4,W5,W6,T1,T2,C1,C2,T5 rdcall
    class W7,T3,T6,C3 outp
```

> 蓝 = 输入;绿 = 对 WPO 的单个读调用(并行);橙 = MCP 层汇总结果。一个动作内部多次调用互不依赖时可并行。

### 4.3 必须在 MCP 层统一的参数口径

读源码发现 WPO 各接口对同一概念的写法**不一致**。让 Agent 去记这些会出错,应该由 MCP 吸收:

| 概念 | 不一致的地方 | MCP 的做法 |
|---|---|---|
| **举升方式 ID** | `alarm-types` 用 ESP=370、Gas Lift=371、Natural Flow=369、SRP=372;`model-based/alarms` 用 ESP=1158、Gas Lift=1147、Self Flow=1163、WI=1168 | Agent 只传 `lift_type: ESP / GasLift / NaturalFlow / SRP`,MCP 按目标接口翻译成对应 ID |
| **日期格式** | 普通 `MM/dd/yyyy`;告警与区间 `MM/dd/yyyy HH:mm`;动力卡片 `yyyy-MM-dd HH:mm:ss`;事件日志 `MM/dd/yyyy` | Agent 只传 ISO 8601,MCP 转换 |
| **井 ID** | 多数接口是整数;SRP 接口文档写"格式是 `well1`" | Agent 传井名或 ID,MCP 解析并按接口格式转换 |
| **时区** | 单井优化接口 `timezone` 必填,别处没有 | MCP 提供默认值并允许覆盖 |
| **GET 还是 POST** | 同一功能常有 GET 和 POST 两版(如 `oil-rate-comparison`、`status/overview`),POST 用于井列表很长时 | MCP 按井数量自动选,Agent 不关心 |
| **`productType`** | 操作包络线要求 `ESP / GL / SFOil / SFGas` | 与 `lift_type` 一并映射 |

### 4.4 输出控制

WPO 的曲线、动力卡片点位、梯度图返回量可能很大,直接塞给 LLM 会爆上下文。MCP 应提供:

- `max_items`、`fields`(字段投影)参数,默认只返回摘要。
- 大结果给 `output_file`(与 Config Manager MCP 一致),并且文档里写清文件在 MCP 容器内,Harmony `/workspace` 看不到。
- 曲线类 action 返回统计摘要(极值、拐点、点数)加可选完整数据。

> 具体响应大小没有实测,以上是按接口类型推断的风险。

## 5. 不建议做,或要谨慎做的

### 5.1 为什么不是"所有接口都包"

- 14 个 POST 读接口和 GET 版本功能重复,MCP 内部合并即可。
- `/wells/results/equipments` 与 `/equipments-new`、`/wells/{id}/optimizations/data-analyses` 与 `wells/optimizations/data-analyses` 这类新旧并存的接口,代码里有 `_old` 命名,MCP 只暴露新的。

### 5.2 15 个写接口:建议先不开放

| 写接口 | 写入的表 |
|---|---|
| `POST /wells/results` | `wpo_results` |
| `POST /wells/results-gl-optimum` | `wpo_results_gl_optimum` |
| `POST /wells/results/model-qualities` | `well_model_quality` |
| `POST /wells/results/operating-points` | `wpo_results_operating_point` |
| `POST /wells/results/opportunities` | `wpo_results_opportunity` |
| `POST /wells/results/parameters` | `wpo_results_param` |
| `POST /wells/results/pump-curves` | `wpo_results_pump_curve`、`wpo_results_pump_curve_detail` |
| `POST /wells/results/pvds` | `wpo_results_pvd_detail` |
| `POST /wells/results/vlp-ipr-records` | `wpo_results_vlp_ipr` |
| `POST /wells/results/optimizations` | `wpo_results_optimization` |
| `POST /wells/results/equipment-parameters` | `wpo_results_equipment_param` |
| `POST /wells/results/equipments-new`、`/equipments` | 设备相关(表名未逐个核对) |
| `POST /wells/results/gas-lift-performance-curves` | `wpo_results_gl_performance_curve` |
| `POST /srp/well/results/dynacard-new` | `well_pump_dynacard` 等(从接口描述读出,表名未核对) |

理由:

- 它们是 **workflow 引擎(Harmony / P7)的回写通道**,数据由模型计算产生,不是人或 Agent 手工录入的。
- 写入是**多表、成批**的,出错后要清理(mapper 里有 `batchDeleteAnalysis`、`batchDeleteOptimization`)。
- 结果表有 `workflow` / `workflow_execution` 的关联,伪造一条结果会和真实执行记录对不上。

如果业务确实需要(例如人工修正模型质量),建议另做一个**窄的写工具**,只开放具体某一类,并要求:`confirm=true`、先 dry-run 返回将要写入的条数、只允许写自己租户。不要开放通用写入。

### 5.3 配置与诊断:复用现有 MCP,不新做

| 需求 | 用哪个现有工具 | 前提 |
|---|---|---|
| 查看或修改 WPO 的服务配置、热加载 | `service_config_api` | WPO 要暴露 `/service-configs` |
| 动态调日志级别、查构建信息 | `service_debug_api` | WPO 要暴露 `/home/service-info`、`/log-level` |
| 查看 `dev-wpo-app` 的 DSIS 配置 | `dsis_config_api` | 无,DSIS 里已有该 app |
| 直接查 PDM 数据 | `pdm_api` | 无 |

**未验证:** 我在 WPO 源码里**没有 grep 到** `service-configs`、`log-level`、`mml-error`、`service-info`。这些端点如果存在,应该是 MSP 运行时框架统一提供的(Tenant Manager 等服务也是这样),需要实际访问一次确认。如果 WPO 没有,`service_config_api` 和 `service_debug_api` 对它不可用。

### 5.4 需求路由:该用哪个 MCP / 工具

```mermaid
flowchart TD
    A([用户需求]) --> B{"需求类型"}
    B -->|"查看生产 / 告警 / 机会 / 单井分析"| R1["WPO Insights MCP<br/>只读 5 个工具"]
    B -->|"查看或修改服务配置 · 热加载"| C1{"WPO 暴露 /service-configs?<br/>未验证"}
    B -->|"调日志级别 · 查构建信息"| C2{"WPO 暴露 /log-level · /service-info?<br/>未验证"}
    B -->|"查 DSIS 配置 dev-wpo-app"| D1["Config Manager MCP<br/>dsis_config_api"]
    B -->|"直接查 PDM 数据"| D2["Config Manager MCP<br/>pdm_api"]
    B -->|"写入计算结果"| W{"是 workflow 引擎回写?"}

    C1 -->|是| D3["service_config_api"]
    C1 -->|否| X1([不可用: 需 WPO 先暴露端点])
    C2 -->|是| D4["service_debug_api"]
    C2 -->|否| X1

    W -->|"是: Harmony / P7 回写"| X2([走 workflow 通道<br/>MCP 不介入])
    W -->|"否: 人工修正等"| N["P3 窄写工具<br/>confirm=true · 先 dry-run 返回条数<br/>只允许写自己租户"]
    N --> K{"业务确认?"}
    K -->|否| X3([不开放])
    K -->|是| N2["仅开放具体某一类写入<br/>不开放通用写入"]

    classDef new fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    classDef old fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    classDef no fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef risk fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    class R1 new
    class D1,D2,D3,D4 old
    class X1,X2,X3 no
    class N,N2 risk
```

> 绿 = 新做的只读 MCP;灰虚线 = 复用现有 Config Manager MCP;黄 = 谨慎项;红 = 不可用 / 不开放。`/service-configs`、`/log-level` 等端点是否存在见 5.3「未验证」。

## 6. 落地需要的信息与步骤

### 6.1 MCP 需要的环境变量(参照 Config Manager MCP)

| 变量 | 说明 |
|---|---|
| `WPO_PRODOPTIMIZATION_SERVICE_URL` | 指向 `/services/{env}-wpo-prodoptimization-service/msp` |
| 鉴权 | 透传用户 Bearer Token;本地调试沿用 Keycloak password grant |
| `WPO_DEFAULT_TIMEZONE` | 单井接口 `timezone` 必填,给默认值 |

### 6.2 分期

| 期 | 内容 | 风险 |
|---|---|---|
| P0 | `wpo_overview_api`、`wpo_alarm_api`,加 `top-opportunities`;统一参数口径 | 低,只读 |
| P1 | `wpo_well_optimization_api`(含 `well-diagnosis`)、输出控制 | 低,但要处理大响应 |
| P2 | `wpo_esp_srp_api`、`wpo_activity_api` | 低 |

```mermaid
flowchart LR
    G0{"先确认 6.3<br/>Token 权限 · 网络可达 · 响应大小 · 井 ID 来源"} -->|通过| P0["P0 只读<br/>overview + alarm<br/>top-opportunities<br/>统一参数口径"]
    G0 -->|未通过| G1([先补确认项])
    P0 --> P1["P1 well_optimization<br/>well-diagnosis · 输出控制"]
    P1 --> P2["P2 esp_srp + activity"]
    P2 --> Q{"业务确实需要写入?"}
    Q -->|是| P3["P3 窄写工具<br/>confirm + dry-run"]
    Q -->|否| DONE([保持只读])
    classDef lo fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef mid fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    class P0,P1,P2 lo
    class P3 mid
```
| P3(可选) | 窄写工具,带 confirm 与 dry-run | 中,需要业务确认 |

### 6.3 先要确认的事

1. 用户 Token 能否直接访问 WPO(是否需要特定 Keycloak role),WPO 的权限校验在哪(`TenantMgrRequestFilter` 类似的过滤器,没有读 WPO 的)。
2. 接口响应的真实大小与耗时,决定默认 `max_items`。
3. WPO 的 `/services/.../msp` 在 Harmony 所在网络是否可达(README 提示 DSIS 里的地址可能是集群内主机名)。
4. 各接口里 "well id" 的来源:是不是已有"按井名查井 ID"的接口,没有的话 `resolve-well` 要走 `pdm_api`。
5. ERL、WPE 两个兄弟服务要不要纳入同一个 MCP(没读它们的代码)。

## 7. 与 Config Manager MCP 的对比

| 维度   | Config Manager MCP | WPO MCP(建议)    |
| ---- | ------------------ | -------------- |
| 面向   | 平台管理员、配置           | 生产优化工程师、运营     |
| 后端数量 | 多个微服务              | 1 个服务(兄弟服务待定)  |
| 读写比  | 读写都有,有破坏性操作        | 先只读            |
| 核心价值 | 统一多服务入口、封装多步流程     | 统一参数口径、跨接口汇总诊断 |
| 安全重点 | 破坏性操作确认、文件覆盖       | 响应体积、租户与权限     |
| 工具数  | 6                  | 5              |

## 8. 未确认事项

- 全部是**读代码推断**,没有启动 WPO、没有调用任何接口。
- 接口数量按注解计数(2026-12-02),`GET-API-DOCS.md` 生成于 2026-10-19,两者是否一致没逐条核对。
- 写接口的表名里,设备类和 `dynacard-new` 没有逐个核对。
- 数据在 PDM 与自有 Postgres 之间如何划分,只看了 mapper 的表名(都是 workflow 结果表),读类接口大多走 PDM,但没有逐个核对。
- WPO 是否暴露 MSP 标准的配置与诊断端点(见 5.3)。
- 兄弟服务 ERL、WPE 的能力。
