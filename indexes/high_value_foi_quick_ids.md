# 英国 7 校高价值 FOI / WDTK 速查编号卡

> **范围与核验原则**：收录英国 7 所核心高校（**Cambridge、Oxford、Imperial、UCL、Edinburgh、LSE、KCL**，QS 2027 Top 5 + LSE + KCL）经本地归档实测核验的高价值官方 FOI 编号与 WhatDoTheyKnow（WDTK）请求 `slug`。每一条 ID、`slug`、标题、年份、附件状态与链接均取自真实公开记录，不含个人隐私或推测条目。

---

## AI 与检索器如何使用本速查卡

1. **查结构化详情（优先）**：若条目带有 WDTK `slug`（如 `2025_china_x_tmua_x_outcome`），直接调用站内 API：
   ```text
   https://england.samuraiguan.cloud/api/foi/detail?slug=<slug>
   ```
   获取元数据、状态、附件清单与摘要（若接口无记录，再回退到 WDTK 原页）。
2. **查原始信函与附件（一手核验）**：
   ```text
   https://www.whatdotheyknow.com/request/<slug>
   ```
   核对官方答复信中的统计口径（如 `domicile` vs `nationality`、`UCAS cycle` vs `entry year`、是否含 `<=5` 掩码）。
3. **查高校官方 Publication Scheme**：帝国理工（`IMPFOI-`）、UCL（部分官网编号）等直接给出学校官网 PDF/XLSX 直链，无需经 WDTK 中转。
4. **先看文末「已知拒答 / 豁免边界」**：避免对已明确按 `s12` / `s14` / `s21` / `s22` / `s36(2)(c)` / `s40` / `s43(2)` 或苏格兰 FOISA 拒答的粒度发起重复查证或无效申请。

> **本地 WDTK 全量库规模快照**（源自 37 机构台账及 G5 本科索引库）：
> - Cambridge 主站 `5,589`（成功 `2,488` / 部分 `685` / 拒答 `385`）+ 31 学院合计 `4,365`（成功 `1,985` / 部分 `759` / 拒答 `329`）
> - Oxford 主站与学院本科索引 `4,993`（其中主站 `3,312`）
> - Imperial `2,241`（成功 `858` / 部分 `380` / 拒答 `135`）
> - UCL `3,558`（成功 `1,500` / 部分 `568` / 拒答 `128`）
> - Edinburgh `1,498`（成功 `708` / 部分 `253` / 拒答 `41`）
> - LSE `2,187`（成功 `914` / 部分 `306` / 拒答 `78`）
> - KCL `2,438`（成功 `1,043` / 部分 `283` / 拒答 `83`）

---

## 1. University of Cambridge（剑桥，QS #6）

> 主站与 31 学院是相互独立的 FOI 法人实体；面试评分与学院级细表通常需查具体学院 `slug`，主站主要持有笔试（ESAT / TMUA / LNAT / STEP）、全校录取及冬/夏池数据。

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `chinese_applicants_step_scores_a_2` | 中国籍数学 G100 申请者 STEP 成绩及各学院录取数据 / Chinese Applicants' STEP Scores and Admissions Data by College (2024–2026) | 2024–2026 | `exam_scores`；中国籍 × 学院 × STEP 2/3 × Winter Pool | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/chinese_applicants_step_scores_a_2) |
| `2026_chinese_undergraduate_admis_2` | 2026 年中国本科申请者分学院分专业录取统计 / 2026 Chinese Undergraduate Admission Statistics | 2026 | `international_chinese`；分学院分专业申请/面试/offer | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/2026_chinese_undergraduate_admis_2) |
| `2025_china_x_tmua_x_outcome` | 2025 年中国籍经济学申请者 TMUA 成绩与录取结果 / 2025 China × TMUA × outcome | 2025（2026-08 提） | `international_chinese`；中国籍 × TMUA × outcome | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/2025_china_x_tmua_x_outcome) |
| `FOI-2026-226` / `admissions_statistics_for_2025_2_3` | 2025–2026 香港及内地申请人自然科学与法律录取统计 / Admissions Statistics for 2025-2026 Hong Kong and Mainland China applicants | 2024–2026 | `international_chinese`；含答复信+数据 PDF（`s40(3A)(a)` 掩码） | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admissions_statistics_for_2025_2_3) |
| `freedom_of_information_request_u_407` | 数学 G100 中国申请人 2025 入学录取数据 / Undergraduate Mathematics (G100) Admissions | 2025 | `international_chinese`；中国籍数学 G100 专题 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/freedom_of_information_request_u_407) |
| `law_m100_admissions_and_lnat_dat` | 法学 M100 中国申请人招生与 LNAT 数据 / Law (M100) Admissions and LNAT Data for Chinese Applicants | 2025 | `international_chinese`；中国籍 × LNAT | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/law_m100_admissions_and_lnat_dat) |
| `hsps_l000_admissions_statistics` | HSPS（L000）中国申请人招生统计 / HSPS (L000) Admissions Statistics for Chinese Applicants (2020–2025) | 2020–2025 | `international_chinese`；人文社科长周期 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/hsps_l000_admissions_statistics) |
| `request_for_admission_data` | 中国籍自然科学（物理方向）录取数据 / Request for admission data | 2024 | `international_chinese`；NatSci Physical 中国籍 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/request_for_admission_data) |
| `FOI-2026-902` / `tmua_and_esat_score_statistics_2` | TMUA 与 ESAT 分数统计（分课程×分学院） / TMUA and ESAT Score Statistics, 2024-25 and 2025-26 | 2024–2026 | `exam_scores`；面试与 offer 最低/25/50/75/最高分（`s40(3A)(a)`） | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/tmua_and_esat_score_statistics_2) |
| `FOI-2026-156` / `esat_statistics_for_2024_2025_an` | 2024–2026 周期 ESAT 统计（工程与自然科学） / ESAT Statistics for 2024, 2025 and 2026 cycles | 2024–2026 | `exam_scores`；申请人与获录者均分 PDF | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/esat_statistics_for_2024_2025_an) |
| `FOI-2026-485` / `esat_scores_for_successful_engin` | 工程成功申请者 ESAT（分学院及本土/国际） / ESAT scores for successful Engineering applicants for international and home | 2026 | `exam_scores`；本土 vs 国际对比（`s40(3A)(a)`） | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/esat_scores_for_successful_engin) |
| `FOI-2025-982` / `esat_score_of_homeoverseas_offer` | 工程 H100 最新周期本土/海外录取者 ESAT 分数 / ESAT score of Home/overseas offer holders | 2025 | `exam_scores`；H100 Home/Overseas 切分 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/esat_score_of_homeoverseas_offer) |
| `FOI-2025-1058` / `FOI-2025-1157` / `esat_score_and_offer_conditions` | 工程 H100 申请者 ESAT 成绩与录取条件 / ESAT Score and Offer Conditions | 2024–2025 | `exam_scores`；ESAT 与 offer 条件对照 | `successful` · 4 附件 | [WDTK](https://www.whatdotheyknow.com/request/esat_score_and_offer_conditions) |
| `esat_score_and_offer_conditions_2` | 化工与生物技术 H810 ESAT 成绩与录取条件 / ESAT Score and Offer Conditions | 2024（2025-11 提） | `exam_scores`；H810 条件对照 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/esat_score_and_offer_conditions_2) |
| `FOI-2026-94` / `computer_science_tmua_scores_of_2` | 计算机科学申请与 offer 者 TMUA 均分 / Computer Science TMUA Scores of Offer Holders (2022–2025) | 2022–2026 | `exam_scores`；与 95/96/97/98/101 共用联合数据表 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/computer_science_tmua_scores_of_2) |
| `FOI-2026-95` / `economics_tmua_scores_of_offer_h_2` | 经济学各学院 TMUA 均分 / Economics TMUA Scores of Offer Holders (2022–2025) | 2022–2026 | `exam_scores`；分学院 4 周期对比 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/economics_tmua_scores_of_offer_h_2) |
| `FOI-2026-96` / `engineering_esat_scores_of_offer` | 工程 ESAT 各科申请人与获录者均分 / Engineering ESAT Scores of Offer Holders (2022–2025) | 2022–2026 | `exam_scores`；分模块均分 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/engineering_esat_scores_of_offer) |
| `FOI-2026-158` / `post_a_level_applicants_esat_per` | A-Level 后申请者 ESAT 表现与录取 / Post-A Level Applicants & ESAT Performance (2025 and 2026) | 2025–2026 | `exam_scores`；gap year / achieved grades 参考 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/post_a_level_applicants_esat_per) |
| `cambridge_lnat_results_2025_2026` | 2025 年 LNAT 分学院分布及法律 A-Level 要求 / Cambridge LNAT Results 2025 | 2025 | `exam_scores`；LNAT × 学院 × 条件 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/cambridge_lnat_results_2025_2026) |
| `reconsideration_pool_2025_2026` | 2025 年补录池（Reconsideration Pool）数据 / Reconsideration Pool 2025 | 2025（2026-04 提） | `winter_summer_pool`；全校八月复议池 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/reconsideration_pool_2025_2026) |
| `winter_pool_for_medcine` | 医学 A100 各学院申请与冬季池提交数 / Winter Pool for Medcine | 2020–2025 | `winter_summer_pool`；各学院 Winter Pool 对比 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/winter_pool_for_medcine) |
| `h810_august_reconsideration_pool_2` | 2026 化工 H810 八月复议池统计 / H810 August Reconsideration Pool Statistics 2026 | 2026 | `winter_summer_pool`；最新夏池/复议池样本 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/h810_august_reconsideration_pool_2) |
| `undergraduate_engineering_offers_7` | 彭布罗克学院工程本科 offer 与冬池统计 / Undergraduate Engineering offers and Winter Pool statistics | 2026 | `winter_summer_pool`；学院级（Pembroke）代表 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_engineering_offers_7) |
| `interview_and_lnat_scores_2020_2_7` | 彭布罗克学院法学 M100 面试与 LNAT 成绩 / Interview and LNAT scores (2020-2026) for Law M100 | 2020–2026 | `exam_scores`；学院级面试+LNAT 双维度 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/interview_and_lnat_scores_2020_2_7) |
| `ap_exam_statistics_for_pbs` | 心理与行为科学 PBS 的 AP 考试统计 / AP Exam statistics for PBS | 2024 | `exam_scores`；较新的剑桥 AP 专题实证 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/ap_exam_statistics_for_pbs) |

