# UK-UNI · 英国顶尖本科录取与 FOI 公开数据索引仓

面向英本申请人、同学与外部 AI 助手的公开、只读、可核验的数据索引仓库，覆盖 **英国 QS 2027 前 5（帝国理工 / 牛津 / 剑桥 / UCL / 爱丁堡）+ G5 社科专精 LSE + 伦敦国王学院 KCL（共 7 校，UK7）**。

> [!NOTE]
> 本仓只收录公开的大学官方统计、WhatDoTheyKnow (WDTK) 信息自由法案（FOI）索引与招生口径说明。**不包含任何个人申请信息、个人成绩或私人联系方式**，也不替代各大学官网当年最终招生简章。

---

## 30 秒直达入口

| 入口 | 地址 / 文件 | 适合场景 |
| :--- | :--- | :--- |
| 在线指挥台 | <https://england.samuraiguan.cloud/> | 直接浏览剑桥（含 29 学院）/ 帝国理工 / UCL / KCL / 爱丁堡 / LSE 的 **596 个专业**与牛津亮点 |
| 在线 FOI 全文检索 | <https://england.samuraiguan.cloud/foi> | 跨校按关键词、年份、类别检索 **17,412** 条请求及 **8,109** 份已解析附件 |
| 网页提示词生成器 | [`index.html`](index.html) | 纯前端填写背景并一键生成专属 AI 选校体检提示词 |
| 中文 AI 体检提示词 | [`AI_PROMPT_选校体检提示词.md`](AI_PROMPT_选校体检提示词.md) | 直接复制给 Claude / ChatGPT / Gemini 等模型做逐校体检 |
| English AI Prompt | [`prompt/ai_advisor_prompt.en.md`](prompt/ai_advisor_prompt.en.md) | English version for international applicants & English-first models |
| 高价值 FOI 速查 | [`indexes/high_value_foi_quick_ids.md`](indexes/high_value_foi_quick_ids.md) | 快速定位高频关键 FOI 请求 ID |
| 仓库文件清单与校验 | [`indexes/manifest.json`](indexes/manifest.json) | 供 AI/脚本先读：行数、用途与 SHA-256 校验信息 |

- **公开仓库**：<https://github.com/Arthurchen-01/UK-UNI>
- **Raw 基础前缀**：`https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/`

---

## 覆盖学校：QS 2027 英国前 5 vs G5 vs 本仓 7 校（UK7）

依据 **QS World University Rankings 2027**（2026-06-18 发布）：

| 英国排名 | 学校 | QS 2027 世界排名 | 是否 G5 | 在线库 `byGroup` 请求数 | 说明 |
| :---: | :--- | :---: | :---: | :---: | :--- |
| UK #1 | Imperial College London（帝国理工） | **#2** | 是 | `IC`: 1,323 | 理工科主战场，2027 生物相关 5 方向改考 ESAT |
| UK #2 | University of Oxford（牛津） | **#4** | 是 | `OXF`: 3,312 / `OXF_COL`: 1,677 | 本仓含中央与学院索引及本科统计表；指挥台含牛津亮点 |
| UK #3 | University of Cambridge（剑桥） | **#6** | 是 | `CAM`: 4,096 / `CAM_COL`: 2,496 | 指挥台覆盖中央+29 学院，含成熟学院轮次与冬池拆解 |
| UK #4 | UCL（伦敦大学学院） | **=#8** | 是 | `UCL`: 2,322 | 专业覆盖最广，2027 新增 7 专业 TARA 与经济 TMUA |
| UK #5 | University of Edinburgh（爱丁堡） | **#35** | 否 | `EDI`: 16（主索引） | 37 机构全量台账计 **1,498** 条 WDTK 请求；另含本科与医学分池表 |
| — | LSE（伦敦政经） | 未进综合 QS 前 5 | 是 | `LSE`: 1,775 | G5 社科专精；2026-08 后逐人数据受 s43(2) 豁免 |
| UK #6 | King's College London（KCL） | **#37** | 否 | `KCL`: 38（主索引） | QS 2026 曾 #31（UK #5）；37 机构全量台账计 **2,438** 条请求 |

> 注：在线 API `byGroup` 另有 `OTHER: 357`，合计 `17,412` 条；完整分校说明见 [`docs/UK_QS_TOP5_AND_G5_MAP.md`](docs/UK_QS_TOP5_AND_G5_MAP.md)。

---

## 核心数据规模（已实测）

