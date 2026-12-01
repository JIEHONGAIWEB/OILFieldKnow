# bulk-import:加载 PDM 配置与资源

**来源:** `EEE-WPO/bulk-import/docs-bulk-import-app/pdm-resource-loading.md`(2026-11-30 收录;以仓库文档为准)
**关联:** [bulk-import-architecture.md](bulk-import-architecture.md)

> 原文中指向仓库内文件的相对链接已改为路径文本。


本文说明 bulk-import 微前端（MFE）如何注册、如何在运行时加载 PDM 的配置和资源，以及组件如何使用这些配置。

## 1. 注册：`src/reg_app.json`

| 字段 | 值 | 作用 |
|---|---|---|
| `entryId` | `dspdm-web-app.dev-appshost.dfs-dev` | 注册条目 ID |
| `appId` | `dfs_pdm` | 所属应用 |
| `entryName` | `bulk-import` | MFE 名称 |
| `entryPath` | `/apps/bulk-import/remoteEntry.js` | Module Federation 入口 |
| `routeMapList` | `dspdmservice/msp/` → `dev-dspdmservice/msp/`（另有 `solutionTest/` 前缀的一条） | 网关路由到后端 PDM 服务 |
| `childMfeList` | `dfs_pdm / dspdm-web-app` | 子 MFE，即 PDM 主应用 |

构建后 `reg_app.json` 会被复制到 `dist/assets/`。

## 2. 运行时加载流程

入口：`src/app/services/module-init.service.ts` 的 `initializeApp$()`，它先解析子 MFE（PDM），再调用 `onInit$()`。

```
initializeApp$()
  │
  ├─ 0. MfeInfoService.getChildMfeInfo$()                   解析子 MFE（PDM）
  │     ├─ GET solutionmanager/apps/modules → 找到自身（dfs_pdm + BulkImportModule）
  │     ├─ GET api/router/{mfeId}/apps/{mfeName}/reg_app.json → childMfeList
  │     │     未命中或失败 → 本地 MFE_APP_CONFIG → 默认值
  │     ├─ POST solutionmanager/apps/remote-entries/route-configs
  │     └─ 取返回数组第一项 → { mfeId: entryId, mfeName: entryName }（为空或出错 → null）
  │
  └─ onInit$()
       timer(1)
        └─ ① getResource$()
        │     ├─ mfeInfoService.getChildMfeInfo()
        │     ├─ GET api/router/{mfeId}/apps/{mfeName}/assets/keycloak.json
        │     └─ this.client = data.resource（applicationName）
        └─ ② getServiceConfigData$()   服务注册表 → dispatch 到 store
             └─ forkJoin
                  ├─ ③ getConfigurationData$('pageConfigurations','pdm')
                  ├─ ④ loadWafRules$()
                  └─ ④ getSupportedDataTypes$()
                       └─ ⑤ 配置转 Map、设置数据类型方言
                            └─ ⑥ getCurrentUser() → 用户资料与权限
  │
  └─ tap：appService.appConfigurationsMap = configs
     返回 { configs, childMfeInfo }
```

### 时序图

```mermaid
sequenceDiagram
    autonumber
    participant App as 应用启动
    participant MIS as ModuleInitService
    participant API as ApiService
    participant MFE as MfeInfoService
    participant SM as Solution Manager
    participant GW as 网关 api/router
    participant CFG as DSIS 配置服务
    participant Store as NgRx Store / AppService

    App->>MIS: initializeApp$()
    MIS->>MFE: getChildMfeInfo$()
    MFE->>SM: GET apps/modules（找自身）
    MFE->>GW: GET /{自身mfeId}/apps/{自身mfeName}/reg_app.json
    Note over MFE: 任一步失败或为空 → 本地 MFE_APP_CONFIG
    MFE->>SM: POST remote-entries/route-configs (childMfeList)
    SM-->>MFE: 子 MFE 列表
    MFE-->>MIS: { mfeId, mfeName }（取第 0 项，空则 null）

    MIS->>MIS: onInit$()
    MIS->>API: getResource$()
    API->>GW: GET /{mfeId}/apps/{mfeName}/assets/keycloak.json
    GW-->>API: { resource }
    API->>API: this.client = resource

    MIS->>API: getServiceConfigData$()
    API->>CFG: GET applications/{client}/.../serviceRegistryConfig1
    CFG-->>API: 服务注册表
    API->>Store: dispatch Set App Service Config For DFS

    par 并行加载
        MIS->>API: getConfigurationData$('pageConfigurations','pdm')
        API->>CFG: getConfigurationContent
        CFG-->>API: PDM 页面配置
    and
        MIS->>API: loadWafRules$()
        API-->>MIS: WAF 规则
    and
        MIS->>API: getSupportedDataTypes$()
        API-->>MIS: 支持的数据类型
    end

    MIS->>MIS: 配置转 Map，设置数据类型方言
    MIS->>MIS: getCurrentUser() + 用户资料与权限
    MIS->>Store: appConfigurationsMap = configs
    MIS-->>App: { configs, childMfeInfo }
```

