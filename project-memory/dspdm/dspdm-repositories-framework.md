# DSPDM 仓库框架结构

**来源:** GitLab 仓库列表截图(2026-12-02,11 个可见仓库,最后一行被截断),加上本机已有的 `dspdm-web-app`、`dspdm-services` 脚本、`dspdm-agent` 脚本、`dspdm-mcp-dev` 的目录与文档。
**性质:** 仓库地图。**只有截图里的一句话描述和本机能看到的内容有依据**,其余是按命名推断,已标注。我没有打开其他仓库的源码。

> DSPDM = DecisionSpace Production Data Model(生产数据管理)。PDM365 是它的产品名之一(见 `dspdm-notifications` 描述)。

## 1. 先说结论

11 个仓库可以分成 **5 组**:

| 组        | 仓库                                                                                        | 一句话                      |
| -------- | ----------------------------------------------------------------------------------------- | ------------------------ |
| A. 数据模型  | `dspdm-data-model`、`dspdm-data-model-scripts`、`dspdm-data-model-tool`、`dspdm-datamanager` | 定义数据库长什么样,并让物理库与模型设计保持一致 |
| B. 后端服务  | `dspdm-services`、`dspdm-notifications`                                                    | 对外提供 REST API;把变更通知给搜索   |
| C. 安全    | `dspdm-policies-roles-privilege`、`dspdm-keycloak-event-listener`                          | 角色、权限、策略;Keycloak 事件监听   |
| D. 前端    | `dspdm-web-app`                                                                           | Angular 微前端,用户界面         |
| E. 文档与工具 | `dspdm-docs`、`dspdm-utils`                                                                | 文档、公共工具                  |

**最重要的依赖方向:** 数据模型(A)是源头,服务(B)按模型暴露 API,前端(D)通过 API 使用,安全(C)贯穿服务与登录。

## 2. 整体框架图

```mermaid
flowchart TD
    subgraph A [A. 数据模型]
        DM[dspdm-data-model<br/>模型 + 脚本 + 模板总库]
        DMS[dspdm-data-model-scripts<br/>dspdm-data-model 的脚本]
        DMT[dspdm-data-model-tool<br/>推断:模型相关工具]
        DMG[dspdm-datamanager<br/>.NET 应用:维护模型,<br/>把模型设计同步到物理库]
        DM --- DMS
        DM --- DMT
        DM --> DMG
    end

    DB[(PDM 物理数据库<br/>Postgres)]
    DMG -->|同步结构| DB

    subgraph B [B. 后端服务]
        SVC[dspdm-services<br/>DSPDM 全部服务,主要是 RESTful API]
        NOTI[dspdm-notifications<br/>WAR 部署在 DSIS<br/>PDM365 API 调用它,<br/>通知 DSIS 做增量爬取<br/>用于 Enterprise Search]
    end

    SVC --> DB
    SVC -->|变更通知| NOTI

    subgraph C [C. 安全]
        POL[dspdm-policies-roles-privilege<br/>策略 / 角色 / 权限定义]
        KCL[dspdm-keycloak-event-listener<br/>Java jar,作为插件部署在 Keycloak<br/>监听每个 Keycloak 事件并执行动作]
    end

    POL -.->|权限判定| SVC
    KCL -.->|Keycloak 事件| KC[Keycloak]

    subgraph D [D. 前端]
        WEB[dspdm-web-app<br/>Angular 20 微前端<br/>Module Federation remote: dspdmWebApp]
    end

    WEB -->|POST /dspdmservice/common 等| SVC
    WEB -.->|登录与角色| KC

    subgraph E [E. 文档与工具]
        DOC[dspdm-docs]
        UT[dspdm-utils]
    end
    UT -.->|推断:被多个仓库引用| SVC

    classDef a fill:#dbeafe,stroke:#2563eb
    classDef b fill:#dcfce7,stroke:#16a34a
    classDef c fill:#fee2e2,stroke:#dc2626
    classDef d fill:#fef3c7,stroke:#d97706
    classDef e fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    class DM,DMS,DMT,DMG a
    class SVC,NOTI b
    class POL,KCL c
    class WEB d
    class DOC,UT e
```

> 图中虚线表示**推断**或弱依赖,实线是描述或本机文档里明确写到的关系。

## 3. 仓库清单

「依据」一列:**截图** = 只来自截图里那句描述;**本机** = 我在本机看到了内容;**推断** = 只按名字猜。