- **`17,412`** 条 G5 本科申请 WDTK FOI 总索引（`indexes/master_foi_index_all.csv`）
- **`8,109`** 份已解析附件、**`5,119`** 条带解析附件请求（在线 API 支持全文检索 `hasAttachmentsFts: true`）
- **`37`** 个 WDTK 机构全量覆盖台账（`indexes/by_school/uk6_wdtk_37orgs_coverage.csv`，含 KCL `2,438`、爱丁堡 `1,498` 全量计数）
- **`2,197`** 条 KCL 与爱丁堡本科/招生相关 WDTK slug 索引（`indexes/by_school/wdtk_kcl_edinburgh_slug_ids.csv`）
- **`596`** 个结构化专业条目（`data/uk6_programmes_flat.csv`）
- **`609`** 条面试相关 FOI 目录（`indexes/official_foi_registries/interview_catalog_609.csv`）
- **`2,730`** 条电子表格索引（`indexes/official_foi_registries/spreadsheets_2730_index.csv`）

---

## 三种使用方法

### 1. 直接查网页（最快，无需 AI）
- 看专业对比、录取率、笔试/面试开关与学院分布：<https://england.samuraiguan.cloud/>
- 搜某条历史 FOI 原文和附件内容：<https://england.samuraiguan.cloud/foi>

### 2. 给联网 AI 用（推荐）
1. 打开 [`AI_PROMPT_选校体检提示词.md`](AI_PROMPT_选校体检提示词.md)（英文版见 [`prompt/ai_advisor_prompt.en.md`](prompt/ai_advisor_prompt.en.md)），或用 [`index.html`](index.html) 勾选生成。
2. 花 1 分钟填写【我的情况与选校清单】。
3. 发给支持联网或代码读取的 AI：它会先读 `indexes/manifest.json` 和 `indexes/high_value_foi_quick_ids.md`，再按你的选校拉取 `data/<school>/`、`indexes/by_school/*.csv` 与在线 API（`/api/foi/search`、`/detail`），按 5 个固定板块输出带出处引用的体检报告。

### 3. 给无法联网的 AI 用
1. 在本仓下载对应学校的 `data/<school>/` 文件、`data/uk6_programmes_flat.csv` 及 `indexes/by_school/*.csv`（或从 <https://england.samuraiguan.cloud/foi> 导出检索结果）。
2. 将文件与填好的 [`AI_PROMPT_选校体检提示词.md`](AI_PROMPT_选校体检提示词.md) 一起上传或粘贴给 AI。

---

## 仓库目录结构

```text
UK-UNI/
├── README.md                                  # 仓库总览（本文件）
├── index.html                                 # 纯前端「英本选校 AI 体检提示词生成器」
├── AI_PROMPT_选校体检提示词.md                # 中文版一键复制提示词（含 1 分钟表单）
├── prompt/
│   └── ai_advisor_prompt.en.md                # 英文版一键复制提示词
├── docs/
│   ├── UK_QS_TOP5_AND_G5_MAP.md               # QS 2027 英国前 5 vs G5 vs UK7 映射与覆盖说明
│   ├── LIVE_SITE_AND_API_GUIDE.md             # 在线网站与只读 JSON API 调用指南
│   └── DATA_SCHEMA_AND_BOUNDARIES.md          # 字段 schema、口径铁律与 4 类永久数据缺口
├── indexes/
│   ├── manifest.json                          # 仓库文件清单（SHA-256、行数、用途）
│   ├── high_value_foi_quick_ids.md            # 高价值 FOI 速查 ID 表
│   ├── master_foi_index_all.csv               # 17,412 条 G5 本科申请 WDTK FOI 总索引
│   ├── by_school/                             # 分校 FOI ID 索引 + 37 机构全量覆盖台账
│   │   ├── cambridge_central_foi_ids.csv
│   │   ├── cambridge_colleges_foi_ids.csv
│   │   ├── oxford_central_foi_ids.csv
│   │   ├── oxford_colleges_foi_ids.csv
│   │   ├── imperial_foi_ids.csv
│   │   ├── ucl_foi_ids.csv
│   │   ├── lse_foi_ids.csv
│   │   ├── kcl_edinburgh_other_foi_ids.csv
│   │   ├── uk6_wdtk_37orgs_coverage.csv
│   │   └── wdtk_kcl_edinburgh_slug_ids.csv
│   └── official_foi_registries/               # 官方 FOI 披露登记、拒答记录与专项目录
│       ├── imperial_official_foi_files.csv
│       ├── imperial_studentinfo_foi_files.csv
│       ├── ucl_china_foi_inventory.csv
│       ├── kcl_foi_score_lead_registry.csv
│       ├── kcl_foi_refusal_disclosures.csv
│       ├── lse_foi_refusals_2026.csv
│       ├── cambridge_foi_2026_manifests.json
│       ├── cambridge_122_tables_catalog.csv
│       ├── interview_catalog_609.csv
│       └── spreadsheets_2730_index.csv
└── data/
    ├── uk6_dashboard_data.json                # 六校联合指挥台结构化数据包
    ├── uk6_programmes_flat.csv                # 596 个专业扁平表
    ├── uatuk_2027_test_matrix.csv             # 2027 Entry 笔试矩阵
    ├── uatuk_2027_course_list_raw.txt         # 2027 笔试课程原始文本清单
    ├── cambridge/                             # 剑桥中央、学院、ESAT/TMUA/LNAT 与成熟学院表
    ├── oxford/                                # 牛津本科统计、学院、生源地与 2027 要求表
    ├── imperial/                              # 帝国理工中国 pool、ESAT/TMUA 分档与面试阶段表
    ├── ucl/                                   # UCL 官方院系、中国 vs 全口径与 2027 门槛笔试表
    ├── edinburgh/                             # 爱丁堡中国 vs 全口径、Home vs Overseas 与医学表
    ├── lse/                                   # LSE 中国 3 年概览与 2026 拒答记录
    └── kcl/                                   # KCL 5 周期官方录取、中国 vs 全口径与医学漏斗表
```

