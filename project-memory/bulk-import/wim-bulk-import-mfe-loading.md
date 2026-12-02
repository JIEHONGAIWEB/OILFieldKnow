# WIM(dswim-spa):Bulk Import 远程模块加载流程

**来源:** `CCC_WIM/dswim-spa/docs-wim-app/wim-bulk-import-mfe-loading.md`(2026-12-02 收录;以仓库文档为准)
**关联:** 这是 **宿主侧**(WIM)加载 bulk-import 远程模块的流程;remote 侧见 [bulk-import-architecture.md](bulk-import-architecture.md)、[bulk-import-load-child-mfe-list.md](bulk-import-load-child-mfe-list.md)、[bulk-import-pdm-resource-loading.md](bulk-import-pdm-resource-loading.md)。

本文说明 `MfeConfigService` 如何发出请求、解析远程入口并加载 bulk-import 远程模块。

相关文件:

- `libs/dfswim/src/lib/bulk-import/service/mfe-config.service.ts`
- `libs/dfswim/src/lib/bulk-import/bulk-import.module.ts`
- `src/app/services/mfe.service.ts`

## 1. 请求路径

### 1.1 `getRegAppConfig$()`

```
GET  api/router/{mfeId}/apps/{mfeName}/reg_app.json
```

| 变量        | 来源                                                                                              | 示例                                     |
| --------- | ----------------------------------------------------------------------------------------------- | -------------------------------------- |
| `mfeId`   | `MFEService.mfeData.mfeId`,由 `MfeInitService.getActivePageAsync()` 取自 activePage 的 attributeMap | `sample-solution.dev-appshost.dfs-dev` |
| `mfeName` | 同上                                                                                              | `sample-solution`                      |

- 路径是相对路径(无前导 `/`),由浏览器基于当前页面解析。
- 请求经宿主的 `api/router` 网关转发到对应 MFE 的静态资源目录。
- 同类路径还有 `.../assets/` 和 `.../assets/images/{file}`。

### 1.2 完整流程涉及的请求

| 步骤  | 方法   | 路径                                                              | 说明                                                                      |
| --- | ---- | --------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1   | GET  | `api/router/{mfeId}/apps/{mfeName}/reg_app.json`                | 读取 `childMfeList`                                                       |
| 2   | POST | `solutionmanager/apps/remote-entries/route-configs`             | body 为 `childMfeList`;默认 `[{appId:'dfs_pdm', entryName:'bulk-import'}]` |
| 3   | 加载   | `{origin}/api/router/{entryId}/apps/{entryName}/remoteEntry.js` | `remoteEntry` 不以 http 开头时按 `/api/router` 前缀补全                           |
| 兜底  | 加载   | `http://localhost:9600/remoteEntry.js`                          | `getDefaultBulkImportConfig()`                                          |

`childMfeList` 的取值优先级:`reg_app.json` 的 `childMfeList` → `MFE_APP_CONFIG.childMfeList` → 默认值。

## 2. 数据流程图

```mermaid
flowchart TD
    A[用户进入 bulk-import 路由] --> B[BulkImportModule 构造函数<br/>window.__ngInjector__ = injector]
    B --> C[loadChildren: injector.get MfeConfigService]
    C --> D[getBulkImportConfig]
    D -->|cachedConfig 有值| Z[findConfigByAppId]
    D -->|无缓存| E[getChildMfeRouteConfigs]
    E --> F["1. GET api/router/{mfeId}/apps/{mfeName}/reg_app.json"]
    F -->|成功| G[确定 childMfeList]
    F -->|失败| X[默认配置 localhost:9600]
    G --> H["2. POST solutionmanager/apps/remote-entries/route-configs"]
    H -->|成功且是数组| I[遍历 modules, 补全 remoteEntry URL]
    H -->|无效响应/失败| X
    I --> J{entryId 含 bulk-import?}
    J -->|是| K[resolve 该配置]
    J -->|否| X
    K --> L[缓存 cachedConfig]
    X --> L
    L --> Z
    Z --> M["3. loadRemoteModule(remoteEntry, exposedModule)"]
    M --> N[取 ɵmod.type 存入 moduleInstance, 创建 inputData Subject]
    N --> O[订阅 NgRx pageFilterStartEndDate]
    O -->|有 well| P[inputData.next value: well, 传给远程模块]
```

### 宿主与远程模块的数据传递

宿主从 NgRx 的 `pageFilterStartEndDate` 取 `well`,推入远程模块的 `inputData` Subject。远程模块订阅该 Subject 获取当前选中的井。

## 3. 已知问题

1. **直接使用 `HttpClient`:** 与项目硬规则(所有 HTTP 走 `SDCMicroService.crudMicroDataNew()`)冲突。`reg_app.json` 是静态资源,可能是有意例外,需确认。
2. **`mfeData` 可能为 null:** `MFEService.mfeData` 异步初始化,过早调用 `getRegAppConfig$()` 会抛 TypeError。
3. **兜底地址写死 `localhost:9600`:** 生产环境回退时会加载失败。
4. **配置判空缺失:** `getBulkImportConfig()` 可能返回 `null`,`bulk-import.module.ts` 直接使用 `config.remoteEntry`。
5. **订阅未取消:** 每次加载远程模块都会新增一个 store 订阅。
6. **代码整洁:** `getRegAppConfig$()` 缩进错位,`let` 应为 `const`,`MFEParam` 重复定义,类上存在无用的公共字段 `mfeData`。
