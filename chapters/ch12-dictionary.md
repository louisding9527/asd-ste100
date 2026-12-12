# 第 12 章：Part 2 —— 词典（Dictionary）结构与读法

**内容范围**：Part 2 前言 + 词条结构（条目 A–Z 为字母分页，从 A1 页起）

## 核心思想
词典是 STE 的**词汇法律**：批准词怎么用（义项、词性、词形）、未批准词换成什么，全由它裁决。读规则时必须同时查词典；"help"（旧称 note）符号是词典里的特例提示框。

## 词典收录范围
- 收录：全部批准的通用词（general words）+ 用法示例；
- 选收：部分未批准词（给出应在 STE 中使用的替代词与改写示例，有时需改句式）；
- **不收**：technical names（TN）与 technical verbs（TV）（数量太多、各厂商不同）——但替代建议中可标 (TN)/(TV)；
- **不收**反义词（antonyms）。

## 四列结构
| 列 | 名称 | 作用 |
|---|---|---|
| 1 | Word (part of speech) | 词与词性 |
| 2 | Approved meaning / ALTERNATIVES | 批准义（批准词）或批准替代（未批准词） |
| 3 | APPROVED EXAMPLE | 正确的 STE 用法示例 |
| 4 | Not approved example | 标准技术英语中的错误用法示例 |

## 列 1 —— 词与词性
- **大写 = 批准**（可用）；**小写 = 未批准**（必须换词或改句式，替代见列 2）。
- 八种词性：noun (n)、verb (v)、adjective (adj)、adverb (adv)、pronoun (pron)、article (art)、preposition (prep)、conjunction (conj)。
- 名词只给单数形；可数名词复数默认允许（除非 help 另有说明）。
- 动词条目列出全部可用形式：`ADAPT (v), ADAPTS, ADAPTED, ADAPTED`；及物/不及物含义不同时，给出多个义项与示例。
- 形容词给基形，括号内给比较级/最高级：`SLOW (adj) (SLOWER, SLOWEST)`；用 more/most 构造的不列出（more、most 本身是批准词）。副词常为形容词 + -ly（SLOWLY），比较级同理不列。

## 列 2 —— 批准义与替代
- **批准词**：给出批准义（定义文本本身不是 STE）。**词典未给的义项 = 不可用**，须换词。
- **未批准词**：给出批准替代表（大写）；**第一替代通常与未批准词同词性**；替代可以是多词短语（不标词性）；替代词可能是 (TN)/(TV)。
- **help（四类，替代旧的 "note"）**：
  1. **用法建议**：补充正确用法（如 PUSH 需与介词/副词连用表方向）；
  2. **含义受限**：部分义项被封（如 ABOUT 表"关于"合法；表"大约/围绕"须用 APPROXIMATELY / AROUND）；
  3. **语境受限**：只许特定语境（如 SWALLOW 仅用于安全指令）；
  4. **注意提醒**：形式白名单（如 BE 只许 IS, WAS, ARE, WERE，无其他形式）。

## 列 3 / 列 4 —— 示例
- 列 3 示范三件事：用好批准词；用好同词性替代（逐词替换）；或用不同句式保持同义。**措辞不强制**，只是合规写法之一。
- 列 4 是标准技术英语的错误用法；一个反例可能含多个未批准点，列 3 示范全部替换。

## 高频错误速查表（词典前言官方清单）
| Non-STE | STE |
|---|---|
| acceptable (adj) | PERMITTED (adj) |
| alternate (adj) | ALTERNATIVE (adj) |
| any (adj) | None 或改句式 |
| avoid (v) | PREVENT (v) |
| both (adj) | THE TWO (TN) |
| check (v) | CHECK (n) |
| cover (v) | COVER (TN) |
| damage (v) | DAMAGE (n) |
| ensure (v) | MAKE SURE (v) |
| fit (v) | INSTALL (v) |
| follow (v) | OBEY (v) |
| further (adj/adv) | MORE (adj/adv) |
| have to (v) | MUST (v) |
| insert (v) | PUT (v) |
| main (adj) | PRIMARY (adj) |
| may (v) | CAN (v) |
| need (v) | NECESSARY (adj) |
| now (adv) | AT THIS TIME |
| over (prep) | ABOVE / ON / ALONG (prep) |
| perform (v) | DO (v) |
| press (v) | PUSH (v) |
| reach (v) | GET (v) |
| repeat (v) | DO (v) … AGAIN |
| required (v) | NECESSARY (adj) |
| rotate (v) | TURN (v) |
| secure (v) | ATTACH (v), SAFETY (v) |
| shall / should (v) | MUST (v) |
| since (conj) | BECAUSE (conj) |
| test (v) | TEST (n) |
| therefore (adv) | THUS (adv), AS A RESULT |

## Mental Models
- **三级裁决**：词在词典吗？批准（按义项/词性/词形用）→ 未批准（换替代）→ 都没有（查 TN/TV 类别，都不行就重构）。
- **列 4 是反面教材库**：学习新词时先看列 4，理解"普通技术英语"与 STE 的鸿沟。
- **help = 特例声明**：不加 help 的批准词按默认规则用；有 help 就必须读。

## Anti-patterns
- 用批准词时跳过列 2 的义项（拿普通英语义项用词）。
- 只看第一替代不看词性（跨词性替代必须重构句子）。
- 忽略 help 的语境/形式限制（SWALLOW 乱用、BE 造形式）。
- 期待词典给 technical names/verbs（须走类别判断）。

## Worked Example（未批准词条目解读：maintain）
```
maintain (v)  →  APPROVED: KEEP (v) / HOLD (v) / MAINTENANCE (n)
Non-STE: Maintain the fluid temperature at 70 °F.
     STE: KEEP THE FLUID TEMPERATURE AT 70 °F.
Non-STE: Turn the rotating tube 75 degrees. Then maintain the tube in this position.
     STE: TURN THE ROTATING TUBE 75 DEGREES. THEN HOLD THE TUBE IN THIS POSITION.
Non-STE: Maintain the fuel system.
     STE: DO MAINTENANCE ON THE FUEL SYSTEM.
```
同一个未批准动词按语境映射到三个不同批准词（含一个名词）——说明替代必须结合语境选择。

## Key Takeaways
1. 词典四列 = 词/词性、义项与替代、正例、反例；批准词大写、未批准词小写。
2. 审批词只能按给定词性、批准义项、批准词形使用。
3. help 四类（用法建议/含义受限/语境受限/形式提醒）必须遵守。
4. 高频错误表 30+ 条是快速自查清单（test v→TEST n、ensure→MAKE SURE、shall→MUST…）。
5. 词典不收 TN/TV/反义词；替代建议中的 (TN)/(TV) 提示该走技术词路径。

## Connects To
- **ch02 / ch03**：Rule 1.1–1.14 的用词规则全靠词典条目落地。
- **ch11**：Rule 9.1/9.2 的"重构"与"正确使用批准词"是词典读法的实践篇。
- **ch01**：词典定位（受控语言两部分之一）。
