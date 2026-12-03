# 油井持续监测指标体系与 Agent 每日任务(WPO 设计视角)

> **性质**:面向"油田智能化运营(Agent + WPO)"的指标体系设计建议,**不是已实现的功能**。
> **来源**:用户提供的 AI 对话整理稿,出处未核实;频率分层(1–60 秒、5–60 分钟)、"1000 口井 / 25 口异常"等数字为示意,**未与 DFS / WPO 实际采集能力核对**。
>
> 相关文档:
> [daily-well-production-data.md](daily-well-production-data.md)(每日生产数据与数据模型)·
> [oil-rate-kpis.md](oil-rate-kpis.md) · [esp-wells-monitoring.md](esp-wells-monitoring.md) · [gl-wells-monitoring.md](gl-wells-monitoring.md) ·
> [../ai-agent-model-driven-optimization.md](../ai-agent-model-driven-optimization.md)(Agent 与模型管理的边界)·
> [../well-model-kpi-rules.md](../well-model-kpi-rules.md)

## 0. 两类指标

| 类型 | 用途 | 时效 |
|---|---|---|
| **每日必须更新** | 判断生产经营结果 | 每日 |
| **需持续运行监测** | 及时发现生产异常,不能等到第二天 | 实时 / 分钟级 |

思路:把油井每日运行指标设计成**一个持续运行的监测体系**,而不是每天出一张报表。

## 一、四类指标

### 1. 生产产量(Production KPIs)

| 指标 | 英文 | 频率 | 目的 |
|---|---|---|---|
| 日产油 / 液 / 水 / 气 | Oil / Liquid / Water / Gas Rate | 实时 / 每日 | 判断各相变化 |
| 含水率 | Water Cut | 实时 / 每日 | 含水趋势 |
| 气油比 | GOR | 实时 / 每日 | 气体产出变化 |
| 累计产油量 | Cumulative Oil | 每日 | 统计生产成果 |
| 生产时间 | Producing Hours | 每日 | 有效生产时间 |

最值得持续关注的**变化量**:Oil Rate Change、Water Cut Change、Liquid Rate Change、Production Loss。

### 2. 压力与温度

| 指标 | 英文 | 频率 |
|---|---|---|
| 油管压力 / 套管压力 | THP / CHP | 实时 |
| 井底流压 | BHP | 实时 / 估算 |
| 井口温度 / 井底温度 | WHT / BHT | 实时 / 估算 |
| 分离器压力 / 温度 | Separator Pressure / Temperature | 实时 |

不应只记录数值,还要持续分析:**Pressure Deviation**(偏离正常范围)、**Pressure Decline**(下降速度)、**Temperature Anomaly**、**Pressure Differential**(不同位置压差)。

### 3. 设备运行(Equipment Health,以 ESP 为例)

| 指标 | 英文 | 目的 |
|---|---|---|
| 泵频率 | Pump Frequency | 运行速度 |
| 电机电流 | Motor Current | 电机负载 |
| 电机温度 | Motor Temperature | 过热风险 |
| 泵入口 / 出口压力 | Pump Intake / Discharge Pressure | 供液情况 / 泵压差 |
| 泵振动 | Vibration | 机械异常 |
| 设备运行状态 | Equipment Status | 正常 / 停机 / 故障 |

> **不同举升方式需要不同指标**,不能把 ESP 的监测指标套用到 GL、PCP、Rod Pump(各方式的参数见 [daily-well-production-data.md](daily-well-production-data.md) 第一节「4. 举升设备运行」)。

### 4. 生产效率(Production Efficiency)

把生产与设备运行联系起来。

| 指标 | 英文 | 含义 |
|---|---|---|
| 运行率 | Uptime | 运行时间 / 日历时间 |
| 生产效率 | Production Efficiency | 实际产量 / 参考产量 |
| 产量损失 | Production Loss | 预期产量 − 实际产量 |
| 设备可用率 | Equipment Availability | 设备可用时间 / 统计时间 |
| 单位产量能耗 | Energy per BOE | 能耗 / 油当量产量 |
| 单位液量能耗 | Energy per Liquid | 能耗 / 液量 |

