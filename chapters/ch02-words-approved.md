# 第 2 章：Section 1 用词规则（上）—— 批准词、词性、含义、词形、拼写

**规则范围**：Rule 1.1 – 1.4、1.14（Section 1 – Words）

## 核心思想
选词受三把锁约束：**词性（POS）、含义（meaning）、词形（form）必须与词典一致**；词典查不到的词要走"同义词映射"；拼写用美式英语。任何一把锁不符，不能"硬用"，要重写句子。

## 规则与要点
- **Rule 1.1 可用的词**：只有三类——词典批准词、technical names、technical verbs。（例：use 是批准动词；engine 是技术名称；ream 是技术动词。）
- **Rule 1.2 词性锁**：批准词只能按词典给的词性使用。
  - `test` 是批准名词、非动词：`Test the system for leaks.` ✗ → `Do the leak test of the system.` / `Do a test for leaks in the system.` ✓
  - `dim` 是批准形容词、非动词：`Dim the lights.` ✗ → `Set the lights to the dim position.` ✓
  - 少数词多词性（如 `clean` 既是批准动词又是批准形容词），由句中位置决定功能与含义。
  - **替换两步法**：词典给同词性替代词 → 逐词替换（word-for-word replacement），如 acceptable→permitted；词典只有不同词性的替代词 → 必须改句式，如 operable→`can operate`。
  - 想用的词不在词典：查普通英语词典，找出最接近的语义，再映射到 STE 词典中的批准同义词。
  - 替换后必须确认句义未变；变了就换另一种句式。
- **Rule 1.3 含义锁**：批准词只用词典给的批准含义（往往比普通英语更窄、更受限）。
  - `follow` 的批准含义是 "come after, go after"，**不是** "obey"：`Follow the safety instructions.` ✗ → `Obey the safety instructions.` ✓；但 `Do the instructions that follow:` 和 `Follow the green lights...` 合法。
- **Rule 1.4 词形锁**：只能用词典列出的批准词形。
  - 动词条目形如 `REMOVE (v), REMOVES, REMOVED, REMOVED`，对应四种用法：infinitive/imperative（(to) remove / remove）、present tense（removes）、simple past（removed）、past participle（removed，作形容词用）。过去分词常与过去式同形，故词典中列出两次。
  - 形容词给基本形，括号内给比较级/最高级：`SLOW (adj) (SLOWER, SLOWEST)`。用 more/most 构成比较级的形容词不列出，因为 more、most 本身是批准词。
- **Rule 1.14 拼写**：一律美式英语拼写（以词典为准）；只有其他官方技术出版物规范、style guide、合同等另有要求时才例外。
  - `fibre → fiber`、`colour → color`（含复合词 carbon-fiber-reinforced）。

## 关键概念
- **Part of speech（词性）**：名词/动词/形容词等，词典逐词指定。
- **Approved meaning（批准含义）**：词典限定的、可能窄于普通英语的含义。
- **Approved form（批准词形）**：词典明列的动词变位与形容词比较级形式。
- **Word-for-word replacement（逐词替换）**：同词性替代，只换词不改句。

## Mental Models
- **把词典当接口文档**：每个词有"签名"= 词性 + 含义 + 词形；只能按签名"调用"，越界即违规。
- **先判词性，再看含义**：词性不符时，解法是重写句子，而不是把词塞进错误槽位。
- **一词一义原则**：同义词被裁剪到只剩一个（start, not begin/commence/initiate），写作与阅读都无歧义。

## Anti-patterns
- **自由换词性**：把批准名词/形容词当动词用（test、dim 反例）。
- **用词典外含义**：拿普通英语义项理解批准词（follow = obey）。
- **自造词形**：发明词典未列的变位（-ing 形式的严格限制见 Rule 3.5，第 5 章）。
- **英式拼写**：colour、fibre 等。
- **替换不验义**：换了词但句义偏移，仍当作合法替换。

## Worked Example（两种替换路径）
```
① 同词性，逐词替换：
Non-STE: A value of 2 mm is acceptable.
     STE: A value of 2 mm is permitted.

② 跨词性，改句式：
Non-STE: Make sure that the valve is operable.
     STE: Make sure that the valve can operate.
```

## Key Takeaways
1. 可用词只有三类：批准词、technical names、technical verbs（Rule 1.1）。
2. 词性、含义、词形三把锁，任一不符 → 重写，不硬用（Rules 1.2–1.4）。
3. 替换词典外词：同词性直接换；不同词性就重构句子（Rule 1.2）。
4. 替换后必须复核句义（Rule 1.2）。
5. 拼写永远美式，除非官方指令例外（Rule 1.14）。

## Connects To
- **ch03**：Rule 1.5–1.13，technical names / technical verbs 的可归类范围与命名纪律。
- **ch05**：Rule 3.1–3.2 动词词形与时态，是 Rule 1.4 在动词上的展开。
- **ch12**：词典条目结构与词形表（word forms）的读法。
