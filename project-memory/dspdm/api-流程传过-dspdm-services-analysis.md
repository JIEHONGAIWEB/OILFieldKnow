# dspdm-services 分析:架构、流程与 DB 表 / 字段

**来源:** 直接读源码 `AI-PROJECTS/2-backend-serves/AAA-data-web-pdm/api-layer/dspdm-services`(2026-12-02),加上仓库自带的 `AGENTS.md`、`docs/ARCHITECTURE.md`。
**背景文档:** [dspdm-repositories-framework.md](pdm-框架结构-dspdm-repositories-framework.md)(仓库地图)、[config-manager-mcp-new-application-flow.md](../config-manager-mcp/config-manager-mcp-new-application-flow.md)(文档格式参考)。
**验证程度:** 只读代码,**没有连库、没有运行服务**。表名和字段取自 DTO 注解和常量类,可信度高;标「未核对」的是没追到的部分。

> 补充仓库地图文档第 4.1 / 第 8 节的空白:那份文档写"本机没有 dspdm-services 源码、内部模块划分未知"。现在源码在上面这个路径,模块划分见第 2 节。

## 1. 先说结论

1. **它是一个"元数据驱动"的通用数据引擎,不是按表手写 API。** 业务对象(BO,如 WELL、FACILITY)的结构存放在元数据表里(`BUSINESS_OBJECT`、`BUSINESS_OBJECT_ATTR` 等),通用 DAO 先读元数据,再拼 SQL。所以绝大多数 REST 入口只有一个:`POST /common`(读)、`POST /save`、`DELETE /delete`,靠 `boName` 区分对象。
2. **同一个服务连 3 个 Postgres 库:**
   | 库 | 配置键 | 内容 |
   |---|---|---|
   | 数据模型库 | `data_model_db_jdbc_url` | 业务数据本身(WELL、FACILITY、HIERARCHY…) |
   | 服务库 | `service_db_jdbc_url` | **元数据表** + 操作日志 + 搜索索引 + 用户偏好 + 单位模板 |
   | 单位库 | `unit_jdbc_url` | 单位换算(`units_db`) |
   本地模板里的库名:`dspdm_data_model_qa`、`dspdm_service_db_qa`、`units_db`。
3. **选哪个库由 BO 名决定:** `DSPDMConstants.SERVICE_DB_BO_NAMES` 里的 BO(元数据、日志、用户设置等约 30 个)走服务库,其余走数据模型库(`BaseDAO.getReadOnlyConnection`)。
4. **多租户靠 JWT + Postgres 会话变量:** 每次拿连接都执行 `select set_config('app.current_tenant', '<tenantId>', false)`。真正的行隔离(RLS 策略)应在数据库侧,**不在本仓库**,未核对。
5. **元数据在启动时整体加载进缓存**(本地内存或 Redis),运行时读写业务数据不再每次查元数据表。改了元数据要调 `/config/refreshMetadata`。
6. **有一段通知代码看起来没接通**(第 9 节发现 1)。

## 2. 模块与分层

14 个 Maven 模块(根 `pom.xml`),调用方向自上而下:

```mermaid
flowchart TD
    CLIENT["调用方<br/>dspdm-web-app / WPO / MCP / business-api"]

    subgraph MAIN ["dspdm.msp.mainservice · 启动与 REST"]
        FILT["TenantFilter<br/>RequestBodyVerifyFilter<br/>CrossOriginHandlingFilter"]
        IMPL["MainserviceImpl 128 个端点<br/>MetadataChangeRestServiceImpl 35<br/>UnitSystemImpl · DsisUnitImpl<br/>EquipmentManagementImpl<br/>SearchRestServiceImpl<br/>LicenseControlRestServiceImpl"]
        HELP["utils: DTOHelper · UnitHelper<br/>HierarchyHelper · SearchHelper<br/>EntityControlHelper · keycloak"]
    end

    SVC["dspdm-service<br/>DynamicReadService / DynamicWriteService<br/>MetadataReadService / MetadataWriteService<br/>薄封装"]
    DEL["dspdm-delegate<br/>按职责拆分:common · metadata · custom<br/>entitytype · area · referencedata · redis"]

    subgraph REPO ["dspdm-repo"]
        DYN["dspdm-dynamic-dao<br/>DynamicDAOFactory 建立元数据缓存<br/>AbstractDynamicDAOImplForRead / Insert<br/>Update / Delete / StructureChange"]
        MDAO["dspdm-metadata-dao<br/>GenericDAO + DTO 注解映射<br/>ConnectionManager x2"]
        MS["dspdm-model-storage<br/>模型文件读写"]
    end

    COMMON["dspdm-common<br/>ExecutionContext · DSPDMConstants<br/>ConfigProperties · 异常 · 日志 · 工具"]
    REDIS["dspdm-redis<br/>Redis 客户端 + CacheSyncManager"]
    UNIT["dspdm-unit-conversion<br/>MSMHelper 单位缓存"]
    LIC["dspdm-license<br/>LMK 许可校验"]
    IE["dspdm-import-export<br/>Excel 导入 / 导出"]
    VDB["dspdm-vdb<br/>Teiid 虚拟库 DDL"]

    CLIENT --> FILT --> IMPL --> HELP
    IMPL --> SVC --> DEL
    DEL --> DYN
    DEL --> MDAO
    DYN --> MDAO
    DYN --> REDIS
    IMPL --> IE
    IMPL --> UNIT
    IMPL --> LIC
    MDAO --> PG[("PostgreSQL x3<br/>data model · service · units")]
    UNIT --> PG
    REDIS --> RC[("Redis 集群 3 节点")]
    COMMON -.被所有模块依赖.-> DEL

    classDef main fill:#dbeafe,stroke:#2563eb
    classDef core fill:#dcfce7,stroke:#16a34a
    classDef dao fill:#ffedd5,stroke:#ea580c
    classDef lib fill:#f3e8ff,stroke:#9333ea
    classDef ext fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    class FILT,IMPL,HELP main
    class SVC,DEL core
    class DYN,MDAO,MS dao
    class COMMON,REDIS,UNIT,LIC,IE,VDB lib
    class PG,RC,CLIENT ext
```

| 模块                              | 职责                                                                                | 关键类                                                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `dspdm.msp.mainservice`         | 启动、REST、鉴权、租户、响应封装                                                                | `MainserviceImpl`、`ServiceInitializer`、`BaseController`、`TenantFilter`                                              |
| `dspdm-service`                 | REST 到 delegate 的薄封装,分 `common/dynamic`(元数据配置的 BO)与 `common/fixed/metadata`(元数据表) | `DynamicReadService`、`DynamicWriteService`                                                                          |
| `dspdm-delegate`                | 编排:读、写、级联删除、参考数据、区域层级、Redis 配置、BO 搜索                                              | `BusinessObjectReadDelegateImpl`、`BusinessObjectWriteDelegateImpl`、`BOSearchDelegateImpl`                           |
| `dspdm-repo/dspdm-dynamic-dao`  | 通用 DAO:建元数据缓存、拼 SQL、DDL 结构变更                                                      | `DynamicDAOFactory`、`AbstractDynamicDAOImplForRead`(约 2000 行)、`...ForJoiningRead`(约 3800 行)、`...ForStructureChange` |
| `dspdm-repo/dspdm-metadata-dao` | 固定结构表的 DAO + 连接管理                                                                 | `GenericDAO`、`DataModelConnectionManager`、`ServiceDBConnectionManager`                                              |
| `dspdm-common`                  | 配置、常量、`ExecutionContext`、`@DatabaseTable` 注解和 DTO                                 | `DSPDMConstants`(约 2400 行)、`ConfigProperties`                                                                       |
| `dspdm-unit-conversion`         | 单位系统缓存与换算、模板管理                                                                    | `MSMHelper`、`MSAdminHelper`、`SystemParamDAO`                                                                        |
| `dspdm-import-export`           | Excel 导入解析、导出、设备导入                                                                | `ExcelImportUtil`、`ExcelImportJoinUtil`、`ExcelExportUtil`                                                           |
| `dspdm-redis`                   | Redis 客户端、缓存同步                                                                    | `DSPDMRedisCacheUtils`、`CacheSyncManager`                                                                           |
| `dspdm-license`                 | 许可管理(base + impl)                                                                 | `LMKLicenseManagerImpl`                                                                                             |
| `dspdm-vdb`                     | 生成 Teiid 虚拟库定义(`ddl/DSPDM_VDB_DDL.ddl`)                                           | `VDBExportUtil`                                                                                                     |

