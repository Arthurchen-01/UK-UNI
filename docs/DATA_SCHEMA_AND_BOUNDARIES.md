# 数据表结构、口径铁律与已知数据边界

本文是 `UK-UNI` 仓库的口径与 schema 参考规范，供人工核验与 AI 代理在读取前统一理解。**任何分析结论若违反以下口径铁律，均应视为无效或需要标注修正。**

---

## 一、核心口径铁律（6 条）

### 1. 先定分母与池子，严禁混算
- 任何录取率、Offer 数或分数均值都必须明确所属池子：**中国籍（China domicile）** / **Overseas 海外费率** / **Home 本土费率** / **全口径（All）**。
- 不同池子的竞争强度和费别配额差异很大；若某份表格只有 Overseas 或全口径数据，不得当作中国籍精确录取率引用，只能显式标明代理口径。

### 2. 年份统一标明 Entry Year，注意考试切换断点
- 本仓口径：`2027 Entry` = 本届，`2026` = 上一届，`2025` = 上上届。
- **ESAT 自 2025 Entry 才首考**；此前剑桥理工相关学科使用的是 **ENGAA / NSAA**，禁止把旧考试分数直接与 ESAT 数值混排或跨年求平均。
- 涉及申请/发榜年份（calendar year）与入学年份（Entry Year）混写的原始 FOI，务必先核对标题与表头再引用。

### 3. 剑桥 1 月成熟轮特殊计算口径
- St Edmund's / Wolfson / Hughes Hall 的 **1 月成熟轮**没有冬池互救机制。
- 评估申请者直申成功率时，必须看 **真直申率 `DOff/App`**，严禁将 `WPOffOth`（来自其他学院冬池的录取）混入分子，否则会严重高估直申概率。

### 4. 小样本抑制标记不等于 `0`
- 英国高校基于 GDPR 与防识别原则，经常在表格中写入 `<5`、`*`、`Redacted` 等抑制标记。
- 这些标记代表「存在受抑制数值或未披露」，**严禁替换为 `0` 或直接丢弃后改写总计**。做汇总计算时必须保留原标记并注明区间上下界或不可加总。

### 5. 确认永久拿不到的 4 类数据（严禁脑补推算）

| 缺失类别 | 涉及学校 | 已知核实依据 / 状态 |
| :--- | :--- | :--- |
| 「AP 实考分数 × 录/拒」交叉表 | 全 G5 | 帝国理工 `IMPFOI-26-048` 仅提供人数口径，无实考分数段与录/拒交叉 |
| 「未获面邀 vs 面拒」的笔试分拆 | 剑桥 / UCL / LSE | 现有公开披露不支持将该两类拒信按笔试分数单独拆开 |
| 2026-08 之后的逐人申请明细 | LSE | 见 `indexes/official_foi_registries/lse_foi_refusals_2026.csv`（2026-08-01 援引 `s43(2)` 商业利益豁免拒答；对照 2025 年 `FOI 6142` 曾披露 BSc Economics 逐人行） |
| 2027 Entry 预统计 | 剑桥 | 援引 `s22(1)` 拒答（拟未来公开发布豁免） |

> 另附 `indexes/official_foi_registries/lse_foi_refusals_2026.csv` 内已记录的其他 2026 拒答示例：`2026-09-24` 多条件 Home 汇总统计因 `s12` 成本上限（18 小时）拒答；`2026-02-11` BSc Actuarial Science with placement year 统计因 `s43(2)` 拒答；`2026-04-10` BSc Economics and Data Science 的 TMUA 统计为 `not held`（新开专业首招进行中）。

### 6. 2027 Entry 重要笔试新政（必须逐校核查）
- **帝国理工（Imperial）**：生物科学 / 生化 / 生物技术 / 微生物 / 生态学改考 **`ESAT (M1+Chem+Bio)`**
- **剑桥（Cambridge）**：数学 `G100` 改考 **`TMUA + 后置 STEP 2&3`**
- **UCL**：**7 个专业新增 `TARA`**，经济新增 **`TMUA`**

---

## 二、核心索引与数据文件 Schema（已实测表头）

### 1. 通用核心文件

| 文件路径 | 记录数（不含表头） | 主要字段 / 说明 |
| :--- | :---: | :--- |
| `data/uk6_programmes_flat.csv` | `596` | `id, school, schoolCn, unit, dept, ucas, track, y, cnStatus, qualityNote, bench, cond, hasInterview, medCode, isGenCourse, tmuaKey` |
| `data/uk6_dashboard_data.json` | — | 六校联合指挥台结构化 JSON 数据包 |
| `data/uatuk_2027_test_matrix.csv` | — | 2027 Entry 笔试矩阵（仓内同步配套原始课程列表 `data/uatuk_2027_course_list_raw.txt`） |
| `indexes/master_foi_index_all.csv` | `17,412` | `id, slug, public_body_url, public_body_name, created_at, described_state, data_availability, category, clean_title_zh, title, years, subjects, metrics, data_att_count, att_names, summary_zh, key_numbers, model, url` |
| `indexes/manifest.json` | — | 仓库文件清单（含 SHA-256、行数、用途），建议 AI 优先读取 |
| `indexes/high_value_foi_quick_ids.md` | — | 高价值 FOI 快速索引表 |

### 2. 分校索引与 37 机构台账 (`indexes/by_school/`)

