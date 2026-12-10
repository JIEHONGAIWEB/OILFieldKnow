# WSO 模块分析文档

目录：`2-backend-serves/wpo_workflows-master/surveillance/wso/`

> 说明：WSO 推测为 Well Surveillance & Optimization（井监测与优化）。依据是代码中的 `get_workflow_type_id_for_config(name="WSO")` 和 `wf_config_status_wso_well`，没有文档可核对。

## 1. 总体定位

WSO 做的是**已校准模型上的日常==🟠分析和优化==**，与 WPE 分工不同：

- **WPE**（`surveillance/wpe/WPEScript.py`）：用单井测试数据校准 NETool 模型，产出 `WPE_RESULTS`（匹配后的 GOR、WC、TM、PWF、降效系数等）。
- **WSO**（本目录）：读取 WPE 的校准结果和实时数据，用模型做分析和优化。
  - **Well Analysis（井分析）**：==🟠用实时数据跑 VLP-IPR 和模拟，算模型 KPI、判断是否有优化机会、生成诊断==。
  - **Well Optimization（井优化）**：==🟠对 WHP、ESP 频率、气举注入量等做敏感性分析，计算增产机会==。
  - **SRP 抽油机井**：对示功图（dynacard）做分析，得出泵充满度、效率、杆应力、扭矩等。

## 2. 文件清单

| 文件 | 作用 |
|---|---|
| `WPOCommon.py`（约 6300 行） | 核心流程：分析、优化、KPI、结果生成、配置读取、测试数据查询 |
| `SRPCommon.py`（约 2200 行） | 抽油机井（SRP）示功图分析 |
| `WPOConfig.py` | 配置合并（默认值、全局、举升方式、单井） |
| `WPOConst.py` | 常量：工作流名、举升方式、配置键名、默认值、格式串 |
| `WPOQuery.py` | 查询参数（通过 `boName` 查业务对象，如 WELL、WELL PROD METHOD HISTORY） |
| `UnitConverter.py` | 流量、压力、温度、深度、GOR、PI、功率等的单位换算 |

## 3. 入口脚本（`wpo_workflows-master/` 根目录）

| 入口 | 调用 |
|---|---|
| `analysis.py` | `single_well_analysis` |
| `opt.py` | `single_well_optimization` |
| `srp_calc.py` | `srp_dynacard_analysis` |

工作流名称常量：`WPO_WELL_ANALYSIS`、`WPO_MODEL_KPI`、`WPO_WELL_OPTIMIZATION`。

## 4. 井分析流程（`single_well_analysis`）

1. 跳过没有生产方式或井类别的井；`set_well_info` 取井信息。
2. `set_netool_model` 找模型文件，没有就跳过。
3. 按举升方式（ESP / 自喷 / 气举）合并配置：全局配置、举升方式配置、单井配置（后者覆盖前者）。
4. `set_realtime_data`：取实时数据。
5. `set_wpe_results`：取 WPE 校准结果，并用最新一次井测的液量/气量、含水、GOR/WGR 更新。
6. 气举井：比较 WPE 校准日期与上次井分析日期，取较新的降效系数。
7. `set_model_data`：读取模型数据（Pb 等）。
8. `well_analysis_qaqc`：校验实时数据和生产数据，不通过则记日志并跳过。
9. 非自喷井：`save_and_set_equipment`，保存并设置设备数据（ESP 泵、气举阀），有问题则跳过。
10. `set_well_analysis_simulation_param` 加 `calculate_vlp_ipr`，运行两次，第一次先得到 AOF（无阻流量）。无解则跳过。
11. `calculate_simulation`：模拟计算。气举井另算固定压力的多点情形和气举性能曲线（`get_opt_gas_inj_rate`）。
12. `well_analysis`：算模型 KPI，判断是否存在优化机会（`Opportunity_Flag`），写入诊断。
13. 结果经 `post_data` 写回各 REST 路由：
    - 通用：结果、参数、PVD、VLP-IPR、模型质量
    - ESP：工作点、泵曲线
    - 气举：气举阀参数、气举性能曲线、最优点

### 模型 KPI 与机会判定（`well_analysis`）

