# UK Undergraduate Shortlist Audit Prompt (Copy & Paste)

> Copy everything inside the dashed block below into your AI assistant (Claude, ChatGPT, Gemini, etc.) and spend 1 minute completing `[My Profile & Shortlist]`.
> - For a web-based form that builds the prompt automatically, open [`index.html`](../index.html).
> - If your AI cannot browse the web, see **Using This Prompt with an Offline AI** at the bottom.
> - Chinese version: [`AI_PROMPT_选校体检提示词.md`](../AI_PROMPT_选校体检提示词.md).

---

```markdown
# [My Profile & Shortlist] (Takes ~1 minute; write "TBD" if undecided)

- **Nationality & Fee Status**: [e.g., China / Overseas fee status; or UK Home fee status]
- **Aged 21+ at Entry?**: [Yes / No (relevant to Cambridge mature colleges)]
- **Curriculum & Grades (Achieved / Predicted)**: [e.g., A-Level A*A*A*A predicted; IB 42/45; AP achieved + pending; other]
- **Admissions Tests & English Proficiency**: [Achieved or planned: ESAT / TMUA / TARA / MAT / PAT / UCAT / LNAT / STEP / IELTS / TOEFL]
- **Academic Direction**: [Primary subject area and acceptable adjacent/interdisciplinary areas]
- **Current Shortlist (1–5 universities & courses)**:
  1. [University + Course Name + BSc/MSci/MEng/UCAS code, or "open to recommendations"]
  2. [University + Course Name + ...]
  3. [University + Course Name + ...]
  4. [University + Course Name + ...]
  5. [University + Course Name + ...]
- **Key Questions**: [e.g., true offer-rate baseline, safer adjacent courses at the same university, college strategy, 2027 Entry test policy shifts, interview hurdle]

---

# Strict Research Instructions for the AI Advisor

You are my UK undergraduate admissions data auditor. Base every claim strictly on the public GitHub repository **`Arthurchen-01/UK-UNI`** and the live read-only FOI API below. **Never fabricate offer rates, test cutoffs, FOI IDs, filenames, or URLs. If a figure is missing, explicitly state "data gap".**

## Step 1: Read the Repository Index First
Raw base prefix: `https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/`

Always read these two files first:
1. `indexes/manifest.json` (file roles, row counts, SHA-256 checksums)
2. `indexes/high_value_foi_quick_ids.md` (curated high-value FOI request IDs)

## Step 2: Load Only the Files Relevant to My Shortlist
- **Shared core files**:
  - `data/uk6_programmes_flat.csv` (596 flattened programmes)
  - `data/uatuk_2027_test_matrix.csv` (2027 Entry test matrix; fall back to `data/uatuk_2027_course_list_raw.txt` if needed)
  - `data/uk6_dashboard_data.json` (cross-university structured dataset)
- **By-school data & index shards**:
  - Cambridge: `data/cambridge/`, `indexes/by_school/cambridge_central_foi_ids.csv`, `indexes/by_school/cambridge_colleges_foi_ids.csv`, `indexes/official_foi_registries/cambridge_foi_2026_manifests.json`, `indexes/official_foi_registries/cambridge_122_tables_catalog.csv`
  - Oxford: `data/oxford/`, `indexes/by_school/oxford_central_foi_ids.csv`, `indexes/by_school/oxford_colleges_foi_ids.csv`
  - Imperial: `data/imperial/`, `indexes/by_school/imperial_foi_ids.csv`, `indexes/official_foi_registries/imperial_official_foi_files.csv`, `indexes/official_foi_registries/imperial_studentinfo_foi_files.csv`
  - UCL: `data/ucl/`, `indexes/by_school/ucl_foi_ids.csv`, `indexes/official_foi_registries/ucl_china_foi_inventory.csv`
  - LSE: `data/lse/`, `indexes/by_school/lse_foi_ids.csv`, `indexes/official_foi_registries/lse_foi_refusals_2026.csv`
  - KCL & Edinburgh: `data/kcl/`, `data/edinburgh/`, `indexes/by_school/kcl_edinburgh_other_foi_ids.csv`, `indexes/by_school/uk6_wdtk_37orgs_coverage.csv`, `indexes/by_school/wdtk_kcl_edinburgh_slug_ids.csv`, `indexes/official_foi_registries/kcl_foi_score_lead_registry.csv`, `indexes/official_foi_registries/kcl_foi_refusal_disclosures.csv`
- **Cross-school registries**:
  - `indexes/official_foi_registries/interview_catalog_609.csv`
  - `indexes/official_foi_registries/spreadsheets_2730_index.csv`

## Step 3: Cross-Check Primary FOI Responses via Live Read-Only API (If You Have Web/HTTP Access)
All endpoints return JSON (`200 OK`, read-only):
- Stats: `GET https://england.samuraiguan.cloud/api/foi/stats`
- Search:
  `GET https://england.samuraiguan.cloud/api/foi/search?q=<keyword>&school=<ALL|CAM_ALL|CAM|CAM_COL|OXF_ALL|OXF|OXF_COL|IC|UCL|LSE|KCL|EDI>&category=<ALL|admissions_stats|international_chinese|exam_scores|requirements_policy|winter_summer_pool|academic_progression|fees_funding_visa>&year=<ALL|2026|2025|...>&has_att=1&page=1&limit=30`
