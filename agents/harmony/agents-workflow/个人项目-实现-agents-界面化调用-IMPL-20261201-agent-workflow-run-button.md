# IMPL-20261201:Agent Workflow 一键 Run 实现说明

- 对应需求:[REQ-20261201-agent-workflow-run-button.md](REQ-20261201-agent-workflow-run-button.md)
- 对应方案:[PLAN-20261201-agent-workflow-run-button.md](PLAN-20261201-agent-workflow-run-button.md)
- 状态:已实现(未在真实 tiger 环境完整验证,见第 9 节)
- 代码位置:`C:\Users\h224847\AI-PROJECTS\3-AI-agents\agent-workflow-2`(Angular 19 前端 Relay + Node 后端 `server/check-runner/`)

## 1. 做了什么

点击 Relay 的 **Run**,后端并行执行 `check-bulk-import` 和 `check-wpo` 两个只读检查,画布实时显示每个 Agent 的状态和每一步,结束后自动生成 Markdown 报告(可复制、可下载、自动落盘)。

- 检查用**确定性代码**实现,不调用 LLM / Harmony Agent。规则以两个 Agent 的 `system_prompt.md` 为准。
- 启动方式是"POST 创建 run + SSE 订阅",刷新页面和重连不会重复执行检测。
- 全程只读:只有 GET,以及 `route-configs` 这一个查询性质的 POST。

## 2. 运行方式

```bash
# 终端 1:后端(token 来自 WPO_TOKEN 环境变量,或项目根目录的 env.txt)
npm run check-runner            # 默认 http://localhost:8787

# 终端 2:前端
npm start                       # 打开 http://localhost:4200/?api=http://localhost:8787

# 后端测试
npm run test:server
```

### 前端访问方式

先启动后端,再启动前端,然后在浏览器打开:

```
http://localhost:4200/?api=http://localhost:8787
```

- `?api=` 后面是后端地址。后端改了端口(`PORT`)时,这里要同步修改,例如 `?api=http://localhost:9000`。
- **必须带 `?api=`。** 不带参数打开 `http://localhost:4200/` 看到的是内置模拟器的 6 个通用 Agent,不是 check 流程。
- 后端的 `ALLOWED_ORIGIN` 默认只允许 `http://localhost:4200`。前端换了地址或端口时,后端要设置对应的 `ALLOWED_ORIGIN`,否则浏览器会因跨域拦截请求。
- 顶栏有 **Checks** 复选框(bulk-import、wpo),默认都勾选。
  - 取消勾选的 check 不会执行:画布上不显示它,也不会向 DFS 发请求。
  - 报告总览里会注明"未选择(未检查)"。
  - 一个都不勾时 Run 按钮不可点。
  - run 进行中复选框被锁定。
  - 只勾一个时,总判定只按这一个计算(通过即"全部可用")。
- 页面打开后点 **Run** 开始检测。后端不可达、token 缺失或过期时,事件日志里会直接显示原因。

前端三种模式由网址参数决定:

| 网址 | 数据来源 | Pause |
| --- | --- | --- |
| 无参数 | 内置模拟器(6 个通用 Agent) | 有 |
| `?stream=<sse>` | 每次连接都回放整个 run 的 SSE(如 `mock-sse.mjs`) | 有 |
| `?api=<后端地址>` | 真实 check 后端 | 隐藏 |

### 后端环境变量

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `WPO_TOKEN` | — | DFS token。设置后优先于 `env.txt` |
| `TOKEN_FILE` | 项目根目录 `env.txt` | token 文件路径 |
| `DFS_BASE` | tiger 站点地址 | DFS 站点根地址 |
| `ENV_NAME` | `tiger` | 报告里显示的环境名 |
| `PORT` | `8787` | 与 `mock-sse.mjs` 默认端口相同,不要同时用 |
| `ALLOWED_ORIGIN` | `http://localhost:4200` | CORS 允许的来源 |
| `REPORTS_DIR` | `reports/` | 报告落盘目录(已加入 `.gitignore`) |
| `STEP_DELAY_MS` | `400` | 每一步前的停顿,仅为让界面看得出进度;设 0 关闭 |

## 3. 总体流程

```mermaid
sequenceDiagram
    participant UI as Relay (Angular)
    participant BE as check-runner (Node)
    participant DFS as DFS 站点
    UI->>BE: POST /runs
    alt token 缺失或已过期
        BE-->>UI: 400 {error}
    else 已有 run 在跑
        BE-->>UI: 409 {runId}(前端加入该 run)
    else
        BE-->>UI: 202 {runId}
    end
    UI->>BE: GET /runs/{id}/events (SSE)
    BE-->>UI: snapshot → update × N → report → complete
    par check-bulk-import
        BE->>DFS: version / remoteEntry / reg_app / route-configs
    and check-wpo
        BE->>DFS: version / remoteEntry / reg_app / route-configs
    end
```

## 4. 后端

### 4.1 文件