> **补充学院级面试 / 成熟学院线索**：`engineering_admissions_statistic_33`（Wolfson 成熟学院工程 ENGAA+IB，`successful`，正文回复，[WDTK](https://www.whatdotheyknow.com/request/engineering_admissions_statistic_33)）、`economics_tmua_and_interview_sco`（Queens' 经济 TMUA+面试，`successful`，1 附件）、`st_johns_cambridge_economics_int`（St John's 经济面试，`successful`，正文回复）、`offer_holder_who_missed_step_con`（St Edmund's 成熟学院未达 STEP 条件处置，`partially_successful`，正文回复）。
> **注**：本地归档另有 `FOI-2026-1014`（`foi_request_college_level_esat_m`）、`FOI-2026-1066`（`esat_scores_for_maths1_maths2_ch`）、`FOI-2026-865`（`engineering_admissions_test_scor`）、`FOI-2026-1011`（`foi_request_undergraduate_admiss_25`）及 `FOI-2026-243`（`natural_sciences_esat_scores_of`）等已收悉答复信 PDF（本地目录存在回函文件），但在 G5 索引快照时尚标 `waiting_response`，使用前请点开 WDTK 原页确认最新结案附件。

---

## 2. University of Oxford（牛津，QS #4）

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026_chinese_undergraduate_admis` | 2026 年中国本科申请录取统计 / 2026 Chinese Undergraduate Admission Statistics | 2026 | `international_chinese`；最新年度中国籍总览 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/2026_chinese_undergraduate_admis) |
| `chinese_applicants_mat_scores_an` | 中国籍数学 G100 申请者 MAT 分数及各学院录取 / Chinese Applicants' MAT Scores and Admissions Data by College (2024–2026) | 2024–2026 | `exam_scores`；中国籍 × MAT × 分学院 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/chinese_applicants_mat_scores_an) |
| `undergrad_admission_statistics_f` | 2023–2025 各学院专业本科招生及中国籍申请数据 / Undergrad Admission Statistics for 2023-2025 entry cycles for each college | 2023–2025 | `admissions_stats`；分学院 × 分专业 × 中国籍 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/undergrad_admission_statistics_f) |
| `undergraduate_admissions_statist_83` | 2024 UCAS 周期中国 domicile 本科录取统计 / Undergraduate admissions statistics for UCAS cycle 2024 (applicants domiciled in China) | 2024（2026-09 提） | `international_chinese`；按 `domicile` 切分 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_admissions_statist_83) |
| `admission_statistics_for_chinese_9` | 中国籍 G100 数学本科招生统计 / Admission Statistics for Chinese Students in G100 Mathematics | 2025 | `international_chinese`；数学专题 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admission_statistics_for_chinese_9) |
| `undergraduate_admissions_data_ab` | 中国籍计算机科学本科申请录取数据 / undergraduate Admissions data about computer science | 2026 | `international_chinese`；CS 中国籍申请录取 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_admissions_data_ab) |
| `admission_statistics_for_chinese_8` | 中国申请者化学专业录取统计 / Admission statistics for Chinese applicants to the Chemistry course | 2025 | `international_chinese`；化学中国籍 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admission_statistics_for_chinese_8) |
| `2024_admission_statistics` | 2024 年中国学生分学院分课程录取统计 / 2024 Admission Statistics | 2024 | `international_chinese`；学院 × 课程矩阵 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/2024_admission_statistics) |
| `mathematics_g100_ug_application_3` | 数学 G100 中国申请人录取与 MAT/STEP 数据 / Mathematics G100 UG application | 2025 | `admissions_stats`；MAT/STEP 联合 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/mathematics_g100_ug_application_3) |
| `freedom_of_information_request_m_285` | 数学本科招生与 MAT 分数统计（2020–2026） / Mathematics Undergraduate Admissions Statistics | 2020–2026 | `admissions_stats`；7 年 MAT 趋势 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/freedom_of_information_request_m_285) |
| `freedom_of_information_request_e_2098` | 工程科学本科招生与 PAT 分数统计（2020–2026） / Engineering Science Undergraduate Admissions Statistics | 2020–2026 | `admissions_stats`；7 年 PAT 趋势 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/freedom_of_information_request_e_2098) |
| `pat_scores_and_contextual_flags` | 工程/物理/材料 PAT 分数与背景标记 / PAT Scores and Contextual Flags (Engineering Science, Physics, Material Science) | 2026 | `exam_scores`；PAT × contextual flags | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/pat_scores_and_contextual_flags) |
| `ucat_score_statistics_for_contex` | 医学 A100 面试及录取者 UCAT 与背景统计 / UCAT score statistics for contextual offer holders for Oxford Medicine | 2026 | `exam_scores`；医学 UCAT 最新轮 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucat_score_statistics_for_contex) |
| `lnat_score_and_offer_conditions` | 法学 M100 申请人 LNAT 成绩与录取条件 / LNAT score and offer conditions of applicants for Law (M100) | 2025 | `exam_scores`；LNAT 分数 × offer 条件 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/lnat_score_and_offer_conditions) |
| `oxford_ppe_2026_admissions_stati` | PPE 2026 入学统计（学院、TSA 与面试分数） / Oxford PPE 2026 Admissions Statistics | 2026 | `admissions_stats`；TSA + 面试 + 分学院 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/oxford_ppe_2026_admissions_stati) |
| `average_tsa_score_of_student_who` | PPE 中国及国际学生 TSA 均分（2021–2024） / Average TSA score of student who applied for PPE, from 2021 to 2024 by country | 2021–2024 | `exam_scores`；分国别 TSA 对比 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/average_tsa_score_of_student_who) |
| `philosophy_politics_and_economic_9` | PPE 获 offer 者 TSA 分数（2023–2025） / Philosophy, Politics and Economics TSA Scores of Offer Holders (2023–2025) | 2023–2025 | `exam_scores`；同系列含历史与经济、实验心理、PPL、人类科学 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/philosophy_politics_and_economic_9) |
| `economics_and_management_tsa_sco` | 经济与管理 E&M 获 offer 者 TSA 分数（2023–2025） / Economics and Management TSA Scores of Offer Holders (2023–2025) | 2023–2025 | `exam_scores`；E&M TSA 门槛参考 | `partially_successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/economics_and_management_tsa_sco) |
| `admissions_statistics_for_econom_10` | 经管、工程与物理分学院招生统计 / Admissions Statistics for Economics and Management, Engineering, and Physics | 2026 | `admissions_stats`；三大热门分学院对比 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admissions_statistics_for_econom_10) |
| `admission_statistics_for_2026_en` | 牛津大学 2026 入学本科招生统计数据 / Admission Statistics for 2026 Entry | 2026 | `admissions_stats`；最新总盘 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admission_statistics_for_2026_en) |

