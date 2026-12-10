# PLAN-20261201:Agent Workflow 一键 Run 实施方案(v1)

- 对应需求:[REQ-20261201-agent-workflow-run-button.md](REQ-20261201-agent-workflow-run-button.md)
- 状态:Draft(方案草稿,待评审)
- 工作流代码:`C:\Users\h224847\AI-PROJECTS\3-AI-agents\agent-workflow-2`(Angular 19,Relay)
- 依据:`check-bulk-import` / `check-wpo` 的 `system_prompt.md`,以及 Relay 的 `workflow-live.service.ts`、`workflow.models.ts`、`app.config.ts`、`server/mock-sse.mjs`

## 1. 总体思路

- **后端用确定性代码实现检查。** 检查规则已写死(HTTP 200、8 字符版本号、`exposedModule` 严格比对),不用 LLM 去跑。
- **启动方式改为"POST 创建 run + SSE 订阅"。** 刷新页面、重连都只订阅已有 run,不会重复执行检测。
- **前端只新增三样:** 新的启动方式、`report` 事件、报告面板。画布、日志、Run 按钮复用现有的。

```mermaid
sequenceDiagram
    participant UI as Relay (Angular)
    participant BE as check-runner (Node)
    participant DFS as DFS 站点
    UI->>BE: POST /runs
    alt 缺少 WPO_TOKEN
        BE-->>UI: 400 {error}
    else
        BE-->>UI: 202 {runId}
        UI->>BE: GET /runs/{id}/events (SSE)
        BE-->>UI: snapshot (check 专用拓扑)
        par check-bulk-import
            BE->>DFS: version / remoteEntry / reg_app / route-configs
        and check-wpo
            BE->>DFS: version / remoteEntry / reg_app / route-configs
        end
        BE-->>UI: update × N (逐步日志和状态)
        BE-->>UI: report (Markdown)
        BE-->>UI: complete
    end
```

## 2. 后端(新增 `server/check-runner/`,Node 零依赖)

```
server/check-runner/
├── index.mjs          # HTTP 路由、CORS、SSE
├── run-store.mjs      # 内存保存 run:事件缓冲、状态,保留最近 20 次
├── checks/
│   ├── steps.mjs      # 通用步骤:version / remoteEntry / reg_app / route-configs
│   ├── bulk-import.mjs   # 配置:dfs_pdm、BulkImportModule、childMfeList 规则
│   └── wpo.mjs           # 配置:dfs_wpo、WsoModule、6 个 router 规则
├── report.mjs         # 生成 Markdown 报告和 verdict
└── redact.mjs         # 所有输出统一脱敏 token
```

### API

| 接口 | 行为 |
| --- | --- |
| `POST /runs` | 先检查 `WPO_TOKEN`,没有则 400 和明确错误(F7)。成功 202 + `{runId}`。已有 run 在跑时 409 + 现有 `runId` |
| `GET /runs/{id}/events` | SSE。先回放已缓冲事件,再推送新事件。重连只订阅已有 run(F1) |
| `GET /runs/{id}/report.md` | 下载报告 |

配置(环境变量):`DFS_BASE`、`WPO_TOKEN`、`PORT`、`ALLOWED_ORIGIN`。后端启动时缺少 `WPO_TOKEN` 只打 warning,不退出,让页面能显示明确错误。

### 检查实现

两个 check 共用同一套步骤函数,差异放在配置里;新增 check 只需新增一个配置文件。

| 步骤 | 规则(来自现有 prompt) |
| --- | --- |
| 1a version.txt | 200,trim 后恰好 8 个字符 |
| 1b remoteEntry.js | 200,非空,不是 HTML。1a 或 1b 失败则后续标 ⏸ 并停止 |
| B reg_app.json | 合法 JSON,`appId`/`entryName` 正确。bulk-import:`childMfeList` 含 `dfs_pdm`。wpo:`routeMapList` 含 `wpo/wpoService`,另外 5 个 router 缺失只警告 |
| A route-configs | 带 Bearer token 的 POST。`modules` 非空,且存在 `exposedModule` 严格等于 `BulkImportModule` / `WsoModule` 的模块 |

