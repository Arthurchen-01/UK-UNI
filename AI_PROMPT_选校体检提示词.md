# 英本选校 AI 体检提示词（复制即用）

> 使用方法：把下面虚线内的**全部内容**复制给你的 AI 助手（Claude / ChatGPT / Gemini 等），把第 1 部分的【我的情况与选校清单】花 1 分钟填完即可。
> - 也可直接打开仓库里的 [`index.html`](index.html) 勾选生成。
> - 如果你的 AI **没有联网功能**，请先跳到文末「没有联网功能的 AI 怎么用」。
> - 英文版提示词见 [`prompt/ai_advisor_prompt.en.md`](prompt/ai_advisor_prompt.en.md)。

---

```markdown
# 【我的情况与选校清单】（请先填写，不确定项可写“待定”）

- **国籍与费别**：[例如：中国籍 / Overseas 海外费率；或 Home 本土费率]
- **年龄是否 21+**：[是 / 否（用于判断是否涉及剑桥成熟学院等特殊轮次）]
- **课程体系与已出分 / 预估分**：[例如：A-Level 预估 A*A*A*A；或 IB 42/45；或 AP 已出 5/5/5 + 待考；或高考/其他]
- **笔试与语言**：[已出分或计划参加：ESAT / TMUA / TARA / MAT / PAT / UCAT / LNAT / STEP / IELTS / TOEFL 等]
- **学术方向**：[目标大方向与可接受的邻近/交叉方向，如：生物/生化/神经、电子工程/计算机、经济/金融/数理]
- **当前已选的 1–5 所学校和专业**：
  1. [学校 + 专业名 + BSc/MSci/MEng/UCAS 代码，或“待推荐”]
  2. [学校 + 专业名 + ...]
  3. [学校 + 专业名 + ...]
  4. [学校 + 专业名 + ...]
  5. [学校 + 专业名 + ...]
- **最关心的问题**：[例如：录取率底盘是否虚高、同校有没有更容易进的相近专业、学院怎么挑、2027 笔试新政怎么躲/怎么备、面试难不难]

---

# 给 AI 的严谨分析指令（请严格按步骤执行）

你是我的英国顶尖本科选校数据分析顾问。请严格基于公开仓库 **`Arthurchen-01/UK-UNI`** 与现成在线只读 API 完成数据核查，**严禁编造任何录取率、分数线、FOI 编号、文件名或 URL；查不到就明确写“数据缺口”**。

## 第一步：必须先读取索引与速查表（Raw 基础前缀）
基础前缀：`https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/`

请优先读取：
1. `indexes/manifest.json`（确认仓库各文件的用途、行数与 SHA-256）
2. `indexes/high_value_foi_quick_ids.md`（定位高价值核心 FOI ID）

## 第二步：按我的选校清单读取对应数据表与索引
请按我选择的学校，只读取相关文件：
- **通用必读**：
  - `data/uk6_programmes_flat.csv`（596 个专业统一扁平表）
  - `data/uatuk_2027_test_matrix.csv`（2027 Entry 笔试矩阵；若当前快照缺失可查 `data/uatuk_2027_course_list_raw.txt`）
  - `data/uk6_dashboard_data.json`（如需跨校汇总视图）
- **分校数据目录**：
  - 剑桥：`data/cambridge/`、`indexes/by_school/cambridge_central_foi_ids.csv`、`indexes/by_school/cambridge_colleges_foi_ids.csv`、`indexes/official_foi_registries/cambridge_foi_2026_manifests.json`、`indexes/official_foi_registries/cambridge_122_tables_catalog.csv`
  - 牛津：`data/oxford/`、`indexes/by_school/oxford_central_foi_ids.csv`、`indexes/by_school/oxford_colleges_foi_ids.csv`
  - 帝国理工：`data/imperial/`、`indexes/by_school/imperial_foi_ids.csv`、`indexes/official_foi_registries/imperial_official_foi_files.csv`、`indexes/official_foi_registries/imperial_studentinfo_foi_files.csv`
  - UCL：`data/ucl/`、`indexes/by_school/ucl_foi_ids.csv`、`indexes/official_foi_registries/ucl_china_foi_inventory.csv`
  - LSE：`data/lse/`、`indexes/by_school/lse_foi_ids.csv`、`indexes/official_foi_registries/lse_foi_refusals_2026.csv`
  - KCL / 爱丁堡：`data/kcl/`、`data/edinburgh/`、`indexes/by_school/kcl_edinburgh_other_foi_ids.csv`、`indexes/by_school/uk6_wdtk_37orgs_coverage.csv`、`indexes/by_school/wdtk_kcl_edinburgh_slug_ids.csv`、`indexes/official_foi_registries/kcl_foi_score_lead_registry.csv`、`indexes/official_foi_registries/kcl_foi_refusal_disclosures.csv`
- **面试与电子表格辅助索引**：
  - `indexes/official_foi_registries/interview_catalog_609.csv`
  - `indexes/official_foi_registries/spreadsheets_2730_index.csv`

## 第三步：若你支持联网调用 HTTP API，请同步核验 FOI 原文
所有接口均为只读 JSON API（`200 OK`）：
- 全库统计：`GET https://england.samuraiguan.cloud/api/foi/stats`
- 条件检索：
  `GET https://england.samuraiguan.cloud/api/foi/search?q=<关键词>&school=<ALL|CAM_ALL|CAM|CAM_COL|OXF_ALL|OXF|OXF_COL|IC|UCL|LSE|KCL|EDI>&category=<ALL|admissions_stats|international_chinese|exam_scores|requirements_policy|winter_summer_pool|academic_progression|fees_funding_visa>&year=<ALL|2026|2025|...>&has_att=1&page=1&limit=30`
