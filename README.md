# 中国法律 AI Skills Tracker 数据集

> 由 tracker 定时采集流水线自动生成本文档（最近生成时间：2026-12-09 21:07:04）。共收录 **99** 个项目，其中人工调研登记 **51** 个（登记日期 2026-11-26 至 2026-12-02），GitHub 自动采集 **48** 个。
>
> 本清单仅作调研索引，不构成法律意见；自动采集条目的领域与法域标注尚未人工复核，各项目输出均需由执业人员复核。

## 项目说明

本项目在《中国法律 Skill 调研清单》51 条人工调研成果的基础上，通过 GitHub Search API 自动发现新增项目、跟踪已有项目的 Star 与更新动态，由 WorkBuddy 每日 09:00 定时触发，持续产出可检索的数据集、可视化页面与本 README。

### 流水线与使用方法

```bash
python collect.py                            # 采集 + 增量去重 + 更新 JSON/CSV/快照/日志
python apply_classify.py classify_xxx.json   # LLM 领域判类结果落盘
python apply_funcsplit.py funcsplit_xxx.json # 功能结构标注结果落盘
python make_site.py                          # 重新生成 index.html 可视化页面
python make_readme.py                        # 重新生成本 README
```

脚本均只用 Python 标准库（seed_from_xlsx.py 另需 openpyxl），判类与功能标注由 LLM 完成。

### 采集与去重规则

1. **数据源**：GitHub Search API，8 组关键词（`legal-skills`、`chinese-law agent`、`法律 skill agent` 等），每组取最近更新的前 20 个仓库；
2. **两级相关性过滤**：中国法律相关项目全收；全球法律 AI 项目仅当 Star ≥ 50 收录；其余剔除；
3. **增量去重**：以「官方链接/入口」为唯一键，新仓库追加登记，已登记仓库仅更新 Star 与推送时间并写入「变更历史」，不覆盖人工填写字段；
4. **LLM 自动判类**：对「待分类」条目按 12 类领域体系判类，只填空字段、全程留痕，可人工改判；
5. **功能结构标注**：按「核心功能标签 / 次级功能标签 / 边缘功能」三层标注（OCR 等辅助环节归入边缘功能），同样只填空字段、全程留痕。

### 目录结构

```
tracker/
├── collect.py          # 定时采集脚本（GitHub Search API + 增量去重，仅标准库）
├── apply_classify.py   # LLM 判类落盘脚本（只填空字段、全程留痕）
├── apply_funcsplit.py  # 功能结构标注落盘脚本（核心/次级/边缘三层，含标签白名单）
├── make_site.py        # 可视化页面生成器（单文件 index.html，可离线打开）
├── make_readme.py      # 本 README 的生成器
├── seed_from_xlsx.py   # 一次性脚本：登记表 xlsx → tracker.json 初始数据
├── classify_*.json     # 每日 LLM 判类结果存档（按日期）
├── funcsplit_*.json    # 每日功能标注结果存档（按日期）
├── config.json         # 检索关键词、相关性过滤阈值配置
├── index.html          # 可视化页面（自动生成）
└── data/               # tracker.json 主数据、tracker.csv、按日快照、changes.log
```

## 概览

- 收录项目：**99** 个（人工调研 51 个、自动采集 48 个）
- Star 合计：**7,103**
- 来源分布：GitHub 自动采集 48 个、github检索 23 个、https://legalaiskill.com/推荐 12 个、小红书 10 个、WorkBuddy技能商店 6 个
- 领域分布：其他 37 个、非诉业务 17 个、法律检索 13 个、诉讼仲裁 7 个、民商事 6 个、合规 5 个、劳动法 4 个、司法裁判 3 个、涉外法律 3 个、知识产权 2 个、行政 1 个、刑事 1 个
- 法域分布：中国大陆 82 个、其他 12 个、待确认 4 个、— 1 个
- 核心功能分布（按主能力标签）：综合技能库/工作流 20 个、法律推理/案例分析 13 个、合同审查 12 个、法律检索 12 个、文书/文件起草 8 个、其他工具 7 个、法规库/知识库 6 个、诉讼辅助 5 个、合规审查 5 个、学术写作支持 5 个、数据集/调研工具 2 个、条文/引注核验 2 个、诉讼可视化 1 个、法律翻译 1 个
- 边缘功能频次（辅助性能力，含 OCR 等文档处理环节）：格式转换/Office 编辑 15 个、OCR/文档解析 7 个、网页采集 4 个、消息推送 3 个、金额计算 3 个、文书模板库 2 个、统计/可视化 1 个
- 数据文件：`data/tracker.json`（主数据）、`data/tracker.csv`（Excel 兼容）、`data/snapshots/`（按日快照）、`data/changes.log`（变更日志）、`index.html`（可视化页面）
- 运行状态：每日 09:00 自动化运行；已登记项目的 Star 与推送时间每日自动比对更新，全程记录于 `changes.log`

## 功能分类体系

本数据集对每个项目按以下字段分层标注（全部只填空字段、留痕可改判，见条目「变更历史」）：

- **核心功能标签 / 次级功能标签**：主能力单选 + 次要组成，构成法律 AI 主链路的能力；领域分布统计以主标签为准。
- **二级功能项**（建议一，已落实）：14 个核心标签下增设功能项细化粒度，如「法律检索」分法条检索 / 案例检索 / 类案匹配 / 文献检索 / 跨库聚合，「合同审查」分逐条体检 / 风险分级 / 交易文件审阅 / 条款起草，「诉讼辅助」分诉讼流程指引 / 证据整理装册 / 质证意见等，逐条登记于详情。
- **边缘功能 + 边缘功能依赖**（建议二，已落实）：OCR/文档解析、格式转换/Office 编辑、网页采集、消息推送、金额计算等辅助环节单独登记，并逐项标注实现依赖（本地引擎 / 外部 API / 付费接口 / 未确认——描述未说明处如实标「未确认」），边缘能力不混入法律能力统计。
- **项目形态**（建议四，已落实）：区分「单一功能」与「聚合型」。聚合型指多技能集合、目录站或大颗粒度套件（如 Legal SkillHub、CRE Agent Skills、Claude for Legal 中国法版本、Greater China Legal 等 31 个）；聚合型条目的统计口径已与单一功能 Skill 区分，按子技能抽样拆分登记留待人工复核。
- **解析质量抽验**（建议五，已落实）：凡边缘功能含 OCR/文档解析的条目自动标注「待抽验」（当前 7 个），提示其解析准确率直接决定下游检索与审查的可靠性，需人工抽验后改标。

### 领域 × 核心功能交叉表

行=法律领域，列=核心功能标签，单元格为条目数（空白为 0）。用于定位「领域 × 功能」覆盖缺口：

| 核心功能 \ 领域 | 其他 | 非诉业务 | 法律检索 | 诉讼仲裁 | 民商事 | 合规 | 劳动法 | 司法裁判 | 涉外法律 | 知识产权 | 行政 | 刑事 |
|  --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 综合技能库/工作流 | 15 | 3 |   |   |   |   |   |   | 1 | 1 |   |   |
| 法律推理/案例分析 | 4 |   |   | 1 | 3 |   | 2 | 1 |   |   | 1 | 1 |
| 合同审查 | 1 | 10 |   |   | 1 |   |   |   |   |   |   |   |
| 法律检索 | 1 |   | 8 |   | 1 | 1 |   | 1 |   |   |   |   |
| 文书/文件起草 | 1 | 4 |   | 2 |   |   |   | 1 |   |   |   |   |
| 其他工具 | 6 |   |   |   |   |   |   |   |   | 1 |   |   |
| 法规库/知识库 | 2 |   | 3 |   |   |   | 1 |   |   |   |   |   |
| 诉讼辅助 |   |   |   | 3 | 1 |   |   |   | 1 |   |   |   |
| 合规审查 |   |   |   |   |   | 4 | 1 |   |   |   |   |   |
| 学术写作支持 | 5 |   |   |   |   |   |   |   |   |   |   |   |
| 数据集/调研工具 | 2 |   |   |   |   |   |   |   |   |   |   |   |
| 条文/引注核验 |   |   | 2 |   |   |   |   |   |   |   |   |   |
| 诉讼可视化 |   |   |   | 1 |   |   |   |   |   |   |   |   |
| 法律翻译 |   |   |   |   |   |   |   |   | 1 |   |   |   |

## 快速索引

