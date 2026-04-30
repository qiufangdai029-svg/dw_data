---
name: finebi-to-ai-app
description: 将FineBI数据集SQL转换为AI_APP消费层的DDL和SH脚本，并在源象通过 MCP `create_dw_flow_with_ddl_and_etl`（工作空间 `DMP_DW_DEV`）创建工作流。默认生成AI_APP层对象，仅在用户明确要求时才额外生成标准层(dma/sda/bda)版本。涉及AI_APP目录、app_{bg}_{bu}_{domain}_{表名语义}、BG/BU/domain 简写、源象路径 `AI_APP/{BG目录}/{BU目录}/{领域目录}`（生成目录列）时读取 naming-standard.md。
version: 1.2.7
author: wangzhihao
tags:
- FineBI
- 源象
---

# FineBI数据集转 AI_APP 消费场景转换工具

将 FineBI 数据集 SQL 转换为 `AI_APP` 消费层所需的 DDL 和 SH 脚本。AI_APP 是消费场景，不是数仓标准分层；默认生成 `AI_APP` 结果，只有用户明确要求沉淀到标准层时，才额外生成 `dma / sda / bda` 版本。

## 转换步骤

### 第1步：读取FineBI SQL 信息
读取用户指定的 FineBI 数据集名名称
- 通过mcp工具：根据数据集名称查实时询帆软BI数据集元数据， get_bi_dataset_metadata, 获取数据集的元素字段：数据集名、 数据连接、 业务包全路径、 SQL定义。
- 判断数据连接是否包含'dw_sr_',如果包含,则认为是starrocks 连接，则继续下面步骤，如果不包含，则结束，目前只支持starrocks数据集
- 判断sql的引用的表是否只有ai_app的表(引用的表为hive.ai_app.xxx)，如果是，则结束
### 第2步：确定落仓层级和命名
- **判断依据（综合）**：落仓层级与 **Hive 表名 / 源象目录 / 工作流命名** 应主要依据以下三类信息**交叉印证**后确定，避免只看其中一项：
  1. **业务包全路径**：业务归属、产品线/部门线索（推断 `bg`、`bu`、源象物理路径各段「生成目录」的首要来源之一）
  2. **数据集名称**：主题、口径、粒度等命名线索（推断 **表名语义** 段，并过滤无业务含义的编号后缀）
  3. **SQL 定义**：实际引用的库表层级、主事实/维度、JOIN 与过滤条件中的业务词（推断 **domain**、主题词与依赖范围）
  三者结论冲突或仍无法唯一对应到 [naming-standard.md](naming-standard.md) 码表时，列出候选并**向用户确认**后再定稿。
- **目标层级**：默认 `ai_app`；只有用户明确要求标准层时，再评估 `dma` / `sda` / `bda`
- **表名与目录（权威）**：必须先阅读并按 [naming-standard.md](naming-standard.md) 执行——**Hive 库** `ai_app`；**表名** `app_{bg必选}_{bu可选}_{domain可选}_{表名语义}`（`bg`/`bu`/`domain` 简写以该文件表格为准；**表名语义**为英文蛇形主题 + 可选粒度后缀；**禁止**省略 `bg` 段、**禁止**用无业务含义的流水号当主题）。**源象物理目录**为 `离线作业/AI_APP/{BG目录}[/{BU目录}][/{领域目录}]`：三段文件夹名均取码表 **「生成目录」**；**`{BG目录}` 必填**，`{BU目录}`、`{领域目录}` 与表名是否含 `bu`/`domain` 段一致时**可选**填入，无则省略该段；平台集团向在 `HQ_平台` 下可使用 `集团质量`、`集团运营`（见 naming-standard 例外说明）。无法唯一确定 bg/bu/domain 时列出候选并**向用户确认**。
- **domain 推断辅助**：在综合路径、数据集名、SQL 的基础上推断「domain」段时，优先以 [naming-standard.md](naming-standard.md)「领域」表为准；下方「业务域映射表」为快速对照（码必须与 naming-standard 一致）
- **目标表名示例**：`app_sxbg_sales_outbound_dtl`（BG+主题+粒度）、`app_mbg_mfg_workorder_sum_d`（BG+domain+主题+粒度）、`app_sxbg_fin_profit_statement_dtl`（BG+domain+主题+粒度）（完整码表见 naming-standard.md）
- **命名要求**：仅英文/数字/下划线、字母开头、语义化主题（禁止 `02_1215` 类流水号）、≤60字符
- **环境变量**：DDL 使用 `ai_app${db_para}.{表名}`；SH 使用 `hive.ai_app${db_para}.{表名}`
- **文件名**：DDL → `{表名大写}_DDL.sql`；SH → `{表名大写}_SH.sh`（`{表名大写}` 为**完整 Hive 表名**的大写，例如表 `app_sxbg_fin_profit_statement_dtl` → `APP_SXBG_FIN_PROFIT_STATEMENT_DTL`）
- **源象命名**：工作流名必须使用 `{表名大写}_WF_{频度代码}`（**不加** `AI_APP_` 前缀），日更默认 `WF_D`，月更才使用 `WF_M`

