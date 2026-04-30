# AI_APP 消费场景 - DDL/SH 详细规范

> 本文件是 [SKILL.md](SKILL.md) 的支撑文件，包含完整的 DDL 和 SH 模板及格式规范。**表名、BG/BU/domain 码、源象目录**以 [naming-standard.md](naming-standard.md) 为准；**列英文名、`comment`、列数据类型及内层 SELECT 的英文别名**以 [field-standard-alignment.md](../dw-data-development/field-standard-alignment.md) 为准（优先 MCP `query_dw_field_name_standard`，细则与 SKILL 第 3 步一致）。需为 FineBI 提供「物理列 → 原数据集字段名」的查询时，见 **§8**。本文示例表名均含必选 `bg` 段（如 `app_sxbg_fin_*`）。

## 1. 层次定位

AI_APP 是数据消费场景，不是数仓标准分层。实际数仓落仓仍遵循以下五层：

```
ODS / DIM → BDA → SDA → DMA → BI报表 / AI MCP / API服务
```

**核心价值**：统一数据出口，解耦业务逻辑，对接 BI 和 AI 应用。

---

## 2. DDL规范

### DDL模板

```sql
drop table if exists ai_app${db_para}.{表名};
create table if not exists ai_app${db_para}.{表名}
(
   {字段名1}                       {类型}          comment '{注释}'
  ,{字段名2}                       {类型}          comment '{注释}'
  ...
  ,w_insert_dt                     string       comment '数仓处理时间'
)
comment '原始数据集：{FineBI数据集名称}；AI_APP层-{表中文描述}'
row format delimited fields terminated by '\036'
stored as parquet;
```

### DDL格式要点
1. 默认使用 `drop table if exists` + `create table if not exists`，目标表写为 `ai_app${db_para}.{表名}`
2. 只有用户明确要求标准层时，才使用 `{层级}${db_para}.{表名}` 两段式
3. 字段列表第一个字段前无逗号，后续字段以 `,` 开头（左对齐）
4. 字段名、类型、comment 对齐排列
5. 常用类型：`string`、`decimal(38,8)`、`timestamp`
6. 表 COMMENT 必须显式包含 `原始数据集：{FineBI数据集名称}`
7. 表属性：`row format delimited fields terminated by '\036'` + `stored as parquet`
8. 不要使用 `ENGINE=OLAP`、`DUPLICATE KEY`、`DISTRIBUTED BY HASH`、`TBLPROPERTIES` 等 StarRocks 原生语法
9. 不要使用 `PARTITIONED BY` 分区语法，除非用户明确要求
10. 表名须符合 `app_{bg}_{bu}_{domain}_{表名语义}`：`bg` 必选，`bu`/`domain` 按需；主题段用英文蛇形，如 `profit_statement`、`sales_roi`、`employee_efficiency`（完整规则见 naming-standard.md）
11. **字段级（与 SH 内 SQL 一致）**：每一业务列的**英文名、`comment`、Hive 类型**须按 [field-standard-alignment.md](../dw-data-development/field-standard-alignment.md) 对齐——能命中标准则用标准英文名、标准中文注释与标准类型；命中不了则英文名语义化 `snake_case`、`comment` 用原中文别名，类型按表达式兜底（与 SKILL 第 3 步一致）。禁止手造与标准冲突的近义词列名、或与 `comment` 语义矛盾的英文名。**SH 中生成 SQL 若带列级注释（如 `-- …`），文案须与本列 DDL `comment` 完全一致**（见 §3、§7）。

### 完整 DDL 示例

```sql
drop table if exists ai_app${db_para}.app_sxbg_fin_profit_statement_dtl;
create table if not exists ai_app${db_para}.app_sxbg_fin_profit_statement_dtl
(
   line_id                         string          comment '行id'
  ,scene_code                      string          comment '情景编码'
  ,scene_desc                      string          comment '情景描述'
  ,amount                          decimal(38,8)   comment '金额'
  ,period_date                     string          comment '日期'
  ,w_insert_dt                     string       comment '数仓处理时间'
)
comment '原始数据集：商显_财务_02_损益_新_1215；AI_APP层商显财务损益明细'
row format delimited fields terminated by '\036'
stored as parquet;
```

---

## 3. SH脚本规范

### SH模板- ETL代码

```
INSERT OVERWRITE hive.ai_app${db_para}.{表名}
原始FineBI SQL，保留业务逻辑不变，仅将 schema 改为带 ${db_para} 的环境写法；输出列**英文别名与类型**按 field-standard-alignment.md / SKILL 第 3 步处理；**字段中文含义以 DDL 的 `comment` 为唯一口径**——若在 SQL 中为输出列书写可读注释（如行尾 `-- …`），**须与 DDL 该列 `comment` 文案逐字一致**（先定稿 DDL，再同步到 SQL）；
增加字段 CURRENT_TIMESTAMP() AS w_insert_dt -- 数仓处理时间;
给所有字段增加注释，根据DDL中的注释来

```