```
server/check-runner/
├── index.mjs            # HTTP 路由、CORS、SSE、启动时 token 检查
├── token-source.mjs     # token 读取:env > 文件;JWT 过期检查
├── runs.mjs             # run 注册表(事件缓冲/回放)+ executeRun(编排与拓扑)
├── report.mjs           # Markdown 报告与总判定
├── redact.mjs           # 所有输出统一脱敏 token
├── checks/
│   ├── registry.mjs     # check 列表 + selectChecks(按 id 选择、校验)
│   ├── steps.mjs        # 通用检查步骤(两个 check 共用)
│   ├── bulk-import.mjs  # bulk-import 的配置
│   └── wpo.mjs          # wpo-app 的配置
└── test/check-runner.test.mjs   # 18 个测试(node:test,假 DFS,无网络)
```

两个 check 的差异全部放在 `checks/*.mjs` 的配置里,新增 check 只需新增一个配置文件并加入 `index.mjs` 的 `CHECKS`。

### 4.2 HTTP 接口

| 接口 | 行为 |
| --- | --- |
| `POST /runs` | 请求体可选 `{"checks":["check-wpo"]}`,不传则执行全部。token 不可用、选择为空或含未知 id、请求体不是 JSON → 400 和原因;已有 run 在跑 → 409 + 现有 `runId`;否则 202 + `{runId}` 并开始执行 |
| `GET /runs/{id}/events` | SSE。先回放已缓冲事件,再推送新事件;run 结束后关闭连接。支持 `Last-Event-ID` 续传 |
| `GET /runs/{id}/report.md` | 下载报告;未生成时 404 |

run 保存在内存中,最多保留最近 20 个。重启后端后旧 run 不可再订阅,但落盘的报告文件仍在。

### 4.3 检查规则(与两个 Agent 的 prompt 一致)

| 步骤 | 规则 |
| --- | --- |
| version.txt | HTTP 200,不是 HTML,trim 后恰好 8 个字符 |
| remoteEntry.js | HTTP 200,非空,不是 HTML |
| reg_app.json | HTTP 200 且是合法 JSON;`appId`、`entryName` 正确;`entryPath` 只报告 |
| childMfeList | bulk-import:必须含 `appId=dfs_pdm`;wpo:只报告(空数组正常) |
| routeMapList | wpo:`wpo/wpoService` 缺失 → 不通过;另外 5 个 router 缺失只警告。bulk-import:只报告 |
| route-configs | 带 Bearer 的 POST。`modules` 非空,且有 `exposedModule` 严格等于 `BulkImportModule` / `WsoModule`(区分大小写,`./` 前缀不算) |

- version.txt 或 remoteEntry.js 失败 → reg_app.json 和 route-configs 标为"跳过",并且**不发请求**。
- 单个请求超时 15 秒。
- bulk-import 的 `modules` 为空时**不会创建模块**,报告里只给出提示:请使用 check-bulk-import Agent 的修复流程。

### 4.4 状态映射

| 情况 | 项状态 | Agent 状态 |
| --- | --- | --- |
| 全部通过 | ok | `done` |
| 不满足规则 | fail | `error` |
| 无法检查(网络错误、超时、401/403、缺 token) | blocked | `blocked` |
| 前置步骤失败而未执行 | skip | — |
| 缺失但不影响判定(可选 router) | warn | — |

- 单个 check 判定:有 fail → fail;否则有 blocked → blocked;否则 pass。
- 总判定:全部 pass → `pass`;全部不通过 → `fail`;一过一不过 → `partial`。blocked 算"未通过"。
- 单个 check 抛出未预期异常时,该 check 记为 blocked 并写入报告,不影响另一个。

### 4.5 事件协议

SSE 每条消息一个 JSON,按顺序:

1. `snapshot`:检查专用拓扑(4 个节点、4 条边)。
2. `update`:状态变化与日志。每个 check 先发 `开始检查 …`;每一步先发 `正在检查 <步骤>…`,结果出来后再发一行带 HTTP 状态和关键字段的结果。
3. `report`:`{title, verdict, markdown, generatedAt}`,在 `complete` 之前。
4. `complete`:run 结束。

拓扑(全选时;只选一个 check 时只含该 check):

```
orchestrator ──► check-bulk-import ──┐
             └─► check-wpo ──────────┴──► synthesizer
```

### 4.6 报告

固定结构:1 总览(环境、时间、总判定、各 check 判定)→ 每个 check 两个分类(部署与注册信息 / 链接情况,逐项 ✅❌⏸⚠️ℹ️,并列出 modules 表)→ 失败项与建议 → 提示项。报告同时保存到 `reports/check-YYYYMMDD-HHmmss.md`,每次 Run 生成新的带时间戳报告。

### 4.7 Token

