---
tags: [MTH101, 课程笔记, 期末复习]
week: 10
course: MTH101 Engineering Mathematics I
---

# Week 10 勒让德方程

> **本周主题**：Legendre（勒让德）微分方程与 Frobenius（弗罗贝尼乌斯）方法（拓展幂级数法）。对应 Lecture 16（Legendre's differential equation and Frobenius method）与 Tutorial 10（Power Series Method），教材 Kreyszig《Advanced Engineering Mathematics》特殊函数与级数解部分。

---

## 一、讲义部分（Lecture 16）

### 1. Legendre 微分方程（Legendre's Differential Equation）

物理学中最重要的常微分方程之一：

$$(1-x^2)y'' - 2xy' + n(n+1)y = 0$$

其中 $n$ 为实常数（参数，取值由具体物理问题决定）。

- 该方程的任何解称为 **Legendre 函数（Legendre function）**，是**特殊函数（special function）**的一个例子。
- 当 $n$ 为整数（讲义记 $n \in \mathbb{Z}^+$，含 $n=0$）时，方程有多项式解，称为 **Legendre 多项式（Legendre polynomials）**；它们与 Gram–Schmidt 正交化过程中遇到的多项式相同。

### 2. 幂级数求解（Power Series Solution）

方程两边除以 $(1-x^2)$，化为标准形：

$$y'' - \frac{2x}{1-x^2}y' + \frac{n(n+1)}{1-x^2}y = 0$$

其中 $y'$ 与 $y$ 的系数在 $x=0$ 处解析（analytic），收敛半径 $R=1$（奇点在 $x=\pm1$）。设

$$y = \sum_{m=0}^{\infty} a_m x^m$$

代入原方程：

$$(1-x^2)\sum_{m=0}^{\infty} m(m-1)a_m x^{m-2} - 2x\sum_{m=0}^{\infty} m a_m x^{m-1} + n(n+1)\sum_{m=0}^{\infty} a_m x^{m} = 0$$

展开并做指标平移（第一项令 $m-2 \to m$）得：

$$\sum_{m=0}^{\infty}\Big\{(m+2)(m+1)a_{m+2} - [m(m-1)+2m-n(n+1)]a_m\Big\}x^m = 0$$

由各次幂系数为零，得到**递推关系（recurrence relation）**：

$$a_{m+2} = \frac{m(m+1)-n(n+1)}{(m+2)(m+1)}a_m = -\frac{(n-m)(n+m+1)}{(m+2)(m+1)}a_m$$

### 3. 两个线性无关的解

**偶次项序列（由 $a_0$ 决定）：**

$$a_2 = -\frac{n(n+1)}{1\cdot2}a_0, \qquad a_4 = -\frac{(n-2)(n+3)}{3\cdot4}a_2 = (-1)^2\frac{n(n-2)(n+1)(n+3)}{4!}a_0, \qquad \cdots$$

$$a_{2m} = (-1)^m\frac{n(n-2)\cdots(n-2m+2)\cdot(n+1)(n+3)\cdots(n+2m-1)}{(2m)!}a_0$$

**奇次项序列（由 $a_1$ 决定）：**

$$a_3 = -\frac{(n-1)(n+2)}{2\cdot3}a_1, \qquad a_5 = -\frac{(n-3)(n+4)}{4\cdot5}a_3 = (-1)^2\frac{(n-1)(n-3)(n+2)(n+4)}{5!}a_1, \qquad \cdots$$

$$a_{2m+1} = (-1)^m\frac{(n-1)(n-3)\cdots(n-2m+1)\cdot(n+2)(n+4)\cdots(n+2m)}{(2m+1)!}a_1$$

因此通解为

$$y(x) = a_0 y_1(x) + a_1 y_2(x)$$

其中

$$y_1(x) = 1 - \frac{n(n+1)}{2}x^2 + \frac{(n-2)n(n+1)(n+3)}{4!}x^4 - \cdots = 1 + \sum_{m=1}^{\infty}(-1)^m\frac{n(n-2)\cdots(n-2m+2)\cdot(n+1)(n+3)\cdots(n+2m-1)}{(2m)!}x^{2m}$$

$$y_2(x) = x - \frac{(n-1)(n+2)}{3!}x^3 + \frac{(n-3)(n-1)(n+2)(n+4)}{5!}x^5 - \cdots = x + \sum_{m=1}^{\infty}(-1)^m\frac{(n-1)(n-3)\cdots(n-2m+1)\cdot(n+2)(n+4)\cdots(n+2m)}{(2m+1)!}x^{2m+1}$$

