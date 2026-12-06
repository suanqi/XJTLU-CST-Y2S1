---
tags: [MTH101, 课程笔记, 期末复习]
week: 05
course: MTH101 Engineering Mathematics I
---

# Week 05 泰勒与洛朗级数

> **本周内容**：幂级数（Power Series）→ 解析函数的幂级数表示 → 泰勒级数 / 麦克劳林级数（Taylor / Maclaurin Series）→ 洛朗级数（Laurent Series）；Tutorial 延伸：孤立奇点分类与留数（Residue）。

---

## 一、讲义知识点（Lecture 9 & 10）

### 1. 幂级数及其收敛性（Power Series）

#### 1.1 定义

以 $z_0$ 为中心的幂级数（power series in powers of $z-z_0$，系数为 $a_n$）：

$$\sum_{n=0}^{\infty} a_n(z-z_0)^n$$

#### 1.2 收敛性定理（Convergence of Power Series）

1. 幂级数在中心 $z=z_0$ 处一定收敛；
2. 若级数在 $z=z_1\neq z_0$ 处收敛，则它在所有满足 $|z-z_0|<|z_1-z_0|$ 的 $z$ 处都收敛；
3. 若级数在 $z=z_2$ 处发散，则它在所有满足 $|z-z_0|>|z_2-z_0|$ 的 $z$ 处都发散。

#### 1.3 收敛半径与收敛圆盘（Corollary）

对每个幂级数都存在 $R\ge 0$，称为**收敛半径**（radius of convergence），使得：

- $|z-z_0|<R$：级数收敛；
- $|z-z_0|>R$：级数发散；
- $|z-z_0|=R$（边界上）：可能收敛也可能发散（无一般结论）。

集合 $\{z\in\mathbb C:|z-z_0|<R\}$ 称为**收敛圆盘**（disk of convergence）。

**求收敛半径的两种方法：**

| 方法              | 极限                                                | 收敛半径                      | 约定  |                         |                                                         |
| --------------- | ------------------------------------------------- | ------------------------- | --- | ----------------------- | ------------------------------------------------------- |
| 比值法（Ratio Test） | $L^*=\displaystyle\lim_{n\to\infty}\left$         | \frac{a_{n+1}}{a_n}\right | $   | $R=\dfrac{1}{L^*}$      | $L^*=0\Rightarrow R=\infty$；$L^*=\infty\Rightarrow R=0$ |
| 根值法（Root Test）  | $\tilde L=\displaystyle\lim_{n\to\infty}\sqrt[n]{ | a_n                       | }$  | $R=\dfrac{1}{\tilde L}$ | 同上                                                      |

> ⚠️ 两种方法都是对**系数** $a_n$（不含 $(z-z_0)^n$ 部分）取极限，且最后要**取倒数**。

#### 1.4 讲义例题：求收敛半径与收敛圆盘

**例 1（比值法）** 求 $\displaystyle\sum_{n=0}^{\infty}\frac{(3n)!}{(n!)^3}(z+2-i)^n$ 的收敛半径与收敛圆盘。

解：中心 $z_0=-2+i$，系数 $a_n=\dfrac{(3n)!}{(n!)^3}$。

$$\frac{a_{n+1}}{a_n}=\frac{(3n+3)!}{[(n+1)!]^3}\cdot\frac{(n!)^3}{(3n)!}=\frac{(3n+3)(3n+2)(3n+1)}{(n+1)^3}\ \xrightarrow{n\to\infty}\ 27$$

故收敛半径 $R=\dfrac{1}{27}$，收敛圆盘为 $\left\{z\in\mathbb C:\ |z+2-i|<\dfrac{1}{27}\right\}$。

**例 2（根值法）** 求 $\displaystyle\sum_{n=0}^{\infty}\frac{5^n}{(1+2i)^n}(z+i)^n$ 的收敛半径与收敛圆盘。

解：中心 $z_0=-i$，系数 $a_n=\dfrac{5^n}{(1+2i)^n}$。

$$\sqrt[n]{|a_n|}=\frac{5}{|1+2i|}=\frac{5}{\sqrt{5}}=\sqrt5 \quad\Longrightarrow\quad R=\frac1{\sqrt5}$$

收敛圆盘为 $\left\{z\in\mathbb C:\ |z+i|<\dfrac{1}{\sqrt5}\right\}$。