- 来源优先级:环境变量 `WPO_TOKEN` > `env.txt`(或 `TOKEN_FILE`)。
- `env.txt` 支持 `Bearer <jwt>`、`Authorization: Bearer <jwt>`、`WPO_TOKEN=<jwt>`、裸 token;取第一条非空、非 `#` 的行。模板见 `env.example.txt`。
- 每次 `POST /runs` 重新读取文件,换 token 不用重启。
- 若是 JWT,读取 `exp`:已过期则 `POST /runs` 直接返回 400,并给出过期时间。这只检查过期时间,不验证签名。
- token 只用于 `route-configs` 的 `Authorization` 头。所有 SSE 事件、日志和报告都经过 `redact`,命中 token 或 `Bearer …` 即替换为 `[REDACTED]`。
- `env.txt` 已加入 `.gitignore`。

## 5. 前端改动

| 文件 | 改动 |
| --- | --- |
| `models/workflow.models.ts` | `WorkflowEvent` 增加 `report`;新增 `WorkflowReport` |
| `services/workflow-source.ts` | 增加 `report` signal、`pausable` 标志、`useTopology()`;导出 `CHECK_AGENTS` / `CHECK_EDGES`(run 开始前显示的 check 拓扑) |
| `services/workflow-live.service.ts` | 配置改为 `{mode:'stream'|'api'}`。api 模式下 `start()` 先 POST `/runs`,再订阅事件;409 时加入已有 run;Pause/Reset 会取消还在等待 POST 的启动 |
| `app.config.ts` | 新增 `?api=` 参数 |
| `components/report-panel/` | 新组件:报告弹窗,含总判定标签、复制 Markdown、下载 .md |
| `app.component.*` | 报告到达时自动弹出;关闭后顶栏出现 Report 按钮;`?api=` 模式隐藏 Pause;顶栏增加 Checks 复选框(勾选变化时预览对应拓扑,Run 时随 POST 带上 `checks`) |

前端断线后不会自动重连(沿用原设计),需要重新点 Run;后端已支持 `Last-Event-ID`,前端暂未使用。

## 6. 需求对照

| 需求 | 实现 |
| --- | --- |
| F1 Run 触发真实执行 | ✅ POST 创建 run;连接 SSE 不会触发执行 |
| F2 并行,互不影响 | ✅ `Promise.all` + 每个 check 内部捕获异常 |
| F3 状态映射 | ✅ 见 4.4 |
| F4 步骤级日志 | ✅ 每步带 HTTP 状态和关键字段 |
| F5 汇总报告 | ✅ `report` 事件、弹窗、复制/下载 |
| F6 重复运行 | ✅ 新 run、新带时间戳的报告 |
| F7 鉴权前置检查 | ✅ 缺失或过期时 `POST /runs` 返回 400 |
| F8 只读默认 | ✅ 无任何写调用;有测试断言只有一个非 GET 请求 |

## 7. 对方案的调整

| 项 | 方案 | 实际 |
| --- | --- | --- |
| token 来源 | `WPO_TOKEN` 环境变量 | 增加 `env.txt` 文件来源和 JWT 过期预检 |
| 已有 run 在跑 | 返回 409 | 409 同时返回 `runId`,前端直接加入 |
| 步骤可见性 | 每步一条日志 | 每步前后各一条日志,并加 `STEP_DELAY_MS` 停顿 |
| 本地 `.gitignore` | — | 增加 `/reports`、`/env.txt` |

## 8. 测试

`npm run test:server` 共 18 个测试,全部通过,覆盖:全通过;版本号长度错误并跳过后续;HTML 伪装;空 modules 与只读提示;`exposedModule` 严格比对;`childMfeList` 规则;wpo router 必需/可选;401 → blocked;网络错误 → blocked;总判定三种取值;脱敏;一个 check 失败不影响另一个;事件顺序(snapshot 在先、report 在 complete 前);晚到订阅者的回放与 `Last-Event-ID` 续传;单 run 限制;token 文件格式与过期;check 选择(默认全选、子集、非法输入);只选 check-wpo 时拓扑为 3 个节点、不向 bulk-import 发请求、报告注明未选择。

另外用不可达的 DFS 地址手工跑通过一次完整 HTTP 流程(创建 run、SSE、报告下载、落盘)。

## 9. 未验证与待办

- **未在真实 tiger 环境完整验证。** `route-configs` 等响应字段、真实 token 下的通过结果,需用有效 token 跑一次确认。
- **前端未做浏览器内验收,** 也没有前端单元测试;需求第 10 节的验收清单中,"刷新页面不会重新触发检测"、"报告可复制"等需要手工点一遍。
- **token 有效期约 1 小时,** 过期后需手动换 `env.txt`;是否自动刷新(如 Keycloak)待定。
- **两个 check 都 blocked 时,** 总判定显示"全部不可用",其实是"未能检查",措辞待调整。
- **`STEP_DELAY_MS` 是人为延迟,** 每个 check 大约多花几秒;是否改成串行执行以便观察顺序,待定。
- **环境差异:** `DFS_BASE` 目前靠环境变量固定,没有界面上的环境选择;`entryId` 等值随环境而变,`check-wpo` 只在 tiger 验证过。
- **规则漂移:** 检查规则同时存在于 Agent 的 `system_prompt.md` 和后端代码里,规则变更时需两边同步。
- 需求索引 `feature-history/requirements-index.md` 未更新。
