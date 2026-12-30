---
name: content-planner
description: "按 Search Console 数据排有日期的编辑日历：优先「差一点就上首页」的词、内容缺口、CTR 偏低要改标题的老页面、自己吃自己的重复内容。用户说「排个内容日历」时用。"
metadata:
  version: "today.1"
  today:
    category: seo
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# content-planner（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：有 GSC 数据想定接下来写什么
- **用**：排一个月的内容日历
- **用**：找出标题写得不好导致点击少的老页面
- **不用**：没有搜索数据凭空排期（可用 blog-strategy）
- **不用**：自动发布到 CMS

## 怎么做

1. 读 GSC 导出（查询、页面、点击、展示、排名）或用户给的表。
2. 筛：排名 5–20 的「差一点」词、高展示低点击的页、可能自相竞争的多页同词。
3. 每项给动作（新写 / 改标题描述 / 合并 / 加内链）与优先级。
4. 排成有日期的日历（Markdown；可选 JSON）。

## 规则

- 每个排期项要有数据依据。
- 不改写别人的站；不自动发布。