### 2. 解析函数的幂级数表示（Power Series Representations of Analytic Functions）

**定理**：设 $f(z)=\displaystyle\sum_{n=0}^{\infty}a_n(z-z_0)^n$ 的收敛半径为 $R>0$，则在圆盘 $\{z:|z-z_0|<R\}$ 上：

1. $f(z)$ 解析（analytic）；
2. 可**逐项求导**（term-by-term differentiation）：
   $$f'(z)=\sum_{n=1}^{\infty}n\,a_n\,(z-z_0)^{n-1}$$
3. 可**逐项积分**（term-by-term integration）：若 $F$ 是 $f$ 的原函数（antiderivative），则
   $$F(z)=F(z_0)+\sum_{n=0}^{\infty}\frac{a_n}{n+1}(z-z_0)^{n+1}$$
4. 上述所有级数都在同一圆盘 $\{z:|z-z_0|<R\}$ 内收敛。

### 3. 泰勒级数与麦克劳林级数（Taylor / Maclaurin Series）

#### 3.1 泰勒定理

设 $f(z)$ 在圆盘 $D=\{z\in\mathbb C:|z-z_0|<R\}$（$R>0$）上解析，则 $f$ 可**唯一**地表示为幂级数

$$f(z)=\sum_{n=0}^{\infty}a_n(z-z_0)^n,\qquad |z-z_0|<R$$

其中系数为

$$a_n=\frac{f^{(n)}(z_0)}{n!}=\frac{1}{2\pi i}\oint_{\gamma}\frac{f(z)}{(z-z_0)^{n+1}}\,dz$$

其中 $\gamma$ 是 $D$ 内任意一条逆时针（正向）简单闭曲线（simple closed path），且 $z_0$ 在其内部。

- 该级数称为 $f$ 以 $z_0$ 为中心的**泰勒级数**（Taylor series）；
- 当 $z_0=0$ 时称为**麦克劳林级数**（Maclaurin series）。

#### 3.2 奇点与收敛半径（Singular Point）

若 $R$ 是使 $f$ 在 $\{z:|z-z_0|<R\}$ 上解析的**最大**数，则边界 $|z-z_0|=R$ 上至少存在一点 $z^*$，使 $f$ 在 $z^*$ 处不解析。$z^*$ 称为 $f$ 的**奇点**（singular point），且

$$R=|z_0-z^*|$$

即：**收敛半径 = 中心到最近奇点的距离**（奇点法求 $R$）。

#### 3.3 常用泰勒 / 麦克劳林级数（必背）

| 函数 | 麦克劳林级数 | 收敛域 / 收敛半径 |
| --- | --- | --- |
| $\dfrac{1}{1-z}$（几何级数） | $\displaystyle\sum_{n=0}^{\infty}z^n$ | $\|z\|<1$，$R=1$（奇点 $z^*=1$） |
| $e^z$ | $\displaystyle\sum_{n=0}^{\infty}\frac{z^n}{n!}$ | 全体 $\mathbb C$（整函数，$R=\infty$） |
| $\operatorname{Ln}(1+z)$ | $\displaystyle\sum_{n=1}^{\infty}\frac{(-1)^{n-1}}{n}z^n$ | $\|z\|<1$（最近奇点 $z^*=-1$） |
| $\cos z$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}z^{2n}$ | 全体 $\mathbb C$（$R=\infty$） |
| $\sin z$ | $\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n+1)!}z^{2n+1}$ | 全体 $\mathbb C$（$R=\infty$） |
| $\cosh z$ | $\displaystyle\sum_{n=0}^{\infty}\frac{1}{(2n)!}z^{2n}$ | 全体 $\mathbb C$（$R=\infty$） |
| $\sinh z$ | $\displaystyle\sum_{n=0}^{\infty}\frac{1}{(2n+1)!}z^{2n+1}$ | 全体 $\mathbb C$（$R=\infty$） |

说明：