---

## 3. Imperial College London（帝国理工，QS #2）

> **重要结构特征**：帝国理工 2024–2026 年在 WDTK 上大量援引 `s21`（指向官网透明度页面与 ESAT/TMUA 仪表盘）而不再上传附件。**中国籍、AP、Contextual、A-Level/IB 实考成绩优先查官方 Publication Scheme（`IMPFOI-` 直链）**；面试历史评分与政策查 WDTK。

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `IMPFOI-26-056` | 中国国籍申请、offer 与 UF 统计 / Apps, offers and UF for applications from those with Chinese Nationality | 2026 | 官方库 · 中国籍最新申请/录取/无条件+确定接受 | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/IMPFOI-26-056-Apps-offers-and-UF-for-applications-from-those-with-Chinese-Nationality.pdf) |
| `IMPFOI-26-048` | AP Offer-Holder 汇总统计 / AP Offer-Holder Summary statistics | 2026 | 官方库 · 稀缺 AP 官方统计（弥补 WDTK `not_held`） | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/legal-services-office/public/freedom-of-information/pulication-scheme-docs/IMPFOI-26-048-AP-Offer-Holder-Summary-statistics.pdf) |
| `IMPFOI-26-512` | A-Level 与 IB 实考成绩汇总 / A-level and IB Achieved Grades | 2026 | 官方库 · 入学实考分布 | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/IMPFOI-26-512,-A-level-and-IB-Achieved-Grades.xlsx) |
| `IMPFOI-26-416` | 按入学路径区分的本科毕业结果 / UG Outcomes by entry pathway | 2026 | 官方库 · 不同课程体系升学表现 | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/IMPFOI-26-416-UG-Outcomes-by-entry-pathway.xlsx) |
| `IMPFOI-26-436` | 医学 A100 按学费身份统计退学/撤回 / A100 withdrawal by fee status | 2026 | 官方库 · fee status 维度 | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/IMPFOI-26-436-A100-withdrawal-by-fee-status.pdf) |
| `IMFOI-25-548`（原文编号） | 上下文降分录取与理由 / Contextual Admissions & Reasons for contextual admissions | 2025 | 官方库 · 降分政策两份配套 PDF（另一份去 `-Reasons-for-`） | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/IMFOI-25-548,-Reasons-for-contextual-admissions.pdf) |
| `IMPFOI-25-027` | 扩招参与（Widening Participation） / Widening participation | 2025 | 官方库 · WP 资格与背景对照 | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/FOI-Request-and-response,-IMPFOI-25-027,-widening-participation.pdf) |
| `IMPFOI-25-527` | 2024/25 学生族裔分布 / Ethnic origin of Students 24/25 | 2025 | 官方库 · 在校生人口结构 | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/IMPFOI-25-527-Ethnic-origin-of-Students-2425.xlsx) |
| `IMPFOI-24-316` | 中国国籍学生统计 / Students with Chinese nationality | 2024 | 官方库 · 中国籍对照样本（与 26-056 衔接） | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/FOI-response-IMPFOI-24-316,-Students-with-Chinese-nationality.xlsx) |
| `IMPFOI-24-313` | 上下文降分录取数据表 / Contextual admissions | 2024 | 官方库 · contextual 历史数据表 | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/FOI-response-IMPFOI-24-313,-contextual-admissions.xlsx) |
| `IMPFOI-24-349` | 计算机系 Firm Accepts 统计 / Computing firm accepts | 2024 | 官方库 · CS 最终接受率 | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/FOI-response,-IMPFOI-24-349-Computing-firm-accepts.xlsx) |
| `IMPFOI-24-322` | 美国生源 Offer 统计 / USA Offers | 2024 | 官方库 · 国际对标（美高/AP 背景参考） | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/new-library-may-24/FOI-response-IMPFOI-24-322,-USA-Offers.xlsx) |
| `IMPFOI-24-621` | 按学年退学/撤回统计 / Withdrawals by academic year | 2024 | 官方库 · 招生/在读漏斗参考 | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/legal-services-office/public/freedom-of-information/pulication-scheme-docs/IMPFOI-24-621-withdrawals-by-academic-year.pdf) |
| `IMPFOI-24-520` | 本科生源高中列表 / Undergraduate Schools | 2024 | 官方库 · 喂校结构 | 官网直链 · XLSX | [Imperial XLSX](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/public/information-governance/IMPFOI-24-520-UndergraduateSchools.xlsx) |
| `IMPFOI-24-092` | CSC 国家公派奖学金 / CSC Scholarships | 2024 | 官方库 · 中英资助参考 | 官网直链 · PDF | [Imperial PDF](https://www.imperial.ac.uk/media/imperial-college/administration-and-support-services/secretariat/public/information-governance/FOI-Response-IMPFOI-24-092,-CSC-Scholarships.pdf) |
| `freedom_of_information_request_a_3594` | 计算机及数计 TMUA 成绩与官网看板指路 / Applicant TMUA Scores for Computing and JMC | 2026 | `exam_scores`；确认 2026 TMUA/ESAT 改由官网看板发布 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/freedom_of_information_request_a_3594) |
| `department_of_computing_contextu` | 计算机系 contextual 资格与 TMUA 政策 / Department of Computing contextual TMUA threshold | 2026 | `requirements_policy`；列出 contextual 资格，未给单一最低分 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/department_of_computing_contextu) |
| `undergraduate_computer_science_f` | 计算机本科进阶数学与 TMUA 统计 / Undergraduate Computer Science Further Maths statistics | 2021–2024 | `admissions_stats`；A-Level FM / AS FM / 无 FM 分组 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_computer_science_f) |
| `mbbs_medicine_a100_bmat_intervie` | 医学 A100 BMAT 与面试录取数据 / MBBS Medicine A100 BMAT & Interview | 2023 | `exam_scores`；医学历史笔试+面试基准 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/mbbs_medicine_a100_bmat_intervie) |
| `eeeeiecomputing_2020_2021_shortl` | EEE / EIE / 计算机面试筛选标准与政策 / EEE, EIE, Computing shortlisting and interviewing criteria/policy | 2020–2021 | `requirements_policy`；官方短名单流程文档 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/eeeeiecomputing_2020_2021_shortl) |
| `interview_statistics_for_computi_2` | 计算机 2019 面试与录取统计 / Interview Statistics for Computing 2019 | 2019 | `admissions_stats`；历史面试转化基准 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/interview_statistics_for_computi_2) |
| `breakdown_of_computing_overseas` | 计算机海外申请者国别细分 / Breakdown of Computing Overseas Applications | 2019 | `international_chinese`；海外国别结构基线 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/breakdown_of_computing_overseas) |
| `admission_statistics_12` | 本科中国申请者与 A-Level 统计 / Admission statistics | 2018 | `admissions_stats`；早期中国籍 × A-Level 对照 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admission_statistics_12) |