| # | 仓库 | 组 | 截图描述 | 角色 | 依据 |
|---|---|---|---|---|---|
| 1 | `dspdm-data-model` | A | Data model that include all the scripts, templates and so on | 数据模型主仓库,包含脚本、模板等 | 截图 |
| 2 | `dspdm-data-model-scripts` | A | Scripts for dspdm-data-model | 上一个仓库的脚本部分(星标 1,截图里星标最多) | 截图 |
| 3 | `dspdm-data-model-tool` | A | (无描述) | 模型相关工具,具体功能未知 | 推断 |
| 4 | `dspdm-datamanager` | A | A .NET application to help maintain the models, sync up the initial model design with physical database | .NET 应用,维护模型并把初始设计同步到物理库 | 截图 |
| 5 | `dspdm-docs` | E | (无描述) | 文档 | 推断 |
| 6 | `dspdm-keycloak-event-listener` | C | small Java project, output is a jar deployed in a Keycloak server as a plugin; listens to every event and performs specific actions | Keycloak 插件 | 截图 |
| 7 | `dspdm-notifications` | B | output is a war file deployed in DSIS; REST service; mainly PDM365 APIs invoke it to add notifications to DSIS to invoke incremental crawl for Enterprise Search | 通知服务,驱动 Enterprise Search 增量爬取 | 截图 |
| 8 | `dspdm-policies-roles-privilege` | C | (无描述) | 策略、角色、权限 | 推断 |
| 9 | `dspdm-services` | B | This project provides all the services of DSPDM. Mostly by Restful API | 后端服务主仓库 | 截图 + 本机 |
| 10 | `dspdm-utils` | E | (无描述) | 公共工具 | 推断 |
| 11 | `dspdm-web-app` | D | (截图被截断;你的角色是 Maintainer,其余仓库是 Developer) | 前端 | 本机 |

> **权限差异:** 只有 `dspdm-web-app` 的角色是 **Maintainer**,其余可见仓库都是 **Developer**。说明你主要维护前端。
> **创建时间:** 截图里可见的仓库都是 2024-04-28 创建,像是一次性迁入的。
> **列表可能不完整:** 截图从 `dspdm-data-model` 开始、到 `dspdm-web-app` 被截断,上下可能还有仓库(例如按字母排序在前面的、或更后面的)。

## 4. 本机能确认的几个仓库

### 4.1 `dspdm-services`(后端)

| 项 | 内容 |
|---|---|
| 主模块 | `dspdm.msp.mainservice`(从本机构建脚本路径得知) |
| 构建 | Maven,JDK 17,`-Drevision=26.2.00-SNAPSHOT`,`-Ddocker.skip=true`,`-Dmaven.test.skip=true`,`-DpathToConfigRootDir=...` |
| 运行 | `java @run.args`,服务端口 **8080**,JDWP 调试端口 **5006**,环境变量 `MSDP_JWT_PASSTHROUGH=true` |
| 已知坑 | 构建后要把 `javarun` 目录里的 `jackson-annotations-2.17.2.jar` 换成 `2.22`,否则运行失败(脚本里有处理) |
| 脚本位置 | `AI-PROJECTS/1-scripts/dspdm-services/`(`build.bat`、`run_debug.bat`、`run.args`) |
| 源码位置 | 脚本里指向 `C:\AI\projects\pdm\src\dspdm-services`,**本机当前没有这份源码**(`h209982` 是脚本里的另一个用户路径,应是别的机器或旧环境) |

### 4.2 `dspdm-web-app`(前端)

| 项 | 内容 |
|---|---|
| 技术 | Angular 20、NgRx 20、PrimeNG 20.4、TypeScript 5.8 |
| 形态 | **Module Federation remote**,名称 `dspdmWebApp`,挂在 DFS shell 里,base href `/pdmLocal` |
| 暴露模块 | `HomeModule`(主要)、`DemoModule`、`DemoComponent`、`MfeModule` |
| 主要功能 | 井和设备搜索(基础、高级过滤树);实体详情(层级树、生产图、实时仪表、事件时间线);业务对象(BO)的卡片与表格 CRUD;批量导入、参考数据、设备规格、IoT 标签、告警、层级、审计历史 |
| 启动关键 | `ModuleInitService.onInit$()` 依次加载 keycloak 配置、服务端点表、WAF 规则、数据类型、页面配置、当前用户、权限;**没跑完前不渲染任何标签页** |
| 后端调用 | 统一经 `ApiService`:`POST /dspdmservice/common`(BO 查询)等;**请求体必须先过 WAF 绕过规则服务** |
| 详细文档 | 仓库里的 `DSPDM-Architecture.md`(898 行,含路由树、NgRx、数据流、已知风险) |