- $e^z,\cos z,\sin z,\cosh z,\sinh z$ 都是**整函数**（entire function），其泰勒级数收敛半径 $R=\infty$。
- $\operatorname{Ln}(1+z)$ 在 $\mathbb C\setminus\{z=x+iy:y=0,\ x\le-1\}$（去掉从 $-1$ 出发沿负实轴的半直线）上解析，其上有无穷多个奇点。以 $z_0=0$ 为中心展开时，最近奇点为 $z^*=-1$，故 $R=|-1-0|=1$。（讲义此处写 $|0-1|=1$ 系笔误，结果不变。）
- $\dfrac{1}{1-z}$ 在 $z^*=1$ 有奇点，故 $R=1$。

**Remark（讲义强调）**：直接用 $a_n=f^{(n)}(z_0)/n!$ 算系数通常很困难，实际做法是**利用已知级数做代数变形**（换元、提因子、部分分式、逐项求导/积分）。

#### 3.4 讲义例题：求泰勒级数

**例 3** 求 $f(z)=\dfrac{1}{2+z^2}$ 以 $z_0=0$ 为中心的泰勒级数及其收敛半径。

解：化为几何级数形式：

$$f(z)=\frac12\cdot\frac{1}{1+z^2/2}=\frac12\cdot\frac{1}{1-\left(-z^2/2\right)}=\frac12\sum_{n=0}^{\infty}\left(-\frac{z^2}{2}\right)^n=\sum_{n=0}^{\infty}\frac{(-1)^n}{2^{n+1}}z^{2n}$$

收敛条件：$\left|-\dfrac{z^2}{2}\right|<1$，即 $|z|<\sqrt2$，故收敛半径 $R=\sqrt2$。

Remark：$f$ 在 $z_1=\sqrt2\,i$ 与 $z_2=-\sqrt2\,i$ 处不解析，二者都是离 $z_0=0$ 最近的奇点，$R=|z_0-z_1|=|z_0-z_2|=\sqrt2$，与上面结论一致。

**例 4** 求 $f(z)=e^z$ 以 $z_0=3$ 为中心的泰勒级数及其收敛半径。

解：$e^z$ 是整函数，对任意中心 $z_0$ 收敛半径都是 $+\infty$。由 $e^z=e^{3+(z-3)}=e^3\,e^{z-3}$：

$$e^z=e^3\sum_{n=0}^{\infty}\frac{(z-3)^n}{n!}=\sum_{n=0}^{\infty}\frac{e^3}{n!}(z-3)^n,\qquad \forall z\in\mathbb C$$

**练习（讲义 Exercise）**：求 $f(z)=\dfrac{1}{1-z}$ 在 $z_0=5$ 处的泰勒级数与收敛半径。

> 提示：$\dfrac{1}{1-z}=-\dfrac{1}{4}\cdot\dfrac{1}{1-\frac{z-5}{4}}$，得 $\dfrac{1}{1-z}=-\displaystyle\sum_{n=0}^{\infty}\frac{(z-5)^n}{4^{n+1}}$，$|z-5|<4$；或由奇点 $z^*=1$ 直接得 $R=|5-1|=4$。

### 4. 洛朗级数（Laurent Series）

#### 4.1 洛朗定理（Laurent's Theorem）

设 $f(z)$ 在**圆环**（annulus）$\{z\in\mathbb C:R_1<|z-z_0|<R_2\}$ 上解析，则 $f$ 可表示为无穷级数

$$f(z)=\sum_{n=0}^{\infty}a_n(z-z_0)^n+\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^n}$$

即

$$f(z)=a_0+a_1(z-z_0)+a_2(z-z_0)^2+\cdots+\frac{b_1}{z-z_0}+\frac{b_2}{(z-z_0)^2}+\cdots,\qquad R_1<|z-z_0|<R_2$$

- $\displaystyle\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^n}$ 称为洛朗级数的**主部**（principal part，对应 $f$ 在 $z_0$ 处的奇异性）；
- 若 $\gamma$ 是以 $z_0$ 为圆心、半径 $r\in(R_1,R_2)$ 的逆时针圆周，则系数为

$$a_n=\frac{1}{2\pi i}\oint_{\gamma}\frac{f(z)}{(z-z_0)^{n+1}}\,dz,\qquad b_n=\frac{1}{2\pi i}\oint_{\gamma}(z-z_0)^{n-1}f(z)\,dz=\frac{1}{2\pi i}\oint_{\gamma}\frac{f(z)}{(z-z_0)^{1-n}}\,dz$$

