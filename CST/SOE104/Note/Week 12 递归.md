---
tags: [SOE104, 课程笔记]
week: 12
---

# Week 12 递归（Recursion）

> 讲师：Erick Purwanto ｜ 讲义：SOE104_2627_Lecture_12 Recursion.pdf
> 本周主题：**递归**——阶乘、握手问题、递归配方（Base Case + Recursive Step + Helper Method）、斐波那契、圣诞十二日、子序列。
> 提示：讲义末尾的 "Tasks of Week 12" 提到 Lab 12、Exercise 和 CW1 Week 12；Lab 12 讲义（SOE104_2627_Lab_12 Recursion.pdf）内容见下方「实验部分」。

## 一、学习目标（Learning Outcomes）

- **Recursion 递归**
  - Factorial 阶乘
  - Recursion God vs Recursive Calls（"递归之神"与递归调用过程）
  - Handshake Problem 握手问题
- **Recursion Recipe 递归配方**
  - Base Case 基本情况
  - Recursive Step 递归步骤
  - with Helper Method 配合辅助方法
- **更多例子**：Fibonacci 斐波那契数、The Twelve Days of Christmas 圣诞十二日、Subsequences 子序列

## 二、算法设计技术（背景）

- 递归是**算法设计的工具之一**；本讲是从"写代码"过渡到"解决问题"。
- 设计高效算法（将在后续 Algorithms and Data Structure 课程学习）：
  - **Divide-and-Conquer 分治** = Divide（分解）+ Delegate（委托，即递归）+ Combine（合并）
  - **Dynamic Programming 动态规划** = Recursion（递归）+ Memoization（记忆化）
- **旅行商问题（Travelling Salesman Problem, TSP）**：求访问全部 n 个城市的最短回路；暴力枚举所有回路共有 **n!** 种。

## 三、阶乘（Factorial）

### 3.1 定义

- 普通定义：fact(0) = 1；fact(n) = n · (n−1) · (n−2) ··· 3 · 2 · 1
- **递归定义**：
  - fact(0) = 1
  - fact(n) = fact(n−1) · n

### 3.2 课堂 Quiz

| Quiz | 题目 | 答案 |
|---|---|---|
| 1 | fact(4) = ? | **c) 24** |
| 2 | fact(5) = ? | **c) 120** |
| 3 | fact(n) = ? | **b) fact(n−1) × n** |

### 3.3 递归代码

```java
public static long fact(int n) {
    if (n == 0)
        return 1;              // base case 基本情况
    else
        return n * fact(n-1);  // recursive step 递归步骤
}
```

- 注意返回类型用 **long**：阶乘增长极快（13! 就超过 int 范围）。

## 四、Recursion God 与递归调用过程

### 4.1 Recursion God（"递归之神"）

> **信任递归调用**：写 fact(n) 时，假设 fact(n−1) 会"魔法般地"告诉你正确答案，你只需要处理"本层"的逻辑（n 与 fact(n−1) 相乘）。不要试图在脑中展开整个递归。

### 4.2 Inception（盗梦空间）类比

- 递归就像**梦中梦**：一层一层深入（dream no.1 → no.5），每深入一层相当于一次递归调用；
- 要返回现实世界，必须**逐层"kick"** 醒来——递归返回时也是逐层退出（unwind），把每层的结果带回上一层。

### 4.3 fact(5) 的调用轨迹

**深入阶段（递归调用逐层展开）：**

```text
fact(5)
  return 5 * fact(4)
              return 4 * fact(3)
                          return 3 * fact(2)
                                      return 2 * fact(1)
                                                  return 1 * fact(0)
                                                              return 1   ← 到达 base case
```

**回溯阶段（逐层返回计算结果）：**

```text
fact(0) = 1
fact(1) = 1 * 1   = 1
fact(2) = 2 * 1   = 2
fact(3) = 3 * 2   = 6
fact(4) = 4 * 6   = 24
fact(5) = 5 * 24  = 120
```

## 五、握手问题（The Handshake Problem）

- 问题：房间里有 n 个人，每两个人之间**恰好握一次手**，总握手次数 handshake(n) = ?

### 5.1 课堂 Quiz

