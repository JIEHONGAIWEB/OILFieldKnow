# REQ-20261201:Agent Workflow 一键 Run(自动执行 check Agent 并生成报告)

- 状态:已实现,待验收(方案见 [PLAN](PLAN-20261201-agent-workflow-run-button.md),实现见 [IMPL](个人项目-实现-agents-界面化调用-IMPL-20261201-agent-workflow-run-button.md))
- 日期:2026-12-01
- 范围:Relay 工作流控制台(`agent-workflow-2`)+ 一个新的真实后端;接入的 Agent:[check-bulk-import](check-bulk-import/)、[check-wpo](check-wpo/)
- 工作流代码:`C:\Users\h224847\AI-PROJECTS\3-AI-agents\agent-workflow-2`(Angular 19,以下称 Relay)

## 1. 背景

- `check-bulk-import` 与 `check-wpo` 是两个独立的 Harmony Agent:每次要手动加载、设置 `WPO_TOKEN`、对话触发,再人工读输出。两者步骤固定、输出格式固定(两个分类 + 总判定),适合做成可重复的 workflow。
- Relay 已经有现成的**工作流可视化控制台**,**已经有 Run / Pause / Reset 按钮**。目前 Run 只驱动一段内置模拟脚本(Orchestrator / Research / Code / Test / Review / Synthesizer)。
- Relay 已定义好**接入真实后端的约定**:`?stream=<sse-url>` 时改用 `WorkflowLiveService`,通过 SSE 接收 JSON 事件(`snapshot` / `update` / `complete`)。仓库里的 `server/mock-sse.mjs` 只是回放固定序列的参考后端。

所以本需求的核心**不是新做按钮和画布**,而是:**把按钮点击接到两个真实的 check Agent 上,并补上"生成报告"这一环**。

## 2. 目标

点击 Relay 的 **Run** → 后端自动执行 `check-bulk-import` 和 `check-wpo` → 画布实时显示每个 Agent 的状态 → 结束后自动生成一份汇总报告。用户不需要手动对话触发。

## 3. 用户故事

- 作为发布/运维人员,我点一次 Run,就能在画布上看到两个 Agent 的执行进度,并拿到可用/不可用的结论。
- 作为发布/运维人员,失败时我能在日志里看到失败在哪一步(第一步资源、reg_app.json、route-configs)。
- 作为团队成员,我希望得到一份可复制、可存档的 Markdown 报告,直接贴进日报或群消息。

## 4. 现状与差距

| 能力 | Relay 现状 | 差距 |
|---|---|---|
| Run / Pause / Reset 按钮 | ✅ 已有(`app.component.html`) | 无需新做 |
| 状态展示(idle / thinking / running / done / error / blocked) | ✅ 已有 | 需约定 check 结果如何映射到状态(见第 6 节) |
| 事件日志 | ✅ 已有 | 可直接展示每个检查步骤 |
| 真实后端接入 | ⚠️ 有 SSE 约定,但只有 mock 后端 | **需新建真实后端**,实际执行两个 check |
| 拓扑(画布节点/连线) | ⚠️ 默认是 6 个通用 Agent | 后端用 `snapshot` 事件下发 check 专用拓扑(见第 6 节) |
| 汇总报告 | ❌ 没有 | **需新增**:事件协议、UI 展示区、复制/下载 |
| 鉴权(`WPO_TOKEN`) | ❌ 没有 | 由后端持有,前端不接触 |
| Pause | ⚠️ 仅停止监听,后端继续跑 | 真实检测是只读且很快,可保留此语义或取消 Pause,见第 9 节 |

## 5. 功能需求

| # | 需求 | 说明 |
|---|---|---|
| F1 | Run 触发真实执行 | 点击 Run → 前端调用后端启动一次 run → 后端执行两个 check。**不能"建立 SSE 连接就自动开跑"**(见第 8 节风险) |
| F2 | 并行执行 | 两个 check 没有依赖,默认并行;一个失败不影响另一个 |
| F3 | 状态映射 | 通过 → `done`;检查不通过 → `error`;异常(无 token、网络/超时)→ `blocked` 或 `error` 并在日志写明原因 |
| F4 | 步骤级日志 | 每个检查步骤写一条日志:version.txt、remoteEntry.js、reg_app.json、route-configs;带 HTTP 状态和关键字段 |
| F5 | 汇总报告 | 结束时后端发出报告事件;UI 展示报告,可复制 Markdown |
| F6 | 重复运行 | Run again 生成新的 run 和新报告,不覆盖旧报告(带时间戳) |
| F7 | 鉴权前置检查 | 后端启动或 Run 时发现没有 `WPO_TOKEN`,立即返回明确错误,不要跑到一半才失败 |
| F8 | 只读默认 | 一键流程只做检测;不执行 `check-bulk-import` 的"创建模块"修复(见第 8 节) |

## 6. 设计方案(建议)

### 6.1 拓扑(通过 `snapshot` 事件下发)

```
Orchestrator ──► check-bulk-import ──┐
              └► check-wpo ──────────┴──► Synthesizer(生成报告)
```

- 节点沿用 Relay 的 `AgentSpec`(`id / name / role / x / y`)。
- Orchestrator:校验 token 与环境配置,并发启动两个 check。
- Synthesizer:汇总两个 check 的结论,生成报告。
- 没有"审查驳回"反馈环,可不下发 `revise` 边。

### 6.2 事件协议扩展

现有 `WorkflowEvent` = `snapshot | update | complete`。建议新增一类事件承载报告:

```ts
| { type: 'report'; title: string; verdict: 'pass' | 'fail' | 'partial'; markdown: string; generatedAt: string }
```

