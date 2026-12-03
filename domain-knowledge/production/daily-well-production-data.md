# 油井每日生产数据(Daily Well Production Data)与 WPO 数据模型

> **性质**:通用油气生产管理知识整理,面向 DFS / WPO 场景。**未与 DFS 实际数据模型或接口逐项核对**,
> 字段是否已存在于系统、叫什么名字,需要另行确认。"推荐核心字段"(第四节)是**设计建议**,不是已实现的结构。
> **来源**:用户提供的 AI 对话整理稿,出处未核实;其中引用的监管指南(CNLOPB)与 Volve 公开数据集的说法未回查原文。
>
> 相关文档:
> [oil-rate-kpis.md](oil-rate-kpis.md)(WSO / WT / Alloc 口径)·
> [esp-wells-monitoring.md](esp-wells-monitoring.md) · [gl-wells-monitoring.md](gl-wells-monitoring.md) ·
> [../well-test-model-calibration-data-prep.md](../well-test-model-calibration-data-prep.md)(试井与校准的数据准备)·
> [../vlp-and-ipr.md](../vlp-and-ipr.md) ·
> [well-monitoring-indicator-system.md](well-monitoring-indicator-system.md)(持续监测指标与 Agent 任务)

## 0. 每日记录要回答的五个问题

1. 今天生产了多少油、气、水?
2. 油井是否正常运行?
3. 生产压力和运行参数是否变化?
4. 产量相较昨天、上周是否下降?
5. 是否存在故障、停井或生产异常?

按此可把每日数据分为六类:**生产产量、生产状态、压力温度、设备运行、生产测试、异常事件**。

## 一、六类数据

### 1. 核心生产数据(Daily Production)

| 数据 | 英文 | 单位 | 说明 |
|---|---|---|---|
| 日产油量 | Oil Rate / Volume | bbl/d 或 m³/d | 每日产油 |
| 日产水量 | Water Rate / Volume | bbl/d 或 m³/d | 每日产水 |
| 日产气量 | Gas Rate / Volume | Mscf/d 或 m³/d | 每日产气 |
| 日产液量 | Liquid Rate | bbl/d 或 m³/d | 油 + 水 |
| 含水率 | Water Cut | % | 水量 / 液量 |
| 气油比 | GOR | scf/STB | 产气量 / 产油量 |
| 累计产油 / 水 / 气 | Cumulative Oil / Water / Gas | bbl / bbl / Mscf | 投产至今累计 |

**示例**(液量不变,油降水升):

| 日期 | Oil | Water | Gas | Liquid | Water Cut |
|---|---|---|---|---|---|
| Dec 01 | 120 | 80 | 240 | 200 | 40% |
| Dec 02 | 115 | 85 | 230 | 200 | 42.5% |
| Dec 03 | 105 | 95 | 220 | 200 | 47.5% |

总液量不变、产油持续下降、产水增加、含水率升高 → 生产状态可能在变化,需进一步分析(含水上升、举升/生产制度变化等需结合其他数据判断)。

### 2. 油井生产状态(Well Status)

| 数据 | 英文 | 说明 |
|---|---|---|
| 油井状态 | Well Status | Producing / Shut-in / Idle |
| 生产时间 | Producing Hours | 当天实际生产小时数 |
| 停井时间 | Downtime | 停井小时数 |
| 停井原因 | Downtime Reason | 设备故障、检修、无生产需求等 |
| 生产日期 | Production Date | 数据对应日期 |
| 运行效率 | Uptime / Availability | 实际运行时间占比 |

例:运行 18 h、停井 6 h → Uptime = 75%。

> **口径注意**:日产量要明确是**实际日历日产量**,还是**折算到 24 小时的生产能力**。两者差异即 Producing Hours 的影响。

### 3. 压力和温度(Pressure & Temperature)

| 数据 | 英文 | 单位 | 说明 |
|---|---|---|---|
| 油管压力 | Tubing Head Pressure (THP) | psi / bar | 油管出口压力 |
| 套管压力 | Casing Head Pressure (CHP) | psi / bar | 油管与套管环空压力 |
| 井底流压 | Bottomhole Flowing Pressure (BHP) | psi / bar | 生产时井底压力 |
| 井口温度 | Wellhead Temperature (WHT) | °C / °F | 井口流体温度 |
| 井底温度 | Bottomhole Temperature (BHT) | °C / °F | 井底温度 |
| 分离器压力 / 温度 | Separator Pressure / Temperature | psi·bar / °C·°F | 油气分离设备 |

> 并非所有井都有连续井底压力/温度监测。有的来自井下传感器,有的来自定期测试或工程估算。

### 4. 举升设备运行(Artificial Lift / Equipment)

| 举升方式 | 监测参数 |
|---|---|
| **ESP 电潜泵** | Pump Frequency (Hz)、Motor Current (A)、Motor Voltage (V)、Motor Temperature、Pump Intake Pressure、Pump Discharge Pressure |
| **GL 气举** | Gas Injection Rate、Injection Pressure、Injection Temperature、Injection Gas Valve Status |
| **PCP 螺杆泵** | Pump Speed (RPM)、Motor Current、Torque、Pump Temperature、Discharge Pressure |
| **Rod Pump 抽油机** | Pumping Speed (SPM)、Stroke Length、Motor Current、Dynamometer Data(示功图)、Load |