- 模型 KPI 按举升方式计算：ESP 用 `calculate_model_kpi_esp`，气举用 `calculate_model_kpi_gl`，其余用 `calculate_model_kpi_by_rate`。KPI 越大偏差越大。
- KPI 大于配置阈值（`wf_config_model_kpi_global`，默认 2，即 Good）时，判定无机会，并可告警。
- 油井还按配置检查含水上限（默认 90%）、液量上限（默认 1500 stb/d）、最小井底流压（默认 500 / 250 psi）。每项各有监测（surv）和优化（opt）开关，监测告警和排除机会可分别启用。

## 5. 井优化流程（`single_well_optimization`）

1. 前置条件：上一次井分析必须存在，`IS_OPPORTUNITY` 为真，并且分析日期是**昨天**（Asia/Kolkata 时区），否则跳过。
2. 读取配置、实时数据、模型数据。按井型和举升方式补充 WPE 参数：
   - 气井：C、N、WGR、CGR
   - 气举：降效系数
   - ESP：TM_UPPER、PWF_UPPER
3. `well_optimization_qaqc`，不通过则跳过。
4. 跑 VLP-IPR 得到 AOF。
5. `sensitivity_analysis`：
   - WHP 序列：由流线压力 FLP 加配置的最小/最大值、步长生成
   - ESP 频率序列：由最小/最大频率、步长生成
   - 气举：注入量序列
6. `calculate_opportunity`：对所有敏感性结果做约束校验，选出可行的增产方案。
   - ESP：电机电流和负载、自由气（GVF）、最低井底流压、是否有变频器
   - 油井：增油量下限（默认 50 stb/d），气井：增气量下限
   - 通用：含水、泡点（Pb）
7. 生成并写回优化机会结果，气举井另写气举性能曲线。变更建议使用 `FMT_WHP_CHANGE`、`FMT_FREQ_CHANGE`、`FMT_GLIR_CHANGE` 等模板，例如 “Change WHP from X bar to Y bar”。

## 6. SRP 示功图分析（`SRPCommon.srp_dynacard_analysis`）

- **输入**：杆柱数据（等级、直径、深度）、泵深、冲次 SPM、PVT（含 API 度）、地面示功图（载荷和位移）。
- **前处理**：噪声滤波、谐波滤波、重采样（`resample_card_to_NT`，含 Hampel 滤波）、示功图拐点识别（`find_corners`）、合并过短杆段（`merge_short_sections`）。
- **物理计算**：
  - 杆柱重量、浮力折算、杆中声速
  - 流体粘度关联式：稠油、死油、饱和和未饱和
  - 摩擦：Chen Fanning 摩擦因子，层流/湍流修正，Womersley 数
  - 阻尼迭代：`iterate_tapered_damping`
  - 变截面杆的井下示功图求解：`solve_downhole_tapered`
- **输出**（`genenrate_results`，方法名拼写即如此）：
  - 地面和井下示功图
  - 泵充满度、泵效、漏失、理论产液量
  - 泵入口/出口压力（PIP、PDP）、泵上液面
  - 抽油杆应力及其占许用应力的百分比
  - 各类功率（光杆、水力）、举升效率
  - 减速箱和曲柄扭矩、API 扭矩百分比、最优曲柄平衡
  - 峰值光杆载荷、占额定值的百分比

## 7. 配置体系

- 配置键按 `wf_config_<项目>_<global|well>` 命名，例如：
  - `wf_config_whp_min_global`
  - `wf_config_freq_min_global`
  - `wf_config_bhp_min_well`
  - `wf_config_motor_load_max_well`
  - `wf_config_gvf_maxtolerance_well`
- 合并顺序：全局，加举升方式，加单井，后者覆盖前者（`set_user_config_from_db`）。
- 许多功能同时有 `_surv`（监测告警）和 `_opt`（优化约束）两个开关。
- 默认值在 `WPOConst.py` 的 `WF_CONFIG_DEFAULT_VALUE_*`，`WPOConfig.py` 里还有一套旧的硬编码默认值，部分已被注释。

## 8. 代码观察