### 第3步：解析字段
从 SELECT 子句提取输出列，**字段英文名、中文 `comment`、Hive 列类型**一律先按 [field-standard-alignment.md](../dw-data-development/field-standard-alignment.md) 执行（优先 MCP `query_dw_field_name_standard` 查标准字段，再谈推断）。

**按中文别名（或 AS 前的中文语义）对齐标准时**：

1. 在标准库中匹配该中文含义（精确匹配优先，兜底规则见 field-standard-alignment 第 2 节）。
2. **匹配到**：DDL 列名 = **标准英文字段名**；`comment` = **标准中文注释**（与标准中英含义自洽）；列类型 = **标准数据类型**（标准未给类型时再结合表达式推断）。
3. **匹配不到**：列名 = 将中文别名**语义化转写**为 `snake_case` 英文字段名（遵守 field-standard-alignment 第 3 节：全小写、不混拼音驼峰、长度等约束）；`comment` = **原中文别名**（完整保留业务表述）；类型按表达式推断：**数值/金额** → `decimal(30,8)`，**日期/其它** → `string`（若标准类型可查则仍以标准为准）。

**其它**：

- 已是英文别名的列：可反查标准补全中文 `comment`（见 field-standard-alignment 2.3）；仍无标准则 `comment` 可用英文短语意译，避免空白。
- 末尾追加：`w_insert_dt`（`string`）
- **NULL 值处理**：原始 SQL 中的裸 `NULL` 必须显式转换为 `cast(NULL as <目标类型>)`，否则 StarRocks 写 Hive 时会类型推断失败
- **UNION ALL 检查**：如果原始 SQL 包含 UNION ALL，必须逐段检查列数、列顺序和类型是否一致，修复任何错位

