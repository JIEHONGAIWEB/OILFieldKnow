# WSO Analysis Chart 结构与「新增图表类型」指南

**来源:** 整理自 `wpo-app` 仓库中的 `ARCHITECTURE.md`(2026-12-04),并补充流程图。
**路径:** `libs/wso/src/lib/features/well-analysis/components/analysis-chart/`
**相关文档:** [wso-chart-panel-architecture.md](wso-chart-panel-architecture.md)(WSO overview 图表)、[wso-analysis-chart-tooltip-field-mapping.md](wso-analysis-chart-tooltip-field-mapping.md)(tooltip 字段映射)、[chart-extension-manual-zh.md](chart-extension-manual-zh.md)
**仓库内配套文档:** `parts/common/README.md`、`parts/common/interaction/README.md`

## 1. 先说结论

- `analysis-chart.component.ts`(约 1400 行)只做**编排**:signals、effect、事件绑定、输出事件。业务逻辑在 `core/`(配置 + 数据转换)和 `parts/common/`(请求 / 加载 / 渲染 / 交互)。
- 图表分两类:**标准 ECharts 管线**(走 `createAnalysisChartOptions`)和**独立面板**(Well Trend、Dyna Card,不走管线)。
- 最大的坑:`title → chartKey` 的映射在**三处**各有一份,漏改任一处会**静默退化**,不报错。

## 2. 组件职责

模板 `analysis-chart.component.html` 的组成:

| 区块 | 说明 |
| --- | --- |
| `#chartToolbar` 模板 | Opportunities 复选框 + 地球按钮(打开 Operating Envelope)。由 `shouldShowChartToolbar(title)` 控制,白名单 `TOOLBAR_VISIBLE_TITLES`(Inflow / GL / Pump) |
| `#chartSlot` 模板 | 单个图表槽:`isWellTrendTitle` → `<analysis-well-trend-panel>`;否则 `<com-chart [options]="chartCardByRequestKey()[requestKey].options">` |
| 主体 | ① `dynaChartCard()` 存在时渲染 `<lib-analysis-dyna-chart-panel>`(SRP 专用,独立面板);② `carouselChartPages()` 用 `p-carousel` 分页,每页 `single` 或两个 `half` 槽 |
| `p-dialog` | Operating Envelope 弹窗 |

```mermaid
flowchart TD
    CMP[analysis-chart.component<br/>编排层]

    CMP --> TB["#chartToolbar<br/>Opportunities 复选框 + 地球按钮"]
    CMP --> DYNA{dynaChartCard 存在?}
    CMP --> CAR[carouselChartPages<br/>p-carousel 分页]
    CMP --> DLG[p-dialog<br/>Operating Envelope]

    DYNA -->|是| DP[lib-analysis-dyna-chart-panel<br/>SRP 独立面板]
    CAR --> PG{每页布局}
    PG -->|single| SLOT1["#chartSlot"]
    PG -->|half ×2| SLOT2["#chartSlot ×2"]

    SLOT1 --> W{isWellTrendTitle?}
    SLOT2 --> W
    W -->|是| WT[analysis-well-trend-panel<br/>独立面板]
    W -->|否| CC[com-chart<br/>标准 ECharts 管线]

    TB -.->|shouldShowChartToolbar<br/>TOOLBAR_VISIBLE_TITLES| CMP

    classDef std fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef indep fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-width:2px
    classDef orch fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    class CC std
    class DP,WT indep
    class CMP orch
```

> 配色:🔵 蓝 = 标准 ECharts 管线;🟣 紫 = 独立面板(不走 core 管线);🟠 橙 = 编排层。

## 3. 目录结构