- 单位混用：模型内部为 SI（Pa、Sm3/s），配置和实时数据为英制（psi、stb/d），代码中有大量来回转换，容易出错。
- `sensitivity_analysis` 里 WHP 序列先后算了两遍，后一段（“new logic”）覆盖前一段。前一段的逻辑已无效，还留着一句疑问注释。
- `calculate_opportunity` 中的 `freq_upper` 等变量只在 ESP 分支定义，Dual ESP 分支引用它们会出错。已在第 9.10 节核对：入口目前不处理 Dual ESP，所以暂未触发。
- `WPOConst.py` 里 `WELL_CLASS_OIL = "OI"`、`WELL_CLASS_GAS = "GA"`，但 `well_analysis` 注释里用的是 `"OIL"`/`"GAS"`，这与 WPE 脚本中的井型写法是两套，跨模块比较时要注意。
- `SRPCommon.srp_dynacard_analysis` 里有硬编码的占位值（含水 0.3、GOR 50、储层温度 100、泵深 710 ft），真实数据读取被注释掉。目前的粘度和流体密度并不来自实际井测数据，结果可信度需要核实。
- 优化只处理“昨天”的分析结果，隔天未跑分析的井会被跳过。
- 异常处理为通用 `except Exception`，错误写入 `post_workflow_log` 后返回 False，不会中断批量处理。
- `WPOCommon.py` 的详细分析见第 9 节。`SRPCommon.py` 的数值求解部分只是浏览，没有逐行核对。

## 9. WPOCommon.py 详细分析

文件约 6300 行，所有函数共用一个 `data_dict`，各函数往里写键，后一步读前一步写的键。下面按处理阶段说明。

### 9.1 data_dict 主要键

| 键 | 来源 | 内容 |
|---|---|---|
| `WELL_INFO` | `set_well_info` | 井 ID、井名、UWI、生产方式、井类别、是否在流动（FLOWING_STATUS）、模型路径、设备 ID |
| `REALTIME_DATA` | `set_realtime_data` | 昨日均值：WHP、WHT、FLP、CHP、PIP/PDP（上、下泵）、频率、GLIR、GLIP，及各自的标准差、最大、最小值（psi、F、Hz 等英制） |
| `WPE_RESULTS` | `set_wpe_results` | WPE 校准结果：WCT、GOR、ResPres、PI、Pb、PWF、TM、WGR、CGR、C、N、流型关联式、降效系数、校准日期 |
| `WELL_ANA_RESULTS` | `set_well_analysis_results` | 上一次井分析的结果（含 `IS_OPPORTUNITY`、日期） |
| `MODEL_DATA` | `set_model_data` | 从 NETool 模型读出的数据：段索引、泵/阀信息、Pb、TM、流型等 |
| `PRODUCTION_DATA` | `check_production_data` | 经 QAQC 补全后的生产参数 |
| `Config` | `set_user_config_from_db` | 合并后的配置（`USER_DEFINED_VALUE`） |
| `SIMULATION_PARAM` | `set_well_*_simulation_param` | 传给 NETool 的参数，SI 单位 |
| `VLP_IPR_DATA` | `calculate_vlp_ipr` | VLP、IPR 曲线、工作点 `op`、`HAS_SOLUTION_POINT` |
| `CALCULATE_DATA` | `calculate_simulation` | 模拟结果：压力、产量、泵、电机、气举阀 |
| `PVD_DATA`、`DETAILED_DATA`、`ANNULUS_DATA`、`PUMP_CURVE_DATA` | `calculate_simulation` | 压力-深度剖面、环空压力、泵曲线 |
| `QAQC_FLAG` | QAQC 函数 | 实时数据、生产数据、敏感性分析是否通过 |
| `WELL_DIAGNOSTICS` | `well_analysis` | 各类告警（-1 表示告警） |

### 9.2 数据准备阶段

- **`get_well_list`**：通过 PDM 读取所有井（井、生产方式历史、生产方式表联查），返回井列表，可按字段过滤。
- **`set_well_info`**：取最新的井状态：Flowing Status（是否流动）和 Product Type（Gas 为气井，其余按油井）。
- **`set_equipment` / `get_well_equipment`**：按生产方式查设备（ESP；气举的 IPO、PPO、Orifice Valve），按安装深度排序，ESP 取前两台为上泵、下泵，气举记录阀 ID 和深度。目前 `single_well_analysis` 里这一步被注释掉，改用 `save_and_set_equipment`。
- **`set_realtime_data`**：
  - 调用 `GET_ROUTERS_WPO_DATA_ANALYSIS`，取昨天 0 点到今天 0 点（Asia/Kolkata）的均值、标准差、最大、最小。
  - 压力从 kscg 转 psi，温度从摄氏转华氏，气举量从 scm 转 mscf。
  - 某个量在昨天为空时，用近 10 天的均值补。