### SH格式要点
1. 默认使用 `INSERT OVERWRITE hive.ai_app${db_para}.{表名}`，只有用户明确要求标准层时才改为 `hive.{层级}.{表名}`
2. 原始 SQL 增加字段 `w_insert_dt`；**SELECT 的 `AS` 英文别名**须与 DDL 列名一致，且**逐列**满足 field-standard-alignment（与第 7 节「别名规范化」一致）
3. **SQL 字段注释 = DDL 字段注释**：凡在生成 SQL 中为列补充说明（行尾 `--`、块注释等），其**业务文案必须与 DDL 中同名列的 `comment` 完全一致**；不得保留 BI 原始中文别名作「另一套」说明。无行尾注释亦可，但**不得**出现与 DDL `comment` 矛盾的表述。

---

## 4. 源象工作流规范

### 工作流命名

- 工作流固定使用大写格式：`{表名大写}_WF_{频度代码}`（与 SKILL 一致；`{表名大写}` 为完整 Hive 表名大写，含 `APP_` 前缀；**工作流与任务名不加** `AI_APP_` 前缀）
- 日更工作流默认 `WF_D`，月更才使用 `WF_M`
- 不要误用小写 `app_xxx` 当作工作流名；不要在流名/任务名上再叠一层 `AI_APP_`

示例：

```text
目标表名：app_sxbg_fin_profit_statement_dtl
工作流名：APP_SXBG_FIN_PROFIT_STATEMENT_DTL_WF_D
DDL任务：APP_SXBG_FIN_PROFIT_STATEMENT_DTL_DDL
SH任务：APP_SXBG_FIN_PROFIT_STATEMENT_DTL_SH
```

### 目录结构

- 工作流必须创建在 `离线作业目录/AI_APP`
- 不要误建到 `APP`
- 工作流目录下应包含：
  - 工作流根目录：`{表名大写}_WF_{频度代码}`
  - 子目录：`DDL`

### 任务规范

| 任务类型 | 名称格式 | tasktype_id | 所在目录 | 运行状态 |
|---------|----------|-------------|----------|----------|
| DDL任务 | `{表名大写}_DDL` | 16 | 工作流下的 `DDL` 目录 | 默认暂停 |
| SH任务 | `{表名大写}_SH` | 1 | 工作流根目录 | 正常调度 |

### 依赖与校验

1. 先根据 SH 中 `refresh external table` 和主查询引用表识别依赖
2. 使用 MCP 查询源表对应的主工作流，配置 `parent_flow_id_list`
3. 创建完成后，至少选一个现有 AI_APP 流做对照检查，例如：
   - `APP_HR_SXBG_SALES_METRIC_SUM_M_WF_D`
   - `APP_SD_OVERSEAS_ORDER_DELIVERY_DTL_WF_D`
4. 若误建了错误目录或错误命名，应废弃错误流并重建，不要继续复用

---

## 5. 表名格式对比

| 场景 | 格式 | 示例 |
|------|------|------|
| AI_APP DDL建表/删表 | 两段式 `ai_app${db_para}.表名` | `ai_app${db_para}.app_sxbg_fin_profit_statement_dtl` |
| AI_APP SH中INSERT OVERWRITE | 三段式 `hive.ai_app${db_para}.表名` | `hive.ai_app${db_para}.app_sxbg_fin_profit_statement_dtl` |
| AI_APP SH中refresh | 三段式 `hive.ai_app${db_para}.表名` | `hive.ai_app${db_para}.app_sxbg_fin_profit_statement_dtl` |
| 标准层DDL建表/删表 | 两段式 `{层级}${db_para}.表名` | `dma${db_para}.dma_fin_profit_statement_dtl` |
| 标准层SH中INSERT OVERWRITE | 三段式 `hive.{层级}.表名` | `hive.dma.dma_fin_profit_statement_dtl` |
| SH中引用源表refresh | 三段式 `hive.{schema}.表名` | `hive.bda.bda_fin_rev_fee_day` |

---

## 6. 数据更新策略

- **全量覆盖**：`INSERT OVERWRITE hive.{层级}.{表名}`，适用于小表、维度表、快照表
- **增量写入**：`INSERT INTO hive.{层级}.{表名}`，适用于大表、明细流水表

---

## 7. SQL 改写注意事项

### NULL 值显式类型转换

BI 中 `NULL` 可以隐式匹配任何类型，但 StarRocks `INSERT OVERWRITE` 到 Hive 表时需要类型匹配：

```sql
-- BI 写法（隐式，会报错）
, NULL   当期入库金额

-- 平台写法（显式）
, cast(NULL as decimal(38,8))  as curr_stock_amount
```

### 别名规范化（对齐 field-standard-alignment）

BI 用中文别名方便展示；平台 **SH 内 SQL** 与 **DDL** 必须列列对齐：**英文别名 = DDL 列名**，且整列遵守 [field-standard-alignment.md](../dw-data-development/field-standard-alignment.md)（优先 `query_dw_field_name_standard`；`snake_case`、注释与类型规则见该文第 2～3 节及 SKILL 第 3 步）。