- 前端 `WorkflowSource` 增加 `report` signal,新增"报告"面板(或弹窗),带"复制 Markdown"按钮。
- `complete` 仍表示 run 结束;`report` 在 `complete` 之前发出。
- 备选:`complete` 事件直接携带报告。

### 6.3 后端

- 新建一个真实后端(与 `server/mock-sse.mjs` 同样用 Node,保持依赖少),替换 `runWorkflow`。
- 按 `check-bulk-import` / `check-wpo` 的 system_prompt 里的步骤,**用确定性代码直接实现检查**(HTTP 请求 + 判定),而不是每次让 LLM 去跑:检查标准已经写死(HTTP 200、8 字符版本号、exposedModule 严格比对等),代码实现更快、更稳、可重复。
- 后端持有 `WPO_TOKEN`(环境变量),只在 route-configs 请求里使用;日志、事件、报告中不得出现。
- 启动方式:新增 `POST /runs`(或类似)创建一次 run,返回 `runId`;`GET /runs/{runId}/events` 以 SSE 推送事件。前端 Run 按钮先 POST 再订阅。
- Agent 定义文件(`agent.json` / `system_prompt.md`)继续作为**检查规则的权威描述**,后端实现与之保持一致;规则变更时两边同步。

### 6.4 报告格式

沿用 Agent 现有的固定格式:

1. 总览:运行时间、环境、各 check 的总判定(✅ / ❌ / ⏸)。
2. check-bulk-import:一、bulk-import 本身(version.txt、remoteEntry.js、reg_app.json);二、wim-bulk-import 链接情况(modules、`BulkImportModule`)。
3. check-wpo:一、部署与注册信息(含 6 个 router);二、链接情况(modules、`WsoModule`)。
4. 失败项与建议。
5. 提示项(不影响判定)。

通过时的示例见 [check-wpo 结果参考](check-wpo/system_prompt.md)。

## 7. 范围

**包含**:真实后端、check 的确定性实现、`report` 事件与前端报告面板、Run 触发改造。
**不包含(本期)**:定时/周期触发;新增其他 check;菜单创建与挂载;自动修复。

## 8. 约束与风险

| 风险 | 说明 / 建议 |
|---|---|
| SSE 连接即触发 | 现有 mock 在**每次连接**时回放整个 run。真实后端若沿用,刷新页面、网络抖动重连都会重复执行检测。建议改为"POST 创建 run + SSE 订阅",重连只订阅已有 run |
| 重连行为 | `WorkflowLiveService` 在第一次 `onerror` 就放弃并提示用户重新 Run,这与上一条配合是合理的,需保留 |
| 写操作 | `check-bulk-import` 原有"modules 为空时创建模块"修复流程需要用户确认。一键 Run **只读**;若要保留修复,必须作为单独、需确认的操作,不并入 Run |
| 令牌安全 | 令牌只在后端;不写入事件、日志、报告、仓库;过期时给出明确提示(`agents/env.txt` 已加入 `.gitignore`) |
| CORS | mock 用 `Access-Control-Allow-Origin: *`,仅限开发;真实后端要限定来源 |
| 环境差异 | `entryId` 等值随环境不同;`check-wpo` 目前只在 tiger 环境验证过 |
| 规则漂移 | 代码实现与 `system_prompt.md` 的规则可能不一致,需约定以谁为准并同步更新 |

## 9. 待确认

1. **Agent 怎么执行**:后端是用确定性代码直接实现检查(建议),还是仍需调用 Harmony 上的 Agent(`/anthropic` 模型 + 沙箱)?后者能复用提示词,但更慢、结果不稳定。
2. 后端放哪里、谁部署?是否复用 `agent-workflow-2/server/`?
3. **Pause 按钮**:检测是只读且很快,是否保留 Pause,还是对 check 流程隐藏?
4. 报告是只在界面展示,还是同时落盘(例如存成 Markdown 文件,或写入知识库 `daily-log/`)?
5. Run 前是否需要选择环境(tiger / 其他)?
6. 拓扑是固定的两个 check,还是要做成可配置的 Agent 列表,便于加新 check?

## 10. 验收标准(草稿)

- [ ] 点击 Run 后,后端实际执行 `check-bulk-import` 和 `check-wpo`,不再播放模拟脚本。
- [ ] 画布显示 check 专用拓扑;两个 Agent 并行,状态随检查进度变化,结果与检测结论一致(通过 `done` / 不通过 `error`)。
- [ ] 事件日志逐步显示 version.txt、remoteEntry.js、reg_app.json、route-configs 的结果。
- [ ] 一个 check 失败(或抛异常)不影响另一个,且报告如实标明。
- [ ] 结束后自动出现报告,格式与现有 Agent 输出一致,可复制 Markdown。
- [ ] 刷新页面或 SSE 重连**不会**重新触发检测。
- [ ] 缺少 `WPO_TOKEN` 时,Run 立即给出明确错误。
- [ ] 全流程只读,不创建/修改任何模块或菜单。
- [ ] 事件、日志、报告中不包含 token。
- [ ] 再次 Run 生成新的、带时间戳的报告。

## 11. 关联

- 工作流代码:`agent-workflow-2`(`src/app/services/workflow-live.service.ts`、`src/app/models/workflow.models.ts`、`server/mock-sse.mjs`)
- [check-bulk-import](check-bulk-import/agent.json) / [system_prompt.md](check-bulk-import/system_prompt.md)
- [check-wpo](check-wpo/agent.json) / [system_prompt.md](check-wpo/system_prompt.md)
- [agents/README.md](agents/README.md) 中的 Harmony Agent 章节
- 需求索引:[feature-history/requirements-index.md](../../feature-history/requirements-index.md)