- **`set_netool_model`**：用 `download(tech_name="NETool", entity_name=uwi)` 下载模型，返回本地路径。
- **`set_wpe_results`**：取 WPE 校准结果并换算单位。GOR 乘 5.61458（Sm3/Sm3 转 scf/stb），PWF 除以 100 转为比例。没有结果时填 -1，日期填 `1/1/1900`。
- **`set_well_analysis_results`**：取上一次井分析结果（最近一条），没有则填默认值，`IS_OPPORTUNITY` 为 False。
- **`get_well_test_rate_wct_gor`**：取最近一次“已批准”的流量测试，算液量、含水（Water/Liquid×100）、GOR（Gas/Oil×35.31）、WGR。
- **`get_well_test_wct_gor`** 是旧版实现，直接读 PDM 的井测表，目前入口没有调用。

### 9.3 读取模型：`set_model_data`

- 启动 NETool 实例，批量读取 monikers（模型属性路径）：井段、IPR、流型、TM、油井的 WCT/GOR/PI/Pb，气井的 WGR/C/N。
- 按生产方式增加读取项：ESP 取磨损因子、级数、泵和电机规格；气举取注入量、注入压力、阀类型、降效系数。
- **生产方式识别**：
  - 段类型值 43 视为泵段，据此判定 ESP；多于一个泵段判为 “ESP Gas Handler”，级数较多的作为主泵（`MAIN_PUMP_IDX`）。
  - 段类型值 52 视为气举阀，判定气举。
  - 都没有则为自喷。
- 气举阀来自用户自定义（`VALVE_FROM == 1`）时，再读阀名、阀类型、孔径。
- 油井的 Pb 优先取匹配后的泡点（`FLUID_PROPERTY_Pb_MATCH`），否则取 IPR 泡点。
- 全程 `try/finally`，保证 `stop_instance`。

### 9.4 QAQC

**`well_analysis_qaqc`（分析用）**
1. 模型与数据库的生产方式不一致则退出。ESP 对 ESP Gas Handler 的组合允许通过。
2. `check_realtime_data`：
   - 井不是流动状态则失败。
   - WHP 必须在 2 到 3e4 psi 之间。
   - FLP 必须在 0 到 3e4 之间且不得大于 WHP，分析时 `check_flp=False`，优化时才检查。
   - ESP 频率必须在 30 到 70 Hz。
   - 气举的 GLIR、GLIP 必须大于 0。
3. `check_production_data`：WPE 值缺失或越界时，回退到模型里的值。
   - 通用：储层压力（100 到 3e5）。
   - 油井：WCT（0 到 100）、GOR（0 到 1e6）、PI（0.1 到 1e4）、Pb。
   - 气井：C、N、WGR。
   - ESP：磨损因子 PWF 和 TM。
   - 气举：GLIR 和降效系数。
   - 通用：流型关联式。`get_flow_correlation_id` 把名称转成 NETool 编号（Homogeneous 0、Beggs & Brill 1、Duns Ros 4、TULSA Unified 8、Gray 9、Hagedorn & Brown 10 等），不认识时用 0。
4. `config_qaqc`：把缺失的配置项补默认值，并在 `Config.Message` 里记录缺了哪些。

**`well_optimization_qaqc`（优化用）**
- 先做 `config_qaqc`。WHP 敏感性开关关闭，或频率和 WHP 开关都关闭时，敏感性标志为 False，该井跳过。
- 频率下限不得低于 30，上限不得高于 70，步长不合法时改为 2。
- 气举的注入量步长不得小于 100。
- 随后检查实时数据（这次会检查 FLP）。

### 9.5 模拟参数与 NETool 调用

- **`set_well_analysis_simulation_param`**（分析）与 **`set_well_optimization_simulation_param`**（优化）几乎一致，把生产数据换成 SI 单位。差别是：优化版本的 WHP 和频率取自 `CURRENT_PARAM`（敏感性扫描中的当前点），气举用固定注入量模式（`GAS_LIFT_GAS_LIFT = 1`），分析版用“注入量加压力”模式（= 3）。
- 流量点：默认 2 个点，已知 AOF 后用 40 个点。
- TM：自喷和气举全井段统一用 `TM_UPPER`，ESP 泵所在段不改，其余段用 `tm_array`。
- **`generate_simulation_moniker_params`**：把 `SIMULATION_PARAM` 转成 NETool 能写入的 moniker 字典。
- **`calculate_vlp_ipr`**：设置参数，调用 `get_vlp_ipr_curve`，取得 VLP、IPR 和工作点 `op`。
  - 首次调用时把 IPR 曲线最后一点记作 AOF，后续用它加密流量点，所以分析流程要连续调用两次。
  - 工作点缺失或产量为 0 时 `HAS_SOLUTION_POINT = False`，调用方据此跳过。
  - 气井的 WGR、CGR 由代码自己用水量、油量除以气量算出。
