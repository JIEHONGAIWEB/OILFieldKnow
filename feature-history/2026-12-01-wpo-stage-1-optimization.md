# WPO 阶段一优化汇报:日期跳转、Local/Dev 跳转、asset-surv 路由映射(2026-12-01)

- Shipped: 2026-12-01
- Owner: Jiehong-WANG_hal
- Related ADRs: —
- 关联提交: `ee8f9d0`、`1b550f2`、`a362cb7`
- 源文档: `wpo-app/docs/implementation/stage-1-optimization-report-2026-12-01.md`(`EEE-WPO` 仓库)

> 范围:跨页面日期一致性、环境跳转稳定性、后端路由映射补齐。三项均已完成。

| # | 优化事项 | 处理状态 |
|---|---|---|
| 1 | 日期跳转与数据刷新 | 完毕 |
| 2 | Local / Dev 跳转适配 | 完毕 |
| 3 | 后端路由配置抽象 | 完毕 |

## What shipped

### 1. 日期跳转与数据刷新

**目标**:跳转时传递日期参数;目标页面以传入日期作为查询条件;传入日期无效时,后续切到有效日期能正确刷新,避免数据混乱。

**关键实现**(均在 `wpo-app/libs/wso/src/lib/features/well-analysis/`):

| 位置 | 内容 |
|---|---|
| `model/analysis-navigation-date.ts` | 跳转日期读写入口:`overviewDateNavigationState` / `readOverviewNavigationDate` |
| `well-analysis.component.ts` | `resolveSelectedDate` 基于 `min/max/unAvailableDates` 校验并回退到可用日期;`normalizeDate` 统一到"天"粒度,保证后续请求日期一致 |
| `servies/well-analysis.service.ts` | `getAvailableDate` 对返回日期做标准化 |

**效果**:
- 传入有效日期:页面按该日期查询并刷新。
- 传入无效日期:不污染查询上下文,回退到有效日期链路。
- 用户之后改选有效日期:查询条件与页面展示保持一致。

### 2. Local / Dev 跳转适配

**目标**:Local 模式到 Dev 的跳转可用;跳转逻辑不硬依赖单一系统路径;生产与非生产行为可区分。

**关键实现**:`wpo-app/libs/shared/src/lib/services/dfs-util.service.ts` 的 `getModuleRoute()`:
- 按 `environment.production` 分支处理 Local / Prod。
- 对 `(localhost)` 节点做环境化处理与递归控制。
- 兼容现有 `QuickNavigation` 及各业务页面对 `getModuleRoute` 的调用,调用方无需改造。

**提交**:
- `ee8f9d0` `fix(shared): refine local/prod module route resolution`
- `1b550f2` `fix(shared): refine local/prod route traversal logic`

### 3. 后端路由配置抽象(reg_app 映射补齐)

**目标**:把 asset-surv 请求在路由配置层显式映射,避免隐式依赖。

**关键实现**:`wpo-app/src/reg_app.json` 新增映射:
- `router`: `asset-surveillance/services`
- `services`: `services/assetsurv-service`

**提交**:`a362cb7` `chore(config): add asset-surveillance router mapping`

## Why

- 跨页面跳转时日期不一致或无效,会让查询上下文混乱,需要"有效日期优先、无效日期可恢复"的稳定行为。
- Local 与 Dev/Prod 的模块路由解析不同,硬编码单一路径会导致跳转失败。
- asset-surv 请求原先隐式依赖路由,显式写入 `reg_app.json` 更可控、可追踪。

## 验证

- `dfs-util.service.ts` 改动通过 ESLint 单文件校验。
- `reg_app.json` 已做 JSON 语法校验。
- 提交经 lint-staged(eslint / prettier)通过。
- 原文未提到端到端或单元测试结果。

## 同步说明(给同事)

> 面向:WPO 前端 / 测试同事。三项均已完成,可以按下面的影响范围和自测点确认。

| 事项 | 影响范围 | 你需要注意 / 可以自测 |
|---|---|---|
| 日期跳转与数据刷新 | Well Analysis(WSO)页面按跳转日期查询 | 从 Overview 带日期跳转:有效日期应按该日期查询;无效日期应回退到可用日期,再改选有效日期后页面数据应与所选日期一致 |
| Local / Dev 跳转适配 | `DfsUtilService.getModuleRoute()`,即 `QuickNavigation` 及各页面的模块跳转 | 调用方无需改动;Local 模式跳转到 Dev 应可用,生产与非生产行为按 `environment.production` 区分 |
| 后端路由配置抽象 | `src/reg_app.json` 的 `routeMapList` | 新增 `asset-surveillance/services` → `services/assetsurv-service`;部署后 asset-surv 请求走显式映射 |

- **关联提交**:`ee8f9d0`、`1b550f2`(跳转路由),`a362cb7`(reg_app 映射)。
- **已完成的验证**:`dfs-util.service.ts` 通过 ESLint;`reg_app.json` 通过 JSON 语法校验;提交经 lint-staged 通过。
- **未包含**:原汇报未提到端到端或单元测试结果,上面的"自测"是建议的验证点,不是已完成的测试。
- **部署确认**:`reg_app.json` 的新映射需随新版本部署后才生效。可用 `check-wpo`(见 [agents/harmony/check-wpo](../agents/harmony/check-wpo/))检查部署包里 `routeMapList` 是否含 `asset-surveillance/services`。

## What changed since

- 2026-12-01:初版收录;补充面向同事的同步说明。
