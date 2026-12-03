---
title: EEE104 Lecture 20 期末总复习
tags: [EEE104, 复习, 期末, Lecture20, 新增]
course: EEE104 Digital Electronics (I)
---

# Lecture 20 · 期末总复习
# A Revision Class ⭐ 新增

> 课件：Lecture20g.pdf ｜ 讲师：Dr. Ming Xu & Dr. Jiangmin Gu ｜ 索引：[[00 EEE104 期末复习总览]]
> 本讲是**整门课的复习课（Revision Class）**：按主题串讲全部考点，并为每个主题总结了 **Pitfalls（易错点）**。建议考前按本讲脉络 + 各讲笔记（链接见各节）过一遍。

**本节要点 In this session**：数制与码制 → 逻辑门 → 布尔代数 → 组合逻辑（K-map、译码器、MUX）→ 时序逻辑（锁存器、触发器、计数器、移位寄存器）。

---

## 1. 数制与码制 Number Systems & Codes

### 1.1 二进制数 Binary Numbers
- **加权结构 weighting structure**：二进制转十进制 = **把所有为 1 的位的权值相加**（sum the weights of all bits that are 1）。
- 详见 [[Lecture 02 二进制数与转换运算]]。

### 1.2 十进制转二进制 Decimal-to-Binary Conversion
1. **权值求和法 sum-of-weights method**；
2. 整数：**重复除 2 取余** repeated division-by-2；
3. 小数：**重复乘 2 取整** repeated multiplication by 2。

### 1.3 十六进制与 BCD Hexadecimal and BCD
- 一个 BCD 数字取值范围 **0000 ~ 1001**；
- **BCD 加法规则**：若 4 位和 **大于 9** 或**产生进位**，则在和中 **加 6（0110）**。
- 详见 [[Lecture 03 反码补码·十六进制与BCD]]。

### 1.4 有符号数 Signed Numbers
- **2 的补码系统**：正数用原码表示；负数 = 对应正数的 2 的补码（取反 +1）；
- **符号位的权值是负的**（The weight of the sign bit is negative）；
- 二进制加法中，**丢弃最后的进位位**（discard any final carry bit）。
- 详见 [[Lecture 04 有符号数与运算]]。

### ⚠️ 数制 Pitfalls（课件总结）
- BCD 加法**忘记加 0110**；
- BCD 加法中 **0110 加了不止一次**；
- 有符号数加法**忘记丢弃结果中的进位（符号位进位）**；
- 只写最终结果、**缺少解题过程**（考试要步骤分！）；
- 二进制加法时**先做十进制加法再把结果转回二进制**（方法错误）；
- 求 2 的补码时**忘记 +1**。

---

## 2. 逻辑门 Logic Gates

六种基本门（详见 [[Lecture 05 逻辑门]]）：

| 门 Gate | 逻辑式 Expression |
|---|---|
| 1. 反相器 Inverter | $X = \overline{A}$ |
| 2. 与门 AND | $X = AB$ |
| 3. 或门 OR | $X = A + B$ |
| 4. 与非门 NAND | $X = \overline{AB}$ |
| 5. 或非门 NOR | $X = \overline{A+B}$ |
| 6. 异或门 XOR | $X = A \oplus B$ |

### ⚠️ 逻辑门 Pitfalls
- **混淆 AND 与 OR 的逻辑符号**；
- 画出了**不存在的逻辑门**（没有这样的门）；
- 画电路波形时：**忘记画输入波形**；**忘记用虚线对齐**输入与输出的对应关系。

---

## 3. 布尔代数 Boolean Algebra

### 3.1 定律与规则 Laws and Rules
- 布尔代数的基本定律（L1、L2、L3 等）见 [[Lecture 07 布尔代数]]。

### 3.2 德摩根定理 DeMorgan's Theorems
> **"Break the bar, change the sign"（拆掉长横线，改变符号）**

$$\overline{XY} = \overline{X} + \overline{Y}$$
$$\overline{X + Y} = \overline{X}\,\overline{Y}$$

### 3.3 布尔表达式术语 Boolean Expressions
- **literal 字面量**：一个变量或其反（a variable or its complement）；
- **product term 乘积项**：字面量的乘积（the product of literals）；
- **sum term 和项**：字面量的和（the sum of literals）；
- **SOP 积之和**：乘积项的和（sum of product terms）；
- **POS 和之积**：和项的乘积（product of sum terms）。
- 详见 [[Lecture 09 SOP与POS标准形式]]。

---

## 4. 卡诺图 Karnaugh Map（SOP 化简）

### 4.1 圈 1 的规则 Grouping the 1s
- 目标：**组越大越好、组数越少越好**（maximize the size of groups, minimize the number of groups）；
- 每组可包含 **1、2、4、8 或 16 个相邻格**；
- 每个 1 必须**至少包含在一个组里**（可重复圈）；
- 变量取值按**相邻顺序**排列（00, 01, 11, 10）。
- 详见 [[Lecture 10 卡诺图化简]]。

### 4.2 写出最小 SOP Determine the Minimum SOP
1. 若一个变量在组内**既以原变量又以反变量出现** → 该变量**被消去**；
2. 组内**所有格取值相同的变量保留**：取 1 → 写原变量；取 0 → 写反变量。

### 4.3 无关项 Don't cares
1. 若无关项 X **有助于扩大 1 的组** → 当作 1；
2. 若**无助于扩大组** → 当作 0。

### ⚠️ 卡诺图 Pitfalls
- 变量取值必须按 **00, 01, 11, 10** 排序（不能 00,01,10,11）；
- 变量标识按**字母序**或 **MSB→LSB** 排列，如 AB/C、WX/YZ、Q2Q1/Q0；
- 1 的组**没有圈到最大**——忘记**回绕相邻性（wrap-around adjacency）**；
- **不会用无关项**：圈 1 时把 X 忽略了；
- 对 **POS 的卡诺图**不熟悉（圈 0）。

