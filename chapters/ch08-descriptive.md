# 第 8 章：Section 6 —— 描述性写作（Descriptive writing）

**规则范围**：Rule 6.1 – 6.6（Section 6 – Descriptive writing）

## 核心思想
描述性文本给信息、不给指令。三条写作骨架：**渐进给信息（一句一主题）→ 关键词与连接词组织逻辑 → 段落化（一段一主题、≤6 句）**；句长上限比程序宽松（25 词）。

## 适用对象
- 物品/产品/系统/部件的描述（功能、制造方式、运行方式）；
- 一般信息文本（报告、手册、论文）；
- 程序中的 note（见 Rule 5.5）。

## Rule 6.1 —— 渐进给信息
- 每句只含一个主题；一次塞太多信息，读者必须重读。
- 例（Instrument Landing System）：Non-STE 版把系统功能、信号来源、运行方式、ATC 传输揉成一段乱序文字；STE 版重排为**两段**——第 1 段 5 句讲"给飞行员的数据"，第 2 段 2 句讲"数据的来源与传输"。短句 + 关键词让文本清晰。

## Rule 6.2 —— 关键词与连接词组织逻辑
- **关键词/短语**：反复出现、连接不同思想的词，是文本的骨架。STE 版 ILS 例中 system / show / pilot / localizer course / glideslope path / runway / data 反复呼应，句句相接、段段相连。
- **连接词/短语**作"交通标志"：and, but, then, thus, at the same time, as a result——告诉读者信息是新增、转折、还是结论。
- **规律**：重复同一关键词让句子逻辑相连；换用多种近义词反而更难读。

## Rule 6.3 —— 描述句 ≤25 词
- 描述性文本比程序文本复杂，上限放宽到 25 词：
```
Non-STE: A smartphone is a cellular telephone that has an integrated computer and many other
         functions, such as an operating system, internet browsing as well as the ability to run
         software applications.   (31 words)
     STE: A smartphone is a cellular telephone that has an integrated computer and many other
          functions. (15 words) It includes an operating system and an internet browser, and it
          can also operate software applications. (16 words)
```

## Rule 6.4 —— 用段落组织相关信息
- 程序用工步编号示序；描述用段落把相关信息聚成逻辑单元。
- **段落 = topic sentence（主题句）开头 + 支持句展开**：主题句告诉读者本段讲什么，后续句解释或补充。
- 新段落开始 = 将有新信息/不同信息。
- 例（Lightning Strike，三个短段）：
  1. 雷击损坏通常发生在附着点（并列出 nose/tail/propellers/wing tips/antennas 等垂直列表）；
  2. 雷击沿结构向后传导，可能损坏电气与电子设备；
  3. 雷击后必须检查，且须在下一次飞行前完成。

## Rule 6.5 —— 一段一主题
- topic sentence 是段落的**第一句、最重要的句子**：给出新信息，并与上文建立逻辑连接（通常含关键词和/或连接词）。
- 检验法：**把全文每段的 topic sentence 抄出来，应当构成一份合格的文章大纲**；读者据此快速定位具体信息。
- 例：ILS 两段的主题分别是 "Data to help the pilot" 与 "How this data is transmitted"。

## Rule 6.6 —— 一段 ≤6 句
- 段落过长就失去"组织信息、保持注意力"的作用；一段超 6 句 → 拆成两段。
- 反例信号：一个段落里塞了不同主题。
- 正面例（fuel manifold 描述）：全篇由 1/1/5/4/4/2 句的短段落构成，段段一个主题（primary parts、shut-off valve 结构、密封防漏、actuator、压力传感器、接头）。

## Mental Models
- **主题句即目录**：段落标题化的检验——若把每段首句连起来不像大纲，段落结构就有问题。
- **关键词复用 vs 近义词换装**：技术上"避免重复"的文风在 STE 里是反模式；重复关键词是连接手段。
- **25/6 两个数字**：句 ≤25 词、段 ≤6 句——描述文本的可读性护栏。

## Anti-patterns
- 信息倾泻（一句塞多个主题、超 25 词）。
- 用近义词链指同一事物（违反关键词复用与 Rule 1.11）。
- 段落无主题句、或一段多主题、超 6 句。
- 把描述写成指令（那是 Section 5 的地盘）。

## Worked Example（主题句 → 大纲检验）
```
ILS 文本（STE 版）的 topic sentences：
  段 1 首句：The Instrument Landing System (the system) on the aircraft shows data that
             helps the pilot during the approach to the runway.
  段 2 首句：This data about deviations from the localizer course and glideslope path comes
             from two VHF transceivers.

两句连读 = 大纲：系统给飞行员什么数据 → 数据从哪来、到哪去。
```
每个支持句都通过重复关键词（system, deviations, localizer course, glideslope path）与主题句挂钩。

## Key Takeaways
1. 描述文本给信息，不给指令（Rule 6.0 定义）。
2. 渐进给信息、一句一主题（Rule 6.1）。
3. 关键词复用以连接句段；连接词标注信息关系（Rule 6.2）。
4. 描述句 ≤25 词（Rule 6.3）。
5. 段落 = topic sentence + 支持句；一段一主题、≤6 句；主题句串联即大纲（Rules 6.4–6.6）。

## Connects To
- **ch07**：程序写作的同族规则（20 词、一句一指令）；note 的定义与限制。
- **ch09**：安全指令兼有程序/描述性质的格式要求。
- **ch05**：描述文本可"尽量"用主动语态、允许必要被动（Rule 3.6 对描述更宽松）。