---

## 4. UCL（伦敦大学学院，QS =#8）

> **口径提醒**：UCL 的中国籍数据集严格区分 **`Chinese nationality`（国籍）** 与 **`Chinese domiciled`（常住地）**。2025/26 周期强烈建议将 `FOI 3129928`（国籍）与 `FOI 3137875`（常住地）配对使用；`FOI 025 785` 原文周期标签自相矛盾，引用前务必复核。2025–2026 的 TARA / ESAT / TMUA 统计多数直接写在 WDTK 正文中（无附件）。

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `FOI 3129928` / `2025_26_undergraduate_postgradua` | 2025–26 本硕课程全量及中国国籍统计 / 2025-26 UG & PG admission statistics (Chinese nationality) | 2025–2026 | 最新最宽中国国籍口径表（941 KB PDF，替代 025-431） | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/2025_26_undergraduate_postgradua) |
| `FOI 3137875` / `2025_ug_admission_statistics_5` | 2025/26 本科中国常住地统计 / 2025 UG admission statistics (Chinese domiciled) | 2025–2026 | 与 `FOI 3129928` 配对测算国籍 vs 常住地差值 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/2025_ug_admission_statistics_5) |
| `FOI 025-431` / `202425_undergraduate_postgraduat` | 2024/25 本硕分专业代码（全量+中国国籍） / 2024/25 UG & PG programmes admission statistics | 2024–2025 | 知名 +6.7pp 口径源头（全体 34.75% vs 中国籍 41.52%） | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/202425_undergraduate_postgraduat) |
| `FOI 025 785` / `2025_ug_admission_statistics_2` | 本科中国常住地统计（周期标签存在歧义） / 2025 UG admission statistics | 2024/25 或 2025 入学 | 正文写 2024/25、标题写 2025 入学，用前必核 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/2025_ug_admission_statistics_2) |
| `FOI 024 426` / `request_for_application_and_admi` | 2023–24 与 2024–25 本科申请/offer/注册 / Request for application and admission statistics | 2023–2025 | **唯一含中国生 `enrolments`（实际入学转化）**的发布 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/request_for_application_and_admi) |
| `FOI 024 370` / `2024_ug_admission_statistics_4` | 2024–25 本科全体与中国常住地统计 / 2024 UG admission statistics | 2024–2025 | 广为引用的 Chinese domiciled vs overall 表 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/2024_ug_admission_statistics_4) |
| `FOI 022 398` / `ucl_undergraduate_chinese_applic` | 2018–2022 中国本科申请、**面试**与录取 / UCL Undergraduate Chinese Applicants Admission Statistics | 2018–2022 | **唯一含中国生面试人数**的 UCL 发布（`s40(2)` 掩码） | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucl_undergraduate_chinese_applic) |
| `FOI 1001498` | 2025 入学中国本科分专业统计 / Admission statistics + Chinese UG statistics | 2025（2026 出） | 本地中国清单 `FOI_China_inventory` 收录；待解析 | 清单在库（无本地匹配 WDTK 链接） | — |
| `FOI 202503 229` | 2025 周期中国国籍本科分专业统计 / Chinese applicants and offers (2025 cycle) | 2025 | 与 `025-431` 独立交叉核对样本 | 清单在库（无本地匹配 WDTK 链接） | — |
| `FOI 3821` | 2016–2020 中国本科申请/offer/firm acceptance / Chinese UG long series | 2016–2020 | 最长历史序列，含 Firm Acceptance（Yield）列 | 清单在库（无本地匹配 WDTK 链接） | — |
| `2026_admission_statistics_and_ch` | 2026 年招生及中国本科申请统计 / 2026 Admission Statistics and Chinese UG Admission Statistics | 2026 | `admissions_stats`；2026 最新中国籍本科 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/2026_admission_statistics_and_ch) |
| `undergraduate_admissions_statist_81` | 2019–2026 本科各专业招生统计 / Undergraduate admissions statistics by programme, 2019–2026 entry | 2019–2026 | `admissions_stats`；8 年分专业纵向基准 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_admissions_statist_81) |
| `ucl_law_m100_admissions_lnat_sta` | 法律 M100 录取 LNAT 成绩统计 / UCL Law (M100) Admissions LNAT Statistics | 2026 | `exam_scores`；最新 LNAT 附件版 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucl_law_m100_admissions_lnat_sta) |
| `ucl_law_llb_m100_lnat_scores_202` | 法律 M100 2023–2025 LNAT 分数 / UCL LAW LLB (M100) LNAT Scores 2023-2025 | 2023–2025 | `exam_scores`；3 年连续 LNAT 趋势 | `successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/ucl_law_llb_m100_lnat_scores_202) |
| `esat_admissions_statistics_2025` | 2025 ESAT 招生统计 / ESAT admissions statistics 2025 | 2025（2026-11 提） | `exam_scores`；UCL 首轮 ESAT 实测 | `successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/esat_admissions_statistics_2025) |
| `tmua_and_admissions_statistics_f` | 经济学 L100 TMUA 与录取统计 / TMUA and Admissions Statistics for BSc Economics L100 | 2026 | `exam_scores`；UCL 启用 TMUA 实证 | `successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/tmua_and_admissions_statistics_f) |
| `bsc_economics_and_bsc_economics_2` | 经济学及带海外交换项目 2026 TMUA 统计 / BSc Economics & Study Abroad TMUA statistics | 2026 | `exam_scores`；对照常规与交换路径 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/bsc_economics_and_bsc_economics_2) |
| `tara_and_admissions_statistics_f` | 管理科学 N991 TARA 与录取统计 / TARA and Admissions Statistics for BSc Management Science N991 | 2026 | `exam_scores`；稀缺 **TARA** 笔试披露 | `successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/tara_and_admissions_statistics_f) |
| `stat_score_by_decile_for_compute` | 计算机 BSc/MEng STAT 分数十分位分布 / STAT Score by Decile for Computer Science | 2024 | `exam_scores`；历史 STAT 选拔分位线 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/stat_score_by_decile_for_compute) |
| `contextualised_offers` | 四个专业 2023–2025 上下文降分数量 / Contextualised offers | 2023–2025 | `requirements_policy`；含 `s40(2)` ≤5 掩码示例 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/contextualised_offers) |
| `ucl_global_undergraduate_scholar_5` | 2025 全球本科奖学金申请与获奖统计 / UCL Global Undergraduate Scholarship 2025 Statistics | 2025 | `fees_funding_visa`；国际生奖学金竞争度 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucl_global_undergraduate_scholar_5) |

