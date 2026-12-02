# project-memory

Rolling, append-friendly memory files an AI assistant should read at the start of a session and update at the end.

按项目分子目录存放;跨项目的通用记忆文件留在本目录根部。

## 通用记忆(本目录根部)

- [architecture-memory.md](architecture-memory.md) / [business-memory.md](business-memory.md) / [coding-memory.md](coding-memory.md) / [bug-memory.md](bug-memory.md) / [feature-memory.md](feature-memory.md) / [timeline.md](timeline.md):滚动式项目记忆
- [long-term-maintenance-register.md](long-term-maintenance-register.md):长期维护项目与文档地址台账(OILFieldKnow / corePracticePerson / AutoUITest 与长期目标)

## bulk-import(微前端)

- [bulk-import/bulk-import-architecture.md](bulk-import/bulk-import-architecture.md):架构说明(Module Federation remote、child MFE 信息链路、NgRx 数据流、构建部署与已知问题)
- [bulk-import/bulk-import-load-child-mfe-list.md](bulk-import/bulk-import-load-child-mfe-list.md):子 MFE(PDM)解析逻辑(远程 reg_app.json → 本地 MFE_APP_CONFIG → 默认值三级兜底、MfeInfoService、时序图)
- [bulk-import/bulk-import-pdm-resource-loading.md](bulk-import/bulk-import-pdm-resource-loading.md):加载 PDM 配置与资源(reg_app 注册、initializeApp$ 流程、appConfigurationsMap 使用、注意事项)
- [bulk-import/wim-bulk-import-mfe-loading.md](bulk-import/wim-bulk-import-mfe-loading.md):WIM 宿主侧加载 bulk-import 远程模块流程(MfeConfigService、reg_app.json → route-configs → remoteEntry、已知问题)

## Config Manager MCP

- [config-manager-mcp/config-manager-mcp-overview.md](config-manager-mcp/config-manager-mcp-overview.md):结构化速览(解决什么问题 / 工具 / 理念 / 原理 / 步骤)
- [config-manager-mcp/config-manager-mcp-architecture-zh.md](config-manager-mcp/config-manager-mcp-architecture-zh.md):详细文档(中文;6 个业务工具、鉴权与安全、DSIS 应用复制等)
- [config-manager-mcp/config-manager-mcp-architecture.md](config-manager-mcp/config-manager-mcp-architecture.md):detailed documentation(英文版)
- [config-manager-mcp/config-manager-mcp-new-application-flow.md](config-manager-mcp/config-manager-mcp-new-application-flow.md):新建 DFS Application 的流程图与各阶段必需信息(DSIS 配置 → UI 元数据 → 租户 onboarding/initialize)

## DSPDM

- [dspdm/dspdm-repositories-framework.md](dspdm/dspdm-repositories-framework.md):11 个 GitLab 仓库的分组框架图(数据模型 / 后端服务 / 安全 / 前端 / 文档工具)、各仓库职责与依据等级、与 WPO 和 MCP 的关系
- [dspdm/dspdm-services-analysis.md](dspdm/dspdm-services-analysis.md):DSPDM 服务分析

## DFS / Harmony

- [dfs-harmony/dfs-dojo-armour-overview.md](dfs-harmony/dfs-dojo-armour-overview.md):项目介绍与能力地图(画布 + 组件 + AI 操作画布,WPO Agent 想法的参考实现)
- [dfs-harmony/dfs-ai-assistant-overview.md](dfs-harmony/dfs-ai-assistant-overview.md):项目说明(Harmony 迁移后做什么;README 与现状的出入)
- [dfs-harmony/subsurface-studio-harmony-showcase.md](dfs-harmony/subsurface-studio-harmony-showcase.md):Harmony 扩展的完整示例(视图 + 多 Agent + 组件 + 工作流 + MCP),及其与 Agent 化/UI 自动执行分析的对应

## corePracticePerson / react-app

- [core-practice-person/system-whole-person-react-app-overview.md](core-practice-person/system-whole-person-react-app-overview.md):项目介绍(个人工作台 + AI-first 文档规则 + LangGraph 需求→代码流水线)

## 相关

- [../requirement-ideas/wpo-prodoptimization-mcp-opportunity.md](../requirement-ideas/wpo-prodoptimization-mcp-opportunity.md):WPO ProdOptimization 服务能做什么 MCP(原索引误列于此,文件实际在 requirement-ideas/)