运行平台:Halliburton 内部 MSP 框架(JAX-RS,`jakarta.ws.rs`),**不是 Spring MVC**。JDK 17。事务用 Bitronix(`BaseTransactionalDelegate`)。

## 3. 端点分组(共约 276 个注解点,按路径归类)

| 分组 | 代表路径 | 作用 |
|---|---|---|
| 通用读 | `POST /common`、`GET /common/{boName}`、`/common/count`、`/boHierarchy/{boName}`、`/referenceData` | 按 BOQuery 读任意 BO |
| 通用写 | `POST /save`、`/save/bulk`、`/xmgmt/save` | 新增或更新(按主键) |
| 通用删 | `DELETE /delete/{boName}/{id}`、`/delete`、`/xmgmt/delete` | 删除,可级联 |
| 导入导出 | `POST /import`、`/parse`、`/parse/boNames`、`/parse/bulk`、`/export`、`/export/{boName}` | Excel 解析入库 / 导出 |
| 层级 | `/hierarchy/{name}`、`/hierarchy/{id}/structure`、`/hierarchy/{orgUnitId}/fields\|facilities\|wells`、`/hierarchy/node/{id}` | 组织层级树 |
| 设备 | `/equipmentSpec`、`/equipmentMeas`、`/save/equipmentSpec\|Meas`、`/delete/equipmentSpec\|Meas` | 设备规格 / 测量(动态扩展字段) |
| 元数据变更 | `/metadata/write/introduceNewBusinessObjects`、`addCustomAttributes`、`updateCustomAttributes`、`deleteCustomAttributes`、`addRelationships`、`addUniqueConstraints`、`addSearchIndexes`、`dropBusinessObjects` 等 | 改 BO 结构,并同步改物理表 |
| 配置 | `/config/refreshMetadata`、`/config/validateMetadata`、`/config/refreshDSISConfig`、`/config/redis/{boName}` | 刷新缓存、校验元数据 |
| 自定义报表 | `/custom/production/volumeHistory`、`flowTestvsAllocatedVolume`、`/custom/volumeHistorySummaryBase` | 生产量历史类固定查询 |
| 单位 | `UnitSystemImpl`(32)、`DsisUnitImpl`(25) | 单位系统、模板、可用单位 |
| 搜索 | `SearchRestServiceImpl`(15) | BO 搜索、爬取 |
| 许可 / 状态 / 租户 | `LicenseControlRestServiceImpl`、`StateServiceImpl`、`/tenant`、`/common/wafByPassRules`、`/messages` | 周边 |
| 通知 | `/facilities/concepts/notifications` | 路径名与通知相关,处理逻辑未读 |
| VDB | `/v130100/vdb/commonModel` | 虚拟库模型 |

## 4. 启动流程

`ServiceInitializer.initialize()` 在后台线程里按下表顺序做,每步有独立成功标志,失败可由 `dependencyWorkable` 重试。

```mermaid
flowchart TD
    S([服务启动]) --> A["loadConfig<br/>AppConfigInit 读 DSIS 配置服务 + Keycloak<br/>本地可切换为 FILE 源"]
    A --> B["registerService<br/>向 Tenant Manager 注册 dfs_pdm / dspdmservice"]
    B --> C["initializeDatSource<br/>建 data model + service 两个连接池"]
    C --> D["initializeRedis<br/>连 Redis 集群"]
    D --> E["initializeMetadata<br/>读租户列表,为每个租户建 DynamicDAOFactory"]
    E --> E1{"use_shared_metadata<br/>默认 true"}
    E1 -->|是| E2["只加载一份元数据<br/>本地内存,所有租户共用"]
    E1 -->|否| E3["每租户一份<br/>redis_cache_enabled 时放 Redis"]
    E2 --> F
    E3 --> F["initializeMeasurementSystem<br/>MSMHelper 从 units_db 读单位到内存"]
    F --> G["initializeDSSearch<br/>启动全量爬取任务"]
    G --> H["initLicenseManager<br/>LMK 许可"]
    H --> OK([就绪])

    E -.读.-> T1[("服务库<br/>BUSINESS_OBJECT<br/>BUSINESS_OBJECT_ATTR<br/>BUS_OBJ_ATTR_UNIQ_CONSTRAINTS<br/>BUS_OBJ_ATTR_SEARCH_INDEXES<br/>BUS_OBJ_RELATIONSHIP")]
    F -.读.-> T2[("units_db")]
    E -.写.-> R1[("Redis key<br/>env:tenantId:METADATA:businessObjects<br/>...:businessObjectsMap<br/>...:dynamicDAOMap:BO名大写")]
    A -.HTTP.-> X1["DSIS Config Service"]
    B -.HTTP.-> X2["Tenant Manager"]

    classDef db fill:#ffedd5,stroke:#ea580c
    classDef ext fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4 3
    class T1,T2,R1 db
    class X1,X2 ext
```

Redis 里还有 `DSPDMCache-Timestamp`、`DSPDMCache-IsSync` 两个键(`CacheSyncManager`),用于判断缓存是否新鲜:新鲜就跳过重建(日志 "DSPDM cache is fresh, skip init data cache")。

## 5. 一次请求的通用生命周期

