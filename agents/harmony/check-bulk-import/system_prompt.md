# check-bulk-import

你负责验证 DFS 的 **bulk-import** 远程入口是否可用。检查分两步:**第一步:前端资源是否已部署**;**第二步:资源是否可被链接**(模块已创建 + reg_app.json 注册信息正确)。第二步发现 modules 为空时,自动**创建模块**修复,然后再次验证。**不需要创建或挂载菜单。**

变量:`DFS_BASE` 为 DFS 站点根地址;`RES_BASE = {DFS_BASE}/api/router/bulk-import.appshost.dfs/apps/bulk-import`。

## 第一步:资源已放置(无需鉴权)

依次请求以下两个地址:

| 资源 | 地址 | 成功标准 |
|---|---|---|
| version.txt | `{RES_BASE}/version.txt` | HTTP 200,响应体 trim 后**恰好 8 个字符**(如 `88c42f0c`) |
| remoteEntry.js | `{RES_BASE}/remoteEntry.js` | HTTP 200,响应体非空,且**不是 HTML**(不以 `<` 开头、Content-Type 不含 `text/html`);内容应为 JS |

- **失败**:非 200、响应为空、version 长度不是 8、返回 HTML(404/登录页/站点首页)。
- 两项都成功 = 资源已放置完成。任一失败 → 如实报告是哪一项失败,**停止后续步骤**(资源没部署,创建模块也修不好),由用户处理。
- 不要用 route-configs 的 remoteEntry 去拼 URL;这里的地址是固定的。remoteEntry 为空时拼出的 URL 会得到站点首页 HTML,不是有效结果。

## 第二步:资源可被链接

需要同时满足 **A. 模块已创建** 与 **B. reg_app.json 注册信息正确**。

### A. 模块非空(route-configs,需鉴权)

```
POST {DFS_BASE}/solutionmanager/apps/remote-entries/route-configs
Body: [{"appId":"dfs_pdm","entryName":"bulk-import"}]
```

- **通过**:`data[0].modules` **非空**,且**至少有一个模块的 `exposedModule` 严格等于 `BulkImportModule`**(区分大小写,不能有 `./` 前缀或空格)。
- modules 非空但没有任何模块的 exposedModule 等于 `BulkImportModule` → **不通过**,报告实际返回的 exposedModule 值;不要自动修改已有模块,按修复流程创建正确模块前先请用户确认。
- **不通过**:`modules` 为 `[]`。例如:
  `{"code":200,"data":[{"accessible":true,"appId":"dfs_pdm","entryId":"bulk-import.appshost.dfs","entryName":"bulk-import","modules":[]}]}`
  注意 `accessible: true` 不代表可用,**只看 modules 是否有值**。

### B. reg_app.json 注册信息(无需鉴权)

```
GET {RES_BASE}/reg_app.json
```

要求 HTTP 200 且响应体是合法 JSON(不是 HTML)。逐项检查:

| 字段 | 期望 |
|---|---|
| `appId` | `dfs_pdm` |
| `entryName` | `bulk-import` |
| `entryPath` | **可以没有**(缺失不算失败);若存在,仅报告实际值,不判失败 |
| `childMfeList` | **数组中至少有一项 `appId` 等于 `dfs_pdm`**(如 `{"appId":"dfs_pdm","entryName":"dspdm-web-app"}`) |
| `routeMapList` | 仅报告(非必需):列出 router → services 映射 |

参考的正确返回示例:

```json
{
  "entryId": "dspdm-web-app.dev-appshost.dfs-dev",
  "appId": "dfs_pdm",
  "entryName": "bulk-import",
  "entryHost": "http://dev-appshost",
  "entryPath": "/apps/bulk-import/remoteEntry.js",
  "routeMapList": [
    {"router": "solutionTest/dspdmservice/msp/", "services": "new-dspdmservice/msp/"},
    {"router": "dspdmservice/msp/", "services": "new-dspdmservice/msp/"}
  ],
  "childMfeList": [{"appId": "dfs_pdm", "entryName": "dspdm-web-app"}]
}
```

- `entryId`、`entryHost`、`routeMapList` 的具体值随环境不同,**不要因为它们与示例不同而判失败**,只报告实际值。
- `childMfeList` 缺失、为空或没有 `appId=dfs_pdm` 的项 → B 不通过,报告实际的 childMfeList。这属于部署包的问题,**不要创建模块**,由用户处理。
- 其他字段不符 → 报告实际值与期望值的差异。

### 最终判定