---

## 阅读数据前必须遵守的 6 条口径红线

1. **先定分母与池子**：严格区分「中国籍 / Overseas 海外费率 / Home 本土 / 全口径」，禁止混算。
2. **统一标明 Entry Year**：`2027 Entry` 为本届，`2026` 为上一届，`2025` 为上上届；**2025 Entry 才首考 ESAT**，此前剑桥为 ENGAA / NSAA。
3. **剑桥 1 月成熟轮单独看真直申率**：St Edmund's / Wolfson / Hughes Hall 成熟轮无冬池互救，必须看 **`DOff/App`**，严禁将 `WPOffOth` 混入。
4. **抑制标记不等于 0**：`<5`、`*`、`Redacted` 等小样本抑制标记必须原样保留，不得替换为 `0`。
5. **诚实标注 4 类永久不可得数据**：
   - 全 G5「AP 实考分数 × 录/拒」（帝国理工 `IMPFOI-26-048` 仅给人数）
   - 剑桥 / UCL / LSE「未获面邀 vs 面拒」的笔试分拆
   - LSE 2026-08 后逐人数据（s43(2) 商业利益豁免）
   - 剑桥 2027 Entry 预统计（s22(1) 拒答）
6. **留意 2027 Entry 重大笔试新政**：
   - 帝国理工：生物科学 / 生化 / 生物技术 / 微生物 / 生态学改考 `ESAT (M1+Chem+Bio)`
   - 剑桥：数学 `G100` 改考 `TMUA + 后置 STEP 2&3`
   - UCL：7 个专业新增 `TARA`，经济新增 `TMUA`

完整字段定义、抑制规则与拒答详情见 [`docs/DATA_SCHEMA_AND_BOUNDARIES.md`](docs/DATA_SCHEMA_AND_BOUNDARIES.md)。

---

## 文档导航

- [`AI_PROMPT_选校体检提示词.md`](AI_PROMPT_选校体检提示词.md) — 中文版 AI 选校体检提示词（含 1 分钟自填表与离线用法）
- [`prompt/ai_advisor_prompt.en.md`](prompt/ai_advisor_prompt.en.md) — English AI Advisor Prompt
- [`docs/UK_QS_TOP5_AND_G5_MAP.md`](docs/UK_QS_TOP5_AND_G5_MAP.md) — QS 2027 英国前 5、G5 与本仓 7 校对照与覆盖图
- [`docs/LIVE_SITE_AND_API_GUIDE.md`](docs/LIVE_SITE_AND_API_GUIDE.md) — 在线指挥台与只读 API（`/stats`、`/search`、`/detail`）使用指南
- [`docs/DATA_SCHEMA_AND_BOUNDARIES.md`](docs/DATA_SCHEMA_AND_BOUNDARIES.md) — 数据表字段说明、口径铁律、已知拒答与使用边界

---

## 声明与边界

- 本仓库仅作为公开招生统计与 FOI 索引的学术选校参考，不构成任何录取承诺或官方建议。
- 政策、考试模块与学费/签证规定每年可能调整，最终请以目标大学当年官方网站与 UCAS 页面为准。
- 引用数据时请同时注明 **Entry Year、统计口径（中国池 / Overseas / Home / 全口径）与具体 FOI ID 或文件名**。
