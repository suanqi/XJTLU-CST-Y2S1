---
tags: [MTH101, 课程笔记, 期末复习]
week: 11
course: MTH101 Engineering Mathematics I
---

# Week 11 贝塞尔方程（Bessel's Equation and Bessel Functions）

> 教材：Kreyszig《Advanced Engineering Mathematics》｜对应 Lecture 17 + Tutorial 11（幂级数法 Power Series Method）

---

## 一、讲义部分（Lecture 17）

### 1. 引言与动机（Motivation）

- 贝塞尔方程（Bessel's equation）在物理学中有广泛应用：**柱坐标下的波动传播、薛定谔方程（Schrödinger equation）、薄膜振动、热传导**等。
- 被敲击的鼓面振幅的径向分布（考虑正负号）就是一个贝塞尔函数；这类振动实际上是**各阶贝塞尔函数的叠加（superposition）**。
- 历史：1817 年德国数学家 **Friedrich Wilhelm Bessel** 在研究开普勒三体引力问题时首次系统建立了贝塞尔函数的理论框架，该函数族后来以他的名字命名。

### 2. 贝塞尔方程与 Frobenius 方法

应用数学中最重要的 ODE 之一是贝塞尔方程：

$$
x^2 y'' + x y' + (x^2 - \nu^2) y = 0,
$$

其中 $\nu \geq 0$ 为实数。物理上它出现在**圆柱波导（cylindrical waveguide）中的电磁波**问题中。

两边除以 $x^2$ 得标准形式：

$$
y'' + \frac{1}{x} y' + \frac{x^2 - \nu^2}{x^2} y = 0,
$$

故 $x=0$ 是（正则）奇点，可用 **Frobenius 方法**求解。

**Frobenius 步骤：**

设

$$
y(x) = \sum_{m=0}^{\infty} a_m x^{m+r}.
$$

代入方程：

$$
\sum_{m=0}^{\infty} (m+r)(m+r-1) a_m x^{m+r}
+ \sum_{m=0}^{\infty} (m+r) a_m x^{m+r}
+ \sum_{m=0}^{\infty} a_m x^{m+r+2}
- \nu^2 \sum_{m=0}^{\infty} a_m x^{m+r} = 0.
$$

**① 指标方程（indicial equation）**：$x^r$ 的系数为

$$
a_0 \left[ r(r-1) + r - \nu^2 \right] = 0 \quad (a_0 \neq 0),
$$

即

$$
r^2 - \nu^2 = 0 \quad\Rightarrow\quad (r-\nu)(r+\nu) = 0,
$$

所以两个根为 $r = \nu$ 与 $r = -\nu$。

**② 取 $r = \nu$**：$x^{r+1}$ 的系数为

$$
a_1 \left[ (1+r)r + (1+r) - \nu^2 \right] = a_1 (2\nu + 1) = 0.
$$

由于 $\nu \geq 0$，必有 $2\nu+1 \neq 0$，故

$$
a_1 = 0.
$$

**③ 递推关系**：对 $s \geq 2$，

$$
a_s \left[ (s+r)(s+r-1) + (s+r) - \nu^2 \right] + a_{s-2} = 0
\;\Rightarrow\; s(s+2\nu) a_s + a_{s-2} = 0,
$$

$$
a_s = -\frac{a_{s-2}}{s(s+2\nu)}.
$$

由此：

$$
a_1 = a_3 = a_5 = \cdots = 0, \qquad
a_{2m} = -\frac{1}{2^2 m (\nu + m)} a_{2m-2}, \quad m \in \mathbb{Z}^+,
$$

或写成显式

$$
a_{2m} = \frac{(-1)^m a_0}{2^{2m} m! \, (\nu+1)(\nu+2)\cdots(\nu+m)}, \quad m \in \mathbb{Z}^+.
$$

### 3. 第一类贝塞尔函数 $J_\nu(x)$（Bessel Function of the First Kind）

#### （1）整数阶情形 $\nu = n$

当 $\nu = n$（整数）时：

$$
a_{2m} = \frac{(-1)^m a_0}{2^{2m} m! \, (n+1)(n+2)\cdots(n+m)}, \quad m \in \mathbb{Z}^+.
$$