- **`calculate_simulation`**：用工作点的 THP 和产量作为目标，跑一次 NETool 模拟，读取：
  - 汇总：WHP、FBHP、各相产量、气举压力和注入量
  - 详细：每段的油管压力、环空压力、TM、GVF，液体积聚状态
  - ESP：泵头、压差、功率、效率、频率、电机负载/电流/功率因数/温度、电缆效率和压降
  - 气举阀：降效系数、阀开度（据此判定 `GLV_MULTI_POINT` 多点注气）
  - ESP 泵曲线：推荐范围（`RATE_MAX/MIN`），据此给出 `THRUST_FLAG`（0 正常，1 下推力，2 上推力）；曲线频率取 `WELL_ANALYSIS_FREQUENCY`（30、45、60、75、90 Hz）
- **`check_multipoint`**：单独判断气举是否多点注气，目前调用处被注释掉。

### 9.6 模型 KPI 与诊断

`well_analysis` 先调用对应的 KPI 函数，KPI 值取 1 到 5：1 最好，5 最差，对应质量标签 Excellent、Good、Average、Poor、NA。

| 函数 | 比较量 | 分级 |
|---|---|---|
| `calculate_model_kpi_esp` | 实测与模型的 PIP、PDP 的相对偏差 | 偏差与实时数据的标准差（相对均值的百分比）比较，1 倍、2 倍、3 倍标准差分 1 到 4 级，标准差小于 1% 时按 5% 处理；缺压力数据则转为按产量评估 |
| `calculate_model_kpi_gl` | 气举注入压力 GLIP 的偏差 | 同样按 1、2、3 倍标准差分级；不是多点注气时直接给 1 |
| `calculate_model_kpi_by_rate` | 产量偏差（油井为液量，气井为气量） | 偏差不超过 10%、15%、20% 分别为 1、2、3，更大为 4；没有解则为 5；没有可比数据则取上一次 KPI |
| `calculate_model_kpi`（旧） | 同上，标注为 deprecated | 用绝对偏差，已不使用 |

然后判定机会标志和告警：

1. KPI 大于配置阈值：机会标志置 0，并按配置发出 `wf_output_kpi_check_diag` 告警。
2. 否则，油井依次检查含水、产量上限、最小井底流压、泡点，每项都可以单独触发告警（surv 开关）或取消机会（opt 开关）：
   - 流压分档：高于 Pb 为 `Pb_Flag=0`，高于最小流压 1 为 1，位于最小流压 2 和 1 之间为 2，更低则取消机会。
   - 最大增油潜力 `MAX_OIL_GAIN`：PI 乘以流压与对应下限的差。
   - ESP 另检查 GVF、电机负载、电机效率。
   - 气举另检查多点注气、气举压力上限。
3. 气井检查 WGR、产量上限，液体积聚状态告警。

### 9.7 敏感性分析与机会计算

**`sensitivity_analysis`**
- WHP 序列：由 FLP 加配置的最小/最大值和步长生成（见第 5 节）。
- ESP：对每个 WHP 乘每个频率组合，逐点调用 `set_well_optimization_simulation_param`，`calculate_vlp_ipr`，`calculate_simulation`，`set_calculate_data`，把结果累积进 `results_all`。无解的点跳过。
- 自喷：只扫 WHP。
- 气举：每个 WHP 先调 `get_opt_gas_inj_rate` 画气举性能曲线，若启用注入量优化，则在最优点之前按 `sens_glir` 补点。

**`get_opt_gas_inj_rate`（气举最优注入量）**
1. 从 10 mscf/d 开始，每 500 mscf/d 一个点，最多 10 点，直到产油对注入量的斜率不再为正。斜率由注入量增加 1e-5 的相对量后的差分得到。
2. 在当前实际注入量处也算一个点。
3. 对 “注入量对斜率” 做三次样条，用牛顿法求斜率等于经济比值（`wf_config_optimum_oilgain_gl_ratio_well`，上限 0.0142）的注入量，得到最优注入量 `glir_opt`。
4. 在 0 到最优点之间等分 10 个点补全曲线，结果存入 `GL_PC_DATA`（含 `OPT_IDX`）。