---

## 5. 译码器与数据选择器 Decoders & Multiplexers

### 5.1 译码器 Decoders
- 用于**检测一组特定的输入位组合（码）**，如 74HC 系列中 **7 的输出在输入 0111 时有效（active-LOW）**；
- **使能时 enabled**：4 线—16 线译码器**只有一个输出有效**；BCD—七段译码器可**同时有多个输出有效**（点亮多个段）；
- **禁止时 disabled**：**没有输出有效**。
- 详见 [[Lecture 12 译码编码与数据选择（教材补充）]]。

### 5.2 数据选择器 Multiplexers (MUX)
- MUX 又叫 **data selector**：从**多个数据输入中选一个**输出；
- **数据选择输入 data select inputs** 决定哪一个数据输入被切换到输出线上。

---

## 6. 锁存器与触发器 Latches & Flip-Flops

- **S-R 锁存器**：高有效/低有效两种，禁止 S=R=1（低有效时禁止 /S=/R=0）——详见 [[Lecture 13 锁存器]]；
- **边沿触发触发器**（S-R / D / J-K，异步 PRE/CLR）——详见 [[Lecture 14 边沿触发器]]。

---

## 7. 计数器 Counters

### 7.1 异步二进制计数器 Asynchronous Binary Counters
- 所有触发器的 **J 和 K 都接 HIGH**；
- 除第一个触发器外，每个触发器由**前一级的输出**提供时钟——**负边沿触发**用 Q 输出；
- 若为**正边沿触发**，则由前一级的**互补输出（Q̄）**提供时钟。
- 截断序列 truncation：在合适的状态**清零和/或置位**；
  - **decade 计数器**：一旦出现状态 **1010**（这是 10，**不是 9**！），译码器就把计数器复位。
- 详见 [[Lecture 15 异步计数器]]。

### 7.2 同步二进制计数器 Synchronous Binary Counters
- **所有触发器共用同一个 CLK**；
- 每个触发器的 J、K 通常是**输出的译码结果**。
- IC 级联：**第一个计数器的 CTEN 接 HIGH**；其余计数器的 CTEN 接**前一级的 TC（terminal count）**输出。
- 截断序列：**译码终值 TC 后清零**，如 divide-by-6 计数器：
  - **CLR 同步** → 译码 **TC**（终值本身）；
  - **CLR 异步** → 译码 **TC + 1**（终值加 1）；
- 也可在 TC 处**装载初始计数值**（loading an initial count）实现截断（divide-by-6）。
- 详见 [[Lecture 16 同步计数器]]、[[Lecture 17 级联计数器·译码与应用]]。

### 7.3 时序电路分析 Analysis of a Sequential Circuit（三步法）
1. **Step 1**：由输出 Q2Q1Q0 确定各触发器的 J、K（或 D）输入；
2. **Step 2**：由 J、K（或 D）输入与当前输出 Q2Q1Q0，确定**新输出**；
3. **Step 3**：回到 Step 1（循环迭代得出状态序列）。

---

## 8. 移位寄存器 Shift Registers

- 移位寄存器 = 一组**级联的触发器**，存储并移动数据；
- 类型：**SISO（串入串出）/ SIPO（串入并出）/ PISO（并入串出）/ PIPO（并入并出）**；
  - 每级触发器取**前一级的旧值**（Each FF takes the old value of preceding FF）；
  - **PIPO** = 一组共用同一时钟的独立触发器。
- 详见 [[Lecture 18 移位寄存器]]、[[Lecture 19 双向移位寄存器与移位计数器]]。

### 8.1 Johnson 计数器 Johnson Counter
- **最后一级的互补输出（Q̄）接回**串行输入；
- 计数器**先被 1 填满、再被 0 填满**（fills up with 1s first, then with 0s）；
- n 级 Johnson 计数器有 **2n 个状态**。

---

## 9. 考前自测 Checklist

**数制**
- [ ] 二进制↔十进制（权值求和 / 除 2 取余、乘 2 取整）
- [ ] BCD 加法：和 >9 或进位 → 加 0110（且只加一次）
- [ ] 2 的补码：取反 **+1**；符号位权为负；加法**丢弃最后进位**

**逻辑门与布尔代数**
- [ ] 六种基本门的符号与表达式（AND/OR/NAND/NOR/XOR/NOT）
- [ ] DeMorgan：拆横线、变符号：$\overline{XY}=\overline{X}+\overline{Y}$，$\overline{X+Y}=\overline{X}\,\overline{Y}$
- [ ] literal / product term / sum term / SOP / POS 的定义

**组合逻辑**
- [ ] K-map：00,01,11,10 相邻序；圈 1 最大最少的组；**回绕相邻**
- [ ] 无关项：有助于扩组当 1，否则当 0
- [ ] 译码器：使能时 4-16 仅一个输出有效；禁止时无输出有效
- [ ] MUX：数据选择输入决定输出哪个数据输入

**时序逻辑**
- [ ] S-R 锁存器 / 边沿触发器的动作与波形
- [ ] 异步计数器：J=K=HIGH；负沿用 Q、正沿用 Q̄ 作下一级时钟；decade 在 **1010** 复位
- [ ] 同步计数器：同 CLK；级联 CTEN←TC；截断：同步 CLR 译码 TC、异步 CLR 译码 TC+1，或装载初值
- [ ] 时序电路分析三步法：Q→JK/D→新输出→循环
- [ ] 移位寄存器四种类型；Johnson 计数器 Q̄ 反馈、2n 状态