$a_0$ 可自由选取，取

$$
a_0 = \frac{1}{2^n n!},
$$

则

$$
a_{2m} = \frac{(-1)^m}{2^{2m+n} \, m! \, (n+m)!}, \quad m \in \mathbb{Z}^+.
$$

于是得到贝塞尔方程的一个特解，记作 $J_n(x)$：

$$
\boxed{\, J_n(x) = x^n \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m}}{2^{2m+n} \, m! \, (n+m)!} \,}
$$

$J_n(x)$ 称为 **$n$ 阶第一类贝塞尔函数**。它对一切 $x$ 收敛，且由于分母含阶乘，收敛非常快。

**$J_0(x)$ 与 $J_1(x)$ 的展开：**

$$
J_0(x) = \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m}}{2^{2m} (m!)^2}
= 1 - \frac{x^2}{2^2 (1!)^2} + \frac{x^4}{2^4 (2!)^2} - \cdots,
$$

$$
J_1(x) = \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m+1}}{2^{2m+1} m! (m+1)!}
= \frac{x}{2} - \frac{x^3}{2^3 \cdot 1! \cdot 2!} + \frac{x^5}{2^5 \cdot 2! \cdot 3!} - \cdots.
$$

**注（大 $x$ 渐近行为）**：由标准形式看，当 $|x| \gg 1$ 时 $\frac{1}{x}y'$ 可忽略（起"阻尼"作用），方程近似为 $y'' + y = 0$，解为 $\cos x$、$\sin x$。可以证明对大的 $x$：

$$
J_n(x) \approx \sqrt{\frac{2}{\pi x}} \cos\left( x - \frac{n\pi}{2} - \frac{\pi}{4} \right),
$$

该近似甚至在较小的 $x$ 处也出乎意料地准确。

#### （2）一般 $\nu \geq 0$ 情形与 Gamma 函数

对非整数 $\nu$，利用 **Gamma 函数**：

$$
\Gamma(\nu+1) = \int_0^\infty e^{-t} t^{\nu} \, dt, \qquad
\Gamma(\nu+1) = \nu\,\Gamma(\nu), \qquad \Gamma(n+1) = n!.
$$

取

$$
a_0 = \frac{1}{2^{\nu} \Gamma(\nu+1)},
$$

则

$$
a_{2m} = \frac{(-1)^m}{2^{2m+\nu} \, m! \, (\nu+1)(\nu+2)\cdots(\nu+m) \, \Gamma(\nu+1)}
= \frac{(-1)^m}{2^{2m+\nu} \, m! \, \Gamma(\nu+m+1)}, \quad m \in \mathbb{Z}^+.
$$

**$\nu$ 阶第一类贝塞尔函数**定义为

$$
\boxed{\, J_{\nu}(x) = x^{\nu} \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m}}{2^{2m+\nu} \, m! \, \Gamma(\nu+m+1)} \,}
$$

对一切 $x$ 收敛。当 $\nu = n$ 为整数时，它回到 $J_n(x)$ 的定义（因 $\Gamma(n+m+1) = (n+m)!$）。

#### （3）$J_{-\nu}$ 与通解（General Solution, Linear Dependence）

将 $J_\nu$ 定义中的 $\nu$ 换成 $-\nu$（指标方程另一根 $r_2 = -\nu$），得到

$$
J_{-\nu}(x) = x^{-\nu} \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m}}{2^{2m-\nu} \, m! \, \Gamma(-\nu+m+1)}.
$$

$J_\nu(z)$ 与 $J_{-\nu}(z)$ 是同一方程的解；若两者线性无关，则通解为

$$
y(x) = C_1 J_\nu(z) + C_2 J_{-\nu}(z).
$$

**奇偶性（Remark）**：若 $\nu$ 为奇整数，则 $J_\nu(z)$ 是奇函数（odd function）；若 $\nu$ 为偶整数，则 $J_\nu(z)$ 是偶函数（even function）。

**定理（线性无关的必要条件）**：$J_\nu(z)$ 与 $J_{-\nu}(z)$ 线性无关的必要条件是

$$
2\nu \notin \mathbb{Z}.
$$

**证明**：线性无关的必要条件是 Wronskian 行列式