```
analysis-chart/
├─ analysis-chart.component.*          编排层
├─ analysis-dyna-chart-panel.*         Dyna Card(SRP)独立面板,不走 core 的 ECharts 管线
├─ well-trend/                         Well Trend 独立面板,不走 core 管线(loader 返回 of({}))
├─ core/
│  ├─ types/            AnalysisChartDefinition / SeriesDefinition / Loader / Context 类型
│  ├─ config/
│  │  ├─ analysis-chart.constants.ts   ANALYSIS_CHART_KEY / TITLE / API_KEY / PRODUCTION_METHOD
│  │  ├─ analysis-chart.pages.ts       title → {chartKey,title,apiKey} 与分页配置
│  │  ├─ analysis-chart-legend.policy.ts  图例别名 / 机会点(opportunities)/historic 白名单
│  │  └─ definitions/                  每种图的 legend + series 静态定义,按生产方式分变体
│  ├─ loaders/          chartKey → 后端请求函数(CHART_LOADER_FACTORIES)
│  ├─ matchers/         标题/生产方式规范化工具
│  └─ transformers/
│     ├─ analysis-chart.builders.ts    createAnalysisChartOptions:总装配入口
│     ├─ extractors/                   后端响应 → seriesDataByKey
│     ├─ composers/ + *-facade.ts      definition + seriesData → ECharts series[]
│     ├─ parts/                        axes / tooltip / legend / graphic / no-opportunity
│     └─ export/                       Excel 导出列与行
└─ parts/common/
   ├─ request/      title→chartKey/apiKey、requestKey、请求上下文
   ├─ loading/      加载生命周期、同 key 跳过、取消
   ├─ render/       页面/卡片 view model、安全构建 options、主题
   ├─ interaction/  点选 / 图例 / 高亮 / 选中样式
   └─ detail/       选中点 → 详情表 payload、actions
```

外部相关文件(目录之外):

- `../../configs/well-analysis-chart-title.config.ts`:**决定每种生产方式显示哪些图、顺序**。
- `../../servies/analysis-chart.service.ts`:后端 API 方法(`getInflowPerformance`、`getGradientPlot` …)。

### 3.1 分层关系图

```mermaid
flowchart LR
    subgraph EXT [目录外]
        TC[well-analysis-chart-title.config.ts<br/>生产方式 → 标题列表]
        SVC[analysis-chart.service.ts<br/>MicroHttpService]
    end

    subgraph ORCH [编排层]
        CMP[analysis-chart.component]
    end

    subgraph PC [parts/common]
        REQ[request<br/>requestKey / chartKey / apiKey]
        LOAD[loading<br/>加载生命周期 · 同 key 跳过 · 取消]
        REN[render<br/>卡片 view model · 主题]
        INT[interaction<br/>点选 / 图例 / 高亮]
        DET[detail<br/>选中点 → 详情表]
    end

    subgraph CORE [core]
        CFG[config<br/>constants · pages · definitions · legend.policy]
        LDR[loaders<br/>CHART_LOADER_FACTORIES]
        TRF[transformers<br/>builders · extractors · composers · parts · export]
    end

    TC --> CMP
    CMP --> REQ
    CMP --> LOAD
    CMP --> REN
    CMP --> INT
    INT --> DET
    REQ --> CFG
    LOAD --> LDR
    LDR --> SVC
    REN --> TRF
    TRF --> CFG

    classDef ext fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-width:2px,stroke-dasharray:4 3
    classDef orch fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef pc fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef core fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    class TC,SVC ext
    class CMP orch
    class REQ,LOAD,REN,INT,DET pc
    class CFG,LDR,TRF core
```

> 配色:⚪ 灰 = 目录外文件;🟠 橙 = 编排层;🟢 绿 = `parts/common`;🔵 蓝 = `core`。

## 4. 运行时数据流

```
生产方式 productionMethod
  → getWellAnalysisChartTitles()            [title.config]   得到标题列表
  → buildPageRefs → requestKey = `${title}-${index}-${method}`
  → loadChartData → getAnalysisChartLoader(context)           [core/loaders] 调 service
  → chartDataByTitle[title] = 原始响应
  → createChartCard → buildAnalysisChartOptionsSafely
      → createAnalysisChartOptions(title, method, data, date, showOpportunities, unitResolvers)
          1 getAnalysisChartKeyByTitle(title)             → chartKey
          2 getAnalysisChartDefinitionByTitle(title, m)   → legend/series 定义(按生产方式分变体)
          3 extractAnalysisChartSeriesData(chartKey,...)  → seriesDataByKey
          4 composeAnalysisChartSeries(chartKey,...)      → series[]
          5 resolveAnalysisNoOpportunity / VisualPreset   → 空态
          6 buildAnalysisLegendData(legend.policy)        → 图例
          7 buildAnalysisAxes / Tooltip / Graphic         → 轴/提示/空态图
          8 resolveAnalysisExportPayload                  → 导出
      → applyAnalysisSelectedPointStyle → applyAnalysisChartTheme → resolveAnalysisChartActions
  → <com-chart [options]>
```

