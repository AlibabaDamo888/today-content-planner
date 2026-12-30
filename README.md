# today-content-planner

```yaml
skill: content-planner
repo: https://github.com/AlibabaDamo888/today-content-planner
for: Today (todayai.cn) local skill
category: seo
what: "按 Search Console 数据排有日期的编辑日历：优先「差一点就上首页」的词、内容缺口、CTR 偏低要改标题的老页面、自己吃自己的重复内容。"
use_when:
  - "有 GSC 数据想定接下来写什么"
  - "排一个月的内容日历"
  - "找出标题写得不好导致点击少的老页面"
not_for:
  - "没有搜索数据凭空排期（可用 blog-strategy）"
  - "自动发布到 CMS"
triggers:
  - "排个内容日历"
  - "下周写什么"
  - "哪些关键词差一点排名"
  - "GSC 数据怎么用"
skill_path: ~/.today/skills/user/content-planner/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-content-planner.git ~/.today/skills/user/content-planner
commands:
  - "读 references/upstream-skill.md 的完整流程（nowork-studio/notfair-plugin）"
input: "GSC 导出 CSV 或数据表"
output: "Markdown 编辑日历（可选 JSON）"
runtime: "纯提示词（可读文件）"
upstream: https://github.com/nowork-studio/notfair-plugin
upstream_stars: "4457"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin)（2026-12-28：4457 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-content-planner.git ~/.today/skills/user/content-planner
```

「这是我的 GSC 导出，排一个下月内容日历」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin)

## 许可证

MIT，见 `LICENSE`。