$$
W[J_\nu(z), J_{-\nu}(z)] =
\begin{vmatrix}
J_\nu(z) & J_{-\nu}(z) \\
J'_\nu(z) & J'_{-\nu}(z)
\end{vmatrix}
\neq 0.
$$

经详细计算得

$$
\boxed{\, W[J_\nu(z), J_{-\nu}(z)] = -\frac{2}{\pi z} \sin(\pi\nu) \,}
$$

由此，若 $2\nu$ 不为零或整数，则对所有 $x \neq 0$ 贝塞尔方程的通解为

$$
y(x) = c_1 J_\nu(x) + c_2 J_{-\nu}(x),
$$

其中 $c_1, c_2$ 为常数。

**$2\nu$ 为整数的情形**：若 $\nu = n$（即 $r_1 - r_2 = 2n$ 为整数），则有

$$
J_{-n}(x) = (-1)^n J_n(x), \qquad n \in \mathbb{Z}^+,
$$

此时 $J_n$ 与 $J_{-n}$ **线性相关**（不是两个独立解）。为克服这一困难，需要引入**第二类贝塞尔函数**。

> 📌 上面 $J_{-n} = (-1)^n J_n$ 的证明（利用 $\Gamma(\alpha)$ 在负整数处发散、级数前 $n$ 项消失并作指标平移 $s = m-n$）在讲义中标注为 **NOT PART OF THE CONTENT FOR THE EXAM（非考试内容）**，只需记住结论。

### 4. 贝塞尔函数的性质（Properties of the Bessel Functions）

**定理**（四个基本恒等式，常考）：

$$
\boxed{\begin{aligned}
\text{(a)} \quad & [x^{\nu} J_{\nu}(x)]' = x^{\nu} J_{\nu-1}(x), \\
\text{(b)} \quad & [x^{-\nu} J_{\nu}(x)]' = -x^{-\nu} J_{\nu+1}(x), \\
\text{(c)} \quad & J_{\nu-1}(x) + J_{\nu+1}(x) = \frac{2\nu}{x} J_{\nu}(x), \\
\text{(d)} \quad & J_{\nu-1}(x) - J_{\nu+1}(x) = 2 J'_{\nu}(x).
\end{aligned}}
$$

**证明思路**：

- (a) 对 $x^\nu J_\nu(x) = \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m+2\nu}}{2^{2m+\nu} m! \Gamma(\nu+m+1)}$ 逐项求导：

$$
[x^\nu J_\nu(x)]' = \sum_{m=0}^{\infty} \frac{(-1)^m \, 2(m+\nu) \, x^{2m+2\nu-1}}{2^{2m+\nu} m! \Gamma(\nu+m+1)}
= x^\nu \cdot x^{\nu-1} \sum_{m=0}^{\infty} \frac{(-1)^m x^{2m}}{2^{2m+\nu-1} m! \Gamma(\nu+m)}
= x^\nu J_{\nu-1}(x).
$$

- (b) 对 $x^{-\nu}J_\nu$ 求导，并把求和指标平移（$s = m-1$）即得 $[x^{-\nu} J_\nu(x)]' = -x^{-\nu} J_{\nu+1}(x)$。

- (c) 由 (a)(b) 展开：

$$
\nu x^{\nu-1} J_\nu + x^\nu J'_\nu = x^\nu J_{\nu-1}, \tag{1}
$$

$$
-\nu x^{-\nu-1} J_\nu + x^{-\nu} J'_\nu = -x^{-\nu} J_{\nu+1}. \tag{2}
$$

(2) 两边同乘 $x^{2\nu}$ 再与 (1) 相减，得

$$
2\nu x^{\nu-1} J_\nu = x^\nu (J_{\nu-1} + J_{\nu+1})
\;\Rightarrow\; J_{\nu-1} + J_{\nu+1} = \frac{2\nu}{x} J_\nu.
$$

- (d) (2) 乘 $x^{2\nu}$ 再与 (1) **相加**，得

$$
2x^\nu J'_\nu = x^\nu (J_{\nu-1} - J_{\nu+1})
\;\Rightarrow\; J_{\nu-1} - J_{\nu+1} = 2 J'_\nu.
$$

**应用（递推公式）**：由 (c) 改写