**`calculate_opportunity`**（核心筛选和排序）
1. 把敏感性结果转成 DataFrame。
2. 按举升方式打标记：
   - ESP：电机电流（0 到 1000 A）、电机负载（0 到 100%）、GVF、泵工作点（`THRUST_FLAG == 0` 为 Good）、电机负载上限。
   - 油井：按 FBHP 与 Pb、最小流压的关系打 `Pb_flag`，不满足的方案取消。
   - 自喷和气举不看这一条，直接把所有方案的机会标志重置为 1。
3. 增益 = 方案产量减去当前产量，低于最小增益的方案取消。
4. **优先级 0 到 7**（0 最优）：
   - 0：ESP 保持当前频率只改 WHP，GVF 合格，流压不低于 Pb，且泵工作点 Good
   - 1：改频率，无变频器
   - 2：改频率，有变频器
   - 3：增益只达到次要阈值（`OilGain_Min2`），无变频器
   - 4 到 6：流压低于 Pb 但不低于最小流压，GVF 放宽到容限（`PumpFreeGas2`），分别对应保持频率、改频率无变频器、改频率有变频器
   - 7：其余方案
   - 气举：0 为只改 WHP，1 为只改注入量，2 为两者都改，之后同理
5. 每个优先级里增益最大的方案进入候选，取优先级最靠前的作为推荐（`IsRecommend = 1`），并生成动作文本：WHP 变化、频率变化（上泵、下泵）、注入量变化。
6. 返回方案列表。

### 9.8 结果生成与回写

`generate_well_analysis_results` 汇总，`post_data` 写回：

| 生成函数 | 内容 |
|---|---|
| `generate_wpo_results` | 主结果：产量、WHP、FBHP、储层压力、PI；ESP 的泵和电机数据；气举注入量和压力；是否有机会；Dual ESP 的下泵数据 |
| `generate_wpo_results_param` | 参数和 PVD 相关结果 |
| `generate_wpo_results_pvd` | 压力-深度剖面 |
| `generate_wpo_result_vlp_ipr` | VLP、IPR 曲线 |
| `generate_wpo_results_operating_point`、`_pump_curve` | ESP 工作点和泵曲线 |
| `generate_wpo_results_glv_param`、`_gl_pc`、`_glpc_opt_point` | 气举阀参数、气举性能曲线、最优点 |
| `generate_well_model_kpi` | 模型质量 |
| `generate_wpo_results_optimization` | 优化机会列表（优化流程用） |
| `generate_equipment_data` 与 `save_and_set_equipment` | 把模型里的泵、电机、气举阀信息先写回设备库，取得设备 ID 备用，失败则该井跳过 |

写回时压力用 kscg、气量用 m3/d 等公制单位，与内部英制不同。`safe_round` 用于规避空值。

### 9.9 配置读取

- `get_global_config_from_db(type_id)`：按举升方式分组读取全局配置，WHP 类转 psi，气量类转 mscf，经济比值转换。
- `get_well_config_from_db`：对 ESP、自喷、气举三种举升方式分别读单井配置。
- `set_config`：取某井的配置，井底流压类转 psi，GVF 比例转换。
- `get_workflow_type_id_for_config(name="WSO")`：按名称取工作流类型 ID，这里出现 “WSO”。

### 9.10 WPOCommon.py 中发现的问题

以下均已在代码中核对，行号为文件当前行号。