- **只读(F8):** bulk-import 的 `modules` 为空时,报告只写"建议走 check-bulk-import Agent 的修复流程",不做任何写操作。
- **超时:** 每个请求 15 秒,超时算异常。
- **并行:** 两个 check 用 `Promise.allSettled`,一个出错不影响另一个(F2)。

## 3. 事件与状态映射

**拓扑(snapshot):** `orchestrator`、`check-bulk-import`、`check-wpo`、`synthesizer` 四个节点,orchestrator → 两个 check → synthesizer 三类连线;不下发 `revise` 反馈边。

| 情况 | Agent 状态 | 说明 |
| --- | --- | --- |
| 全部通过 | `done` | |
| 检查不通过 | `error` | 日志写明失败项 |
| 异常(token 过期 401、网络、超时) | `blocked` | 日志写明原因,报告该项标 ⏸ 并注明异常 |

- 每个检查步骤发一条 `update`:状态保持 `running`,`message` 写明 HTTP 状态和关键字段(F4)。
- 总 verdict:两个都通过 `pass`;都不通过 `fail`;一过一不过 `partial`。
- `report` 事件在 `complete` 之前发出。报告沿用需求 6.4 的 5 段结构,带时间戳(F6)。

## 4. 前端改动(Relay)

| 文件 | 改动 |
| --- | --- |
| `src/app/models/workflow.models.ts` | `WorkflowEvent` 增加 `{type:'report', title, verdict, markdown, generatedAt}` |
| `src/app/services/workflow-source.ts` | 增加 `report` signal,`reset()` 时清空 |
| `src/app/services/workflow-live.service.ts` | `start()` 先 POST 创建 run,拿到 `runId` 后再 `new EventSource`。POST 失败时在日志显示后端错误,不进入 running。`handle` 增加 `report` 分支 |
| `src/app/app.config.ts` | 新增参数 `?api=http://localhost:8787`(POST + SSE)。原 `?stream=` 保留,模拟器和 mock 不受影响 |
| 新组件 `report-panel` | 显示 verdict 徽章和 Markdown(先用 `<pre>`),带"复制 Markdown""下载 .md"。再次 Run 清空当前报告,旧报告由后端按时间戳保留 |
| `app.component.html` | 加入报告面板 |

**Pause:** `?api=` 模式下隐藏 Pause 按钮(检测只读且很快,暂停会丢事件,容易误导)。

## 5. 安全

- token 只存在后端环境变量,只用于 route-configs 的 `Authorization` 头。
- `redact.mjs` 包住所有 `send()`、日志和报告输出,命中 token 即替换。
- 日志只记录 URL、状态码、关键字段,不记录请求头。
- CORS 限定 `ALLOWED_ORIGIN`(默认 `http://localhost:4200`),不用 `*`。

## 6. 对需求"待确认"的建议

| # | 建议 |
| --- | --- |
| 1 | 确定性代码,不调用 Harmony Agent。`system_prompt.md` 作为规则的权威描述,规则变更时两边同步 |
| 2 | 复用 `agent-workflow-2/server/`,放 `check-runner/` 子目录,与 mock 并存 |
| 3 | `?api=` 模式隐藏 Pause |
| 4 | 界面展示 + 落盘。报告保存为 `reports/check-YYYYMMDD-HHmmss.md`;是否写入 `daily-log/` 以后再定 |
| 5 | 本期用环境变量固定 `DFS_BASE`(tiger),不做环境选择,配置结构留扩展位 |
| 6 | 本期拓扑固定两个 check,代码按配置驱动 |

## 7. 实施步骤

1. 后端骨架:`POST /runs`、SSE、`run-store`、脱敏。
2. 通用步骤和两个 check 配置,用 mock 的 DFS 响应做单测。
3. 报告生成和 `report` 事件。
4. 前端:模型扩展、`start()` 改造、报告面板。
5. 联调 tiger 环境,按需求第 10 节验收清单逐条验证(刷新不重跑、缺 token 报错、token 不泄露等)。

## 8. 待拍板

- **token 过期处理:** 默认只提示 `blocked`,不自动刷新。tiger `WPO_TOKEN` 有效期需确认。
- **partial 语义:** 一过一不过时 verdict 用 `partial`,默认合适,待确认。
