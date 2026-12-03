# domain-knowledge

石油领域专业知识 — oilfield domain knowledge that isn't specific to any one piece of software: subject-matter grounding for AI assistants working on this codebase.

## Contents

- [wpo-surveillance-concepts.md](wpo-surveillance-concepts.md) — WPO/WPE/WSO
  surveillance & performance concepts.
- [wpo-surveillance-concepts-zh.md](wpo-surveillance-concepts-zh.md) — 中文版：
  WPO/WPE/WSO 监控与性能概念。
- [well-model-management.md](well-model-management.md) — Well Model Management
  dashboard: test validation, model calibration, model KPI/accuracy, test
  priority (Production-Engineering governance, not production monitoring).
- [well-model-kpi-rules.md](well-model-kpi-rules.md) — Well Model KPI rules per
  lift type (natural flow, ESP, gas lift): deviation bands, SD matrix, fallbacks.
  Chinese version: [well-model-kpi-rules-zh.md](well-model-kpi-rules-zh.md).
- [well-test-model-calibration-data-prep.md](well-test-model-calibration-data-prep.md)
  — 试井管理与模型校准的数据准备清单:试井、油藏、PVT、井筒、举升设备、历史生产、IPR/VLP,
  两流程数据要求对比,以及 Data Readiness Check 的产品设计建议。
- [vlp-and-ipr.md](vlp-and-ipr.md) — VLP 与 IPR 曲线计算：工作点原理、
  模型校准中的作用与业务价值。
- [operating-point.md](operating-point.md) — 工作点（Operating Point）：生产潜力判断、
  方案比选与模型校准中的应用。
- [ai-agent-model-driven-optimization.md](ai-agent-model-driven-optimization.md)
  — AI Agent + Model Management + Scheduler:模型驱动优化与实时闭环控制的边界。
- [ai-software-architecture-traditional-vs-agent.md](ai-software-architecture-traditional-vs-agent.md)
  — 传统软件 + Agent 的企业软件体系(WPO 视角):四层结构、Agent-native、业务能力网络。
- [production/](production/README.md) — production-monitoring KPIs by production
  method (SF Oil / ESP / SF Gas / GL).
  Includes [daily-well-production-data.md](production/daily-well-production-data.md) — 每日生产数据与 WPO 数据模型建议。
  And [well-monitoring-indicator-system.md](production/well-monitoring-indicator-system.md) — 持续监测指标体系与 Agent 每日任务。
