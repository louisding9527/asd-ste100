# 第 1 章：概览 —— 什么是 ASD-STE100

## 核心思想
STE（ASD Simplified Technical English）是一套"受控语言"（controlled language）国际规范：写作者只能用「白名单词汇」（Part 2 词典）+「规则化语法」（Part 1 写作规则，9 节 53 条）来写技术文档，使英语非母语读者也能准确理解。当前版本为 Issue 8（2021 年 4 月），主要改动了词典。

## 框架与结构
- **两部分结构**：Part 1 – Writing rules（9 节，53 条规则）+ Part 2 – Dictionary（受控词典）。
- **用词三来源（Rule 1.1）**：① 词典批准词（approved words）；② 技术名称（technical names）；③ 技术动词（technical verbs）。
- **词汇控制模型**：每个批准词只保留一个含义、一个词性；同义词只留一个（用 start，不用 begin / commence / initiate / originate）；拼写与释义以美式英语为准（基于 Merriam-Webster）。
- **历史脉络**：1983 年 AECMA 与 AIA 联合立项研究维修文档可读性 → 1986 年首版《AECMA Simplified English Guide》→ 2005 年更名 ASD-STE100（向 ATA100 规范致敬）→ Issue 8（2021）。由 STEMG（Simplified Technical English Maintenance Group）维护，官网 www.asd-ste100.org 免费获取；用户可用 change form 提交修改建议。

## 关键概念
- **Controlled language（受控语言）**：词汇与语法都被规范限定的写作语言。
- **Approved / unapproved word**：词典中"批准"的词；未批准词在词典中给出替代写法。
- **Technical name / technical verb**：不在词典中、但可归入规定类别的公司/项目技术词汇。
- **Non-STE vs STE 示例**：正文用不同字体颜色对照给出错误示范与正确写法，读规则时看这两行即可。

## STE 的边界（原规范以问答形式给出）
- **不管格式排版**（字体、编号、字母样式）——由出版物规范、style guide 另定。
- **不管计量单位写法**——项目/公司自行规定。
- **不管缩略语与命名（abbreviations of nomenclature）**——行业内差异太大，不做统一规则。
- **不能单独使用**——须与其他技术出版物规范、官方指令配合；写 STE 需要高水平的英语能力。
- **不是口语规范、不是英语教材**；但**有助于技术翻译**（控制词汇、词义与句式后，文本变体最小，翻译与机译更容易）。
- ASD/STEMG 不背书中第三方培训与软件（官方认证机构除外）。

## Anti-patterns
- **把 STE 当英语教材或口语规范**：它只针对技术文档写作。
- **按普通英语理解词典词**：批准词的含义比普通英语更窄（见 Rule 1.3）。
- **读规则不查词典**：规范明确要求读写作规则时始终参照 Part 2 词典，且要先读词典前言的使用说明。
- **期待 STE 管格式/单位/缩略语**：这三块明确不在管辖范围。

## Worked Example（Non-STE / STE 对照）
```
Non-STE: Make sure that the valve is operable.
     STE: Make sure that the valve can operate.
```
"operable" 是未批准形容词，词典给出的替代词 "operate" 是动词——词性不同，不能逐词替换，必须改句式。

## Key Takeaways
1. 受控语言 = 白名单词汇（Part 2）+ 规则语法（Part 1，9 节 53 条）。
2. 可用词三来源：批准词、technical names、technical verbs。
3. 词典决定"能用什么词、什么词性、什么含义"；规则决定"怎么写句子"。
4. STE 只管表达方式，不管格式、单位、缩略语。
5. 示例读法：Non-STE 行是反例，STE 行是正确写法——差异点就是规则考点。
6. 设计目标之一是让翻译（人工/机器）更可靠。

## Connects To
- **ch02 / ch03**：Section 1 用词规则（1.1–1.4、1.14 / 1.5–1.13）的展开。
- **ch12**：Part 2 词典结构（词性代码、词形表、条目读法）。
- **Subject-to-rule index**：原规范附"主题→规则"索引（如 Hyphens→2.2, 8.2, 8.7），查特定主题时先看索引。