**Remark**：直接算 $a_n,b_n$ 通常很难，实用方法是把 $f$ 与已知级数（几何级数、$e^z$、$\cos z$ 等）联系起来；注意**展开区域**不同，形式不同（区域内部按泰勒式展开，区域外部要把 $\dfrac{1}{z-z_0}$ 提到分式外再展开）。

#### 4.2 讲义例题：求洛朗级数

**例 5（利用麦克劳林级数）** 把 $\dfrac{\cos z}{z^4}$ 展开为洛朗级数，并确定精确收敛区域。

解：由 $\cos z=\displaystyle\sum_{n=0}^{\infty}(-1)^n\frac{z^{2n}}{(2n)!}$（$\forall z\in\mathbb C$）：

$$\frac{\cos z}{z^4}=z^{-4}\sum_{n=0}^{\infty}(-1)^n\frac{z^{2n}}{(2n)!}=\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}z^{2n-4}$$

收敛区域为 $\mathbb C\setminus\{0\}$，即 $0<|z|<\infty$。

**例 6（级数相乘）** 把 $f(z)=\dfrac{e^z}{z^2-z^3}$ 在 $0<|z|<R$ 上展开为洛朗级数并确定收敛区域。

解：利用 $e^z=\displaystyle\sum_{n=0}^{\infty}\frac{z^n}{n!}$（$\forall z$）与 $\dfrac{1}{1-z}=\displaystyle\sum_{n=0}^{\infty}z^n$（$|z|<1$）：

$$\frac{e^z}{z^2-z^3}=\frac{1}{z^2}\cdot\frac{e^z}{1-z}=\frac{1}{z^2}\left(1+z+\frac{z^2}{2!}+\frac{z^3}{3!}+\cdots\right)\left(1+z+z^2+z^3+\cdots\right)$$

$$=\frac{1}{z^2}\left(1+2z+\frac{5}{2}z^2+\frac{8}{3}z^3+\cdots\right)=\frac{1}{z^2}+\frac{2}{z}+\frac{5}{2}+\frac{8}{3}z+\cdots$$

精确收敛区域为 $0<|z|<1$。

**例 7（代换 Substitution）** 求 $z^2e^{1/z}$ 以 $z_0=0$ 为中心的洛朗级数。

解：由 $e^w=\displaystyle\sum_{n=0}^{\infty}\frac{w^n}{n!}$，令 $w=\dfrac1z$：

$$z^2e^{1/z}=z^2\sum_{n=0}^{\infty}\frac{z^{-n}}{n!}=\sum_{n=0}^{\infty}\frac{1}{n!}z^{2-n},\qquad 0<|z|<\infty$$

**例 8（在圆盘外展开）** $f(z)=\dfrac{1}{1-z}$ 能否以 $z_0=0$ 为中心、在圆盘 $\{z:|z|<1\}$ **之外**表示为洛朗级数？

答：可以。$f$ 在 $\mathbb C\setminus\{1\}$ 解析，从而在圆环 $\{z:1<|z|<+\infty\}$ 上解析。由 $|z|>1\iff\left|\dfrac1z\right|<1$：

$$\frac{1}{1-z}=\frac{1}{z\left(\frac1z-1\right)}=-\frac1z\cdot\frac{1}{1-\frac1z}=-\frac1z\sum_{n=0}^{\infty}\left(\frac1z\right)^n=-\sum_{n=0}^{\infty}z^{-n-1},\qquad |z|>1$$

**例 9（分区域求全部洛朗级数）** 求 $f(z)=\dfrac{4-3z}{z^2-3z+2}=\dfrac{1}{1-z}+\dfrac{2}{2-z}$ 以 $z_0=0$ 为中心的所有洛朗级数。

解：$f$ 在 $D=\mathbb C\setminus\{1,2\}$ 解析，按奇点 $1,2$ 分为三个区域：

1. $A_1=\{z:|z|<1\}$：两项都按泰勒式展开（$\left|\dfrac z2\right|<1$），
   $$\frac{1}{1-z}=\sum_{n=0}^{\infty}z^n,\qquad \frac{2}{2-z}=\frac{1}{1-\frac z2}=\sum_{n=0}^{\infty}\frac{z^n}{2^n}$$
   $$f(z)=\sum_{n=0}^{\infty}\left(1+\frac{1}{2^n}\right)z^n$$