| # | Skill 名称 | 法律领域 | 适用法域 | 来源 | Star | 最近更新 | 许可证 |
| --- | --- | --- | --- | --- | ---: | --- | --- |
| 1 | [Legal-Skills-Chinese（中文法律推理技能库）](https://github.com/THUYRan/Legal-Skills-Chinese) | 其他 | 中国大陆 | 小红书 | 1031 | 2026-11-15 | CC BY-NC-ND 4.0 |
| 2 | [legal-skills（法律人 Skills 集合）](https://github.com/cat-xierluo/legal-skills) | 其他 | 中国大陆 | 小红书 | 857 | 2026-12-09 | MIT / CC-BY-NC（按技能区分） |
| 3 | [Claude for Legal — 中国法版本](https://github.com/CSlawyer1985/claude-for-legal-ZH) | 其他 | 中国大陆 | 小红书 | 957 | 2026-09-28 | Apache-2.0 |
| 4 | [China Law Case Analysis Skills（中国法律类案分析 Skills）](https://github.com/wesky820/china-law-case-analysis-skills) | 民商事 | 中国大陆 | 小红书 | 102 | 2026-07-30 | — |
| 5 | [PE/VC 交易文件审阅 Skill](https://github.com/hoangkiann-debug/PE_VC_transaction_docs_review) | 非诉业务 | 中国大陆 | 小红书 | 18 | 2026-08-10 | Apache-2.0 |
| 6 | [Legal Skills（pa1nrui1）](https://github.com/pa1nrui1/legal-skills) | 其他 | 中国大陆 | github检索 | 121 | 2026-07-03 | MIT |
| 7 | [Legal Agent Skills](https://github.com/Decikingship/legal-agent-skills) | 其他 | 中国大陆 | github检索 | 24 | 2026-10-14 | MIT |
| 8 | [Legal Document Assistant（中国法律文书撰写助手）](https://github.com/fayayy888/legal-document-assistant) | 诉讼仲裁 | 中国大陆 | github检索 | 37 | 2026-06-24 | — |
| 9 | [Greater China Legal（大中华区法律 Agent Skills）](https://github.com/vivy-yi/Greater-China-Legal) | 其他 | 其他 | github检索 | 52 | 2026-08-20 | — |
| 10 | [西格玛小鬼律师投标工作流](https://github.com/kwf18423059038-pixel/sigma-legal-bid-workflow) | 非诉业务 | 中国大陆 | github检索 | 18 | 2026-09-14 | Apache-2.0 |
| 11 | [WorkBuddy 中国法务 Skill 压缩包](https://github.com/MAXXXXXLI/workbuddy-cn-legal-skills) | 其他 | 中国大陆 | github检索 | 9 | 2026-05-14 | Apache-2.0 |
| 12 | [Chinese Legal Assistant Agent Skill（XimilalaXiang/Law）](https://github.com/XimilalaXiang/Law) | 民商事 | 中国大陆 | github检索 | 7 | 2026-04-19 | MIT（README 标注；GitHub API 未识别） |
| 13 | [律页法律技能 · Lawyeah Legal Skills](https://github.com/Lawyeah-Tech/lawyeah) | 其他 | 中国大陆 | github检索 | 9 | 2026-08-31 | Apache-2.0 |
| 14 | [Chinese Legal Skills（中国诉讼全流程 Skills）](https://github.com/wesky820/Chinese-legal-skills) | 诉讼仲裁 | 中国大陆 | github检索 | 1 | 2026-07-29 | — |
| 15 | [法律自助助手 · legal-selfhelp](https://github.com/zzggccqwedsa-afk/legal-selfhelp-skill) | 民商事 | 中国大陆 | github检索 | 2 | 2026-08-01 | — |
| 16 | [Legal IP Skills CN](https://github.com/wenxin097-ship-it/legal-ip-skills-cn) | 知识产权 | 中国大陆 | github检索 | 0 | 2026-06-16 | — |
| 17 | [KAI-民商事诉讼大师-Lite版](https://skillhub.cn/skills/user_b1d080a7/kai) | 民商事 | 中国大陆 | 小红书 | — | — | — |
| 18 | [劳动争议智能办案引擎 LaborPilot（全国规则＋浙江口径）](https://skillhub.cn/skills/user_fb542783/laborpilot) | 劳动法 | 中国大陆 | 小红书 | — | — | — |
| 19 | [本地法律知识库建设一体化工厂｜legal-kb-builder](https://github.com/Youchu-lawhub/legal-kb-builder) | 法律检索 | 中国大陆 | 小红书 | 10 | 2026-10-11 | CC BY-NC-ND 4.0＋6 附加条款（README；GitHub API 显示 NOASSERTION） |
| 20 | [Contract Copilot（合同助手）](https://github.com/cat-xierluo/contract-copilot.skill) | 民商事 | 中国大陆 | 小红书 | 53 | 2026-06-13 | CC BY-NC 4.0（README；GitHub API 显示 NOASSERTION） |
| 21 | [DPA Review｜dpa-review](https://github.com/The-Data-Galaxy/dpa-review-skill) | 合规 | 其他 | 小红书 | 6 | 2026-06-22 | Apache-2.0 |
| 22 | [律锥·legalskill（法律技能开源社区）](https://github.com/legalskill/legalskill) | 其他 | 中国大陆 | github检索 | 12 | 2026-06-24 | Apache-2.0（代码）/ CC BY-SA 4.0（内容）双许可 |
| 23 | Legal Logic Analysis（legal-logic-analysis） | 其他 | — | WorkBuddy技能商店 | — | — | — |
| 24 | 合同审查（contract-check） | 非诉业务 | 中国大陆 | WorkBuddy技能商店 | — | — | MIT（SKILL.md frontmatter 标注） |
| 25 | 法律研究（legal-research-skill） | 法律检索 | 中国大陆 | WorkBuddy技能商店 | — | — | — |
| 26 | 用工文件劳动法合规审查（employment-contract-compliance-review） | 劳动法 | 中国大陆 | WorkBuddy技能商店 | — | — | — |
| 27 | 基于「AI工程造价+法律知识（ai-engineering-legal-knowledge） | 其他 | 中国大陆 | WorkBuddy技能商店 | — | — | MIT-0（SKILL.md frontmatter 标注） |
| 28 | 企业常法合规核心方法论（enterprise-compliance-counsel） | 合规 | 中国大陆 | WorkBuddy技能商店 | — | — | — |
| 29 | [Contract Review Pro（专业合同审核 Skill）](https://github.com/CSlawyer1985/contract-review-pro) | 非诉业务 | 中国大陆 | github检索 | 319 | 2026-08-14 | MIT（README 标注；GitHub API 未识别） |
| 30 | [China Lawyer Analyst（中国法律分析 Skill）](https://github.com/CSlawyer1985/china-lawyer-analyst) | 其他 | 中国大陆 | github检索 | 215 | 2026-02-02 | MIT（README 标注；GitHub API 未识别） |
| 31 | [CN Law Hub（中国法条检索 Skill）](https://github.com/ZongziForu/cn-law-hub) | 法律检索 | 中国大陆 | github检索 | 110 | 2026-10-15 | Apache-2.0 |
| 32 | [优秀裁判文书 Skill](https://github.com/CSlawyer1985/excellent-judgment-doc-skill) | 司法裁判 | 中国大陆 | github检索 | 43 | 2026-02-08 | MIT（README 标注；GitHub API 未识别） |
| 33 | [Legal SkillHub（法律 Skill 聚合站）](https://github.com/CSlawyer1985/legal-skillhub) | 其他 | 中国大陆 | github检索 | 49 | 2026-09-23 | 见各 Skill 单独许可（README 标注） |
| 34 | [中国民商事诉讼工具箱（cn-litigation-toolkit）](https://github.com/Youchu-lawhub/cn-litigation-toolkit) | 诉讼仲裁 | 中国大陆 | github检索 | 35 | 2026-07-11 | CC BY-NC-ND 4.0（README；GitHub API 显示 NOASSERTION） |
| 35 | [类案办案要件指南智能辅助系统（case-type-guide）](https://github.com/CSlawyer1985/case-type-guide) | 司法裁判 | 中国大陆 | github检索 | 21 | 2026-01-24 | MIT（README 标注；GitHub API 未识别） |
| 36 | [爽律 Skill（律师专业工作流系统）](https://github.com/zj-ai-lab/shuanglv-legal-skills) | 其他 | 中国大陆 | github检索 | 13 | 2026-08-20 | 文本 CC BY-SA 4.0 / 代码 Apache-2.0（README；GitHub API 未识别） |
| 37 | [Legal Agent Skills（合同审查与法律研究 Skill 包）](https://github.com/code-lawyer/Legal-Agent-Skills) | 非诉业务 | 其他 | github检索 | 7 | 2026-08-22 | MIT |
| 38 | [China M&A Legal Skills（中国并购法律 Skill）](https://github.com/12754271-maker/merger-acquisition-skill) | 非诉业务 | 中国大陆 | github检索 | 2 | 2026-07-14 | MIT |
| 39 | [Legal AI Skills（法律 AI 技能集）](https://github.com/NEU-ZHA/legal-ai-skills) | 其他 | 中国大陆 | github检索 | 72 | 2026-11-25 | MIT（GitHub API 识别；随附《法学引注手册》保留自身版权，见 NOTICE.md） |
| 40 | [Legal Scholarship Skills（法律学术写作 Skills）](https://github.com/kennethkhoocy/legal-scholarship-skills) | 其他 | 其他 | https://legalaiskill.com/推荐 | 4 | 2026-09-04 | MIT |
| 41 | [Chinese Legal Codex Skills（中国法律 Codex Skills）](https://github.com/yiw62455-bit/cn-legal-codex-claude-skills) | 诉讼仲裁 | 中国大陆 | https://legalaiskill.com/推荐 | 0 | 2026-06-11 | MIT |
| 42 | [CRE Agent Skills（商业地产 AI Agent Skills）](https://github.com/ahacker-1/cre-agent-skills) | 非诉业务 | 其他 | https://legalaiskill.com/推荐 | 149 | 2026-09-02 | Apache-2.0 |
| 43 | [AI Legal Assistant（AI 法律助手 Skill）](https://github.com/zubair-trabzada/ai-legal-claude) | 其他 | 其他 | https://legalaiskill.com/推荐 | 1873 | 2026-03-27 | — |
| 44 | [新诉讼可视化（New Litigation Visualization）](https://github.com/MiaoQichuan/new-litigation-visualization) | 诉讼仲裁 | 中国大陆 | https://legalaiskill.com/推荐 | 182 | 2026-11-10 | AGPL-3.0（v3.0.0 起；v2.5.0 及以前为 MIT） |
| 45 | [APP 个人信息保护合规审查 Skill](https://github.com/Youchu-lawhub/app-compliance-review) | 合规 | 中国大陆 | https://legalaiskill.com/推荐 | 5 | 2026-07-06 | CC BY-NC-ND 4.0 + 附加条款（README；GitHub API 显示 NOASSERTION） |
| 46 | [涉外商事仲裁陪跑式专家（commercial-arbitration-suite）](https://github.com/Youchu-lawhub/commercial-arbitration-suite) | 涉外法律 | 其他 | https://legalaiskill.com/推荐 | 0 | 2026-11-29 | CC BY-NC 4.0 + 补充授权（非 OSI 开源；README；GitHub API 显示 NOASSERTION） |
| 47 | [行政法鉴定式案例研习 Skill（gutachten-admin-case）](https://github.com/Youchu-lawhub/gutachten-admin-case) | 行政 | 中国大陆 | https://legalaiskill.com/推荐 | 7 | 2026-07-03 | CC BY-NC-ND 4.0 + 附加条款（README；GitHub API 显示 NOASSERTION） |
| 48 | [民法典请求权基础鉴定式案例研习 Skill（gutachten-civil-case）](https://github.com/Youchu-lawhub/gutachten-civil-case) | 民商事 | 中国大陆 | https://legalaiskill.com/推荐 | 91 | 2026-08-01 | Apache-2.0 + 附加条款（LICENSE；GitHub API 显示 NOASSERTION） |
| 49 | [鉴定式刑法案例研习超级工作流（gutachten-criminal-case）](https://github.com/Youchu-lawhub/gutachten-criminal-case) | 刑事 | 中国大陆 | https://legalaiskill.com/推荐 | 20 | 2026-06-15 | Apache-2.0 + 附加条款（LICENSE；GitHub API 显示 NOASSERTION） |
| 50 | [鉴定式劳动法案例分析工作流（gutachten-labor-case）](https://github.com/Youchu-lawhub/gutachten-labor-case) | 劳动法 | 中国大陆 | https://legalaiskill.com/推荐 | 3 | 2026-10-11 | CC BY-NC-ND 4.0 + 附加条款（README；GitHub API 显示 NOASSERTION） |
| 51 | [中国法律评注论文工作坊（law-commentary-workshop）](https://github.com/Youchu-lawhub/law-commentary-workshop) | 其他 | 中国大陆 | https://legalaiskill.com/推荐 | 0 | 2026-12-01 | Apache-2.0（README；GitHub API 显示 NOASSERTION） |
| 52 | [legal-ai-skills（rohasnagpal/legal-ai-skills）](https://github.com/rohasnagpal/legal-ai-skills) | 其他 | 其他 | GitHub 自动采集 | 226 | 2026-12-07 | MIT |
| 53 | [commercial-legal-pl（apiotrowski-afk/commercial-legal-pl）](https://github.com/apiotrowski-afk/commercial-legal-pl) | 非诉业务 | 其他 | GitHub 自动采集 | 202 | 2026-12-06 | Apache-2.0 |
| 54 | [law-paper-writing（deborahbennet636-rgb/law-paper-writing）](https://github.com/deborahbennet636-rgb/law-paper-writing) | 其他 | 中国大陆 | GitHub 自动采集 | 51 | 2026-12-05 | Other |
| 55 | [refine-legal-chinese（katejianglaw/refine-legal-chinese）](https://github.com/katejianglaw/refine-legal-chinese) | 其他 | 中国大陆 | GitHub 自动采集 | 30 | 2026-08-17 | Other |
| 56 | [chinese-legal-agent（sysoebuilder/chinese-legal-agent）](https://github.com/sysoebuilder/chinese-legal-agent) | 法律检索 | 中国大陆 | GitHub 自动采集 | 7 | 2026-10-19 | — |
| 57 | [Chinese-English-Legal-Translation-Skill（StefanCHEN2026/Chinese-English-Legal-Translation-Skill）](https://github.com/StefanCHEN2026/Chinese-English-Legal-Translation-Skill) | 涉外法律 | 待确认 | GitHub 自动采集 | 6 | 2026-10-24 | Other |
| 58 | [DeepLaw（Eysn0130/DeepLaw）](https://github.com/Eysn0130/DeepLaw) | 其他 | 待确认 | GitHub 自动采集 | 6 | 2026-10-05 | Apache-2.0 |
| 59 | [legal-ai（leo123-tto/legal-ai）](https://github.com/leo123-tto/legal-ai) | 其他 | 中国大陆 | GitHub 自动采集 | 5 | 2026-12-07 | MIT |
| 60 | [company-law-compendium-2026（goof00/company-law-compendium-2026）](https://github.com/goof00/company-law-compendium-2026) | 法律检索 | 中国大陆 | GitHub 自动采集 | 3 | 2026-09-01 | MIT |
| 61 | [China-legal-review-（ddddd1111w/China-legal-review-）](https://github.com/ddddd1111w/China-legal-review-) | 合规 | 中国大陆 | GitHub 自动采集 | 3 | 2026-11-23 | Other |
| 62 | [transaction-legal-skills-（Hellyai/transaction-legal-skills-）](https://github.com/Hellyai/transaction-legal-skills-) | 非诉业务 | 中国大陆 | GitHub 自动采集 | 3 | 2026-12-09 | MIT |
| 63 | [chinese-civil-litigation-skill（christyxk-ship-it/chinese-civil-litigation-skill）](https://github.com/christyxk-ship-it/chinese-civil-litigation-skill) | 诉讼仲裁 | 中国大陆 | GitHub 自动采集 | 2 | 2026-12-01 | Apache-2.0 |
| 64 | [chinese-law-skills（lttxzmj/chinese-law-skills）](https://github.com/lttxzmj/chinese-law-skills) | 法律检索 | 中国大陆 | GitHub 自动采集 | 2 | 2026-11-17 | MIT |
| 65 | [openlawkit（qwertyzhu/openlawkit）](https://github.com/qwertyzhu/openlawkit) | 非诉业务 | 中国大陆 | GitHub 自动采集 | 2 | 2026-08-29 | Apache-2.0 |
| 66 | [legal-writing-samples（liujunchao-nju/legal-writing-samples）](https://github.com/liujunchao-nju/legal-writing-samples) | 非诉业务 | 中国大陆 | GitHub 自动采集 | 1 | 2026-11-24 | MIT |
| 67 | [contract-review-checklist（liujunchao-nju/contract-review-checklist）](https://github.com/liujunchao-nju/contract-review-checklist) | 非诉业务 | 中国大陆 | GitHub 自动采集 | 1 | 2026-11-24 | MIT |
| 68 | [legal-literature-analysis（jm2332855007/legal-literature-analysis）](https://github.com/jm2332855007/legal-literature-analysis) | 其他 | 中国大陆 | GitHub 自动采集 | 1 | 2026-10-19 | — |
| 69 | [cn-law-verify（songoao25/cn-law-verify）](https://github.com/songoao25/cn-law-verify) | 法律检索 | 中国大陆 | GitHub 自动采集 | 1 | 2026-12-08 | MIT |
| 70 | [legal-case-matching（symbolccc/legal-case-matching）](https://github.com/symbolccc/legal-case-matching) | 司法裁判 | 中国大陆 | GitHub 自动采集 | 1 | 2026-12-02 | MIT |
| 71 | [dknowc-legal-assistant（dylanzhangzx/dknowc-legal-assistant）](https://github.com/dylanzhangzx/dknowc-legal-assistant) | 法律检索 | 中国大陆 | GitHub 自动采集 | 1 | 2026-12-08 | — |
| 72 | [my-skills（dainch/my-skills）](https://github.com/dainch/my-skills) | 其他 | 中国大陆 | GitHub 自动采集 | 1 | 2026-11-04 | MIT |
| 73 | [contract-redflag（zhbehx/contract-redflag）](https://github.com/zhbehx/contract-redflag) | 非诉业务 | 中国大陆 | GitHub 自动采集 | 1 | 2026-10-28 | MIT |
| 74 | [Chinese-Legal-Provisions-Memorization-Tool（dmao65494-hue/Chinese-Legal-Provisions-Memorization-Tool）](https://github.com/dmao65494-hue/Chinese-Legal-Provisions-Memorization-Tool) | 其他 | 中国大陆 | GitHub 自动采集 | 1 | 2026-11-14 | — |
| 75 | [gxls（Huatao-1/gxls）](https://github.com/Huatao-1/gxls) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-12-07 | MIT |
| 76 | [chinese-legal-skills（MengSu-XJTU/chinese-legal-skills）](https://github.com/MengSu-XJTU/chinese-legal-skills) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-12-02 | — |
| 77 | [chinese-legal-paper-writing（jyou19750-a11y/chinese-legal-paper-writing）](https://github.com/jyou19750-a11y/chinese-legal-paper-writing) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-12-02 | — |
| 78 | [chinese-legal-drafting-skill（haopeiran1/chinese-legal-drafting-skill）](https://github.com/haopeiran1/chinese-legal-drafting-skill) | 非诉业务 | 中国大陆 | GitHub 自动采集 | — | 2026-11-28 | — |
| 79 | [cn-scc-filing-skill（dzg1986/cn-scc-filing-skill）](https://github.com/dzg1986/cn-scc-filing-skill) | 合规 | 中国大陆 | GitHub 自动采集 | — | 2026-11-09 | Other |
| 80 | [legal-article-retrieval-kimi-webbridge（Z-rrsss/legal-article-retrieval-kimi-webbridge）](https://github.com/Z-rrsss/legal-article-retrieval-kimi-webbridge) | 法律检索 | 中国大陆 | GitHub 自动采集 | — | 2026-10-18 | — |
| 81 | [labor-law-cn（yizhi-shi/labor-law-cn）](https://github.com/yizhi-shi/labor-law-cn) | 劳动法 | 中国大陆 | GitHub 自动采集 | — | 2026-11-10 | Other |
| 82 | [chinese-law-agent（lizhengyang-byte/chinese-law-agent）](https://github.com/lizhengyang-byte/chinese-law-agent) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-11-04 | — |
| 83 | [property-fee-lawsuit-defense（liudehuaddgg/property-fee-lawsuit-defense）](https://github.com/liudehuaddgg/property-fee-lawsuit-defense) | 诉讼仲裁 | 中国大陆 | GitHub 自动采集 | — | 2026-10-26 | MIT |
| 84 | [contract-legal-review（827827sy-design/contract-legal-review）](https://github.com/827827sy-design/contract-legal-review) | 非诉业务 | 中国大陆 | GitHub 自动采集 | — | 2026-10-13 | MIT |
| 85 | [china-law-verified（gelibing8-rgb/china-law-verified）](https://github.com/gelibing8-rgb/china-law-verified) | 法律检索 | 中国大陆 | GitHub 自动采集 | — | 2026-09-30 | MIT |
| 86 | [interview-guide-maker（nemoyang9616811/interview-guide-maker）](https://github.com/nemoyang9616811/interview-guide-maker) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-12-04 | MIT |
| 87 | [legal-skill-forge（dayueyue/legal-skill-forge）](https://github.com/dayueyue/legal-skill-forge) | 其他 | 待确认 | GitHub 自动采集 | — | 2026-12-04 | — |
| 88 | [dknowc-trusted-search（dylanzhangzx/dknowc-trusted-search）](https://github.com/dylanzhangzx/dknowc-trusted-search) | 法律检索 | 中国大陆 | GitHub 自动采集 | — | 2026-12-08 | MIT |
| 89 | [anhui-legal-tender-radar（137330246/anhui-legal-tender-radar）](https://github.com/137330246/anhui-legal-tender-radar) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-11-27 | MIT |
| 90 | [legal-tender-radar（137330246/legal-tender-radar）](https://github.com/137330246/legal-tender-radar) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-11-20 | MIT |
| 91 | [skills（bezierC0/skills）](https://github.com/bezierC0/skills) | 其他 | 其他 | GitHub 自动采集 | — | 2026-11-18 | MIT |
| 92 | [jp-law-search（tsxcn/jp-law-search）](https://github.com/tsxcn/jp-law-search) | 法律检索 | 其他 | GitHub 自动采集 | — | 2026-11-17 | MIT |
| 93 | [uslaw-legal-search（tsxcn/uslaw-legal-search）](https://github.com/tsxcn/uslaw-legal-search) | 法律检索 | 其他 | GitHub 自动采集 | — | 2026-11-17 | MIT |
| 94 | [lawyer-svg-kit（XJHwxjb/lawyer-svg-kit）](https://github.com/XJHwxjb/lawyer-svg-kit) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-11-16 | MIT |
| 95 | [company-dd-report（qin-221/company-dd-report）](https://github.com/qin-221/company-dd-report) | 非诉业务 | 待确认 | GitHub 自动采集 | — | 2026-11-09 | MIT |
| 96 | [patent-query-skills（freshrainny/patent-query-skills）](https://github.com/freshrainny/patent-query-skills) | 知识产权 | 中国大陆 | GitHub 自动采集 | — | 2026-10-30 | — |
| 97 | [ExpatRights（ExpatRights/ExpatRights）](https://github.com/ExpatRights/ExpatRights) | 涉外法律 | 中国大陆 | GitHub 自动采集 | — | 2026-09-08 | — |
| 98 | [china-legal-ai-skills（ahussnain58k-droid/china-legal-ai-skills）](https://github.com/ahussnain58k-droid/china-legal-ai-skills) | 其他 | 中国大陆 | GitHub 自动采集 | — | 2026-07-10 | — |
| 99 | [compare-contract-risk-migration-skill（liusite66-dev/compare-contract-risk-migration-skill）](https://github.com/liusite66-dev/compare-contract-risk-migration-skill) | 非诉业务 | 中国大陆 | GitHub 自动采集 | — | 2026-08-25 | MIT |

## 项目详情

### 1. [Legal-Skills-Chinese（中文法律推理技能库）](https://github.com/THUYRan/Legal-Skills-Chinese)

- **开发主体**：THUYRan（胡伊然，个人及执业法律专业人员团队维护）
- **产品 / 平台**：Legal-Skills-Chinese（遵循 Anthropic Agent Skills 规范的技能库）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：38 个由执业法律专业人员手写并验证的法律推理技能（36 个原子能力 + 2 个复合能力），覆盖检索→事实要素处理→法律解释→推理→论证组织→风险评估→文书与事务管理的完整链条；复合能力按固定主线自动调度原子能力
- **二级功能项**：案情梳理与事实认定、争点归纳、法律适用判断、风险评估
- **能力规模**：38 个技能（36 原子 + 2 复合）
- **适用场景 / 用户**：执业律师、企业法务、法律研究者；适用于法条/案例检索、要素提取、争议识别、法律论证、文书生成与判决预测等
- **知识库 / 数据来源**：不绑定数据库；检索类技能仅定义检索方法论，可外接北大法宝 MCP（1.6 亿+案例、500 万+法规）以获取真实可溯源数据
- **外部依赖**：可外接北大法宝 MCP（1.6 亿+案例、500 万+法规）
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **许可证**：CC BY-NC-ND 4.0
- **功能结构**：核心：法律推理/案例分析（次：法律检索、文书/文件起草）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1031 / 2026-11-15
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/THUYRan/Legal-Skills-Chinese>
- **变更历史**：2026-12-07 GitHub star数：1011 → 1025；2026-12-08 GitHub star数：1025 → 1028；2026-12-09 GitHub star数：1028 → 1031；2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 案情梳理与事实认定、争点归纳、法律适用判断、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：明确声明不提供法律意见、不构成法律结论、不能替代律师，输出须执业人员审阅；默认面向中国大陆成文法，其他法域需自行调整法律前提；检索技能不绑定数据库，未接入 MCP 时案例/法条须标注[待检索]/[待查]，不得编造；CC BY-NC-ND 4.0 许可禁止商用与演绎

<details>
<summary>信息来源</summary>

https://github.com/THUYRan/Legal-Skills-Chinese ; https://api.github.com/repos/THUYRan/Legal-Skills-Chinese ; https://raw.githubusercontent.com/THUYRan/Legal-Skills-Chinese/main/README.md

</details>

### 2. [legal-skills（法律人 Skills 集合）](https://github.com/cat-xierluo/legal-skills)

- **开发主体**：杨卫薪律师（cat-xierluo）
- **产品 / 平台**：legal-skills（专家套件 + 单独技能分发）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向法律工作者的 AI Agent Skills 集合，按专家套件发布，包含法律研究、诉讼分析、法律方案生成、文本格式化、问答提取、法院短信处理及 OCR/文档处理等能力
- **二级功能项**：多技能路由、专家套件
- **能力规模**：多套件分发（专家套件 + 单独技能，README 未标注总数）
- **适用场景 / 用户**：法律从业者（律师、法务、法律作者）；覆盖法律业务、专业文章写作、资料整理、诉讼分析、法律研究、文本格式化等
- **知识库 / 数据来源**：法律业务方法与公开法律资料；部分技能可接元典等法律数据库/MCP 或 OCR API
- **外部依赖**：部分技能需元典/法律数据库 MCP 或 API；OCR 类技能需自行配置 API Token
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：MIT / CC-BY-NC（按技能区分）
- **功能结构**：核心：综合技能库/工作流（次：法律检索、诉讼辅助）；边缘：OCR/文档解析、格式转换/Office 编辑、消息推送
- **边缘功能依赖**：OCR/文档解析：未确认；格式转换/Office 编辑：未确认；消息推送：未确认
- **解析质量抽验**：待抽验
- **Star / 最近更新**：857 / 2026-12-09
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/cat-xierluo/legal-skills>
- **变更历史**：2026-12-07 GitHub star数：844 → 855；2026-12-07 最近更新时间：2026-11-29 → 2026-12-06；2026-12-08 GitHub star数：855 → 856；2026-12-08 最近更新时间：2026-12-06 → 2026-12-08；2026-12-09 GitHub star数：856 → 857；2026-12-09 最近更新时间：2026-12-08 → 2026-12-09；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、专家套件（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：未确认；格式转换/Office 编辑：未确认；消息推送：未确认（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：许可分 MIT 与 CC-BY-NC 两类，商用需另行授权；部分技能依赖外部 API/MCP，配置缺失时功能受限；README 标注部分技能已归档

<details>
<summary>信息来源</summary>

https://github.com/cat-xierluo/legal-skills ; https://api.github.com/repos/cat-xierluo/legal-skills ; https://raw.githubusercontent.com/cat-xierluo/legal-skills/main/README.md ; https://cat-xierluo.github.io/legal-skills/

</details>

### 3. [Claude for Legal — 中国法版本](https://github.com/CSlawyer1985/claude-for-legal-ZH)

- **开发主体**：CSlawyer1985（中国法版本维护者）
- **产品 / 平台**：claude-for-legal-ZH（插件集 + MCP 连接器参考框架）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向中国法律实务的通用插件集，含 174 个技能与 12 个领域 Agent，内置参考材料与法律数据连接器参考框架，可在 Claude Code、DeepSeek Harness、WorkBuddy 等环境运行
- **二级功能项**：多技能路由、专家套件
- **能力规模**：16 个业务领域 · 174 个技能 · 12 个领域 Agent
- **适用场景 / 用户**：中国法律实务律师、法务、法律研究者；覆盖商事合同、公司并购、劳动用工、争议解决、刑事辩护、中国法研究、政府采购、数据与 AI 合规、法学教育等 16 个领域
- **知识库 / 数据来源**：内置参考材料；元典 MCP 为默认检索声明，北大法宝、威科先行、聚法提供按需接入资料
- **外部依赖**：需授权的法律检索 MCP（元典默认；北大法宝/威科先行/聚法按需）；未连接时引用标注“未验证”
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：综合技能库/工作流（次：合规审查、合同审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：957 / 2026-09-28
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/CSlawyer1985/claude-for-legal-ZH>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、专家套件（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：所有输出为律师审查草稿，不构成法律意见；MCP 需宿主完成认证与实调，配置存在不代表可用；关键引用须回查原始来源

<details>
<summary>信息来源</summary>

https://github.com/CSlawyer1985/claude-for-legal-ZH ; https://api.github.com/repos/CSlawyer1985/claude-for-legal-ZH ; https://raw.githubusercontent.com/CSlawyer1985/claude-for-legal-ZH/main/README.md ; https://cslawyer1985.github.io/claude-for-legal-ZH/

</details>

### 4. [China Law Case Analysis Skills（中国法律类案分析 Skills）](https://github.com/wesky820/china-law-case-analysis-skills)

- **开发主体**：wesky820
- **产品 / 平台**：china-law-case-analysis-skills
- **领域 / 法域**：民商事 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：把人民法院案例库入库案例的裁判规则拆解为按案由组织的 skill，帮助用户看清事实、争点、裁判规则与风险，不替代律师法律意见
- **二级功能项**：裁判规则提取、争点归纳、风险评估
- **能力规模**：案由级 skill 库，覆盖合同、侵权、公司、破产、知识产权、劳动、婚姻家庭、继承、物权、金融保险、票据证券、海事海商、环境公益、执行、仲裁与程序类案由（未标注总数）
- **适用场景 / 用户**：中国民商事争议当事人、律师、法务；按案由进行类案裁判规则问答
- **知识库 / 数据来源**：人民法院案例库入库案例中的裁判规则
- **外部依赖**：无运行时外部数据依赖；内容基于入库案例预先整理
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **功能结构**：核心：法律推理/案例分析；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：102 / 2026-07-30
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/wesky820/china-law-case-analysis-skills>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 裁判规则提取、争点归纳、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：仅覆盖入库案例中的裁判规则，不保证个案结论；README 明示免责声明；未提供统一检索接口

<details>
<summary>信息来源</summary>

https://github.com/wesky820/china-law-case-analysis-skills ; https://api.github.com/repos/wesky820/china-law-case-analysis-skills ; https://raw.githubusercontent.com/wesky820/china-law-case-analysis-skills/main/README.md

</details>

### 5. [PE/VC 交易文件审阅 Skill](https://github.com/hoangkiann-debug/PE_VC_transaction_docs_review)

- **开发主体**：hoangkiann-debug（Gardner's Vault）
- **产品 / 平台**：PE_VC_transaction_docs_review
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：从投资人立场审阅 PE/VC 交易文件，覆盖红线跟踪、跨文件冲突、市场采用比例，并输出问题清单与修改建议，支持 Word 批注/修订稿
- **二级功能项**：交易文件审阅、风险分级
- **能力规模**：1 个复合审阅技能
- **适用场景 / 用户**：私募股权/风险投资律师、投资人、法务；审阅人民币及红筹/VIE 美元架构交易文件
- **知识库 / 数据来源**：用户上传的交易文件；结合版本清单与 SHA-256 校验
- **外部依赖**：以用户上传交易文件为输入；不依赖外部法律数据库；可选 Word 原生批注组件
- **输入 → 输出**：文件 → 审查意见
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：合同审查；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：18 / 2026-08-10
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/hoangkiann-debug/PE_VC_transaction_docs_review>
- **变更历史**：2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 交易文件审阅、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：修改版不得表述为官方维护；Word 批注需确认作者显示名；可选组件需自行评估许可

<details>
<summary>信息来源</summary>

https://github.com/hoangkiann-debug/PE_VC_transaction_docs_review ; https://api.github.com/repos/hoangkiann-debug/PE_VC_transaction_docs_review ; https://raw.githubusercontent.com/hoangkiann-debug/PE_VC_transaction_docs_review/main/README.md ; https://skillhub.cn/skills/pe-vc-transaction-docs-review

</details>

### 6. [Legal Skills（pa1nrui1）](https://github.com/pa1nrui1/legal-skills)

- **开发主体**：潘睿律师（广东广和（长春）律师事务所）
- **产品 / 平台**：legal-skills（中国法律 AI Agent Skills）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：将中国法律工作拆成可路由、可复核、可接管的 Agent Skills，强调任务识别、材料读取、来源边界、法规案例校验、草稿生成与出稿前人工复核
- **二级功能项**：多技能路由、工作流编排
- **能力规模**：58 个技能（README 标注）
- **适用场景 / 用户**：律师、企业法务；覆盖法律咨询、诉讼、刑辩、劳动争议、破产、合同、合规、检索与文书交付
- **知识库 / 数据来源**：中国法律材料与用户文件；需自行配置法规检索、OCR、云文档等外部能力
- **外部依赖**：需自行配置法规检索、OCR、云文档和审批权限；凭证不得提交公开仓库
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流（次：法律检索、文书/文件起草）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：121 / 2026-07-03
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/pa1nrui1/legal-skills>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、工作流编排（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：真实业务使用前需自行配置律师身份、机构、工作区与数据库凭证；输出仍需律师复核；README 含免责声明

<details>
<summary>信息来源</summary>

https://github.com/pa1nrui1/legal-skills ; https://api.github.com/repos/pa1nrui1/legal-skills ; https://raw.githubusercontent.com/pa1nrui1/legal-skills/main/README.md ; https://www.panrui.xyz/projects/legal-skills/

</details>

### 7. [Legal Agent Skills](https://github.com/Decikingship/legal-agent-skills)

- **开发主体**：Decikingship（Skill 中心）
- **产品 / 平台**：legal-agent-skills
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向中文法律工作的 AI 技能与专家工作流集合，含技能、专家配置、Python 工具、模板、评估用例与可部署包
- **二级功能项**：多技能路由、工作流编排
- **能力规模**：70 个技能 · 34 个专家配置（README 标注）
- **适用场景 / 用户**：法律从业者与企业法务；覆盖法律检索、诉讼分析、合同审查、企业合规、外国企业来华业务与文书处理
- **知识库 / 数据来源**：每项技能提供来源台账、交付模板与评估用例；法律检索需自有授权 API
- **外部依赖**：需使用者自行提供已获授权的兼容法律 API 服务与凭据（如 ZHIHE_BASE_URL）；仓库不含数据库访问权
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：24 / 2026-10-14
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/Decikingship/legal-agent-skills>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、工作流编排（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：“官方”仅指 Skill 中心维护，不代表政府或展会背书；不承诺审批/获客结果；检索结论需按地域与日期重新核验

<details>
<summary>信息来源</summary>

https://github.com/Decikingship/legal-agent-skills ; https://api.github.com/repos/Decikingship/legal-agent-skills ; https://raw.githubusercontent.com/Decikingship/legal-agent-skills/main/README.md ; https://skill.zhiexa.com/skills

</details>

### 8. [Legal Document Assistant（中国法律文书撰写助手）](https://github.com/fayayy888/legal-document-assistant)

- **开发主体**：fayayy888
- **产品 / 平台**：legal-document-assistant
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：面向中国执业律师的 AI Agent Skill，按接案分析到文书成稿的完整流程处理诉讼与非诉文书，而非模板填充
- **二级功能项**：起诉状/答辩状起草、文书润色
- **能力规模**：至少 5 个文书/审查技能（README 列出 5 项）
- **适用场景 / 用户**：中国执业律师；民事起诉状、答辩状、合同审查、法律意见书、委托代理前案件分析
- **知识库 / 数据来源**：用户提供的案件材料与文书模板
- **外部依赖**：公开信息未说明固定外部数据依赖
- **输入 → 输出**：文件 → 法律文书
- **接入方式**：其他
- **功能结构**：核心：文书/文件起草（次：诉讼辅助）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：37 / 2026-06-24
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/fayayy888/legal-document-assistant>
- **变更历史**：2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 起诉状/答辩状起草、文书润色（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：公开信息未标注许可证；所有产出仍需律师复核；未说明外部法条/案例核验机制

<details>
<summary>信息来源</summary>

https://github.com/fayayy888/legal-document-assistant ; https://api.github.com/repos/fayayy888/legal-document-assistant ; https://raw.githubusercontent.com/fayayy888/legal-document-assistant/main/README.md

</details>

### 9. [Greater China Legal（大中华区法律 Agent Skills）](https://github.com/vivy-yi/Greater-China-Legal)

- **开发主体**：vivy-yi
- **产品 / 平台**：Greater China Legal Agent Skills
- **领域 / 法域**：其他 / 其他
- **项目形态**：聚合型
- **核心功能**：基于 Anthropic claude-for-legal 深度适配的多法域 Skill 体系，覆盖 36 个法律场景与 574 个 SKILL.md，含场景级 Agent 与事件钩子
- **二级功能项**：多技能路由、专家套件
- **能力规模**：36 个法律场景 · 574 个 SKILL.md · 8 个场景级 Agent · 27 个事件触发器
- **适用场景 / 用户**：大中华区律师、法务、合规人员；覆盖中国大陆、中国香港、中国澳门、中国台湾、新加坡的法律场景
- **知识库 / 数据来源**：元典、裁判文书网、北达、政府平台、网络搜索等来源标注；内置跨场景推理原子能力
- **外部依赖**：输出按来源标注；部分能力依赖外部检索源（元典/裁判文书网/政府平台/网络搜索）
- **输入 → 输出**：文本 → 其他
- **接入方式**：其他
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：52 / 2026-08-20
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/vivy-yi/Greater-China-Legal>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、专家套件（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：多法域适配需使用者自行核对当地法律前提；README 明示非法律意见；配置存在不等于已实测可用

<details>
<summary>信息来源</summary>

https://github.com/vivy-yi/Greater-China-Legal ; https://api.github.com/repos/vivy-yi/Greater-China-Legal ; https://raw.githubusercontent.com/vivy-yi/Greater-China-Legal/main/README.md

</details>

### 10. [西格玛小鬼律师投标工作流](https://github.com/kwf18423059038-pixel/sigma-legal-bid-workflow)

- **开发主体**：西格玛小鬼（kwf18423059038-pixel）
- **产品 / 平台**：sigma-legal-bid-workflow
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：从采购文件出发，协助说明项目要求与材料缺口，推进人员与业绩配置、服务方案、响应文件组装、评审指引、终稿校对及签章密封递交准备
- **二级功能项**：模板套用、文书润色
- **能力规模**：1 个复合型 Agent Skill（含新手模式、私有经验库等模块）
- **适用场景 / 用户**：律师事务所投标、询价、磋商与采购响应经办人；协助拆解采购要求、配置人员业绩、组装响应文件与递交准备
- **知识库 / 数据来源**：采购文件与用户私有库（历史标书、合同、业绩证明）；可选元典兼容入口
- **外部依赖**：可选配置元典兼容入口；未配置时法律/案例结论暂停；PDF 脱敏可选 PyMuPDF（AGPL/商业许可）
- **输入 → 输出**：文件 → 法律文书
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：文书/文件起草；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：18 / 2026-09-14
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/kwf18423059038-pixel/sigma-legal-bid-workflow>
- **变更历史**：2026-12-07 GitHub star数：17 → 18；2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 模板套用、文书润色（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：资格、业绩、报价与诉讼策略仍需律师确认；缺少可选能力时暂停受影响环节；PyMuPDF 许可需自行确认

<details>
<summary>信息来源</summary>

https://github.com/kwf18423059038-pixel/sigma-legal-bid-workflow ; https://api.github.com/repos/kwf18423059038-pixel/sigma-legal-bid-workflow ; https://raw.githubusercontent.com/kwf18423059038-pixel/sigma-legal-bid-workflow/main/README.md ; https://skillhub.cn/skills/user_7c551cde/sigma-legal-bid-workflow

</details>

### 11. [WorkBuddy 中国法务 Skill 压缩包](https://github.com/MAXXXXXLI/workbuddy-cn-legal-skills)

- **开发主体**：MAXXXXXLI（基于 Anthropic claude-for-legal 改编）
- **产品 / 平台**：workbuddy-cn-legal-skills
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：将 Anthropic claude-for-legal 原始素材适配为中文、可导入 WorkBuddy 的 skill 压缩包，补充中国大陆法律与监管语境提示及人工复核提醒
- **二级功能项**：多技能路由
- **能力规模**：151 个 skill（README 标注）
- **适用场景 / 用户**：WorkBuddy 用户中的律师、法务、合规人员；覆盖合同审查、数据合规、AI 治理、劳动、知识产权、争议解决等
- **知识库 / 数据来源**：原始素材来自 Anthropic PBC 开源项目 claude-for-legal
- **外部依赖**：公开信息未说明运行时外部数据依赖
- **输入 → 输出**：文本 → 其他
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：9 / 2026-05-14
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/MAXXXXXLI/workbuddy-cn-legal-skills>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：改编自上游项目，需结合具体事实与现行法规专业复核；未说明外部检索能力

<details>
<summary>信息来源</summary>

https://github.com/MAXXXXXLI/workbuddy-cn-legal-skills ; https://api.github.com/repos/MAXXXXXLI/workbuddy-cn-legal-skills ; https://raw.githubusercontent.com/MAXXXXXLI/workbuddy-cn-legal-skills/main/README.md ; https://github.com/anthropics/claude-for-legal

</details>

### 12. [Chinese Legal Assistant Agent Skill（XimilalaXiang/Law）](https://github.com/XimilalaXiang/Law)

- **开发主体**：XimilalaXiang
- **产品 / 平台**：Law（法律咨询与诉讼分析 Skill）
- **领域 / 法域**：民商事 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：基于真实法律 API 检索的法律咨询与诉讼分析 Skill，按意图与复杂度分级，支持法条/案例并行检索、风险分级与文书生成导出
- **二级功能项**：法条检索、案例检索、跨库聚合
- **能力规模**：1 个技能（含检索、分析、文书等模块）
- **适用场景 / 用户**：日常法律咨询与诉讼分析需求者；覆盖中国大陆法律体系
- **知识库 / 数据来源**：法条 API（法律法规数据库）与案例 API（裁判文书数据库）
- **外部依赖**：依赖法条检索 API 与案例检索 API，需配置凭证；API 失败时按 README 规则重试或降级
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：MIT（README 标注；GitHub API 未识别）
- **功能结构**：核心：法律检索（次：法律推理/案例分析、文书/文件起草）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：7 / 2026-04-19
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/XimilalaXiang/Law>
- **变更历史**：2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、案例检索、跨库聚合（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不构成正式法律意见，须持证律师审核；API 凭证与可用性需自行配置

<details>
<summary>信息来源</summary>

https://github.com/XimilalaXiang/Law ; https://api.github.com/repos/XimilalaXiang/Law ; https://raw.githubusercontent.com/XimilalaXiang/Law/master/README.md

</details>

### 13. [律页法律技能 · Lawyeah Legal Skills](https://github.com/Lawyeah-Tech/lawyeah)

- **开发主体**：Lawyeah-Tech（律页）
- **产品 / 平台**：lawyeah（Open Agent Skills for Chinese mainland legal practice）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向中国大陆律师办案与合同技能的公开技能库，按 21 个办案领域与 11 个合同审查/起草包组织，支持整体安装到 Agent 后以 / 调用
- **二级功能项**：多技能路由、专家套件
- **能力规模**：32 个包（21 办案领域 + 11 合同包）· 1998 个原子技能 · 32 个入口技能
- **适用场景 / 用户**：中国大陆执业律师、律师助理；按办案领域或合同类型调用技能
- **知识库 / 数据来源**：律页 MCP 提供法条、类案、实务与范本核验；未接入时按包内方法继续
- **外部依赖**：可选律页 MCP（只读，需官网授权）；未接入时依赖未核验规则的结论停止或待核
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：综合技能库/工作流（次：合同审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：9 / 2026-08-31
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/Lawyeah-Tech/lawyeah>
- **变更历史**：2026-12-07 GitHub star数：8 → 9；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、专家套件（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：MCP 需申请授权且不得写入 API Key；依赖未核验规则的结论应停止/待核；按同名目录整体替换更新

<details>
<summary>信息来源</summary>

https://github.com/Lawyeah-Tech/lawyeah ; https://api.github.com/repos/Lawyeah-Tech/lawyeah ; https://raw.githubusercontent.com/Lawyeah-Tech/lawyeah/main/README.md ; https://www.lawyeah.cn

</details>

### 14. [Chinese Legal Skills（中国诉讼全流程 Skills）](https://github.com/wesky820/Chinese-legal-skills)

- **开发主体**：wesky820
- **产品 / 平台**：Chinese-legal-skills
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：由 30 个协作 SKILL.md 组成的中国诉讼中立循环，强调证据驱动、双向研究、全程可追溯，每个决定性争点同时呈现有利与不利路径
- **二级功能项**：诉讼流程指引、证据整理装册
- **能力规模**：30 个相互协作的 SKILL.md
- **适用场景 / 用户**：中国法律咨询与诉讼参与者；覆盖问题确认、材料接收、证据审查、事实整理、检索、诉讼评估、文书起草、庭审、上诉与执行
- **知识库 / 数据来源**：用户材料；元典/北大法宝 MCP 配置与 web-access 降级
- **外部依赖**：可配置元典或北大法宝 MCP；无 MCP 时降级 web-access
- **输入 → 输出**：文件 → 法律文书
- **接入方式**：其他
- **功能结构**：核心：诉讼辅助（次：法律推理/案例分析）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-07-29
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/wesky820/Chinese-legal-skills>
- **变更历史**：2026-12-09 核心功能标签： → 诉讼辅助（功能标注）；2026-12-09 二级功能项： → 诉讼流程指引、证据整理装册（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 含免责声明；不生成确定性结论；类案与法条需实际调用可用 MCP 或降级核验

<details>
<summary>信息来源</summary>

https://github.com/wesky820/Chinese-legal-skills ; https://api.github.com/repos/wesky820/Chinese-legal-skills ; https://raw.githubusercontent.com/wesky820/Chinese-legal-skills/main/README.md

</details>

### 15. [法律自助助手 · legal-selfhelp](https://github.com/zzggccqwedsa-afk/legal-selfhelp-skill)

- **开发主体**：zzggccqwedsa-afk
- **产品 / 平台**：legal-selfhelp-skill
- **领域 / 法域**：民商事 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：PLawBench 导向的中国法律自助 Skill，以“律师替代”角色通过追问澄清事实，内置离线法条库并自动检索注入上下文，生成文书草稿
- **二级功能项**：法律适用判断、风险评估
- **能力规模**：1 个技能（legal-selfhelp v2.0.0，含离线法条库与多类文书模板）
- **适用场景 / 用户**：普通公众与当事人；提供定性、不利事实排查、胜诉可能性评估、程序指引、文书草稿与演练
- **知识库 / 数据来源**：内置离线法条库（民法典、司法解释、刑法、知识产权、公司法、劳动法、涉外等），可对接北大法宝在线优先
- **外部依赖**：不依赖外部联网后端（离线法条库）；可选 LLM_API_KEY 与北大法宝在线检索
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **功能结构**：核心：法律推理/案例分析（次：法律检索、文书/文件起草）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：2 / 2026-08-01
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/zzggccqwedsa-afk/legal-selfhelp-skill>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：明确不是律师，不替代执业律师；重大事项须律师把关；法条需复核现行效力

<details>
<summary>信息来源</summary>

https://github.com/zzggccqwedsa-afk/legal-selfhelp-skill ; https://api.github.com/repos/zzggccqwedsa-afk/legal-selfhelp-skill ; https://raw.githubusercontent.com/zzggccqwedsa-afk/legal-selfhelp-skill/main/README.md

</details>

### 16. [Legal IP Skills CN](https://github.com/wenxin097-ship-it/legal-ip-skills-cn)

- **开发主体**：wenxin097-ship-it
- **产品 / 平台**：legal-ip-skills-cn
- **领域 / 法域**：知识产权 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向 Codex 的中国法律与知识产权 skills 包，提供通用法律分析、IP 专业工作流与独立 skill 校验工具，附使用手册与安装脚本
- **二级功能项**：多技能路由、专家套件
- **能力规模**：通用法律分析 + 商标/专利/著作权/商业秘密/开源合规等技能（README 未标注总数）
- **适用场景 / 用户**：中国法律与知识产权从业者；覆盖商标、专利、著作权、商业秘密、开源合规及通用法律分析
- **知识库 / 数据来源**：使用手册与审阅记录；官方数据库检索需结合实时来源
- **外部依赖**：未说明固定外部数据依赖；涉及最新法律、期限、金额与官方数据库检索时应结合实时来源复核
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **功能结构**：核心：综合技能库/工作流（次：合规审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：0 / 2026-06-16
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/wenxin097-ship-it/legal-ip-skills-cn>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、专家套件（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不构成正式法律意见；涉及最新法律与官方数据库检索需实时复核；README 未标注许可证

<details>
<summary>信息来源</summary>

https://github.com/wenxin097-ship-it/legal-ip-skills-cn ; https://api.github.com/repos/wenxin097-ship-it/legal-ip-skills-cn ; https://raw.githubusercontent.com/wenxin097-ship-it/legal-ip-skills-cn/main/README.md

</details>

### 17. [KAI-民商事诉讼大师-Lite版](https://skillhub.cn/skills/user_b1d080a7/kai)

- **开发主体**：资深民商事诉讼律师团队（SkillHub 用户 @user_b1d080a7）
- **产品 / 平台**：KAI-民商事诉讼大师-Lite版（SkillHub Skill）
- **领域 / 法域**：民商事 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：资深民商事诉讼律师基于要件审判方法与请求权基础分析法，融合 20 年诉讼经验和团队管理流程打造，支持民商事诉讼案件全流程处理；8 个核心子技能为立项建档和文件管理、案情梳理和法律分析、起诉状写作、答辩状写作、证据目录制作、质证意见写作、代理意见写作、上诉状写作
- **二级功能项**：诉讼流程指引、证据整理装册、质证意见
- **能力规模**：8 个核心子技能模块；配 10 个案件类型要件库 + 220+ 案由请求权基础总览
- **适用场景 / 用户**：民商事诉讼律师、律所团队；适用于合同、侵权、物权、房产、公司股权、婚姻家庭继承、劳动合同、担保、知识产权、人格权等案件的诉讼全流程
- **知识库 / 数据来源**：10 个案件类型要件库；220+ 案由请求权基础总览
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **功能结构**：核心：诉讼辅助（次：法律推理/案例分析、文书/文件起草）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://skillhub.cn/skills/user_b1d080a7/kai>
- **变更历史**：2026-12-09 核心功能标签： → 诉讼辅助（功能标注）；2026-12-09 二级功能项： → 诉讼流程指引、证据整理装册、质证意见（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：Lite 版仅含 8 个核心模块；SkillHub 页面显示 2 个月前更新，未标注具体日期与许可证；仅据公开介绍填写，未实际试用

<details>
<summary>信息来源</summary>

小红书推荐内容；SkillHub 项目页 https://skillhub.cn/skills/user_b1d080a7/kai

</details>

### 18. [劳动争议智能办案引擎 LaborPilot（全国规则＋浙江口径）](https://skillhub.cn/skills/user_fb542783/laborpilot)

- **开发主体**：金莉珊律师（SkillHub 用户 @user_fb542783）
- **产品 / 平台**：LaborPilot（SkillHub Skill）
- **领域 / 法域**：劳动法 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：输入案件材料，产出法律分析、金额计算和仲裁文书；内置 96 个争点知识卡，采用全国规则＋浙江地方口径双层，浙江口径含效力闸门与废止复核标注
- **二级功能项**：法律适用判断、风险评估
- **能力规模**：96 个争点知识卡（全国规则＋浙江口径双层）
- **适用场景 / 用户**：劳动争议律师、企业法务；适用于劳动争议案件分析、经济补偿/赔偿金/加班费/工伤待遇计算、仲裁申请书及证据清单生成
- **知识库 / 数据来源**：96 个争点知识卡（全国规则＋浙江地方口径）
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **功能结构**：核心：法律推理/案例分析（次：文书/文件起草）；边缘：金额计算
- **边缘功能依赖**：金额计算：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://skillhub.cn/skills/user_fb542783/laborpilot>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 金额计算：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：产出的所有分析结果和法律文书均由 AI 辅助生成，仅供参考，必须经专业律师审核后方可使用；浙江口径为地方口径，其他地区须自行核对；未标注许可证；未实际试用

<details>
<summary>信息来源</summary>

小红书推荐内容；SkillHub 项目页 https://skillhub.cn/skills/user_fb542783/laborpilot

</details>

### 19. [本地法律知识库建设一体化工厂｜legal-kb-builder](https://github.com/Youchu-lawhub/legal-kb-builder)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：legal-kb-builder（本地 Skill 包）
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：本地法律知识库建设一体化工厂；双层路由＋可插拔解析后端＋四条流水线（book_kb/case_kb/qa_kb/agentic）＋咨询智能体；BM25＋向量＋结构索引三路融合检索（RRF）；可选 HTTP API 与 MCP
- **二级功能项**：知识库构建、检索服务
- **能力规模**：4 条处理流水线＋咨询智能体；三路融合检索
- **适用场景 / 用户**：法律从业者、律所及法务团队；适用于把书籍、裁判文书、问答集等材料整理为可检索的本地知识库，并提供业务咨询
- **知识库 / 数据来源**：用户本地法律材料（PDF/DOCX/图片、书籍、裁判文书、问答集等）
- **外部依赖**：解析后端需自行配置（MinerU、阿里云百炼、合合信息 TextIn、PaddleOCR 等，部分需 token）；向量、OCR、API 与 MCP 按需安装；API 需 LEGAL_KB_API_TOKEN
- **输入 → 输出**：文件 → 检索结果
- **接入方式**：其他
- **许可证**：CC BY-NC-ND 4.0＋6 附加条款（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：法规库/知识库（次：法律检索）；边缘：OCR/文档解析
- **边缘功能依赖**：OCR/文档解析：本地引擎
- **解析质量抽验**：待抽验
- **Star / 最近更新**：10 / 2026-10-11
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/Youchu-lawhub/legal-kb-builder>
- **变更历史**：2026-12-09 核心功能标签： → 法规库/知识库（功能标注）；2026-12-09 二级功能项： → 知识库构建、检索服务（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：业务咨询智能体不等同于自主法律推理；采用限制性许可 CC BY-NC-ND 4.0＋6 附加条款，禁商用与 AI 训练，非 OSI 定义的开源软件；升级旧库不自动覆盖，丢失内容须从原始资料重建；API 需显式鉴权并经受控网络部署；未实际试用

<details>
<summary>信息来源</summary>

小红书推荐内容；https://github.com/Youchu-lawhub/legal-kb-builder ; https://api.github.com/repos/Youchu-lawhub/legal-kb-builder ; https://raw.githubusercontent.com/Youchu-lawhub/legal-kb-builder/main/README.md

</details>

### 20. [Contract Copilot（合同助手）](https://github.com/cat-xierluo/contract-copilot.skill)

- **开发主体**：杨卫薪律师（cat-xierluo）
- **产品 / 平台**：contract-copilot.skill（Legal Skills 子项目）
- **领域 / 法域**：民商事 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：按“交易结构、合同形式、条款语言”三层扫描并检查，输出风险清单、推荐措辞、审查报告、Word 修订批注版和起草工作台
- **二级功能项**：逐条体检、风险分级、条款起草
- **能力规模**：固定覆盖 12 类中文合同（买卖、租赁、服务、知识产权、担保、借贷与赠与、互联网协议、婚姻家事、劳动用工、房地产、建设工程、公司投资）
- **适用场景 / 用户**：律师、法务及律所团队；适用于中文商业合同审查与起草，固定覆盖 12 类合同
- **知识库 / 数据来源**：本地 references（通用审查框架、12 类合同路由、高风险条款入口、批注与修订策略）
- **外部依赖**：生成 Word 批注、修订或报告需安装脚本依赖（pip install -r scripts/requirements.txt）；首次生成须确认审查人姓名与机构，配置写入本地 config/
- **输入 → 输出**：文件 → 审查意见
- **接入方式**：其他
- **许可证**：CC BY-NC 4.0（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：合同审查（次：文书/文件起草）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：53 / 2026-06-13
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/cat-xierluo/contract-copilot.skill>
- **变更历史**：2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级、条款起草（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不替代律师对重大交易的最终签署意见；不覆盖涉外法域、外文合同与高监管行业专项审查；不能自动完成需线下审批、登记、备案或主体授权核验的事项；CC BY-NC 4.0 禁商用，商用需另行授权；未实际试用

<details>
<summary>信息来源</summary>

小红书推荐内容；https://github.com/cat-xierluo/contract-copilot.skill ; https://api.github.com/repos/cat-xierluo/contract-copilot.skill ; https://raw.githubusercontent.com/cat-xierluo/contract-copilot.skill/main/README.md

</details>

### 21. [DPA Review｜dpa-review](https://github.com/The-Data-Galaxy/dpa-review-skill)

- **开发主体**：The-Data-Galaxy（出品人：朱玲凤，据小红书推荐文案）
- **产品 / 平台**：dpa-review（Codex Skill，v0.2.13）
- **领域 / 法域**：合规 / 其他
- **项目形态**：单一功能
- **核心功能**：分阶段输出的数据处理协议审核：冷启动画像→阶段 1 材料完整性检查与数据处理概况→阶段 2 逐条审查→阶段 3 文本修改建议→阶段 4 对外谈判清单／内部升级说明；严格区分对外材料与内部底线
- **二级功能项**：合规体检、整改清单
- **能力规模**：v0.2.13；四阶段审查流程；通过 7 个 benchmark 任务
- **适用场景 / 用户**：法务、隐私合规、采购和业务团队；适用于供应商 DPA 准入初审、客户 DPA 反审、SaaS 数据保护条款审查、跨境传输与子处理者审查
- **知识库 / 数据来源**：GDPR Article 28 审查框架、中国／PIPL playbook、CSlawyer 中国法版本审查经验
- **外部依赖**：未说明固定外部数据依赖；不声称提供实时法律情报能力
- **输入 → 输出**：文件 → 审查意见
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：合规审查；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：6 / 2026-06-22
- **登记来源**：人工调研（登记日期 2026-11-26）
- **项目入口**：<https://github.com/The-Data-Galaxy/dpa-review-skill>
- **变更历史**：2026-12-09 核心功能标签： → 合规审查（功能标注）；2026-12-09 二级功能项： → 合规体检、整改清单（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不构成最终法律意见，不替代律师判断；涉及签署、跨境传输、敏感个人信息、受监管行业、重大商业责任或对外法律立场时应由专业法律顾问复核；不声称提供完整中国法法律意见或实时法律情报能力；未实际试用

<details>
<summary>信息来源</summary>

小红书推荐内容；https://github.com/The-Data-Galaxy/dpa-review-skill ; https://api.github.com/repos/The-Data-Galaxy/dpa-review-skill ; https://raw.githubusercontent.com/The-Data-Galaxy/dpa-review-skill/main/README.md

</details>

### 22. [律锥·legalskill（法律技能开源社区）](https://github.com/legalskill/legalskill)

- **开发主体**：孙律师（兼具计算机与法学双背景的执业律师）发起
- **产品 / 平台**：律锥·legalskill（法律技能开源社区）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：法律技能开源社区，以可独立运行、可组合调用的 Legal Skill 为核心产出；官方维护 2 个技能（tencent-ima-copilot-legal-consultation 五阶段法律咨询、claw-agent-workspace 智能体工作区引导），并提供 WorkBuddy 专家 Agent 包；三层架构为 skill 源→workbuddy 包→lawskill.cn 展示页
- **二级功能项**：多技能路由
- **能力规模**：2 个官方维护技能 + 1 个 WorkBuddy 专家 Agent；社区精选技能另见 SKILL_CATALOG.md（未标注总数）
- **适用场景 / 用户**：律师、法务及法律 AI 开发者；适用于法律咨询（ima.copilot 知识库 RAG）、智能体工作区管理、WorkBuddy 专家 Agent 即装即用
- **知识库 / 数据来源**：ima.copilot 知识库 RAG（法条与案例可溯源）；知识库广场、知识号、订阅知识库；非 ima.copilot 环境自动走联网检索
- **外部依赖**：ima.copilot 环境自动走 RAG 检索，非 ima.copilot 环境自动走联网检索；检索涉及的法规与案例须使用者自行核实现行有效性
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **许可证**：Apache-2.0（代码）/ CC BY-SA 4.0（内容）双许可
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：12 / 2026-06-24
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/legalskill/legalskill>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：所有产出为初步法律研究参考，不构成正式法律意见；AI 生成内容须经人工复核；严禁涉案涉密信息输入公域大模型；法规与案例有效性须自行核实；内容采用 CC BY-SA 4.0，分发修改后的内容须以相同许可公开；GitHub API 仅识别 Apache-2.0，实际为代码与内容双许可；未实际试用

<details>
<summary>信息来源</summary>

https://github.com/legalskill/legalskill ; https://api.github.com/repos/legalskill/legalskill ; https://raw.githubusercontent.com/legalskill/legalskill/main/README.md

</details>

### 23. Legal Logic Analysis（legal-logic-analysis）

- **产品 / 平台**：WorkBuddy 技能市场
- **领域 / 法域**：其他 / —
- **项目形态**：单一功能
- **核心功能**：按「管辖→事实→争点→法律→适用→风险→行动」流程做法律推理；以 IRAC（争点、规则、适用、结论）结构输出；风险按强/中/弱分级，给出行动时限与升级至执业律师的触发条件。
- **二级功能项**：争点归纳、法律适用判断、风险评估
- **适用场景 / 用户**：跨境 SaaS 服务合同的管辖、付款、数据合规与违约责任分析；员工离职带走客户名单的事实、争点、证据缺口与行动梳理；房屋租赁纠纷的事实核实、适用法律与诉讼风险评估。适用于需系统化梳理法律问题的场景。
- **知识库 / 数据来源**：内置 IRAC 框架、风险矩阵与结构化输出模板（SKILL.md）
- **输入 → 输出**：混合 → 文本答复
- **接入方式**：桌面客户端
- **功能结构**：核心：法律推理/案例分析；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-29）
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 争点归纳、法律适用判断、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：SKILL.md 明确声明提供的是法律信息，而非针对具体情形的法律意见；内置陷阱提示包括管辖假设、单一争点、确定性表述、无资质建议、法律过时等；要求以书面材料为准并关注时限，重大事项应升级至执业律师。

<details>
<summary>信息来源</summary>

本地技能包：C:\Users\苏萌\.workbuddy\skills\legal-logic-analysis\SKILL.md；元数据：C:\Users\苏萌\.workbuddy\skills\legal-logic-analysis\_skillhub_meta.json（来源 marketplace，version 1.0.0，pay_mode 0）；技能卡片截图（v1.0.0，使用量 2.4w，下载量 2.38w）

</details>

### 24. 合同审查（contract-check）

- **开发主体**：穆天膳、田紫薇（SKILL.md 标注）
- **产品 / 平台**：WorkBuddy 技能市场
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：逐条体检合同并标红高危条款，每条风险附证据坐标（法条定位、源 URL、截至日期、合同条款位置）；8 维度评分；输出主报告、JSON 结构化附件与可转 Word 批注的标记文本
- **二级功能项**：逐条体检、风险分级
- **能力规模**：7 步 + 3 半步流程、8 类高风险条款、8 维度评分、14 条硬约束（据 SKILL.md）
- **适用场景 / 用户**：买房、租房、入职劳动、借款、买卖/采购、服务/委托/合作、股权转让与投资协议签署前的合同风险提示与条款修改建议
- **知识库 / 数据来源**：权威源（官方法规库 / 法院官网）联网核对现行有效条文
- **外部依赖**：联网核对《民法典》等现行有效条文；无运行时依赖（SKILL.md 标注为纯提示词技能）
- **输入 → 输出**：文件 → 审查意见
- **接入方式**：桌面客户端
- **许可证**：MIT（SKILL.md frontmatter 标注）
- **功能结构**：核心：合同审查；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-29）
- **变更历史**：2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：SKILL.md 明示仅做合同风险提示，不是法律意见，也不能替代执业律师；法条一律不认记忆、无出处支撑的风险项不得标红；不同模型检索能力差异会影响覆盖度；重大合同请咨询执业律师

<details>
<summary>信息来源</summary>

本地技能包：C:\Users\苏萌\.workbuddy\skills\contract-check\SKILL.md；元数据：C:\Users\苏萌\.workbuddy\skills\contract-check\_skillhub_meta.json（来源 marketplace，version 1.2.2，skillId skill_2097781475932180480）；技能市场文档：https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market

</details>

### 25. 法律研究（legal-research-skill）

- **开发主体**：wiley（SKILL.md frontmatter 标注）
- **产品 / 平台**：WorkBuddy 技能市场
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：统一编排问题分析、用户确认卡、法条与案例检索、证据准入、P-F-C 论证、Markdown 起草及 HTML/PDF/DOCX 导出；各阶段设硬停止确认门禁
- **二级功能项**：法条检索、案例检索、文献检索
- **能力规模**：六阶段流程、4 份研究参考文档、5 份过程文件（据 SKILL.md）
- **适用场景 / 用户**：生成中国法法律研究报告或具有可追溯来源的法律检索成果；需分阶段确认问题分析、案例强度与检索范围
- **知识库 / 数据来源**：法律数据库 MCP（按能力探测结果选用，不设默认清单）；国家标准参考文档按需
- **外部依赖**：法律数据库 MCP；无候选源或覆盖不足时案例检索会阻断，需用户连接或指定 MCP
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：桌面客户端
- **功能结构**：核心：法律检索（次：法律推理/案例分析）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-29）
- **变更历史**：2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、案例检索、文献检索（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：报告需用户逐阶段确认，硬停止会中断流程；无可用法律数据库 MCP 或案例材料不可达时存在检索缺口；PDF 导出受字体与依赖能力检查限制；报告含声明段

<details>
<summary>信息来源</summary>

本地技能包：C:\Users\苏萌\.workbuddy\skills\legal-research-skill\SKILL.md；元数据：C:\Users\苏萌\.workbuddy\skills\legal-research-skill\_skillhub_meta.json（来源 marketplace，version 6.1.4，skillId skill_2103006760370868224）；技能市场文档：https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market

</details>

### 26. 用工文件劳动法合规审查（employment-contract-compliance-review）

- **产品 / 平台**：WorkBuddy 技能市场
- **领域 / 法域**：劳动法 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：六阶段流水线：对齐立场与范围、读取文件导出文本、分项审查、风险分级与结论分流、python-docx 批量改字、校验交付；交付修订后 docx 与修订说明
- **二级功能项**：合规体检、整改清单
- **能力规模**：六阶段流程；风险按极高/高/中高/中/低五级标注（据 SKILL.md）
- **适用场景 / 用户**：以用人单位（甲方）立场起草、审核、修改劳动合同、员工手册与专项管理制度；甄别外部法律审查意见并落地到文件
- **外部依赖**：python-docx（pip install python-docx）；无其他外部依赖，MCP、API、密钥均非必需
- **输入 → 输出**：文件 → 法律文书
- **接入方式**：桌面客户端
- **功能结构**：核心：合规审查；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-29）
- **变更历史**：2026-12-09 核心功能标签： → 合规审查（功能标注）；2026-12-09 二级功能项： → 合规体检、整改清单（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：立场为甲方，但合同文字合规不等于用工合规，操作与证据层面的风险须另列待办；多份文件引用条款号与效力顺序须一致；未给出的薪资、派驻等具体信息一律留占位，不得臆造

<details>
<summary>信息来源</summary>

本地技能包：C:\Users\苏萌\.workbuddy\skills\employment-contract-compliance-review\SKILL.md；元数据：C:\Users\苏萌\.workbuddy\skills\employment-contract-compliance-review\_skillhub_meta.json（来源 marketplace，version 1.0.0，skillId skill_2090718459792777216）；技能市场文档：https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market

</details>

### 27. 基于「AI工程造价+法律知识（ai-engineering-legal-knowledge）

- **开发主体**：yyymn2tnkn-cell（SKILL.md frontmatter 标注）
- **产品 / 平台**：WorkBuddy 技能市场
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：四步工作流（问题分类→知识库检索→交叉分析→方案输出）；合同风险筛查表、鉴定意见书结构模板等交付件；每条引用标注知识库文件名，同一结论至少两处交叉验证
- **二级功能项**：法律适用判断、风险评估
- **能力规模**：知识库 3149 个内容、1394 人订阅；四套分场景 Prompt 模板、四类对标示例（据 SKILL.md）
- **适用场景 / 用户**：工程造价司法鉴定、合同风险审查、变更索赔分析、结算纠纷诊断、工期索赔、证据链分析、鉴定意见草拟与质证准备
- **知识库 / 数据来源**：腾讯 IMA「AI工程造价+法律知识库」（1394 人订阅、3149 个内容）
- **外部依赖**：依赖 ima 知识库检索；知识库不可用时降级为通用法律知识并标注【待核】
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：桌面客户端
- **许可证**：MIT-0（SKILL.md frontmatter 标注）
- **功能结构**：核心：法律推理/案例分析（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-29）
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：知识库无命中时只做方向分析并标【待核】；结论需交叉验证；不适用场景与禁止行为见 SKILL.md 第七节

<details>
<summary>信息来源</summary>

本地技能包：C:\Users\苏萌\.workbuddy\skills\ai-engineering-legal-knowledge\SKILL.md；元数据：C:\Users\苏萌\.workbuddy\skills\ai-engineering-legal-knowledge\_skillhub_meta.json（来源 marketplace，version 2.0.0，skillId skill_2099751492878434304）；技能市场文档：https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market

</details>

### 28. 企业常法合规核心方法论（enterprise-compliance-counsel）

- **产品 / 平台**：WorkBuddy 技能市场
- **领域 / 法域**：合规 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：六大事项模板 + 单专家内部六阶段；三级风险清单与整改优先级；制度可落地性、专题咨询口径结论与执业安全红线机检
- **二级功能项**：合规体检、整改清单
- **能力规模**：六大事项模板、内部六阶段；入职画像必填 3 项、可选 8 项（据 SKILL.md）
- **适用场景 / 用户**：常年法律顾问律师与企业法务的中国大陆常法事项：法治体检、制度建设、专题咨询、非合同法律文书、法律培训与新法资讯、服务报告与续约
- **知识库 / 数据来源**：核心 SOP 与知识库；按阶段调用已绑定的能力技能
- **外部依赖**：按阶段调用绑定技能（OCR、要素抽取、尽调、报告与续约沟通等）；阶段 F 运行 check_compliance_guardrails.py 机检
- **输入 → 输出**：文本 → 其他
- **接入方式**：桌面客户端
- **功能结构**：核心：合规审查；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / —
- **登记来源**：人工调研（登记日期 2026-11-29）
- **变更历史**：2026-12-09 核心功能标签： → 合规审查（功能标注）；2026-12-09 二级功能项： → 合规体检、整改清单（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：仅限中国大陆中文常法；单份合同审查、诉讼仲裁、刑事、知识产权、数据与个人信息、劳动争议实体条款等须转交其他专家；绝对化措辞与对抗输入一律阻断；报告类首部须含免责声明

<details>
<summary>信息来源</summary>

本地技能包：C:\Users\苏萌\.workbuddy\skills\enterprise-compliance-counsel\SKILL.md；元数据：C:\Users\苏萌\.workbuddy\skills\enterprise-compliance-counsel\_skillhub_meta.json（来源 marketplace，version 1.0.0，skillId skill_2084462330700386304）；技能市场文档：https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market

</details>

### 29. [Contract Review Pro（专业合同审核 Skill）](https://github.com/CSlawyer1985/contract-review-pro)

- **开发主体**：CSlawyer1985
- **产品 / 平台**：contract-review-pro（Claude Skill）
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：7 步审核工作流 + 5 类通用门禁与 16 个专项门禁；三层方法论（宏观交易结构→中观合同形式→微观条款）；终稿三件套为批注版合同、法律意见书、法律分析，均为 docx；支持 Track Changes 原生修订
- **二级功能项**：逐条体检、风险分级、交易文件审阅
- **能力规模**：30 种合同类型、7 大业务领域、7 步工作流、5 类通用门禁 + 16 个专项门禁、15 个风险标签；V4.0 完全自包含
- **适用场景 / 用户**：中国大陆民商事合同审核，覆盖买卖、租赁、服务、金融、劳动、技术、建设工程等 30 种合同类型
- **知识库 / 数据来源**：自包含合同审核方法论与风险模板，不依赖外部规则文件或知识库路径
- **外部依赖**：V4.0 起不依赖外部规则文件、知识库路径或工具；批注版生成使用 docx skill / ooxml_lite 双引擎
- **输入 → 输出**：文件 → 法律文书
- **接入方式**：其他
- **许可证**：MIT（README 标注；GitHub API 未识别）
- **功能结构**：核心：合同审查；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：319 / 2026-08-14
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/CSlawyer1985/contract-review-pro>
- **变更历史**：2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级、交易文件审阅（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 标注 MIT，GitHub API 未识别许可证；审核意见须由执业律师复核，不构成法律意见；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/CSlawyer1985/contract-review-pro；项目 README：https://raw.githubusercontent.com/CSlawyer1985/contract-review-pro/main/README.md

</details>

### 30. [China Lawyer Analyst（中国法律分析 Skill）](https://github.com/CSlawyer1985/china-lawyer-analyst)

- **开发主体**：CSlawyer1985
- **产品 / 平台**：china-lawyer-analyst（Claude Skill，v4.2.0）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：基于成文法方法论与请求权基础分析法；三阶段自动化工作流程（初步分析→法律校验→反思修正）；三级智能路由；司法解释索引精准匹配条文
- **二级功能项**：法律适用判断、争点归纳
- **能力规模**：SQLite 数据库约 228KB；担保制度解释 71 条、合同编通则解释 69 条均 100% 覆盖；v4.2.0
- **适用场景 / 用户**：中国大陆民商事案件分析，案件类型识别、六段式要件清单生成、法律研究与法律校验
- **知识库 / 数据来源**：国家法律法规数据库、最高人民法院官网、裁判文书网、人民法院案例库等 11 个官方数据源（索引）
- **外部依赖**：本地 SQLite 数据库；未标注外部 MCP 或 API 依赖
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **许可证**：MIT（README 标注；GitHub API 未识别）
- **功能结构**：核心：法律推理/案例分析（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：215 / 2026-02-02
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/CSlawyer1985/china-lawyer-analyst>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、争点归纳（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 标注 MIT，GitHub API 未识别许可证；案例与条文须回查现行有效版本；不构成法律意见，未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/CSlawyer1985/china-lawyer-analyst；项目 README：https://raw.githubusercontent.com/CSlawyer1985/china-lawyer-analyst/main/README.md

</details>

### 31. [CN Law Hub（中国法条检索 Skill）](https://github.com/ZongziForu/cn-law-hub)

- **开发主体**：ZongziForu
- **产品 / 平台**：cn-law-hub（Agent Skill + 脚本）
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：直接检索全国人大、国务院、司法部、最高人民法院等 10 个官方来源；支持具体条文检索、跨法规正文搜索、现行有效筛选与官方原文下载；自然语言驱动，也可用 /cn-law-hub 显式调用
- **二级功能项**：法条检索、跨库聚合
- **能力规模**：覆盖 10 个官方法律数据源
- **适用场景 / 用户**：需查询、核验、下载或引用中国法律法规、规章、条约与具体法条的场景；支持 Claude Code、Codex、Kimi 等 Agent
- **知识库 / 数据来源**：国家法律法规数据库（flk.npc.gov.cn）、司法部行政法规库（xzfg.moj.gov.cn）等 10 个官方来源
- **外部依赖**：需联网访问官方数据源；脚本需安装（macOS / Debian / Ubuntu 一键安装）
- **输入 → 输出**：文本 → 检索结果
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：法律检索（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：110 / 2026-10-15
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/ZongziForu/cn-law-hub>
- **变更历史**：2026-12-07 GitHub star数：102 → 109；2026-12-08 GitHub star数：109 → 110；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、跨库聚合（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：官方站点结构变化可能影响可用性；检索结果须回查原文；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/ZongziForu/cn-law-hub；项目 README：https://raw.githubusercontent.com/ZongziForu/cn-law-hub/main/README.md

</details>

### 32. [优秀裁判文书 Skill](https://github.com/CSlawyer1985/excellent-judgment-doc-skill)

- **开发主体**：CSlawyer1985
- **产品 / 平台**：excellent-judgment-doc-skill（Claude Skill，v1.1.0）
- **领域 / 法域**：司法裁判 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：六项功能：裁判文书生成指引、文书质量评判、裁判思维体系学习、裁判方法论掌握、庭审实务操作、说理技巧提升
- **二级功能项**：模板套用、文书润色
- **能力规模**：v1.1.0；收录案例时间跨度 2018—2021 年
- **适用场景 / 用户**：裁判文书写作指引、文书质量评判、裁判思维与方法论学习；仅限学习方法论，不作案例检索或法律依据查询
- **知识库 / 数据来源**：基于最高人民法院权威文献整理的裁判思维与方法论体系
- **外部依赖**：未标注外部 MCP 或 API 依赖
- **输入 → 输出**：文本 → 文本答复
- **接入方式**：其他
- **许可证**：MIT（README 标注；GitHub API 未识别）
- **功能结构**：核心：文书/文件起草（次：诉讼辅助）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：43 / 2026-02-08
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/CSlawyer1985/excellent-judgment-doc-skill>
- **变更历史**：2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 模板套用、文书润色（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 明确警示：不得作为案例检索工具、法律依据查询工具或司法裁判参考；案例跨度 2018—2021 年，可能引用已失效法规或已被后续司法解释取代，使用时须独立核对现行有效条文；README 标注 MIT，GitHub API 未识别；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/CSlawyer1985/excellent-judgment-doc-skill；项目 README：https://raw.githubusercontent.com/CSlawyer1985/excellent-judgment-doc-skill/main/README.md

</details>

### 33. [Legal SkillHub（法律 Skill 聚合站）](https://github.com/CSlawyer1985/legal-skillhub)

- **开发主体**：CSlawyer1985
- **产品 / 平台**：legal-skillhub（目录站 + 部署入口）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：收录法律 Agent Skill 目录与说明书；每项详情页含一句话用途、工作逻辑、输入输出、适用与不适用场景、风险等级；学习中心提供七讲课程；支持 curl、git sparse-checkout、AI 代装三种安装方式
- **二级功能项**：调研登记
- **能力规模**：2303 个法律 Agent Skill、8 维标签体系、10 段详情页信息架构、七讲课程
- **适用场景 / 用户**：法律人检索、学习与部署法律 Agent Skill；按法域、领域、任务、角色、语言、授权、类型、自动化等级筛选
- **知识库 / 数据来源**：公开数据与获授权本地材料整理的 Skill 目录
- **外部依赖**：各 Skill 依赖不同，站点自身为静态目录与部署入口
- **输入 → 输出**：文本 → 检索结果
- **接入方式**：其他
- **许可证**：见各 Skill 单独许可（README 标注）
- **功能结构**：核心：数据集/调研工具；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：49 / 2026-09-23
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/CSlawyer1985/legal-skillhub>
- **变更历史**：2026-12-07 GitHub star数：42 → 47；2026-12-08 GitHub star数：47 → 49；2026-12-09 核心功能标签： → 数据集/调研工具（功能标注）；2026-12-09 二级功能项： → 调研登记（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：聚合站自身许可标注为“见各 Skill 单独许可”，各技能授权条件不一，商用前须逐项核对；仅作目录与学习用途，未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/CSlawyer1985/legal-skillhub；项目 README：https://raw.githubusercontent.com/CSlawyer1985/legal-skillhub/main/README.md

</details>

### 34. [中国民商事诉讼工具箱（cn-litigation-toolkit）](https://github.com/Youchu-lawhub/cn-litigation-toolkit)

- **开发主体**：Youchu-lawhub
- **产品 / 平台**：cn-litigation-toolkit（MCP 兼容 Agent 套件）
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：基于请求权基础方法与法庭报告技术，覆盖案件分析、文档解析、法律核验、主诉诉状、被诉答辩状、证据装册、质证意见、法律研究报告、诉讼可视化、财产线索调查；输出前设质控闸门；首次使用需跑冷启动访谈配置实践画像
- **二级功能项**：诉讼流程指引、证据整理装册、质证意见
- **能力规模**：23 项技能；主诉与被诉双视角；输出侧质控围栏
- **适用场景 / 用户**：执业律师与公司法务的民商事诉讼全流程，覆盖主诉与被诉双视角；适用于 Cursor、Claude Code、Gemini CLI、OpenCode 等 MCP 运行时
- **知识库 / 数据来源**：诉讼知识库（后端可选）；法律核验检索后端
- **外部依赖**：MCP 依赖为可选增强，平台无关、支持多供应商灾备；依赖支持 MCP 协议的 Agent 运行时
- **输入 → 输出**：文件 → 法律文书
- **接入方式**：其他
- **许可证**：CC BY-NC-ND 4.0（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：诉讼辅助（次：法律推理/案例分析、条文/引注核验）；边缘：OCR/文档解析、统计/可视化
- **边缘功能依赖**：OCR/文档解析：未确认；统计/可视化：未确认
- **解析质量抽验**：待抽验
- **Star / 最近更新**：35 / 2026-07-11
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/Youchu-lawhub/cn-litigation-toolkit>
- **变更历史**：2026-12-09 核心功能标签： → 诉讼辅助（功能标注）；2026-12-09 二级功能项： → 诉讼流程指引、证据整理装册、质证意见（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：未确认；统计/可视化：未确认（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：README 标注 CC BY-NC-ND 4.0，GitHub API 显示 NOASSERTION；跳过冷启动仍可用但无个性化推荐；法律核验依赖检索后端；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/cn-litigation-toolkit；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/cn-litigation-toolkit/main/README.md

</details>

### 35. [类案办案要件指南智能辅助系统（case-type-guide）](https://github.com/CSlawyer1985/case-type-guide)

- **开发主体**：CSlawyer1985
- **产品 / 平台**：case-type-guide（本地智能辅助工具）
- **领域 / 法域**：司法裁判 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：基于《上海法院类案办案要件指南》（全 8 册）开发；案件类型智能识别、六段式审判框架、双向视角分析、智能问答、要件清单生成；支持 PDF/Word/图片材料解析与语义相似度兜底匹配
- **二级功能项**：争点归纳、法律适用判断
- **能力规模**：SQLite 数据库约 2025 条记录；45 类案件覆盖
- **适用场景 / 用户**：律师、法官与法律从业者的案件办理全流程指引，覆盖民间借贷、买卖、股权转让、建设工程、劳动争议等 45 类案件
- **知识库 / 数据来源**：《上海法院类案办案要件指南》全 8 册及配套结构化知识图谱
- **外部依赖**：SQLite 本地数据库；安装需克隆仓库、安装依赖并初始化数据库（已含预生成库）
- **输入 → 输出**：混合 → 文本答复
- **接入方式**：其他
- **许可证**：MIT（README 标注；GitHub API 未识别）
- **功能结构**：核心：法律推理/案例分析（次：诉讼辅助）；边缘：OCR/文档解析
- **边缘功能依赖**：OCR/文档解析：未确认
- **解析质量抽验**：待抽验
- **Star / 最近更新**：21 / 2026-01-24
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/CSlawyer1985/case-type-guide>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 争点归纳、法律适用判断（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：未确认（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：以《上海法院类案办案要件指南》为据，地域适用范围须自行判断；法律法规实时更新机制的实际效果未核验；README 标注 MIT，GitHub API 未识别；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/CSlawyer1985/case-type-guide；项目 README：https://raw.githubusercontent.com/CSlawyer1985/case-type-guide/main/README.md

</details>

### 36. [爽律 Skill（律师专业工作流系统）](https://github.com/zj-ai-lab/shuanglv-legal-skills)

- **开发主体**：蔡诗爽律师发起 / zj-ai-lab
- **产品 / 平台**：shuanglv-legal-skills（Agent Skills 工作流系统，v0.51）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：按律师工作逻辑处理事实、证据、法律、策略与文书；按任务选择最小必要能力集合；以事实状态、来源定位和正式交付检查支撑复核与回查；支持显式调用“爽律skill / ShuangLaw”
- **二级功能项**：多技能路由、工作流编排
- **能力规模**：多模块工作流系统；v0.51 全模块操作手册
- **适用场景 / 用户**：中国律师实务的事实与证据分析、法律研究与推理、策略比较、文书工作、质量控制与对抗性审查
- **知识库 / 数据来源**：不自带法律数据库，法律研究与来源核验依赖宿主可用工具
- **外部依赖**：不自带法律数据库、OCR、Office、PDF 或项目管理系统，相关能力由宿主提供
- **输入 → 输出**：混合 → 法律文书
- **接入方式**：其他
- **许可证**：文本 CC BY-SA 4.0 / 代码 Apache-2.0（README；GitHub API 未识别）
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：13 / 2026-08-20
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/zj-ai-lab/shuanglv-legal-skills>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、工作流编排（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 明示敏感案件与材料应先脱敏、外发材料需授权；不代替律师专业判断，输出不当然构成正式法律意见；重要法律依据须核验当前有效性；文本 CC BY-SA 4.0 / 代码 Apache-2.0，GitHub API 未识别；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/zj-ai-lab/shuanglv-legal-skills；项目 README：https://raw.githubusercontent.com/zj-ai-lab/shuanglv-legal-skills/main/README.md

</details>

### 37. [Legal Agent Skills（合同审查与法律研究 Skill 包）](https://github.com/code-lawyer/Legal-Agent-Skills)

- **开发主体**：code-lawyer
- **产品 / 平台**：Legal-Agent-Skills（文件系统类 Agent Skill）
- **领域 / 法域**：非诉业务 / 其他
- **项目形态**：聚合型
- **核心功能**：三个边界互斥并互相路由的 Skill：contract-review、legal-research、document-fill；渐进式披露（SKILL.md 常驻底线，正文在 references/ 与 rules/ 中按需读取）；每条法律命题挂且仅挂一个来源标签；真实 Word 修订痕迹
- **二级功能项**：逐条体检、风险分级
- **能力规模**：3 个 Skill；三轴正交来源标签体系；法域中立可插拔规则包（中国法 / 美国法）
- **适用场景 / 用户**：文件系统类 AI Agent（Claude Code、Codex、Cursor、Cline、Copilot CLI、Gemini CLI 等）的合同审查、法律论证与类案检索、案卷文书填充
- **知识库 / 数据来源**：不写死具体 MCP 名称，运行时实际发探测调用；规则包按合同法律选择条款判定加载
- **外部依赖**：contract-review 的 MCP 法规核验为可选加速器；legal-research 将 MCP 作为硬前置，未接则暂停正式产出（除用户显式 opt-in 的水印降级草稿）
- **输入 → 输出**：文件 → 审查意见
- **接入方式**：其他
- **许可证**：MIT
- **功能结构**：核心：合同审查（次：法律检索）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：7 / 2026-08-22
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/code-lawyer/Legal-Agent-Skills>
- **变更历史**：2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：交付单元为整个 Skill 文件夹而非单个 SKILL.md；明确不做合同起草、企业核验、尽调合规、续约提醒与流程图；legal-research 依赖可靠法律库 MCP；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/code-lawyer/Legal-Agent-Skills；项目 README：https://raw.githubusercontent.com/code-lawyer/Legal-Agent-Skills/main/README.md

</details>

### 38. [China M&A Legal Skills（中国并购法律 Skill）](https://github.com/12754271-maker/merger-acquisition-skill)

- **开发主体**：12754271-maker
- **产品 / 平台**：merger-acquisition-skill（QClaw Skill）
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：并购法律工作总控路由与质量门调度，下接尽职调查、交易文件等模块；安装后需编辑 practice-profile.md 填写身份信息
- **二级功能项**：交易文件审阅、风险分级
- **能力规模**：以 skills/ma 下的总控与专项模块构成
- **适用场景 / 用户**：中国并购法律实务：尽职调查、方案设计、交易文件、交割与整合
- **知识库 / 数据来源**：references 中的模板与输出头模板
- **外部依赖**：复制到 QClaw skills 目录后使用；未标注外部 MCP 或 API 依赖
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流（次：合同审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：2 / 2026-07-14
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/12754271-maker/merger-acquisition-skill>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 交易文件审阅、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：需按实际身份修改 practice-profile.md；README 含免责声明；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/12754271-maker/merger-acquisition-skill；项目 README：https://raw.githubusercontent.com/12754271-maker/merger-acquisition-skill/main/README.md

</details>

### 39. [Legal AI Skills（法律 AI 技能集）](https://github.com/NEU-ZHA/legal-ai-skills)

- **开发主体**：NEU-ZHA（个人开发者）
- **产品 / 平台**：legal-ai-skills（遵循 SKILL.md 规范的 Agent Skill 技能集）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：三类技能：①北大法宝 MCP 与法律检索（成本感知总路由、法规/法条/案例检索、法条引用核验、可追溯链接、 grounded 答复、类案报告、合同初筛、案号识别等）；②法律写作与引注（事实核查、引注诊断补全与格式化、脚注写入、法学作业排版、TOA 点号对齐、证据目录生成、案例展示表）；③DOCX 辅助（保格式编辑、中文文档处理、内容抽取）。随附《法学引注手册（第二版，2025）》PDF 与 150 条规则索引
- **二级功能项**：法条检索、案例检索、类案匹配
- **能力规模**：README 列示约 30 个技能（北大法宝工作流 19 项 + 法律写作与引注 7 项 + DOCX 辅助 3 项）；含 150 条引注规则索引
- **适用场景 / 用户**：法学生与法律研究者；法律检索回源、法学引注核验与格式化、Word/DOCX 文书处理、法律写作事实核查；面向 Codex / Claude Code / WorkBuddy 等本地 Agent 运行时
- **知识库 / 数据来源**：随附《法学引注手册（第二版，2025）》PDF 及 150 条规则索引；北大法宝 MCP 检索结果（需用户提供 token）；用户提供的草稿、PDF、网页与数据库截图
- **外部依赖**：北大法宝 MCP（用户本地提供 token，默认安装全部 10 项服务；普通检索约 25 积分，语义/溯源/超链等约 125 积分）；部分 DOCX 技能依赖 Node.js 与 @usejunior/safe-docx，高级操作可能依赖 LibreOffice / pandoc / Poppler / docx-js
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：MIT（GitHub API 识别；随附《法学引注手册》保留自身版权，见 NOTICE.md）
- **功能结构**：核心：法律检索（次：条文/引注核验、合同审查、学术写作支持）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：72 / 2026-11-25
- **登记来源**：人工调研（登记日期 2026-11-29）
- **项目入口**：<https://github.com/NEU-ZHA/legal-ai-skills>
- **变更历史**：2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、案例检索、类案匹配（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：北大法宝相关工作流为社区/个人依据公开资料与个人经验整理，非北大法宝官方产品说明，服务名称、开关状态与积分价格以用户当时 MCP 控制台为准；引注缺项一律用 [待补: ...] 占位，不猜测硬补；技能为辅助工具，不构成法律意见，不替代律师/教师/权威数据库复核；公开版不得包含真实 token 与个人信息、案件/证据材料；随附《法学引注手册》保留自身版权（见 NOTICE.md）；GitHub API 识别仓库许可证为 MIT，手册版权独立；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/NEU-ZHA/legal-ai-skills；项目 README：https://raw.githubusercontent.com/NEU-ZHA/legal-ai-skills/main/README.md

</details>

### 40. [Legal Scholarship Skills（法律学术写作 Skills）](https://github.com/kennethkhoocy/legal-scholarship-skills)

- **开发主体**：kennethkhoocy（个人开发者）
- **产品 / 平台**：legal-scholarship-skills（Claude Code / Codex Skill）
- **领域 / 法域**：其他 / 其他
- **项目形态**：单一功能
- **核心功能**：旗舰 cite-placement 仅从用户预筛选并设置好格式的文献表放置引注，经 OpenAlex / CrossRef 核验（可选 Google Scholar 交叉核验），不生成来源；改写时判例与立法引注逐字保留；另含 writing-article-plans、word-docx（批注/修订/回复审稿）、latex-to-word、pdf（脚注感知抽取）、download-gated-pdfs、markdown-to-pdf
- **二级功能项**：引注管理、论文写作
- **能力规模**：7 个自包含 Skill（无跨 Skill 依赖）；另有 lit-review-orchestrator、applied-micro-skills 两个配套仓库与 Windows 独立引注重排工具
- **适用场景 / 用户**：法学学术写作：已筛选参考文献的引注放置与规范化、法学期刊论文规划、Word/LaTeX 稿件往返、PDF 交付；面向英美法学术出版（美国 law review / 英国期刊 / McGill 风格）
- **知识库 / 数据来源**：用户预筛选文献表；OpenAlex、CrossRef 书目核验（可选 Google Scholar）
- **外部依赖**：需联网访问 OpenAlex / CrossRef；LaTeX（pdflatex/xelatex、bibtex/biber）、pandoc、LibreOffice、Chrome、可选本地 GPU OCR 模型；Google Scholar 交叉核验需 API key
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：MIT
- **功能结构**：核心：学术写作支持（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：4 / 2026-09-04
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/kennethkhoocy/legal-scholarship-skills>
- **变更历史**：2026-12-09 核心功能标签： → 学术写作支持（功能标注）；2026-12-09 二级功能项： → 引注管理、论文写作（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：面向英美法引注体系（Bluebook 21、OSCOLA 4、Chicago notes 17、APA 7、McGill 9），README 未声明支持中国法或中文引注规范；机器生成正文须按期刊 AI 披露政策处理；引注验证为可选步骤，未确认条目会标记；独立 exe 未签名触发 SmartScreen 警告；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/kennethkhoocy/legal-scholarship-skills；项目 README：https://raw.githubusercontent.com/kennethkhoocy/legal-scholarship-skills/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 41. [Chinese Legal Codex Skills（中国法律 Codex Skills）](https://github.com/yiw62455-bit/cn-legal-codex-claude-skills)

- **开发主体**：yiw62455-bit（个人开发者）
- **产品 / 平台**：cn-legal-codex-claude-skills（Codex Skill）
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：两个 Skill 配套使用：cn-legal-doc-drafting-review 负责事实、请求、证据、程序、结构与风险的上层文书工作流（不替代法律检索）；cn-legal-citation-check 为引用闸门，凡输出具体法条条号、司法解释条文、案例编号均须当次核验、不凭记忆写
- **二级功能项**：模板套用
- **能力规模**：2 个 Skill；另提供 .skill 分发包
- **适用场景 / 用户**：中国律师实务：起诉状/答辩状/上诉状/执行申请等文书中的法条核验与文书起草审查；法律意见书、律师函条号核对；高风险修法领域的版本与效力状态检查
- **知识库 / 数据来源**：未标注内置法规库；法条核验须经实时检索渠道
- **外部依赖**：README 未标注具体外部 MCP 或 API；两个 Skill 建议同时安装，核验依赖可用的检索渠道
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：MIT
- **功能结构**：核心：文书/文件起草（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：0 / 2026-06-11
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/yiw62455-bit/cn-legal-codex-claude-skills>
- **变更历史**：2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 模板套用（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 明示不构成法律意见、不替代律师基于完整事实与程序的专业判断；法律法规与裁判规则变化，条号/版本/施行日期/效力状态须实时核验；不得向不可信环境输入客户隐私与案卷材料；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/yiw62455-bit/cn-legal-codex-claude-skills；项目 README：https://raw.githubusercontent.com/yiw62455-bit/cn-legal-codex-claude-skills/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 42. [CRE Agent Skills（商业地产 AI Agent Skills）](https://github.com/ahacker-1/cre-agent-skills)

- **开发主体**：ahacker-1（个人开发者）
- **产品 / 平台**：cre-agent-skills（独立 Prompt 文件，v1.6.0）
- **领域 / 法域**：非诉业务 / 其他
- **项目形态**：聚合型
- **核心功能**：90 个独立 .md Skill、35 个知识库、14 个 Claude Code 插件，无编排器依赖；覆盖多户型、工业、经纪、资产管理、办公、资本市场、零售、贷方信用、开发建设九类包；法律与交割为其中一个工作流方向，非专门法律 Skill 集
- **二级功能项**：多技能路由
- **能力规模**：90 个 Skill、35 个知识库、14 个插件（README 标注 v1.6.0）
- **适用场景 / 用户**：商业地产（CRE）业务场景，含法律与交割工作流；面向承销、尽调、融资、经纪、资产管理等从业者；为美国市场导向（U.S.-focused）
- **知识库 / 数据来源**：35 个内置知识库，标注每项基准均有引用来源
- **外部依赖**：无 API key、无安装、无依赖；每个 .md 文件独立可用；需 Claude Code / ChatGPT / Cursor 等宿主环境
- **输入 → 输出**：混合 → 其他
- **接入方式**：其他
- **许可证**：Apache-2.0
- **功能结构**：核心：综合技能库/工作流（次：合同审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：149 / 2026-09-02
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/ahacker-1/cre-agent-skills>
- **变更历史**：2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：美国商业地产导向，法律仅为工作流之一，非中国法工具；README 明示仅教育与信息用途，不构成财务、法律、投资、税务建议，不替代持牌律师、CPA、经纪人与财务顾问；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/ahacker-1/cre-agent-skills；项目 README：https://raw.githubusercontent.com/ahacker-1/cre-agent-skills/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 43. [AI Legal Assistant（AI 法律助手 Skill）](https://github.com/zubair-trabzada/ai-legal-claude)

- **开发主体**：zubair-trabzada（个人开发者）
- **产品 / 平台**：ai-legal-claude（Claude Code Skill 包）
- **领域 / 法域**：其他 / 其他
- **项目形态**：聚合型
- **核心功能**：14 个 Skill 与 5 个并行 Agent：合同审查、风险分析、NDA 生成、合规审计、谈判策略与 PDF 报告生成；提供一键安装脚本与卸载脚本
- **二级功能项**：逐条体检、风险分级、合规体检
- **能力规模**：14 个 Skill、5 个并行 Agent、PDF 生成脚本
- **适用场景 / 用户**：合同审查与法律文书生成：风险标记、NDA 生成、合规审计、谈判策略、客户就绪 PDF 报告；README 未明示适用法域
- **知识库 / 数据来源**：README 未标注具体法规库或知识库；含示例合同与模板目录
- **外部依赖**：通过 install.sh 一键安装；README 未披露外部 MCP 或 API 依赖
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **功能结构**：核心：合同审查（次：合规审查、文书/文件起草、法律推理/案例分析）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：未确认
- **解析质量抽验**：无需
- **Star / 最近更新**：1873 / 2026-03-27
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/zubair-trabzada/ai-legal-claude>
- **变更历史**：2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级、合规体检（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：未确认（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：README 明示仅教育与信息用途，不构成法律意见、不替代持牌律师，签署前须律师复核；适用法域未明示；仓库含商业课程推广内容；GitHub API 未识别许可证（license 字段为 null）；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/zubair-trabzada/ai-legal-claude；项目 README：https://raw.githubusercontent.com/zubair-trabzada/ai-legal-claude/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 44. [新诉讼可视化（New Litigation Visualization）](https://github.com/MiaoQichuan/new-litigation-visualization)

- **开发主体**：缪奇川（律师，MiaoQichuan）
- **产品 / 平台**：new-litigation-visualization（Claude Code / DeepSeek Harness Skill 集，v3.1.0）
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：八个模块：V1 诉讼可视化重画、V2 时间轴大师、V3 法律关系图大师、V4 大事记表大师、V5 庭审对抗图大师、V6 法律图表大师、V7 法律课件大师、V8 案件看板大师；照录原文、每项可追溯、几何由确定性脚本计算、全程不联网；各模块可单独安装
- **二级功能项**：时间轴、法律关系图、庭审对抗图、案件看板
- **能力规模**：8 个模块（V1–V8），v3.1.0；共享几何内核置于 V1，其余模块引用
- **适用场景 / 用户**：诉讼律师的诉讼可视化：把判决书、起诉状、合同、转账记录、聊天记录等案件材料做成可直接入卷的图、表与看板
- **知识库 / 数据来源**：案件材料本身；V1 内置几何、字体、换行、导出共享内核（单模块分发时随包附 SHA-256 记录）
- **外部依赖**：Python 3.9+；导出 PPTX / 光栅化等可选依赖 Pillow、LibreOffice；明确不联网；支持 Claude Code 与 DeepSeek Harness 插件
- **输入 → 输出**：文件 → 其他
- **接入方式**：其他
- **许可证**：AGPL-3.0（v3.0.0 起；v2.5.0 及以前为 MIT）
- **功能结构**：核心：诉讼可视化；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：182 / 2026-11-10
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/MiaoQichuan/new-litigation-visualization>
- **变更历史**：2026-12-09 核心功能标签： → 诉讼可视化（功能标注）；2026-12-09 二级功能项： → 时间轴、法律关系图、庭审对抗图、案件看板（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：只呈现材料中已写明的事实、各方说法不一则并列、不替用户择一、不下结论；AGPL-3.0 要求分发修改版或经网络提供服务时公开源码；结构校验通过不等于逐页版式已目检；案件看板页面结构参照 Anthropic Legal Artifacts；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/MiaoQichuan/new-litigation-visualization；项目 README：https://raw.githubusercontent.com/MiaoQichuan/new-litigation-visualization/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 45. [APP 个人信息保护合规审查 Skill](https://github.com/Youchu-lawhub/app-compliance-review)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：app-compliance-review（Skill 包）
- **领域 / 法域**：合规 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：两阶段审查：先由文本取证与技术取证查明合规事实，再核验声明与事实一致性；11 大模块 53 检查项；APK 静态分析解包提取权限、识别第三方 SDK、提取内嵌隐私政策并与文本声明交叉比对；合规报告与整改清单模板闭环
- **二级功能项**：合规体检、监管事实核验、整改清单
- **能力规模**：11 大合规模块、53 检查项、72 个法规锚点、24 部法规依据（法律 4、部门规章 8、国家标准 6、团体标准 2 类、其他 4）
- **适用场景 / 用户**：公司法务、数据合规律师与合规顾问对中国移动应用开展个人信息保护合规评审，直接面向业务部门交付合规报告与整改清单
- **知识库 / 数据来源**：references 中 24 部法规依据库与 72 个条文锚定表；每项运行经 MCP 后端实时核验现行有效性
- **外部依赖**：法规核验 MCP 后端可插拔，首选华宇元典（需 API Key），备选其他已连接法律检索 MCP；APK 分析可选 androguard；scripts 仅用标准库
- **输入 → 输出**：混合 → 审查意见
- **接入方式**：其他
- **许可证**：CC BY-NC-ND 4.0 + 附加条款（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：合规审查；边缘：OCR/文档解析
- **边缘功能依赖**：OCR/文档解析：本地引擎
- **解析质量抽验**：待抽验
- **Star / 最近更新**：5 / 2026-07-06
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/app-compliance-review>
- **变更历史**：2026-12-09 核心功能标签： → 合规审查（功能标注）；2026-12-09 二级功能项： → 合规体检、监管事实核验、整改清单（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：技术取证仅反映声明了什么、内嵌了什么、疑似接入了什么，不等同运行时实际调用；法规有效性依赖外部 MCP 实时核验；CC BY-NC-ND 4.0 + 附加条款（禁 AI 训练、禁上架收费平台、企业与行政机关使用视为商用），GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/app-compliance-review；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/app-compliance-review/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 46. [涉外商事仲裁陪跑式专家（commercial-arbitration-suite）](https://github.com/Youchu-lawhub/commercial-arbitration-suite)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：commercial-arbitration-suite（15 子技能套件）
- **领域 / 法域**：涉外法律 / 其他
- **项目形态**：聚合型
- **核心功能**：15 个子技能覆盖条款诊断、案件构建、仲裁程序与跨境执行；配套 Word 渲染、中文审阅说明与交付前质量闸门；运行时数据缓存机构规则全文与来源凭证，缓存不随技能包分发
- **二级功能项**：诉讼流程指引、证据整理装册
- **能力规模**：15 个子技能；含 suite.yaml、agents、skills、references、scripts 目录
- **适用场景 / 用户**：出海企业法务与涉外律师的仲裁文书起草与程序陪伴；覆盖仲裁条款诊断、案件构建、仲裁程序与跨境执行（HKIAC / ICC / SIAC 等机构）
- **知识库 / 数据来源**：data/official 机构规则全文与 data/_provenance 来源凭证，运行时抓取后跨案件只读复用
- **外部依赖**：Python 3.9+、PyYAML；可选 xmllint（OOXML 校验）、python-docx；规则全文抓取需联网，只读安装需设置 RULESUITE_DATA_DIR 指向可写目录
- **输入 → 输出**：混合 → 法律文书
- **接入方式**：其他
- **许可证**：CC BY-NC 4.0 + 补充授权（非 OSI 开源；README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：诉讼辅助（次：合同审查）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：0 / 2026-11-29
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/commercial-arbitration-suite>
- **变更历史**：2026-12-09 核心功能标签： → 诉讼辅助（功能标注）；2026-12-09 二级功能项： → 诉讼流程指引、证据整理装册（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：提供法律信息、流程与工具，不构成具体案件执业法律意见，不建立律师—委托人关系；机构规则与法源结论须回官方一手文本按案件适用版本逐条核验；单有文件与哈希不等于官方真实性已确认；CC BY-NC 4.0 + 补充授权（非 OSI 开源，对外商业化另需书面许可），GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/commercial-arbitration-suite；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/commercial-arbitration-suite/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 47. [行政法鉴定式案例研习 Skill（gutachten-admin-case）](https://github.com/Youchu-lawhub/gutachten-admin-case)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：gutachten-admin-case（Skill 包，v1.0.0）
- **领域 / 法域**：行政 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：内置行政行为合法性审查引擎与比例原则、裁量审查等工具包；含方法论、工作流、格式模板与样板报告目录
- **二级功能项**：法律适用判断、争点归纳
- **能力规模**：单一 Skill 包；含 methodology、workflow、suit-types、format、examples 目录
- **适用场景 / 用户**：提交行政诉讼案例后按鉴定式方法输出学术品位案例分析报告；亦可用于律师、法务与行政机关实务场景
- **知识库 / 数据来源**：内置方法论与格式模板；README 未标注外部法规库
- **外部依赖**：README 未标注外部 MCP 或 API 依赖
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：CC BY-NC-ND 4.0 + 附加条款（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：法律推理/案例分析；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：7 / 2026-07-03
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/gutachten-admin-case>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、争点归纳（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不构成法律意见，仅教学与分析框架，输出用于真实法律事务前须执业人士独立核实；CC BY-NC-ND 4.0 + 附加条款（禁 AI 训练、禁上架收费平台、企业与行政机关使用视为商用），GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/gutachten-admin-case；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/gutachten-admin-case/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 48. [民法典请求权基础鉴定式案例研习 Skill（gutachten-civil-case）](https://github.com/Youchu-lawhub/gutachten-civil-case)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：gutachten-civil-case（Skill 包，v3.1.0）
- **领域 / 法域**：民商事 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：内置大纲引擎（outline-engine）独立完成法律分析；设空白能力槽供配置第三方 MCP 与本地知识库；参考吴香香《请求权基础》《民事案由请求权基础》与 Wank《法律解释》等方法论著作
- **二级功能项**：法律适用判断、争点归纳
- **能力规模**：v3.1.0 技能包；含 workflow 目录与请求权基础检视框架
- **适用场景 / 用户**：依德国鉴定式案例分析方法结合中国民法典请求权基础检视框架，对民事案例作鉴定式研习
- **知识库 / 数据来源**：内置方法论框架，不依赖外部知识库即可运行；学术参考著作需用户自行研读
- **外部依赖**：预留空白能力槽由用户自行配置第三方 MCP 与本地知识库
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：Apache-2.0 + 附加条款（LICENSE；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：法律推理/案例分析；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：91 / 2026-08-01
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/gutachten-civil-case>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、争点归纳（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：作为学习与实务辅助工具，用户自负学术诚信；参考著作知识产权归各自作者及出版社；Apache-2.0 + 附加条款（署名、非背书），GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/gutachten-civil-case；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/gutachten-civil-case/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 49. [鉴定式刑法案例研习超级工作流（gutachten-criminal-case）](https://github.com/Youchu-lawhub/gutachten-criminal-case)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：gutachten-criminal-case（Skill 包）
- **领域 / 法域**：刑事 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：覆盖案情解析→罪名发现→预选确认→大纲确认→并行写作→三维核验→Word 输出全流程；内置罪名大纲生成引擎，独立完成法律分析无需外部知识库；学派中立，提供学派开关，未选择时默认行为无价值二元论（立场 A）
- **二级功能项**：法律适用判断、争点归纳
- **能力规模**：单一 Skill 包；含 methodology、workflow、format、examples 目录
- **适用场景 / 用户**：提交刑事案例后按三阶层犯罪论与鉴定式方法输出学术品位案例分析报告
- **知识库 / 数据来源**：内置罪名检视引擎；README 未标注外部法规库
- **外部依赖**：MCP 能力槽解耦，由用户按需配置
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：Apache-2.0 + 附加条款（LICENSE；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：法律推理/案例分析；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：20 / 2026-06-15
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/gutachten-criminal-case>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、争点归纳（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：仅教学与实务辅助，输出须执业人士核验；学派中立不背书特定学说，默认立场为软件兜底而非规范推荐；Apache-2.0 + 附加条款（署名、非背书、学术诚信、学派中立），GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/gutachten-criminal-case；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/gutachten-criminal-case/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 50. [鉴定式劳动法案例分析工作流（gutachten-labor-case）](https://github.com/Youchu-lawhub/gutachten-labor-case)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：gutachten-labor-case（Skill 包，v1.0.0）
- **领域 / 法域**：劳动法 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：含请求权类型（claim-types）、方法论、工作流、格式与样例目录；按鉴定式案例分析法组织劳动法律争议的请求权检视
- **二级功能项**：法律适用判断
- **能力规模**：单一 Skill 包；含 claim-types、methodology、workflow、format、references、examples 目录
- **适用场景 / 用户**：按鉴定式方法对中国劳动法案例作学术品位分析，面向法学生、律师、法务与仲裁实务
- **知识库 / 数据来源**：内置方法论与格式模板；README 未标注外部法规库
- **外部依赖**：README 未标注外部 MCP 或 API 依赖
- **输入 → 输出**：文本 → 法律文书
- **接入方式**：其他
- **许可证**：CC BY-NC-ND 4.0 + 附加条款（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：法律推理/案例分析；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：3 / 2026-10-11
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/gutachten-labor-case>
- **变更历史**：2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不构成法律意见，仅教学与分析框架，输出用于真实法律事务前须执业人士独立核实；CC BY-NC-ND 4.0 + 附加条款（禁 AI 训练、禁上架收费平台、企业与行政机关使用视为商用），GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/gutachten-labor-case；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/gutachten-labor-case/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 51. [中国法律评注论文工作坊（law-commentary-workshop）](https://github.com/Youchu-lawhub/law-commentary-workshop)

- **开发主体**：游初（Youchu-lawhub）
- **产品 / 平台**：law-commentary-workshop（Skill 包）
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：把法条评注拆为可执行、可核验、可交付工序：注/评双层方法、检索与证据账本、境外法核验、版式与 Word 交付、质量门禁；提供通道注册表、能力槽探测、版式预设、DOCX 导出、审计、打包与复验脚本；正式放行须 44 项人工签署
- **二级功能项**：论文写作、引注管理
- **能力规模**：单一 Skill 包；含 references、assets/format-profiles、assets/templates、scripts、agents 目录
- **适用场景 / 用户**：法学条文评注写作：完整条文评注、争点型评注、规范群评注，以及服务于评注的外语材料检索、翻译与核验
- **知识库 / 数据来源**：本地知识库默认只读（不修改 Zotero 库、不回写 Obsidian）；境外法与学术通道登记表
- **外部依赖**：法律检索、学术检索与本地知识库由用户自行配置 MCP/API/本地目录；Python 3.9+，DOCX 优先 pandoc、回退 python-docx，逐页目检需 LibreOffice/Word；foreign_sources.py check 须显式 --allow-network
- **输入 → 输出**：混合 → 法律文书
- **接入方式**：其他
- **许可证**：Apache-2.0（README；GitHub API 显示 NOASSERTION）
- **功能结构**：核心：学术写作支持（次：条文/引注核验）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：0 / 2026-12-01
- **登记来源**：人工调研（登记日期 2026-12-02）
- **项目入口**：<https://github.com/Youchu-lawhub/law-commentary-workshop>
- **变更历史**：2026-12-09 核心功能标签： → 学术写作支持（功能标注）；2026-12-09 二级功能项： → 论文写作、引注管理（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：不提供法律意见，结论须具资格者核验；通道表中 UNVERIFIED 条目未实测，MCP 端点须客户端握手；交付哈希只证明打包后未变，不证明学术创新或文献真实；含商业使用需另授权的第三方端点指针；GitHub API 显示 NOASSERTION；未实际试用

<details>
<summary>信息来源</summary>

GitHub API：https://api.github.com/repos/Youchu-lawhub/law-commentary-workshop；项目 README：https://raw.githubusercontent.com/Youchu-lawhub/law-commentary-workshop/main/README.md；推荐来源：https://legalaiskill.com/推荐

</details>

### 52. [legal-ai-skills（rohasnagpal/legal-ai-skills）](https://github.com/rohasnagpal/legal-ai-skills)

- **开发主体**：rohasnagpal
- **产品 / 平台**：rohasnagpal/legal-ai-skills
- **领域 / 法域**：其他 / 其他
- **项目形态**：聚合型
- **核心功能**：Set Up an AI-Powered Full-Service Law Firm in 90 Seconds
- **二级功能项**：多技能路由
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：226 / 2026-12-07
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/rohasnagpal/legal-ai-skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 GitHub star数：225 → 226；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 53. [commercial-legal-pl（apiotrowski-afk/commercial-legal-pl）](https://github.com/apiotrowski-afk/commercial-legal-pl)

- **开发主体**：apiotrowski-afk
- **产品 / 平台**：apiotrowski-afk/commercial-legal-pl
- **领域 / 法域**：非诉业务 / 其他
- **项目形态**：单一功能
- **核心功能**：Polish Commercial Legal — Claude skill do redakcji i analizy umów według prawa polskiego. B2B IT, ugody, prawo cywilne. Apache 2.0.
- **二级功能项**：逐条体检、风险分级
- **接入方式**：GitHub 仓库
- **许可证**：Apache-2.0
- **功能结构**：核心：合同审查；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：202 / 2026-12-06
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/apiotrowski-afk/commercial-legal-pl>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 54. [law-paper-writing（deborahbennet636-rgb/law-paper-writing）](https://github.com/deborahbennet636-rgb/law-paper-writing)

- **开发主体**：deborahbennet636-rgb
- **产品 / 平台**：deborahbennet636-rgb/law-paper-writing
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中文法学论文写作 Claude Code Skill：35 本法学 C 刊蒸馏，框架骨架、学说综述、法条案例引注、防 AI 腔与知网 AIGC 低风险写法、选刊
- **二级功能项**：论文写作、引注管理
- **接入方式**：GitHub 仓库
- **许可证**：Other
- **功能结构**：核心：学术写作支持（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：51 / 2026-12-05
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/deborahbennet636-rgb/law-paper-writing>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 GitHub star数：49 → 51；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 学术写作支持（功能标注）；2026-12-09 二级功能项： → 论文写作、引注管理（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 55. [refine-legal-chinese（katejianglaw/refine-legal-chinese）](https://github.com/katejianglaw/refine-legal-chinese)

- **开发主体**：katejianglaw
- **产品 / 平台**：katejianglaw/refine-legal-chinese
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：法言法语 · A Claude Skill for legal Chinese writing. 在不改变事实、立场与法律效果的前提下，把口语或 AI 生成的中文改写、润色、审校为准确规范的法律中文。Refines colloquial or AI-generated text into precise legal Chinese, flagging misused terms and meaning drift. PRC law, language layer only, not legal advice.
- **二级功能项**：文书润色
- **接入方式**：GitHub 仓库
- **许可证**：Other
- **功能结构**：核心：文书/文件起草；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：30 / 2026-08-17
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/katejianglaw/refine-legal-chinese>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 文书润色（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 56. [chinese-legal-agent（sysoebuilder/chinese-legal-agent）](https://github.com/sysoebuilder/chinese-legal-agent)

- **开发主体**：sysoebuilder
- **产品 / 平台**：sysoebuilder/chinese-legal-agent
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中国法律智能体：基于 703,271 条法律知识记录的法规检索与案件分析智能体。
- **二级功能项**：法条检索、类案匹配
- **接入方式**：GitHub 仓库
- **功能结构**：核心：法律检索（次：法律推理/案例分析）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：7 / 2026-10-19
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/sysoebuilder/chinese-legal-agent>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、类案匹配（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 57. [Chinese-English-Legal-Translation-Skill（StefanCHEN2026/Chinese-English-Legal-Translation-Skill）](https://github.com/StefanCHEN2026/Chinese-English-Legal-Translation-Skill)

- **开发主体**：StefanCHEN2026
- **产品 / 平台**：StefanCHEN2026/Chinese-English-Legal-Translation-Skill
- **领域 / 法域**：涉外法律 / 待确认
- **项目形态**：单一功能
- **核心功能**：Chinese English Legal Translation Skill based on Hong-Kong DoJ Dictionary（基于香港地区律政司中英法律对照词表的翻译skill）
- **二级功能项**：术语对照、译文审校
- **接入方式**：GitHub 仓库
- **许可证**：Other
- **功能结构**：核心：法律翻译；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：6 / 2026-10-24
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/StefanCHEN2026/Chinese-English-Legal-Translation-Skill>
- **变更历史**：2026-12-07 法律领域：待分类 → 涉外法律（LLM判类）；2026-12-09 核心功能标签： → 法律翻译（功能标注）；2026-12-09 二级功能项： → 术语对照、译文审校（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 58. [DeepLaw（Eysn0130/DeepLaw）](https://github.com/Eysn0130/DeepLaw)

- **开发主体**：Eysn0130
- **产品 / 平台**：Eysn0130/DeepLaw
- **领域 / 法域**：其他 / 待确认
- **项目形态**：单一功能
- **核心功能**：DeepLaw 2.0：本地优先单用户 Agent Knowledge OS，融合自主长期记忆、Markdown-native 知识、可信 Ledger、有界上下文与可验证法律证据。
- **二级功能项**：知识库构建、检索服务
- **接入方式**：GitHub 仓库
- **许可证**：Apache-2.0
- **功能结构**：核心：法规库/知识库；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：6 / 2026-10-05
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/Eysn0130/DeepLaw>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-09 核心功能标签： → 法规库/知识库（功能标注）；2026-12-09 二级功能项： → 知识库构建、检索服务（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 59. [legal-ai（leo123-tto/legal-ai）](https://github.com/leo123-tto/legal-ai)

- **开发主体**：leo123-tto
- **产品 / 平台**：leo123-tto/legal-ai
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向中国法律人的开源 AI 工作流、本地法律知识库与 Agent 技能包（含 legal-kb + 元典检索 + OCR 入库）\| Open-source Chinese Legal AI Workflows, Local Legal Knowledge Base & Agent Skills
- **二级功能项**：知识库构建、检索服务
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法规库/知识库（次：法律检索）；边缘：OCR/文档解析
- **边缘功能依赖**：OCR/文档解析：未确认
- **解析质量抽验**：待抽验
- **Star / 最近更新**：5 / 2026-12-07
- **登记来源**：GitHub 自动采集（首次采集 2026-12-08）
- **项目入口**：<https://github.com/leo123-tto/legal-ai>
- **变更历史**：2026-12-08 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法规库/知识库（功能标注）；2026-12-09 二级功能项： → 知识库构建、检索服务（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：未确认（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 60. [company-law-compendium-2026（goof00/company-law-compendium-2026）](https://github.com/goof00/company-law-compendium-2026)

- **开发主体**：goof00
- **产品 / 平台**：goof00/company-law-compendium-2026
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：公司法律法规及司法解释汇编（2026年版）· Agent Skill — 37件公司法/证券/破产法规全文，离线按需加载，附效力卡与官方来源
- **二级功能项**：法规全文库、结构化索引
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法规库/知识库（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：3 / 2026-09-01
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/goof00/company-law-compendium-2026>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法规库/知识库（功能标注）；2026-12-09 二级功能项： → 法规全文库、结构化索引（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 61. [China-legal-review-（ddddd1111w/China-legal-review-）](https://github.com/ddddd1111w/China-legal-review-)

- **开发主体**：ddddd1111w
- **产品 / 平台**：ddddd1111w/China-legal-review-
- **领域 / 法域**：合规 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：面向 LLM Agent 的中国法律法规检索与合法性审查技能（DSH Skill）  本技能适配 DeepSeek、智谱 GLM 等大模型 Agent。内置现行有效法规1500余部、约750 万字，涵盖宪法、法律、行政法规、监察法规、司法解释，未收录地方性法规、部门规章、地方政府规章及规范性文件；地方细则未入库将标注未覆盖。运行逻辑：优先检索本地文库法条原文，引用载明法名、条号、施行日期，不杜撰法条，避免条号错引、旧法误用。可对规范性文件、行政行为、执法决定、处罚、许可、行政强制案件、合同、制度文稿开展合法性审查，研判效力位阶、新旧法、特别法冲突及溯及力，输出审查意见。技术特点：纯 Python 标准库实现，零第三方依赖，支持法规增删替换、增量建索引；技能自包含、路径自适应，复制即用
- **二级功能项**：法条检索
- **接入方式**：GitHub 仓库
- **许可证**：Other
- **功能结构**：核心：法律检索（次：合规审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：3 / 2026-11-23
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/ddddd1111w/China-legal-review->
- **变更历史**：2026-12-07 法律领域：待分类 → 合规（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 62. [transaction-legal-skills-（Hellyai/transaction-legal-skills-）](https://github.com/Hellyai/transaction-legal-skills-)

- **开发主体**：Hellyai
- **产品 / 平台**：Hellyai/transaction-legal-skills-
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：分享交易文件可以用上的法律skill，无门槛成为资深交易律师
- **二级功能项**：逐条体检、条款起草
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流（次：合同审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：3 / 2026-12-09
- **登记来源**：GitHub 自动采集（首次采集 2026-12-09）
- **项目入口**：<https://github.com/Hellyai/transaction-legal-skills->
- **变更历史**：2026-12-09 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-09 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 逐条体检、条款起草（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 63. [chinese-civil-litigation-skill（christyxk-ship-it/chinese-civil-litigation-skill）](https://github.com/christyxk-ship-it/chinese-civil-litigation-skill)

- **开发主体**：christyxk-ship-it
- **产品 / 平台**：christyxk-ship-it/chinese-civil-litigation-skill
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：给中国诉讼律师用的 AI Agent 民事诉讼技能包：收案到上诉十六编（Claude Code / Codex/Kimi /WorkBuddy）
- **二级功能项**：诉讼流程指引
- **接入方式**：GitHub 仓库
- **许可证**：Apache-2.0
- **功能结构**：核心：诉讼辅助（次：文书/文件起草）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：2 / 2026-12-01
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/christyxk-ship-it/chinese-civil-litigation-skill>
- **变更历史**：2026-12-07 法律领域：待分类 → 诉讼仲裁（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 诉讼辅助（功能标注）；2026-12-09 二级功能项： → 诉讼流程指引（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 64. [chinese-law-skills（lttxzmj/chinese-law-skills）](https://github.com/lttxzmj/chinese-law-skills)

- **开发主体**：lttxzmj
- **产品 / 平台**：lttxzmj/chinese-law-skills
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：Agent skills for Chinese law: statute citation verification, litigation fee & damages calculators, privacy pre-flight check. 中国法 Agent 技能库
- **二级功能项**：条文核验、时效/效力核验
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：条文/引注核验（次：法律检索）；边缘：金额计算
- **边缘功能依赖**：金额计算：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：2 / 2026-11-17
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/lttxzmj/chinese-law-skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 条文/引注核验（功能标注）；2026-12-09 二级功能项： → 条文核验、时效/效力核验（功能细化标注）；2026-12-09 边缘功能依赖： → 金额计算：本地引擎（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 65. [openlawkit（qwertyzhu/openlawkit）](https://github.com/qwertyzhu/openlawkit)

- **开发主体**：qwertyzhu
- **产品 / 平台**：qwertyzhu/openlawkit
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：本地优先的中国法 Agent Skills：不改合同正文加 Word 原生批注，只按已核实触发事实算期限。Local-first PRC legal skills for AI agents — native Word comments, auditable deadlines.
- **二级功能项**：逐条体检
- **接入方式**：GitHub 仓库
- **许可证**：Apache-2.0
- **功能结构**：核心：合同审查；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：2 / 2026-08-29
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/qwertyzhu/openlawkit>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 66. [legal-writing-samples（liujunchao-nju/legal-writing-samples）](https://github.com/liujunchao-nju/legal-writing-samples)

- **开发主体**：liujunchao-nju
- **产品 / 平台**：liujunchao-nju/legal-writing-samples
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中文法律文书范文库：十五类文书要素模型、写作大纲、立场维度与法条条号校验（含可直接克隆的 Agent Skill）
- **二级功能项**：模板套用
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：文书/文件起草（次：条文/引注核验）；边缘：文书模板库
- **边缘功能依赖**：文书模板库：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-11-24
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/liujunchao-nju/legal-writing-samples>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 模板套用（功能细化标注）；2026-12-09 边缘功能依赖： → 文书模板库：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 67. [contract-review-checklist（liujunchao-nju/contract-review-checklist）](https://github.com/liujunchao-nju/contract-review-checklist)

- **开发主体**：liujunchao-nju
- **产品 / 平台**：liujunchao-nju/contract-review-checklist
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中文合同审查清单：三观四步分层框架、条款标准、市场基准区间与法条核验（Agent Skill）
- **二级功能项**：逐条体检、风险分级
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：合同审查（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-11-24
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/liujunchao-nju/contract-review-checklist>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 68. [legal-literature-analysis（jm2332855007/legal-literature-analysis）](https://github.com/jm2332855007/legal-literature-analysis)

- **开发主体**：jm2332855007
- **产品 / 平台**：jm2332855007/legal-literature-analysis
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：面向 agent 的法学文献分析技能：把一篇法学论文拆成论证图（claim graph）+ 解剖报告 + 数据包；含逐章精读与复现训练、GB/T 7714-2025 与法学引注。
- **二级功能项**：文献分析
- **接入方式**：GitHub 仓库
- **功能结构**：核心：学术写作支持；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-10-19
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/jm2332855007/legal-literature-analysis>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 学术写作支持（功能标注）；2026-12-09 二级功能项： → 文献分析（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 69. [cn-law-verify（songoao25/cn-law-verify）](https://github.com/songoao25/cn-law-verify)

- **开发主体**：songoao25
- **产品 / 平台**：songoao25/cn-law-verify
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中国法律法规条文核验 MCP server + Skill：查得到、验得真、带效力与出处，面向多 Agent 通用
- **二级功能项**：条文核验、时效/效力核验
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：条文/引注核验（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-12-08
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/songoao25/cn-law-verify>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-08 最近更新时间：2026-12-07 → 2026-12-08；2026-12-09 核心功能标签： → 条文/引注核验（功能标注）；2026-12-09 二级功能项： → 条文核验、时效/效力核验（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 70. [legal-case-matching（symbolccc/legal-case-matching）](https://github.com/symbolccc/legal-case-matching)

- **开发主体**：symbolccc
- **产品 / 平台**：symbolccc/legal-case-matching
- **领域 / 法域**：司法裁判 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：Agent Skill：规则库「正向特征 ↔ 裁判文书」逐条匹配与复核。7 条检索改写公式、4 类失败分型、10 组易混法律概念对照。
- **二级功能项**：类案匹配
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法律检索；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-12-02
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/symbolccc/legal-case-matching>
- **变更历史**：2026-12-07 法律领域：待分类 → 司法裁判（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 类案匹配（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 71. [dknowc-legal-assistant（dylanzhangzx/dknowc-legal-assistant）](https://github.com/dylanzhangzx/dknowc-legal-assistant)

- **开发主体**：dylanzhangzx
- **产品 / 平台**：dylanzhangzx/dknowc-legal-assistant
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：深知法律助手：基于深知可信智能的法律条文检索与溯源核验 Agent Skill（中国大陆法律）
- **二级功能项**：法条检索、时效/效力核验
- **接入方式**：GitHub 仓库
- **功能结构**：核心：法律检索（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-12-08
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/dylanzhangzx/dknowc-legal-assistant>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-08 最近更新时间：2026-11-27 → 2026-12-08；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、时效/效力核验（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 72. [my-skills（dainch/my-skills）](https://github.com/dainch/my-skills)

- **开发主体**：dainch
- **产品 / 平台**：dainch/my-skills
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：面向中文法律、知识产权、工程技术、内容生产与任务协作的 Agent 技能集合
- **二级功能项**：多技能路由
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-11-04
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/dainch/my-skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 73. [contract-redflag（zhbehx/contract-redflag）](https://github.com/zhbehx/contract-redflag)

- **开发主体**：zhbehx
- **产品 / 平台**：zhbehx/contract-redflag
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：扫描租房/劳动合同的风险条款：押金陷阱、自动续租、单方解约、维修责任、缺失条款。Agent Skill，零依赖，不构成法律意见。
- **二级功能项**：逐条体检、风险分级
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：合同审查；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-10-28
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/zhbehx/contract-redflag>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 74. [Chinese-Legal-Provisions-Memorization-Tool（dmao65494-hue/Chinese-Legal-Provisions-Memorization-Tool）](https://github.com/dmao65494-hue/Chinese-Legal-Provisions-Memorization-Tool)

- **开发主体**：dmao65494-hue
- **产品 / 平台**：dmao65494-hue/Chinese-Legal-Provisions-Memorization-Tool
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：A local-first Chinese law-article dictation and quiz app built on the Python standard library and SQLite: multi-level cloze drilling, server-side grading, mistake review, spaced-repetition curves and study streaks, plus optional AI study summaries — no third-party dependencies.
- **接入方式**：GitHub 仓库
- **功能结构**：核心：其他工具（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：1 / 2026-11-14
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/dmao65494-hue/Chinese-Legal-Provisions-Memorization-Tool>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 75. [gxls（Huatao-1/gxls）](https://github.com/Huatao-1/gxls)

- **开发主体**：Huatao-1
- **产品 / 平台**：Huatao-1/gxls
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：GXLS (GeXiang Legal Skills) - 格祥AI蓝皮书配套律师实战 AI Agent Skills 开源技能包（卷宗梳理 / 合同字段抽取 / 普法内容创作）
- **二级功能项**：多技能路由
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流（次：合同审查）；边缘：OCR/文档解析
- **边缘功能依赖**：OCR/文档解析：未确认
- **解析质量抽验**：待抽验
- **Star / 最近更新**：— / 2026-12-07
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/Huatao-1/gxls>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → OCR/文档解析：未确认（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 待抽验（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 76. [chinese-legal-skills（MengSu-XJTU/chinese-legal-skills）](https://github.com/MengSu-XJTU/chinese-legal-skills)

- **开发主体**：MengSu-XJTU
- **产品 / 平台**：MengSu-XJTU/chinese-legal-skills
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：面向中国法律实务的 AI Skill / Agent Skills 调研清单
- **二级功能项**：调研登记
- **接入方式**：GitHub 仓库
- **功能结构**：核心：数据集/调研工具；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-12-02
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/MengSu-XJTU/chinese-legal-skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 数据集/调研工具（功能标注）；2026-12-09 二级功能项： → 调研登记（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 77. [chinese-legal-paper-writing（jyou19750-a11y/chinese-legal-paper-writing）](https://github.com/jyou19750-a11y/chinese-legal-paper-writing)

- **开发主体**：jyou19750-a11y
- **产品 / 平台**：jyou19750-a11y/chinese-legal-paper-writing
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：A practical skill for Chinese legal academic paper research, argument design, drafting, and revision.
- **二级功能项**：论文写作、文献分析
- **接入方式**：GitHub 仓库
- **功能结构**：核心：学术写作支持；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-12-02
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/jyou19750-a11y/chinese-legal-paper-writing>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 学术写作支持（功能标注）；2026-12-09 二级功能项： → 论文写作、文献分析（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 78. [chinese-legal-drafting-skill（haopeiran1/chinese-legal-drafting-skill）](https://github.com/haopeiran1/chinese-legal-drafting-skill)

- **开发主体**：haopeiran1
- **产品 / 平台**：haopeiran1/chinese-legal-drafting-skill
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **接入方式**：GitHub 仓库
- **功能结构**：核心：文书/文件起草；边缘：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-28
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/haopeiran1/chinese-legal-drafting-skill>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 79. [cn-scc-filing-skill（dzg1986/cn-scc-filing-skill）](https://github.com/dzg1986/cn-scc-filing-skill)

- **开发主体**：dzg1986
- **产品 / 平台**：dzg1986/cn-scc-filing-skill
- **领域 / 法域**：合规 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：丁振赣律师（广东广和律师事务所·讼狮团队）｜个人信息出境标准合同备案技能包（含大湾区通道）｜AI Skill for China PIPL SCC filing｜ding.zhengan@ghlawyer.net
- **二级功能项**：备案辅导
- **接入方式**：GitHub 仓库
- **许可证**：Other
- **功能结构**：核心：合规审查；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-09
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/dzg1986/cn-scc-filing-skill>
- **变更历史**：2026-12-07 法律领域：待分类 → 合规（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 合规审查（功能标注）；2026-12-09 二级功能项： → 备案辅导（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 80. [legal-article-retrieval-kimi-webbridge（Z-rrsss/legal-article-retrieval-kimi-webbridge）](https://github.com/Z-rrsss/legal-article-retrieval-kimi-webbridge)

- **开发主体**：Z-rrsss
- **产品 / 平台**：Z-rrsss/legal-article-retrieval-kimi-webbridge
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：基于 THUYRan/Legal-Skills-Chinese 的法律检索技能改编版，增加 Kimi WebBridge 浏览器检索。
- **二级功能项**：法条检索、案例检索
- **接入方式**：GitHub 仓库
- **功能结构**：核心：法律检索；边缘：网页采集
- **边缘功能依赖**：网页采集：外部 API
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-10-18
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/Z-rrsss/legal-article-retrieval-kimi-webbridge>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、案例检索（功能细化标注）；2026-12-09 边缘功能依赖： → 网页采集：外部 API（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 81. [labor-law-cn（yizhi-shi/labor-law-cn）](https://github.com/yizhi-shi/labor-law-cn)

- **开发主体**：yizhi-shi
- **产品 / 平台**：yizhi-shi/labor-law-cn
- **领域 / 法域**：劳动法 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中国劳动法全量法规库：780 篇官方法规全文 + 结构化索引 + 离线检索 + 年龄维度 + 实务文书模板，面向 AI agent 的 Skill
- **二级功能项**：法规全文库、结构化索引、检索服务
- **接入方式**：GitHub 仓库
- **许可证**：Other
- **功能结构**：核心：法规库/知识库（次：法律检索）；边缘：文书模板库
- **边缘功能依赖**：文书模板库：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-10
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/yizhi-shi/labor-law-cn>
- **变更历史**：2026-12-07 法律领域：待分类 → 劳动法（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法规库/知识库（功能标注）；2026-12-09 二级功能项： → 法规全文库、结构化索引、检索服务（功能细化标注）；2026-12-09 边缘功能依赖： → 文书模板库：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 82. [chinese-law-agent（lizhengyang-byte/chinese-law-agent）](https://github.com/lizhengyang-byte/chinese-law-agent)

- **开发主体**：lizhengyang-byte
- **产品 / 平台**：lizhengyang-byte/chinese-law-agent
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：Chinese Law Agent: 中国法律工作流技能（Claude Code / Codex Skill）。法条检索、合同审查、合规核查、法律备忘录。内置全国法律法规语料与检索脚本。
- **二级功能项**：多技能路由、工作流编排
- **接入方式**：GitHub 仓库
- **功能结构**：核心：综合技能库/工作流（次：法律检索、合同审查、合规审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-04
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/lizhengyang-byte/chinese-law-agent>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、工作流编排（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 83. [property-fee-lawsuit-defense（liudehuaddgg/property-fee-lawsuit-defense）](https://github.com/liudehuaddgg/property-fee-lawsuit-defense)

- **开发主体**：liudehuaddgg
- **产品 / 平台**：liudehuaddgg/property-fee-lawsuit-defense
- **领域 / 法域**：诉讼仲裁 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：业主被物业公司起诉追缴物业费时的应诉方法论 Skill：四层漏斗、合同倒签检测、金额反推、书证提出命令、庭审发问与调解底线。A reusable AI-agent skill for defending property-management fee lawsuits.
- **二级功能项**：法律适用判断、风险评估
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法律推理/案例分析（次：诉讼辅助）；边缘：金额计算
- **边缘功能依赖**：金额计算：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-10-26
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/liudehuaddgg/property-fee-lawsuit-defense>
- **变更历史**：2026-12-07 法律领域：待分类 → 诉讼仲裁（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法律推理/案例分析（功能标注）；2026-12-09 二级功能项： → 法律适用判断、风险评估（功能细化标注）；2026-12-09 边缘功能依赖： → 金额计算：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 84. [contract-legal-review（827827sy-design/contract-legal-review）](https://github.com/827827sy-design/contract-legal-review)

- **开发主体**：827827sy-design
- **产品 / 平台**：827827sy-design/contract-legal-review
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：中国合同法律风险审查 Agent Skill：本地解析、三部法律索引、引用校验与离线交互式 HTML 报告
- **二级功能项**：逐条体检、风险分级
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：合同审查（次：条文/引注核验）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-10-13
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/827827sy-design/contract-legal-review>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 逐条体检、风险分级（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 85. [china-law-verified（gelibing8-rgb/china-law-verified）](https://github.com/gelibing8-rgb/china-law-verified)

- **开发主体**：gelibing8-rgb
- **产品 / 平台**：gelibing8-rgb/china-law-verified
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：Verified Chinese laws from official government sources, structured for human and AI-agent retrieval.
- **二级功能项**：法规全文库、结构化索引
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法规库/知识库（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-09-30
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/gelibing8-rgb/china-law-verified>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 法规库/知识库（功能标注）；2026-12-09 二级功能项： → 法规全文库、结构化索引（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 86. [interview-guide-maker（nemoyang9616811/interview-guide-maker）](https://github.com/nemoyang9616811/interview-guide-maker)

- **开发主体**：nemoyang9616811
- **产品 / 平台**：nemoyang9616811/interview-guide-maker
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：interview-guide-maker 是一个面向中国法学背景秋招求职者的面试攻略生成 Skill。输入公司名与岗位 JD，它会检索资料、核验法条，产出一份一小时可读完的 Word 攻略。包括公司与岗位深度解析、行业与企业常见法律风险、核心法律法规索引、非法务岗说明（仅非法务岗时生成）、面试注意事项。仓库符合 Agent Skills 规范，根目录即一个完整 skill，把网址发给 Agent、加一句「装一下」即可安装。MIT 许可，已通用化脱敏；内容由 AI 生成，请注意甄别
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：其他工具（次：法律检索）；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-12-04
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/nemoyang9616811/interview-guide-maker>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 87. [legal-skill-forge（dayueyue/legal-skill-forge）](https://github.com/dayueyue/legal-skill-forge)

- **开发主体**：dayueyue
- **产品 / 平台**：dayueyue/legal-skill-forge
- **领域 / 法域**：其他 / 待确认
- **项目形态**：单一功能
- **核心功能**：Skill 生成器（法律行业适用）：把法律工作场景转化为结构规范、可安装到各类个人 Agent 的通用 skill 目录。
- **接入方式**：GitHub 仓库
- **功能结构**：核心：其他工具；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-12-04
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/dayueyue/legal-skill-forge>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 88. [dknowc-trusted-search（dylanzhangzx/dknowc-trusted-search）](https://github.com/dylanzhangzx/dknowc-trusted-search)

- **开发主体**：dylanzhangzx
- **产品 / 平台**：dylanzhangzx/dknowc-trusted-search
- **领域 / 法域**：法律检索 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：深知可信搜索：基于深知可信智能的权威材料可信搜索 Agent Skill（法律、政策、标准）
- **二级功能项**：法条检索、文献检索
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法律检索；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-12-08
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/dylanzhangzx/dknowc-trusted-search>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-08 最近更新时间：2026-12-03 → 2026-12-08；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、文献检索（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 89. [anhui-legal-tender-radar（137330246/anhui-legal-tender-radar）](https://github.com/137330246/anhui-legal-tender-radar)

- **开发主体**：137330246
- **产品 / 平台**：137330246/anhui-legal-tender-radar
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：安徽省法律服务招标信息收集和推送skill：收集、核实并定时推送安徽省律师可投的法律服务招标与破产管理人选任公告（AI Agent Skill，预览版）
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：其他工具；边缘：网页采集、消息推送
- **边缘功能依赖**：网页采集：外部 API；消息推送：未确认
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-27
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/137330246/anhui-legal-tender-radar>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 网页采集：外部 API；消息推送：未确认（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 90. [legal-tender-radar（137330246/legal-tender-radar）](https://github.com/137330246/legal-tender-radar)

- **开发主体**：137330246
- **产品 / 平台**：137330246/legal-tender-radar
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：法律服务招标信息收集和推送skill（分省通用版）：按省份或城市收集、核实并定时推送律师可投的法律服务招标与破产管理人选任公告，覆盖全国 31 个省级行政区（AI Agent Skill）
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：其他工具；边缘：网页采集、消息推送
- **边缘功能依赖**：网页采集：外部 API；消息推送：未确认
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-20
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/137330246/legal-tender-radar>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 网页采集：外部 API；消息推送：未确认（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 91. [skills（bezierC0/skills）](https://github.com/bezierC0/skills)

- **开发主体**：bezierC0
- **产品 / 平台**：bezierC0/skills
- **领域 / 法域**：其他 / 其他
- **项目形态**：聚合型
- **核心功能**：AI agent skills  for living & working in Japan: 転職, law, 司法書士/社労士/行政書士 — answers cite e-Gov statutes & case law. ｜在日生活・工作的 AI 技能集，含面向在日中国人的中文版。｜日本での生活・仕事を支える AI スキル集（法律・転職・士業）。
- **二级功能项**：多技能路由
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：综合技能库/工作流（次：法律检索）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-18
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/bezierC0/skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-07 适用法域：待确认 → 其他（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 92. [jp-law-search（tsxcn/jp-law-search）](https://github.com/tsxcn/jp-law-search)

- **开发主体**：tsxcn
- **产品 / 平台**：tsxcn/jp-law-search
- **领域 / 法域**：法律检索 / 其他
- **项目形态**：单一功能
- **核心功能**：日本法律检索 Skill for AI Agents — HTTP 402 按次付费，e-Gov 法令条文全文检索，中日关键词桥接
- **二级功能项**：法条检索
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法律检索；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-17
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/tsxcn/jp-law-search>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 其他（LLM判类）；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 93. [uslaw-legal-search（tsxcn/uslaw-legal-search）](https://github.com/tsxcn/uslaw-legal-search)

- **开发主体**：tsxcn
- **产品 / 平台**：tsxcn/uslaw-legal-search
- **领域 / 法域**：法律检索 / 其他
- **项目形态**：单一功能
- **核心功能**：美国法律检索 Skill for AI Agents — HTTP 402 按次付费，判例/法条/州法/指南7类检索
- **二级功能项**：法条检索、案例检索
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：法律检索；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-17
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/tsxcn/uslaw-legal-search>
- **变更历史**：2026-12-07 法律领域：待分类 → 法律检索（LLM判类）；2026-12-07 适用法域：待确认 → 其他（LLM判类）；2026-12-09 核心功能标签： → 法律检索（功能标注）；2026-12-09 二级功能项： → 法条检索、案例检索（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 94. [lawyer-svg-kit（XJHwxjb/lawyer-svg-kit）](https://github.com/XJHwxjb/lawyer-svg-kit)

- **开发主体**：XJHwxjb
- **产品 / 平台**：XJHwxjb/lawyer-svg-kit
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：法律视频人物动作素材库：16 剪影人物 + 36 纯时间函数动作 + 可交互预览台 + Agent Skill 教学
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：其他工具；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-16
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/XJHwxjb/lawyer-svg-kit>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 95. [company-dd-report（qin-221/company-dd-report）](https://github.com/qin-221/company-dd-report)

- **开发主体**：qin-221
- **产品 / 平台**：qin-221/company-dd-report
- **领域 / 法域**：非诉业务 / 待确认
- **项目形态**：单一功能
- **核心功能**：WorkBuddy/CodeBuddy Agent Skill — 公司尽调调研报告写作框架：十大模块、历史沿革与UBO识别、财务健康度、护城河评级、法律风险一票否决、估值情景，先结论后论据、数据可追溯
- **二级功能项**：模板套用
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：文书/文件起草（次：合规审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-11-09
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/qin-221/company-dd-report>
- **变更历史**：2026-12-07 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-09 核心功能标签： → 文书/文件起草（功能标注）；2026-12-09 二级功能项： → 模板套用（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 96. [patent-query-skills（freshrainny/patent-query-skills）](https://github.com/freshrainny/patent-query-skills)

- **开发主体**：freshrainny
- **产品 / 平台**：freshrainny/patent-query-skills
- **领域 / 法域**：知识产权 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：AI Agent Skills: 批量查询中国专利法律状态（国知局）与质押登记（信用中国）的自动化工作流
- **接入方式**：GitHub 仓库
- **功能结构**：核心：其他工具；边缘：网页采集
- **边缘功能依赖**：网页采集：外部 API
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-10-30
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/freshrainny/patent-query-skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 知识产权（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 其他工具（功能标注）；2026-12-09 边缘功能依赖： → 网页采集：外部 API（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 97. [ExpatRights（ExpatRights/ExpatRights）](https://github.com/ExpatRights/ExpatRights)

- **开发主体**：ExpatRights
- **产品 / 平台**：ExpatRights/ExpatRights
- **领域 / 法域**：涉外法律 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：China legal help for foreigners: employment law, labor disputes, contracts, visas, housing resources, and an AI law tool in development.
- **二级功能项**：多技能路由
- **接入方式**：GitHub 仓库
- **功能结构**：核心：综合技能库/工作流（次：法律推理/案例分析）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-09-08
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/ExpatRights/ExpatRights>
- **变更历史**：2026-12-07 法律领域：待分类 → 涉外法律（LLM判类）；2026-12-07 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 98. [china-legal-ai-skills（ahussnain58k-droid/china-legal-ai-skills）](https://github.com/ahussnain58k-droid/china-legal-ai-skills)

- **开发主体**：ahussnain58k-droid
- **产品 / 平台**：ahussnain58k-droid/china-legal-ai-skills
- **领域 / 法域**：其他 / 中国大陆
- **项目形态**：聚合型
- **核心功能**：Chinese legal AI skills, agents, playbooks, templates, tools, and examples for contracts, disputes, compliance, and legal research.
- **二级功能项**：多技能路由、专家套件
- **接入方式**：GitHub 仓库
- **功能结构**：核心：综合技能库/工作流（次：合同审查、合规审查）；边缘：无
- **边缘功能依赖**：无
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-07-10
- **登记来源**：GitHub 自动采集（首次采集 2026-12-07）
- **项目入口**：<https://github.com/ahussnain58k-droid/china-legal-ai-skills>
- **变更历史**：2026-12-07 法律领域：待分类 → 其他（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 综合技能库/工作流（功能标注）；2026-12-09 二级功能项： → 多技能路由、专家套件（功能细化标注）；2026-12-09 边缘功能依赖： → 无（功能细化标注）；2026-12-09 项目形态： → 聚合型（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核

### 99. [compare-contract-risk-migration-skill（liusite66-dev/compare-contract-risk-migration-skill）](https://github.com/liusite66-dev/compare-contract-risk-migration-skill)

- **开发主体**：liusite66-dev
- **产品 / 平台**：liusite66-dev/compare-contract-risk-migration-skill
- **领域 / 法域**：非诉业务 / 中国大陆
- **项目形态**：单一功能
- **核心功能**：Agent Skill：比较2至5版中国商事合同，语义对齐条款并生成可追溯的XLSX风险迁移报告。
- **二级功能项**：风险迁移比对
- **接入方式**：GitHub 仓库
- **许可证**：MIT
- **功能结构**：核心：合同审查；边缘：格式转换/Office 编辑
- **边缘功能依赖**：格式转换/Office 编辑：本地引擎
- **解析质量抽验**：无需
- **Star / 最近更新**：— / 2026-08-25
- **登记来源**：GitHub 自动采集（首次采集 2026-12-08）
- **项目入口**：<https://github.com/liusite66-dev/compare-contract-risk-migration-skill>
- **变更历史**：2026-12-08 法律领域：待分类 → 非诉业务（LLM判类）；2026-12-08 适用法域：待确认 → 中国大陆（LLM判类）；2026-12-09 核心功能标签： → 合同审查（功能标注）；2026-12-09 二级功能项： → 风险迁移比对（功能细化标注）；2026-12-09 边缘功能依赖： → 格式转换/Office 编辑：本地引擎（功能细化标注）；2026-12-09 项目形态： → 单一功能（功能细化标注）；2026-12-09 解析质量抽验： → 无需（功能细化标注）

> **风险提示**：自动采集条目，法律领域与适用法域尚未人工复核
