# Well Analysis：日期生效后 Schematic / KPI 请求时序梳理（2026-12-02）

**来源:** `EEE-WPO/wpo-11-09-latest/wpo-app/docs/implementation/well-analysis-date-schematic-kpi-sequence-2026-12-02.md`(2026-12-02 收录;以仓库文档为准)
**关联:** [feature-history/2026-12-01-wpo-stage-1-optimization.md](../feature-history/2026-12-01-wpo-stage-1-optimization.md)(`resolveSelectedDate` / `normalizeDate` 的来源)

## 1. 目标

梳理「拿到可用日期并生效」后，`schematic` 与 `KPI` 请求的真实发送时序，用于判断：

1. 是否可能用旧日期请求 `schematic`；
2. 是否可能出现“不是最新日期”的数据请求。

---

## 2. 关键代码入口

- 页面日期与可用日期收敛：
  - `libs/wso/src/lib/features/well-analysis/well-analysis.component.ts`
- 日期导航状态读写：
  - `libs/wso/src/lib/features/well-analysis/model/analysis-navigation-date.ts`
- schematic / KPI 共用接口：
  - `libs/wso/src/lib/features/well-analysis/servies/well-analysis.service.ts`
- schematic 触发请求逻辑：
  - `libs/wso/src/lib/features/well-analysis/components/schematic/schematic.component.ts`
- KPI 触发请求逻辑：
  - `libs/wso/src/lib/features/well-analysis/components/kpi/kpi.component.ts`

---

## 3. 时序图 A：选井后（含日期生效）到 schematic 请求

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant WA as WellAnalysisComponent
    participant S as SchematicComponent
    participant API as WPO API

    U->>WA: 在全局筛选中选中井
    WA->>WA: selectedWell.set(...)
    WA->>API: getAvailableDate(wellId)（异步）
    WA->>S: 传入 selectedWell + 当前 selectedDate(初始值)
    S->>API: getSchematicData(wellId, selectedDate初始值/null)

    API-->>WA: 返回可用日期(min/max/unAvailableDates)
    WA->>WA: resolveSelectedDate(...) 计算最终生效日期
    WA->>S: selectedDate 更新为生效日期
    S->>S: unsubscribe 前一次 schematic 请求
    S->>API: getSchematicData(wellId, 生效日期)
```

### 结论（时序图 A）

- **会出现“生效前请求”**：存在一次使用“初始 selectedDate（或 null）”的 schematic 请求先发出，然后才在可用日期返回后再发起“生效日期”的请求。
- **最终展示通常以生效日期为准**：`SchematicComponent` 在新请求前会对旧请求 `unsubscribe`，旧请求不会继续更新当前订阅回调。

---

## 4. 时序图 B：用户手动改日期后 schematic 请求

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant WA as WellAnalysisComponent
    participant S as SchematicComponent
    participant API as WPO API

    U->>WA: DatePicker 选择日期
    WA->>WA: onDateModelChange(date)
    WA->>WA: selectedDate = normalizeDate(date)
    WA->>S: selectedDate 输入变化
    S->>S: unsubscribe 前一次 schematic 请求
    S->>API: getSchematicData(wellId, 新日期)
```

### 结论（时序图 B）

- 日期每次变更会触发新的 schematic 请求；
- 旧请求在组件内会被取消订阅，降低旧响应覆盖新状态的风险。

---

## 5. KPI 请求时序（与日期无关）

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant K as KpiComponent
    participant API as WPO API

    U->>K: 切换井（wellId变化）
    K->>API: getSchematicData(wellId, null)
    API-->>K: 返回 realtime 数据
    U->>K: 仅切换日期
    K-->>K: 不触发新请求（wellId未变）
```

### 结论（KPI）

- KPI 当前只监听 `wellId`，不监听 `selectedDate`；
- KPI 请求固定传 `date = null`（实时口径），因此不会跟随页面日期切换。

---

## 6. 风险判断（针对“旧日期/非最新日期”）

### 6.1 schematic

1. **是否可能以旧日期请求 schematic？**
   - **可能**。在可用日期接口返回并完成 `resolveSelectedDate` 之前，可能先发出一条基于初始日期（或 `null`）的请求。
2. **是否可能最终显示为旧日期结果？**
   - 当前实现有 `unsubscribe` 保护，风险较低；但在“生效日期请求返回前”的短窗口内，用户可能短暂看到上一条请求的数据。

### 6.2 KPI

1. **是否可能不是页面最新日期的数据？**
   - **会**，且是当前设计行为：KPI 走实时请求（`date=null`），不与页面 `selectedDate` 对齐。

---

## 7. 待确认事项（Open Questions）

1. 产品预期是否要求 KPI 与页面 `selectedDate` 严格对齐？  
   - 若要求对齐，需将 `selectedDate` 纳入 KPI 输入与请求触发条件。
2. 页面是否需要在“生效日期确定前”阻止 schematic 首次请求，避免先发一次初始日期请求？