| Quiz | 题目 | 答案 |
|---|---|---|
| 4 | 基本情况（base case）？ | **b) handshake(2) = 1** |
| 5 | 第三个人加入后？ | **b) handshake(3) = handshake(2) + 2** |

### 5.2 递归关系

- 第 n 个人加入时，与已有的 n−1 个人**各握一次手**，新增 n−1 次：
  - handshake(n) = handshake(n−1) + (n−1)
  - 第 4 个人加入：handshake(4) = handshake(3) + 3

### 5.3 补全代码

```java
public static int handshake(int n) {
    if (n == 2)                    // base case 基本情况
        return 1;
    else
        return handshake(n-1) + (n-1);  // recursive step：新来者与 n-1 人各握一次
}
```

## 六、递归配方（Recipe for Recursion）

> **前提**：问题能**约化为更小、更简单的同类子问题**（大问题的解依赖小实例的解）。

1. **Base Case（基本情况）**
   - 找到能**直接求解**的最简单实例；
2. **Recursive Step（递归步骤）**
   - 先试几个小例子，观察实例之间的**递归关系**；
   - 对一般的 n 归纳出公式，并**信任 Recursion God** 能解出更小的实例；
   - **确保一定能到达 base case**（参数每次递归都变小）。

## 七、斐波那契数（Fibonacci Number）

### 7.1 兔子繁殖问题（Rabbit Breeding Problem）

- 假设一对兔子用一个时间段成熟并繁殖，每对总生下一对（一公一母），永不死亡；求第 n 个时间段后有多少对兔子。

### 7.2 课堂 Quiz 6

- 斐波那契数的 base case 是？ **c) fibo(0) = 1 且 fibo(1) = 1**

> 注意本课程约定：fibo(0) = 1、fibo(1) = 1（有些教材写 0 和 1，做题以课件为准）。

### 7.3 补全代码

```java
public static int fibo(int n) {
    if (n == 0)
        return 1;               // base case 1
    if (n == 1)
        return 1;               // base case 2
    return fibo(n-1) + fibo(n-2);   // recursive step
}
```

## 八、圣诞十二日（The Twelve Days of Christmas）

- 第 n 天收到的礼物数是**三角数**：第 n 天礼物数 = 第 n−1 天礼物数 + n；
- 用递归计算：**第 n 天当天礼物数** 和 **前 n 天礼物总数**。

### 8.1 测试用例

| n | 第 n 天礼物数 | 前 n 天总数 |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 3 | 4 |
| 3 | 6 | 10 |
| 4 | 10 | 20 |
| 5 | 15 | 35 |
| 12 | 78 | 364 |
| 400 | 80200 | 10746800 |

### 8.2 递归写法思路

```java
// 第 n 天当天的礼物数：1 + 2 + ... + n（三角数）
public static int giftsOnDay(int n) {
    if (n == 1) return 1;                       // base case
    return giftsOnDay(n - 1) + n;               // recursive step
}

// 前 n 天的礼物总数
public static int totalGifts(int n) {
    if (n == 1) return 1;                       // base case
    return totalGifts(n - 1) + giftsOnDay(n);   // recursive step
}
```

## 九、子序列问题（Subsequences Problem）——带辅助方法的递归

- 问题：给定一个只含字母 A–Z / a–z 的单词，返回它的**所有子序列**（保持原字母顺序），用逗号分隔。
  - `subsequences("abc") → "abc,ab,bc,ac,a,b,c,"`
- 注意**末尾的逗号**：空串 "" 也是合法的子序列，它前面的逗号要保留。

### 9.1 为什么需要 Helper Method（辅助方法）

- 直接用 `subseq(String word)` 很难写；
- 引入辅助方法，**增加一个参数**（部分结果 partialSubseq），让递归调用更灵活：

```java
private static String subseqHelper(String partialSubseq, String word)
```

- 思路：用 word 的**首字母**逐步构建部分子序列：
  - 以 "abc" 为例，先决定**要不要首字母 a**：
    - 选 a：递归扩展 "a" + 所有 "bc" 的子序列；
    - 不选 a：递归扩展 "" + 所有 "bc" 的子序列。

### 9.2 完整代码