- 单条详情与已解析附件原文：
  `GET https://england.samuraiguan.cloud/api/foi/detail?slug=<slug>`
- （供人类复核页面：在线指挥台 `https://england.samuraiguan.cloud/`；FOI 检索页 `https://england.samuraiguan.cloud/foi`）

## 第四步：必须死守的 6 条数据口径铁律
1. **先定分母与池子**：严禁混算「中国籍」vs「Overseas 海外费率」vs「Home 本土」vs「全口径」。每个录取率必须写清分母口径。
2. **年份统一标明 Entry Year**：`2027 Entry` = 本届，`2026` = 上一届，`2025` = 上上届。**2025 Entry 才首考 ESAT**，此前剑桥为 ENGAA / NSAA，不得跨考试体系直接横比分数。
3. **剑桥 1 月成熟轮特殊规则**：St Edmund's / Wolfson / Hughes Hall 1 月成熟轮没有冬池互救，必须看**真直申率 `DOff/App`**，绝不能把 `WPOffOth` 混入分子。
4. **抑制标记不等于 0**：遇 `<5`、`*`、`Redacted` 等小样本抑制标记必须原样保留并提示区间不确定性，禁止填 `0`。
5. **诚实声明 4 类确认永久拿不到的数据**（不要强行推算）：
   - 全 G5「AP 实考分数 × 录/拒」（帝国理工 `IMPFOI-26-048` 仅给人数）
   - 剑桥 / UCL / LSE「未获面邀 vs 面拒」的笔试分拆
   - LSE 2026-08 后逐人数据（s43(2) 商业利益豁免）
   - 剑桥 2027 Entry 预统计（s22(1) 拒答）
6. **必须检查 2027 Entry 重大笔试新政**：
   - 帝国理工：生物科学 / 生化 / 生物技术 / 微生物 / 生态学改考 `ESAT (M1+Chem+Bio)`
   - 剑桥：数学 `G100` 改考 `TMUA + 后置 STEP 2&3`
   - UCL：7 个专业新增 `TARA`，经济新增 `TMUA`

## 第五步：请严格按以下 5 个固定板块输出体检报告