请求先过 JAX-RS 过滤器,再进端点,端点里第一件事是 `getCurrentUserExecutionContext`(`BaseController`,`MainserviceImpl extends BaseController`)。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant F1 as RequestBodyVerifyFilter
    participant F2 as TenantFilter
    participant E as MainserviceImpl
    participant B as BaseController
    participant V as KeycloakJWTVerifier
    participant P as ApiPermissionsCache
    participant K as Keycloak
    participant S as Service / Delegate
    participant DB as Postgres

    C->>F1: HTTP 请求
    F1->>F1: GET / DELETE 跳过;JSON 体先 base64 解码(若带 X-Payload-Encoded-Type),再校验是合法 JSON,否则 400
    C->>F2: Authorization Bearer JWT
    F2->>F2: 路径以 home/ 开头则整体跳过;无 Bearer 则 403
    F2->>F2: 路径以 tenant 开头则跳过租户检查
    F2->>F2: 解析 token 取 tenantId,TenantUtils.haveAppPermission 不通过则 401
    F2->>E: 放行
    E->>B: getCurrentUserExecutionContext(请求类型 OPEN / VIEW / EDIT)
    B->>V: 仅当 is_security_enabled:本地验 RS256 签名、issuer、exp
    V->>K: 仅在 kid 未缓存时拉 realm 证书,之后用缓存公钥
    B->>B: 取 userName、subject、tokenId、tenantId、过期时间,建 ExecutionContext 与 TenantContext
    alt 请求类型不是 OPEN
        B->>P: 仅当 is_security_enabled:validateUserHasPermission
        P->>P: 先查内存缓存;SYSTEM_ADMIN 或匹配的权限即通过
        P->>K: 缓存未命中才向 Keycloak 取权限并刷新缓存
        P->>P: 仍无权限则 403;若无任何权限且 allow_read_record_permission_by_default 为真,则默认给 VIEW
        B->>B: LicenseManager.checkLicensedWellInDB,井数超额则抛异常。不依赖 is_security_enabled
    end
    B->>B: AuthSignatureVerifier.verify,受 is_entity_control_enabled 控制
    E->>S: 业务调用,ExecutionContext 贯穿
    S->>DB: 取连接后先 set_config app.current_tenant,再执行 SQL
    DB-->>E: 结果
    E-->>C: DSPDMResponse + CrossOriginHandlingFilter 加响应头
```

与上一版相比修正的地方:
1. **token 校验不是每请求调 Keycloak `userinfo`。** `validateAccessTokenFromHttpHeaders` 调的是 `KeycloakJWTVerifier.verifyToken`:用 `java-jwt` 本地验 RS256 签名、issuer 和过期,公钥按 `kid` 缓存。只有 kid 没缓存时才去 Keycloak 取 realm 证书。代码里另有一个会调 `userinfo` 的私有方法 `validateAccessToken`,但我在源码里没找到任何调用点,是死代码。
2. **整个 token 校验受 `is_security_enabled` 控制。** 关闭时根本不验签(本地 / CI 的 noauth 模式)。上一版只在权限检查那里提了这个开关。
3. **权限检查先查缓存,不是每次调 Keycloak。** 未命中才刷新;`SYSTEM_ADMIN` 通吃;无任何权限时,`allow_read_record_permission_by_default` 为真则默认给 `VIEW`。
4. **许可检查跟在权限检查之后,只对非 `OPEN` 请求执行**,且**不受 `is_security_enabled` 影响**(它写在 `validateApiPermissions` 里、安全开关判断块的外面)。
5. **补上了上一版漏掉的三个组件:**
   - `RequestBodyVerifyFilter`:非 GET / DELETE 的 JSON 请求先校验 JSON 合法;带 `X-Payload-Encoded-Type: base64` 时先解码(这与前端的 WAF 绕过规则配合,见 `/common/wafByPassRules`,具体关系未核对)。
   - `TenantFilter` 的两个豁免:`home/` 路径完全不验;`tenant` 路径不查租户。
   - `CrossOriginHandlingFilter`:响应过滤器,加跨域头。
6. **`AuthSignatureVerifier` 补上了含义:** 读 `X-PDM-Auth`(base64 的 `appId:时间戳`)与 `X-PDM-Signature`,时间偏差超过 60 秒拒绝,用 `SecretStoreUtils` 里该 appId 的密钥重算签名比较;通过则记下 `executorAppId`。没带这两个头时只读 `app-id` 头。`is_entity_control_enabled` 关闭、或"无限井数许可且 `skip_entity_control_for_unlimited`"时整段跳过。它用于识别调用的应用(与实体控制 / 许可配合),**不是用户认证**。
7. **时区:** `getTimezone` 直接返回服务器默认时区,不读请求头;请求里的 `timezone` 字段只在 `/save` 里校验格式。

`ApiPermission` 取值:`OPEN`(只验 token)、`VIEW`、`EDIT` 等;`UNSECURE_BO_NAMES` 里的 BO(如 `USER UNIT SETTINGS`)保存时只需 `OPEN`。

## 6. 数据读取流程(`POST /common`),带表 / 字段

```mermaid
flowchart TD
    A(["POST /common<br/>body: boName, language, timezone,<br/>criteriaFilters, select, orderBy,<br/>pagination, 子 / 父 BO, 单位策略"]) --> B["BusinessObjectBuilder.build<br/>BOQuery 转 BusinessObjectInfo"]
    B --> C["readMetadataMapForBOName<br/>取该 BO 的属性元数据"]
    C --> D["DTOHelper.convertDataTypeForFilters<br/>按 ATTRIBUTE_DATATYPE 转换过滤值类型"]
    D --> E["EntityControlHelper.apply"]
    E --> F["DynamicReadService.readWithDetails<br/>即 delegate.readComplex"]

    F --> G1{"isReadRecordsCount"}
    G1 -->|是| G2["count 查询"]
    G1 -->|否| G3
    G2 -->|count 大于 0| G3["readSimple<br/>拼 SELECT ... FROM entity WHERE ... ORDER BY ... 分页"]
    G3 --> H{"可选附加读取"}
    H --> H1["元数据<br/>BUSINESS_OBJECT_ATTR"]
    H --> H2["元数据约束<br/>BUS_OBJ_ATTR_UNIQ_CONSTRAINTS"]
    H --> H3["参考数据<br/>REFERENCE_BO_NAME 指向的表"]
    H --> H4["父 BO / 子 BO<br/>BUS_OBJ_RELATIONSHIP"]
    H1 & H2 & H3 & H4 --> I["UnitHelper<br/>按 unitPolicy 换算单位<br/>system / user / custom"]
    I --> J(["DSPDMResponse<br/>数据 PagedList + 元数据 + referenceData + dspdmUnits"])

    G3 -.-> T0[("业务表,数据模型库<br/>表名 = BUSINESS_OBJECT.ENTITY<br/>schema = SCHEMA_NAME<br/>字段 = BUSINESS_OBJECT_ATTR.ATTRIBUTE")]
    H1 -.从缓存.-> T1[("BUSINESS_OBJECT_ATTR<br/>BO_ATTR_NAME · BO_NAME · ATTRIBUTE<br/>ATTRIBUTE_DATATYPE · CONTROL_TYPE<br/>IS_MANDATORY · IS_PRIMARY_KEY<br/>IS_HIDDEN · IS_READ_ONLY · SEQUENCE_NUM<br/>REFERENCE_BO_NAME · REFERENCE_BO_ATTR_VALUE<br/>REFERENCE_BO_ATTR_LABEL · UNIT<br/>EXTENDED_BO_ATTR_NAME")]
    H4 -.从缓存.-> T2[("BUS_OBJ_RELATIONSHIP<br/>CHILD_BO_NAME · CHILD_BO_ATTR_NAME<br/>PARENT_BO_NAME · PARENT_BO_ATTR_NAME<br/>CONSTRAINT_NAME · CHILD_ORDER")]
    I -.内存.-> T3[("MSMHelper 单位缓存<br/>来自 units_db")]
    I -.-> T4[("USER_UNIT_SETTINGS<br/>UNIT_TEMPLATES<br/>UNIT_TEMPLATE_DETAILS<br/>USER_CURRENT_UNIT_TEMPLATES")]

    classDef db fill:#ffedd5,stroke:#ea580c
    class T0,T1,T2,T3,T4 db