**关键点:** `chartKey` 的路由靠 **title 字符串**(`getAnalysisChartKeyByTitle` 用 title 查表),title 与 key 在多处各有一张映射表,新增类型必须全部补齐(见第 5 节)。

### 4.1 数据流程图

```mermaid
flowchart TD
    A([生产方式 productionMethod]) --> B["getWellAnalysisChartTitles()<br/>title.config → 标题列表"]
    B --> C["buildPageRefs<br/>requestKey = title-index-method"]
    C --> D[loadChartData]
    D --> E["getAnalysisChartLoader(context)<br/>core/loaders"]
    E --> F[(analysis-chart.service<br/>后端 API)]
    F --> G["chartDataByTitle[title]<br/>= 原始响应"]
    G --> H[createChartCard]
    H --> I[buildAnalysisChartOptionsSafely]

    subgraph PIPE [createAnalysisChartOptions · 总装配]
        direction TB
        P1["① getAnalysisChartKeyByTitle<br/>title → chartKey"]
        P2["② getAnalysisChartDefinitionByTitle<br/>legend / series 定义(按生产方式变体)"]
        P3["③ extractAnalysisChartSeriesData<br/>响应 → seriesDataByKey"]
        P4["④ composeAnalysisChartSeries<br/>→ ECharts series[]"]
        P5["⑤ resolveAnalysisNoOpportunity<br/>空态"]
        P6["⑥ buildAnalysisLegendData<br/>图例 + legend.policy"]
        P7["⑦ buildAnalysisAxes / Tooltip / Graphic"]
        P8["⑧ resolveAnalysisExportPayload<br/>Excel 导出"]
        P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8
    end

    I --> P1
    P8 --> J[applyAnalysisSelectedPointStyle]
    J --> K[applyAnalysisChartTheme]
    K --> L[resolveAnalysisChartActions]
    L --> M([com-chart options])

    classDef orch fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef pc fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef core fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef ext fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-width:2px,stroke-dasharray:4 3
    class B ext
    class F ext
    class C,D,G,H,I,J,K,L pc
    class E core
    class P1,P2,P3,P4,P5,P6,P7,P8 core
    style PIPE fill:#eff6ff,stroke:#2563eb,stroke-dasharray:4 3
```

> 配色:🟢 绿 = `parts/common`(请求 / 加载 / 渲染);🔵 蓝 = `core`(loader、转换管线);⚪ 灰 = 外部(title.config、后端 service)。

### 4.2 时序图

```mermaid
sequenceDiagram
    autonumber
    participant CMP as analysis-chart.component
    participant TC as title.config
    participant REQ as parts/common/request
    participant LD as core/loaders
    participant SVC as analysis-chart.service
    participant API as 后端 API
    participant B as core/transformers<br/>createAnalysisChartOptions
    participant REN as parts/common/render
    participant CC as com-chart

    Note over CMP: productionMethod 变化 (effect)
    CMP->>TC: getWellAnalysisChartTitles(method)
    TC-->>CMP: titles[]
    CMP->>REQ: buildPageRefs(titles)
    REQ-->>CMP: pageRefs (requestKey = title-index-method)

    loop 每个 requestKey
        CMP->>LD: loadChartData → getAnalysisChartLoader(context)
        alt 同 key 已加载 / 加载中
            LD-->>CMP: 跳过
        else 需要请求
            LD->>SVC: getXxx(query)
            SVC->>API: MicroHttpService 请求
            API-->>SVC: 原始响应
            SVC-->>LD: Observable 响应
            LD-->>CMP: chartDataByTitle[title] = 响应
        end
    end

    CMP->>REN: createChartCard
    REN->>B: buildAnalysisChartOptionsSafely(title, method, data, date, showOpportunities, unitResolvers)
    B->>B: ① title → chartKey
    B->>B: ② definition (legend / series)
    B->>B: ③ extractor → seriesDataByKey
    B->>B: ④ composer → series[]
    B->>B: ⑤ 空态 ⑥ 图例 ⑦ 轴/tooltip/graphic ⑧ 导出
    B-->>REN: ECharts options
    REN->>REN: applyAnalysisSelectedPointStyle → applyTheme → resolveActions
    REN-->>CMP: chartCardByRequestKey[requestKey]
    CMP->>CC: [options]

    Note over CC,CMP: 用户交互
    CC-->>CMP: 点击数据点 (bindChartClickSelection)
    CMP->>REN: 重算选中样式 / 详情 payload
    REN-->>CC: 更新 options (高亮)

    Note over CMP,LD: 切换生产方式 / 日期 / Opportunities 时,取消在途请求并重新触发上述流程
```

