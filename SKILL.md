---
name: short-drama-write
description: "写/改/格式化能拍的短剧与漫剧单集剧本：保留作者原文和口吻，按场次与对白格式产出，管去 AI 味润色与续写。用户说「写一集短剧」时用。"
metadata:
  version: "today.1"
  today:
    category: writing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# short-drama-write（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：把大纲写成剧本
- **用**：改一集剧本、优化对白
- **用**：续写下一集、整理剧本格式
- **不用**：分集大纲、导演阐述（用 short-drama-develop）
- **不用**：分镜与首尾帧提示词（用 short-drama-storyboard）

## 怎么做

1. 读大纲/设定与前情，确认本集任务与情绪走向。
2. 按场次写：场景、人物、动作、对白；每场有钩子或递进。
3. 自己过一遍：台词像人说的、冲突有推进、结尾留钩。
4. 输出 Markdown 剧本，保留作者原有设定与口吻。

## 规则

- 不擅自改作者设定的世界观与人物。
- 每集结尾必须有钩子或反转。
- 不写成小说旁白。