### 4.3 与 `dspdm-services` 相邻、但不在这份列表里的东西

这些是本机有、但**不在截图的 11 个仓库**里,不要混淆:

| 项目 | 本机位置 | 是什么 |
|---|---|---|
| `dspdm-agent` | `1-scripts/dspdm-agent/run.bat`,源码在 `...\pdm\src\dspdm-agent` | Python,LangGraph dev 服务,端口 2024 |
| `dspdm-mcp-dev` | `3-AI-agents/dspdm-mcp-dev/` | Python MCP 服务(Streamable HTTP,端点 `/mcp`,默认端口 2040),用自然语言查 DSPDM 生产库,详见 [dspdm-mcp.md](../../api/mcp/dspdm-mcp.md) |

## 5. 它们与其他系统的关系

```mermaid
flowchart LR
    WPO[WPO 前端 / wpo-prodoptimization-service]
    WEB[dspdm-web-app]
    SVC[dspdm-services<br/>dspdmservice / BusinessAPI]
    DB[(PDM 数据库)]
    MCP[dspdm-mcp<br/>自然语言查询]
    AG[dspdm-agent]
    ES[Enterprise Search]
    NOTI[dspdm-notifications]

    WPO -->|BO 查询| SVC
    WEB --> SVC
    SVC --> DB
    MCP -->|只读 SQL / 实体解析| DB
    AG -.-> SVC
    SVC --> NOTI --> ES
```

- **WPO 依赖 DSPDM。** WPO 前端文档里写明经 `/dspdmservice/common` 做通用 BO 查询;WPO 后端的环境变量有 `DSPDM_SERVICE_URL`、`DSPDM_BUSINESS_SERVICE_URL`(见 [wpo-prodoptimization-mcp-opportunity.md](../../requirement-ideas/wpo-prodoptimization-mcp-opportunity.md))。所以 `dspdm-services` 的 API 变化会直接影响 WPO。
- **MCP 有两条路:** Config Manager MCP 的 `pdm_api` 走 PDM Service 的读写;`dspdm-mcp` 直接用 SQL 读库。两者用途不同,不要混用。
- **`dspdm-notifications` 是单向出口:** PDM365 API 调它,它通知 DSIS 去增量爬取,供 Enterprise Search 用。

## 6. 按场景:该看哪个仓库

| 想做的事 | 看哪里 |
|---|---|
| 改表结构、加字段、加视图 | `dspdm-data-model`(+ `-scripts`),再用 `dspdm-datamanager` 同步到物理库 |
| 加或改 REST API、业务对象逻辑 | `dspdm-services` |
| 数据变了搜索没更新 | `dspdm-notifications`,再看 DSIS 的增量爬取 |
| 角色或权限不对 | `dspdm-policies-roles-privilege`,再看 Keycloak |
| 登录、用户事件触发了意外动作 | `dspdm-keycloak-event-listener` |
| 界面、标签页、卡片或表格编辑 | `dspdm-web-app` |
| 不知道某个概念是什么 | `dspdm-docs` |
| 在 WPO 里查不到数据 | 先确认 `dspdm-services` 能返回,再看 WPO 的 `pdm/*Query.java` |

## 7. 本地搭建的最小路径(已知的部分)

1. 拉 `dspdm-services` → 用 `build.bat` 的参数构建(见 4.1)→ `run_debug.bat` 启动,端口 8080。
2. 拉 `dspdm-web-app` → `ng serve`;**需要模拟 DFS shell**,因为 `activePage.pageid` 由 DFS shell 写入 NgRx,没有它应用不启动。
3. 数据库:需要 Postgres,结构来自 `dspdm-data-model` 与 `dspdm-datamanager`。**具体步骤我没有看到,待补。**

## 8. 未确认事项

- `dspdm-data-model-tool`、`dspdm-docs`、`dspdm-policies-roles-privilege`、`dspdm-utils` 的真实内容。截图没有描述,表里的职责是按名字推断的。
- `dspdm-web-app` 在截图里被截断,没看到它的描述。
- 仓库之间的**构建依赖**(谁引用谁的 jar 或包)没有核对,图里的虚线都是推断。
- `dspdm-datamanager` 同步的是哪种数据库、如何运行。
- `dspdm-policies-roles-privilege` 是配置文件库还是代码库。
- `dspdm-services` 的内部模块划分(只知道有 `dspdm.msp.mainservice`)。本机没有它的源码。
- 截图之外是否还有其他 `dspdm-*` 仓库,例如 `dspdm-agent`、`dspdm-mcp` 是否也在同一个 GitLab 组下。