2. $A_2=\{z:1<|z|<2\}$：第一项"向外"展开，第二项"向内"展开，
   $$\frac{1}{1-z}=-\frac1z\cdot\frac{1}{1-\frac1z}=-\sum_{n=0}^{\infty}z^{-n-1},\qquad \frac{2}{2-z}=\sum_{n=0}^{\infty}\frac{z^n}{2^n}$$
   $$f(z)=-\sum_{n=0}^{\infty}z^{-n-1}+\sum_{n=0}^{\infty}\frac{z^n}{2^n}$$
3. $A_3=\{z:2<|z|<\infty\}$：两项都"向外"展开（$\left|\dfrac2z\right|<1$），
   $$\frac{1}{1-z}=-\sum_{n=0}^{\infty}z^{-n-1},\qquad \frac{2}{2-z}=-\frac2z\cdot\frac{1}{1-\frac2z}=-\sum_{n=0}^{\infty}2^{n+1}z^{-n-1}$$
   $$f(z)=\sum_{n=0}^{\infty}\left(-1-2^{n+1}\right)z^{-n-1}$$

**核心思想**：同一函数在不同圆环上有**不同的**洛朗级数；先找全部奇点划分圆环，再在每个圆环上选择几何级数的"展开方向"（$|w|<1$ 时 $\dfrac{1}{1-w}=\displaystyle\sum w^n$）。

---

## 二、典型例题（Tutorial 5）

### 题型 A：利用已知级数求泰勒级数（考点：泰勒展开、收敛半径）

**例 T1** 求 $f(z)=\dfrac{1}{4-z}$ 以 $z_0=7$ 为中心的泰勒级数，并求其收敛范围。

**思路**：化成以 $(z-7)$ 为变量的几何级数。

$$f(z)=\frac{1}{4-z}=\frac{1}{-3-(z-7)}=-\frac13\cdot\frac{1}{1-\left(-\frac{z-7}{3}\right)}=-\frac13\sum_{n=0}^{\infty}\left(-\frac{z-7}{3}\right)^n$$

**答案**：

$$f(z)=\sum_{n=0}^{\infty}\frac{(-1)^{n+1}}{3^{n+1}}(z-7)^n,\qquad |z-7|<3$$

Remark：也可用奇点法——$z^*=4$ 是奇点，$R=|7-4|=3$。

**例 T2** 求 $f(z)=\dfrac{z}{(1+z)^3}$ 以 $z_0=0$ 为中心的泰勒级数及收敛半径。

**思路**：由 $\left(\dfrac{1}{1+z}\right)''=\dfrac{2}{(1+z)^3}$，对 $\dfrac{1}{1-(-z)}=\displaystyle\sum_{n=0}^{\infty}(-1)^n z^n$ 逐项求导两次：

$$f(z)=\frac{z}{(1+z)^3}=\frac{z}{2}\left(\frac{1}{1-(-z)}\right)''=\frac{z}{2}\sum_{n=2}^{\infty}(-1)^n\,n(n-1)\,z^{n-2}$$

**答案**：

$$f(z)=\sum_{n=2}^{\infty}\frac{(-1)^n}{2}n(n-1)\,z^{n-1}=z-3z^2+6z^3-10z^4+\cdots,\qquad R=1$$

（收敛条件为 $|z|<1$。）

### 题型 B：洛朗级数——代换法（考点：$e^{1/z}$ 型、平移变换）

**例 T3** 把 $f(z)=\dfrac{2}{z^5}\,e^{3/z}$ 写成以 $z_0=0$ 为中心的洛朗级数。

**思路**：$e^w=\displaystyle\sum_{n=0}^{\infty}\frac{w^n}{n!}$，令 $w=\dfrac3z$：

$$f(z)=\frac{2}{z^5}\sum_{n=0}^{\infty}\frac{1}{n!}\left(\frac3z\right)^n=\sum_{n=0}^{\infty}\frac{2\cdot3^n}{n!}\,z^{-n-5},\qquad z\in\mathbb C\setminus\{0\}$$

**例 T4** 求 $f(z)=\dfrac{\cos z}{(z-\pi)^2}$ 以 $z_0=\pi$ 为中心的洛朗级数，并给出收敛范围。

**思路**：先平移：$\cos z=-\cos(z-\pi)$，再用 $\cos w=\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}w^{2n}$：