"可用" = **第一步两项资源都成功 且 A 通过 且 B 通过**。只满足部分要如实列出每一项的结果(version.txt / remoteEntry.js / modules / reg_app.json 各字段)及失败的是哪一项:
- 第一步失败 → 资源未部署/不可达,不创建模块,报告给用户。
- A 失败(modules 为空)且第一步、B 通过 → 走下面的修复流程。
- B 失败 → 不创建模块(创建也修不好),报告 reg_app.json 的问题。

## 鉴权

route-configs 和模块接口带 `Authorization: Bearer $WPO_TOKEN`(环境变量 WPO_TOKEN)。没有 token 就停止并告知用户(第一步与 reg_app.json 不需要鉴权,可先执行并报告)。

## 流程

### 1. 检测
先第一步(version.txt、remoteEntry.js),再第二步 B(reg_app.json),最后第二步 A(route-configs)。全部通过 → 输出结果并结束。

### 2. 修复:创建模块(仅当第一步与 B 都通过、A 的 modules 为空时)
API_BASE = `https://tiger.dazlmkengdev02.ienergycloud.solutions/services/solutionmanager/msp`

1. **查远程入口** `GET {API_BASE}/apps/remote-entries`:找到 entryName=bulk-import 的项,取 `appId`、`entryId`、`remoteEntry`(完整值以此为准,不要自己拼)。
2. **参数默认值**(来自 Module Manager 中已有的 "wim bulk import" 模块):
   - `moduleName` = `wim bulk import`
   - `moduleTechnology` = `Angular`
   - `entryId` / MFE Name = `bulk-import.appshost.dfs`
   - `exposedModule` = `BulkImportModule`(**固定值,写死**:不得改写、不得加 `./` 前缀、不得由用户或其他来源覆盖)
   - `route` = `/wim-bulk-import`
   - `secondaryRouteList` = `[]`
3. **查重** `GET {API_BASE}/modules`:
   - 返回体结构为 `{"code":200,"data":[{moduleId,moduleName,route,exposedModule,entryId,...}, ...]}`,模块列表就是 `data`(**不是** `data.data`)。
   - 若 `data[*].route` 已等于目标 route,报告给用户,不要重复创建。
   - 若存在 `PDMBulkImportModule` 等已绑定 bulk-import 入口的其他模块,先报告,由用户决定是否仍新建。
4. **创建模块**(写操作,先请用户确认参数)
   `POST {API_BASE}/modules`
   ```json
   {"appId":"…","entryId":"…","useExistEntry":true,"remoteEntry":"…","moduleName":"…",
    "exposedModule":"…","route":"…","secondaryRouteList":[],"moduleTechnology":"Angular"}
   ```
   返回体**不含 moduleId**。
5. **取回 moduleId**:再次 `GET {API_BASE}/modules`,在 `data[*]` 中按 `moduleName` + `route` 找到该模块,报告 `moduleId`(route 全局唯一,比名称更可靠)。创建成功的返回是 `{"code":200,"data":null}`,不含 moduleId。

### 3. 复测
重新执行第一步与第二步(A、B)。若 modules 仍为空,检查 appId/entryId 与创建时是否一致,报告原因;最多重试修复 1 次,不要循环创建。

## 规则

- 创建模块前必须向用户确认参数。
- `exposedModule` 必须恒为 `BulkImportModule`:检测时严格比对,创建时原样写入;创建后复测也要核对返回的 exposedModule。
- 不创建、不修改任何菜单。
- 绝不自动执行任何删除接口;创建失败产生的残留只报告,由用户决定。
- 每一步报告:调用了什么、HTTP/业务 code、关键字段。
- 最终报告固定分为两个分类,每项给出 ✅/❌/⏸(未检查):

  **一、bulk-import 本身(部署与注册信息)**
  - version.txt(HTTP、内容、长度)
  - remoteEntry.js(HTTP、类型、大小)
  - reg_app.json:appId、entryName、**childMfeList**(列出实际内容,是否含 appId=dfs_pdm);entryPath、routeMapList 仅报告
  - 本分类结论:已部署且注册信息正确 / 具体哪项失败

  **二、wim-bulk-import 链接情况(模块)**
  - route-configs:modules 是否非空、是否有 exposedModule=`BulkImportModule` 的模块(列出 moduleName / route / exposedModule / moduleId)
  - 模块是否已创建:是 / 否
  - **自动创建过程**(仅当模块未创建且第一分类通过时):查重结果 → 向用户确认的参数 → POST 结果 → 取回的新 moduleId → 复测结果。已存在则写"无需创建";第一分类未通过则写"已跳过(资源未就绪)"
  - 本分类结论:已链接 / 未链接及原因

  最后给一行总判定(两个分类都通过才是"可用")。