> 说明:第 ⑧ 步之后的"取消在途请求"、点选后的高亮更新,对应 `parts/common/loading/`(同 key 跳过、取消)与 `parts/common/interaction/`;时序按源码结构整理,未逐行核对调用顺序。独立面板(Well Trend / Dyna Card)的 loader 返回 `of({})`,不经过 B 这一列。

## 5. 新增一种图表类型:改造清单

假设新增 `FOO PLOT`(chartKey `foo-plot`,API `getFooPlot`)。先判断走哪条路:

```mermaid
flowchart TD
    S([新增 FOO PLOT]) --> Q{是否复用<br/>createAnalysisChartOptions<br/>标准 ECharts 管线?}

    Q -->|是| A
    Q -->|否: 像 Well Trend / Dyna Card| C

    subgraph A [A. 标准管线 · 按顺序]
        direction TB
        A1["1 constants.ts<br/>KEY / TITLE / API_KEY"] --> A2["2 pages.ts<br/>CHART_ITEM_BY_TITLE"]
        A2 --> A3["3 analysis-chart-key.util.ts<br/>KEY_BY_TITLE / API_KEY_BY_TITLE"]
        A3 --> A4["4 analysis-chart-definitions.ts<br/>DEFINITION_BY_KEY / TITLE_TO_KEY"]
        A4 --> A5["5 新建 foo.definitions.ts<br/>legend[] + series[]"]
        A5 --> A6["6 service.getFooPlot<br/>走 MicroHttpService"]
        A6 --> A7["7 loaders.ts<br/>createFooLoaderFactory"]
        A7 --> A8["8 新建 foo.extractor.ts<br/>注册 EXTRACTOR_BY_CHART_KEY"]
        A8 --> A9{"9 需要自定义 series?"}
        A9 -->|是| A9a["新建 foo.composer.ts<br/>注册 COMPOSER_BY_CHART_KEY"]
        A9 -->|否| A9b["默认 composeSeriesByLegend"]
        A9a --> A10
        A9b --> A10["10 well-analysis-chart-title.config.ts<br/>决定哪些生产方式显示"]
    end

    subgraph C [C. 独立面板]
        direction TB
        C1["1 常量 + pages.ts + key.util<br/>同 A1–A3"] --> C2["2 loader 用<br/>createEmptyChartLoaderFactory(of({}))"]
        C2 --> C3["3 新建独立组件<br/>standalone + inject() + Signals"]
        C3 --> C4["4 html #chartSlot 加分支<br/>ts 加 isFooTitle()"]
        C4 --> C5["5 title.config 加显示规则"]
    end

    A10 --> B{需要特性定制?}
    C5 --> Z
    B -->|是| B1[见 B 表:轴 / tooltip / 图例 / 空态 / 导出 / 点选]
    B -->|否| Z([完成])
    B1 --> Z

    classDef std fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef indep fill:#f3e8ff,stroke:#9333ea,color:#581c87,stroke-width:2px
    classDef warn fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:3px
    class A1,A2,A3,A4,A5,A6,A7,A8,A9a,A9b,A10 std
    class C1,C2,C3,C4,C5 indep
    class A2,A3,A4 warn
    style A fill:#eff6ff,stroke:#2563eb,stroke-dasharray:4 3
    style C fill:#faf5ff,stroke:#9333ea,stroke-dasharray:4 3
```

> 配色:🔵 蓝 = 标准管线步骤;🟣 紫 = 独立面板步骤;🔴 红框 = **三张 title→key 映射表**(A2/A3/A4),漏改任一处会静默退化。

### A. 必改(走标准 ECharts 管线时)

