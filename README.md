# 药文检 · 医药文献检索实操台

面向《医药文献检索与利用》课程的在线实操平台。单文件前端，无后端、无数据库、无需 API 密钥，部署在 GitHub Pages 上即可直接使用。

## 功能

| 模块 | 说明 |
| --- | --- |
| 检索工作台 | 实时检索 PubMed、Europe PMC、Crossref、OpenAlex、ClinicalTrials.gov；按 DOI / 题名自动去重；可展开摘要；导出 RIS、BibTeX、CSV、GB/T 7714、Vancouver、APA 六种题录 |
| 检索式构建 | 按 PICO 拆概念组，组内 OR、组间 AND，一键生成 PubMed、Europe PMC、知网、万方、维普五套检索式，并做 8 项质量自检打分 |
| 中文库直达 | 中文关键词生成专业检索式并跳转知网、万方、维普、SinoMed、ChiCTR、药监局数据查询 |
| 主题词 MeSH | 查 NLM MeSH 官方词表，直接给出 `[MeSH Terms]` 检索片段 |
| 实操练习 | 9 道药学检索题，自动评分 + 参考答案 + 常见错误 |
| 检索报告 | 按 PRISMA 口径生成 Markdown 报告，含 PICO、检索式、筛选流程、纳入排除标准、GB/T 7714 题录 |
| 数据库导航 | 中英文文献库、药品与监管数据、辅助检索工具的入口与订阅说明 |

## 数据来源

站内实时检索依赖以下公开接口，全部支持浏览器跨域调用（`Access-Control-Allow-Origin: *`），因此纯静态页面即可工作：

- PubMed E-utilities — `eutils.ncbi.nlm.nih.gov`
- Europe PMC REST — `www.ebi.ac.uk/europepmc/webservices/rest`
- Crossref — `api.crossref.org`
- OpenAlex — `api.openalex.org`
- ClinicalTrials.gov API v2 — `clinicaltrials.gov/api/v2`
- NLM MeSH Lookup — `id.nlm.nih.gov/mesh`

接口有频率限制（PubMed 未带密钥约 3 次/秒），请勿高频批量抓取。

## 已知边界

- 知网、万方、维普、SinoMed 没有开放接口，站内只做检索式生成与跳转，全文仍需校园网或机构订阅。
- PubMed 结果列表不含摘要，展开时按 PMID 单条拉取。
- 中文库的跳转 URL 参数不总是被对方站点识别，页面已提供"复制检索式"作为兜底。

## 本地使用

直接双击 `index.html` 即可，所有功能离线可用（检索功能需要联网）。

## 部署

仓库根目录即站点根目录，`index.html` 为入口。在仓库 Settings → Pages 选择 `Deploy from a branch`，分支 `main`、目录 `/ (root)` 即可发布。

## 说明

本项目仅用于课程学习与文献检索练习，检索结果版权归各数据库所有，引用请遵循对应平台的条款。