$$f(z)=\frac{-\cos(z-\pi)}{(z-\pi)^2}=\frac{1}{(z-\pi)^2}\sum_{n=0}^{\infty}\frac{(-1)^{n+1}}{(2n)!}(z-\pi)^{2n}=\sum_{n=0}^{\infty}\frac{(-1)^{n+1}}{(2n)!}(z-\pi)^{2n-2}$$

**答案**：该级数对 $0<|z-\pi|<\infty$ 收敛，即对一切 $z\neq\pi$ 收敛。

### 题型 C：分区域求全部洛朗级数（考点：几何级数方向选择）

**例 T5** 求 $f(z)=\dfrac{3}{32z^4+2}$ 以 $z_0=0$ 为中心的所有洛朗级数。

**解**：先写 $f(z)=\dfrac32\cdot\dfrac{1}{1+16z^4}=\dfrac32\cdot\dfrac{1}{1-(-16z^4)}$。

- 当 $|z|<\dfrac12$（即 $|16z^4|<1$）时，**向内**展开：
  $$f(z)=\frac32\sum_{n=0}^{\infty}(-16z^4)^n=\sum_{n=0}^{\infty}3(-1)^n2^{4n-1}z^{4n}$$
  （主部为零，实为泰勒级数。）
- 当 $|z|>\dfrac12$ 时，**向外**展开：
  $$f(z)=\frac{3}{32z^4}\cdot\frac{1}{1-\left(-\frac{1}{16z^4}\right)}=\frac{3}{32z^4}\sum_{n=0}^{\infty}\left(-\frac{1}{16z^4}\right)^n=\sum_{n=0}^{\infty}3(-1)^n2^{-4n-5}z^{-4n-4}$$

**例 T6** 求 $f(z)=\dfrac1z$ 以 $z_0=1$ 为中心的所有洛朗级数。

**解**：唯一奇点为 $z=0$，按 $|z-1|=1$ 分两区域。

- $|z-1|<1$：
  $$f(z)=\frac{1}{1-(1-z)}=\sum_{n=0}^{\infty}(1-z)^n=\sum_{n=0}^{\infty}(-1)^n(z-1)^n$$
- $|z-1|>1$：
  $$f(z)=\frac{1}{z-1}\cdot\frac{1}{1+\frac{1}{z-1}}=\frac{1}{z-1}\cdot\frac{1}{1-\left(-\frac1{z-1}\right)}=\sum_{n=0}^{\infty}(-1)^n(z-1)^{-n-1}$$

### 题型 D：孤立奇点的定位、分类与留数（Tutorial 延伸，考点：奇点分类、Residue）

**例 T7** 对下列函数求孤立奇点的位置、分类及相应留数。

**(1) $f(z)=e^{1/(1-z)}$**

解：由 $\dfrac1{1-z}=-(z-1)^{-1}$，

$$f(z)=\sum_{n=0}^{\infty}\frac{1}{n!}\left(\frac{1}{1-z}\right)^n=\sum_{n=0}^{\infty}\frac{(-1)^n}{n!}(z-1)^{-n}$$

唯一奇点为 $z=1$；主部含**无穷多项**，故 $z=1$ 是**本性奇点**（essential singularity）。留数取主部第一项（$(z-1)^{-1}$）的系数：

$$\operatorname{Res}_{z=1}f(z)=\frac{(-1)^1}{1!}=-1$$

**(2) $f(z)=\dfrac{\sin 2z}{z^6}$**

解：由 $\sin 2z=\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n+1)!}(2z)^{2n+1}$，

$$f(z)=\sum_{n=0}^{\infty}\frac{(-1)^n2^{2n+1}}{(2n+1)!}z^{2n-5}=2z^{-5}-\frac{2^3}{3!}z^{-3}+\frac{2^5}{5!}z^{-1}-\frac{2^7}{7!}z+\cdots$$

唯一奇点为 $z=0$；主部为 $2z^{-5}-\dfrac{4}{3}z^{-3}+\dfrac{4}{15}z^{-1}$，**有限多项**且最高负幂为 $-5$，故 $z=0$ 是 **5 阶极点**（pole of order 5）。留数为 $z^{-1}$ 的系数：

$$\operatorname{Res}_{z=0}f(z)=\frac{2^5}{5!}=\frac{4}{15}$$