| 位置 | 问题 | 影响 |
|---|---|---|
| `set_well_analysis_simulation_param` 约 1212 到 1238 行、`set_well_optimization_simulation_param` 约 1408 到 1433 行 | AOF 先按 PI 乘储层压力算出，随后被硬编码值覆盖：气井 35314，油井 25000 stb/d。上方按相关式算出的泡点 `pb` 只用于一次判断，之后同样被覆盖，没有实际作用 | 首次 VLP-IPR 的流量扫描上限固定，与单井实际能力无关。依赖后续从 IPR 末点再取 AOF 来补救 |
| `calculate_model_kpi_esp` 约 6144 行 | PDP 偏差的分母用的是 `pip`：`abs(pdp - pdp_cal) / pip * 100`，应为 `pdp` | PDP 偏差失真，影响 KPI 分级 |
| `calculate_model_kpi_esp` 约 6123 行 | 计算 PDP 标准差时判断的是 `PIP_UPPER_DEV` | PIP 标准差缺失时 PDP 标准差也被置 0 |
| `calculate_model_kpi_esp` 约 6151 行 | PDP 的说明文字写成 “Variable: PIP” | 日志和诊断信息误导 |
| `sensitivity_analysis` 约 3792 行 | `results_all[col].extend(None)` | 气举井中该列缺失时抛 TypeError，被外层异常捕获后整口井失败。应改为 append |
| `calculate_opportunity` 约 4181 行 | 每次都执行 `df.to_csv("sensitivity.csv")`，写到当前工作目录 | 多井并行时互相覆盖，并留下文件 |
| `calculate_opportunity` 约 3831 到 3909 行 | 变量和列只在 `prod_method in [ESP]` 时才创建，而 Dual ESP 分支也在使用 | Dual ESP 会触发 NameError 或 KeyError。当前入口只处理 ESP、自喷、气举三种配置，所以暂时没被触发 |
| `calculate_opportunity` 约 3863 行 | 气井最小增益的容限硬编码为 0.9，油井用配置值 | 配置不一致 |
| `calculate_opportunity` 约 4125 行 | 自喷和气举会把所有方案的机会标志重置为 1，包括之前已被否决的 | 气举和自喷的筛选条件实际不生效，只剩增益阈值 |
| `get_opt_gas_inj_rate` 约 5063 行 | `glir_list[j + 1]` 在 j 为最后一个下标时越界 | 极端情况下 IndexError |
| `get_opt_gas_inj_rate` 约 5008 行 | `if True:` 保留了曲线上必定插入最优点的旧写法 | 代码意图不清 |
| `set_realtime_data` 约 382 到 431 行 | 补取近 10 天数据时直接取 `data["realtimeData"]["WHP"]`，没检查返回为空；`real_data["WHP"]` 在首次取数失败时可能是 KeyError | 取数异常会让整口井崩溃 |
| `set_realtime_data` 注释 | 注释写单位是 bar，代码实际按 kscg 转换 | 单位易混淆 |
| `check_production_data` | 直接修改传入的 `WPE_RESULTS` 或 `WELL_ANA_RESULTS` 字典，并返回同一个对象 | 副作用，后面使用者看到的是被补全后的值 |
| `check_production_data` 约 1141 行 | TM 取 `model_data[TM][0][1]`，旁边注释写着 “bug? tm at pump depth should be 1.0” | 作者自己也存疑 |
| `set_well_analysis_simulation_param` | `pump_seg_index` 仅在 ESP 才定义，自喷和气举分支前面有 `len(pump_seg_index)` 的判断，目前靠 `if PROD_METHOD in (SF, GL)` 先成立才避开 | 逻辑脆弱 |
| 各 `Config` 键 | `STR_CONFIG_FREEGAS_PERCENT` 在 `set_config` 里被当成“比例转换”（field 转 SI），而在 KPI 比较时又按百分比使用 | 单位意义不清，需要核实 |
| 异常处理 | 大量 `except Exception` 只打印，不重新抛出；`calculate_simulation` 出错时只设置 `HAS_SOLUTION_POINT=False` | 排错困难，错误原因只在 stdout 里 |

### 9.11 阅读覆盖说明

本节基于对 `WPOCommon.py` 以下部分的逐段阅读：数据准备、模型读取、QAQC、模拟参数、VLP-IPR、模拟、三种 KPI、`well_analysis`、`generate_wpo_results`、敏感性分析、`calculate_opportunity`、气举最优注入量、配置读取、设备保存、`single_well_analysis`、`single_well_optimization`。

以下函数只读了签名或开头，没有逐行核对，文中对它们的描述来自调用关系和命名：`generate_wpo_results_param`、`_pvd`、`_pump_curve`、`_optimization`、`_vlp_ipr`、`_operating_point`、`_glv_param`、`_gl_pc`、`_gl_pc_opt`、`generate_well_model_kpi`、`set_calculate_data`、`set_calculate_data_gl`。

## 10. 与 WPE 的关系（数据流）

```
单井测试数据 -> WPE(校准模型, 产出 WPE_RESULTS)
                      |
                      v
实时数据 + WPE_RESULTS + 模型 -> WSO 井分析 -> 模型 KPI / 诊断 / 机会标志
                                      |
                                      v
                      WSO 井优化 -> WHP/频率/气举量敏感性 -> 增产机会
```