由于标准形系数在 $x=\pm1$ 有奇点，级数解在 $|x|<1$ 内收敛。

### 4. $n$ 的奇偶性与多项式解

**情形 I（Case I）：$n=0$ 或偶数 $n=2k$。**
此时 $y_1(x)$ 为 $2k$ 次多项式（$y_2(x)$ 不是多项式，因为其系数永远不为零）：

$$n(n-2)\cdots(n-2m+2) = 2k(2k-2)\cdots(2k-2m+2) = \frac{2^m k!}{(k-m)!}$$

$$(n+1)(n+3)\cdots(n+2m-1) = (2k+1)(2k+3)\cdots(2k+2m-1) = \frac{(2k+2m)!\,k!}{2^m(2k)!(k+m)!}$$

$$y_1(x) = 1 + \frac{(k!)^2}{(2k)!}\sum_{s=1}^{k}(-1)^s\frac{(2k+2s)!}{(k-s)!(k+s)!(2s)!}x^{2s}$$

$n=0,2,4$（即 $k=0,1,2$）时：

$$y_1(x) = 1,\qquad 1-3x^2,\qquad 1-10x^2+\frac{35}{3}x^4$$

> 注：PDF 提取中第三式排版错位（“35”与“$x^4$”分离），根据递推关系修正，正确结果应为 $1-10x^2+\dfrac{35}{3}x^4$。

**情形 II（Case II）：$n=2k+1$ 为奇数。**
此时 $y_2(x)$ 为 $2k+1$ 次多项式（$y_1(x)$ 不是多项式）：

$$y_2(x) = x + \frac{(k!)^2}{(2k+1)!}\sum_{s=1}^{k}(-1)^s\frac{(2k+2s+1)!}{(k-s)!(k+s)!(2s+1)!}x^{2s+1}$$

$n=1,3,5$（即 $k=0,1,2$）时：

$$y_2(x) = x,\qquad x-\frac{5}{3}x^3,\qquad x-\frac{14}{3}x^3+\frac{21}{5}x^5$$

### 5. Legendre 多项式 $P_n(x)$

**说明**：若 $n$ 为整数，则 $a_{n+2} = a_{n+4} = \cdots = 0$（递推式中因子 $(n-m)$ 在 $m=n$ 时为零，级数截断为 $n$ 次多项式）。

**约定（normalization convention）**：取 $x^n$ 的系数为

$$a_n = \frac{(2n)!}{2^n(n!)^2} = \frac{1\cdot3\cdot5\cdots(2n-1)}{n!}$$

由递推关系反推（$a_m = -\dfrac{(m+2)(m+1)}{(n-m)(n+m+1)}a_{m+2}$，$m = n-2, n-4, \cdots$）得其余系数：

$$a_{n-2m} = (-1)^m\frac{(2n-2m)!}{2^n m!(n-m)!(n-2m)!}, \qquad 2m \le n$$

于是 $n$ 次 **Legendre 多项式**为

$$P_n(x) = \sum_{m=0}^{M}(-1)^m\frac{(2n-2m)!}{2^n m!(n-m)!(n-2m)!}x^{n-2m} = \frac{(2n)!}{2^n(n!)^2}x^n - \frac{(2n-2)!}{2^n\cdot 1!(n-1)!(n-2)!}x^{n-2} + \cdots$$

其中 $M = \dfrac{n}{2}$（$n$ 为偶数）或 $M = \dfrac{n-1}{2}$（$n$ 为奇数）。

- $n$ 为偶数时，$P_n(x)$ 是 $y_1(x)$ 的常数倍；
- $n$ 为奇数时，$P_n(x)$ 是 $y_2(x)$ 的常数倍。

前五个 Legendre 多项式：

$$P_0(x) = 1 = y_1(x), \qquad P_1(x) = x = y_2(x)$$

$$P_2(x) = \frac{1}{2}(3x^2-1) = -\frac{1}{2}y_1(x), \qquad P_3(x) = \frac{1}{2}(5x^3-3x) = -\frac{3}{2}y_2(x)$$

$$P_4(x) = \frac{1}{8}(35x^4-30x^2+3) = \frac{3}{8}y_1(x)$$