用途:判断设备是否过载、效率下降、泵故障或异常运行。

### 5. 油井测试(Well Test)

区分两个概念:

- **Daily Production**:每天的生产记录。
- **Well Test**:在特定时间段做的测试,确定油、气、水**实际产出能力**。

| 测试日期 | 测试时长 | Oil Rate | Water Rate | Gas Rate |
|---|---|---|---|---|
| Dec 01 | 4h | 120 | 80 | 240 |
| Dec 05 | 4h | 115 | 90 | 230 |
| Dec 10 | 4h | 105 | 100 | 220 |

测试数据还应含:测试分离器压力 / 温度、测试期间油气水产量、测试持续时间、测试方法与数据来源。

对 WPO 的意义:Well Test 用于**校准 Prosper 等生产模型**,判断模型预测与实际生产的偏差(见 [../well-test-model-calibration-data-prep.md](../well-test-model-calibration-data-prep.md))。

### 6. 生产异常事件(Daily Events)

| 事件 | 英文 | 说明 |
|---|---|---|
| 停井 | Shut-in Event | 油井停止生产 |
| 设备故障 | Equipment Failure | 泵、电机或其他设备故障 |
| 生产调整 | Production Adjustment | 调整生产参数 |
| 作业 | Workover / Intervention | 修井、检修、干预 |
| 生产限制 | Production Constraint | 受管线、压力、设施限制 |
| 异常报警 | Alarm / Alert | 压力、温度或设备参数异常 |

## 二、三个数据层次:哪些是"真正每天都有"

| 层级 | 典型数据 | 常见频率 |
|---|---|---|
| 每日生产记录 | 油气水产量、生产小时、井状态 | 每日 |
| 实时监测数据 | 压力、温度、泵频率、电流、流量 | 秒级至分钟级(取决于设备) |
| 定期测试数据 | Well Test、井底流压、产能测试 | 按计划或生产需要 |

`[来源称]` 纽芬兰与拉布拉多海上监管机构(CNLOPB)的生产记录指南将油气水产量、生产小时、分离器压力温度、油管头压力、井下压力列为生产井每日记录内容;Equinor Volve 公开数据集有按井按日的产量、生产小时、井底/井口/环空压力、温度字段。`[未核实]` 未回查原文。

## 三、四类数据各回答什么

| 数据 | 回答的问题 |
|---|---|
| Daily Production | 这口井每天**实际**生产了多少 |
| Real-time Monitoring | 这口井**当前**运行得怎么样 |
| Well Test | 这口井**在测试条件下**具备什么生产能力 |
| Prosper Model | **不同生产条件下**理论上能达到什么状态 |

四类结合,才构成较完整的 WPO 生产优化数据体系。Daily Production **不等于**实时监测数据,也**不等于** Well Test 数据。

## 四、Daily Production 数据模型建议

先定义一套标准的每日油井数据结构,**不要一开始就把所有设备参数混在一起**。

| 字段 | 示例 | 必要性 |
|---|---|---|
| Well ID | WELL-001 | 必须 |
| Production Date | 2026-12-03 | 必须 |
| Well Status | Producing | 必须 |
| Oil Volume | 120 bbl | 必须 |
| Water Volume | 80 bbl | 必须 |
| Gas Volume | 240 Mscf | 必须 |
| Producing Hours | 24 h | 必须 |
| Lift Type | ESP / GL / PCP | 必须 |
| Liquid Volume | 200 bbl | 推荐 |
| Water Cut | 40% | 推荐 |
| GOR | 2,000 scf/STB | 推荐 |
| THP | 1,200 psi | 推荐 |
| CHP | 800 psi | 推荐 |
| WHT | 65 °C | 推荐 |
| Choke Size | 32/64 in | 推荐 |
| BHP | 2,500 psi | 可选 |

额外元数据:

- `data_source`:传感器 / 人工录入 / 计算分配
- `measurement_method`:测量方法
- `data_quality`:数据质量
- `is_allocated`:是否为分配产量
- `last_updated`:最后更新时间

> **关键规则**:没有测量到的数据必须是 **NULL**,不能填 0,否则缺失会被误判为零产量。

## 五、从原始数据到生产决策

```
Daily Production Data(油/气/水/压力/温度/小时)
 ├─ 产量分析  → Production Trend · Decline Rate · Water Cut
 ├─ 压力分析  → Pressure Trend · Flowing Conditions · Pressure Drop
 ├─ 设备分析  → Pump Performance · Equipment Health · Operating Efficiency
 └─ 模型分析  → Prosper Calibration · Model Prediction · Production Optimization
                         ↓
        Production Optimization Decision
        是否调整泵频率、注气量、生产制度,或安排设备检修?
```

## 待核对

- `[待验证]` DFS / WPO 现有表结构中,上述字段的实际名称、单位与可空性。
- `[待验证]` 分配产量(Allocation)与 WSO / WT 口径在每日记录中如何区分,见 [oil-rate-kpis.md](oil-rate-kpis.md)。
