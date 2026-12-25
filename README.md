# 物理研究日报 · arXiv Daily

一个自动化的个人物理论文追踪项目：每天采集 arXiv 预印本与主要物理期刊的新论文，按六个研究主题分类，生成静态网页并通过 GitHub Pages 发布。

**在线访问：** <https://liuk-08.github.io/arxiv-daily/>

## 功能概览

- **每日自动更新**：GitHub Actions 每天北京时间 09:30（UTC 01:30）采集一次，自动提交数据并部署页面；也可在 Actions 页手动触发。
- **arXiv 预印本**：从 arXiv 官方 RSS 读取 12 个分类——`quant-ph`、`cs.CC`、`physics.atom-ph`、`physics.ins-det`、`astro-ph.CO`、`astro-ph.HE`、`astro-ph.GA`、`gr-qc`、`hep-ph`、`hep-ex`、`hep-lat`、`hep-th`。若 RSS 全部失败，自动回退到 arXiv Atom API。
- **期刊论文**：通过 Crossref 按 ISSN 抓取 17 种期刊（Nature、Nature Physics、Science、Physical Review 系列、PRX Quantum 等），按出版商公布的发表日期归档。
- **主题分类**：对标题与摘要应用关键词正则，归入六个主题；一篇论文可同时属于多个主题，未命中任何主题的论文不收录。

  | key | 主题 | 说明 |
  | --- | --- | --- |
  | `sensing` | 量子精密测量 | 原子磁力计、自旋压缩、量子传感与低噪声读出 |
  | `dark` | 暗物质 | 暗物质模型、宇宙学证据与探测实验 |
  | `foundations` | 量子力学基础问题 | 测量问题、贝尔非定域性与量子理论基础 |
  | `computing` | 量子计算 | 量子算法、量子纠错与计算架构 |
  | `qgravity` | 量子引力 | 时空量子化、黑洞量子效应与全息理论 |
  | `particle` | 粒子物理 | 粒子唯象、对撞机实验与标准模型检验 |

- **滚动归档**：保留最近 30 天的每日批次。arXiv 论文按 RSS 公告日期、以北京时间（UTC+8）归档；期刊论文按发表日期归档。
- **同行评审星标**：期刊论文若在 Crossref 元数据中存在审稿关联记录（`is-reviewed-by`），或经 APS Harvest API 核验为研究型文章（`article`、`letter`、`rapid`、`rapid-communication`、`research-article`），显示 `★ 同行评审`；未取得依据时仅显示普通期刊标签。
- **网页交互**：主题卡片计数、按日期批次切换（默认"最近更新"跨日期汇总）、来源筛选（arXiv / 期刊，带数量）、主题筛选、标题/作者/摘要/刊名搜索、移动端响应式布局。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 页面结构 |
| `styles.css` | 响应式样式 |
| `app.js` | 前端交互：批次切换、主题计数、来源/主题/关键词筛选、论文列表渲染 |
| `update.py` | 采集入口：抓取 arXiv RSS / Atom、合并期刊论文、关键词分类、写入 `data/daily.js` |
| `journal_sources.py` | Crossref 期刊采集（按 ISSN 与发表日期窗口，游标分页） |
| `peer_review.py` | 同行评审星标依据（Crossref `relation`、APS Harvest API） |
| `data/daily.js` | 自动生成的数据文件（体积约 12 MB，不要手动编辑） |
| `.github/workflows/daily.yml` | 每日采集 + 部署 GitHub Pages 的工作流 |

## 本地运行

需要 Python 3.9+（工作流使用 3.12）和 `requests`：

```bash
python -m pip install requests
python update.py
```

运行完成后直接用浏览器打开 `index.html` 即可查看（数据通过 `<script>` 引入，不需要本地服务器）。

可选：设置环境变量 `CROSSREF_MAILTO` 为你的邮箱，以进入 Crossref 的 polite pool 获得更稳定的请求配额。

```bash
export CROSSREF_MAILTO=you@example.com   # PowerShell: $env:CROSSREF_MAILTO="you@example.com"
```

## 数据格式

`data/daily.js` 是普通的 JavaScript 脚本（不是纯 JSON），内容形如：

```js
window.DSH_DAILY_DATA = {
  "updatedAt": "2026-12-24 15:56 CST",
  "dates": ["2026-12-24", "2026-12-23", "..."],
  "batches": {
    "2026-12-24": {
      "papers": [
        {
          "id": "2612.37819",
          "title": "...",
          "summary": "...",
          "authors": "...",
          "published": "2026-12-24",
          "categories": ["quant-ph"],
          "topics": ["computing"],
          "url": "https://arxiv.org/abs/2612.37819"
        }
      ]
    }
  }
};
```

期刊论文额外带有 `source: "journal"`、`journal`（刊名）、`doi`，其 `id` 为 `doi:<DOI>`；通过核验时带有 `peerReviewed: true`。

## 自定义

| 想改什么 | 位置 |
| --- | --- |
| 抓取的 arXiv 分类 | `update.py` 中的 `CATEGORIES` / `RSS_CATEGORIES` |
| 主题关键词规则 | `update.py` 中的 `RULES`（正则）；`PARTICLE_CATEGORIES` 中的分类会自动归入 `particle` |
| 前端主题名称、描述、图标 | `app.js` 顶部的 `topics` 对象 |
| 期刊列表与 ISSN | `journal_sources.py` 中的 `JOURNALS` |
| 保留天数 | `update.py` 中的 `RETENTION_DAYS`（默认 30） |
| 定时采集时间 | `.github/workflows/daily.yml` 中的 cron（`30 1 * * *` 为北京时间 09:30） |

## 部署

1. 在仓库 Settings → Pages → Build and deployment 中，将 Source 选为 **GitHub Actions**。
2. 工作流 `Update papers and deploy Pages` 在每天定时、推送到 `main`、或手动 Run workflow 时运行。
3. 工作流分两个 job：`collect` 运行 `update.py`，有变化时把 `data/daily.js` 提交回 `main`；`deploy` 固定检出该提交，将 `index.html`、`styles.css`、`app.js`、`data/daily.js` 上传并部署到 Pages。

## 注意事项与局限

- 主题分类基于标题与摘要的关键词正则，仅用于筛选线索，可能漏掉措辞不同的相关论文，也可能纳入边缘相关论文，需要按实际效果调整 `RULES`。
- arXiv RSS 在周末不发布新公告，周末批次偏少或为空属于正常现象。
- GitHub Actions 定时任务可能排队延迟（实际启动常晚于北京时间 09:30），页面右上角显示的是上次实际采集时间。
- 历史批次靠每日运行逐步累积，arXiv RSS 不会回补缺失的历史数据。
- Crossref 偶发错误时仅跳过对应期刊当次结果，不影响其他来源；APS 元数据不完整时相应论文不显示星标。
