# WPEScript.py 分析文档

文件路径：`2-backend-serves/wpo_workflows-master/surveillance/wpe/WPEScript.py`（约 8000+ 行）

> 说明：WPE 推测为 Well Performance Engine，这是根据代码推断的，没有文档可核对。WSO 在代码中未出现，含义不确定。

## 1. 总体定位

“单井模型校准”（`single_model_calibration`）的核心脚本，由原 `script/` 子目录的函数合并而成。输入一次单井测试数据（WTF，Well Test Flow），校准井筒/油藏的 NETool 模型（`.ntlcase`），使模型计算结果与实测数据一致。

依赖：
- `surveillance.wpe.netool_api`：调用 NETool 做模拟
- `surveillance.wpe.WPEConst`（别名 WSConst）：生产方式、井型常量
- `units_conversion`：单位换算（如 psig 转 Pa）
- `dfs.utils.NEToolService`
- `info_config`：校准阈值和开关配置

## 2. 函数一览

| 函数                                 | 作用                                                                            |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| `get_data_model`                   | 整理输入数据，按井名定位模型文件（默认 `model_repository/<井名>.ntlcase`），模型不存在则直接返回，读取井型和举升方式     |
| `data_qaqc`                        | **==🟠数据质量检查==**：模型文件是否存在、井型和举升方式是否与模型一致、实测值是否为空、NaN 或超出配置上下限。结果写入 QC 标志和提示信息 |
| `gradient_calculation`             | **==🟠梯度计算并给出初始匹配值==**（GOR、WC、TM、WHP）。自喷井（SF）无井下压力计（DHGP）时直接采用测试输入值           |
| `gradient_calibration`             | 按举升方式调度校准流程                                                                   |
| `pdp_matching_with_tm`             | ESP 井泵出口压力（PDP）匹配，启用温度系数 TM                                                   |
| `pdp_matching_without_tm`          | ESP 井 PDP 匹配，不启用 TM                                                           |
| `pip_matching`                     | ESP 井泵入口压力（PIP）匹配；PIP 在范围内即通过，否则通过调节 PWF（井底流压）匹配                              |
| `glip_calibration`                 | 气举（GL）井校准，调节 GOR、WC、TM、降效系数（derating），使气举注入压力（GLIP）与实测一致                      |
| `vertical_gradient_gli`            | 气举井垂直压力梯度计算                                                                   |
| `sensitivity`                      | **==🟠敏感性分析==**：在 GOR、WC、TM、降效系数的上下限内扫描，寻找使目标值匹配的参数                           |
| `vlpipr_calculation`               | **==🟠计算 VLP/IPR 曲线==**，过滤负值、NaN、字符串等无效点                                      |
| `vlpipr_calibration`               | **==🟠校准产能指数==**（PI）、油藏压力（respres），气井则为性能系数                                   |
| `well_test_calibration_assessment` | 校准评估：**==🟠按井型和举升方式选出检查参数（PI、respres 等==**），计算与实测的偏差，判定是否合格                   |

## 3. 校准流程（`gradient_calibration`）

- **自喷井（SF）**：油井、气井目前基本直接采用测试值，无复杂校准。
- **ESP 井**（含气体处理器 ESP、双 ESP）：
  1. 判断 PDP 是否在可接受范围。
  2. 不在范围内：若该井启用 TM，走 `pdp_matching_with_tm`，否则走 `pdp_matching_without_tm`。
  3. 执行 `pip_matching`。
  4. PDP 与 PIP 均匹配成功，才将 `wf_output_grad_match_flag_match` 置 True。
- **气举井（GL）**：走 `glip_calibration`。

## 4. 关键输入输出

- `fp_data["WTF"]`：测试输入（`wf_input_*`，如 liquid_rate、whp、glip、gor、wc、tm、pdp、freq）
- `fp_data["OUTPUT"]`：匹配结果（`wf_output_*_match`）
- `fp_data["Model_Data"]`：模型信息（井型、生产方式、泵段索引等）
- `info_flag`：流程标志与提示信息（如 `wf_output_wmc_data_qc_flag_match`）
- `info_config["PROPERTY"][井名]`：单井配置（`wf_config_status_*_well`）
- `info_config["WF_VARIABLES"]`：全局评估范围（`wf_config_*_eval_range_global`）

## 5. 代码观察

- 部分分支为空（`pass`）：PCP、双 ESP，以及 SF 有 DHGP 的情形（注释 “Not applicable for ONGC”）。
- 有被注释掉的调试代码，例如删除 `WELL_TEST_MODELING` 表数据的 SQL（`SP_DELETE_WELL_TEST_MODELING`），不应在生产环境启用。
- 配置判断常写成 `== 1 or == True`，说明配置值类型不统一。
- 函数很长（`vlpipr_calculation` 约 1300 行，`pdp_matching_with_tm` 约 900 行），重复逻辑多，重构空间大。
- 仅读取了各函数的开头部分，内部迭代算法的细节尚未逐行核对。