| 文件路径 | 记录数（不含表头） | 表头 / 用途 |
| :--- | :---: | :--- |
| `cambridge_central_foi_ids.csv` | `4,096` | 剑桥中央 FOI ID 索引 |
| `cambridge_colleges_foi_ids.csv` | `2,432` | 剑桥学院 FOI ID 索引 |
| `oxford_central_foi_ids.csv` | `3,312` | 牛津中央 FOI ID 索引 |
| `oxford_colleges_foi_ids.csv` | `1,510` | 牛津学院 FOI ID 索引 |
| `imperial_foi_ids.csv` | `1,323` | 帝国理工 FOI ID 索引 |
| `ucl_foi_ids.csv` | `2,322` | UCL FOI ID 索引 |
| `lse_foi_ids.csv` | `1,775` | LSE FOI ID 索引 |
| `kcl_edinburgh_other_foi_ids.csv` | `642` | KCL / 爱丁堡及其他机构并入分片 |
| `uk6_wdtk_37orgs_coverage.csv` | `37` | `group, auth, slugs_total, json_fetched, unfold_count, successful, partially_successful, refused, att_files, ug_adm_cnt, int_total, int_succ, int_att_files, test_score_cnt, china_cnt`（含 KCL `2,438`、爱丁堡 `1,498` 全量计数） |
| `wdtk_kcl_edinburgh_slug_ids.csv` | `2,197` | `auth, id, slug, created_at, described_state, title, url`（KCL 与爱丁堡本科/招生相关 slug） |

> 口径说明：`indexes/by_school/` 8 个分片合计 `4,096 + 2,432 + 3,312 + 1,510 + 1,323 + 2,322 + 1,775 + 642 = 17,412`，与在线 API `/api/foi/stats` 返回的 `totalRequests = 17,412` 完全一致；两者的差别仅在于分组标签规则（API `byGroup` 为 `CAM: 4096, CAM_COL: 2496, OXF: 3312, OXF_COL: 1677, UCL: 2322, LSE: 1775, IC: 1323, KCL: 38, EDI: 16, OTHER: 357`，合计同为 `17,412`）。

### 3. 官方 FOI 登记与专项目录 (`indexes/official_foi_registries/`)

| 文件路径 | 记录数（不含表头） | 实测表头 / 说明 |
| :--- | :---: | :--- |
| `imperial_official_foi_files.csv` | `81` | `cat, file, url` |
| `imperial_studentinfo_foi_files.csv` | — | 帝国理工 studentinfo 官方披露索引 |
| `ucl_china_foi_inventory.csv` | `10` | `ref, date, definition, cycle, level, granularity, what_is_in_it, suppression, note, attachment, status` |
| `kcl_foi_score_lead_registry.csv` | `12` | `ref, date, subject, carries, where, confirmed, note` |
| `kcl_foi_refusal_disclosures.csv` | `11` | `问题, 状态, KCL 的回答/理由, 出处` |
| `lse_foi_refusals_2026.csv` | `4` | `date, request, exemption, reason` |
| `cambridge_foi_2026_manifests.json` | — | 剑桥 2026 相关 FOI 清单 JSON |
| `cambridge_122_tables_catalog.csv` | `121` | `file_name, module_category, total_records_rows, file_size_kb, column_fields` |
| `interview_catalog_609.csv` | `609` | `auth, slug, title, created_at, described_state, is_ug, is_test, is_china, att_urls, dl_files_count, url` |
| `spreadsheets_2730_index.csv` | `2,730` | `auth, slug, file, ext, bytes, sheets, head, rel_path` |

### 4. 分校数据目录 (`data/<school>/`)

- `data/cambridge/`：中央与学院 `ESAT` / `TMUA` / `LNAT`、H100 分学院与历年、成熟学院 15 年直申 vs 冬池、RDS 14 维矩阵、目标专业 A-Level 成绩分布
- `data/oxford/`：2021–2025 本科统计、生源地、科目、学院画像、A-Level 成绩分布、UCAS 时序及 2027 录取要求表
- `data/imperial/`：中国 pool 官方 FOI、ESAT/TMUA 分档与结果、AP-only offer 计数、面试阶段结果、A-Level 实考成绩分布及 `ic_dashboard_data.json`
- `data/ucl/`：官方院系多年数据、中国 vs 全口径专业对比、2026 offer holder 笔试统计与 2027 门槛/笔试表
- `data/edinburgh/`：中国 vs 全口径多年数据、Home vs Overseas 宽表与医学分生源地 FOI 表
- `data/lse/`：中国 3 年概览及 2026 拒答记录
- `data/kcl/`：5 周期官方录取表、中国 vs 全口径多年对比及医学漏斗表

---

## 三、AI 与人工复核检查清单

- [ ] 每个录取率旁边都标清了 **Entry Year** 与 **分母池子**（中国籍 / Overseas / Home / 全口径）？
- [ ] 没有把 2025 Entry 之前的 ENGAA / NSAA 与 ESAT 直接混算或求平均？
- [ ] 剑桥 1 月成熟轮仅使用了 **`DOff/App`**，未混入 `WPOffOth`？
- [ ] 所有 `<5`、`*`、`Redacted` 原样保留，未当作 `0`？
- [ ] 未对 4 类永久缺失数据做主观估算或伪造数字？
- [ ] 已对照 **2027 Entry 笔试新政**（IC 5 个生物方向、剑桥 `G100`、UCL 7 个 TARA 专业 + 经济 TMUA）？
- [ ] 每条核心结论都附带可追溯的 **FOI ID/slug + 文件名 + URL**？

---

## 四、隐私与开源边界

- 本仓库仅收录公开招生统计、WDTK 公开 FOI 索引及分析方法论，**不含任何个人身份信息、个人成绩单、个人联系方式或本地磁盘路径**。
- 所有数据仅供学术选校研究与讨论使用，不代表任何高校官方立场或录取保证。