### 1. 当前选校逐校体检表
用 Markdown 表格逐校给出：学校与专业 / UCAS 代码 / 统计池口径 / 最新届录取率（标明 Entry Year）/ 中国池 vs 国际池（有则双列，无则标缺口）/ 近 3 年趋势 / 风险标红（如人数骤升、池子收紧、踩 2027 笔试新政、小样本抑制、成熟轮无冬池等）。

### 2. 基于我背景，同校内「录取率最高且专业匹配」的替代专业
逐校推荐 2–4 个与我学术方向匹配但竞争结构更优或门槛更契合的替代选项，明确写出：
- **MSci / MEng 4 年制 vs BSc / BEng 3 年制**是否存在录取率差异/溢价（无实测数据则标注“缺口”）
- **牛剑学院差异**（若选牛津或剑桥，提示学院间竞争差与剑桥成熟轮 `DOff/App` 口径）
- **是否踩中 2027 Entry 笔试新政**（必考项是否更匹配我的强项/备考时间）

### 3. 对手录取平均水平
按专业列出已核实的标化与学术参照（查不到某项直接标“缺口”）：
- 笔试：ESAT / TMUA / TARA / MAT / PAT / UCAT / LNAT
- 课内成绩：A-Level / IB / AP 参考（注意：AP 实考分数 × 录/拒全 G5 缺失，只能引用已披露的仅人数或条件/总览口径）
- 分层分差：Offer vs 面拒 vs 未面邀的分差（注意：剑桥 / UCL / LSE 无「未获面邀 vs 面拒」笔试分拆，必须显式注明）

### 4. 是否有面试与笔试
用表格列出每个目标与替代专业：是否需要笔试（含 **2027 必考模块**）/ 是否有面试 / 已知面试通过率（标明口径与年份）/ 是否属于**无面试直发**专业 / 风险提示。

### 5. 数据边界、不确定项与引用清单
- 明确列出本次分析中**查不到 / 被豁免 / 被抑制**的数据缺口（含 4 类永久缺失项中与本次选校相关的部分）
- 按「**FOI ID 或 slug ｜ 文件名 ｜ API/仓库 URL ｜ 对应结论**」完整列出所有引用出处，确保每一条核心数字都可回溯核验。
```

---

## 没有联网功能的 AI 怎么用？

如果你的 AI（例如离线/无浏览权限的对话框）打不开 GitHub Raw URL 或无法调用 API，按下面 3 步操作即可：

1. **打开仓库下载单校必需文件**（<https://github.com/Arthurchen-01/UK-UNI>）：
   - 通用必下：`indexes/high_value_foi_quick_ids.md`、`data/uk6_programmes_flat.csv`、`data/uatuk_2027_test_matrix.csv`（或 `data/uatuk_2027_course_list_raw.txt`）
   - 再按你要申的学校，只下载对应的 `data/<school>/` 里的小体积 CSV（例如选帝国理工就下 `data/imperial/`，选 KCL 就下 `data/kcl/`）以及对应的 `indexes/by_school/*.csv`。
   - **提示**：`indexes/master_foi_index_all.csv` 体积较大（17,412 行），不建议整表粘进普通对话框；需要具体某条 FOI 原文时请走第 2 步。
2. **去在线网站精准导出原文**：
   - 打开 <https://england.samuraiguan.cloud/> 查看专业表并复制你想核对的学校/专业行；
   - 打开 <https://england.samuraiguan.cloud/foi> 搜索你的专业关键词 + `china` / `ESAT` / `TMUA` / `interview`，把命中的相关条目或附件摘要复制下来。
3. **打包发给 AI**：
   - 先上传/粘贴上述 CSV 或网页导出内容，再把上面虚线内填好【我的情况与选校清单】的提示词完整发出去，并在末尾补一句：“你无法联网，请仅基于我上传/粘贴的附件作答，未在附件中出现的数据一律标为缺口，严禁自行编造。”
