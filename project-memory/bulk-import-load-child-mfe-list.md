# bulk-import:childMfeList(子 MFE / PDM)解析逻辑

**来源:** `EEE-WPO/bulk-import/docs-bulk-import-app/child-mfe-list.md`(2026-11-30 收录;以仓库文档为准)
**关联:** [bulk-import-architecture.md](bulk-import-architecture.md)

> 原文中指向仓库内文件的相对链接已改为路径文本。


本文说明 bulk-import 如何确定“子 MFE”（PDM 主应用 `dspdm-web-app`），以及结果的去向。逻辑集中在 `src/app/services/mfe-info.service.ts`。单元测试在 `mfe-info.service.spec.ts`，已通过；真实环境联调尚未做。

## 1. 它解决什么问题

bulk-import 需要知道 PDM 子应用在平台上的 `entryId` / `entryName`，才能：

1. 拼出 PDM 的 keycloak 配置地址，读取 client 名（`resource`）。
2. 之后用这个 client 名读取 PDM 页面配置。

“依赖哪些子 MFE”由 `childMfeList` 声明。现在优先从**远程**读取，本地配置只作兜底。

## 2. 总体流程

```
① GET solutionmanager/apps/modules
     筛选 appId === 'dfs_pdm' && exposedModule === 'BulkImportModule'
     → 得到自身 { mfeId = entryId, mfeName = entryName }
② GET api/router/{mfeId}/apps/{mfeName}/reg_app.json
     → 取顶层 childMfeList
③ POST solutionmanager/apps/remote-entries/route-configs  (body = childMfeList)
     → 取返回数组第 0 项 → PDM 的 { mfeId, mfeName }
④ getResource$ 拼 api/router/{mfeId}/apps/{mfeName}/assets/keycloak.json
```

兜底顺序（每一层都不抛错）：

1. 远程 `reg_app.json` 的 `childMfeList`
2. 本地 `MFE_APP_CONFIG.childMfeList`（`src/environments/environment.prod.ts`）
3. 默认值 `[{ appId: 'dfs_pdm', entryName: 'dspdm-web-app' }]`

触发兜底的情况：① 未命中、`entryId` 或 `entryName` 为空、接口报错或响应不是数组；② 请求失败；远程 `childMfeList` 缺失或为空。

## 3. 时序图

```mermaid
sequenceDiagram
    autonumber
    participant MIS as ModuleInitService
    participant MFE as MfeInfoService
    participant SM as Solution Manager
    participant GW as 网关 api/router
    participant API as ApiService

    MIS->>MFE: getChildMfeInfo$()
    MFE->>SM: GET solutionmanager/apps/modules
    alt 命中 dfs_pdm + BulkImportModule 且 entryId/entryName 非空
        SM-->>MFE: 自身 { entryId, entryName }
        MFE->>GW: GET api/router/{mfeId}/apps/{mfeName}/reg_app.json
        alt 有非空 childMfeList
            GW-->>MFE: childMfeList（远程）
        else 失败、缺失或为空
            MFE->>MFE: 使用本地 MFE_APP_CONFIG（为空则默认值）
        end
    else 未命中、字段为空或接口失败
        MFE->>MFE: 使用本地 MFE_APP_CONFIG（为空则默认值）
    end
    MFE->>SM: POST route-configs (childMfeList)
    alt 成功
        SM-->>MFE: 路由配置数组
        MFE-->>MIS: { mfeId, mfeName }（第 0 项；数组为空则 null）
    else HTTP 错误
        SM--xMFE: 错误
        MFE-->>MIS: null（已 catch，不会挂起）
    end

    MIS->>API: getResource$()
    API->>MFE: getChildMfeInfo()
    alt 结果为 null
        API-->>MIS: 抛出 Error，初始化失败
    else 有值
        API->>GW: GET api/router/{mfeId}/apps/{mfeName}/assets/keycloak.json
        GW-->>API: { resource }
        API->>API: this.client = resource
    end
```

## 4. MfeInfoService 方法