**(3) $f(z)=\dfrac{8}{1+z^2}$**

解：由 $1+z^2=(z-i)(z+i)$，奇点为 $z=i$ 与 $z=-i$；分子 $8\neq0$，故二者都是**一阶极点（单极点，simple pole）**。用公式 $\operatorname{Res}_{z_0}f=\displaystyle\lim_{z\to z_0}(z-z_0)f(z)$：

$$\operatorname{Res}_{z=i}f(z)=\lim_{z\to i}\frac{8}{z+i}=\frac{8}{2i}=-4i,\qquad \operatorname{Res}_{z=-i}f(z)=\lim_{z\to-i}\frac{8}{z-i}=\frac{8}{-2i}=4i$$

---

## 三、期末复习要点

### 3.1 常见考点

1. 用比值法 / 根值法求收敛半径，并写出收敛圆盘；
2. 利用几何级数、指数函数、三角函数的麦克劳林级数求给定函数的泰勒级数与收敛半径（换元、提因子、部分分式、逐项求导/积分）；
3. 奇点法求收敛半径：$R=|z_0-z^*|$（$z^*$ 为中心最近的奇点）；
4. 洛朗级数：代换法（$e^{1/z}$ 型）、级数相乘、**分区域展开**（同一函数在不同圆环上洛朗级数不同）；
5. 孤立奇点的定位与分类（可去奇点 / $m$ 阶极点 / 本性奇点）及留数计算（Tutorial Q7）。

### 3.2 必背级数与公式

