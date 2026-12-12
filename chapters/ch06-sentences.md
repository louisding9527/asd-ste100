# 第 6 章：Section 4 —— 句子：短句、不省略、垂直列表、连接词

**规则范围**：Rule 4.1 – 4.4（Section 4 – Sentences）

## 核心思想
句子短而清晰、一句一个主题；**不靠省略与缩写求短**；复杂信息用垂直列表（vertical list）结构化；相关句子用连接词与指代衔接。

## Rule 4.1 —— 短而清晰的句子
- 程序：直接对读者下命令，一句话一个动作；长动作句拆成编号步骤：
```
Non-STE: To remove the cover assembly (9), first remove the four screws (10) that attach
         the cover (11) to the housing (12), and then, after taking the cover (11) off the
         housing (12), remove the preformed packing (13) and throw it away.
     STE: 1. Remove the cover assembly (9) as follows:
              A. Remove the four screws (10) that attach the cover (11) to the housing (12).
              B. Remove the cover (11) from the housing (12).
              C. Remove and discard the preformed packing (13).
```
- 描述：**每句只给一个主题**，后续句子渐进展开：
```
Non-STE: The side stay assembly has two folding toggles hinged together and attached with
         hinges between the main gear strut and the side stay bracket.
     STE: The side stay assembly has two folding toggles. The folding toggles are attached
          together with hinges. These toggles are also attached with hinges between the main
          gear strut and the side stay bracket.
```
- 拒绝抽象与模糊：`No leaks permitted.` ✗ → `Make sure that there are no leaks.` ✓；`Different temperatures will change the cure time.` ✗（抽象，没说怎么变）→ `When the temperature increases, the cure time will decrease.` ✓（最好再给出规定温度与时间数值）。

## Rule 4.2 —— 不省略、不缩写
| 违反 | 反例 → 正确写法 |
|---|---|
| 省名词 | `Can be a maximum of five inches long.` ✗ → `Cracks can have a maximum length of five inches.` |
| 省动词 | `Rotary switch to INPUT.` ✗ → `Set the rotary switch to INPUT.` |
| 省主语 | `If installed, remove the shims.` ✗ → `If shims are installed, remove them.` |
| 省主语（安全文本） | `WARNING: ... IF NOT, THIS CAN CAUSE INJURY TO PERSONS.` ✗ → `... A PRESSURIZED SYSTEM CAN CAUSE INJURY TO PERSONS.` |
| 省冠词 | `Remove the bolt and stop.` ✗（stop 是零件！）→ `Remove the bolt and the stop.` |
| 缩写形式 | `don't / isn't / aren't` ✗ → `do not / is not / are not` |

## Rule 4.3 —— 垂直列表（vertical list）
复杂列举（零件、文档、动作序列）一律竖排。八条格式规则：
1. 引导句以冒号（:）结尾；
2. 每项加编号/字母/符号（-、•、a、1；具体用哪种看出版物规范）；
3. 每项首字母大写；
4. 适用时给名词加冠词；
5. 完整句结尾加句号；
6. 非完整句**不**加句号；
7. 项尾**不得**加逗号或分号；
8. 最后一项末尾加句号。

用法示例：
- 零件表：`The wheel assembly has these parts:` + `- The tire ... - The hub.`
- 文档表：`The report must include:` + `• A completed REC-1 form ...`
- 程序拆分（RAT 例）：if 条件句 + (a)–(f) 步骤。
- 描述拆分（landing gear 例）：When… + (1)(2)(3) 现象句。

三个易错点：
- **安全提示不藏否定**：把 DO NOT 写进每一项（`- DO NOT PUT YOUR FEET ON THE APU LINE. - DO NOT USE THE APU LINE AS A HANDLE.`），而不是 `DO NOT:` 下面列肯定句。
- **项与引导句必须正确衔接**：`Do not use acetone for cleaning these parts after the repair:` 配的项有歧义 → 改写引导句 `After the repair, do not use acetone to clean:` 并重排项。
- **避免嵌套列表**：把内层（O-rings、seals）并入项内括号：`- The flange (2) (that includes the two O-rings (6) and the seals (7))`。

## Rule 4.4 —— 连接词与指代衔接
- 批准连接词：**and, but, then, thus**；连接短语：**as a result, at the same time** 等。
- 用法示例：`... And the glideslope path is at a constant angle...`；`... Thus, the power unit supplies currents to the indicator...`；`... As a result, the actuators are connected to the hydraulic return.`
- 指代衔接：代词与指示形容词也算连接手段——`This method will help you during the subsequent assembly procedures.`；安全例 `IF THE PROBES TOUCH, THEY CAN BECOME DEMAGNETIZED.`

## Mental Models
- **一句一主题**：句子既是语法单位也是信息单位；出现第二个主题就分句。
- **省略 = 歧义**：省掉的词让读者"填谜"；STE 用列表与连接词换可读性，不用省略换字数。
- **列表是排版接口**：冒号 + 编号 + 一致的缩进，引导句必须对每项都语法成立。

## Anti-patterns
- 长句堆叠（一个句子贯穿整个操作）。
- 电报体（省冠词/主语/动词：Turn shaft assembly；Rotary switch to INPUT）。
- 缩写形式（don't）。
- 列表项尾加逗号/分号、混用句号。
- 嵌套列表（第二层列表塞进第一层）。
- 安全列表中把否定放在引导句、项里却是肯定句。

## Worked Example（安全列表的否定写法）
```
Non-STE: CAUTION: WHEN YOU GET ACCESS TO THE REAR FUSELAGE THROUGH THE ACCESS
         PANEL, DO NOT:
              - PUT YOUR FEET ON THE APU LINE.
              - USE THE APU LINE AS A HANDLE.
     STE: CAUTION: WHEN YOU GET ACCESS TO THE REAR FUSELAGE THROUGH THE ACCESS
         PANEL:
              - DO NOT PUT YOUR FEET ON THE APU LINE.
              - DO NOT USE THE APU LINE AS A HANDLE.
```
每一项单独成立、可独立执行——读者漏读引导句也不会误解。

## Key Takeaways
1. 短句 + 一句一主题；程序给指令，描述渐进展开（Rule 4.1）。
2. 绝不省略名词/动词/主语/冠词，绝不缩写（Rule 4.2）。
3. 复杂列举竖排：冒号引导、每项独立、标点规则 8 条（Rule 4.3）。
4. and/but/then/thus + as a result/at the same time + 代词/指示词做衔接（Rule 4.4）。
5. 安全文本里，否定信息必须逐项出现（Rule 4.3）。

## Connects To
- **ch07 / ch08**：程序与描述写作的句子级规则在此奠定（20 词/25 词上限见 Section 5/6）。
- **ch10**：列表中标点与词数计算（Rule 8.4：列表里冒号=句号作用）。
- **ch04**：冠词规则（Rule 2.3）与 4.2 的"不省冠词"互相配合。
