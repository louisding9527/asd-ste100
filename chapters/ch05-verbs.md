# 第 5 章：Section 3 —— 动词：形式、时态、语态

**规则范围**：Rule 3.1 – 3.7（Section 3 – Verbs）

## 核心思想
动词只用词典批准的形式与六种结构；**-ing 基本禁用**（只留技术名称用途）；**程序文本必须主动语态**，描述文本尽量主动；**动作要用动词表达**，不用名词化。

## Rule 3.1 – 3.2 —— 只允许的动词形式与结构
- 词典给出每个批准动词的全部可用形式（如 `To decrease / Decrease / Decrease(s) / Decreased / Decreased`；`To give / Give / Give(s) / Gave / Given`）。
- 允许的结构只有六种：
  1. infinitive（(to) adjust）
  2. imperative（命令式：Adjust the linkage.）
  3. simple present（You/we/they adjust; It adjusts）
  4. simple past（adjusted）
  5. past participle as adjective（the adjusted linkage）
  6. future tense（will adjust）
- **禁止**：present perfect（have/has adjusted）、past perfect（had adjusted）、present/past progressive（is/was adjusting）以及一切其他复杂动词结构。

## Rule 3.3 —— 过去分词作形容词
- 两个合法位置：名词前（`the disconnected wires`）；to be / to become 之后（`The wires are disconnected.`）。
- 表达**状态（condition）**，不是被动语态。
- 词典未收的过去分词不可用；不规则动词的某些过去分词被明确禁作形容词（如 been——它只能属于复杂动词形式）。
- 词典中 `specified`、`permitted`、`completed`、`damaged` 等词性标为 `(adj)`，可直接当形容词用。

## Rule 3.4 —— 不用助动词造复杂结构
- `have + 过去分词` = 未批准时态：`The operator has adjusted the linkage.` ✗ → `The operator adjusted the linkage.` ✓
- **复杂被动句**（can/must/will/to be + be + 过去分词）一律改写：
```
Non-STE: The volume control can be adjusted.   → STE: You can adjust the volume control.
Non-STE: The temperature must be adjusted.     → STE: Adjust the temperature.
Non-STE: The sleeve will be adjusted.          → STE: You will adjust the sleeve.
Non-STE: The seat is to be installed before you install the cushion.
     STE: Before you install the cushion, install the seat.
```

## Rule 3.5 —— "-ing" 形式只作技术名称
- -ing 词在英语中可作动词、形容词、名词、长修饰串——歧义根源，故 STE 通常禁用。
```
Non-STE: When you are doing this procedure, obey all the safety precautions.
     STE: When you do this procedure, obey all the safety precautions.
```
- 复杂长句要拆成祈使步骤（原规范示例：把一段满是 wearing/opening/containing/using/observing/coming/suffering/breathing 的长句改写为 "Before you use dangerous materials, obey these precautions:" + 4 条编号步骤 + 一句条件后果）。
- 两个合法用途：
  - **作技术名称**（常见于程序标题）：Cleaning, Testing and Fault Isolation, Handling, Packaging, Shipping, Troubleshooting。
  - **作技术名称内修饰语**（描述功能的形容词）：air-conditioning system, degreasing agent, grinding wheel, polishing disc, sanding machine, switching relay, welding torch。
- 词典中带 -ing 的批准词极少，全部列举：名词 lighting, opening, routing, servicing；形容词 mating, missing, remaining；代词 something；介词 during。

## Rule 3.6 —— 主动语态
- **程序文本：只用主动语态；描述文本：尽量主动**。只有描述系统如何制造/运行的句子，确有必要时才用被动。
- **被动识别测试**：问 "by whom or by what?"（施动者）。句子能回答 → 被动。`by` 介词短语是强烈信号（但被动句不一定有 by 短语，如 `The dimensions are given in the table.`）。
- **被动转主动四法**：
  1. **施动者在句中** → 提到句首作主语：`The circuits are connected by a switching relay.` ✗ → `A switching relay connects the circuits.` ✓
  2. **不定式变动词**：`These values are used by the computer to calculate the energy consumption.` ✗ → `The computer calculates the energy consumption from these values.` ✓
  3. **程序文本改祈使**：`The test can be continued by the operator.` ✗ → `Continue the test.` ✓；`Oil and grease are to be removed with a degreasing agent.` ✗ → `Remove oil and grease with a degreasing agent.` ✓
  4. **无施动者** → 补主语 `you`（读者是施动者）或 `we`（公司是施动者）：`On the ground, the valve can be opened with the override handle.` ✗ → `...you can open the valve...` ✓；`Additives are not used in this product.` ✗ → `We do not use additives in this product.` / `This product does not contain additives.` ✓

## Rule 3.7 —— 动作要用动词
- 名词化让动作变抽象；动词更清楚：`The ohmmeter gives an indication of 450 ohms.` ✗ → `The ohmmeter shows 450 ohms.` ✓
- 一句多动作要拆开：
```
Non-STE: Make sure that the 600 Hz tone is audible when the GPW GND ACT switch is pushed.
     STE: (a) Push the GPW GND ACT switch.
          (b) Make sure that you can hear the 600 Hz tone at the same time.
```
- 词典未批准为动词的词不得当动词用：`Check the laptop battery.` ✗ → `Do a check of the laptop battery.` ✓（check 是批准名词）。

## Mental Models
- **时态白名单**：infinitive / imperative / simple present / simple past / past participle(adj) / will + 动词——白名单之外一律禁用。
- **状态 vs 动作**：`are disconnected` 描述状态（合法）；`is being adjusted` 描述进行中的动作（非法）。
- **-ing 三问**：是技术名称吗？是技术名称里的修饰语吗？是词典那 8 个批准 -ing 词之一吗？都不是就不能用。
- **施动者测试**：写被动前先问"谁做的？"——答得出就把它放句首；答不出就用 you/we 或改祈使。

## Anti-patterns
- 用完成时/进行时（has adjusted、is adjusting）。
- 复杂被动堆叠（can be adjusted、is to be installed）。
- -ing 作谓语或修饰（When you are doing…）。
- 程序里的被动句。
- 名词化动作（gives an indication of）。
- 把未批准为动词的词直接当动词（Test the system 中的 test）。

## Worked Example（被动 → 主动四法连用）
```
① The circuits are connected by a switching relay.
   → A switching relay connects the circuits.                    (法 1：施动者作主语)
② These values are used by the computer to calculate the energy consumption.
   → The computer calculates the energy consumption from these values.   (法 2：不定式变动词)
③ The test can be continued by the operator. → Continue the test.       (法 3：改祈使)
④ Additives are not used in this product. → We do not use additives in this product.
                                         → This product does not contain additives.
                                                              (法 4：you/we 补主语)
```

## Key Takeaways
1. 动词形式与结构有白名单（Rule 3.1–3.2）；完成时、进行时、复杂被动全部禁止。
2. 过去分词只作形容词、只表状态（Rule 3.3）。
3. -ing 只活在技术名称里（Rule 3.5）。
4. 程序零被动，描述尽量主动；四步转换法随身带（Rule 3.6）。
5. 动作优先用动词；多动作拆成编号步骤（Rule 3.7）。

## Connects To
- **ch02**：Rule 1.4 词形锁是本章动词规则的用词基础。
- **ch06 / ch07 / ch08**：句式、程序与描述写作大量依赖本章的时态/语态约束。
- **ch10**：祈使句词数计算（Rule 8.6）与程序句子长度（Rule 5.1）配套。