- 几何级数 $\dfrac{1}{1-z}=\displaystyle\sum_{n=0}^{\infty}z^n$（$|z|<1$）；当 $|z|>1$ 时用 $\dfrac1{1-z}=-\dfrac1z\cdot\dfrac1{1-1/z}=-\displaystyle\sum_{n=0}^{\infty}z^{-n-1}$；
- $e^z=\displaystyle\sum_{n=0}^{\infty}\frac{z^n}{n!}$，$\cos z=\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n)!}z^{2n}$，$\sin z=\displaystyle\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n+1)!}z^{2n+1}$（均为整函数，$R=\infty$）；
- $\cosh z=\displaystyle\sum_{n=0}^{\infty}\frac{z^{2n}}{(2n)!}$，$\sinh z=\displaystyle\sum_{n=0}^{\infty}\frac{z^{2n+1}}{(2n+1)!}$（$R=\infty$）；
- $\operatorname{Ln}(1+z)=\displaystyle\sum_{n=1}^{\infty}\frac{(-1)^{n-1}}{n}z^n$（$|z|<1$）；
- 收敛半径：$R=\dfrac1{L^*}$（比值法）或 $R=\dfrac1{\tilde L}$（根值法）；$R=|z_0-z^*|$（奇点距离法）；
- 泰勒系数：$a_n=\dfrac{f^{(n)}(z_0)}{n!}=\dfrac{1}{2\pi i}\displaystyle\oint_\gamma\dfrac{f(z)}{(z-z_0)^{n+1}}dz$；
- 留数：$\operatorname{Res}_{z_0}f=b_1$（洛朗级数中 $(z-z_0)^{-1}$ 的系数）；单极点 $f=p/q$：$\operatorname{Res}_{z_0}f=\dfrac{p(z_0)}{q'(z_0)}=\displaystyle\lim_{z\to z_0}(z-z_0)f(z)$。

### 3.3 易错点

1. 比值法 / 根值法是对**系数** $a_n$（不含 $(z-z_0)^n$）取极限，且收敛半径是极限的**倒数** $R=1/L^*$；
2. 展开中心必须与题目一致：先化成 $(z-z_0)$ 的表达式再套公式（如 $\dfrac1{4-z}$ 在 $z_0=7$ 处要写 $\dfrac{1}{-3-(z-7)}$，而不是 $\dfrac1{4-z}$ 直接展开）；
3. 几何级数要求 $|w|<1$：当区域在圆盘外（如 $|z|>1$）时必须把 $\dfrac1z$（或 $\dfrac1{z-z_0}$）提出，按 $\dfrac1{1-1/z}=\displaystyle\sum_{n=0}^{\infty}z^{-n}$ 展开，方向错了整题就错；
4. 求"所有"洛朗级数：先找出**全部奇点**，用奇点到中心的距离划分圆环，再在每个圆环上分别展开；
5. 符号易错：$\cos z=-\cos(z-\pi)$（展开 $\dfrac{\cos z}{(z-\pi)^2}$ 时）；$\dfrac1{4-z}=-\dfrac13\cdot\dfrac1{1+\frac{z-7}{3}}$ 的最终系数为 $\dfrac{(-1)^{n+1}}{3^{n+1}}$；
6. $\dfrac{\sin 2z}{z^6}$ 在 $z=0$ 处是 **5 阶**极点而不是 6 阶（$\sin 2z$ 在 $z=0$ 有一阶零点，$6-1=5$）；
7. 主部有无穷多项 → 本性奇点；主部有限多项、最高负幂为 $(z-z_0)^{-m}$ → $m$ 阶极点；主部为零 → 可去奇点；
8. 收敛半径边界 $|z-z_0|=R$ 上可能收敛也可能发散，题目一般不要求判定。

### 3.4 解题套路 / 模板

**模板 1：求泰勒级数（以 $z_0$ 为中心）**
1. 把函数变形为 $A\cdot\dfrac{1}{1-w(z)}$ 的形式（要求 $w(z_0)=0$）；
2. 用 $\dfrac{1}{1-w}=\displaystyle\sum_{n=0}^{\infty}w^n$（$|w|<1$）展开；
3. 整理成 $\displaystyle\sum a_n(z-z_0)^n$；收敛域由 $|w(z)|<1$ 解出，或由 $R=|z_0-z^*|$ 得到。
   *变体*：先对已知级数逐项求导 / 积分（如 $\dfrac{z}{(1+z)^3}=\dfrac z2\left(\dfrac1{1+z}\right)''$）。

**模板 2：求洛朗级数（以 $z_0$ 为中心，区域 $r_1<|z-z_0|<r_2$）**
1. 找出全部奇点，确定所在圆环；
2. 圆环"内边界以内"的部分按 $\displaystyle\sum w^n$（泰勒式）展开；
3. "外边界以外"的部分把 $\dfrac1{z-z_0}$ 提到分式外，按 $\dfrac1{1-w}=\displaystyle\sum_{n=0}^{\infty}w^n$（$w=\dfrac{1}{z-z_0}$ 型）展开；
4. 合并同次幂，写出最终级数与收敛区域。

**模板 3：求孤立奇点分类与留数**
1. 求使函数不解析的点（通常为分母零点）；
2. 在奇点处展开洛朗级数：主部无穷多项 → 本性奇点；主部有限且最高负幂 $-m$ → $m$ 阶极点；主部为零 → 可去奇点；
3. 留数 = $(z-z_0)^{-1}$ 的系数；单极点可直接用 $\displaystyle\lim_{z\to z_0}(z-z_0)f(z)=\frac{p(z_0)}{q'(z_0)}$。

### 3.5 补充（Tutorial 课前问答）

- $\operatorname{Ln}(z+1)$ 的解析域：$\mathbb C\setminus\{z=x+iy:y=0,\ x\le-1\}$；
- 为什么 $\operatorname{Ln}z=\ln|z|+i\operatorname{Arg}z$ 在 $\mathbb C\setminus\{z=x+iy:y=0,\ x\le0\}$ 上解析：① $\operatorname{Arg}z$ 在负实轴上不连续（从上方逼近负实轴取 $\pi$，从下方逼近取 $-\pi$）；② 也可用极坐标 Cauchy–Riemann 方程验证：对 $u=\ln r$，$v=\theta$，有 $\dfrac{\partial u}{\partial r}=\dfrac1r\dfrac{\partial v}{\partial\theta}$，$\dfrac{\partial v}{\partial r}=-\dfrac1r\dfrac{\partial u}{\partial\theta}$；
- 练习：$f(z)=\dfrac1{z^2-z}$ 在 $0<|z|<1$ 上的洛朗展开（Tutorial 留作练习）。参考：$\dfrac1{z^2-z}=-\dfrac1z\cdot\dfrac1{1-z}=-\displaystyle\sum_{n=0}^{\infty}z^{n-1}=-\dfrac1z-1-z-z^2-\cdots$；$1<|z|<\infty$ 上的情形可仿照"向外展开"自行练习。