```java
// 对外的原始方法：不要忘记实现它！
public static String subseq(String word) {
    return subseqHelper("", word);
}

private static String subseqHelper(String partialSubseq, String word) {
    if (word.isEmpty())                              // base case：单词耗尽
        return partialSubseq;
    else                                             // recursive step：首字母选 / 不选
        return subseqHelper(partialSubseq + word.charAt(0), word.substring(1))
             + ","
             + subseqHelper(partialSubseq, word.substring(1));
}
```

### 9.3 Helper Method 注意事项

- **别忘了实现原始问题**：对外暴露 `subseq(word)`，内部调用 `subseqHelper("", word)`；
- helper 方法**可以同名**（与原始方法构成重载）；
- helper 方法用 **private 隐藏**，不要暴露给客户端。

## 十、实验部分（Lab 12 · Recursion）

> 讲义：SOE104_2627_Lab_12 Recursion.pdf。本周实验学习**用递归（含 helper 方法）解题**，两个任务都要求按 Lecture 12 的「递归配方」三步走：Base Case → Recursive Step → 论证 base case 一定能到达。
> 完成 Lab 12 Challenge 并通过 Learning Mall Quiz、经 TA 评估后才能离开。

### 10.1 Lab Exercise #12.1 — 求数组最小值 smallest（helper 方法）

- 目标：完成 helper 方法 **smallest**，接收两个参数：**整数数组 + 整数 start**；
- start 标记"剩余还没被考虑的数组部分"的起点（start 及其之后）。

**Activity 1 — Base Case**
- 提示：最简单的情况是**剩余数组只剩一个元素**，即 `start == array.length - 1`，此时直接返回 `array[start]`。

**Activity 2 — Recursive Step**
- 拿几个小数组、不同 start 值试算；
- 递归调用 `smallest(array, start + 1)`（更小的实例：少了一个元素）；
- 用递归调用的结果与本层元素组合：**`Math.min(array[start], 递归结果)`**。

**Activity 3 — Base Case 一定能到达**
- 每次递归 start 都 +1，最终必然到达 `array.length - 1`，不会无限递归。

**参考写法（公共方法 + 私有 helper，按 Week 12 讲义的 helper 套路）**：

```java
// 对外入口：从下标 0 开始
public static int smallest(int[] array) {
    return smallestHelper(array, 0);
}

// helper：找 array[start..末尾] 中的最小值
private static int smallestHelper(int[] array, int start) {
    if (start == array.length - 1)                    // base case：只剩一个元素
        return array[start];
    int minOfRest = smallestHelper(array, start + 1); // 递归解更小的实例
    return Math.min(array[start], minOfRest);         // 组合出本层答案
}
```

> 讲义只给出了方法名与参数（数组 + 整数 start），上面的公共包装方法按讲义 subsequences 的 helper 套路补全；实际作业以 TA 给的 skeleton 为准。

### 10.2 Lab 12 Challenge — 递归把奇数替换为 0（List 版）

- 与 Exercise 相同的活动流程，但数据结构换成**整数列表 List**：完成 helper 方法，接收**整数 list + 整数 start**，把 list 中从 start 起到末尾的**奇数替换成 0**（原地修改）。

**Task 1 — Base Case**
- 最小实例：**剩余部分为空**，即 `start == list.size()`；
- 此时**不需要任何操作**（什么都不做，直接返回）。

**Task 2 — Recursive Step**
- 本层操作：检查 `list.get(start)`，若为奇数则 `list.set(start, 0)`；
- 再递归处理 `start + 1`（更小的实例）。

**Task 3 — 论证终止 + 提交**
- 论证 start 每次 +1 最终到达 `list.size()`，base case 必达；
- 通过 Learning Mall Quiz 后向 TA 展示，经 TA 评估即可离开。

**参考写法**：

```java
// helper：把 list[start..末尾] 中的奇数替换为 0（原地修改）
private static void replaceOddWithZeroHelper(List<Integer> list, int start) {
    if (start == list.size()) {            // base case：剩余部分为空，什么都不做
        return;
    }
    if (list.get(start) % 2 != 0) {        // 本层操作：奇数 → 0
        list.set(start, 0);
    }
    replaceOddWithZeroHelper(list, start + 1);  // 递归处理剩余部分
}

// 对外入口
public static void replaceOddWithZero(List<Integer> list) {
    replaceOddWithZeroHelper(list, 0);
}
```