### 第4步：生成DDL
完整 DDL 模板和格式要点见 [standards.md](standards.md#ddl规范)。

### 第5步：生成SH脚本
脚本头和表 COMMENT 必须显式写出原始 FineBI 数据集名称。
完整 SH 模板和格式要点见 [standards.md](standards.md#sh脚本规范)。

### 第6步：在源象创建工作流
DDL 与 SH 就绪后，**必须**通过 MCP 工具 ：按目录路径一键搭建数仓离线作业脚手架：**`create_dw_flow_with_ddl_and_etl`** 创建目录链、工作流、DDL 任务与 ETL 任务（并解析 `etl_sql` 写入上游工作流依赖）。**项目空间（工作空间）**参数 **`ws_name` 固定为 `DMP_DW_DEV`**；若用户明确要求其它环境工作空间，再按其指定修改。

**调用参数（与 `newdp_mcp_service` 中 flow 工具一致）**：

| 参数 | 要求 |
|------|------|
| `ws_name` | **`DMP_DW_DEV`**（默认 DEV；非 DEV 须用户明确） |
| `platform_catalog_path` | 源象目录**全路径**，`/` 分隔，与第 2 步一致：`离线作业目录/AI_APP/{BG目录}[/{BU目录}][/{领域目录}]`（各段为码表「生成目录」；勿建到 `APP`）。不存在的中级目录由工具逐级创建。 |
| `table_name` | 与 DDL 一致的 **Hive 表名**（小写 `app_…`），用于工作流/任务命名基字及依赖解析时排除产出表自身。 |
| `ddl_script` | 第 4 步生成的 **DDL 全文**。 |
| `etl_sql` | 第 5 步生成的 **SH 脚本全文**（AI_APP 场景为 Shell 写数）。 |
| `etl_task_type` | **`Shell`**（对应源象 `tasktype_id=1`）。 |
| `group_name`/`etl_sql_dialect` / `flow_period` / `task_period` | 按 MCP 默认值或用户调度要求填写；依赖解析方言与 SH 中表引用形式一致即可。 |

**命名与返回**：

- 文档规范的工作流名为 `{表名大写}_WF_{频度}`（如 `APP_SXBG_FIN_PROFIT_STATEMENT_DTL_WF_D`）。当前脚手架实际创建的工作流名为 **`{表名}_ALL_WF_D`**、ETL 任务为 **`{表名}_SH`**、DDL 任务为 **`{表名}_DDL`**（`table_name` 经平台校验清理）。若与规范字面不一致，创建后在源象按规范重命名，或待工具与规范对齐。
- 工具返回中的 **`unresolved_dependency_tables`**（或等价未解析依赖列表）必须逐条告知用户，不可静默跳过。
- 创建完成后**询问用户是否需要发布**，默认不发布。


### 第7步：生成 BI 数据集 SQL（列名回映射）
完整 模板和格式要点见 [standards.md](standards.md#ddl规范)。


### 部署检查清单
- [ ] DDL 已在 DEV 环境执行建表
- [ ] SH 在 DEV 环境测试通过（`${db_para}` = `_dev`）
- [ ] 数据量和关键指标与原 FineBI 数据集交叉验证
- [ ] 源象工作流已创建并配置 Shell 任务
- [ ] 已按源表配置上游依赖和调度频率
- [ ] 多候选依赖已人工确认主产出工作流
- [ ] 未命中的依赖表已向用户说明
- [ ] 用户确认后发布至 PRD 环境

---

## 业务域映射表（domain 段，与 naming-standard 一致）

> **表名必须先定 BG**（`app_{bg}_…`），再按需插入 `bu`、`domain`。下表仅帮助从 FineBI 路径/关键词选择 **domain**；若与 [naming-standard.md](naming-standard.md)「领域」表冲突，以 naming-standard 为准。

| 业务域（领域） | 代码 | FineBI目录/SQL关键词 |
|----------------|------|---------------------|
| 人力 | hr | 人力域, HR, 招聘, 绩效, 薪酬 |
| 营销（销售） | sd | 商务域, 营销, 订单, 发货 |
| 供应链 | scm | 供应链域, 采购, 库存, 物流 |
| 财务 | fin | 财务域, 成本, 收入, 利润, 损益 |
| 制造 | mfg | 制造域, 生产, 质量, MES |
| 研发 | rd | 研发域, CPLM, 项目, PLM |
| 售后 | csm | 售后, 维保, 工单 |
| 质量 | qa | 质量, IQC, OQC |
| 运营 | op | 运营, 经营分析 |
| 行政 | adm | 行政, 办公 |
| 公共 | comm | 公共, 共享服务 |

## 粒度映射

| 粒度 | 代码 | 识别关键词 |
|------|------|-----------|
| 明细 | dtl | 默认 |
| 汇总 | sum | 汇总, sum, agg |
| 月度 | m | 按月, _m, month |
| 日度 | d | 按日, _d, day, daily |

## 数据源识别

从 FineBI SQL 中识别引用的表：
- `hive.ods.xxx` / `hive.ods${db_para}.xxx` / `hive.o_xxx.yyy` → ODS 层表
- `hive.dim.xxx` / `hive.dim${db_para}.xxx` → DIM 层表
- `hive.bda.xxx` / `hive.bda${db_para}.xxx` → BDA 层表
- `hive.sda.xxx` / `hive.sda${db_para}.xxx` → SDA 层表
- `hive.dma.xxx` / `hive.dma${db_para}.xxx` → DMA 层表

## 关键注意事项

1. 默认生成 AI_APP，不要自动落到 DMA/BDA/SDA（除非用户明确要求）
2. 原始 SQL 业务逻辑保持不变，仅外层包装子查询 + schema 改为 `${db_para}` 环境变量写法
3. 表名基于业务语义命名，禁止照搬源文件编号或中文文件名
4. 表 COMMENT 和脚本头必须写明 `原始数据集：xxx`
5. SELECT 中字段须改为**英文别名**并与 DDL 列名一致；`comment` 与类型优先走标准字段（见第 3 步与 [field-standard-alignment.md](../dw-data-development/field-standard-alignment.md)），SQL 书写细节见 [standards.md](standards.md#别名规范化)
6. 敏感字段需脱敏处理
7. 函数确保 StarRocks 兼容
8. 源象工作流必须对齐已有 AI_APP 规范，不得自行发明目录、流名或任务名

## 参考资源

- **AI_APP 表名与源象目录命名（BG/BU/领域/一级二级目录）**，见 [naming-standard.md](naming-standard.md)（与 `标准命名.xlsx` 同步）
- **字段英文名、中文注释、类型对齐**，见 [field-standard-alignment.md](../dw-data-development/field-standard-alignment.md)
- 完整 DDL/SH 模板和格式规范，见 [standards.md](standards.md)
- 端到端转换示例，见 [examples.md](examples.md)