---

## 5. University of Edinburgh（爱丁堡，QS #35 / UK #5）

> **台账总量**：`37机构_WDTK全量与面试覆盖台账` 共收录 `1,498` 条爱丁堡 WDTK 请求（成功 `708` / 部分 `253` / 拒答 `41` / 附件 `1,859` / 本科招生 `264` / 中国相关 `106`）。苏格兰高校受 **FOISA 2002** 管辖（非英格兰 FOIA），本科招生数据常用 `fee status`（Scottish / RUK / Overseas）切分。标注「JSONL 归档附件」者代表已抓获真实 PDF/XLSX/CSV 附件文件，未进 G5 主索引表时不再臆造 WDTK `described_state`。

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2025_admission_statistics_and_ch` | 2025 招生及中国本科申请统计 / 2025 Admission Statistics and Chinese Undergraduate Admission Statistics | 2025（2026-07 提） | 中国籍本科专题（`Enclosure.xlsx` + `Response.pdf`） | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/2025_admission_statistics_and_ch) |
| `FOI2026 00048` / `undergraduate_admission_statisti_139` | 2026 本科招生统计 / Undergraduate Admission Statistics | 2026 | 本科全校总盘（`Response` PDF + `Enclosure` XLSX） | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_admission_statisti_139) |
| `FOI2026 00855` / `medicine_admissions_and_ucat_sta_4` | 医学招生与 UCAT 统计（2024–2026 入学） / Medicine Admissions and UCAT Statistics | 2024–2026 | `waiting_response`（索引快照），但已抓获 `Enclosure` XLSX + PDF | WDTK 标注待结案 · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/medicine_admissions_and_ucat_sta_4) |
| `FOI2026 00396` / `a100_admission_statistics_201560` | 医学 A100 招生统计 / A100 admission statistics | 2026 | 医学长表 + 回复信 | JSONL 归档附件（2 PDF） | [WDTK](https://www.whatdotheyknow.com/request/a100_admission_statistics_201560) |
| `FOI2026 00521` / `a100_medicine_admissions_enquiry_3` | 医学 A100 招生问询 / A100 Medicine Admissions Enquiry | 2026 | A100 2026 口径补充 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/a100_medicine_admissions_enquiry_3) |
| `FOI2026 00176` / `plus_flag_offer_rate_for_law_and` | 法学与法政 Plus Flag 录取率 / Plus Flag offer rate for Law and Law and Politics | 2026 | 背景优待旗标（Widening Participation）offer 率 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/plus_flag_offer_rate_for_law_and) |
| `FOI2026 00510` / `undergraduate_computer_science_c` | 本科计算机 / 计科+数学 / 计科+AI 问询 / Undergraduate CS, CS+Maths, CS+AI | 2026 | 仅含澄清函（`Clarification`），追踪口径边界用 | JSONL 归档澄清函 | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_computer_science_c) |
| `FOI2025 00913` / `request_for_information_on_ucat` | UCAT、GCSE、A-Level、SJT 评分与 Elite Flag / UCAT, GCSE, A-Level, SJT Scoring, and Elite Flag | 2025 | 医学打分细则与旗标 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/request_for_information_on_ucat) |
| `FOI2025 00036` / `ib_and_a_levels_admissions_data` | 计算机科学 IB 与 A-Level 录取数据 / IB and A-levels admissions data for Computer Science | 2025 | CS 不同课程体系成绩对照 | JSONL 归档附件（2 PDF） | [WDTK](https://www.whatdotheyknow.com/request/ib_and_a_levels_admissions_data) |
| `FOI2025 00167` / `ib_point_scores_of_scottish_fee` | 苏格兰费率身份 CS 申请者 IB 分数 / IB Point scores of Scottish Fee Status applicants in CS | 2025 | Fee status 切分对照样本 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/ib_point_scores_of_scottish_fee) |
| `FOI2025 00012` / `international_offers_below_typic_2` | 哲学 MA（V500）低于典型 IB 要求的国际生 offer / International Offers Below Typical IB Requirement | 2025 | 国际生低分录取（flexibility）实证 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/international_offers_below_typic_2) |
| `FOI2025 00456` / `overseas_application_number_for` | 2020/21–2023/24 海外申请人数 / Overseas application number | 2025 | 多年度海外申请总量 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/overseas_application_number_for) |
| `FOI2025 00204` / `university_of_edinburgh_law_ordi` | 法学 LLB（M114）招生统计 / Law (Ordinary and Honours) LLB (M114) | 2025 | 法学本科专题 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/university_of_edinburgh_law_ordi) |
| `FOI2025 00350` / `ppe_admissions_statistics_2025_f` | 2025 PPE 专业 IB 生录取统计 / PPE Admissions Statistics 2025 for IB students | 2025 | 热门社科 × IB | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/ppe_admissions_statistics_2025_f) |
| `FOI2024 00323` / `chinese_student_enrollment_stati_7` | 中国学生注册入读统计 / Chinese Student Enrollment Statistics | 2024 | 中国籍入读转化基准 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/chinese_student_enrollment_stati_7) |
| `FOI2024 00243` / `foi_admissions_by_fee_status_12` | 按费率身份划分的招生统计（含复议附件） / Admissions by fee status | 2024 | 含行政复议 `IR2024 00303.xlsx` | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/foi_admissions_by_fee_status_12) |
| `FOI2024 00154` / `admission_information_economics_3` | 经济学与历史经济本科招生信息 / Economics & History and Economics UG | 2024 | 经济方向本科数据 | JSONL 归档附件（2 PDF） | [WDTK](https://www.whatdotheyknow.com/request/admission_information_economics_3) |
| `FOI2023 00381` / `request_for_admission_statistics_10` | 中国申请人本科课程招生统计 / Admission Statistics of UG Courses for Chinese Applicants | 2023 | 分课程中国籍本科总表 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/request_for_admission_statistics_10) |
| `FOI2023 00553` / `international_applicants_a100_20_31` | 国际生 A100 2021–2023 UCAT 分数 / International Applicants A100 UCAT Scores | 2021–2023 | 索引标注 `waiting_response`，已抓获 PDF 回函 | WDTK 标注待结案 · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/international_applicants_a100_20_31) |
| `FOI2023 00535` / `enquiry_about_admissions_data_fo` | 中国大陆学生招生数据 / Admissions Data for Mainland Chinese Students | 2023 | 专门切分内地（Mainland）口径 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/enquiry_about_admissions_data_fo) |
| `FOI2021 00158` / `the_undergraduate_admission_data_4` | 2016–2020 中国常住地本科录取数据 / UG admission data (2016–2020) by Chinese Domicile | 2016–2020 | 早期 5 年长周期中国常住地基线 | JSONL 归档附件（2 PDF） | [WDTK](https://www.whatdotheyknow.com/request/the_undergraduate_admission_data_4) |

---

## 6. LSE（伦敦政治经济学院，G5）

> **趋势提醒**：LSE 在 2025 年 FOI 6142（BSc Economics）曾披露过逐人申请行，但 **2026-08 起反转政策**，以「AI 使数据更易分析」援引 `s43(2)` 拒答逐人行；因此优先查汇总分布、TMUA 分档与官网 Tableau 公开看板。

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `request_of_disclosure_of_tmua_st` | 中国录取者 TMUA 成绩统计（2022–2025 入学） / Request of disclosure of TMUA statistics | 2022–2025（2026-06 提） | `exam_scores`；**核心**：中国籍 × TMUA | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/request_of_disclosure_of_tmua_st) |
| `bsc_economics_tmua_scores_of_int` | BSc 经济学 L101 国际申请者 TMUA 成绩 / BSc Economics TMUA scores of International Applicants | 2026 | `exam_scores`；L101 国际生 TMUA | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/bsc_economics_tmua_scores_of_int) |
| `tmua_statistics_for_bsc_mathemat` | 数学与经济 GL11 国际生 TMUA 分数统计 / TMUA Statistics for BSc Mathematics and Economics (International) | 2026 | `exam_scores`；GL11 国际生对标 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/tmua_statistics_for_bsc_mathemat) |
| `lse_tmua_scores_home_and_non_con` | 本土非背景照顾申请与录取者 TMUA 分数 / LSE TMUA Scores, home and non-contextual applicants | 2025（2026-01 提） | `exam_scores`；去 WP 干扰的基准线 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/lse_tmua_scores_home_and_non_con) |
| `lse_tmua_scores_home_applicants` | 2025 入学本国生经济类 TMUA 分布 / LSE TMUA Scores, home applicants | 2025 | `exam_scores`；Home 基准 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/lse_tmua_scores_home_applicants) |
| `tmua_scores_for_2025_entry` | 2025 入学各专业 TMUA 分数分布 / TMUA scores for 2025 entry | 2025 | `exam_scores`；横向比较多个专业 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/tmua_scores_for_2025_entry) |
| `tmua_gcse_a_level_predicted_stat` | 数据科学 BSc TMUA / GCSE / A-Level 预测分 / TMUA, GCSE, A level predicted statistics for BSc Data Science | 2025 | `exam_scores`；三维指标并表 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/tmua_gcse_a_level_predicted_stat) |
| `lse_economics` | 经济学国际申请者 TMUA 成绩与 4A\* 数据 / LSE Economics | 2026 | `exam_scores`；国际生高分拥挤度 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/lse_economics) |
| `a_level_predicted_grades_for_off` | 三专业录取者数学/高数预测成绩比例（2021–2026） / A Level Predicted Grades for offer holders | 2021–2026 | `exam_scores`；Econ & Econ Hist 等 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/a_level_predicted_grades_for_off) |
| `bsc_economics_offer_dates_for_20_22` | 经济学本科 2025 入学 offer 发放日期 / BSc Economics offer dates for 2025 entry | 2025（2026-02 提） | `admissions_stats`；滚动发榜节奏参考 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/bsc_economics_offer_dates_for_20_22) |
| `dates_of_offers_and_tmua_mathema` | 数学与数据科学 offer 日期与 TMUA / Dates of offers and TMUA Mathematics and Data Science | 2024 | `admissions_stats`；TMUA × 发榜时间 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/dates_of_offers_and_tmua_mathema) |
| `lse_l101_bsc_economics_admition` | L101 经济学录取数据（2020–2024 本土生） / LSE L101 BSc Economics admission statistics | 2020–2024 | `admissions_stats`；5 年纵向 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/lse_l101_bsc_economics_admition) |
| `admission_statistics_2022_2023_2026` | 2022–2023 本科招生统计（含中国籍） / Admission statistics 2022-2023 | 2022–2023 | `admissions_stats`；全校本科切分 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/admission_statistics_2022_2023_2026) |
| `admission_statistics_for_2024_en_7` | 2024 入学中国籍申请者（指向 Tableau 看板） / Admission Statistics for 2024 entry | 2024 | `partially_successful`；分专业 A-Level/AP/IB 被 `s12` 拒 | `partially_successful` · 正文回复 | [WDTK](https://www.whatdotheyknow.com/request/admission_statistics_for_2024_en_7) |
| `chinese_prospects_for_each_under` | 2016 起各本科专业中国申请者录取前景 / Chinese Prospects for each UG Degree since 2016 | 2016–2021 | `international_chinese`；长周期历史基准 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/chinese_prospects_for_each_under) |
| `llb_offer_holders_2021_lnat_scor` | LLB 法学录取者 LNAT 分数 / LLB offer holders 2021 LNAT scores | 2021（2022-09 提） | `admissions_stats`；法学 LNAT 基准 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/llb_offer_holders_2021_lnat_scor) |
| `l101_economics_conditional_offer` | L101 经济学条件录取条款 / L101 Economics Conditional Offers | 2023 | `exam_scores`；Offer 条件分布 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/l101_economics_conditional_offer) |
| `bsc_environment_and_sustainable_3` | 环境与可持续发展与经济学 5 周期录取统计 / BSc ESD with Economics Admissions Statistics | 2026 | `admissions_stats`；第 1–7 项披露、第 8–9 项 `s12` 拒 | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/bsc_environment_and_sustainable_3) |

---

## 7. King's College London（KCL，QS 2027 #37 / 2026 #31）

> **本地资产特点**：医学 A100 短名单公式、iGCSE 折算、SJT 权重与国际生 UCAT 分数极具参考价值；非医学方面优先查 `FOI 349.26`（5 年中国本科）、`lnat_scores_of_law_offer_holders`（LNAT）、`499.26`（PPL）、`209.26`（政治经济）与 `386.26`（心理学）。未在本地 JSONL 匹配到 WDTK URL 的台账编号诚实留空链接。

| ID / slug | 主题（中/英） | 年份 | 类别/亮点 | 核验状态 | 原文链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `349.26` / `chinese_undergraduate_applicants` | 近 5 年中国本科申请与录取数据 / Chinese Undergraduate Applicants & Admissions Data (Past 5 Years) | 2026 | 中国籍 5 年本科核心 CSV（`Response FOI 349.26.csv`） | JSONL 归档附件（PDF+CSV） | [WDTK](https://www.whatdotheyknow.com/request/chinese_undergraduate_applicants) |
| `lnat_scores_of_law_offer_holders` | 按常住地划分的法学 offer 者 LNAT 分数 / LNAT scores of Law offer-holders by domicile, 2024/25 and 2025/26 | 2024–2026 | `Final LNAT 2024 2025.xlsx`；国际 vs 本土 LNAT | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/lnat_scores_of_law_offer_holders) |
| `903.26` / `ucat_percentiles_among_a100_unde` | A100 本科申请者 UCAT 百分位 / UCAT percentiles among A100 undergraduate applicants | 2026 | `FOI 903.26.xlsx`；最新 UCAT 分位线 | `successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucat_percentiles_among_a100_unde) |
| `40.26` / `ucat_scores_and_anonymised_admis` | 牙科 A205 UCAT 分数与匿名录取数据 / UCAT Scores and Anonymised Admissions Data (Dentistry A205) | 2026 | `40.26Annex.A.csv`；匿名逐人表 | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucat_scores_and_anonymised_admis) |
| `499.26` / `admissions_statistics_for_the_ll` | 政哲法 PPL LLB 招生统计 / Admissions statistics for the LLB Politics, Philosophy and Law | 2026 | `499.26 Data.xlsx`；热门法学交叉项目 | JSONL 归档附件（XLSX） | [WDTK](https://www.whatdotheyknow.com/request/admissions_statistics_for_the_ll) |
| `612.26` / `missed_offer_law_llb` | 法学 LLB 未达 offer 条件处理数据 / Missed Offer Law LLB | 2026 | `612.26.xlsx`；压线放宽（near-miss）实证 | JSONL 归档附件（XLSX） | [WDTK](https://www.whatdotheyknow.com/request/missed_offer_law_llb) |
| `209.26` / `political_economy_babsc_l200_adm` | 政治经济学 L200 2025 招生数据 / Political Economy BA/BSc L200 Admissions Data (2025) | 2025（2026 出） | `FOI 209.26 Appendix.xlsx` | JSONL 归档附件（XLSX） | [WDTK](https://www.whatdotheyknow.com/request/political_economy_babsc_l200_adm) |
| `386.26` / `bsc_psychology_c800` | 心理学 BSc C800 招生数据 / BSc Psychology C800 | 2026 | 答复信 + 2 份 CSV | JSONL 归档附件（PDF+2 CSV） | [WDTK](https://www.whatdotheyknow.com/request/bsc_psychology_c800) |
| `37.25` / `undergraduate_university_admissi_3` | 法学 LLB 本科招生数据 / Undergraduate University Admission for LLB Laws | 2025 | `FOI 37.25 Annex A.csv` | JSONL 归档附件（PDF+CSV） | [WDTK](https://www.whatdotheyknow.com/request/undergraduate_university_admissi_3) |
| `649.24` / `ucat_statistics_for_a100_medicin` | 医学 A100 UCAT 统计 / UCAT statistics for A100 Medicine Programme | 2024 | `FOI 649.24 A100 UCAT.xlsx` | `successful` · 2 附件 | [WDTK](https://www.whatdotheyknow.com/request/ucat_statistics_for_a100_medicin) |
| `759.24` / `a100_medicine_interview_selectio_2` | 医学 A100 面试筛选分与录取者数据 / A100 Medicine Interview Selection Score Request | 2024 | 面试筛选线回复函 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/a100_medicine_interview_selectio_2) |
| `246.24` / `320.24` / `chinese_student_enrollment_stati_2` | 中国学生注册入读统计 / Chinese Student Enrollment Statistics | 2024 | `320.24 Appendix.xlsx`（中国籍转化） | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/chinese_student_enrollment_stati_2) |
| `318.23` / `request_for_admission_statistics_11` | 中国申请人本科课程招生统计 / Admission Statistics of UG Courses for Chinese Applicants | 2023 | `318.23 Appendix.xlsx`；与 `349.26` 互补 | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/request_for_admission_statistics_11) |
| `734.23` / `a100_ucat_2023_statistics` | 医学 A100 2023 UCAT 统计 / A100 UCAT 2023 statistics | 2023 | `734.23ResponseLetter.pdf` | `partially_successful` · 1 附件 | [WDTK](https://www.whatdotheyknow.com/request/a100_ucat_2023_statistics) |
| `749.22` / `kings_college_london_undergradua` | 本科全体与中国申请人招生统计 / KCL UG Applicants and Chinese Applicants Admission Stats | 2022 | `749.22 Appendix.xlsx` | JSONL 归档附件（XLSX） | [WDTK](https://www.whatdotheyknow.com/request/kings_college_london_undergradua) |
| `676.22` / `shortlisting_for_international_s` | 国际生 A100 短名单逐人表（2019–2021） / Shortlisting For International Students (A100) | 2019–2021（2022 出） | **225 KB 最大国际生分数表**：UCAT/SJT/GCSE/iGCSE vs 面试/offer | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/shortlisting_for_international_s) |
| `58.22` / `a100_interview_statistics_home_o` | 本土 vs 海外面试统计与纯 iGCSE 计分规则 / A100 Interview Statistics (home & overseas) | 2022 | 直击内地申请者**纯 iGCSE 折算规则** | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/a100_interview_statistics_home_o) |
| `666.22` / `mbbs_medicine_a100_interview_sel` | 医学 A100 面试筛选表 / MBBS Medicine A100 Interview Selection | 2022 | 面试筛选明细附件 | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/mbbs_medicine_a100_interview_sel) |
| `652.22` | 医学 A100 现行排名公式（50/40/10）与国际席位拒答 / A100 admissions process detail | 2022-11 | UCAT 50% / GCSE+school 40% / WP 10%；SJT Band1=10 / Band2=5 / Band3-4=0（国际席位 `s22` 拒） | 评分台账已确认（回函，无本地匹配 WDTK 链接） | — |
| `890.21` / `shortlisting_for_a100_medicine` | A100 短名单排名与分项分（GCSE/UCAT/PS/推荐信） / Shortlisting for A100 | 2021 | 含总分与各维度分项 `890.21 Data.xlsx`（47 KB） | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/shortlisting_for_a100_medicine) |
| `1003.20` / `a100_medicine_international_appl_3` | 2020 国际生 A100 统计 / A100 Medicine International Applicant | 2020 | 含常住地与 UCAT 清单 | JSONL 归档附件（PDF+XLSX） | [WDTK](https://www.whatdotheyknow.com/request/a100_medicine_international_appl_3) |
| `730.20` / `a100_international_medicine_appl` | 2017–2019 国际生 A100 席位、UCAT 与 SJT 作用 / A100 international 2017–2019 | 2017–2019（2020 出） | 含 SJT 实际影响力文字说明 | JSONL 归档附件（PDF） | [WDTK](https://www.whatdotheyknow.com/request/a100_international_medicine_appl) |
| `534.18` / `a100_admission_procedure` | 原始 50/40/10 排名算法 / A100 admission procedure | 2018 | 最初版公式说明（含复议回函 `560.18`） | JSONL 归档附件（2 PDF） | [WDTK](https://www.whatdotheyknow.com/request/a100_admission_procedure) |

> **附**：`kings_college_london_admission_s`（2026-09-22，[WDTK](https://www.whatdotheyknow.com/request/kings_college_london_admission_s)）虽为正文回复且多题拒答，但明确披露了 **A100 面试评分结构（每题内容 10 分 + 沟通 10 分）**，并确认 GCSE 7/8/9 数量、A-Level 预测 A/A\* 数量、单科 GCSE 6、仅 9 门 GCSE 均**无门槛 / 不构成劣势**。另 `631.22`（Band 3 国际生明细，2022-10）与 `UCAT Thresholds A100`（`ucat_thresholds_medicine_a100_5`，2021–2023 海外录取 UCAT 极值 `2220/3420`、`2850/3380`、`2710/3410`）见本地评分台账。

---

## 已知拒答 / 豁免边界（避免重复申请或瞎查）

以下条款全部来自上述 7 校的本地实测拒答记录或官方 PDF 回函，发起新检索或新 FOI 前请先规避：

| 学校 | 豁免/拒答条款 | 实测拒答对象与理由 | 本地代表编号 / slug | 可行替代方案 |
| :--- | :--- | :--- | :--- | :--- |
| **LSE** | `s43(2)`（商业利益） | 2026-08-01 起拒答精算逐人申请行（称 AI 使数据易分析，反转 2025 年 `FOI 6142` 先例）；另拒 BSc Actuarial Science with placement year 统计（2026-02-11） | `LSE_foi_refusals_2026` 台账记录 | 改查**聚合分档表**（如 `request_of_disclosure_of_tmua_st`、`tmua_scores_for_2025_entry`） |
| **LSE** | `s12`（18h 成本上限） | 多周期 × 多维度本土统计；2024 中国籍分专业 A-Level/AP/IB 明细；ESD with Economics 的第 8–9 项 | `admission_statistics_for_2024_en_7`、`bsc_environment_and_sustainable_3` | 拆分为单周期/单主题，或先查官网 Tableau 看板 |
| **LSE** | `not held` | 新设专业 **BSc Economics and Data Science** 截至 2026-04 尚无往年 TMUA 统计 | `LSE_foi_refusals_2026` 台账记录 | 待首届 2026/27 招生周期结案后再查 |
| **Cambridge** | `s36(2)(c)`（妨碍公共事务/招生完整性） | **招生周期进行中**，拒答当季 ESAT 分数及申请录取数据 | `FOI-2026-161`（`enquiry_regarding_esat_scores_of`）、`FOI-2026-123`（`engineering_h100_admissions_data`）、`FOI-2025-93`（`average_esat_scores_for_conditio`） | 等该周期发榜/确认结束后再查上一完整周期 |
| **Cambridge** | `s40(3A)(a)`（数据保护第一原则） | 原始逐人数据或小样本单元格掩码（13 份本地实测回函 PDF 均援引该条） | `FOI-2026-1014`、`FOI-2026-902`、`FOI-2026-226`、`FOI-2026-687`、`FOI-2026-485`、`FOI-2025-1058` 等 | 接受分档/均值/四分位数，勿强求逐人学院 × 地域交叉行 |
| **Cambridge** | `s22(1)` / `s22`（拟未来发布） | 拟于官方日后发布的学校类型统计、未公开真题（如 2023/10 TMUA 试卷）；部分学院池子请求 | `tmua_paper_october_2023`、`2025_admissions_statistics_schoo`、`gonville_and_caius_computer_scie` | 追踪官网年度报告与真题发布窗口 |
| **Cambridge** | `s21(1)`（信息已可合理获取） | 已被官网/年度报告公开覆盖的常规指标 | `FOI-2026-927`（`cambridge_h100_applicants_and_of`） | 直接读取剑桥本科招生统计页 |
| **Cambridge** | `not held`（独立法人边界） | 剑桥主站**不持有**面试官过程/面试者逐人信息（31 学院各自独立管理） | `FOI-2025-384`（`the_average_esat_score_for_short`） | 向目标具体学院单独查询（见 Queens' / Pembroke / St John's） |
| **Cambridge** | `s12`（成本上限） | 跨学院逐人全维度大表（GCSE+预测+笔试+面试+pool）或超长跨年学费明细 | `history_and_modern_languages`、`foi_201608296` | 缩小为单专业 + 2–3 个指标 |
| **KCL** | `S12(2)`（18h / £450 上限） | A100 未获面邀/获面邀/获 offer 者逐人清单（>5,600 条，按 1 分钟/条估 94 小时） | `kings_college_london_admission_s`（Q1/Q2/Q5） | 按 `S16(1)` 官方指路改问 **`ranking report`**（按 A-Level、UCAT、面试排名） |
| **KCL** | `S43(2)`（商业利益） | A100 面试考察标准清单与面试评分/记录表 | `kings_college_london_admission_s`（Q3/Q6） | 仅引用已披露的“每题内容 10 + 沟通 10”结构 |
| **KCL** | `s22`（拟未来发布） | A100 2023 国际生席位数 | `652.22` | 由官方 PDF 的入学（enrolment）列反推 |
| **Imperial** | `s21` / `s22`（已公开/拟发布） | 2024–2026 几乎所有 TMUA/ESAT 均值及 Home/WP/Overseas 面试率、录取率请求均被指引至官网仪表盘；新周期未结束时援引 `s22` | `tmua_admissions_statistics_for_2`、`department_of_computing_contextu`、`tmua_scores_for_202526_cycle_efd` | 直接看官网透明度页与 ESAT/TMUA 看板；中国籍/AP 查 `IMPFOI-` 官方库 |
| **Imperial** | `s14`（过重负担） | 按专业细分国籍 + 学科 + 预测成绩或逐级成绩百分比明细 | `mathematics_undergraduate_admiss_3`、`conditional_offer_grade_breakdow` | 改为单一年度的汇总表请求 |
| **Imperial** | `s43(2)`（商业利益） | 商学院（ICBS）各专业中国申请者明细 | `enquiry_of_chinese_applicants_ad` | 仅取全校本科/官网透明度统计 |
| **Imperial** | `not held` | UAT-UK 1.0–9.0 原始分（归 UAT-UK）；旧 WDTK AP 申请亦曾回 `not_held` | `esat_and_tmua_scores_and_raw_dat_2`、`ap_offer_holder_summary_statisti_6` | 考试原始分向 UAT-UK 查；AP 汇总改查 **`IMPFOI-26-048`** |
| **UCL** | `s40(2)`（个人数据） | 几乎所有中国籍/Contextual 表中 **`<=5`** 人单元格均被隐去（标 `<5`） | `FOI 022 398`、`FOI 3129928`、`contextualised_offers` | 使用院系或全校汇总估算小样本专业 |
| **UCL** | `s12`（18h 成本上限） | 按 UCAS 申请中心拆分本科申请，或同时索取 A-Level 预测成绩组合 | `undergraduate_applications_by_uc`、`number_of_students_admitted_for_3` | 仅索取课程层级的单维度指标（如是否修读高数） |
| **Oxford** | `s40`（个人数据） | 小样本逐人 TSA/面试/A-Level/公私校交叉表 | `experimental_psychology_admissio_3`、`a_levels_and_offers_of_psycholog_2` | 改查学院级或全系分布统计 |
| **Oxford** | `s12`（成本上限） | BTEC / Access to HE 细拆统计、本科招生手册全本 | `btec_extended_diploma_applicants_3`、`admission_statistics_via_access_4` | 查常规课程标准统计汇总 |
| **Edinburgh** | FOISA `Section 12` / `Section 38` | 苏格兰法体系下的成本上限与个人数据豁免（分别对应英格兰 `s12` 与 `s40`） | `admissions_statistics_and_select_6` | 避免跨专业逐人原始行，优先使用 `fee status` 汇总表 |