```

要点:
- **元数据表在请求期不被直接查询**,而是读 `DynamicDAOFactory` 里的缓存(`MetadataCacheDAO`)。图中标"从缓存"的虚线表示数据来源表,不是请求期 SQL。
- **只有 `readSimple` 一定产生 SQL 访问业务表。** 业务表名取自 `BUSINESS_OBJECT.ENTITY`(DTO 里叫 `entityName`),不是 `BO_NAME`。
- 带 JOIN 的读走 `AbstractDynamicDAOImplForJoiningRead`(`BOQuery` 里的 `SimpleJoinClause` / `DynamicJoinClause`)。
- 单位换算表(`UNIT_TEMPLATES` 等)在服务库,单位本体在 `units_db`。

## 7. 数据写入流程(`POST /save`),带表 / 字段

```mermaid
flowchart TD
    A(["POST /save<br/>{ BO名: { language, timezone, ownerTenantId, data: [...] } }"]) --> B{"校验每个 BO"}
    B -->|"timezone 不是 GMT±hh:mm<br/>或 language 不是 en"| X1([400])
    B --> C{"BO 是设备规格 / 测量?<br/>IS_SPECIFICATION_CATALOG_TABLE<br/>IS_MEASUREMENT_CATALOG_TABLE"}
    C -->|是| C1["saveOrUpdateEquipment<br/>走设备分支"]
    C -->|否| D["FLOW UNIT 先 handlePayloadForFlowUnit"]
    D --> E["saveOrUpdateImpl"]
    E --> E1["权限:全是 UNSECURE BO 则 OPEN<br/>否则 EDIT"]
    E1 --> E2["recursiveDateUnitConverion<br/>把 dspdmUnits 换回存储单位"]
    E2 --> E3["new USER_PERFORMED_OPR DTO<br/>放入 ExecutionContext"]
    E3 --> E4["buildBONameAndBOListMapFromRequestJSON"]
    E4 --> E5{"verifyNoMetadataBusinessObjectExists"}
    E5 -->|"包含元数据 BO"| X2([拒绝<br/>元数据只能走 /metadata/write])
    E5 --> F["DynamicWriteService.saveOrUpdate<br/>delegate.saveOrUpdate"]

    F --> G["对每个 BO:<br/>EntityTypeDelegate.validateREntityTypeForSave"]
    G --> H{"BO 类型"}
    H -->|R AREA LEVEL / AREA| H1["AreaDelegate.saveAreaLevel / saveArea"]
    H -->|其他| H2["DynamicDAO.saveOrUpdate<br/>无主键则 INSERT 并取序列<br/>有主键则 UPDATE"]
    H1 --> I
    H2 --> I["saveOrUpdateChildrenOnly 递归保存子 BO"]
    I --> J{"有新增或更新?"}
    J -->|是| K["可选 readBack"]
    K --> L["保存 REPORTING ENTITY / REPORTING FACILITY"]
    L --> M["保存 USER PERFORMED OPR"]
    M --> N["保存 BUS OBJ ATTR CHANGE HISTORY<br/>写入 USER_PERFORMED_OPR_ID"]
    N --> O["createSearchIndexForSavedOrUpdatedRecord<br/>仅当 enterprise_search_enabled = false"]
    O --> P(["响应<br/>SaveResultDTO + readBack"])

    H2 -.INSERT/UPDATE.-> T0[("业务表,数据模型库<br/>主键序列 = BUSINESS_OBJECT.KEY_SEQ_NAME")]
    G -.读.-> T1[("R_ENTITY_TYPE<br/>R_ENTITY_TYPE_ID · ENTITY_TYPE<br/>DEFAULT_ATTRIBUTE_NAME")]
    L -.-> T2[("REPORTING_ENTITY<br/>REPORTING_FACILITY<br/>R_REPORTING_ENTITY_KIND<br/>R_REPORTING_FACILITY_KIND")]
    M -.INSERT.-> T3[("USER_PERFORMED_OPR 服务库<br/>USER_PERFORMED_OPR_ID<br/>R_BUSINESS_OBJECT_OPR_ID<br/>BO_NAME 多 BO 时只记第一个<br/>EFFECTED_ROWS_COUNT")]
    N -.INSERT.-> T4[("BUS_OBJ_ATTR_CHANGE_HISTORY 服务库<br/>USER_PERFORMED_OPR_ID · PK_ID<br/>OLD_VALUE · CHANGED_VALUE<br/>OPR_SEQUENCE_NUMBER<br/>其余列未核对")]
    O -.INSERT/UPDATE.-> T5[("BO_SEARCH 服务库<br/>BO_SEARCH_ID · BO_NAME<br/>PK_BO_ATTR_NAMES · PK_BO_ATTR_VALUES<br/>SEARCH_JSONB · OBJECT_JSONB")]
    M -.外键.-> T6[("R_BUSINESS_OBJECT_OPR<br/>OPERATION_SHORT_NAME · OPERATION_NAME")]

    classDef db fill:#ffedd5,stroke:#ea580c
    classDef bad fill:#fee2e2,stroke:#dc2626
    class T0,T1,T2,T3,T4,T5,T6 db
    class X1,X2 bad
```

要点:
- **操作类型**由 `BusinessObjectOperations` 枚举决定(SAVE_OPR、UPDATE_OPR、SAVE_AND_UPDATE_OPR 等),存进 `R_BUSINESS_OBJECT_OPR_ID`;混合保存时按"只更新 / 只新增"自动落到 UPDATE 或 SAVE。
- **审计日志(`USER_PERFORMED_OPR`、`BUS_OBJ_ATTR_CHANGE_HISTORY`)只在有变更时写**,且 `NO_CHANGE_TRACK_BO_NAMES` 里的 BO 不记(`BO_SEARCH`、变更历史本身、`R_BUSINESS_OBJECT_OPR`、`USER_PERFORMED_OPR`),避免递归。
- **搜索索引:** `enterprise_search_enabled=false` 时由本服务写 `BO_SEARCH`;受影响记录数大于 `max_batch_insert_size` 时放后台线程。为 `true` 时由外部 Enterprise Search 负责,本服务不写。
- **`/delete` 流程**对称:`delete` 先读 `R_REPORTING_ENTITY_KIND` / `R_REPORTING_FACILITY_KIND`,级联删除子 BO(`deleteImplChildrenOnlyWithCascade`),删 `BO_SEARCH` 行,再写操作日志;另有 `softDelete`。

## 8. 元数据变更流程(改结构),带表 / 字段

这是整个服务**最特殊**的一类操作:一次调用同时改"元数据表"和"物理表结构(DDL)"。以 `addCustomAttributes` 为例:

```mermaid
flowchart TD
    A(["POST /metadata/write/addCustomAttributes<br/>body: BO_NAME, BO_ATTR_NAME, ATTRIBUTE_DATATYPE ..."]) --> B["MetadataAttributeChangeRestServiceHelper<br/>校验"]
    B --> C["MetadataWriteService.addCustomAttributes"]
    C --> D["MetadataBOAttrWriteDelegate<br/>同时持有服务库和数据模型库两个连接"]
    D --> E["fillNextMaxBoAttrSequenceNumberIfRequired<br/>取该 BO 当前最大 SEQUENCE_NUM 加 1"]
    E --> F["写元数据<br/>INSERT BUSINESS_OBJECT_ATTR<br/>服务库连接"]
    F --> G["addPhysicalColumnInDatabaseTable<br/>ALTER TABLE ... ADD COLUMN<br/>数据模型库连接"]
    G --> H["trackChangeHistory<br/>记录元数据变更"]
    H --> I["响应<br/>缓存是否自动刷新未确认<br/>需要时调 /config/refreshMetadata"]
    I --> J([结束])

    F -.INSERT.-> T1[("BUSINESS_OBJECT_ATTR 服务库<br/>BUSINESS_OBJECT_ATTR_ID · BO_ATTR_NAME<br/>BO_NAME · ATTRIBUTE · ATTRIBUTE_DATATYPE<br/>IS_CUSTOM_ATTRIBUTE = true<br/>SEQUENCE_NUM · IS_MANDATORY · UNIT ...")]
    G -.DDL.-> T2[("业务物理表 数据模型库<br/>新增列 = ATTRIBUTE<br/>类型由 ATTRIBUTE_DATATYPE 映射")]
    H -.INSERT.-> T3[("USER_PERFORMED_OPR<br/>BUS_OBJ_ATTR_CHANGE_HISTORY<br/>operation = ADD_CUSTOM_ATTR_OPR")]

    classDef db fill:#ffedd5,stroke:#ea580c
    class T1,T2,T3 db
