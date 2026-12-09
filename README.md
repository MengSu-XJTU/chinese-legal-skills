# 中国法律 AI Skills 资讯 Tracker

面向中国法律实务的 AI Skill / Agent Skills **定时采集与持续追踪**工具。在《中国法律 Skill 调研清单》（上级目录 README，51 条人工调研成果）基础上，通过 GitHub Search API 自动发现新增项目、跟踪已有项目的 Star 与更新动态，并持续产出可检索的数据集与可视化页面。

## 目录结构

```
tracker/
├── collect.py          # 定时采集脚本（GitHub Search API + 增量去重，仅标准库）
├── apply_classify.py   # LLM 判类落盘脚本（写入领域/法域，只填空字段、全程留痕）
├── make_site.py        # 可视化页面生成器（单文件 index.html，可离线打开）
├── seed_from_xlsx.py   # 一次性脚本：登记表 xlsx → tracker.json 初始数据
├── classify_*.json     # 每日 LLM 判类结果存档（按日期）
├── config.json         # 检索关键词、相关性过滤阈值、输出路径配置
├── index.html          # 可视化页面（自动生成，请勿手改）
└── data/
    ├── tracker.json    # 主数据集（机器可维护）
    ├── tracker.csv     # Excel/WPS 兼容格式（utf-8-sig）
    ├── changes.log     # 每次运行的变更日志（新增/字段变更/判类记录）
    └── snapshots/      # 按日快照 <日期>.json
```

## 使用方法

```bash
cd tracker
python collect.py                          # 采集 + 增量去重 + 更新 JSON/CSV/快照/日志
python apply_classify.py classify_xxx.json # LLM 判类结果落盘（可选）
python make_site.py                        # 重新生成 index.html 可视化页面
```

每日定时运行由 WorkBuddy 自动化触发（采集 → LLM 判类 → 生成页面 → 汇报）；手动补跑按上述顺序执行即可。

## 采集与去重规则

1. **数据源**：GitHub Search API，关键词组见 `config.json`（`legal-skills`、`chinese-law agent`、`法律 skill agent` 等 8 组），每组取最近更新的前 20 个仓库。
2. **两级相关性过滤**：
   - 描述/主题含中文或中国法律关键词 → 收录，适用法域标「待确认」；
   - 全球法律 AI 项目仅当 Star ≥ 50 时收录，法域标「其他」；
   - 其余剔除（排除波兰语、西语等无关项目与 0 星噪音）。
3. **增量去重**：以「官方链接/入口」为唯一键。新仓库追加登记；已登记仓库仅当 Star 数或最近推送时间变化时更新，并写入条目的「变更历史」字段与 `changes.log`。
4. **LLM 自动判类**：每日采集后由 Agent 对「待分类」条目按 12 类体系（民商事/诉讼仲裁/劳动法/合规/知识产权/刑事/行政/涉外法律/法律检索/非诉业务/司法裁判/其他）判类，结果经 `apply_classify.py` 落盘。该脚本**只写「待分类/待确认」字段**，人工已填写的领域与法域永远不会被覆盖；每次写入均追加变更历史（方式：LLM判类）并记录 `changes.log`，可随时抽查改判。描述不足以判断的条目保留「待分类」等待人工复核。

## 数据输出

| 文件 | 说明 |
| --- | --- |
| `data/tracker.json` | 主数据集，含全部 23 个登记字段 + 首次采集日期 + 变更历史 |
| `data/tracker.csv` | 同内容 CSV（utf-8-sig），Excel/WPS 直接打开 |
| `data/snapshots/<日期>.json` | 每次运行的完整快照，可回溯任意历史状态 |
| `data/changes.log` | 追加式变更日志 |
| `index.html` | 单文件可视化页面：总览卡片、领域/来源分布、更新时间线、全文搜索与筛选，离线可用 |

## 免责声明

本 Tracker 仅作调研索引，不构成法律意见；自动采集条目的领域与法域标注尚未人工复核，各项目输出均需由执业人员复核。
