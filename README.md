# today-short-drama-write

```yaml
skill: short-drama-write
repo: https://github.com/AlibabaDamo888/today-short-drama-write
for: Today (todayai.cn) local skill
category: writing
what: "写/改/格式化能拍的短剧与漫剧单集剧本：保留作者原文和口吻，按场次与对白格式产出，管去 AI 味润色与续写。"
use_when:
  - "把大纲写成剧本"
  - "改一集剧本、优化对白"
  - "续写下一集、整理剧本格式"
not_for:
  - "分集大纲、导演阐述（用 short-drama-develop）"
  - "分镜与首尾帧提示词（用 short-drama-storyboard）"
triggers:
  - "写一集短剧"
  - "把大纲写成剧本"
  - "优化下这段对白"
  - "续写下一集"
skill_path: ~/.today/skills/user/short-drama-write/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-short-drama-write.git ~/.today/skills/user/short-drama-write
commands:
  - "读 references/upstream-skill.md 的完整流程（zenstory-ai/drama-skills）"
input: "大纲、前情、人物设定或原稿"
output: "单集 Markdown 剧本"
runtime: "纯提示词；可选 scripts/ 辅助"
upstream: https://github.com/zenstory-ai/drama-skills
upstream_stars: "6380"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)（2026-12-28：6380 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-short-drama-write.git ~/.today/skills/user/short-drama-write
```

「按这个大纲写一集，结尾留钩」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
references/dialogue-craft.md
references/production-format-dialect.md
references/screenplay-format.md
references/script-craft.md
references/stage-contract.md
references/upstream-skill.md
scripts/duration_estimate.py
```

## 致谢

- 上游：[zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)

## 许可证

MIT，见 `LICENSE`。
