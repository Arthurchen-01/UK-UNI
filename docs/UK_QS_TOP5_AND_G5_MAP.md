# 英国 QS 2027 前 5 vs G5 vs 本仓 7 校（UK7）对照与覆盖地图

选校时最常见的混淆是把「**英国 QS 前 5**」与「**G5 超级精英大学**」划等号。本文基于 **QS World University Rankings 2027**（2026-06-18 发布）与本仓实测索引数据，厘清三组名单及各自在本仓的数据覆盖深度。

---

## 一、三组名单一次看清

- **英国 QS 2027 前 5**（综合排名）：帝国理工、牛津、剑桥、UCL、**爱丁堡**
- **G5**（传统研究型精英联盟）：帝国理工、牛津、剑桥、UCL、**LSE**（社科专精，不进入综合 QS 前 5）
- **本仓 UK7**：上述 **G5 全部 5 校 + 爱丁堡 + KCL**（KCL 在 QS 2026 曾列 #31 为英国第 5，QS 2027 为 #37 英国第 6）

| 英国排名 (QS 2027) | 学校 | QS 2027 世界排名 | 是否 G5 | 学院制 / 选校特点 | 2027 Entry 关键笔试变动 |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **UK #1** | Imperial College London（帝国理工） | **#2** | 是 | 中央院系制；理工强校 | 生物科学 / 生化 / 生物技术 / 微生物 / 生态学改考 `ESAT (M1+Chem+Bio)` |
| **UK #2** | University of Oxford（牛津） | **#4** | 是 | 学院制；牛剑不可同年兼报 | 详见 `data/oxford/oxford_course_admission_requirements_2027.csv` 与 `data/uatuk_2027_test_matrix.csv` |
| **UK #3** | University of Cambridge（剑桥） | **#6** | 是 | 学院制（含 1 月成熟轮）；牛剑不可同年兼报 | 数学 `G100` 改考 `TMUA + 后置 STEP 2&3` |
| **UK #4** | UCL（伦敦大学学院） | **=#8** | 是 | 伦敦综合大校；专业数量多 | 7 个专业新增 `TARA`，经济新增 `TMUA` |
| **UK #5** | University of Edinburgh（爱丁堡） | **#35** | 否 | 苏格兰 4 年制本科为主；无剑桥式冬池 | 按当年官网与 `data/uatuk_2027_test_matrix.csv` 核对 |
| — | LSE（伦敦政经） | 未进综合 QS 前 5 | 是 | 社科/经济/法律专精；不设理工大类 | 留意 2026-08 后逐人数据 s43(2) 豁免（见拒答登记） |
| **UK #6** | King's College London（KCL） | **#37** | 否 | QS 2026 曾 #31（UK #5）；医学/法学/人文强 | 详见 `data/kcl/` 与在线指挥台 |

---

## 二、本仓与在线 API 的分校覆盖地图

下表严格区分三个容易混用的计数来源：
1. **在线 API `byGroup`**（`GET /api/foi/stats`，合计 **17,412** 条）
2. **仓库 `indexes/by_school/` 分片 CSV 行数**（不含表头，8 个分片合计 **17,412** 条）
3. **37 机构全量台账**（`indexes/by_school/uk6_wdtk_37orgs_coverage.csv`，记录含 KCL 与爱丁堡在内的 WDTK 全量请求计数）