> `[待验证]` "参考产量"取 Potential、模型预测还是历史最好值,口径需与 [oil-rate-kpis.md](oil-rate-kpis.md) 的 Potential / Shut-in 对齐,否则 Production Loss 无法对比。

## 二、三个监测频率层级

| 层级 | 频率 | 内容 |
|---|---|---|
| **L1 实时监测** | 24/7,约 1–60 秒(取决于传感器和控制系统) | 井口压力温度、流量与设备状态、ESP 电流/频率/温度、高优先级报警 |
| **L2 趋势分析** | 5–60 分钟 | 油气水产量趋势、含水率与 GOR 变化、压力变化率、设备运行效率、异常偏差检测 |
| **L3 每日经营分析** | 每日 | 每日产油气水汇总、累计产量、生产损失、设备停机时间、生产效率、每日生产报告 |

并非所有指标都需要秒级监测。

## 三、五个维度(产品设计归纳)

| 维度 | 核心问题 | 代表指标 |
|---|---|---|
| Production | 生产多少? | Oil / Gas / Water Rate |
| Stability | 是否稳定? | Pressure / Temperature Deviation |
| Reliability | 设备是否可靠? | Equipment Health / Failure Rate |
| Efficiency | 是否高效? | Uptime / Energy per BOE |
| Optimization | 还有优化空间吗? | Actual vs Predicted Production |

## 四、Agent 每日自动任务

| Agent | 每日持续任务 | 输出 |
|---|---|---|
| Production Agent | 监测油气水产量变化 | 产量异常报告 |
| Well Surveillance Agent | 监测压力、温度、井状态 | 油井异常预警 |
| Equipment Agent | 监测设备运行参数 | 设备健康状态 |
| Optimization Agent | 对比实际产量与模型预测 | 优化建议 |
| Production Loss Agent | 分析停井和产量损失 | 损失统计 |
| Model Management Agent | 检查模型与生产数据偏差 | 模型校准任务 |

### Production Agent 每日流程(示意)

1. **获取每日生产数据**:读取全部油井(示例 1000 口)的油、气、水产量。
2. **识别异常井**:找出日产油下降超过阈值的井(示例 25 口)。
3. **关联其他数据**:压力、温度、设备状态、停井记录。
4. **分析原因**:归类为设备异常、地层变化、生产限制、数据质量问题。
5. **生成任务**:为需工程师检查的井创建任务,必要时调用 Prosper 模拟。

**输出**:哪些井正常、哪些异常、哪些需人工处理,以及每个问题的原因与证据。

## 五、关键架构区别:从 Dashboard 到 Well State

| | 传统监测系统 | Agent 系统 |
|---|---|---|
| 做法 | 定期采集 → 展示曲线 → 触发报警 | **持续维护每口井的状态(Well State)** |
| 判断 | 单指标是否越限 | 多指标关系;问题是否持续、恶化、已解决 |

例:不能仅因日产油下降 10% 就报警,要结合**液量、含水率、井口压力、泵频率、停井时间**判断是否真有生产问题(如液量不变而含水上升、或当天停井 6 小时,结论完全不同)。

`[观点]` 这样监测系统才从 Dashboard 升级为智能生产运营系统。

## 待核对

- `[待验证]` DFS / WPO 现有采集频率与存储粒度能否支撑 L1 / L2(实时与分钟级)。
- `[待验证]` Well State 应存哪些字段(状态、持续时长、趋势、证据链、处置状态)与现有 WELL STATUS 的关系。
- `[待验证]` 异常阈值按井、按举升方式还是按油田配置;报警去重与升级规则。
- `[待验证]` Production Loss / Production Efficiency 的参考产量口径。