| 方法 | 作用 | 失败时 |
|---|---|---|
| `getModules$()` | GET `solutionmanager/apps/modules`，兼容 `data` 包装 | 返回 `[]` |
| `getSelfMfeInfo$()` | 按 `SELF_MODULE` 筛选，要求 `entryId`、`entryName` 为非空字符串；多条命中取第一条并告警 | 返回 `null` |
| `getRemoteChildMfeList$(self)` | GET 远程 `reg_app.json`，读 `childMfeList` | 返回 `null` |
| `resolveChildMfeList$()` | 串联以上并兜底 | 不会失败 |
| `getChildMfeData$()` | POST `route-configs` | 返回 `[]` |
| `getChildMfeInfo$()` / `getChildMfeInfo()` | 第 0 项转 `{ mfeId, mfeName }`；后者是 Promise 版 | 返回 `null` |

筛选条件在常量 `SELF_MODULE`，默认值在 `DEFAULT_CHILD_MFE_LIST`。

## 5. 数据样例

`modules` 响应（节选，完整样例见仓库根目录 `test.json`）：

```json
{
  "code": 200,
  "data": [
    {
      "appId": "dfs_pdm",
      "entryId": "bulk-import.appshost.dfs",
      "entryName": "bulk-import",
      "exposedModule": "BulkImportModule",
      "moduleName": "wim bulk import",
      "remoteEntry": "/bulk-import.appshost.dfs/apps/bulk-import/remoteEntry.js",
      "route": "/wim-bulk-import"
    }
  ],
  "detailInfo": null
}
```

注意其中有 `entryId: "(localhost)"`、`entryName: null` 的本地条目，所以要校验非空。

远程 `reg_app.json` 与本地 `src/reg_app.json` 结构一致，`childMfeList` 为顶层字段：

```json
{ "childMfeList": [ { "appId": "dfs_pdm", "entryName": "dspdm-web-app" } ] }
```

`route-configs` 的 POST 请求体是 `childMfeList`，响应取 `data`（或直接是数组），只用到第 0 项的 `entryId` / `entryName`。

## 6. 三处 childMfeList

| 位置 | 作用 |
|---|---|
| 远程 `api/router/{mfeId}/apps/{mfeName}/reg_app.json` | **首选**，部署后由平台提供 |
| `src/environments/environment.prod.ts` 的 `MFE_APP_CONFIG` | 兜底。`MfeInfoService` 固定从 `environment.prod` 导入，不受 `fileReplacements` 影响 |
| `src/environments/environment.ts` / `src/reg_app.json` | `environment.ts` 仅 demo 库使用；本地 `reg_app.json` 随构建部署，成为上面的远程文件 |

## 7. 行为变化（相对旧实现）

- `getChildMfeData$` / `getChildMfeInfo$` / `getChildMfeInfo` 从 `ApiService` 移到 `MfeInfoService`，`ModuleInitService` 和 `ApiService.getResource$` 改用新服务。
- `route-configs` 请求出错现在返回 `null`，不再让初始化挂起。
- `getResource$` 在子 MFE 信息为 `null` 时抛出明确的 `Error`，不再是 `TypeError`。
- 响应只解包一次 `data`。

## 8. 已知问题与待确认

1. **`getResource$()` 返回 `Promise<Observable>`**：`onInit$` 里 `switchMap(() => getResource$())` 只会拿到 Observable 对象而不订阅，设置 `this.client` 的逻辑可能不会执行。本次没有改，需要在运行环境确认 `client` 是否有值。
2. 未在真实环境验证：`modules` 和远程 `reg_app.json` 的接口权限（是否需要 token）、网关对 `reg_app.json` 的路由是否可达。
3. 本地 `environment.prod.ts` 的 `childMfeList` 现在只是兜底，是否还需要保留与远程同步，由团队决定。

## 9. 关键文件

| 文件 | 内容 |
|---|---|
| `src/app/services/mfe-info.service.ts` | 解析逻辑 |
| `src/app/services/mfe-info.service.spec.ts` | 单元测试 |
| `src/app/services/api.service.ts` | `getResource$` 使用解析结果 |
| `src/app/services/module-init.service.ts` | `initializeApp$` 入口 |
| `src/environments/environment.prod.ts` | 本地兜底配置 |
