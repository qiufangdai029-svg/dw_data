# AI_APP 层目录与表名命名规范

> 与 [SKILL.md](SKILL.md) 配合使用：生成表名、DDL/SH 文件名、源象工作流物理目录时**优先按本文**。推断 `bg`/`bu`/`domain` 与目录归属时，应综合 **业务包全路径、数据集名、SQL 定义**（见 SKILL 第2步）；无法唯一确定时与用户确认后再定稿。

## 机器可读摘要（执行顺序）

1. **Hive 库名**：固定为 `ai_app`（脚本中写 `ai_app${db_para}` / `hive.ai_app${db_para}`）。
2. **表名模式**：`app_{bg}_{bu}_{domain}_{表名语义}`（与 SKILL / standards / examples 中写法一致），其中：
   - `bg`：**必选**，取下表「BG」列的**简写**（小写，与下表一致）。
   - `bu`：**可选**；仅当数据集明确归属某 BU/部门时插入，取「BU&部门」简写。
   - `domain`：**可选**；仅当需要区分业务领域时插入，取「领域」简写（勿与 `bg` 混淆：如财务口径用 `fin`，商显归属仍由 `sxbg` 表达）。
   - `表名语义`：英文蛇形，表达主题 + 可选粒度（如 `profit_statement_dtl`、`sales_metric_sum_m`）；禁止流水号/中文拼音随意缩写。
3. **段间连接**：一律**单下划线** `_`；全名仅 `[a-z][a-z0-9_]*`，总长建议 ≤60。
4. **源象目录（相对「离线作业」，根为 `AI_APP`）**：
   - **标准多级路径**（文件夹名一律为对应码表的 **「生成目录」**）：
     ```
     AI_APP/{BG目录}/{BU目录}/{领域目录}
     ```
     - **`{BG目录}`**：**必填**，取 BG 表该行 **「生成目录」**（如 `SXBG_商显`、`HQ_平台`）。
     - **`{BU目录}`**：**可选**，仅当表名或业务归属含 `bu` 段、且能映射到 BU 表时，取 BU 表 **「生成目录」**（如 `CTD_消费者终端`）；无 `bu` 则**不占路径段**（不要建空目录名）。
     - **`{领域目录}`**：**可选**，仅当表名或业务口径含 `domain` 段、且能映射到领域表时，取领域表 **「生成目录」**（如 `FIN_财务`）；无 `domain` 则**不占路径段**。
   - **段顺序固定**：先 BG，再 BU（若有），再领域（若有）。与 Hive 表名 `app_{bg}_{bu}_{domain}_…` 中段的出现顺序一致。
   - **平台集团向例外**：跨 BG 集团口径落在 `HQ_平台` 下时，可在其后直接使用已约定目录名 `集团质量` | `集团运营`（非 BU/领域「生成目录」列值；以源象已发布目录为准）。
   - 下节「源象一级目录」九个中文名为 Excel **归类名**；**物理目录勿用纯中文**，一律用各表「生成目录」。
5. **命名冲突**：同 bg/bu/domain 下主题重复时，在**表名语义**段增加区分词（如 `_intl`、`_domestic`），不得改动已标准化的 bg/bu/domain 码。

---

## 表名结构

```
命名：app_{bg必选}_{bu可选}_{domain可选}_{表名语义}
```

示例（说明用，非真实表；工作流名见 SKILL「`{表名大写}_WF_*`」，不加 `AI_APP_` 前缀）：

- 仅 BG + 主题：`app_sxbg_sales_outbound_dtl`
- BG + domain + 主题 + 粒度：`app_sxbg_fin_profit_statement_dtl`
- BG + domain + 主题（含粒度后缀）：`app_mbg_mfg_workorder_sum_d`
- BG + BU + 主题：`app_ac_cmpf_component_issue_dtl`

---

## 源象工作流目录（相对「离线作业」）

**路径模板**（`{BU目录}`、`{领域目录}` 无则整段省略，不留空段）：

```
离线作业/AI_APP/{BG目录}[/{BU目录}][/{领域目录}]
```

| 段 | 必填 | 取值 |
|----|------|------|
| `AI_APP` | 是 | 与 SKILL 中 `wsId`/目录约定一致，勿建到 `APP` |
| `{BG目录}` | 是 | BG 表 **「生成目录」** |
| `{BU目录}` | 否 | BU&部门 表 **「生成目录」**，与表名 `bu` 段一致时启用 |
| `{领域目录}` | 否 | 领域 表 **「生成目录」**，与表名 `domain` 段一致时启用 |

**BG 简写 → `{BG目录}`（即 BG 表「生成目录」，不确定时问用户）**：