| # | 文件 | 改动 |
| --- | --- | --- |
| 1 | `core/config/analysis-chart.constants.ts` | 在 `ANALYSIS_CHART_KEY` / `ANALYSIS_CHART_TITLE` / `ANALYSIS_CHART_API_KEY` 各加一项 |
| 2 | `core/config/analysis-chart.pages.ts` | `CHART_ITEM_BY_TITLE` 加 `'FOO PLOT'` 项(否则 chartKey 退化为 slug、apiKey 为空) |
| 3 | `parts/common/request/analysis-chart-key.util.ts` | `ANALYSIS_CHART_KEY_BY_TITLE`、`ANALYSIS_CHART_API_KEY_BY_TITLE` 各加映射 |
| 4 | `core/config/definitions/analysis-chart-definitions.ts` | `ANALYSIS_CHART_DEFINITION_BY_KEY` 与 `ANALYSIS_CHART_TITLE_TO_KEY` 加条目;若按生产方式分变体,仿 `resolveGradientPlotDefinition` 增加 resolver 并在 `getAnalysisChartDefinitionByTitle` 里分派 |
| 5 | 新建 `definitions/analysis-chart-foo.definitions.ts` | 导出 `FOO_PLOT_DEFINITION`(`legend[]` + `series[]`,参考 `pump.definitions.ts`;公共状态序列用 `buildBaseStatusSeries()`),并在 `definitions/index.ts` 导出 |
| 6 | `servies/analysis-chart.service.ts` | 新增 `getFooPlot(query)`(走 `MicroHttpService`,禁止直接 HttpClient) |
| 7 | `core/loaders/analysis-chart.loaders.ts` | 新增 `createFooLoaderFactory`,加入 `CHART_LOADER_FACTORIES`(不加会抛 "not implemented") |
| 8 | 新建 `core/transformers/extractors/analysis-chart-foo.extractor.ts` | `extractFooSeriesData(response, productionMethod?)` 返回 `AnalysisSeriesDataMap`(key 与 definition.series[].key 对应);在 `extractors/index.ts` 导出,并在 `analysis-chart-series.extractors.ts` 的 `EXTRACTOR_BY_CHART_KEY` 注册 |
| 9 | 组合 series | 无特殊需求可跳过——默认走 `composeSeriesByLegend`。需要自定义(z-index、机会点过滤等)则新建 `composers/analysis-chart-foo.composer.ts`,并在 `analysis-chart-series-composer-facade.ts` 的 `COMPOSER_BY_CHART_KEY` 注册 |
| 10 | `../../configs/well-analysis-chart-title.config.ts` | 决定在哪些生产方式出现:改 `DEFAULT_TITLE_GROUP` 或 `FIRST_TITLE_OVERRIDE_BY_METHOD`,并调整 `getWellAnalysisChartTitles` 返回数组 |

### B. 按需改(视图表特性)

| 文件 | 何时需要 |
| --- | --- |
| `transformers/parts/analysis-chart-axes.builder.ts` | `usesValueXAxis` 列表(数值型 X 轴)、轴名称/单位、`nameGap`;不加则默认类目轴、无专属轴名 |
| `transformers/parts/analysis-chart-tooltip.builder.ts`(623 行) | 自定义 tooltip 内容/单位 |
| `config/analysis-chart-legend.policy.ts` | 图例别名、opportunities/historic 模式下的图例白名单 |
| `transformers/parts/analysis-chart-no-opportunity.builder.ts` | 需要"无机会点"空态(目前 Inflow/Pump/GL) |
| `transformers/export/analysis-chart-export.builder.ts` | Excel 导出列定义 |
| `analysis-chart.component.ts` `TOOLBAR_VISIBLE_TITLES` | 需要 Opportunities 复选框/地球按钮 |
| `parts/common/interaction/analysis-chart-selection-rules.util.ts` | 需要点选高亮:`isAnalysisSelectedPointHighlightEnabledTitle` 标题白名单 + `isAnalysisSelectableScatterSeriesName` 系列名白名单;选中详情见 `detail/` |
| `parts/common/detail/analysis-chart-detail-table.util.ts` | `resolveAnalysisChartActions` 工具栏按钮(展开/折叠/详情) |
| `core/index.ts` | 如需对外导出新模块 |

### C. 若新类型是「独立面板」(像 Well Trend / Dyna Card)

不走 `createAnalysisChartOptions`,改动更少但要改模板:

