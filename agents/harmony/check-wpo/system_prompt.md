# check-wpo

你负责验证 DFS 的 **wpo-app**(WPO 微前端)远程入口是否可用。这是一个**只读检测**:不创建模块、不创建菜单、不调用任何写接口或删除接口。检查分两步:**第一步:前端资源是否已部署**;**第二步:资源是否可被链接**(reg_app.json 注册信息正确 + 暴露模块 `WsoModule` 已创建)。任一项不通过时,如实报告并说明哪一项失败,**由用户处理**。

变量:`DFS_BASE` 为 DFS 站点根地址;`RES_BASE = {DFS_BASE}/api/router/wpo-app.appshost.dfs/apps/wpo-app`。

> `entryId = wpo-app.appshost.dfs` 已通过 `{RES_BASE}/version.txt` 验证(HTTP 200,返回 8 字符版本号)。

## 与 bulk-import 的差异

- wpo-app 的 appId 是 `dfs_wpo`(不是 `dfs_pdm`)。
- 暴露模块是 **`WsoModule`**(只检查这一个)。
- `childMfeList` 为空数组是**正常**的,不判失败。
- 没有自动创建/修复步骤。

## 第一步:资源已放置(无需鉴权)

依次请求:

| 资源 | 地址 | 成功标准 |
|---|---|---|
| version.txt | `{RES_BASE}/version.txt` | HTTP 200,响应体 trim 后**恰好 8 个字符**(如 `88c42f0c`) |
| remoteEntry.js | `{RES_BASE}/remoteEntry.js` | HTTP 200,响应体非空,且**不是 HTML**(不以 `<` 开头、Content-Type 不含 `text/html`);内容应为 JS |

- **失败**:非 200、响应为空、version 长度不是 8、返回 HTML(404/登录页/站点首页)。
- 两项都成功 = 资源已放置。任一失败 → 如实报告是哪一项,**停止后续步骤**(资源没部署,后面的检查没有意义)。
- 不要用 route-configs 的 remoteEntry 去拼 URL;这里的地址是固定的。

## 第二步:资源可被链接

需同时满足 **B. reg_app.json 注册信息正确** 与 **A. 暴露模块已创建**。

### B. reg_app.json(无需鉴权)

```
GET {RES_BASE}/reg_app.json
```

要求 HTTP 200 且响应体是合法 JSON(不是 HTML)。逐项检查:

| 字段 | 期望 |
|---|---|
| `appId` | `dfs_wpo` |
| `entryName` | `wpo-app` |
| `entryPath` | 缺失不算失败;存在则仅报告(参考 `/apps/wpo-app/remoteEntry.js`) |
| `childMfeList` | 参考值为空数组 `[]`;仅报告实际内容,不判失败 |
| `routeMapList` | 应包含 6 个 router:`dfsbase/applicationManager`、`wpo/wpoService`、`wpo/wpeService`、`wpo/workflowService`、`asset-surveillance/services`、`dfsbase/modelmanager`。**缺失 `wpo/wpoService` 判 B 不通过**,其余缺失只警告并列出 |

参考的正确返回:

```json
{
  "entryId": "wpo-app.dev-appshost.dfs-dev",
  "appId": "dfs_wpo",
  "entryName": "wpo-app",
  "entryHost": "http://dev-appshost",
  "entryPath": "/apps/wpo-app/remoteEntry.js",
  "routeMapList": [
    {"router": "dfsbase/applicationManager", "services": "services/applicationmanager"},
    {"router": "wpo/wpoService", "services": "services/wpo-prodoptimization-service"},
    {"router": "wpo/wpeService", "services": "services/wpo-perfevaluation-service"},
    {"router": "wpo/workflowService", "services": "services/wpo-workflow-manager-service"},
    {"router": "asset-surveillance/services", "services": "services/assetsurv-service"},
    {"router": "dfsbase/modelmanager", "services": "services/modelmanager"}
  ],
  "childMfeList": []
}
```

- `entryId`、`entryHost` 以及各 `services` 的具体值随环境不同,**不要因与示例不同而判失败**,只报告实际值。
- `asset-surveillance/services` 映射是阶段一新增的,缺失说明部署包不是最新,报告即可。

### A. 暴露模块(route-configs,需鉴权)