| BG 简写 | 一级物理目录（生成目录） |
|---------|--------------------------|
| `hq` | `HQ_平台` |
| `ac` | `AC_部件` |
| `sxbg` | `SXBG_商显` |
| `cds` | `CDS_算力` |
| `qcdz` | `QCDZ_汽车电子` |
| `su` | `SU_孵化` |
| `pe` | `PE_电力电子` |
| `rbt` | `RBT_机器人` |
| `mbg` | `MBG_制造` |
| 跨 BG 集团口径 | 通常落在 `HQ_平台` 下，二级 `集团质量` / `集团运营` |
| 其他 BG | 一律以 **BG（业务群）→ 简写 / 生成目录** 表为准 |

> 仅 BG、无 `bu`/`domain` 时路径为 `AI_APP/AC_部件/…` 止于 BG；若表名含 `bu`（如部件工厂场景），则为 `AI_APP/AC_部件/CMPF_部件工厂/…`（以源象已建目录为准）。

---

## BG（业务群）→ 简写 / 生成目录 / 含义

| BG | 简写 | 生成目录 | 含义 |
|----|------|----------|------|
| 商用显示BG | `sxbg` | SXBG_商显 | display solution Business Group |
| 平台 | `hq` | HQ_平台 | Headquarters |
| 业务孵化BG | `su` | SU_孵化 | Startup unit/Strategic unit |
| 制造BG | `mbg` | MBG_制造 | Manufacturing Business Group |
| 汽车电子BG | `qcdz` | QCDZ_汽车电子 | Auto Electronics Business Group |
| 部件BG | `ac` | AC_部件 | Auto Components Business Group |
| 算力BG | `cds` | CDS_算力 | Compute Design Services |
| 机器人BG | `rbt` | RBT_机器人 | Robot Business Group |
| 电力电子BG | `pe` | PE_电力电子 | Power Electronics Business Group |

---

## BU&部门 → 简写 / 生成目录 / 含义


