# 第 9 章：Section 7 —— 安全指令（Safety instructions）

**规则范围**：Rule 7.1 – 7.3（Section 7 – Safety instructions）

## 核心思想
安全指令三步走：**标等级（warning/caution）→ 命令或条件开头 → 解释具体风险**。风险分析决定用词；命令先行让人知道怎么做；说清后果让人记得住。

## 定义（与航空航天/国防出版物规范一致）
- **WARNING（警告）**：有人员**伤害或死亡**风险。
- **CAUTION（注意）**：有**物品损坏**风险。
- 其他行业可用别的词（danger、attention、notice）或图形符号，但内容必须遵守 Rule 7.1–7.3 的原则。参考标准：ISO 45001（职业健康安全）、ANSI Z535（1–6 分册）、ISO 3864（1–4 部分）。

## Rule 7.1 —— 用词标示风险等级
- 先做**准确的风险分析**，再决定用词：
  - 人员伤害/死亡风险 → **warning**；
  - 机器/工具/设备损坏风险 → **caution**；
  - 两级风险同时存在 → **warning**（就高不就低）。
- 等级错判反例：把"氧气混油会爆炸"写成 CAUTION 且表述抽象：
```
Non-STE: CAUTION: EXTREME CLEANLINESS OF OXYGEN TUBES IS IMPERATIVE.
     STE: WARNING: MAKE SURE THAT THE OXYGEN TUBES ARE FULLY CLEAN. OXYGEN AND OIL OR
          GREASE MAKE AN EXPLOSIVE MIXTURE. AN EXPLOSION CAN CAUSE INJURY OR DEATH
          TO PERSONNEL.
```
- 改写后不仅等级正确，还用 explosion / injury / death 等具体词替代抽象陈述。
- 注：官方示例全文大写，但 STE **不管格式**（大小写体例依出版物规范）。

## Rule 7.2 —— 命令或条件开头
- 安全指令以**清晰简单的命令**（如 DO NOT SWALLOW THE SOLVENT.）或**条件**（如 WHEN YOU ASSEMBLE THE UNIT / WHILE YOU USE THE SPRAY PAINT）开头。读者必须先知道"做什么/何时注意"。
```
WARNING: DO NOT SWALLOW THE SOLVENT. ALWAYS MAKE SURE THAT YOU KNOW THE SAFETY
         PRECAUTIONS AND FIRST AID INSTRUCTIONS FOR SOLVENTS. SOLVENTS ARE
         POISONOUS AND CAN CAUSE INJURY OR DEATH TO PERSONNEL.

CAUTION: WHEN YOU ASSEMBLE THE UNIT, DO NOT LET THE PARTS FALL. IF THEY FALL,
         PERMANENT DAMAGE TO THE PARTS CAN OCCUR.
```

## Rule 7.3 —— 解释具体风险或后果
- 尽量告诉读者"不遵守会发生什么"。危险写得具体，执行者才会真正小心：
  - `...SOLVENTS ARE POISONOUS AND CAN CAUSE INJURY OR DEATH TO PERSONNEL.`
  - `...THESE CLEANING AGENTS CAN CAUSE CORROSION.`
  - `...THE SPRAY PAINT CAN CAUSE INJURY TO YOUR EYES.`
  - `...IF THEY FALL, PERMANENT DAMAGE TO THE PARTS CAN OCCUR.`

## Mental Models
- **安全指令三段式**：等级词 → 命令/条件 → 后果解释。缺任何一段都不合格。
- **就高原则**：伤害与损坏风险并存时按 warning 处理。
- **具体即威慑**：抽象陈述（EXTREME CLEANLINESS IS IMPERATIVE）没有行为指向；写清"爆炸/中毒/失明"才有。
- **格式归出版物规范**：STE 只管语言内容与三段式结构。

## Anti-patterns
- 风险等级错（有伤亡风险却用 caution）。
- 抽象陈述代替指令（is imperative / must be careful 之类无动作句）。
- 先讲原理再讲动作（命令/条件必须开头）。
- 只给命令，不说后果（Rule 7.3 缺失——读者无法评估严重性）。
- 把防损/防伤信息写成 NOTE（见 Rule 5.5，必须转为 CAUTION/WARNING）。

## Worked Example（升级为 WARNING 的完整三段式）
```
Non-STE: NOTE: Before closing the hatch, it is mandatory to ensure that no persons are in the
         crew rest compartment. ... there is a risk of suffocation.

     STE: WARNING: BEFORE YOU CLOSE THE HATCH, MAKE SURE THAT NO PERSONS ARE IN THE
         CREW REST COMPARTMENT. WHEN THE HATCH IS CLOSED, THERE IS NO AIRFLOW TO
         THE COMPARTMENT AND THERE IS A RISK OF SUFFOCATION.
```
结构：等级（WARNING）→ 条件+命令（BEFORE YOU CLOSE..., MAKE SURE...）→ 后果（no airflow → risk of suffocation）。

## Key Takeaways
1. warning = 人伤/死亡；caution = 物损；并存用 warning（Rule 7.1）。
2. 命令或条件开头，让读者先知道动作（Rule 7.2）。
3. 必须解释具体风险/后果，用具体名词（explosion, corrosion, injury）（Rule 7.3）。
4. 安全指令同样受 20 词句长上限约束（Rule 5.1）。
5. 格式（大小写、符号）由出版物规范决定，STE 只定内容原则。

## Connects To
- **ch07**：程序句长与 note 限制（Rule 5.1、5.5）直接作用于安全指令文本。
- **ch06**：垂直列表在安全指令中的否定写法（Rule 4.3）。
- **ch05**：祈使句与主动语态（Rule 3.2、3.6）是命令式开头的基础。