**字段注释**：**以 DDL `comment` 为准**。生成 SQL 时若写列级说明（例如行尾 `-- …`），**必须与 DDL 该列 `comment` 相同**；DDL 定稿后再抄入 SQL，避免 SQL 与表结构两处各写一套中文。

```sql
-- BI 写法
, t1.curr_stock_qty   当期入库数量

-- 平台写法（若标准库命中「当期入库数量」→ 用标准英文名与注释写 DDL；此处仅演示别名形状）
, t1.curr_stock_qty   AS curr_stock_qty   -- 当期入库数量
, t1.data_type        AS data_type        -- 数据类型
, t1.gross_profit_bu  AS bill_bu_name     -- 单据事业部
```

**自检**：任意列的英文名与其中文 `comment` 是否同一业务含义；能否在标准库中找到更优的标准字段名（有则改用标准名）；SQL 中若有列注释是否与 DDL `comment` 逐字一致。

### UNION ALL 列对齐检查

含 UNION ALL 的 SQL 最容易出错。检查要点：

| 检查项 | 方法 |
|--------|------|
| 列数一致 | 数每段 SELECT 的字段数 |
| 列顺序一致 | 逐列对齐 `as` 别名 |
| 类型兼容 | 同一列位置的类型必须一致或可隐式转换 |
| NULL 类型 | 必须 `cast(NULL as <type>)` |

### BI → StarRocks 常见语法差异

| 场景 | BI 数据集写法 | 平台写法 | 说明 |
|------|-------------|---------|------|
| 库前缀 | `hive.dma.t` | `hive.dma${db_para}.t` | 参数化支持 DEV/PRD |
| NULL 列 | `NULL` | `cast(NULL as varchar)` | 避免类型推断问题 |
| 中文别名 | `物料编码` | `as item_code` | 对应 DDL 列名；若 SQL 带列注释，**须等于** DDL 该列 `comment` |
| 动态日期 | `date_add(now(),-1)` | `current_date()` 或 `${bizDate}` | 视调度方式选择 |
| INSERT | 无 | `INSERT OVERWRITE hive.ai_app${db_para}.t` | 新增写入目标 |
| REFRESH | 无 | `refresh external table ...` | 头尾必加 |
| w_insert_dt | 无 | `CURRENT_TIMESTAMP()` | 新增审计字段 |

---

## 8. 生成 BI 数据集 SQL（列名回映射）

在 AI_APP 表已按 DDL 使用**英文列名**落表后，若需为 FineBI **新建或替换数据集**，使报表侧字段名与改造前**原数据集输出列**一致，应额外生成**仅用于数据集定义的查询 SQL**（不做 `INSERT` / `refresh`），列映射规则如下。

### 固定写法

- **形态**：最外层 `SELECT` 逐列写为 **`{DDL 英文字段名} AS {数据集原字段名}`**（左为 Hive/表物理列名，右为 FineBI 原 SELECT 中的**输出别名**或元数据中的展示名）。
- **对应关系**：每一业务列均满足「DDL 列名 → AS → 原数据集字段名」；列顺序建议与原 FineBI 数据集 `SELECT` 列表一致，便于业务核对。数据类型要与原数据集的数据类型保持一致
- **`{数据集原字段名}` 来源**：以 `get_bi_dataset_metadata` / 原 FineBI SQL 中**输出列别名**为准，保证与已有报表、组件字段绑定一致。
- **引号**：原字段名为中文、含空格或与关键字冲突时，用反引号或双引号包裹 `AS` 右侧别名，与当前 FineBI 数据连接（如 StarRocks）及现网写法一致即可。
- **`w_insert_dt`**：BI 不展示则可不在本 `SELECT` 中列出；需要展示时再 `t.w_insert_dt AS ...` 映射到原口径或固定中文名。
- **`时间字段`** 所有时间字段，要转成时间类型， cast(xxx as datetime) 
### 示例

```sql
-- 原数据集曾使用中文别名「情景编码」「金额」等；物理表列为 scene_code、amount
SELECT
   t.scene_code                      AS `情景编码`
  ,t.scene_desc                      AS `情景描述`
  ,t.amount                          AS `金额`
  ,cast(t1.count_date as datetime)   AS `统计时间`
FROM hive.ai_app.app_sxbg_fin_profit_statement_dtl t
```

### 与 §2 / §3 的关系

- **落表（DDL + SH）**：内层仍按 §2、§3 使用英文列名写入 `ai_app` 表。
- **BI 数据集 SQL**：仅在最外层查询上增加「**英文物理列 `AS` 原字段名**」映射，**不改变**表结构；若原字段名与 DDL `comment` 不同，右侧仍以**原数据集字段名为准**（本段专管 BI 展示名，与 §3「行尾注释须等于 DDL comment」不冲突：行尾注释针对 SH 内 ETL SQL，而非本 BI 映射 SQL）。
