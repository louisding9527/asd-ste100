# 第 11 章：Section 9 —— 写作实践：句式重构、批准词用法、风格一致

**规则范围**：Rule 9.1 – 9.4（Section 9 – Writing practices）+ 6 条 General Recommendations（GR，建议非规则）

## 核心思想
逐词替换不够时**重构句子**；批准词要**查义项、验词性**地用；全文**术语与措辞保持一致**；GR 六条防典型错误（that 不省、with 防歧义、代词慎用、this 指代、false friends、拉丁缩写）。

## Rule 9.1 —— 逐词替换不够时用不同句式
四种必须重构的情形：
1. **语法结构必须改**：`The oil level on the sight gauge must be visible during the test.` ✗ → `During the test, make sure that you can see the oil level on the sight gauge.` ✓（see 替换 visible，但 must be 要变 make sure that you can）；`Cycle the unit twice...` ✗ → `Operate the unit for two cycles...` ✓（批准名词 cycle 替换动词）。
2. **逐词替换产生无意义结果**：uncertain 非词典词 → 不许写 `cannot be sure / cannot be known`（不是好英语）→ `Without this modification, it is possible that the service life of this unit will be shorter than usual.` ✓
3. **替代词改变含义**：just → 替代词 immediately 在"轻压"语境会变义 → 用 `Only apply very light pressure to the surface.` ✓
4. **要替换的词不在词典**：incidence 无条目 → presence 也不批准（建议替代是 be）→ 改写 `Water in fuel is dangerous.` ✓
- **方法论两问**："这个词在语境里是什么意思？""读者必须做什么动作？"——deactivate 例：替代词 disconnect/stop/isolate 都不贴切，正确答案是把结果写出来：`lock the air inlet valve in the fully open position`。
- **大重构示例（crack 表）**：原句有 5 个问题（未批准词、被动 are detected、24 词、缺冠词、非祈使）→ 逐步替换 → 仍 21 词且与表格重复 → 最终把指令并入表头：`If you find cracks, refer to the table that follows:` + 表头 `If the crack is of this length / Do the repair before`。原则：**读者立刻理解每一句**。

## Rule 9.2 —— 正确使用批准词
- **查义项（受限含义）**：
  - wear：批准义 = "因摩擦受损"（不是"穿"）→ `Use (or put on) protective clothing.`
  - extend：批准义 = "尺寸/范围增加" → `This regulation is applicable to all units.`
  - goes down：仅描述物理移动 → `When the pressure decreases...`；go through 仅物理穿过 → `the temperature of the probe increased to more than 500 degrees C`（不是 went through）
  - see：仅"眼睛看" → `Move the tube to make sure that the inner connection is tight.`
  - turn：仅"绕轴转动" → `The color of the indicator changes to green.`
  - above/below：仅物理位置，不表数值界限 → `Do not let the pressure become less than (or more than) 20 psi.`
- **验词性**：work 是批准名词非动词 → `When you do work with cleaning agents...`；help 是批准动词非名词 → `with the aid of a second person`；damage 是批准名词非动词 → `cause damage to the sleeve`。
- 少量词批准为多词性多义（如 flush：动词"冲洗管道"/形容词"表面齐平"），靠句中位置与语境区分。

## Rule 9.3 —— 不做短语动词（phrasal verbs）
- 动+介词合成新义＝歧义源（put out the cat vs put out the fire）：
```
Non-STE: After you put out the fire, close the valve...   → STE: After you extinguish the fire, ...
Non-STE: This compound can give off poisonous fumes.      → STE: This compound can release poisonous fumes.
```
- 词典通常不会把短语动词列为"未批准"——要自己警觉；重写结果仍须是好的标准英语。

## Rule 9.4 —— 措辞风格一致
- 同一类工步永远同一措辞：润滑步骤要么全用 `Lubricate the XX bolts with oil.` 要么全用 `Apply a small quantity of oil to the threads of the XX bolts.`；紧固统一 `torque`；部件名统一（不得 main body / body / body assembly 三样混用）。
- 程序：读者逐条执行，相同措辞让他瞬间识别该做什么；描述：一致性让全文易读易记。

## GR 六条（建议，非规则）
- **GR-1 "that" 不省**：`Make sure that the valve is open.`（防止主句/从句边界模糊，也利于翻译）。
- **GR-2 "with" 防歧义**：with 有三个批准含义（关联/帮助共享/工具），`Install the panel with the green fasteners.` 有三种读法——写完重读检查：`Lift the aircraft... (passenger weight included.)`；`When you apply hydraulic pressure, make sure that the lever does not touch the stop (1).`（条件前置）；`Seal the opening. To do that, use tool TS9867.`（动作动词保持 seal）。
- **GR-3 代词**：只用词典批准的代词（she/he 不可用）；可能指多个名词就还原为名词（`...the pins can become damaged. / the seats... / the pins and seats...`）。
- **GR-4 "this" 指代明确**：`Make sure that the cover is not locked. If the cover is locked, this can cause damage to the probe.`；crocus cloth 例——重述语境替代 `If you do this`。
- **GR-5 False friends（假朋友）**：形似母语词而义不同（disposition ≠ 指令）→ `obey the manufacturer's instructions`。
- **GR-6 拉丁缩写**：不用 e.g. / i.e. / etc. → `for example, ...`；常可直接省略列表尾部。

## Mental Models
- **"读者要做什么"优先于"词怎么换"**：重构的目标是让动作明确，不是找到一一对应的替换词。
- **一词一义一性**：用批准词前先核对义项与词性——这是 Rule 1.2/1.3 在实践中的复核动作。
- **风格即模板**：重复工步复用语块；对读者而言，"见过就懂"比"每次新鲜"更安全。

## Anti-patterns
- 逐词替换后句子无意义或意图变形（cannot be sure；just→immediately）。
- 用批准词的非批准义项（see=明白、go through=达到、above=超限）。
- 短语动词（put out / give off）。
- 同类工步措辞漂移（lubricate/apply 交替、部件多名混用）。
- 用 GR 禁区：省 that、带歧义 with、指代不明的 this、e.g./etc.。

## Worked Example（deactivate 的重构决策）
```
Non-STE: If the air intake flap has failed, deactivate air inlet valve.
     STE: If the air intake flap is not serviceable, lock the air inlet valve in the fully open position.
     NOT:  ...disconnect (or stop, or isolate) the air inlet valve.
```
决策链：deactivate 未批准 → 词典给 disconnect/stop/isolate → 逐一验证语境（disconnect 技术错误、stop/isolate 无意义）→ 回到问题"读者必须做什么" → 写出具体动作。

## Key Takeaways
1. 四种重构情形 + 两问法（意思？动作？）——Rule 9.1 是 STE 写作的核心手艺。
2. 批准词使用前核对：义项（受限含义清单）+ 词性（work/damage/help 类陷阱）（Rule 9.2）。
3. 短语动词禁止；改写后仍须是好英语（Rule 9.3）。
4. 术语、措辞、句式全文一致（Rule 9.4）。
5. GR 六条是防错清单：that / with / 代词 / this / false friends / 拉丁缩写。

## Connects To
- **ch02**：Rule 1.2/1.3 词性锁与含义锁的展开实践。
- **ch05 / ch07**：主动语态、祈使句在重构中的具体应用案例。
- **ch12**：批准词的"approved meaning"列与未批准词条目的读法。
