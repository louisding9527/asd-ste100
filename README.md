# asd-ste100 —— ASD-STE100 简化技术英语 · Agent 技能包

从 **ASD-STE100 Issue 8（2021）** 提炼的中文 Agent Skill：把「简化技术英语」的 9 节 53 条写作规则与受控词典用法，整理成可被 AI 助手按需加载的知识库——用于写作、改写、审查技术文档。

## 安装

把整个 `asd-ste100` 文件夹复制到对应 AI 助手的技能目录，然后**新开一个会话**（部分客户端需重启）：

| 客户端 | 技能目录 |
|---|---|
| ZCode / Copilot CLI / Amp / Codex | `~/.agents/skills/`（Windows: `C:\Users\<你>\.agents\skills\`） |
| Claude Code | `~/.claude/skills/`（或从 `~/.agents/skills/` 建符号链接/junction） |
| 项目内使用 | 项目下 `.claude/skills/` 或 `.agents/skills/` |

## 用法示例

- 「用 asd-ste100 检查这段文本是否符合 STE 规则」
- 「按 STE 规则改写这段程序步骤」
- 「STE 对被动语态怎么规定？」「asd-ste100 ch07」

## 内容结构

```
asd-ste100/
├── SKILL.md          # 主文件：核心框架 + 章节/主题索引（自动加载）
├── chapters/         # 12 章：用词/名词簇/动词/句子/程序/描述/安全/标点/实践/词典
├── glossary.md       # 38 个关键术语
├── patterns.md       # 17 个成套写作技法
└── cheatsheet.md     # 阈值表、决策流、高频错误 36 条
```

## 说明

- 内容为对 ASD-STE100 Issue 8 的**中文提炼摘要**，非规范原文；正式合规审查以官方原文为准：https://www.asd-ste100.org （官方免费分发）。
- 词典 A–Z 词条全文未收录；查具体单词请对照官方 PDF，本技能 ch12 给出完整的"查词裁决流程"。
- 规则号（如 Rule 3.6）、英文术语与示例保留原文，便于与官方文档对照。
- 生成时间：2026-10-11。