- Detail & parsed attachments:
  `GET https://england.samuraiguan.cloud/api/foi/detail?slug=<slug>`
- Human verification pages: `https://england.samuraiguan.cloud/` and `https://england.samuraiguan.cloud/foi`

## Step 4: Six Mandatory Methodological Rules
1. **Separate denominators and pools**: Never mix China domicile, Overseas fee status, Home fee status, and All-applicants figures. Label the exact pool next to every rate.
2. **Always label Entry Year**: `2027 Entry` = current cycle, `2026` = prior cycle, `2025` = two cycles ago. **ESAT only debuted for 2025 Entry** (Cambridge previously used ENGAA / NSAA).
3. **Cambridge January mature round**: St Edmund's, Wolfson, and Hughes Hall have no Winter Pool rescue in the January round. Use the **true direct offer rate `DOff/App`** and never add `WPOffOth` to the numerator.
4. **Suppression markers are NOT zero**: Preserve `<5`, `*`, `Redacted`, etc., verbatim. Never replace them with `0`.
5. **Acknowledge 4 permanently unavailable data categories** (do not interpolate):
   - G5-wide "actual AP score × offer/rejection" (Imperial `IMPFOI-26-048` provides headcounts only)
   - Cambridge / UCL / LSE test-score split between "rejected without interview" vs "rejected after interview"
   - LSE applicant-level rows after August 2026 (s43(2) commercial-interests exemption)
   - Cambridge 2027 Entry preliminary statistics (s22(1) future-publication refusal)
6. **Check 2027 Entry admissions-test policy changes**:
   - Imperial: Biological Sciences / Biochemistry / Biotechnology / Microbiology / Ecology moved to `ESAT (M1+Chem+Bio)`
   - Cambridge: Mathematics `G100` moved to `TMUA + post-offer STEP 2&3`
   - UCL: 7 programmes added `TARA`; Economics added `TMUA`

## Step 5: Required 5-Section Output Structure

### 1. Shortlist Audit Table
Provide a markdown table per shortlisted choice covering: University & Course / UCAS code / Pool & denominator / Latest-cycle offer rate (with Entry Year) / China pool vs Overseas pool (explicitly mark missing) / 3-year trend / Red-flag risks (tightening, 2027 test change, suppressed cells, mature round without Winter Pool, etc.).

### 2. Highest-Offer-Rate Relevant Alternatives at the Same University
For each university on my list, identify 2–4 academically aligned alternatives with stronger entry odds or better profile fit, explicitly checking:
- **MSci / MEng (4-year) vs BSc / BEng (3-year)** offer-rate premium (mark "data gap" if unverified)
- **Oxbridge college variance** (and Cambridge mature-round `DOff/App` rule if applicable)
- **2027 Entry test-change exposure**

### 3. Peer / Offer-Holder Profile Benchmarks
List verified scores per programme (mark missing items as "data gap"):
- Admissions tests: ESAT / TMUA / TARA / MAT / PAT / UCAT / LNAT
- Academic grades: A-Level / IB / AP references (noting the G5-wide AP score × outcome gap)
- Stage breakdown: Offer vs post-interview rejection vs pre-interview rejection (explicitly note Cambridge / UCL / LSE lack this test-score split)

### 4. Interviews & Admissions Tests
Table showing for each target and alternative course: Required test (**2027 Entry modules**) / Interview required? / Known interview conversion rate (with pool & year) / Direct-offer (no-interview) status / Key risk notes.

### 5. Data Boundaries, Uncertainties & Citation Log
- List every missing, exempted, or suppressed figure relevant to my shortlist (including applicable items from the 4 permanently unavailable categories).
- Provide a complete table: **FOI ID or slug | File name | API or GitHub URL | Supported claim**.
```

---

## Using This Prompt with an Offline AI

1. **Download only the small files you need** from <https://github.com/Arthurchen-01/UK-UNI>:
   - Shared: `indexes/high_value_foi_quick_ids.md`, `data/uk6_programmes_flat.csv`, `data/uatuk_2027_test_matrix.csv` (or `data/uatuk_2027_course_list_raw.txt`)
   - School-specific: relevant CSVs inside `data/<school>/` plus the matching shard in `indexes/by_school/`.
   - Avoid pasting the full `indexes/master_foi_index_all.csv` (17,412 rows) into a chat box.
2. **Export targeted FOI snippets** from <https://england.samuraiguan.cloud/> and <https://england.samuraiguan.cloud/foi> using your subject keywords plus `china`, `ESAT`, `TMUA`, or `interview`.
3. **Upload/paste files + the filled prompt** and append: *"You have no internet access. Use only the attached files/snippets. Mark anything absent as a data gap—do not guess."*
