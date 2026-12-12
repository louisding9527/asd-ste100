# 第 7 章：Section 5 —— 程序写作（Procedural writing）

**规则范围**：Rule 5.1 – 5.5（Section 5 – Procedural writing）

## 核心思想
程序文本五条铁律：**句 ≤20 词、一句一指令、祈使句、条件先行、note 只给信息**。程序是"照着做"的文本，指令必须无歧义、可独立执行。

## Rule 5.1 —— 每句最多 20 词
- 程序句上限 20 词；**警告（warning）、注意（caution）等安全指令同样适用**。
- 合法示例：`Install the three auxiliary screws (2) in the flange of the motor assembly (9).`（14 词）；CAUTION 长句正好 20 词。
- 超限就拆句——即使两个动作同时发生、不能拆成两个工步，也可以拆成两个句子：
```
Non-STE: Put preservation oil into the unit through the vent hole until the oil level is
         approximately 6 mm (0.24 inches) below the surface of the flange cover.   (25 words)
     STE: Put preservation oil into the unit through the vent hole.   (10 words)
          Continue until the oil level is approximately 6 mm (0.24 in) below the surface of
          the flange cover.   (16 words)
```
- 词数计算规则见 Section 8（Rule 8.4–8.7）。

## Rule 5.2 —— 一句一指令（同时动作除外）
- 一条指令一句；用数字/字母明示工步顺序；工步数量不限。
```
Non-STE: Set the TEST switch to the middle position and release the SHORT-CIRCUIT TEST switch.
     STE: A. Set the TEST switch to the middle position.
          B. Release the SHORT-CIRCUIT TEST switch.
```
- **允许合并**的情形——两个动作同时发生或天然成对：`Hold the panel in its open position and install the fastener.`；`Slowly extend the rod fully and make sure that it does not touch other parts.`；`Cut and remove the wire.`；`Remove and discard the seal.`
- 一个工步可含多句：动作同时发生，或结果紧随动作：`... Then, torque each of the four bolts (6) to 4.20 Nm.`；`Measure the leakage from the outlet port. The leakage must not be more than 0.5 cc/minute.`

## Rule 5.3 —— 指令用祈使句
- 正确：Set the switch to ON. / Remove the four bolts. / Increase the pressure to 60 psi.
- 非祈使结构会产生三种歧义：读者分不清该工步是"只是大概重要"、"已经做过"、还是"将来由别人做"：
```
Non-STE: The test can be continued.                     → STE: Continue the test.
Non-STE: Oil and grease are to be removed with a
         degreasing agent.                              → STE: Remove oil and grease with a degreasing agent.
```

## Rule 5.4 —— 条件先行，逗号分隔
- 工步仅在特定条件下执行时，**条件写在句首**，用逗号标明条件结束、指令开始：
```
Non-STE: Set the switch to NORMAL when the light comes on.
     STE: When the light comes on, set the switch to NORMAL.

Non-STE: Apply the primer when the surface is dry.
     STE: When the surface is dry, apply the primer.

Non-STE: Disconnect the constant speed drive (CSD) from the gearbox, if it does not operate correctly.
     STE: If the constant speed drive (CSD) does not operate correctly, disconnect it from the gearbox.
```
- **逗号位置改变句义**，两个对比句都语法正确但意思不同：
  - `If the CSD does not operate correctly, disconnect it from the gearbox.`（CSD 不正常时断开）
  - `If the CSD does not operate, correctly disconnect it from the gearbox.`（要正确地断开）

## Rule 5.5 —— note 只给信息，不给指令
- note 是描述性文本，只提供辅助信息，**不得含指令或要求**；句长上限 **25 词**：
  - `NOTE: The gyroscope will become stable after approximately 15 seconds.`
  - `NOTE: It is not necessary to remove the nameplate (33) from the flange (27).`
  - `NOTE: You can use equivalent alternatives for these items.`
- **不得用祈使句**——用了就成了工步指令：
```
Non-STE: NOTE: Make sure that the avionics ventilation system continues to operate correctly.
     STE: (This is not a note.) → (6) Make sure that the avionics ventilation system continues to operate correctly.
```
- **防损/防伤信息不得放 note**，必须写成安全指令：
```
Non-STE: NOTE: When you connect the lines, do not bend them too much. If you bend the lines
         too much, you can cause damage to them.
     STE: CAUTION: WHEN YOU CONNECT THE LINES, DO NOT BEND THEM TOO MUCH. IF YOU
         BEND THE LINES TOO MUCH, YOU CAN CAUSE DAMAGE TO THEM.
```
- **note 测试**：把程序里所有 note 遮住，读者仍能正确完成程序 → note 用法合格。若缺信息：把内容从 note 移出、写进工步、放到正确位置，重测直到合格。
- 使用范围：note 用于程序；描述性文本中仅当插图/表格需要时才可加 note。

## Mental Models
- **工步是原子单位**：一个工步=一件可验证的事；一句一条指令，编号即执行顺序。
- **条件先行**：读者先知道"何时做"，再知道"做什么"；逗号是分界。
- **note 是旁白不是剧本**：删除后主线不动——这条"盲测"是 note 是否越权的判据。
- **安全信息升级通道**：重要信息出现位置错误（note 里）→ 升级为工步或 CAUTION/WARNING。

## Anti-patterns
- 一句多条指令（TEST switch 反例）。
- 用陈述式/被动式代替祈使（The test can be continued）。
- 条件后置（Apply the primer when the surface is dry）。
- note 里写指令或安全信息（bend the lines / hatch 反例）。
- 依赖 note 才能完成程序。

## Worked Example（note → CAUTION 升级）
```
Non-STE: NOTE: Before closing the hatch, it is mandatory to ensure that no persons are in the
         crew rest compartment. When the hatch is closed, there is no airflow to the compartment
         and therefore there is a risk of suffocation.

     STE: WARNING: BEFORE YOU CLOSE THE HATCH, MAKE SURE THAT NO PERSONS ARE IN
         THE CREW REST COMPARTMENT. WHEN THE HATCH IS CLOSED, THERE IS NO
         AIRFLOW TO THE COMPARTMENT AND THERE IS A RISK OF SUFFOCATION.
```

## Key Takeaways
1. 程序句 ≤20 词，安全指令不例外（Rule 5.1）。
2. 一句一指令；同时动作才可合并；一个工步可含多句（Rule 5.2）。
3. 祈使句是程序句式的唯一选择（Rule 5.3）。
4. 条件先行 + 逗号分界；逗号位置影响句义（Rule 5.4）。
5. note 只给信息（≤25 词、无祈使句）；"删注测试"验证 note 合格性（Rule 5.5）。

## Connects To
- **ch06**：句子层规则（4.1–4.4）是本章的前置。
- **ch09**：安全指令（warning/caution）的写法细则在 Section 7。
- **ch10**：20/25 词上限的计算规则（8.4–8.7）在 Section 8。
- **ch05**：祈使句与主动语态要求来自 Rule 3.2、3.6。
