# 传统软件 + Agent 的企业软件体系(WPO 视角)

> **性质**:架构方向与产品形态的判断,**不是已实现的设计**。
> **来源**:用户提供的 AI 对话整理稿,出处未核实;原文的 McKinsey 引用标记与示意图链接未核对,未收录。
> 通用版(含更多行业无关论述与不确定性分析)见个人知识库
> `personal-konw/analysis/ai-tech/2026-12-03-传统软件与Agent并存-四层软件体系与Agent-native软件.md`。
>
> 相关文档:
> [ai-agent-model-driven-optimization.md](ai-agent-model-driven-optimization.md)(Agent 能力链路与"建议 ≠ 实时闭环控制"的边界)·
> [production/well-monitoring-indicator-system.md](production/well-monitoring-indicator-system.md)(Agent 每日任务、Well State)·
> [production/daily-well-production-data.md](production/daily-well-production-data.md) ·
> [well-model-management.md](well-model-management.md)

## 结论

1. 传统软件与 Agent **并存而非替代**:传统软件负责**确定性执行**,Agent 负责**理解、判断、协调、动态决策**。
2. Agent 不取代 WPO / Prosper,而是**把工程师原本手动完成的多步操作组织起来**。
3. 会出现 **Agent-native Software**:入口是 API / 工具 / 语义接口,按业务能力而非页面组织。
4. 对 WPO 团队的含义:价值从"开发页面和 CRUD"转向"把油田业务知识、数据、专业模型、执行能力,做成可被 Agent 理解和调用的能力"。

## 一、四层结构(WPO 对应)

| 层 | 职责 | WPO 语境下的对应 |
|---|---|---|
| 4 Agent 智能决策层 | 理解目标、分析、计划、调用工具、协调多 Agent | Production / Engineering / Optimization / Maintenance Agent |
| 3 工作流与编排层 | 任务分配、权限检查、执行顺序、人工审批、异常处理 | Workflow / Model Scheduler / MCP / API |
| 2 传统业务软件层 | 稳定、可验证的业务功能和执行 | WPO、Prosper、SCADA、ERP、MES |
| 1 数据与基础设施层 | 数据库、实时数据、模型、知识库、算力、权限 | DSPDM / PDM、Historian、Model Management |

> 四层不是严格技术分层,实际产品中会交叉。

## 二、同一任务的两种模式:产量下降分析

| 传统模式(工程师逐步操作) | Agent 模式 |
|---|---|
| 打开 WPO、选一口井 | 工程师提出:"分析这口井最近 30 天的生产变化,判断下降原因,给出优化建议" |
| 看 Daily Production | Agent 取最近 30 天生产数据,对比油 / 气 / 水 |
| 看压力、温度、设备数据 | 分析压力与设备运行参数 |
| 打开 Prosper、改参数、运行 | 调用 Prosper,比较不同生产参数下的预测 |
| 对比预测产量 | 生成优化建议,**提交工程师审核** |

与 [ai-agent-model-driven-optimization.md](ai-agent-model-driven-optimization.md) 的关系:这里的 Agent 模式即该文档的"建议 + 调度 + 跟踪"链路,**执行仍由人确认**,不等于实时闭环控制。

## 三、传统软件 vs Agent-native

| 对比 | 传统软件 | Agent-native |
|---|---|---|
| 核心入口 | 页面、菜单、表单 | API、工具、语义接口 |
| 用户 | 人 | Agent 和人 |
| 功能组织 | 按业务模块 | 按业务能力 |
| 操作方式 | 人逐步点击 | Agent 动态调用 |
| 工作流程 | 预先定义 | 可动态编排 |
| 数据表达 | 面向页面展示 | 面向机器理解 |
| 权限管理 | 用户角色 | 用户、Agent、工具多层权限 |

## 四、对 WPO 开发的五个变化

| 从 | 到 | WPO 上的例子 |
|---|---|---|
| 页面开发 | 业务能力开发 | "取某井某时段生产数据""运行某井模型"作为可调用能力 |
| 功能模块 | 任务系统 | 完成"产量下降诊断"整项任务,而不只是提供图表 |
| API 设计 | 语义化能力设计 | 接口说明含业务含义、前置条件(如井须有已校准模型)、结果语义 |
| 软件测试 | 系统行为治理 | 验证 Agent 的决策、权限、执行路径、异常恢复 |
| 单系统架构 | 跨系统协作 | WPO / Prosper / SCADA / ERP 能力被多 Agent 组合调用 |

## 五、油田业务能力网络

```
Production Business Objective:提高产量 · 降低成本 · 保持设备可靠
 ├─ Production Agent   生产分析、产量预测
 ├─ Maintenance Agent  故障预测、维护计划
 ├─ Engineering Agent  工程分析、模型校准
 └─ Optimization Agent 生产参数优化
        ↓ 调用
传统业务系统(执行能力):WPO / Prosper / SCADA / ERP / 数据平台
人类:负责目标、边界、关键决策
```

## 待核对

- `[待验证]` 现有 DSPDM / WPO 接口(含 MCP)离"按业务能力组织、带前置条件与结果语义"还差什么。
- `[待验证]` 用户 / Agent / 工具多层权限在现有权限体系中如何表达。
- `[待验证]` 责任主体:Agent 给出的建议被采纳后,审核与审计记录放在哪里。