> 判奇数用 `% 2 != 0`（注意负数：-3 % 2 = -1，`!= 0` 判断依然正确）；列表是原地修改（set），不需要返回值。

## 十一、练习/考试要点

### 常考概念

1. **递归三要素**：base case（能直接解）+ recursive step（用更小实例表示 n）+ 参数**每次变小**确保终止。
2. **Recursion God**：只负责"本层"逻辑，相信递归调用返回正确结果；考试写代码按此思路，分析输出则看调用轨迹。
3. **阶乘**：fact(0)=1；fact(n)=n×fact(n−1)；返回类型用 long（防溢出）。
4. **握手问题**：handshake(2)=1；handshake(n)=handshake(n−1)+(n−1)——**新来者与已有 n−1 人各握一次**。
5. **斐波那契**：本课约定 fibo(0)=fibo(1)=1；fibo(n)=fibo(n−1)+fibo(n−2)（兔子繁殖模型）。
6. **圣诞十二日**：当天礼物数 giftsOnDay(n)=giftsOnDay(n−1)+n（三角数）；总数 total(n)=total(n−1)+giftsOnDay(n)。注意"当天"与"累计"是两个不同函数，别混用。
7. **子序列**：helper 方法套路——公共方法包装 + 私有 helper 带 partial 参数；首字母"选/不选"两路递归；base case 是 `word.isEmpty()`。
8. **字符串递归套路**：取首字符 `charAt(0)`、剩余 `substring(1)`、判空 `isEmpty()`。
9. **背景概念**：分治 = 分解 + 递归 + 合并；动态规划 = 递归 + 记忆化；TSP 暴力为 n! 种路径（理解即可，后续课程深入）。
10. **数组/列表递归（Lab 12 重点）**：helper 带 `start` 参数标记"剩余未处理部分"——数组 base case 是 `start == length - 1`（剩一个元素），列表 base case 是 `start == size()`（空）；本层处理 `array[start]` / `list.get(start)`，递归调用 `start + 1`；数组版用 `Math.min` 组合结果，列表版用 `set` 原地修改。

### 易错点

- **没有 base case** → 无限递归，抛 StackOverflowError；
- **递归调用不缩小问题**（如写 `return n * fact(n);`）→ 永远到不了 base case；
- 握手问题写 `handshake(n-1) + n`（应为 n−1，新来者不和"自己"握手）；
- 斐波那契忘记 **两个** base case（fibo(0) 和 fibo(1) 都要写，否则 n=1 时掉进 fibo(−1)）；
- 子序列结果**末尾必须有逗号**（空串也是合法子序列，别把 trailing comma 当错误）；
- 忘了写对外的公共方法（只写了 helper）→ 客户端无法调用；
- 用 int 存大的阶乘结果 → 溢出（fact 用 long；如题目给定返回值类型则照题目写）。
- 数组与列表的 base case 别写混：数组是 `start == array.length - 1`（剩**一个**元素直接返回该元素），列表是 `start == list.size()`（**空**，什么都不做）；
- 数组版忘记 `Math.min(array[start], 递归结果)` 的组合，直接返回递归结果会丢掉当前元素；
- 列表版忘记 `list.set(start, 0)` 原地修改，或忘记让 start +1 前进（会卡死在同一个元素上无限递归）。

### 做题技巧

1. **写递归先问三问**：① 最小的可直接解的情况是什么？（写 base case）② n 的结果怎么用 n−1（或更小）的结果表示？（写 recursive step）③ 参数每次递归是否严格变小？（保证终止）
2. **分析输出题**：画调用树（深入 → 触底 → 回溯），把每层的返回值从底往上填，如 fact(5) 的轨迹表。
3. **归纳递归关系**：拿 n=1,2,3 手算几个值找规律（讲义的方法：先试几个 case 再推广到 n）。
4. **字符串问题**：统一用 `charAt(0)` + `substring(1)` 每次"削掉"首字符，空串作为 base case。
5. **需要保存中间结果时**：引入 helper 方法多带一个参数（如 partialSubseq），并保持 helper 为 private。
6. 考前把四个例子（fact、handshake、fibo、gifts/subseq）以及 Lab 12 的两个 helper 套路（smallest、replaceOddWithZero）都能**默写**出来，CW1 Week 12 / Learning Mall Quiz 题型不外乎这些模式的变形。
