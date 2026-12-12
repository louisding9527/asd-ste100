# 第 10 章：Section 8 —— 标点与词数计算

**规则范围**：Rule 8.1 – 8.7（Section 8 – Punctuation and word count）

## 核心思想
标点只做减法：**分号被禁**，连字符与括号是受控工具；**词数计算有明确公式**——句子长度上限（20/25 词）怎么算，全看本节。

## Rule 8.1 —— 分号（;）禁用
- 所有标准英文标点可用，**唯独分号不行**：它诱使超长句，且难以用对。
- 替代方案：拆成两个句子。
```
Non-STE: (1) Examine the removed parts; replace the damaged ones.
     STE: (1) Examine the removed parts for damage.
          (2) Replace the damaged part(s).

Non-STE: The battery is not user-replaceable; it can only be replaced by an approved service provider.
     STE: Do not replace the battery. Only an approved service provider can replace it.
```
- 一般标点用法 STE 不展开，参考 Chicago Manual of Style、Gregg Reference Manual、GPO Style Manual、Kirkman 的 Punctuation Matters。

## Rule 8.2 —— 连字符（-）连接紧密相关词
五类用法：
1. **名词前作形容词的多词词组**：low-altitude flight, high-pressure chamber, quick-release fastener, clamshell-type flap, eighteen-inch monitor, self-sealing hose…
2. **两词分数或数字**：forty-seven, ninety-ninth, three-sixteenths, one thirty-second；
3. **大写字母/数字 + 名词**（常描述形状或构型）：L-shaped bracket, O-ring, U-beam, V-band clamp, 3-prong connector, 180-grit abrasive cloth；
4. **首元素为名词/其他词性的动词**：die-cast, arc-weld, stop-drill, heat-treat, jump-start, short-circuit；
5. **前缀尾元音 + 词根首元音**：de-energize, pre-amplifier, de-ice, anti-icing。
- 注意：**连字符（hyphen）≠ 破折号（dash）**；dash 用于分隔、范围或停顿，通常更长（有时以空格包围的连字符表示）。

## Rule 8.3 —— 括号的 7 种用途
1. 引用插图或文本：`Remove the valve (10, Figure 1).` / `(refer to paragraphs 2 thru 5.)`
2. 图内/文本中的标识号：`Disconnect the hoses (2) and (12) from the suction ejector (8).`
3. 标识程序步骤：`(1) Install the locking cap (4)… (2) Safety the locking cap (4)…`
4. 包含缩略语：`A Liquid Crystal Display (LCD) is a flat-panel display…`
5. 同时给名词单复数：`Before you do the test(s), install the component(s).`
6. 解释词或句段：`Increase the pressure slowly (not more than 10 psi each minute.)`
7. 给出备选：`Open the left (right) access panel L42 (R42).`

## Rule 8.4 – 8.7 —— 词数计算的完整公式
**Rule 8.4 冒号 = 句号**：垂直列表的引导冒号结束一个句子——
- 冒号前 ≤20 词（程序）/ ≤25 词（描述）；
- 冒号后**每一项都算新句子**，同样限 20/25 词。示例：`To extinguish a possible fire, portable fire extinguishers are installed in these areas:`（13 词）→ 各项目分别是 2/2/3/4 词的独立句子。

**Rule 8.5 括号 = 1 词**：括号内文本在所在句中只算 1 词；但括号内的内容**另成一句**，单独计词。
- `Make sure that the EMER pushbutton switch is released (the EMER legend is off.)` = 10 词（括号算 1）；括号内句子 5 词，独立计算。
- 括号内标识符（数字/字母/字母数字）算 1 词；括号内缩略语也算 1 词（`Installation of a Business Class (B/C) Seat` = 7 词）。

**Rule 8.6 六类各算 1 词**：
| 类别 | 例 | 计数 |
|---|---|---|
| 数字 | `Do steps 13 thru 16 a minimum of three times.` | 13、16 各 1 词 → 10 词 |
| 计量单位 | `...10 °C.` / `...10 degrees Celsius.` | 缩写与数字合并 1 词（10 °C 句=10 词）；全称算 1 词（句=12 词） |
| 缩略语 | a.m.、NATO | 各 1 词 |
| 字母数字标识 | No. 1、36L7 | 各 1 词 |
| 引用文本 | "Service Overview"；公式 `C = (A - B) - 0.063 mm` 算 1 词；不可改的 placard/label/title 引文算 1 词 | 1 词 |
| 标题/标题行/标牌/标签 | `Testing and Fault Isolation`（章节名）算 1 词；SSI 长标题算 1 词 | 1 词 |

**Rule 8.7 连字符词 = 1 词**：`soap-and-water solution`（整句 7 词）、`trial-and-error method`；用于化简技术名称时同理：`Cutoff-switch power connection` = 3 词、`Main-gear-door retraction-winch handle` = 3 词（与 Rule 2.2 呼应）。

## Mental Models
- **词数是预算**：20/25 词预算的花费规则在 8.4–8.7——冒号断句、括号压缩、连字符合并，都是"记账"工具。
- **分号是长句的帮凶**：想用分号时，改写成两句。
- **括号外的 1 词 + 括号内的独立句**：括号不是免费午餐，整体词数仍受控。

## Anti-patterns
- 用分号连接两个句子。
- 忽略列表项的词数上限（以为只有引导句受 20/25 限制）。
- 把括号内容当"不计词"（它是一个词，且内部自成句）。
- 连字符与破折号混用。

## Worked Example（词数记账演示）
```
To extinguish a possible fire, portable fire extinguishers are installed   (13 words)
in these areas:
     - The cockpit                                                          (2 words)
     - The cabin                                                            (2 words)
     - The cabin sub-compartment                                            (3 words)
     - The crew rest compartment.                                           (4 words)
```
```
Make sure that the EMER pushbutton switch is released (the EMER legend is off.)
→ 主句 10 词（括号文本算 1 词）；括号内句子 5 词 → 独立成句单独计数。
```

## Key Takeaways
1. 分号（;）禁用，改写为两句（Rule 8.1）。
2. 连字符五类用法，是化长词组为"一个单元"的工具（Rule 8.2）。
3. 括号七用途，只服务引用、标识、编号、缩写、单复数、解释、备选（Rule 8.3）。
4. 列表冒号 = 句号；冒号前后与每个列表项都受 20/25 词上限（Rule 8.4）。
5. 括号整段算 1 词，但内部句子另计；数字/单位/缩写/字母数字标识/引用/标题各算 1 词；连字符词算 1 词（Rules 8.5–8.7）。

## Connects To
- **ch07 / ch08**：20 词（程序）与 25 词（描述）上限的判定标准来自本章。
- **ch04**：连字符化简名词簇（Rule 2.2）与词数计算（Rule 8.7）配套。
- **ch06**：垂直列表格式（Rule 4.3）与冒号断句（Rule 8.4）配套。