1. 常量 + `pages.ts` + key.util 映射同 A1–A3;loader 用 `createEmptyChartLoaderFactory`(`of({})`)。
2. 新建独立组件(standalone + `inject()` + Signals,selector 前缀 `lib`/`app`)。
3. 在 `analysis-chart.component.html` 的 `#chartSlot` 增加分支(参考 `isWellTrendTitle`),并在 ts 中加 `isFooTitle()`;若像 Dyna Card 要整行独占,则参考 `dynaChartCard()` 单独渲染。
4. 在 title.config 里加入显示规则。

## 6. 三张 title→key 映射表(静默退化风险)

| 映射表 | 位置 | 漏改后的表现 |
| --- | --- | --- |
| `CHART_ITEM_BY_TITLE` | `core/config/analysis-chart.pages.ts` | chartKey 退化为 slug、apiKey 为空 |
| `ANALYSIS_CHART_KEY_BY_TITLE` / `ANALYSIS_CHART_API_KEY_BY_TITLE` | `parts/common/request/analysis-chart-key.util.ts` | `getAnalysisChartKeyByTitle` 返回 title 本身 |
| `ANALYSIS_CHART_DEFINITION_BY_KEY` / `ANALYSIS_CHART_TITLE_TO_KEY` | `core/config/definitions/analysis-chart-definitions.ts` | 使用默认 "Series" 定义 |

## 7. 从哪里入手读代码(推荐顺序)

1. `core/config/analysis-chart.constants.ts` — 全部 key/title 一览。
2. `well-analysis-chart-title.config.ts` — 哪个生产方式出哪些图。
3. `core/transformers/analysis-chart.builders.ts` `createAnalysisChartOptions` — 总流程,一屏看懂。
4. 任选一条完整链路对照(建议 Pump 或 Gradient):`definitions/pump` → `extractors/pump` → `composers/pump` → `loaders` → `service`。
5. `analysis-chart.component.ts`:先读 `createChartCard`(≈582)、`loadChartData`(≈720)、`bindChartClickSelection`(≈1132)。
6. 交互问题看 `parts/common/interaction/README.md` 的 Troubleshooting。

## 8. 注意事项 / 现有坑

- **映射表重复**:见第 6 节,三处各一份,漏改任一处会静默退化,不报错。
- title 必须与 `title.config` 返回字符串**逐字一致**(含大小写、`/`),因为是查表键。
- 数据按 **title** 存(`chartDataByTitle[title]`),同一页不要放两个同 title 的图。
- 新代码需满足仓库 ESLint:导出函数显式返回类型、`===`、`curly`、`return` 前空行、不用 `console.log`。
- 文中行号(≈582 / ≈720 / ≈1132)和"约 1400 行"来自源文档,代码变动后会漂移。

## 9. 复杂度评估

**依据:** 仅基于本文档描述的结构,未读源码核实。**整体:中高**——数据流本身简单,新增图表的改动面大。

| 维度 | 判断 | 依据 |
| --- | --- | --- |
| 分层 | 清晰,偏重 | `core` 与 `parts/common` 共 7 类以上子目录;一次渲染经过 8 步管线 |
| 新增图表成本 | **高** | 标准管线至少改 10 处(含新建 3 个文件),按需改的还有 9 类;独立面板较轻,但要改模板 |
| 最大风险 | **title→key 映射重复三处** | 漏改不报错,只会静默退化(见第 6 节) |
| 隐式耦合 | 中 | 路由靠 title 字符串逐字匹配(含大小写和 `/`);数据按 title 存,同页不能有两个同 title 的图 |
| 单文件体量 | 偏大 | 组件约 1400 行,`tooltip.builder` 623 行 |
| 双管线并存 | 增加心智负担 | 标准 ECharts 管线与独立面板(Well Trend / Dyna Card)并存,新增前要先判断走哪条 |
| 数据流 | 低 | 线性:标题列表 → 请求 → 转换 → 渲染,无分叉回环 |

**读起来不难,改起来吃力:** 同一份信息(图的 title / key / api)散在多处,靠人工补齐。

**降复杂度的建议(非源文档内容):**

1. 把三张 title→key 映射合并成一份单一注册表,其余两份由它派生。
2. 或加一个单测,断言三处的 key 集合一致,让漏改直接报错而不是静默退化。
3. 长期可拆分 `tooltip.builder` 和组件中的事件绑定逻辑,按图表类型分文件。
