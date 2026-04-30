# FineBI数据集转 AI_APP 消费场景 - 转换示例

> 本文件是 [SKILL.md](SKILL.md) 的支撑文件，展示从 FineBI 数据集 到 AI_APP DDL/SH 的完整端到端转换过程。

## 示例：转换财务域数据集

### 输入
```bash
/finebi-to-ai-app  数据集名：商显_财务_02_损益_新_1215
```

### 命名判断
- 原始数据集名称：`商显_财务_02_损益_新_1215`
- 建议落仓层级：`ai_app`
- **BG**：路径与主题属商显 → 取 [naming-standard.md](naming-standard.md) 商用显示 BG 简写 `sxbg`
- **domain**：财务损益 → `fin`
- **表名语义**：`profit_statement` + 粒度 `dtl` → `profit_statement_dtl`
- 建议目标表名：`app_sxbg_fin_profit_statement_dtl`（`app_{bg}_{domain}_{表名语义}`）
- 建议工作流名：`APP_SXBG_FIN_PROFIT_STATEMENT_DTL_WF_D`（`{表名大写}_WF_D`，不加 `AI_APP_` 前缀）
- 建议源象目录：`离线作业/AI_APP/SXBG_商显/FIN_财务`（路径模板 `AI_APP/{BG目录}/{BU目录}/{领域目录}`：本例有 `domain=fin` 无 `bu`，故 **BG 必填** + **领域可选**；各段取 **「生成目录」**，勿用纯中文「商显」等作文件夹名）
- 命名说明：必选 `bg` 段不可省略；`fin` 为主题领域而非 BG；不直接复用 `02_1215` 这类无业务语义编号

### 生成DDL文件
文件名：`APP_SXBG_FIN_PROFIT_STATEMENT_DTL_DDL.sql`

```sql
drop table if exists ai_app${db_para}.app_sxbg_fin_profit_statement_dtl;
create table if not exists ai_app${db_para}.app_sxbg_fin_profit_statement_dtl
(
   line_id                         string          comment '行id'
  ,scene_code                      string          comment '情景编码'
  ,scene_desc                      string          comment '情景描述'
  ,year                            string          comment '年'
  ,period                          string          comment '月'
  ,amount                          decimal(38,8)   comment '金额'
  ,period_date                     string          comment '日期'
  ,w_insert_dt                     string       comment '数仓处理时间'
)
comment '原始数据集：商显_财务_02_损益_新_1215；AI_APP层商显财务损益明细'
row format delimited fields terminated by '\036'
stored as parquet;
```

### 生成SH脚本文件
文件名：`APP_SXBG_FIN_PROFIT_STATEMENT_DTL_SH.sh`

```
INSERT OVERWRITE hive.ai_app${db_para}.app_sxbg_fin_profit_statement_dtl
select
    bfrfd.line_id as line_id,
    bfrfd.scene_code as scene_code,
    ...
    cast(CURRENT_TIMESTAMP()  as string) AS w_insert_dt
from hive.bda${db_para}.bda_fin_rev_fee_day bfrfd
left join hive.dim${db_para}.dim_fin_epm_org dfeo on bfrfd.epm_code = dfeo.name
where 1=1
    and ...
;
"""

# 在StarRocks中执行sql
hh.execute_starRocks_sql(sql)

EOF
```

---

## 源象工作流示例

- 目录：`离线作业目录/AI_APP/SXBG_商显/FIN_财务`
- 工作流：`APP_SXBG_FIN_PROFIT_STATEMENT_DTL_WF_D`
- DDL任务：`APP_SXBG_FIN_PROFIT_STATEMENT_DTL_DDL`
- SH任务：`APP_SXBG_FIN_PROFIT_STATEMENT_DTL_SH`
- 依赖工作流：
  - `BDA_FIN_REV_FEE_DAY_WF_D`
  - `DIM_FIN_EPM_ORG_WF_D`

关键校验点：

- 不要把工作流建到 `APP`
- 不要把工作流命名成小写目标表名 `app_sxbg_fin_profit_statement_dtl`
- 创建完成后，至少与一个已有 AI_APP 流对照，例如 `APP_HR_SXBG_SALES_METRIC_SUM_M_WF_D`

---

## DDL vs SH 对比要点

| 项目 | DDL | SH |
|------|-----|-----|
| 表名格式 | `ai_app${db_para}.app_sxbg_fin_profit_statement_dtl` | `hive.ai_app${db_para}.app_sxbg_fin_profit_statement_dtl` |
| 注释要求 | `comment '原始数据集：商显_财务_02_损益_新_1215；AI_APP层商显财务损益明细'` | 脚本头显式写 `原始数据集：商显_财务_02_损益_新_1215` |
| 命名原则 | `app_{bg必选}_{bu可选}_{domain可选}_{表名语义}`（本例 `sxbg`+`fin`+`profit_statement_dtl`） | 与 DDL 保持一致 |
| 用途 | 在 AI_APP schema 中创建消费层表结构 | 在 StarRocks 中执行 ETL |