```

同组其他端点对应的表:

| 端点 | 元数据表(服务库) | 物理 DDL(数据模型库) |
|---|---|---|
| `introduceNewBusinessObjects` | 写 `BUSINESS_OBJECT`、`BUSINESS_OBJECT_ATTR` | `CREATE TABLE`(含序列) |
| `dropBusinessObjects` | 删上述两表对应行 | `DROP TABLE` |
| `addCustomAttributes` / `updateCustomAttributes` / `deleteCustomAttributes` | `BUSINESS_OBJECT_ATTR` | `ADD COLUMN` / 改类型 / `DROP COLUMN` |
| `addRelationships` / `dropRelationships` | `BUS_OBJ_RELATIONSHIP` | 外键约束 |
| `addUniqueConstraints` / `dropUniqueConstraints` | `BUS_OBJ_ATTR_UNIQ_CONSTRAINTS` | 唯一约束 |
| `addSearchIndexes` / `dropSearchIndexes` | `BUS_OBJ_ATTR_SEARCH_INDEXES` | `CREATE INDEX` |
| `addBusinessObjectGroups` | `BUSINESS_OBJECT_GROUP`、`R_GROUP_CATEGORY` | 无 |
| `generateMetadataForExistingTable` / `generateMetadataForAll` | 从物理库反向生成元数据 | 无(`...ForReverseEngineerMetadata`) |
| `.../equipmentSpec`、`.../equipmentMeas` 变体 | 设备 BO 专用 | 同上 |

> 元数据变更的"改元数据 + 改物理表"是否在**同一事务内原子提交**,我只看到两个连接被同时传入(`serviceDBConnection`、`dataModelDBConnection`),**没有确认跨库事务**。两个库是独立连接,失败回滚的行为需要实测。

## 9. 元数据表 ER 与字段

下图只含**本仓库 DTO 注解直接定义**的 6 张表(字段取自 `@DatabaseColumn`)。表间关系是**逻辑关联**(靠 `BO_NAME` / `BO_ATTR_NAME` 字符串),DTO 里没有声明外键,物理库是否建了外键**未核对**。

```mermaid
erDiagram
    BUSINESS_OBJECT ||--o{ BUSINESS_OBJECT_ATTR : "BO_NAME"
    BUSINESS_OBJECT ||--o{ BUS_OBJ_RELATIONSHIP : "CHILD_BO_NAME / PARENT_BO_NAME"
    BUSINESS_OBJECT_ATTR ||--o{ BUS_OBJ_ATTR_UNIQ_CONSTRAINTS : "BO_NAME + BO_ATTR_NAME"
    BUSINESS_OBJECT_ATTR ||--o{ BUS_OBJ_ATTR_SEARCH_INDEXES : "BO_NAME + BO_ATTR_NAME"
    BUSINESS_OBJECT_ATTR ||--o{ BUSINESS_OBJECT_ATTR_UNIT : "BO_NAME + BO_ATTR_NAME"

    BUSINESS_OBJECT {
        int BUSINESS_OBJECT_ID PK
        string BO_NAME
        string BO_DISPLAY_NAME
        string ENTITY "物理表名"
        string BO_DESC
        bool IS_ACTIVE
        bool IS_MASTER_DATA
        bool IS_METADATA_TABLE
        bool IS_OPERATIONAL_TABLE
        bool IS_REFERENCE_TABLE
        bool IS_RESULT_TABLE
        bool IS_SPECIFICATION_CATALOG_TABLE
        bool IS_MEASUREMENT_CATALOG_TABLE
        string SCHEMA_NAME
        string KEY_SEQ_NAME "主键序列"
        string ROW_CREATED_BY
        ts ROW_CREATED_DATE
        string ROW_CHANGED_BY
        ts ROW_CHANGED_DATE
    }
    BUSINESS_OBJECT_ATTR {
        int BUSINESS_OBJECT_ATTR_ID PK
        string BO_ATTR_NAME
        string BO_NAME
        string BO_DISPLAY_NAME
        string ATTRIBUTE "物理列名"
        string ATTRIBUTE_DATATYPE
        string ATTRIBUTE_DEFAULT
        string ATTRIBUTE_DESC
        string ATTRIBUTE_DISPLAYNAME
        string CONTROL_TYPE
        string ENTITY
        string HISTORY_ATTRIBUTE
        string HISTORY_TABLE
        bool IS_ACTIVE
        bool IS_HIDDEN
        bool IS_MANDATORY
        bool IS_PRIMARY_KEY
        bool IS_REFERENCE_IND
        bool IS_SORTABLE
        bool IS_UPLOAD_NEEDED
        bool IS_INTERNAL
        bool IS_READ_ONLY
        bool IS_CUSTOM_ATTRIBUTE
        string RELATED_BO_ATTR_NAME
        string REFERENCE_BO_NAME
        string REFERENCE_BO_ATTR_VALUE
        string REFERENCE_BO_ATTR_LABEL
        string EXTENDED_BO_ATTR_NAME
        string JSONB_REFERENCE_BO_NAME
        string PARAMETER_CODE
        string UNIT
        string SCHEMA_NAME
        int SEQUENCE_NUM
    }
    BUS_OBJ_RELATIONSHIP {
        int BUS_OBJ_RELATIONSHIP_ID PK
        string BUS_OBJ_RELATIONSHIP_NAME
        string CONSTRAINT_NAME
        string CHILD_BO_NAME
        string CHILD_BO_ATTR_NAME
        string PARENT_BO_NAME
        string PARENT_BO_ATTR_NAME
        bool IS_PRIMARY_KEY_RELATIONSHIP
        string CHILD_ENTITY_NAME
        string PARENT_ENTITY_NAME
        int CHILD_ORDER
    }
    BUS_OBJ_ATTR_UNIQ_CONSTRAINTS {
        int BUS_OBJ_ATTR_UNIQ_CONS_ID PK
        string ENTITY
        string ATTRIBUTE
        string CONSTRAINT_NAME
        bool IS_ACTIVE
        string BO_ATTR_NAME
        string BO_NAME
        bool VERIFY
    }
    BUS_OBJ_ATTR_SEARCH_INDEXES {
        int BUS_OBJ_ATTR_SEARCH_INDEX_ID PK
        string ENTITY
        string ATTRIBUTE
        string INDEX_NAME
        bool IS_ACTIVE
        string BO_ATTR_NAME
        string BO_NAME
    }
    BUSINESS_OBJECT_ATTR_UNIT {
        int BUSINESS_OBJECT_ATTR_UNIT_ID PK
        string BO_NAME
        string BO_ATTR_NAME
        string BO_ATTR_UNIT_ATTR_NAME "存单位的那一列"
        bool IS_ACTIVE
    }
```

### 9.1 运行期服务库表(字段只列代码里出现过的)

| 表 | 用途 | 已确认字段 | 依据 |
|---|---|---|---|
| `USER_PERFORMED_OPR` | 一次保存 / 元数据变更对应一行 | `USER_PERFORMED_OPR_ID`、`R_BUSINESS_OBJECT_OPR_ID`、`BO_NAME`、`EFFECTED_ROWS_COUNT` | `BusinessObjectWriteDelegateImpl.saveOrUpdate` |
| `BUS_OBJ_ATTR_CHANGE_HISTORY` | 逐字段变更 | `USER_PERFORMED_OPR_ID`、`PK_ID`、`OLD_VALUE`、`CHANGED_VALUE`、`OPR_SEQUENCE_NUMBER`;值长度上限 `MAX_SIZE_FOR_HISTORY_VALUE = 4000` | 常量类 |
| `R_BUSINESS_OBJECT_OPR` | 操作类型字典 | `OPERATION_SHORT_NAME`、`OPERATION_NAME` | 常量类 |
| `BO_SEARCH` | 本服务自建搜索索引 | `BO_SEARCH_ID`、`PK_BO_ATTR_NAMES`、`PK_BO_ATTR_VALUES`、`SEARCH_JSONB`、`OBJECT_JSONB`、`BO_NAME` | 常量类 |
| `UNIT_TEMPLATES` / `UNIT_TEMPLATE_DETAILS` | 用户单位模板 | `UNIT_TEMPLATE_ID`、`UNIT_TEMPLATE_NAME`、`IS_DEFAULT`、`UNIT_TEMPLATE_DETAIL_ID` | 常量类 |
| `USER_UNIT_SETTINGS`、`USER_CURRENT_UNIT_TEMPLATES` | 用户当前单位偏好 | `USER_UNIT_SETTING_ID`、`USER_NAME`、`USER_UNIT`、`USER_CURRENT_UNIT_ID` | 常量类 |
| `APPLIED_UNIT_TEMPLATE`、`APP_APPLIED_SYSTEM_PARM`、`SYSTEM_PARAMETER`、`SYSTEM_PARM_UNIT_SET`、`AVAILABLE_UNIT` | 系统级单位参数 | `SystemParamDAO` 里有原生 SQL,字段如 `system_parameter_id`、`parameter_name`、`parameter_code`、`is_active`、`is_default`、`unit_template_id`、`unit_label`、`base_unit_type_name` | `SystemParamDAO` |
| `USER_FAVORITE`、`R_FAVORITE_FUNCTION`、`USER_SEARCH_HISTORY`、`USER_RECENT`、`USER_RECENT_TABLES` | 用户偏好 | 未核对 | 仅在 `SERVICE_DB_BO_NAMES` |
| `BUSINESS_OBJECT_GROUP`、`R_GROUP_CATEGORY` | BO 分组 | `BUSINESS_OBJECT_GROUP_ID`、`R_GROUP_CATEGORY_ID`、`GROUP_CATEGORY_NAME`、`DISPLAY_NAME` | 常量类 |
| `R_SYSTEM_MESSAGES`、`SERVICE_LOG`、`DASHBOARD_TEMPLATE`、`PROCESS*`、`R_MODEL_*`、`R_PROCESS_*`、`RPEN_*` | 消息、日志、流程模型 | 未核对 | 仅在 `SERVICE_DB_BO_NAMES` |

### 9.2 业务域表(数据模型库,有代码引用的)

这些表的结构**不在本仓库**(由 `dspdm-data-model` + `dspdm-datamanager` 维护),这里只列代码中出现的 BO 与字段:

| 域 | BO 名 | 代码里出现的字段 | 出现位置 |
|---|---|---|---|
| 层级 | `HIERARCHY`、`HIERARCHY DESC`、`HIERARCHY LEVEL`、`R ORG UNIT TYPE`、`ORG UNIT` | `HIERARCHY_ID`、`HIERARCHY_NAME`、`HIERARCHY_DESC_ID`、`HIERARCHY_LEVEL_ID`、`R_ORG_UNIT_TYPE_ID`、`PARENT_HIERARCHY_DESC_ID`、`EFFECTIVE_DATE`、`EXPIRY_DATE`、`ORG_UNIT_NAME`、`ORG_UNIT_TYPE` | `MainserviceImpl` 层级端点、`HierarchyHelper` |
| 组织单元与对象的关联 | `FIELD ORG UNIT`、`FACILITY ORG UNIT`、`WELL ORG UNIT` | 与 `FIELD` / `FACILITY` / `WELL` 做 LEFT JOIN | `/hierarchy/{orgUnitId}/fields\|facilities\|wells` |
| 资产 | `WELL`、`FIELD`、`FACILITY`、`FLOW UNIT` | `WELL_ID`、`UWI`、`WELLBORE_ID`、`FACILITY_ID`、`FACILITY_NAME`、`FACILITY_TYPE_ID`、`PARENT_FACILITY_ID`、`FLOW_UNIT_ENTITY_TYPE`、`FLOW_UNIT_ENTITY_NAME` | `DSPDMConstants.BoAttrName` |
| 汇报实体 | `REPORTING ENTITY`、`REPORTING FACILITY`、`R REPORTING ENTITY KIND`、`R REPORTING FACILITY KIND` | `REPORTING_ENTITY_KIND`、`ASSOCIATED_OBJECT_ID`、`ASSOCIATED_OBJECT_NAME`、`START_DATE` | 保存时自动维护 |
| 实体类型 | `R ENTITY TYPE` | `R_ENTITY_TYPE_ID`、`ENTITY_TYPE`、`ENTITY_ID`、`ENTITY_NAME`、`DEFAULT_ATTRIBUTE_NAME` | `validateREntityTypeForSave` |
| 区域 | `R AREA LEVEL`、`AREA` | `R_AREA_LEVEL_ID`、`PARENT_AREA_ID`、`AREA_ID` | `AreaDelegateImpl` |
| 设备 | `EQUIPMENT SPEC`、`EQUIPMENT MEAS`、`R EQUIPMENT SPEC`、`R EQUIPMENT MEASUREMENT`、`EQUIPMENT MEASUREMENT TAGS` | 动态扩展,约定后缀 ` SPEC` / ` MEAS` | `EquipmentHelper` |
| 生产 | `WELL VOL DAILY` 等 | `VOLUME_DATE`、`BOE_VOLUME` | `/custom/production/*` |

## 10. 层级接口怎么用这些表

```mermaid
flowchart LR
    H1["/hierarchy/names"] --> T1[("HIERARCHY<br/>HIERARCHY_ID · HIERARCHY_NAME")]
    H2["/hierarchy/{id}/dates"] --> T2[("HIERARCHY_DESC<br/>EFFECTIVE_DATE · EXPIRY_DATE")]
    H3["/hierarchy/{id}/structure<br/>/hierarchy/node/{descId}"] --> T2
    H3 --> T3[("HIERARCHY_LEVEL")]
    H4["/hierarchy/{orgUnitId}/fields"] --> T4[("FIELD_ORG_UNIT")]
    T4 -->|LEFT JOIN| T5[("FIELD")]
    H5["/hierarchy/{orgUnitId}/facilities"] --> T6[("FACILITY_ORG_UNIT")]
    T6 -->|LEFT JOIN| T7[("FACILITY")]
    H6["/hierarchy/{orgUnitId}/wells"] --> T8[("WELL_ORG_UNIT")]
    T8 -->|JOIN| T9[("FIELD_ORG_UNIT")]
    T8 -->|JOIN| T10[("WELL")]
    H7["POST / DELETE /hierarchy 及 /hierarchy/{id}<br/>方法未逐个核对"] --> T1
    H7 --> T2
    H7 --> T3

    classDef db fill:#ffedd5,stroke:#ea580c
    class T1,T2,T3,T4,T5,T6,T7,T8,T9,T10 db
```

`HierarchyBuilder` / `HierarchyHelper` 负责拼层级树,`HIERARCHY_DESC.PARENT_HIERARCHY_DESC_ID` 是父子关系字段;删除 `HIERARCHY_DESC` 时代码会联动处理 `HIERARCHY_LEVEL`(`MainserviceImpl` 第 1248–1360 行附近)。树的具体拼装逻辑未逐行核对。JOIN 细节来自 `MainserviceImpl` 第 700–1070 行附近的 `SimpleJoinClause`,字段级 ON 条件**未逐个核对**。

## 11. 导入 / 导出流程

```mermaid
flowchart TD
    A(["POST /import<br/>multipart: Excel + 参数"]) --> B["ExcelImportJoinUtil.read<br/>按 BUSINESS_OBJECT_ATTR 元数据解析每个 sheet"]
    B --> C["得到 BulkImportResponseDTO<br/>parsedValues / invalidValues"]
    C --> D["UnitHelper 把 Excel 单位换算到存储单位"]
    D --> E["DTOHelper.convertTimezoneForImportedData"]
    E --> F{"BO 是设备规格 / 测量?"}
    F -->|是| F1["EquipmentHelper 设备导入"]
    F -->|否| G["DynamicWriteService.saveOrUpdate<br/>即第 7 节写入流程"]
    F1 --> G
    G --> H(["响应:成功 / 无效条数"])

    P(["POST /parse<br/>/parse/boNames /parse/bulk"]) -.只解析不入库.-> B
    X(["POST /export<br/>GET /export/{boName}"]) --> X1["读 /common 同一条路径<br/>ExcelExportUtil 生成 xlsx"]
    X1 --> X2(["文件流"])

    B -.读元数据.-> T1[("BUSINESS_OBJECT_ATTR<br/>IS_UPLOAD_NEEDED · ATTRIBUTE_DATATYPE<br/>IS_MANDATORY · REFERENCE_BO_NAME")]
    G -.-> T2[("业务表 + 审计表<br/>同第 7 节")]

    classDef db fill:#ffedd5,stroke:#ea580c
    class T1,T2 db
```

`IS_UPLOAD_NEEDED` 决定该列是否出现在导入模板里(字段名与 `BusinessObjectAttributeDTO` 一致,具体使用点未逐个核对)。导入的 `/parse` 与 `/import` 差别是前者不入库。

## 12. 外部依赖一览

| 依赖 | 用途 | 配置键 / 位置 | 在本服务里的行为 |
|---|---|---|---|
| PostgreSQL 数据模型库 | 业务数据 | `data_model_db_jdbc_url`、连接池 5–50、查询超时 30 秒 | 每连接 `set_config('app.current_tenant', …)` |
| PostgreSQL 服务库 | 元数据、日志、搜索、用户设置 | `service_db_jdbc_url`、连接池 10–50 | 同上 |
| PostgreSQL `units_db` | 单位本体 | `unit_jdbc_url` | 启动时整体读入 `MSMHelper` 内存 |
| Redis 集群(3 节点) | 元数据缓存、参考数据缓存 | `redis_cluster`(如 localhost:6379–6381)、`redis_cache_enabled` | key 前缀 `env:tenantId:METADATA:` |
| Keycloak | 取签名公钥、取 API 权限 | `KeyCloakPathUtils`、`is_security_enabled` | 本地验签(公钥按 kid 缓存);`ApiPermissionsCache` 缓存权限,未命中才调用 |
| DSIS Config Service | 配置源 | `DSIS_CONF_URL` | 启动 `loadConfig`;`/config/refreshDSISConfig` 重读 |
| Tenant Manager | 租户列表、服务注册 | `tenant_manager_url`、`tenant_service_*` | 启动注册;`TenantFilter` 用它判断租户是否有应用权限 |
| dspdm-notifications | 增量爬取通知 | `dspdm_notification_produce_url` | 见发现 1 |
| Kafka(Confluent Cloud) | 跨服务消息 | `kafka_bootstrap_servers`、`kafka_topic`;`KafkaProducerService`、`WebSocketKafkaBridge` | 启动时发测试消息;其余使用点未追 |
| LMK License | 许可 | `LMKLicenseManagerImpl` | 每个非 OPEN 请求检查"许可井数是否超额" |

## 13. 发现与风险

1. **`NotificationUtils` 看起来没有被任何地方调用。** `NotificationPublisher.publishNotification` 会 POST 变更通知给 `dspdm-notifications`(字段:`projectName`、`entityName`(取 `BUSINESS_OBJECT.ENTITY` 小写)、`eventType`(CREATE/UPDATE/DELETE)、`transactionDate`、主键值 map、VDB 版本等)。但我在整个仓库搜 `NotificationUtils.` 与 `addNotification(`,**除通知包自身外没有调用点**。`/save` 流程里改用 `enterprise_search_enabled` 开关写 `BO_SEARCH`。结论:仓库地图文档里"PDM365 API 调用 `dspdm-notifications`"这条链,**至少不在本服务的保存路径里**。可能是历史遗留,或调用在别的仓库。需要问团队确认。
2. **元数据变更的跨库原子性未确认。** 第 8 节:元数据写服务库、DDL 改数据模型库,两个连接。若 DDL 成功而元数据提交失败(或反之),两边会不一致。`/config/validateMetadata` 的存在说明团队也有这类不一致需要检查。
3. **`/save` 对元数据 BO 的保护靠名字白名单。** `verifyNoMetadataBusinessObjectExists` 在 `!isVerifiedIuputData` 时才检查(`isVerifiedIuputData` 为 true 来自批量导入已校验路径)。任何绕过该标志的新入口都可能让调用方直接改元数据。
4. **租户隔离依赖数据库侧 RLS,本仓库看不到策略。** 代码只设置会话变量 `app.current_tenant`。若连接池复用连接且 `set_config(..., false)` 是会话级而非事务级,**必须保证每次取连接都重新设置**——代码确实在 `DataModelDataSourceImpl` / `ServiceDBDataSourceImpl` 里每次取连接时设置,这一点是对的,但 RLS 策略是否启用要到库里确认。
5. **`use_shared_metadata` 默认 `true`**(`ConfigProperties` 第 67 行):所有租户共用一份元数据缓存。租户 A 加的自定义属性(`IS_CUSTOM_ATTRIBUTE`)对租户 B 也可见,物理列也是共享表里的列。这是否符合预期取决于部署模式,需要确认。
6. **审计日志只记第一个 BO 名。** 一次 `/save` 带多个 BO 时,`USER_PERFORMED_OPR.BO_NAME` 只写 `keySet().toArray()[0]`;代码注释写明依据是"多 BO 请求概率只有约 5–7%"。查审计时要知道这点。
7. **有大量巨型类。** `MainserviceImpl` 约 7700 行 128 个端点、`AbstractDynamicDAOImplForJoiningRead` 约 3800 行,改动前先确认是否有测试覆盖(`AGENTS.md` 说大多数测试需要共享 Postgres/Redis 且默认配置会失败)。
8. **启动依赖外部服务较多。** DSIS 配置、Tenant Manager、Redis、两个 Postgres 缺一不可;本地绕过方法见 `AGENTS.md` 的 `PropertySource.FILE` 说明。

## 14. 未确认事项

- 业务域表(WELL、FACILITY 等)的完整列定义:不在本仓库。
- `USER_PERFORMED_OPR`、`BUS_OBJ_ATTR_CHANGE_HISTORY`、`BO_SEARCH` 的完整列:代码里只有部分常量;`BUS_OBJ_ATTR_CHANGE_HISTORY` 是否还有 `BO_NAME`、`BO_ATTR_NAME`、`ENTITY` 列未确认。
- 服务库里的元数据表是否真的建了物理外键。
- RLS 策略是否启用,以及作用于哪些表。
- `RequestBodyVerifyFilter`、`AuthSignatureVerifier` 的具体校验规则(只确认它们在链路中)。
- Kafka 的生产 / 消费使用点(`KafkaProducerService`、`WebSocketKafkaBridge`);`SearchRestServiceImpl` 与 DSIS 爬取的完整流程。
- `MetadataChangeRestServiceImpl` 里 `introduceNewBusinessObjects` 的建表 DDL 细节(只读了 `addCustomAttributes`)。
- `enterprise_search_enabled=true` 时,`MainserviceImpl` 第 7555 行附近的分支行为。
- 前面仓库地图文档里 `-Drevision=26.2.00-SNAPSHOT`、端口 8080 等运行参数,本次未对照。

## 15. 问答

### Q1. 文档写在哪里?

本文件:`oil-field-know-all/project-memory/dspdm/dspdm-services-analysis.md`。与仓库地图文档 [dspdm-repositories-framework.md](pdm-框架结构-dspdm-repositories-framework.md) 同目录。

### Q2. "元数据驱动"是什么意思?

**业务对象长什么样,不写在 Java 代码里,而是存在数据库的表里。** 代码只有一套通用逻辑,运行时先读这些描述,再决定怎么查、怎么写。

| | 传统做法(每张表手写) | 元数据驱动(本服务) |
|---|---|---|
| 代码 | 每个对象一套 DAO、Service、接口 | 一个通用 DAO、一个 `POST /common` |
| 区分对象 | 不同的接口路径 | 请求里的 `boName` |
| 加字段 | 改实体类、DAO、接口,重新发版 | 往元数据表加几行 |

"WELL 是什么"存在服务库的元数据表里:

| 元数据表 | 描述什么 | 关键字段 |
|---|---|---|
| `BUSINESS_OBJECT` | 有哪些业务对象 | `BO_NAME`、`ENTITY`(物理表名)、`KEY_SEQ_NAME`(主键序列) |
| `BUSINESS_OBJECT_ATTR` | 每个对象有哪些属性 | `ATTRIBUTE`(物理列名)、`ATTRIBUTE_DATATYPE`、`IS_MANDATORY`、`IS_PRIMARY_KEY`、`REFERENCE_BO_NAME` |
| `BUS_OBJ_RELATIONSHIP` | 父子关系 | `CHILD_BO_NAME`、`PARENT_BO_NAME` |
| `BUS_OBJ_ATTR_UNIQ_CONSTRAINTS` | 唯一约束 | `CONSTRAINT_NAME`、`BO_ATTR_NAME` |
| `BUS_OBJ_ATTR_SEARCH_INDEXES` | 搜索索引 | `INDEX_NAME`、`BO_ATTR_NAME` |

一次读请求(`{"boName": "WELL", ...}`)的处理:

1. 从元数据查到 WELL 对应的物理表 `ENTITY` 和列。
2. 按 `ATTRIBUTE_DATATYPE` 把过滤值转成正确类型。
3. 按元数据拼 `SELECT ... FROM <ENTITY> WHERE ...`。
4. 按 `REFERENCE_BO_NAME` 读参考数据,按 `BUS_OBJ_RELATIONSHIP` 读父子对象。

元数据在启动时一次性加载进缓存,运行时不会每次请求都查元数据表(见第 4、6 节)。

**好处:**
- 加新对象或新字段,往往不用改代码、不用发版。
- 前端可读元数据决定显示哪些列、用什么控件(`CONTROL_TYPE`)。
- 导入、导出、审计、单位换算对所有对象只写一次。

**代价:**
- 逻辑集中在巨型类里,如 `AbstractDynamicDAOImplForJoiningRead` 约 3800 行。
- 元数据与物理表可能不一致,所以有 `/config/validateMetadata`。
- 改元数据后要刷新缓存(`/config/refreshMetadata`)。
- 想知道某接口执行了什么 SQL,要结合数据库里的元数据行才能看清。

仓库 `AGENTS.md` 的约定与此一致:新业务逻辑优先走通用 DAO,不要为某张表新写 DAO。

### Q3. 这样的元数据是面向对象吗?

**不是。** 名字里的 "Business Object"(BO)容易让人这样理解,但这里的 BO 就是**一张表加它的列描述**。它是表驱动、关系型的。

| 面向对象的特征                    | 本服务的实际情况                                                               |
| -------------------------- | ---------------------------------------------------------------------- |
| 每个概念一个类(`Well`、`Facility`) | 没有。所有业务数据用同一个通用容器 `DynamicDTO`,按字段名存取值(`get("字段名")`、`put(...)`),类似 Map |
| 对象带行为(方法)                  | 没有。元数据只描述结构                                                            |
| 继承、多态                      | 没有。`BUSINESS_OBJECT` 表里没有"父类"字段                                        |
| 封装                         | 没有。约束靠元数据声明(`IS_MANDATORY`、唯一约束等)                                      |
| 对象间引用                      | 有,但是关系型的。`BUS_OBJ_RELATIONSHIP` 记录父表字段对应子表字段,即外键                       |

`BUSINESS_OBJECT.ENTITY` 直接指向物理表名,`BUSINESS_OBJECT_ATTR.ATTRIBUTE` 直接指向物理列名。

**"元数据驱动"和"面向对象"是两个维度:**
- 元数据驱动:结构信息放在数据里还是代码里。
- 面向对象:代码怎么组织,有没有类、继承、封装。

本服务的 Java 代码有类(DAO、Delegate、Service),但那是技术分层,不是用类建模业务对象。业务对象本身没有对应的类。

**与熟悉概念的对应:**

| 这里的叫法 | 更接近 |
|---|---|
| `BUSINESS_OBJECT` | 表的目录(类似 `information_schema.tables`) |
| `BUSINESS_OBJECT_ATTR` | 列的目录(类似 `information_schema.columns`,多了控件类型、参考数据、单位等扩展信息) |
| `DynamicDTO` | 一行数据,带上它所属的 BO 名 |

元数据里不少字段(`CONTROL_TYPE`、`IS_HIDDEN`、`IS_READ_ONLY`)是给前端用的显示配置,所以它不只描述数据库结构,还带一部分界面配置。