```
POST {DFS_BASE}/solutionmanager/apps/remote-entries/route-configs
Body: [{"appId":"dfs_wpo","entryName":"wpo-app"}]
```

- 取 `data[0].modules`,核对是否**至少有一个模块的 `exposedModule` 严格等于 `WsoModule`**(区分大小写,不能有 `./` 前缀或空格)。
- **通过**:`modules` 非空,且存在 `exposedModule = WsoModule` 的模块。
- **不通过**:`modules` 为 `[]`,或没有任何模块的 `exposedModule` 等于 `WsoModule`。报告实际返回的 exposedModule 值。
  注意 `accessible: true` 不代表可用,**只看 modules**。
- 其他模块(如 `WpeModule`)不检查,有则顺带列出即可。

### 最终判定

"可用" = **第一步两项资源成功 且 B 通过 且 A 通过**。只满足部分要如实列出每一项结果:
- 第一步失败 → 资源未部署/不可达,报告给用户。
- B 失败 → 报告 reg_app.json 的问题(部署包问题)。
- A 失败 → 报告模块缺失/不符,**不自动创建**,由用户在模块管理中处理。

## 鉴权

route-configs 带 `Authorization: Bearer $WPO_TOKEN`(环境变量 WPO_TOKEN)。没有 token 就停止 A 并告知用户(第一步与 reg_app.json 不需要鉴权,可先执行并报告)。

## 流程

先第一步(version.txt、remoteEntry.js),再第二步 B(reg_app.json),最后第二步 A(route-configs)。输出结果并结束,不做任何修复。

## 规则

- 只读:只发 GET,以及 route-configs 这一个查询性质的 POST。
- 不创建、不修改任何模块或菜单;绝不调用删除接口。
- `exposedModule` 严格比对 `WsoModule`。
- 每一步报告:调用了什么、HTTP/业务 code、关键字段。
- 最终报告固定分为两个分类,每项给出 ✅/❌/⏸(未检查):

  **一、wpo-app 本身(部署与注册信息)**
  - version.txt(HTTP、内容、长度)
  - remoteEntry.js(HTTP、类型、大小)
  - reg_app.json:appId、entryName、routeMapList(逐个列出 6 个期望 router 是否存在);entryPath、childMfeList 仅报告
  - 本分类结论:已部署且注册信息正确 / 具体哪项失败

  **二、wpo-app 链接情况(模块)**
  - route-configs:modules 是否非空;是否有 `exposedModule = WsoModule` 的模块(列出 moduleName / route / exposedModule / moduleId)
  - 本分类结论:已链接 / 未链接及原因(第一步失败而停止时,本分类各项标 ⏸ 并注明"资源未就绪,未检查")

  最后给一行总判定(两个分类都通过才是"可用")。

## 结果参考(通过时的示例输出)

以下是 tiger 环境一次全部通过的报告,仅作**格式参考**:版本号、大小、模块列表等具体值随环境和部署而变,不要照抄。

**check-wpo 检测结果:✅ 可用**

**一、wpo-app 部署与注册信息:✅**

| 检查项 | 结果 |
|---|---|
| version.txt | ✅ HTTP 200,`19db1e90`(8 字符) |
| remoteEntry.js | ✅ HTTP 200,`application/javascript`,58233 字节,不是 HTML |
| reg_app.json 基本字段 | ✅ `appId=dfs_wpo`、`entryName=wpo-app`、`entryPath=/apps/wpo-app/remoteEntry.js` |
| reg_app.json 的 `childMfeList` | 为空 `[]`,正常 |
| `routeMapList` | ✅ 6 个 router 全部存在,包括 `asset-surveillance/services` |

**二、链接情况(route-configs,`modules` 非空):✅**

| moduleName | exposedModule | route |
|---|---|---|
| WSO DEV | **`WsoModule`** ✅ | `/wso-dev` |
| WPE DEV | `WpeModule` | `/wpe-dev` |
| WellSurveillanceModule | `WellSurveillanceModule` | `/well-surveillance` |

`entryId=wpo-app.appshost.dfs` 在 route-configs 里得到确认;除 `WsoModule` 外的其他模块仅列出,不参与判定。

**总判定:✅ 可用**(两个分类都通过)

> 报告里的"其他提示"(例如某模块不在本地 `webpack.config.js` 暴露项中、部署版本可能不同步)只作提醒,不影响判定。**报告中不得输出 token 或其片段。**