### 各步骤说明

0. **解析子 MFE**：`MfeInfoService.getChildMfeInfo$()`。先从 `solutionmanager/apps/modules` 找到自身，读取远程 `reg_app.json` 的 `childMfeList`，失败时回退到 `environment.prod.ts` 的 `MFE_APP_CONFIG`，再回退到默认值；然后 POST `route-configs`，取第一项作为 PDM 子 MFE 的 `mfeId` / `mfeName`。出错或为空返回 `null`，之后 `getResource$` 会抛出明确错误。详见 [bulk-import-load-child-mfe-list.md](bulk-import-load-child-mfe-list.md)。
1. **获取 client**：`ApiService.getResource$()`。用步骤 0 的 `mfeId` / `mfeName` 拼出 keycloak.json 地址，把其中的 `resource` 作为 client 名。
2. **服务注册表**：请求
   `../applications/{client}/collections/serviceRegistryConfigurations/configurations/serviceRegistryConfig1`，
   结果 dispatch 到 store（`Set App Service Config For DFS`）。后续 PDM 服务地址从这里取，前缀默认 `dspdmservice/`。
3. **PDM 页面配置**：`getConfigurationData$(collection, name, clientName?)`
   通过 DSIS 的 `getConfigurationContent` 读取，参数为
   `{ applicationName, collectionName: 'pageConfigurations', configurationName: 'pdm' }`。
4. **并行项**：WAF 规则、支持的数据类型（用于 `setSupportedTypesBasedOnTheDialect`）。
5. **配置转 Map**：返回对象的每个 key 写入 `Map<string, any>`，最终作为 `configs` 返回。
6. **用户与权限**：`getCurrentUser()` 之后调用 `getUserProfileAndAssignPolicies$`，把用户角色映射为权限。

外层 `initializeApp()` 是 Promise 版封装，返回 `{ configs, childMfeInfo }`。

## 3. 使用配置

组件通过 `AppService.appConfigurationsMap` 读取，key 定义在 `src/app/models/app.enums.ts` 的 `PDMPageConfigurations`：

```ts
const config = this.appService.appConfigurationsMap.get(
  PDMPageConfigurations.BULKIMPORT_CONFIGURATIONS
);
```

bulk-import 当前使用 `BULKIMPORT_CONFIGURATIONS` 的位置：

- `libs/bulk-import/src/lib/components/bulk-import/bulk-import.component.ts`
- `libs/bulk-import/src/lib/components/data-preview/data-preview.component.ts`
- `libs/bulk-import/src/lib/components/import-map/import-map.component.ts`

其他 key 例如 `APP_CONFIGURATIONS`（面包屑）、`METADTA_CONFIGURATIONS`、`APP_SETTINGS_CONFIGURATIONS`（`app.service.ts`）。

## 4. 子 MFE（PDM）的认证配置

`ApiService` 按下面的格式加载 keycloak 配置，`mfeId` / `mfeName` 来自步骤 0：

```
api/router/{mfeId}/apps/{mfeName}/assets/keycloak.json
```

旧版 `getResource()`（Promise 版）从 store 的 `activePage.attributeMap` 取 `mfeId` / `mfeName`，取不到时回退为 `api/router/dspdm-web-app.sdh-dspdm-web-app.sdh/apps/dspdm-web-app/assets/keycloak.json`。

## 5. 注意事项

- `ApiService.getConfigurationData`（Promise 版）没有错误处理，请求失败时 Promise 永远不会结束，也不会取消订阅。初始化流程使用的是带 `catchError` 和 `takeUntil(destroy$)` 的 `getConfigurationData$`，新代码应使用 `$` 版本。
- 待确认：`getResource$()` 是 `async`，返回 `Promise<Observable>`。`onInit$` 里 `switchMap(() => getResource$())` 只会拿到这个 Observable 对象，不会订阅它，所以其中设置 `this.client` 的逻辑可能不会执行。`getConfigurationData$` 依赖 `this.client`，需要在运行环境中确认它是否有值。
- `onInit$` 的任何一步失败都会 `console.error` 后重新抛出，初始化会中断。
- 帮助中心的“阅读导入格式文档”（`HelpCenterEvents.READ_IMPORT_FORMAT_DOCUMENTATION`）尚未实现，见 `help-center.component.ts` 中的 TODO。
- 新增 PDM 配置项的步骤：在 `PDMPageConfigurations` 加枚举，并确认 `pageConfigurations/pdm` 配置里存在同名 key，然后用 `appConfigurationsMap.get` 读取。

## 6. 关键文件索引

| 文件 | 内容 |
|---|---|
| `src/reg_app.json` | MFE 注册与路由映射 |
| `src/app/services/module-init.service.ts` | 初始化流程 `onInit$` / `initializeApp` |
| `src/app/services/api.service.ts` | 配置、服务注册表、keycloak 加载 |
| `src/app/services/app.service.ts` | `appConfigurationsMap` |
| `src/app/models/app.enums.ts` | `PDMPageConfigurations` 等枚举 |