$$
J_{\nu+1}(x) = \frac{2\nu}{x} J_\nu(x) - J_{\nu-1}(x),
$$

这是贝塞尔函数的**递推关系（recurrence relation）**。例如（$\nu = 1, 2$）：

$$
J_2(x) = \frac{2}{x} J_1(x) - J_0(x),
$$

$$
J_3(x) = \frac{4}{x} J_2(x) - J_1(x)
= \frac{4}{x}\left[\frac{2}{x} J_1(x) - J_0(x)\right] - J_1(x)
= \left(\frac{8}{x^2} - 1\right) J_1(x) - \frac{4}{x} J_0(x).
$$

### 5. 第二类贝塞尔函数 $Y_\nu(x)$（Bessel Function of the Second Kind）

由于整数阶时 $J_{-n} = (-1)^n J_n$，$J_n$ 与 $J_{-n}$ 线性相关，需要另找与 $J_n$ 线性无关的第二解。

#### （1）先讨论 $\nu = 0$

此时贝塞尔方程化为

$$
x y'' + y' + x y = 0.
$$

用 Frobenius 方法得指标方程 $r^2 = 0$（重根），故第二个解具有形式

$$
y_2(x) = J_0(x) \ln x + \sum_{m=1}^{\infty} A_m x^m .
$$

代入 $y_2, y'_2, y''_2$（计算如下三式后代入方程并除以 $x$）：