| 学校 / 组别 | 在线 API `byGroup` | 分片 CSV（不含表头行数） | 37 机构台账全量计数 | 主要结构化数据目录 |
| :--- | :---: | :--- | :---: | :--- |
| 剑桥中央 (`CAM`) | 4,096 | `cambridge_central_foi_ids.csv` (4,096) | 5,589 (`university_of_cambridge`) | `data/cambridge/` |
| 剑桥学院 (`CAM_COL`) | 2,496 | `cambridge_colleges_foi_ids.csv` (2,432) | 按 29+ 学院分列 | `data/cambridge/` + `indexes/official_foi_registries/cambridge_foi_2026_manifests.json`、`cambridge_122_tables_catalog.csv` |
| 牛津中央 (`OXF`) | 3,312 | `oxford_central_foi_ids.csv` (3,312) | 主索引收录 | `data/oxford/` |
| 牛津学院 (`OXF_COL`) | 1,677 | `oxford_colleges_foi_ids.csv` (1,510) | 主索引收录 | `data/oxford/` |
| 帝国理工 (`IC`) | 1,323 | `imperial_foi_ids.csv` (1,323) | 2,241 (`imperial_college_london`) | `data/imperial/` + `imperial_official_foi_files.csv`、`imperial_studentinfo_foi_files.csv` |
| UCL (`UCL`) | 2,322 | `ucl_foi_ids.csv` (2,322) | 3,558 (`ucl`) | `data/ucl/` + `ucl_china_foi_inventory.csv` |
| LSE (`LSE`) | 1,775 | `lse_foi_ids.csv` (1,775) | 2,187 (`lse`) | `data/lse/` + `lse_foi_refusals_2026.csv` |
| KCL (`KCL`) | 38 | 并入 `kcl_edinburgh_other_foi_ids.csv` (642) | **2,438** (`kings_college_london`) | `data/kcl/` + `wdtk_kcl_edinburgh_slug_ids.csv` (共 2,197 行) + `kcl_foi_score_lead_registry.csv`、`kcl_foi_refusal_disclosures.csv` |
| 爱丁堡 (`EDI`) | 16 | 并入 `kcl_edinburgh_other_foi_ids.csv` (642) | **1,498** (`university_of_edinburgh`) | `data/edinburgh/` + `wdtk_kcl_edinburgh_slug_ids.csv` (共 2,197 行) |
| 其他 (`OTHER`) | 357 | 并入 `kcl_edinburgh_other_foi_ids.csv` (642) | — | — |
| **主索引合计** | **17,412** | **17,412** | — | `indexes/master_foi_index_all.csv` |

> [!IMPORTANT]
> 为什么 KCL 和爱丁堡在 `/api/foi/stats` 中仅显示 `38` 与 `16`？因为 `17,412` 条主检索索引最初以 G5 本科申请请求为主体构建；KCL 与爱丁堡的完整 WDTK 抓取量分别记录在 **`uk6_wdtk_37orgs_coverage.csv`**（`2,438` 与 `1,498`），其本科/招生相关 WDTK slug 清单则提取在 **`wdtk_kcl_edinburgh_slug_ids.csv`**（`2,197` 行），两校的多年分池录取率统计位于 `data/kcl/` 与 `data/edinburgh/`。

---

## 三、在线指挥台覆盖范围

<https://england.samuraiguan.cloud/> 为**英本六校联合录取与面试决策指挥台**：
- 完整交互覆盖：**剑桥（+29 学院）/ 帝国理工 / UCL / KCL / 爱丁堡 / LSE**，共 **596 个专业**
- 附加：**牛津亮点**视图（牛津完整本科统计、学院与生源地 CSV 另在仓库 `data/oxford/` 内提供）

---

## 四、选校组合常见对照提醒

1. **剑桥 vs 牛津**：同年 UCAS 只能二选一；比较两校时务必对照相同 Entry Year 与相同费别/生源地口径。
2. **帝国理工 vs 爱丁堡 / UCL / KCL**：帝国理工以理工与医学为主、UCL 学科最全、爱丁堡兼顾综合与苏格兰 4 年制体系、KCL 医学与人文社科见长；若冲刺组合中多校同时踩中 `ESAT` / `TMUA` / `TARA` 新政，应评估笔试时间冲突与备考负荷。
3. **LSE 的数据透明度变化**：LSE 在 2026-08 后援引 s43(2) 商业利益豁免不再提供逐人申请明细，解读最新周期时必须参考 `indexes/official_foi_registries/lse_foi_refusals_2026.csv` 并注明边界。
4. **剑桥 1 月成熟轮**：仅适用于符合成熟学生资格（如 21+）的申请者，且 St Edmund's / Wolfson / Hughes Hall 1 月轮次无冬池互救，必须只看真直申率 `DOff/App`。