（讲义另附前六个 Legendre 多项式的图像。）

### 6. Rodrigues 公式（Rodrigues's Formula）

**定理**：$n$ 次 Legendre 多项式可表示为

$$P_n(x) = \frac{1}{2^n n!}\frac{d^n}{dx^n}\left[(x^2-1)^n\right]$$

**证明**：由二项式定理

$$(x^2-1)^n = \sum_{m=0}^{n}(-1)^m\frac{n!}{m!(n-m)!}x^{2(n-m)}$$

求 $n$ 阶导数（$2(n-m) < n$ 的项消失，即 $m > M$ 的项为零）：

$$\frac{d^n}{dx^n}\left[(x^2-1)^n\right] = \sum_{m=0}^{M}(-1)^m\frac{n!(2n-2m)!}{m!(n-m)!(n-2m)!}x^{n-2m}$$

两边除以 $2^n n!$ 即得 $P_n(x)$ 的级数表达式。$\blacksquare$

### 7. Frobenius 方法（Extended Power Series Method）

**动机**：幂级数法要求系数解析；有些重要线性 ODE 的系数不解析（如 Bessel 方程，下一讲介绍），需要拓展的幂级数法——Frobenius 方法。

**正则点与奇点（regular and singular points）**：

- 对方程 $y'' + p(x)y' + q(x)y = 0$：若 $p,q$ 在 $x_0$ 解析，则 $x_0$ 为**正则点（regular point）**。
- 对方程 $f(x)y'' + g(x)y' + h(x)y = 0$：若 $f,g,h$ 在 $x_0$ 解析且 $f(x_0)\neq 0$（除以 $f$ 后化为标准形），则 $x_0$ 为正则点。
- 不是正则点的点称为**奇点（singular point）**。

**定理（Frobenius 方法）**：设 $b(x)$、$c(x)$ 在 $x=0$ 解析，则方程

$$y'' + \frac{b(x)}{x}y' + \frac{c(x)}{x^2}y = 0 \tag{1}$$

至少有一个解可表为

$$y(x) = x^r\sum_{m=0}^{\infty}a_m x^m, \qquad (a_0 \neq 0)$$

其中 $r$ 可为任意实数或复数，且选取 $r$ 使得 $a_0 \neq 0$。这种形式的解称为 **Frobenius 型解（Frobenius-type solution）**。

**求解步骤**：

1. 方程两边乘 $x^2$：$x^2y'' + x\,b(x)y' + c(x)y = 0$；
2. 将 $b(x)$、$c(x)$ 展开为幂级数：$b(x) = \sum_{m=0}^{\infty}b_m x^m$，$c(x) = \sum_{m=0}^{\infty}c_m x^m$；
3. 代入 $y = x^r\sum a_m x^m$，比较各 $x^{r+k}$（$k = 0,1,2,\cdots$）的系数，令其全为零，得到递推关系。

**指标方程（indicial equation）**：最低次幂 $x^r$ 的系数为

$$[r(r-1) + b_0 r + c_0]a_0 = 0$$

由于 $a_0 \neq 0$，得到指标方程

$$r(r-1) + b_0 r + c_0 = 0$$

其根给出 $r$ 的可能取值；指标方程与递推关系联立即可得到所求幂级数解。

### 8. 定理：根的三种情形

设 $y_1$、$y_2$ 是 (1) 的两个基解（$y_1$ 由 Frobenius 方法求得），$r_1,r_2$ 是指标方程的两个根，则：

**情形 1（Case 1）两根不等且差不为整数**：

$$y_1(x) = x^{r_1}(a_0 + a_1x + a_2x^2 + \cdots), \qquad y_2(x) = x^{r_2}(A_0 + A_1x + A_2x^2 + \cdots)$$

系数均可由递推关系求出。

**情形 2（Case 2）重根** $r_1 = r_2 = r = \dfrac{1}{2}(1-b_0)$：

$$y_1(x) = x^{r}(a_0 + a_1x + a_2x^2 + \cdots), \qquad y_2(x) = y_1(x)\ln x + x^{r}(A_1x + A_2x^2 + \cdots)$$

**情形 3（Case 3）两根差为整数**（取 $r_1 - r_2 > 0$）：

$$y_1(x) = x^{r_1}(a_0 + a_1x + a_2x^2 + \cdots), \qquad y_2(x) = k\,y_1(x)\ln x + x^{r_2}(A_0 + A_1x + A_2x^2 + \cdots)$$