$$
y'_2 = J'_0 \ln x + \frac{J_0}{x} + \sum_{m=1}^{\infty} m A_m x^{m-1}, \qquad
y''_2 = J''_0 \ln x + \frac{2J'_0}{x} - \frac{J_0}{x^2} + \sum_{m=1}^{\infty} m(m-1) A_m x^{m-2},
$$

得

$$
(x J''_0 + J'_0 + x J_0)\ln x + 2J'_0 - \frac{J_0}{x} + \frac{J_0}{x}
+ \sum_{m=1}^{\infty} m^2 A_m x^{m-1} + \sum_{m=1}^{\infty} A_m x^{m+1} = 0.
$$

因 $J_0$ 是解，$\ln x$ 项消失；再利用 $J'_0$ 的级数，化简为

$$
\sum_{m=1}^{\infty} \frac{(-1)^m x^{2m-1}}{2^{2m-2} m! (m-1)!}
+ \sum_{m=1}^{\infty} m^2 A_m x^{m-1}
+ \sum_{m=1}^{\infty} A_m x^{m+1} = 0.
$$

- **奇次幂系数**：$A_1 = 0$；且对所有 $s \in \mathbb{Z}_{\geq 0}$ 有

$$
(2s+1)^2 A_{2s+1} + A_{2s-1} = 0,
$$

由 $A_1 = 0$ 递推得 $A_3 = A_5 = \cdots = 0$（所有奇系数为零）。

- **偶次幂系数**：

$$
-\frac{1}{1 \cdot 1 \cdot 1} + 4A_2 = 0 \;\Rightarrow\; A_2 = \frac{1}{4},
$$

$$
\frac{1}{8} + 16A_4 + A_2 = 0 \;\Rightarrow\; A_4 = -\frac{3}{128},
$$

一般地对 $s \in \mathbb{N}$ 有

$$
\frac{(-1)^{s+1}}{2^{2s} (s+1)! \, s!} + (2s+2)^2 A_{2s+2} + A_{2s} = 0,
$$

解得（令调和数 $h_m = 1 + \frac{1}{2} + \frac{1}{3} + \cdots + \frac{1}{m}$）

$$
A_{2m} = \frac{(-1)^{m-1} h_m}{2^{2m} (m!)^2}, \qquad m = 1, 2, \cdots .
$$

于是

$$
y_2(x) = J_0(x) \ln x + \sum_{m=1}^{\infty} \frac{(-1)^{m-1} h_m}{2^{2m} (m!)^2} x^{2m}.
$$

$J_0$ 与 $y_2$ 线性无关，故 $\nu = 0$ 时任何解都是 $J_0$ 与 $y_2$ 的线性组合。

#### （2）$Y_0$ 与欧拉常数

引入**欧拉常数（Euler constant）**

$$
\gamma = \lim_{n\to\infty} \left( \sum_{k=1}^{n} \frac{1}{k} - \ln n \right) \approx 0.5772.
$$

定义**零阶第二类贝塞尔函数**：

$$
\boxed{\, Y_0(x) = \frac{2}{\pi} \left[ J_0(x) \left( \ln \frac{x}{2} + \gamma \right) + \sum_{m=1}^{\infty} \frac{(-1)^{m-1} h_m}{2^{2m} (m!)^2} x^{2m} \right] \,}
$$

注意：对小的 $x > 0$，$Y_0(x)$ 的行为像 $\ln x$（在 $x \to 0^+$ 时发散到 $-\infty$）。

#### （3）一般 $\nu$ 的 $Y_\nu$

对一般 $\nu$，定义

$$
Y_\nu(x) = \frac{1}{\sin(\nu\pi)} \big[ J_\nu(x) \cos(\nu\pi) - J_{-\nu}(x) \big], \qquad \nu \notin \mathbb{Z},
$$

$$
Y_n(x) = \lim_{\nu \to n} Y_\nu(x), \qquad n \in \mathbb{Z}.
$$

对任意 $\nu$，$J_\nu$ 与 $Y_\nu$ 线性无关，故**对一切 $\nu$ 贝塞尔方程的通解为**

$$
\boxed{\, y(x) = C_1 J_\nu(x) + C_2 Y_\nu(x) \,}
$$

其中 $C_1, C_2$ 为常数。

**为什么 $J_\nu$ 与 $Y_\nu$ 线性无关？** 由 $Y_\nu$ 的定义可算得 Wronskian：

$$
W[J_\nu(z), Y_\nu(z)] =
\begin{vmatrix}
J_\nu(z) & Y_\nu(z) \\
J'_\nu(z) & Y'_\nu(z)
\end{vmatrix}
= \frac{2}{\pi z} \neq 0,
$$

故二者恒线性无关。至此贝塞尔方程通解的推导完成。

### 6. 小结（Take Home Message）

- 本周学习了 **Frobenius 方法的应用**。
- 学习了贝塞尔方程、**第一类贝塞尔函数 $J_\nu(x)$** 与**第二类贝塞尔函数 $Y_\nu(x)$**。
- 牢记：贝塞尔函数是数学物理中**最常见的非初等函数（non-elementary functions）**之一，在求解微分方程时自然出现。

---

## 二、典型例题（Tutorial 11：幂级数法）

> 本教程的两道题均为 **Frobenius 方法求基解（basis of solutions）**，是期末考试的高频题型。解题套路：① 写成标准形式验证 $b(x), c(x)$ 在 $x=0$ 解析 → ② 设 $y = x^r \sum a_m x^m$ 代入 → ③ 由 $x^r$ 系数求指标方程两根 → ④ 由递推关系求系数 → ⑤ 写出两个线性无关解。

### 例 1（考点：Frobenius 方法，指标方程两根之差为整数 → Case 3）

**题目**：用 Frobenius 方法求 ODE

$$
x^2 y'' + 2x^3 y' + (x^2 - 2) y = 0
$$

的一组基解（basis of solutions）。

**解**：

**Step 1 验证适用性**：标准形式为

$$
y'' + \frac{2x^2}{x} y' + \frac{x^2 - 2}{x^2} y = 0,
$$

$b(x) = 2x^2$、$c(x) = x^2 - 2$ 在 $x = 0$ 解析，可用 Frobenius 方法。

**Step 2 代入** $y = x^r \sum_{m=0}^\infty a_m x^m$，得

$$
\sum_{m=0}^{\infty}(m+r)(m+r-1)a_m x^{m+r}
+ 2\sum_{m=0}^{\infty}(m+r)a_m x^{m+r+2}
+ \sum_{m=0}^{\infty} a_m x^{m+r+2}
- 2\sum_{m=0}^{\infty} a_m x^{m+r} = 0.
$$

**Step 3 指标方程**：$x^r$ 的系数为

$$
r(r-1)a_0 - 2a_0 = (r^2 - r - 2) a_0 = (r-2)(r+1) a_0,
$$

由 $a_0 \neq 0$ 得两根 $r_1 = 2,\ r_2 = -1$。二者之差 $r_1 - r_2 = 3$ 为整数 → **Case 3**，两个解形如

$$
y_1(x) = x^2 \sum_{m=0}^{\infty} a_m x^m, \qquad
y_2(x) = k\, y_1(x) \ln x + \sum_{m=0}^{\infty} A_m x^{m-1}.
$$

**Step 4 求 $y_1$**：代入并合并同次幂：

$$
\sum_{m=0}^{\infty} \Big\{ \big[(m+4)(m+3) - 2\big] a_{m+2} + \big[2(m+2)+1\big] a_m \Big\} x^{m+4}
+ (2a_0 - 2a_0) x^2 + (6a_1 - 2a_1) x^3 = 0.
$$

取 $a_0 = 1$、$a_1 = 0$，递推：

$$
a_{m+2} = -\frac{2m+5}{(m+2)(m+5)} a_m,
$$

得

$$
y_1(x) = x^2 \left( 1 - \frac{x^2}{2} + \frac{9x^4}{56} - \cdots \right).
$$

**Step 5 求 $y_2$**：先**试探 $k = 0$**（若由此得到的 $y_2$ 中 $A_0 \neq 0$，则 $y_2$ 与 $y_1$ 线性无关，无需对数项）。代入 $y_2 = \sum A_m x^{m-1}$：

$$
\sum_{m=0}^{\infty} \Big\{ \big[(m+1)m - 2\big] A_{m+2} + \big[2(m-1)+1\big] A_m \Big\} x^{m+1}
+ (2A_0 - 2A_0) x^{-1} + (0 - 2A_1) x^0 = 0.
$$

取 $A_0 = 1$、$A_1 = 0$，递推：

$$
A_{m+2} = -\frac{2m-1}{(m+2)(m-1)} A_m,
$$

得

$$
y_2(x) = x^{-1} \left( 1 - \frac{x^2}{2} + \frac{3x^4}{8} - \cdots \right).
$$

**答案**：一组基解为

$$
y_1(x) = x^{2} - \frac{x^{4}}{2} + \frac{9x^{6}}{56} - \cdots, \qquad
y_2(x) = x^{-1} - \frac{x}{2} + \frac{3x^{3}}{8} - \cdots .
$$

**另法（降阶法 Reduction of Order 求第二解）**：设 $y_2 = u y_1$，代入原方程并利用 $y_1$ 是解，得

$$
(x^2 y_1) u'' + (2x^2 y'_1 + 2x^3 y_1) u' = 0.
$$

令 $U = u'$，分离变量：

$$
\frac{U'}{U} = -\frac{2x^2 y'_1 + 2x^3 y_1}{x^2 y_1}
\;\Rightarrow\; \ln U = -2\ln y_1 - x^2
\;\Rightarrow\; U = e^{-x^2} \frac{1}{y_1^2},
$$

$$
u = \int e^{-x^2} \frac{1}{y_1^2(x)} \, dx,
\qquad
y_2(x) = u\,y_1 = y_1(x) \int \frac{e^{-x^2}}{y_1^2(x)} \, dx.
$$

通解为 $y(x) = C_1 y_1(x) + C_2 y_2(x)$。（本题只要求基解，给出 $y_1, y_2$ 即可。）

### 例 2（考点：Frobenius 方法 + 级数求和识别为已知函数）

**题目**：用 Frobenius 方法求 ODE

$$
x^2 y'' + 6x y' + (4x^2 + 6) y = 0
$$

的一组基解。

**解**：

**Step 1**：标准形式为

$$
y'' + \frac{6}{x} y' + \frac{4x^2 + 6}{x^2} y = 0,
$$

$b(x) = 6$、$c(x) = 4x^2 + 6$ 在 $x = 0$ 解析，可用 Frobenius 方法。

**Step 2–3**：设 $y = x^r \sum a_m x^m$ 代入：

$$
\sum (m+r)(m+r-1) a_m x^{m+r}
+ 6 \sum (m+r) a_m x^{m+r}
+ 4 \sum a_m x^{m+r+2}
+ 6 \sum a_m x^{m+r} = 0.
$$

$x^r$ 的系数为

$$
r(r-1)a_0 + 6r a_0 + 6a_0 = (r^2 + 5r + 6) a_0 = (r+2)(r+3) a_0,
$$

得两根 $r_1 = -2,\ r_2 = -3$，差为整数 $1$ → **Case 3**，两个解形如

$$
y_1(x) = x^{-2} \sum a_m x^m, \qquad
y_2(x) = k\, y_1(x) \ln x + \sum A_m x^{m-3}.
$$

**Step 4 求 $y_1$**：代入合并：

$$
\sum_{m=0}^{\infty} \Big\{ \big[m(m-1)+6m+6\big] a_{m+2} + 4a_m \Big\} x^{m}
+ (6a_0 - 12a_0 + 6a_0) x^{-2} + (2a_1 - 6a_1 + 6a_1) x^{-1} = 0.
$$

取 $a_0 = 1$、$a_1 = 0$，递推：

$$
a_{m+2} = -\frac{4}{(m+2)(m+3)} a_m,
$$

得

$$
y_1(x) = x^{-2} \left( 1 - \frac{2}{3} x^2 + \frac{2}{15} x^4 - \cdots \right)
= \frac{\sin(2x)}{2x^3}.
$$

**Step 5 求 $y_2$**：试探 $k = 0$，代入 $y_2 = \sum A_m x^{m-3}$：

$$
\sum_{m=0}^{\infty} \Big\{ \big[(m-1)(m-2)+6(m-1)+6\big] A_{m+2} + 4A_m \Big\} x^{m-1}
+ (12A_0 - 18A_0 + 6A_0) x^{-3} + (6A_1 - 12A_1 + 6A_1) x^{-2} = 0.
$$

取 $A_0 = 1$、$A_1 = 0$，递推：

$$
A_{m+2} = -\frac{4}{(m+1)(m+2)} A_m,
$$

得

$$
y_2(x) = x^{-3} \left( 1 - 2x^2 + \frac{2}{3} x^4 - \cdots \right)
= \frac{\cos(2x)}{x^3}.
$$

**答案**：一组基解为

$$
y_1(x) = \frac{\sin(2x)}{2x^3}, \qquad y_2(x) = \frac{\cos(2x)}{x^3}.
$$

**另法（降阶法）**：设 $y_2 = u y_1$，同样得到

$$
(x^2) u'' + (2x^2 y'_1 + 6x y_1) u' = 0
\;\Rightarrow\;
\frac{u''}{u'} = -\frac{2x^2 y'_1 + 6x y_1}{x^2},
$$

$$
\ln u' = -2y_1 - 6\int \frac{y_1}{x} \, dx
= -\frac{\sin(2x)}{x^3} - 6\int \frac{\sin(2x)}{2x^4} \, dx \;:=\; p(x),
$$

$$
u' = e^{p(x)}, \qquad u = \int e^{p(x)} dx,
\qquad
y_2 = u\,y_1 = y_1 \int e^{p(x)} dx.
$$

---

## 三、期末复习要点（Final Review）

### 常见考点

1. **贝塞尔方程识别**：形如 $x^2 y'' + xy' + (x^2 - \nu^2)y = 0$（$\nu \geq 0$）的方程，其通解直接写
   - $2\nu \notin \mathbb{Z}$：$y = C_1 J_\nu(x) + C_2 J_{-\nu}(x)$；
   - 一般（含整数阶）：$y = C_1 J_\nu(x) + C_2 Y_\nu(x)$。
2. **指标方程与递推**：$r^2 - \nu^2 = 0$；递推 $a_s = -\dfrac{a_{s-2}}{s(s+2\nu)}$；奇系数全为零，偶系数 $a_{2m} = \dfrac{(-1)^m a_0}{2^{2m} m! (\nu+1)\cdots(\nu+m)}$。
3. **$J_0, J_1$ 前几项展开**：$J_0(x) = 1 - \frac{x^2}{4} + \frac{x^4}{64} - \cdots$，$J_1(x) = \frac{x}{2} - \frac{x^3}{16} + \frac{x^5}{384} - \cdots$。
4. **四个性质恒等式 (a)–(d)** 与递推 $J_{\nu+1} = \frac{2\nu}{x} J_\nu - J_{\nu-1}$（如用 $J_0, J_1$ 表示 $J_2, J_3$）。
5. **Wronskian 判线性无关**：$W[J_\nu, J_{-\nu}] = -\frac{2}{\pi z}\sin(\pi\nu)$；$W[J_\nu, Y_\nu] = \frac{2}{\pi z} \neq 0$。
6. **Frobenius 方法求基解**（Tutorial 题型）：标准形式验证 → 指标方程 → 递推系数 → 两个独立解；两根之差为整数（Case 3）时先**试探 $k = 0$**（若 $A_0 \neq 0$ 则无需对数项），否则再用降阶法 $y_2 = uy_1$。
7. **级数求和识别**：如 $x^{-2}\left(1 - \frac{2}{3}x^2 + \frac{2}{15}x^4 - \cdots\right) = \dfrac{\sin(2x)}{2x^3}$（对照 $\sin z = z - \frac{z^3}{3!} + \frac{z^5}{5!} - \cdots$、$\cos z = 1 - \frac{z^2}{2!} + \frac{z^4}{4!} - \cdots$）。

### 易错点

- **$J_{-n} = (-1)^n J_n$**：整数阶时 $J_n$ 与 $J_{-n}$ 线性相关，不能写成 $C_1 J_n + C_2 J_{-n}$，必须用 $Y_n$。
- 递推分母是 $s(s+2\nu)$ 而非 $s(s+2n)$；对一般 $\nu$ 用 Gamma 函数形式。
- $a_1 = 0$ 依赖于 $\nu \geq 0$（即 $2\nu + 1 \neq 0$）；Tutorial 题中 $a_1$ 是否为零由 $x^{r+1}$ 系数单独确定，注意验证。
- 大 $x$ 渐近公式的相位是 $- \frac{n\pi}{2} - \frac{\pi}{4}$，易漏 $\frac{\pi}{4}$。
- $Y_0(x)$ 在 $x \to 0^+$ 时像 $\ln x$ 一样发散（奇异性），而 $J_0(0) = 1$ 有限。
- Case 3（两根之差为整数）并非总出现对数项：先试 $k = 0$，$A_0 \neq 0$ 即得纯幂级数解。
- 降阶法中 $\ln U = -2\ln y_1 - x^2$（例 1）不要丢掉 $x^2$ 项（来源于 $2x^3 y'$ 项）。

### 解题套路模板

**套路 A：Frobenius 求基解（通用）**
1. 化为标准形式 $y'' + \frac{b(x)}{x}y' + \frac{c(x)}{x^2}y = 0$，验证 $b, c$ 在 $x=0$ 解析；
2. 设 $y = x^r \sum_{m=0}^{\infty} a_m x^m$，代入合并同次幂；
3. $x^r$ 系数 $= 0$（$a_0 \neq 0$）→ 指标方程 → 两根 $r_1 \geq r_2$；
4. 由较高次幂系数得递推关系，定出 $y_1$；
5. 第二解：两根之差非整数 → 直接换根；差为整数（Case 3）→ 设 $y_2 = k y_1 \ln x + \sum A_m x^{m+r_2}$，先试 $k = 0$；若失败再用降阶法 $y_2 = u y_1$。

**套路 B：降阶法（Reduction of Order）**
1. 设 $y_2 = uy_1$，代入得只含 $u'', u'$ 的一阶方程（$u$ 项因 $y_1$ 是解而消去）；
2. 令 $U = u'$，分离变量 $\dfrac{U'}{U} = -\left(2\dfrac{y'_1}{y_1} + b(x)\right)$ 类形式；
3. $\ln U = \cdots \Rightarrow U = e^{\int \cdots}$，$u = \int U\,dx$，$y_2 = y_1 \int U\,dx$。

**套路 C：贝塞尔方程直接写解**
1. 认方程：$x^2 y'' + xy' + (x^2 - \nu^2)y = 0$；
2. $2\nu$ 非整数 → $y = C_1 J_\nu + C_2 J_{-\nu}$；否则 → $y = C_1 J_\nu + C_2 Y_\nu$（整数阶尤其如此）；
3. 高阶 $J_n$ 可用递推 $J_{\nu+1} = \frac{2\nu}{x}J_\nu - J_{\nu-1}$ 化为 $J_0, J_1$。
