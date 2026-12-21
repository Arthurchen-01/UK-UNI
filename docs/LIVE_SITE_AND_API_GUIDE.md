# 在线指挥台与只读 API 使用指南

除了直接读取 GitHub 仓库的 CSV / JSON 文件外，项目配套了现成的在线网页和只读 JSON API，方便人类查表与联网 AI 助手实时核验 WDTK FOI 原文及已解析附件。

---

## 一、在线网页入口

| 页面 | URL | 功能说明 |
| :--- | :--- | :--- |
| 英本六校联合录取与面试决策指挥台 | <https://england.samuraiguan.cloud/> | 覆盖剑桥（+29 学院）/ 帝国理工 / UCL / KCL / 爱丁堡 / LSE，共 **596** 个专业 + 牛津亮点 |
| WDTK FOI 全文检索页 | <https://england.samuraiguan.cloud/foi> | 按学校、类别、年份、是否有附件及关键词检索 FOI 请求与已解析附件 |

---

## 二、只读 JSON API（实测 200 OK）

所有接口均为公开只读 `GET` 请求，返回 JSON，无需鉴权。

### 1. 全库统计：`GET /api/foi/stats`
```text
https://england.samuraiguan.cloud/api/foi/stats
```
实测关键统计字段快照：
- `totalRequests`: `17412`
- `totalParsedAttachments`: `8109`
- `requestsWithParsed`: `5119`
- `hasAttachmentsFts`: `true`（支持附件全文检索）
- `byGroup`:
  - `CAM`: `4096`
  - `CAM_COL`: `2496`
  - `OXF`: `3312`
  - `OXF_COL`: `1677`
  - `UCL`: `2322`
  - `LSE`: `1775`
  - `IC`: `1323`
  - `KCL`: `38`
  - `EDI`: `16`
  - `OTHER`: `357`

> 说明：`KCL` 与 `EDI` 的全量 WDTK 抓取量（分别为 `2,438` 与 `1,498`）记录在仓库 `indexes/by_school/uk6_wdtk_37orgs_coverage.csv`；本科/招生 slug 清单位于 `indexes/by_school/wdtk_kcl_edinburgh_slug_ids.csv`（`2,197` 行）。

### 2. 条件检索：`GET /api/foi/search`
```text
https://england.samuraiguan.cloud/api/foi/search?q=<关键词>&school=<SCHOOL>&category=<CATEGORY>&year=<YEAR>&has_att=1&page=1&limit=30
```

参数说明：

| 参数 | 允许取值 / 说明 |
| :--- | :--- |
| `q` | 检索关键词（支持英文专业名、UCAS 代码、FOI 编号、`china`、`ESAT`、`TMUA`、`interview` 等，需 URL 编码） |
| `school` | `ALL` \| `CAM_ALL` \| `CAM` \| `CAM_COL` \| `OXF_ALL` \| `OXF` \| `OXF_COL` \| `IC` \| `UCL` \| `LSE` \| `KCL` \| `EDI` |
| `category` | `ALL` \| `admissions_stats` \| `international_chinese` \| `exam_scores` \| `requirements_policy` \| `winter_summer_pool` \| `academic_progression` \| `fees_funding_visa` |
| `year` | `ALL` \| `2026` \| `2025` \| 其他年份 |
| `has_att` | 传 `1` 仅筛含附件记录（可选） |
| `page` | 页码，从 `1` 开始 |
| `limit` | 每页返回条数，例如 `30` |

### 3. 单条详情与已解析附件：`GET /api/foi/detail`
```text
https://england.samuraiguan.cloud/api/foi/detail?slug=<slug>
```
- `<slug>` 可从 `indexes/master_foi_index_all.csv`、`indexes/by_school/*.csv` 或 `/api/foi/search` 返回结果中获取。
- 用于核验某条 FOI 的原始说明、附件清单与已解析文本，避免仅凭摘要标题下结论。

---

## 三、GitHub Raw 文件直读规则

仓库内任意文件均可通过以下前缀直接拉取：
```text
https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/<相对路径>
```

推荐 AI / 脚本读取顺序：
1. `https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/indexes/manifest.json`
2. `https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/indexes/high_value_foi_quick_ids.md`
3. `https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/data/uk6_programmes_flat.csv`
4. `https://raw.githubusercontent.com/Arthurchen-01/UK-UNI/main/data/uatuk_2027_test_matrix.csv`（若未同步可改查 `data/uatuk_2027_course_list_raw.txt`）
5. 目标学校的 `data/<school>/` 文件与 `indexes/by_school/*.csv`
6. 调用 `/api/foi/search` 与 `/api/foi/detail` 交叉复核关键数字出处。

---

## 四、最小调用示例（占位符模板）

### cURL
```bash
# 1. 查看全库统计
curl -s "https://england.samuraiguan.cloud/api/foi/stats"

# 2. 按学校与关键词检索含附件的记录
curl -sG "https://england.samuraiguan.cloud/api/foi/search" \
  --data-urlencode "q=ESAT" \
  --data-urlencode "school=IC" \
  --data-urlencode "category=exam_scores" \
  --data-urlencode "year=2026" \
  --data-urlencode "has_att=1" \
  --data-urlencode "page=1" \
  --data-urlencode "limit=30"

# 3. 用检索结果或 CSV 中拿到的真实 slug 读取详情
curl -sG "https://england.samuraiguan.cloud/api/foi/detail" \
  --data-urlencode "slug=<从检索结果或CSV取得的slug>"
```

### Python
```python
import urllib.parse
import urllib.request
import json

BASE = "https://england.samuraiguan.cloud"

def get_json(path, params=None):
    url = BASE + path
    if params:
        url += "?" + urllib.parse.urlencode(params)
    with urllib.request.urlopen(url, timeout=20) as resp:
        return json.loads(resp.read().decode("utf-8"))

stats = get_json("/api/foi/stats")
print(stats["totalRequests"], stats["totalParsedAttachments"])

hits = get_json("/api/foi/search", {
    "q": "china",
    "school": "UCL",
    "category": "international_chinese",
    "year": "ALL",
    "has_att": "1",
    "page": 1,
    "limit": 30,
})
print(type(hits))
```

---

## 五、合理使用与离线替代方案

- **只读与节制**：接口服务面向公开学习查询，请按需分页、缓存已拉取结果，避免高并发暴力抓取。
- **无法联网或 API 临时不可达**：改从 GitHub 下载单校 CSV（`data/<school>/`、`indexes/by_school/*.csv`）与 `indexes/official_foi_registries/` 中的清单文件，并在报告中标注未完成在线全文核验。
- **复核原则**：对外引用或做关键选校决策时，尽量通过 `/api/foi/detail?slug=<slug>` 或原始 WDTK 页面复核附件表头、Entry Year、费别池与抑制标记。
