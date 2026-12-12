# 第 4 章：Section 2 —— Noun clusters（名词簇）与冠词

**规则范围**：Rule 2.1 – 2.3（Section 2 – Noun clusters）

## 核心思想
**名词簇不超过 3 个词**；超长技术名称先写全称再化简（短名或连字符）；名词前该用冠词就用冠词。词簇越长，词间关系越不唯一，歧义越大——尤其对非母语读者（部分语言中主词在词簇开头，更易误导）。

## 关键概念
- **Noun cluster（名词簇）**：由多个名词/形容词构成、在句子里充当主语或宾语、整体相当于一个词性的词串。
- **Main noun / head（主词）**：名词簇的核心，**通常是最后一个词**。
- **词数算法**：冠词（the, a, an）与介词（of, on, in, for）**不计入**名词簇词数。

## Rule 2.1 —— 名词簇 ≤ 3 词
- 反例：`Runway light connection resistance calibration`（5 词）——读者要看懂四个修饰词才到主词 calibration，且 runway 与 calibration 的关系不明。
- **拆解手段**：用介词短语或从句还原关系。
```
Non-STE: Runway light connection resistance calibration.
     STE: Calibration of the resistance of the runway light connection.

Non-STE: Install the forward turbine overheat thermocouple terminal tags.
     STE: Install the terminal tags on the forward overheat thermocouple of the turbine.

Non-STE: Remove the engine transmission housing attachment bolts.
     STE: Remove the bolts that attach the transmission housing to the engine.

Non-STE: Adjust to obtain door operating rod alignment with the attachment point.
     STE: Adjust the door operating rod until it aligns with the attachment point.
```

## Rule 2.2 —— 超过 3 词的技术名称
先写全称，再用两种手段之一化简：
1. **给更短的名字**：首次出现写全称（必要时加解释），后文用短名或官方批准缩写。
   - 解说式短名："engage the ramp service door safety connector pin (the pin that holds the ramp service door, referred to in this procedure as the 'safety connector pin')"——之后用三词的 safety connector pin。
   - 缩写式：`The Main Fuel Metering Unit (MFMU)...` 首现全称+缩写，后文只用 MFMU（同理 MECU、DB、MEFP、DECU）。
2. **用连字符把"作为一个单元使用"的词连起来**：`cutoff-switch power connection`、`lavatory rapid-decompression device`。
   - 只连真正相关的词；不确定关联时，宁可走"全称+短名/缩写"路线。
   - 公司命名中自带的连字符**不得改动**。
   - **不得连超 3 词的组**：`Main-gear-door-retraction-winch handle` ✗ → `Main-gear-door retraction-winch handle` ✓。

## Rule 2.3 —— 冠词与指示形容词
- 名词/名词簇前该加 the / a / an 或 this / these / that / those，不能为省字省略：
```
Non-STE: Turn shaft assembly.                          → STE: Turn the shaft assembly.
Non-STE: Data module tells you how to operate unit.    → STE: This data module tells you how to operate the unit.
```
- **四种细则**：
  1. 泛指陈述不用冠词：`Solvents can cause damage to paint.` ✓
  2. 短句里所有名词都加冠词更清楚：`Install the nuts (2) and the bolts (3).` ✓
  3. 长串列举不重复冠词：`Discard the O-rings (3), gaskets (4), seals (7), and washers (9).` ✓
  4. 名词后紧跟字母数字标识时用零冠词：`Tag circuit breaker 36L7.` ✓（`Tag the circuit breaker 36L7.` ✗）

## Mental Models
- **主词在尾**：读词簇从最后一个词往回拆；写词簇时问"读者能否唯一确定修饰关系"。
- **超长名称 = 首现全称 + 后文代号**：与工程图纸/IPC 的习惯一致（index number、approved abbreviation 都是代号资源）。
- **冠词是路标**：它标出名词起点；省略冠词省不了多少字，却增加歧义。

## Anti-patterns
- 写 4 词以上的名词簇不拆（尤其科技复合词习惯的堆叠）。
- 把不相关的词用连字符硬连（改变含义）。
- 全词串连字符化（>3 词一组）。
- 改动公司命名里现有的连字符。
- 为求简洁省冠词（Turn shaft assembly）。

## Worked Example（缩写法）
```
The Main Fuel Metering Unit (MFMU) is an aluminum alloy unit that includes a
Main Engine Control Unit (MECU) and a Distribution Block (DB). The MFMU is
installed in the engine bypass duct and operates in the engine fuel system. ...
The Digital Engine Control Unit (DECU) sends electrical signals to operate the MFMU.
```
要点：官方技术名称首次出现写全称并附缩写；后文一律用批准缩写。若名称非官方来源，则在首现处补一句解释再启用短名。

## Key Takeaways
1. 名词簇上限 3 词；冠词与介词不计数（Rule 2.1）。
2. 拆簇工具：介词（of/on/in/for）与从句（that attach… / until it aligns…）（Rule 2.1）。
3. 长技术名称处理顺序：全称首现 → 短名或官方缩写；连字符只连"同一单元"的词且 ≤3 词一组（Rule 2.2）。
4. 冠词不给主语"瘦身"让路；泛指、长列举、字母数字标识是三个明确例外（Rule 2.3）。

## Connects To
- **ch03**：技术名称常以长词簇形式出现，Rule 1.9 的"短而通用"在此有操作细节。
- **ch10**：连字符属标点规则（Rule 8.2、8.7），词数计算规则（8.4–8.7）也影响词簇计数。
- **ch05**：动词形式（-ing 只作技术名称/修饰语，Rule 3.5）与词簇相关。