其中 $k$ 是一个可能为零的数。

> **注**：该定理给出基解的一般形式；第二个解往往用**降阶法（reduction of order）** $y_2(x) = u(x)y_1(x)$ 更快求出，代入后得到形如 $u'' + p(x)u' = 0$ 的方程，易于求解。

### 9. 应用例 1：重根情形（Case 2）

求解

$$x(x-1)y'' + (3x-1)y' + y = 0$$

**解**：化为标准形

$$y'' + \frac{3x-1}{x(x-1)}y' + \frac{1}{x(x-1)}y = 0$$

取 $b(x) = \dfrac{3x-1}{x-1}$，$c(x) = \dfrac{x}{x-1}$，它们在 $x=0$ 解析，且

$$b(x) = \frac{1-3x}{1-x} = (1-3x)\sum_{n=0}^{\infty}x^n \;\Rightarrow\; b_0 = 1, \qquad c(x) = -\frac{x}{1-x} = -x\sum_{n=0}^{\infty}x^n \;\Rightarrow\; c_0 = 0$$

指标方程为

$$r(r-1) + r = 0 \;\Rightarrow\; r^2 = 0$$

即 $r = 0$ 是二重根（Case 2）。设 $y_1 = \sum_{m=0}^{\infty}a_m x^m$（此处 $r=0$）代入方程：

$$\sum_{m=0}^{\infty}[m(m-1)+3m+1]a_m x^m - \sum_{m=0}^{\infty}[m(m-1)+m]a_m x^{m-1} = 0$$

$$\Rightarrow \sum_{m=0}^{\infty}\left[(m+1)^2a_m - (m+1)^2a_{m+1}\right]x^m = 0 \;\Rightarrow\; a_{m+1} = a_m$$

取 $a_0 = 1$，得第一个解

$$y_1(x) = \sum_{m=0}^{\infty}x^m = \frac{1}{1-x}$$

**第二个解（降阶法）**：设 $y_2 = u(x)y_1(x)$，代入得