| BU&部门 | 简写 | 生成目录 | 含义 |
|---------|------|----------|------|
| 高职教行业事业部 | `he` | HE_高职教 | Higher Education Division |
| 餐饮事业部 | `fb` | FB_餐饮 | Food & Beverage Division |
| 音视频事业部 | `av` | AV_音视频 | Audio Video |
| 青松光电 | `qs` | QS_青松光电 | 青松首字母 |
| 集采虚拟事业部 | `vp` | VP_集采虚拟 | 虚拟采购 |
| 金融行业事业部 | `fs` | FS_金融 | Financial Services Division |
| 部件工厂 | `cmpf` | CMPF_部件工厂 | Component Factory |
| 运营商行业事业部 | `cpt` | CPT_运营商 | Carrier Product & Tech |
| 运动器材及服务事业部 | `spt` | SPT_运动器材 | Sports & Service |
| 轮椅事业部 | `wh` | WH_轮椅 | Wheelchair Division |
| 车灯电子事业部 | `le` | LE_车灯 | 车灯 |
| 贝特事业部 | `btd` | BTD_贝特 | 贝特首字母 |
| 计算设备与电源事业部 | `cmp` | CMP_计算设备电源 | Compute |
| 触控事业部 | `tch` | TCH_触控 | Touch |
| 虚拟人类事业部 | `vhd` | VHD_虚拟人类 | Virtual Human |
| 能源行业事业部 | `ned` | NED_能源 | Energy |
| 绮音科技 | `qyd` | QYD_绮音 | 首字母 |
| 磁性器件事业部 | `mag` | MAG_磁性器件 | Magnetic |
| 电源研发中心 | `pdr` | PDR_电源研发 | Power Development Research |
| 电源事业部 | `pwr` | PWR_电源 | Power |
| 电控事业部 | `ecu` | ECU_电控 | Electronic Control |
| 电商事业部 | `ec` | EC_电商 | Electronic Commerce |
| 物业运营部 | `pod` | POD_物业运营 | 物业Property |
| 清洁机器人事业部 | `crb` | CRB_清洁机器人 | Cleanrobot |
| 消费者营销平台 | `cmkt` | CMKT_消费者营销 | 消费者营销 |
| 消费者终端事业部 | `ctd` | CTD_消费者终端 | Consumer Terminal Division |
| 海外OBM事业部 | `obm` | OBM_海外OBM | 通用缩写 |
| 曼瑞事业部 | `mrd` | MRD_曼瑞 | 首字母 |
| 暖通事业部 | `hvac` | HVAC_暖通 | 行业标准词 |
| 普教行业事业部 | `k12` | K12_普教 | K12教育 |
| 整机工厂 | `asmf` | ASMF_整机工厂 | 组装Assembly |
| 掌锐事业部 | `zrd` | ZRD_掌锐 | Zhang Rui Division |
| 投影事业部 | `pd` | PD_投影 | Projection Division |
| 户用储能事业部 | `hes` | HES_户用储能 | 户用储能Home Energy Storage |
| 开得联 | `kdl` | KDL_开得联 | 首字母 |
| 工业温控事业部 | `itd` | ITD_工业温控 | Industrial Thermal Division |
| 工业PC事业部 | `ipc` | IPC_工业PC | Industrial PC Division |
| 客户服务中心 | `csd` | CSD_客户服务中心 | Customer Service Division |
| 国内线上营销事业部 | `dod` | DOD_国内线上营销 | Domestic Online Division |
| 国内分支机构管理平台 | `dbp` | DBP_国内分支机构 | Domestic Branch Platform |
| 商用软件事业部 | `sw` | SW_商用软件 | 软件Software |
| 商显板卡事业部 | `dbd` | DBD_商显板卡 | display board Division |
| 厦门部件事业部 | `xmd` | XMD_厦门部件 | 厦门部件 |
| 医疗行业事业部 | `med` | MED_医疗 | Medical |
| 北京ODM事业部 | `odm_bj` | ODM_BJ_北京ODM | 北京ODM |
| 创新家电事业部 | `iad` | IAD_创新家电 | Innovation Appliance Division |
| 出行电子事业部 | `mtd` | MTD_出行电子 | Mobility Tech Division |
| 冰洗厨事业部 | `mdd` | MDD_冰洗厨 | Major Domestic Appliances |
| 关节机器人事业部 | `hrd` | HRD_关节机器人 | Joint Robot Division |
| 党政行业事业部 | `gcd` | GCD_党政行业 | Government Communist Division |
| 充电桩事业部 | `cpd` | CPD_充电桩 | Charging Pile Division |
| 健康管理事业部 | `hld` | HLD_健康管理 | Health Division |
| 供应链服务事业部 | `scsd` | SCSD_供应链服务 | Supply Chain Service Division |
| 仙视子公司 | `xs` | XS_仙视 | 首字母 |
| 人体工学椅事业部 | `ergo` | ERGO_人体工学椅 | 人体工学 |
| UPS事业部 | `ups` | UPS_不间断电源 | 通用缩写 |
| TV事业部 | `tv` | TV_电视 | 通用缩写 |
| SMB与行业孵化事业部 | `smb` | SMB_行业孵化 | 直接取SMB |
| ODM事业部 | `odm` | ODM_代工 | 通用缩写 |
| MNT事业部 | `mnt` | MNT_显示器 | 显示器缩写 |
| C_Lab事业部 | `clab` | CLAB_实验室 | 实验室 |
| 审计 | `aud` | AUD_审计 | Audit — 行业通用缩写 |
| 风控 | `rsk` | RSK_风控 | Risk Kontrol |
| 信息中心 | `it` | IT_信息中心 | Information Technology |
| 品牌中心 | `brc` | BRC_品牌 | Brand Center |
| 知识产权中心 | `ipr` | IPR_知识产权 | Intellectual Property Rights — 行业标准缩写 |
| 总经办 | `gmo` | GMO_总经办 | General Manager's Office |
| 研究院 | `ri` | RI_研究院 | |

---

## 领域 → 简写 / 生成目录 / 含义

| 领域 | 简写 | 生成目录 | 含义 |
|------|------|----------|------|
| 人力 | `hr` | HR_人力 | Human Resources（国际通用标准） |
| 售后 | `csm` | CMS_售后 | After-sales 的缩写 |
| 供应链 | `scm` | SCM_供应链 | Supply Chain Management（行业标准） |
| 研发 | `rd` | RD_研发 | Research Dev |
| 营销 | `sd` | SD_营销 | Sales Division |
| 制造 | `mfg` | MFG_制造 | Manufacturing（制造业标准缩写） |
| 财务 | `fin` | FIN_财务 | Finance |
| 行政 | `adm` | ADM_行政 | Admin |
| 质量 | `qa` | QA_质量 | quality |
| 运营 | `op` | OP_运营 | operation |
| 公共 | `comm` | COMM_公共 | common |

---

## 与 SKILL 中「业务域映射」的关系

- **表名**：一律先定 **BG**，再按需插入 **BU / domain**，最后接英文蛇形**表名语义**；`SKILL.md` 中的「业务域映射表」仅用于从 FineBI 路径/关键词快速挑选 **domain** 简写，**不得**与本文「领域」表冲突（如财务统一为 `fin`，营销/销售统一为 `sd`）。
- **粒度**：遵循 SKILL「粒度映射」（`dtl` / `sum` / `d` / `m` 等），写在**表名语义段末尾**（如 `…_sum_m`）。

---

## 维护说明

若更新：请同步更新本文件中的表格，并检查 `SKILL.md` 第 2 步、`standards.md` / `examples.md` 中的示例表名是否仍与本文 BG/BU/domain 码一致。