$$u'' + \left(\frac{2y_1'}{y_1} + p\right)u' = 0, \qquad p(x) = \frac{3x-1}{x(x-1)}$$

令 $U = u'$，则

$$\frac{dU}{U} = -2\frac{dy_1}{y_1} - p\,dx \;\Rightarrow\; U = \frac{1}{y_1^2}\,e^{-\int p\,dx}$$

由 $e^{-\int p\,dx} = e^{-2\ln(1-x)-\ln x} = \dfrac{1}{x(1-x)^2}$（相差一个常数），且 $y_1 = \dfrac{1}{1-x}$，得

$$u' = (1-x)^2\cdot\frac{1}{x(1-x)^2} = \frac{1}{x} \;\Rightarrow\; u = \ln x$$

所以第二个解为

$$y_2(x) = u(x)y_1(x) = \frac{\ln x}{1-x}$$

**通解**：

$$y = c_1\frac{1}{1-x} + c_2\frac{\ln x}{1-x}$$

### 10. 应用例 2：两根差非整数情形（Case 1）

求解

$$9x^2y'' + (9x^2+2)y = 0$$

**解**：化为标准形

$$y'' + \frac{9x^2+2}{9x^2}y = 0$$

$x=0$ 是奇点。设 $y = \sum_{n=0}^{\infty}a_n x^{n+r}$（$a_0\neq0$），代入：

$$\sum_{n=0}^{\infty}9(n+r)(n+r-1)a_n x^{n+r} + \sum_{n=0}^{\infty}9a_n x^{n+r+2} + \sum_{n=0}^{\infty}2a_n x^{n+r} = 0$$

第二项指标平移（$n \to n-2$）并约去 $x^r$：

$$[9r(r-1)+2]a_0 + [9r(r+1)+2]a_1x + \sum_{n=2}^{\infty}[9(n+r)(n+r-1)a_n + 9a_{n-2} + 2a_n]x^n = 0$$

由 $a_0 \neq 0$，指标方程

$$9r(r-1) + 2 = 0 \;\Rightarrow\; r_1 = \frac{2}{3},\; r_2 = \frac{1}{3}$$

两根不同且差 $\frac13$ 不是整数（Case 1），得到两个独立的 Frobenius 级数解。又 $9r(r+1)+2 \neq 0$（对两个根均成立），故 $a_1 = 0$，从而所有奇次系数 $a_{2n+1} = 0$。递推关系：

$$a_n = -\frac{9a_{n-2}}{9(n+r)(n+r-1)+2} = -\frac{9a_{n-2}}{(3n+3r-2)(3n+3r-1)}, \qquad n \ge 2$$

- 取 $r = r_1 = \dfrac{2}{3}$：

$$y_1(x) = x^{2/3}\sum_{n=0}^{\infty}a_{2n}x^{2n}, \qquad a_0 = 1, \qquad a_{2n} = -\frac{3a_{2n-2}}{2n(6n+1)},\; n \ge 1$$

- 取 $r = r_2 = \dfrac{1}{3}$：

$$y_2(x) = x^{1/3}\sum_{n=0}^{\infty}a_{2n}x^{2n}, \qquad a_0 = 1, \qquad a_{2n} = -\frac{3a_{2n-2}}{2n(6n-1)},\; n \ge 1$$

**通解**：$y = c_1y_1 + c_2y_2$。

### 11. 应用例 3：两根差为整数情形（Case 3）

求解

$$x^2(x^2-1)y'' - x(1+x^2)y' + (1+x^2)y = 0$$

**解**：化为标准形

$$y'' - \frac{1+x^2}{x(x^2-1)}y' + \frac{1+x^2}{x^2(x^2-1)}y = 0$$

此时 $b_0 = 1$，$c_0 = -1$（指标方程也可直接写为 $r(r-1)+r-1 = r^2-1 = 0$）。设 $y = \sum_{n=0}^{\infty}a_n x^{n+r}$（$a_0\neq0$）代入并整理，约去 $x^r$ 后得

$$-(r^2-1)a_0 - [(r+1)^2-1]a_1x + \sum_{n=2}^{\infty}\left[(n+r-3)^2a_{n-2} - ((n+r)^2-1)a_n\right]x^n = 0$$

> 注：讲义该处记作 $-(r-1)^2a_0$，与其下一页结论 $(r^2-1)a_0=0$ 对照，应为 $-(r^2-1)a_0$，本文按后者书写。

指标方程（$x^r$ 项系数为零）：

$$r^2 - 1 = 0 \;\Rightarrow\; r_1 = 1,\; r_2 = -1$$

两根差为 $2$，是整数（Case 3）。

- 取 $r = r_1 = 1$：$(r+1)^2-1 = 3 \neq 0 \Rightarrow a_1 = 0$，且递推

$$a_n = \frac{(n+r-3)^2}{(n+r)^2-1}a_{n-2} = \frac{(n-2)^2}{n(n+2)}a_{n-2}, \qquad n \ge 2 \;\Rightarrow\; a_n = 0 \; (n \ge 1)$$

故 $y_1(x) = x$（取 $a_0 = 1$）。

- **第二个解（降阶法）**：设 $y_2 = x\,u(x)$，代入得

$$x(x^2-1)u'' + (x^2-3)u' = 0 \;\Rightarrow\; \frac{u''}{u'} = \frac{1}{1+x} - \frac{1}{1-x} - \frac{3}{x}$$

积分得

$$u' = \frac{1}{x^3} - \frac{1}{x} \;\Rightarrow\; u = -\ln x - \frac{1}{2x^2}$$

所以第二个解

$$y_2(x) = xu(x) = -x\ln x - \frac{1}{2x}$$

**通解**：

$$y = c_1x + c_2\left(-x\ln x - \frac{1}{2x}\right)$$

（第二个解可相差任意非零常数倍。）

### 12. 课后练习（讲义留作练习，未给答案）

1. $xy'' + (1-2x)y' + (x-1)y = 0$
2. $x(x-1)y'' + 2(2x-1)y' + 2y = 0$

### 13. Frobenius 方法的更多应用（经典方程一览）

| 方程 | 形式 | 应用背景 |
| --- | --- | --- |
| Cauchy–Euler | $x^2y''+axy'+by=0$ | 极坐标下求解 Laplace 方程 |
| Legendre | $(1-x^2)y''-2xy'+n(n+1)y=0$ | 球对称势：牛顿引力、电磁学（如氢原子中电子的波动方程） |
| Chebyshev | $(1-x^2)y''-xy'+n^2y=0$ | 数值分析 |
| Hermite | $y''-2xy'+2ny=0$ | 量子力学中的简谐振子 |
| Bessel | $x^2y''+xy'+(x^2-n^2)y=0$ | 圆形鼓面振动（下一讲） |
| Laguerre | $xy''+(1-x)y'+ny=0$ | 量子力学中的若干方程 |
| Airy | $y''-k^2xy=0$ | 光的折射 |

---

## 二、典型例题（Tutorial 10 + Lecture 16）

### 例题 1：幂级数法解一阶方程（右侧为常数）

**题目**（Tutorial Q1.1）：用幂级数求解 $xy' - 4y = k$（$k$ 为常数）。

**题型**：幂级数法；处理“级数 = 常数”的系数比较。

**解**：设 $y = \sum_{m=0}^{\infty}a_mx^m$，$y' = \sum_{m=0}^{\infty}ma_mx^{m-1}$，代入：

$$\sum_{m=0}^{\infty}(m-4)a_mx^m = k$$

即

$$-4a_0 - 3a_1x - 2a_2x^2 - a_3x^3 + 0\cdot a_4x^4 + a_5x^5 + \cdots = k$$

比较系数：$-4a_0 = k$；对 $m \neq 0,4$ 有 $(m-4)a_m = 0$；而 $x^4$ 的系数为 $0\cdot a_4 = 0$，与右端一致，故 $a_4$ 不受约束。

**答案**：

$$a_0 = -\frac{k}{4}, \qquad a_1 = a_2 = a_3 = a_5 = a_6 = \cdots = 0, \qquad a_4 \text{ 任意}$$

$$y(x) = -\frac{k}{4} + a_4x^4$$

（验证：$-\dfrac{k}{4}$ 是特解，$a_4x^4$ 是对应齐次方程 $xy'-4y=0$ 的通解。）

### 例题 2：Legendre 方程（$n=1$）的幂级数解

**题目**（Tutorial Q1.2）：用幂级数求解 $(1-x^2)y'' - 2xy' + 2y = 0$。

**题型**：幂级数法解 Legendre 方程（$n=1$ 特例）。

**解**：代入级数：

$$\sum_{m=0}^{\infty}m(m-1)a_mx^{m-2} - \sum_{m=0}^{\infty}m(m-1)a_mx^m - 2\sum_{m=0}^{\infty}ma_mx^m + 2\sum_{m=0}^{\infty}a_mx^m = 0$$

第一项令 $m-2 \to m$，合并：

$$\sum_{m=0}^{\infty}\left[(m+2)(m+1)a_{m+2} - (m-1)(m+2)a_m\right]x^m = 0$$

递推关系：

$$a_{m+2} = \frac{m-1}{m+1}a_m \;\;(m \neq 1), \qquad a_3 = 0 \;\;(m = 1)$$

- 偶次项：$a_2 = -a_0$，$a_4 = \dfrac{1}{3}a_2 = -\dfrac{1}{3}a_0$，一般地 $a_{2k+2} = -\dfrac{a_0}{2k+1}$；
- 奇次项：$a_1$ 任意，$a_3 = a_5 = \cdots = 0$。

**答案**：

$$y(x) = a_1x + a_0\left(1 - \sum_{k=0}^{\infty}\frac{x^{2k+2}}{2k+1}\right)$$

（即 $y = a_0y_1 + a_1y_2$，其中 $y_2 = x = P_1(x)$，$y_1 = 1 - x^2 - \dfrac{1}{3}x^4 - \dfrac{1}{5}x^6 - \cdots$。）

### 例题 3：$n=1$ 时 Legendre 解的化简（对数级数恒等式）

**题目**（Tutorial Q3 / Exercise 1.2）：已知 Legendre 方程通解 $y = a_0y_1 + a_1y_2$，证明当 $n=1$ 时

$$y_2(x) = P_1(x) = x, \qquad y_1(x) = 1 - \frac{1}{2}x\ln\frac{1+x}{1-x}$$

**题型**：Legendre 级数解的截断 + 对数函数 Taylor 级数。

**解**：把 $n=1$ 代入 $y_1,y_2$ 的级数：

$$y_2(x) = x - \frac{(n-1)(n+2)}{3!}x^3 + \cdots \xrightarrow{n=1} x$$

（因 $(n-1)=0$，$x^3$ 及其后各项系数全为零。）

$$y_1(x) = 1 - \frac{n(n+1)}{2}x^2 + \frac{(n-2)n(n+1)(n+3)}{4!}x^4 - \cdots \xrightarrow{n=1} 1 - x^2 - \frac{1}{3}x^4 - \frac{1}{5}x^6 - \cdots$$

$$= 1 - x\left(x + \frac{x^3}{3} + \frac{x^5}{5} + \cdots\right)$$

由 $\ln(1\pm x) = \pm x - \dfrac{x^2}{2} \pm \dfrac{x^3}{3} - \dfrac{x^4}{4} \pm \cdots$（$|x|<1$）：

$$\ln\frac{1+x}{1-x} = \ln(1+x) - \ln(1-x) = 2\left(x + \frac{x^3}{3} + \frac{x^5}{5} + \cdots\right)$$

**答案**：

$$y_1(x) = 1 - \frac{x}{2}\ln\frac{1+x}{1-x}, \qquad y_2(x) = P_1(x) = x$$

可直接代入验证它们满足 $n=1$ 的 Legendre 方程。

### 例题 4：Frobenius 法——重根情形（含 $\ln x$）

（Lecture 应用例 1）$x(x-1)y'' + (3x-1)y' + y = 0$：

$$\text{指标方程 } r^2 = 0 \text{（二重根）}, \qquad y_1 = \frac{1}{1-x}, \qquad y_2 = \frac{\ln x}{1-x}$$

详细步骤见讲义部分第 9 节。

### 例题 5：Frobenius 法——两根差非整数情形

（Lecture 应用例 2）$9x^2y'' + (9x^2+2)y = 0$：

$$r_1 = \frac{2}{3},\; r_2 = \frac{1}{3}$$

$$y_1 = x^{2/3}\sum a_{2n}x^{2n},\; a_{2n} = -\frac{3a_{2n-2}}{2n(6n+1)}; \qquad y_2 = x^{1/3}\sum a_{2n}x^{2n},\; a_{2n} = -\frac{3a_{2n-2}}{2n(6n-1)}$$

（$a_0 = 1$，奇次系数全为 0。）详细步骤见讲义部分第 10 节。

### 例题 6：Frobenius 法——两根差为整数情形（$y_1$ 为多项式，$y_2$ 含 $\ln x$）

（Lecture 应用例 3）$x^2(x^2-1)y'' - x(1+x^2)y' + (1+x^2)y = 0$：

$$r_1 = 1,\; r_2 = -1, \qquad y_1 = x, \qquad y_2 = -x\ln x - \frac{1}{2x}$$

详细步骤见讲义部分第 11 节。

---

## 三、期末复习要点

### 3.1 高频考点

1. 用幂级数法求解给定 ODE：设级数 → 代入 → 指标平移 → 递推关系 → 分奇偶写出解；
2. Legendre 方程 $(1-x^2)y''-2xy'+n(n+1)y=0$ 的级数解、递推公式、$y_1,y_2$ 的一般形式；
3. $n$ 为偶数/奇数时哪个级数截断为多项式；写出 $P_0 \sim P_4$；
4. Rodrigues 公式 $P_n(x) = \dfrac{1}{2^n n!}\dfrac{d^n}{dx^n}[(x^2-1)^n]$ 及其证明（二项式展开 + 逐项求导）；
5. 判断正则点/奇点；化标准形后确定 $b(x)$、$c(x)$ 与 $b_0$、$c_0$；
6. 指标方程 $r(r-1)+b_0r+c_0=0$ 的建立与求根；
7. 三情形判定（根差非整数 / 重根 / 根差为整数）并写出基解形式；
8. 降阶法求第二个解（尤其含 $\ln x$ 的情形）。

### 3.2 易错点

- **指标平移**：第一项 $m(m-1)a_mx^{m-2}$ 换成 $(m+2)(m+1)a_{m+2}x^m$ 后，所有和式要统一用同一指标字母，否则递推式会写错。
- **常数项比较**：级数等于常数 $k$ 时，只有 $x^0$ 系数非零；若某次幂的系数形如“$0\cdot a_m$”恒为零（如 Tutorial Q1 中的 $x^4$ 项），对应 $a_m$ 任意，不要漏掉这个任意常数。
- **Legendre 级数收敛域**：$|x|<1$（奇点 $x=\pm1$）。
- **奇偶序列要分清**：偶次项由 $a_0$ 决定、奇次项由 $a_1$ 决定；$n$ 偶 → $y_1$ 是多项式，$n$ 奇 → $y_2$ 是多项式，不要搞反。
- **Frobenius 型解要求 $a_0 \neq 0$**：指标方程正是由此推出；若取 $a_0=0$ 会漏解。
- **$b_0,c_0$ 的取法**：必须先把方程化成 $y'' + \dfrac{b(x)}{x}y' + \dfrac{c(x)}{x^2}y = 0$，再取 $b(x),c(x)$ 在 $x=0$ 的常数项；直接对原方程取常数项会出错。
- **三情形的第二解**：重根与整数差情形第二个解一般含 $\ln x$ 项（Case 3 中系数 $k$ 可能为 0，即第二解也可能无 $\ln$ 项）；用降阶法时 $\int p\,dx$ 中的对数常数项可吸收进积分常数，结果相差常数倍不影响基解。
- **重根公式**：$r = \dfrac{1}{2}(1-b_0)$ 可用于快速检验。
- **概念区分**：幂级数法（正则点，$r=0$ 起步）是 Frobenius 方法的特例；Legendre 方程在 $x=0$ 是正则点，故用普通幂级数即可。

### 3.3 解题模板

**模板 A：幂级数法（正则点）**

1. 设 $y = \sum_{m=0}^{\infty}a_mx^m$，写出 $y'$、$y''$；
2. 代入方程，合并同类项；
3. 指标平移，使所有和式统一为 $x^m$ 的幂；
4. 令各系数为零 → 递推关系 $a_{m+2} = f(m)a_m$；
5. 分别用 $a_0$、$a_1$ 表示偶、奇系数，写出 $y = a_0y_1 + a_1y_2$；
6. 若有初值/非齐次常数项，进一步定出 $a_0,a_1$。

**模板 B：Frobenius 方法（奇点）**

1. 化标准形：$y'' + \dfrac{b(x)}{x}y' + \dfrac{c(x)}{x^2}y = 0$；
2. 展开 $b(x) = \sum b_mx^m$、$c(x) = \sum c_mx^m$，读出 $b_0,c_0$；
3. 指标方程：$r(r-1) + b_0r + c_0 = 0$，求根 $r_1,r_2$；
4. 判定情形：
   - $r_1-r_2 \notin \mathbb{Z}$ → Case 1（两个 Frobenius 级数解）；
   - $r_1=r_2=\dfrac{1}{2}(1-b_0)$ → Case 2（$y_2 = y_1\ln x + x^r(\cdots)$）；
   - $r_1-r_2 \in \mathbb{Z}$ → Case 3（$y_2 = ky_1\ln x + x^{r_2}(\cdots)$，$k$ 可为 0）；
5. 代入 $y = x^r\sum a_mx^m$ 求递推关系，得 $y_1$；
6. 第二解优先用降阶法：$y_2 = uy_1$，代入得 $u'' + \left(\dfrac{2y_1'}{y_1} + p\right)u' = 0$，即

$$u' = \frac{1}{y_1^2}e^{-\int p\,dx} \;\Rightarrow\; y_2 = y_1\int\frac{1}{y_1^2}e^{-\int p\,dx}\,dx$$

### 3.4 考前速记清单

- Legendre：$(1-x^2)y'' - 2xy' + n(n+1)y = 0$；递推 $a_{m+2} = -\dfrac{(n-m)(n+m+1)}{(m+2)(m+1)}a_m$；解 $y = a_0y_1 + a_1y_2$，收敛于 $|x|<1$；
- $P_0=1$，$P_1=x$，$P_2=\dfrac{1}{2}(3x^2-1)$，$P_3=\dfrac{1}{2}(5x^3-3x)$，$P_4=\dfrac{1}{8}(35x^4-30x^2+3)$；
- Rodrigues：$P_n = \dfrac{1}{2^nn!}\dfrac{d^n}{dx^n}(x^2-1)^n$；
- Frobenius 型解：$y = x^r\sum a_mx^m$，$a_0 \neq 0$；
- 指标方程：$r(r-1) + b_0r + c_0 = 0$；重根 $r=\dfrac{1}{2}(1-b_0)$；
- 第二解含 $\ln x$ 时用降阶法：$y_2 = y_1\displaystyle\int\frac{1}{y_1^2}e^{-\int p\,dx}\,dx$。
