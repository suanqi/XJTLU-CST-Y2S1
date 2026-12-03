---
tags: [MTH101, 课程笔记, 期末复习]
week: 03
course: MTH101 Engineering Mathematics I
---

# Week 03 初等函数与复积分

> 本周对应 Lecture 5（初等复变函数 Elementary Complex Functions）与 Lecture 6（复平面上的线积分 Line Integrals in the Complex Plane），并整理 Tutorial 3 全部典型例题。教材：Kreyszig《Advanced Engineering Mathematics》。

## 一、讲义知识点（Lecture 5–6）

### 1. 初等复变函数（Lecture 5）

#### 1.1 多项式与有理函数（Polynomials and Rational Functions）

**多项式**：$f(z) = c_0 + c_1 z + c_2 z^2 + \cdots + c_n z^n$，其中 $c_0, c_1, \ldots, c_n \in \mathbb{C}$。

- 多项式是**整函数（entire function）**：在整个复平面上解析（analytic）。

**有理函数**：$f(z) = \dfrac{p(z)}{q(z)}$（$p, q$ 为多项式）。

- 除满足 $q(z) = 0$ 的点外处处解析；在 $q(z) = 0$ 处不解析。

#### 1.2 指数函数（The Exponential Function）$e^z$

由欧拉公式 $e^{iy} = \cos y + i\sin y$（$y \in \mathbb{R}$），对任意 $z = x + iy \in \mathbb{C}$ 定义

$$e^z = e^{x+iy} = e^x e^{iy} = e^x(\cos y + i\sin y).$$

**基本性质**：

- $z \in \mathbb{R}$ 时，$e^z$ 就是微积分（MTH013/MTH023）中学过的实指数函数；
- $e^z$ 是整函数（可用 C–R 方程（Cauchy–Riemann equations）验证）；
- 导数：$(e^z)' = e^z$；
- 指数律：$e^{z_1 + z_2} = e^{z_1} e^{z_2}$；
- $e^{2\pi i} = 1$；对任意 $y \in \mathbb{R}$，$|e^{iy}| = 1$；
- $e^z \neq 0$（指数函数永不为零）；
- 周期性：$e^{z + 2k\pi i} = e^z$，$k \in \mathbb{Z}$（以 $2\pi i$ 为周期）；
- 模：$|e^z| = e^x$（只由实部 $x$ 决定，与虚部 $y$ 无关）。

**基本区域（fundamental region）**：约定 $-\pi < y \le \pi$，集合 $\{ z \in \mathbb{C} \mid -\pi < y \le \pi \}$ 称为 $e^z$ 的基本区域（$z$ 平面上宽度为 $2\pi$ 的水平带形区域）。

**例（讲义）**：求 $z = 3 + 4i$ 时的 $e^z$ 与 $|e^z|$。

$$e^z = e^{3+4i} = e^3 e^{4i} = e^3(\cos 4 + i\sin 4) = e^3\cos 4 + i\, e^3\sin 4,$$

$$|e^z| = \sqrt{(e^3\cos 4)^2 + (e^3\sin 4)^2} = e^3.$$

一般地：$z = x + iy \Rightarrow |e^z| = \sqrt{(e^x\cos y)^2 + (e^x\sin y)^2} = e^x$。

#### 1.3 复对数（The Complex Logarithm）$\ln z$

对数定义为指数函数的反函数：若 $e^{\omega} = z$，则 $\ln z = \omega$。写 $\omega = u + iv$、$z = re^{i\theta}$，由 $e^{u+iv} = e^u e^{iv} = re^{i\theta}$ 得 $u = \ln r = \ln|z|$、$v = \theta + 2n\pi$（$n = 0, \pm 1, \pm 2, \ldots$），即

$$\ln z = \ln|z| + i\arg z.$$

- $\ln z$ 取无穷多个值，是**多值函数（multivalued function）**；
- **主值（principal value）**：$\mathrm{Ln}\, z = \ln|z| + i\,\mathrm{Arg}\, z$，其中主辐角 $\mathrm{Arg}\, z \in (-\pi, \pi]$；
- 所有值与主值的关系：$\ln z = \mathrm{Ln}\, z + 2n\pi i$，$n = 0, \pm 1, \pm 2, \ldots$

**例（讲义）**：求 $\ln 1$ 的所有值。由 $|1| = 1$、$\mathrm{Arg}\, 1 = 0$，

$$\ln 1 = \ln|1| + i(0 + 2n\pi) = 2n\pi i, \qquad n \in \mathbb{Z}.$$

**运算性质**（按“值集合”理解：左边每个值都包含在右边值集合中）：

$$\ln(z_1 z_2) = \ln z_1 + \ln z_2, \qquad \ln\!\left(\frac{z_1}{z_2}\right) = \ln z_1 - \ln z_2 \qquad (z_1, z_2 \neq 0).$$

⚠️ 把 $\ln$ 换成主值 $\mathrm{Ln}$ 时，上述等式**不一定成立**：

$$\mathrm{Ln}(z_1 z_2) = \mathrm{Ln}\, z_1 + \mathrm{Ln}\, z_2 \iff \mathrm{Arg}\, z_1 + \mathrm{Arg}\, z_2 \in (-\pi, \pi].$$

反例：$z_1 = z_2 = e^{\pi i} = -1$，则 $\mathrm{Ln}(z_1 z_2) = \mathrm{Ln}\, 1 = 0$，而 $\mathrm{Ln}\, z_1 + \mathrm{Ln}\, z_2 = \pi i + \pi i = 2\pi i \neq 0$。

**定理**：主值 $\mathrm{Ln}\, z$ 除 $z = 0$ 及负实轴上的点外处处解析，且

$$(\mathrm{Ln}\, z)' = \frac{1}{z}.$$

#### 1.4 幂函数（Power Functions）$z^c$

**定义**：对 $c \in \mathbb{C}$，$z \neq 0$，

$$z^c := e^{c\ln z}; \qquad a^c := e^{c\ln a} \quad (a \in \mathbb{C} \setminus \{0\}).$$

- 一般情形 $z^c$ 取无穷多个值，是**多值函数**；
- **主值**：$e^{c\,\mathrm{Ln}\, z}$。

**特殊情形——$c$ 为整数时单值**：

$$z^c = e^{c[\mathrm{Ln}\, z + 2n\pi i]} = e^{c\,\mathrm{Ln}\, z}\cdot e^{2\pi i \cdot nc} = e^{c\,\mathrm{Ln}\, z},$$

因为 $m = nc \in \mathbb{Z}$，$e^{2m\pi i} = 1$。例：$(2+i)^2 = 3+4i$，$i^{-2} = -1$。

**例（讲义）**：求 $i^i$ 的所有值。

$$\mathrm{Ln}\, i = \ln|i| + i\,\mathrm{Arg}(i) = 0 + i\frac{\pi}{2} = \frac{\pi i}{2},$$

$$i^i = e^{i\ln i} = e^{i(\mathrm{Ln}\, i + 2n\pi i)} = e^{i\left(\frac{\pi i}{2} + 2n\pi i\right)} = e^{-\frac{\pi}{2} - 2n\pi},$$

所以 $i^i$ 的所有值为 $e^{-(\pi/2 + 2n\pi)}$，$n \in \mathbb{Z}$（全部为实数！）。

#### 1.5 三角函数（Trigonometric Functions）

$$\cos z = \frac{e^{iz} + e^{-iz}}{2}, \qquad \sin z = \frac{e^{iz} - e^{-iz}}{2i}.$$

- $\cos z$、$\sin z$ 均为整函数；$z$ 为实数时与实三角函数一致。
- 恒等式与性质（讲义练习，由指数定义直接可证）：
  - $\cos^2 z + \sin^2 z = 1$；
  - $\cos(-z) = \cos z$，$\sin(-z) = -\sin z$（奇偶性）；
  - $\sin(z + 2\pi) = \sin z$，$\cos(z + 2\pi) = \cos z$（周期 $2\pi$）；
  - $(\cos z)' = -\sin z$，$(\sin z)' = \cos z$；
  - **$\sin z$、$\cos z$ 在 $\mathbb{C}$ 上无界**（与实三角函数有本质区别！）。

**其他三角函数**：

$$\tan z = \frac{\sin z}{\cos z}, \quad \cot z = \frac{\cos z}{\sin z}, \quad \sec z = \frac{1}{\cos z}, \quad \csc z = \frac{1}{\sin z}.$$

⚠️ 这些**不是整函数**（在分母为零处不解析）。

**实虚部分解**（讲义练习）：设 $z = x + iy$，则

$$\sin z = \sin x \cosh y + i\cos x \sinh y, \qquad |\sin z|^2 = \sin^2 x + \sinh^2 y.$$

推导：$\sin(x+iy) = \sin x \cos(iy) + \cos x \sin(iy)$，再用 $\cos(iy) = \cosh y$、$\sin(iy) = i\sinh y$。

**练习（讲义）**：确定 $\csc z$ 的解析区域。

解：$\csc z = \dfrac{1}{\sin z}$ 在 $\sin z \neq 0$ 处解析。由 $\sin z = 0 \iff e^{2iz} = 1 \iff z = n\pi$（$n \in \mathbb{Z}$），故 $\csc z$ 在 $\mathbb{C} \setminus \{n\pi : n \in \mathbb{Z}\}$ 上解析。

#### 1.6 双曲函数（Hyperbolic Functions）

$$\cosh z = \frac{e^{z} + e^{-z}}{2}, \qquad \sinh z = \frac{e^{z} - e^{-z}}{2}.$$

- 均为整函数；$z$ 为实数时与实双曲函数一致。
- 恒等式与性质（讲义练习）：
  - $\cosh^2 z - \sinh^2 z = 1$；
  - $(\cosh z)' = \sinh z$，$(\sinh z)' = \cosh z$；
  - $\cosh(-z) = \cosh z$，$\sinh(-z) = -\sinh z$；
  - 与三角函数的互化公式：

$$\cosh(iz) = \cos z, \quad \sinh(iz) = i\sin z, \qquad \cos(iz) = \cosh z, \quad \sin(iz) = i\sinh z.$$

**其他双曲函数**：$\tanh z = \dfrac{\sinh z}{\cosh z}$，$\coth z = \dfrac{\cosh z}{\sinh z}$，$\mathrm{sech}\, z = \dfrac{1}{\cosh z}$，$\mathrm{csch}\, z = \dfrac{1}{\sinh z}$。⚠️ 均非整函数。

**实虚部分解**（Tutorial 例 3 将证明）：

$$\cosh z = \cosh x \cos y + i\sinh x \sin y.$$

#### 1.7 初等函数速查表

| 函数 | 定义 / 主值 | 解析性要点 |
| --- | --- | --- |
| 多项式 | $c_0 + c_1 z + \cdots + c_n z^n$ | 整函数 |
| 有理函数 | $\dfrac{p(z)}{q(z)}$ | 除 $q(z)=0$ 的点外解析 |
| $e^z$ | $e^x(\cos y + i\sin y)$ | 整函数；周期 $2\pi i$；恒不为 $0$ |
| $\ln z$ | $\ln\lvert z\rvert + i\arg z$ | 多值；主值 $\mathrm{Ln}\, z$ 除 $0$ 与负实轴外解析，$(\mathrm{Ln}\, z)'=\dfrac{1}{z}$ |
| $z^c$ | $e^{c\ln z}$（主值 $e^{c\,\mathrm{Ln}\, z}$） | 一般多值；$c$ 为整数时单值 |
| $\sin z$ | $\dfrac{e^{iz}-e^{-iz}}{2i}$ | 整函数；无界 |
| $\cos z$ | $\dfrac{e^{iz}+e^{-iz}}{2}$ | 整函数；无界 |
| $\tan,\cot,\sec,\csc$ | 由 $\sin z$、$\cos z$ 的商或倒数定义 | 非整函数 |
| $\cosh z$ | $\dfrac{e^{z}+e^{-z}}{2}$ | 整函数 |
| $\sinh z$ | $\dfrac{e^{z}-e^{-z}}{2}$ | 整函数 |
| $\tanh,\coth,\mathrm{sech},\mathrm{csch}$ | 由 $\cosh z$、$\sinh z$ 的商或倒数定义 | 非整函数 |

### 2. 复平面上的线积分（Lecture 6）

#### 2.1 曲线的参数化（Parametrization of a Curve）

复平面上曲线 $\gamma$ 的参数化：

$$z(t) = x(t) + iy(t), \qquad t \in [a, b].$$

**例**：$z(t) = t + 3ti$，$0 \le t \le 2$，表示直线 $y = 3x$ 上从 $(0,0)$ 到 $(2,6)$ 的线段。

**光滑曲线（smooth curve）**：$z(t)$ 有连续导数，且

$$\dot z(t) = \frac{dz}{dt} = \dot x(t) + i\dot y(t), \qquad \dot x(t) = \frac{dx}{dt},\ \ \dot y(t) = \frac{dy}{dt}.$$

**例**：$z(t) = \cos t + i\sin t$，$t \in [0, 2\pi)$，表示圆心 $z_0 = 0$、半径 $1$ 的圆；$t$ 增大时点沿圆周**逆时针（counterclockwise）**运动，即该参数化给出逆时针定向。

#### 2.2 复线积分（Complex Line Integrals）的定义

设 $\gamma : [a,b] \to \mathbb{C}$，分割 $a = t_0 < t_1 < \cdots < t_n = b$，$z_m = \gamma(t_m)$，$\Delta z_m = z_m - z_{m-1}$（$m = 1, \ldots, n$）。定义

$$\int_\gamma f(z)\, dz = \lim_{n \to \infty} \sum_{m=1}^{n} f(\zeta_m)\, \Delta z_m,$$

其中 $\zeta_m$ 是 $\gamma$ 上介于 $z_{m-1}$ 与 $z_m$ 之间的点。若 $\gamma$ 是**闭路径**，常记作 $\displaystyle \oint_\gamma f(z)\, dz$。

#### 2.3 ML 不等式（The ML-Inequality）

**定理**：设 $f$ 在区域 $D$ 上有界，即存在 $M > 0$ 使得 $|f(z)| \le M$（$\forall z \in D$），$\gamma$ 的长度为 $L$，则

$$\left| \int_\gamma f(z)\, dz \right| \le ML.$$

（可用于估计积分上界；证明留作练习。）

**例（讲义）**：$\gamma$ 为从 $0$ 到 $1+i$ 的线段，求 $\displaystyle\int_\gamma z^2\, dz$ 的一个上界。

解：$L = \sqrt{(1-0)^2 + (1-0)^2} = \sqrt{2}$；在 $\gamma$ 上 $|z| \le \sqrt{2}$，故 $|z^2| = |z|^2 \le 2$，取 $M = 2$，得

$$\left| \int_\gamma z^2\, dz \right| \le 2\sqrt{2}.$$

#### 2.4 参数化积分法（Integration by Parametrization）

**定理（Integration by use of path）**：设 $\gamma$ 为**分段光滑路径**（有限条光滑曲线首尾相接），由 $z(t)$（$t \in [a,b]$）表示，$f$ 在 $\gamma$ 上连续，则

$$\int_\gamma f(z)\, dz = \int_a^b f(z(t))\, \dot z(t)\, dt, \qquad \dot z(t) = \dot x(t) + i\dot y(t).$$

**计算四步**：

1. 把路径 $\gamma$ 写成参数式 $z(t)$，$t \in [a,b]$；
2. 求导 $\dot z(t) = \dfrac{dz}{dt}$；
3. 把 $z(t)$ 代入 $f(z)$；
4. 对 $t$ 从 $a$ 到 $b$ 积分 $f(z(t))\,\dot z(t)$。

#### 2.5 线积分的基本性质（Basic Properties of Line Integrals）

1. **线性性**：$f_1, f_2$ 在 $\gamma$ 上连续，$K_1, K_2 \in \mathbb{C}$，则

$$\int_\gamma [K_1 f_1(z) + K_2 f_2(z)]\, dz = K_1 \int_\gamma f_1(z)\, dz + K_2 \int_\gamma f_2(z)\, dz.$$

2. **反向路径**：$-\gamma$ 表示与 $\gamma$ 定向相反的路径，则

$$\int_{-\gamma} f(z)\, dz = -\int_\gamma f(z)\, dz.$$

3. **路径分割**：$\gamma = \gamma_1 \cup \gamma_2$，则

$$\int_\gamma f(z)\, dz = \int_{\gamma_1} f(z)\, dz + \int_{\gamma_2} f(z)\, dz.$$

**例（讲义例题）**：$\gamma = \gamma_1 \cup \gamma_2 \cup \gamma_3$ 为逆时针定向的三角形路径：$\gamma_1$ 是 $0 \to 1+i$ 的线段，$\gamma_2$ 是 $1+i \to 2i$ 的线段，$\gamma_3$ 是 $2i \to 0$ 的线段。计算 $\displaystyle\oint_\gamma \bar z\, dz$。

解：参数化

$$z_1(t) = t + it,\ t \in [0,1]; \qquad z_2(t) = t + i(2-t),\ t \in [0,1]; \qquad z_3(t) = it,\ t \in [0,2].$$

注意：$z_2$ 实际从 $2i$ 走到 $1+i$、$z_3$ 从 $0$ 走到 $2i$，方向与 $\gamma_2, \gamma_3$ 相反，相应积分须加负号。$\dot z_1 = 1+i$，$\dot z_2 = 1-i$，$\dot z_3 = i$，故

$$\oint_\gamma \bar z\, dz = \int_0^1 (t-it)(1+i)\,dt \;-\; \int_0^1 \big[t - i(2-t)\big](1-i)\,dt \;-\; \int_0^2 (-it)\, i\, dt = 1 + (1+2i) - 2 = 2i.$$

⚠️ **注意路径方向**：方向反了积分要变号。$\gamma_2$ 也可参数化为 $z_2(t) = (1-t) + i(1+t)$（$t \in [0,1]$，方向 $1+i \to 2i$，无需加负号，得 $1+2i$）；$\gamma_3$ 也可参数化为 $z_3(t) = (2-t)i$（$t \in [0,2]$，得 $-2$），结果相同。

#### 2.6 解析函数的积分（Integration of Analytic Functions）

**简单闭路径（simple closed path）**：闭路径，且不与自身相交或相触。

**单连通区域（simply connected domain）**：$D$ 中任意简单闭曲线所包围的点全属于 $D$。

**复微积分基本定理（Fundamental Theorem of Calculus）**：设 $f$ 在单连通区域 $D$ 上解析，则存在 $D$ 上的解析函数 $F$，使得

1. $F'(z) = f(z)$（$z \in D$）；
2. 对 $D$ 中起点为 $z_1$、终点为 $z_2$ 的任意路径 $\gamma$，

$$\int_\gamma f(z)\, dz = F(z_2) - F(z_1).$$

**推论（路径无关性，path independence）**：解析函数的线积分只取决于起点 $z_1$ 与终点 $z_2$，与路径无关。

**例（讲义例题）**：$A = \mathbb{C} \setminus \{ z \in \mathbb{C} \mid \mathrm{Im}\, z = 0,\ \mathrm{Re}\, z \le 0 \}$（即挖去原点与负实轴的复平面）。求 $\displaystyle\int_\gamma \frac{1}{z}\, dz$，其中 $\gamma$ 是 $A$ 中从 $z_1 = -i$ 到 $z_2 = i$ 的路径。

解：$f(z) = \dfrac{1}{z}$ 在 $A$ 上解析，故对 $A$ 中任意从 $-i$ 到 $i$ 的路径 $\gamma$，

$$\int_\gamma \frac{1}{z}\, dz = \mathrm{Ln}(i) - \mathrm{Ln}(-i) = i\,\mathrm{Arg}(i) - i\,\mathrm{Arg}(-i) = i\frac{\pi}{2} - i\left(-\frac{\pi}{2}\right) = \pi i.$$

## 二、典型例题（Tutorial 3）

### 例 1 【考点：指数函数的实部与虚部】

求 $f(z)$ 的实部与虚部（$z = x + iy$）。

**(1)** $f(z) = e^{-\pi z}$：

$$f(z) = e^{-\pi(x+iy)} = e^{-\pi x} e^{-i\pi y} = e^{-\pi x}\big(\cos(-\pi y) + i\sin(-\pi y)\big) = e^{-\pi x}(\cos \pi y - i\sin \pi y),$$

$$\mathrm{Re}\, f = e^{-\pi x}\cos(\pi y), \qquad \mathrm{Im}\, f = -e^{-\pi x}\sin(\pi y).$$

**(2)** $f(z) = \exp(z^2)$：由 $z^2 = (x^2 - y^2) + 2ixy$，

$$f(z) = e^{x^2-y^2} e^{2ixy} = e^{x^2-y^2}\big(\cos(2xy) + i\sin(2xy)\big),$$

$$\mathrm{Re}\, f = e^{x^2-y^2}\cos(2xy), \qquad \mathrm{Im}\, f = e^{x^2-y^2}\sin(2xy).$$

**套路**：把函数化为 $e^{u+iv} = e^u(\cos v + i\sin v)$，直接读出实部、虚部。

### 例 2 【考点：解指数方程；对数多值】

**(1)** 求 $e^z = 4+3i$ 的所有解。

$$z = \ln(4+3i) = \mathrm{Ln}(4+3i) + 2n\pi i = \ln 5 + i\arctan\frac{3}{4} + 2n\pi i, \quad n \in \mathbb{Z}.$$

（$|4+3i| = 5$，$\mathrm{Arg}(4+3i) = \arctan\dfrac{3}{4}$。）

**(2)** 求 $\ln(-2)$ 的所有值。

$$\ln(-2) = \mathrm{Ln}(-2) + 2n\pi i = \ln 2 + i(2n+1)\pi, \quad n \in \mathbb{Z}.$$

（$|-2| = 2$，$\mathrm{Arg}(-2) = \pi$。）

**套路**：$e^z = w \iff z = \ln|w| + i(\mathrm{Arg}\, w + 2n\pi)$；求 $\ln w$ 的所有值同样不要漏掉 $+2n\pi i$（多值性）。

### 例 3 【考点：双曲函数实虚部分解（恒等式证明）】

证明：$z = x + iy$ 时，$\cosh z = \cosh x \cos y + i\sinh x \sin y$。

**关键步骤**：

$$\cosh z = \frac{e^{x+iy} + e^{-(x+iy)}}{2} = \frac{e^x(\cos y + i\sin y) + e^{-x}(\cos y - i\sin y)}{2}$$

$$= \cos y \cdot \frac{e^x + e^{-x}}{2} + i\sin y \cdot \frac{e^x - e^{-x}}{2} = \cosh x \cos y + i\sinh x \sin y. \quad \blacksquare$$

（该公式是解 $\cosh z = w$ 类方程、求 $\cosh z$ 实虚部的核心工具。）

### 例 4 【考点：调和函数（Laplace 方程）验证】

验证 $u = \cos x \sinh y$ 是调和函数（harmonic function）。

$$u_x = -\sin x \sinh y, \quad u_{xx} = -\cos x \sinh y; \qquad u_y = \cos x \cosh y, \quad u_{yy} = \cos x \sinh y,$$

$$\Delta u = u_{xx} + u_{yy} = -\cos x \sinh y + \cos x \sinh y = 0. \quad \blacksquare$$

**套路**：求二阶偏导并验证 $\Delta u = 0$。（注：$\cos x \sinh y = \mathrm{Im}(\sin z)$，是 $\sin z$ 的虚部。）

### 例 5 【考点：多值函数的代数表示（写成 $a+bi$ 形式）】

求下列各数的代数表示（algebraic representation）。

**(1)** $\ln(e^i)$：$|e^i| = 1$，$\mathrm{Arg}(e^i) = 1$（注意：$1$ 弧度，不是 $1$ 度），

$$\ln(e^i) = \ln 1 + i(1 + 2n\pi) = (1 + 2n\pi)i, \quad n \in \mathbb{Z}.$$

**(2)** $(1+i)^{1-i} = e^{(1-i)\ln(1+i)}$，其中 $\ln(1+i) = \ln\sqrt{2} + i\left(\dfrac{\pi}{4} + 2n\pi\right)$，

$$(1-i)\ln(1+i) = \left(\ln\sqrt{2} + \frac{\pi}{4} + 2n\pi\right) + i\left(\frac{\pi}{4} + 2n\pi - \ln\sqrt{2}\right),$$

$$(1+i)^{1-i} = \sqrt{2}\, e^{\frac{\pi}{4} + 2n\pi}\left[ \cos\left(\frac{\pi}{4} - \ln\sqrt{2}\right) + i\sin\left(\frac{\pi}{4} - \ln\sqrt{2}\right) \right], \quad n \in \mathbb{Z}.$$

**(3)** $\cos(-2-i)$：用 $\cos(iz) = \cosh z$、$\sin(iz) = i\sinh z$ 及和角公式，

$$\cos(-2-i) = \cos(-2)\cosh(-1) - i\sin(-2)\sinh(-1) = \cos 2 \cosh 1 - i\sin 2 \sinh 1.$$

**(4)** $\cosh(-1+2i)$：用例 3 的公式（$x = -1$，$y = 2$），

$$\cosh(-1+2i) = \cosh(-1)\cos 2 + i\sinh(-1)\sin 2 = \cosh 1 \cos 2 - i\sinh 1 \sin 2.$$

**套路**：三角/双曲函数化指数定义或直接套实虚部分解公式；多值函数记得保留 $n \in \mathbb{Z}$。

### 例 6 【考点：解复方程（对数 / 三角 / 双曲）】

**(1)** 解 $\ln z = 4 - 3i$。

比较 $\ln z = \ln|z| + i\arg z$ 与 $4-3i$ 的实部、虚部：$\ln|z| = 4$，$\arg z = -3$，故

$$z = e^4 e^{-3i} = e^4(\cos 3 - i\sin 3).$$

**(2)** 解 $\sin z = 100$。

由 $\sin z = \sin x\cosh y + i\cos x\sinh y$，比较实虚部：

$$\cos x \sinh y = 0, \qquad \sin x \cosh y = 100.$$

若 $\sinh y = 0$ 则 $y = 0$，此时需 $\sin x = 100$，不可能；故 $\cos x = 0$，即 $x = \dfrac{\pi}{2} + n\pi$，$\sin x = \pm 1$。若 $\sin x = -1$ 则 $\cosh y = -100$，无解（$\cosh y > 0$）。故 $x = \dfrac{\pi}{2} + 2n\pi$（$\sin x = 1$），$\cosh y = 100$，得

$$z = \frac{\pi}{2} + 2n\pi + i\cosh^{-1}(100), \quad n \in \mathbb{Z}.$$

（注：$\cosh y = 100$ 是偶函数方程，$y = -\cosh^{-1}(100)$ 亦为解，官方答案只列正号；且 $\cosh^{-1}(100) = \ln(100 + \sqrt{9999})$。）

**(3)** 解 $\cosh z = 1$。

由例 3 公式：$\cosh x \cos y = 1$，$\sinh x \sin y = 0$。

- 若 $\sinh x = 0$，则 $x = 0$，$1 = \cosh z = \cos y$，得 $y = 2k\pi$；
- 若 $\sin y = 0$，则 $y = k\pi$，$\cosh x \cos y = \pm \cosh x = 1$；因 $\cosh x > 0$（$\forall x \in \mathbb{R}$），得 $\cosh x = 1 \Rightarrow x = 0$（此时需 $\cos y = 1$，即 $y = 2k\pi$）。

综上

$$z = 2k\pi i, \quad k \in \mathbb{Z}.$$

**套路**：把 $\sin z$、$\cosh z$ 等按实虚部分解 → 实部、虚部分别相等 → 讨论退化情形（$\sinh y = 0 \iff y = 0$、$\cosh x > 0$、$\cos x = 0$ 等）。

### 例 7 【考点：参数化的几何意义】

**(1)** $z(t) = (1+2i)t = t + 2ti$（$2 \le t \le 5$）：即 $x(t) = t$，$y(t) = 2t$，$y = 2x$，是直线 $y = 2x$ 上从 $(2,4)$ 到 $(5,10)$ 的线段。

**(2)** $z(t) = 2 + 4e^{\pi i t/2}$（$0 \le t \le 2$）：圆心 $2$、半径 $4$ 的圆的上半部分（辐角从 $0$ 到 $\pi$），逆时针定向。

**套路**：$z(t) = z_0 + at$ 是线段（$a$ 为方向向量对应的复数）；$z(t) = z_0 + Re^{it}$ 是圆/圆弧，$t$ 的范围决定弧长与方向。

### 例 8 【考点：由几何描述写参数化】

**(1)** 圆 $\lvert z - 2 + i \rvert = 2$ 的上半部分（圆心 $2-i$，半径 $2$）：

$$z(t) = 2 - i + 2e^{it}, \qquad t \in [0, \pi].$$

**(2)** 抛物线 $y = 1 - \dfrac{1}{4}x^2$（$-2 \le x \le 2$）：令 $x = t$，

$$z(t) = t + i\left(1 - \frac{t^2}{4}\right), \qquad t \in [-2, 2].$$

**套路**：圆/圆弧用 $z_0 + Re^{it}$；函数图像 $y = g(x)$ 用 $z(t) = t + ig(t)$。

### 例 9 【考点：分段路径参数化 + 线积分】

$\gamma = \gamma_1 \cup \gamma_2 \cup \gamma_3$ 逆时针定向，$z_1 = -2$、$z_2 = -3i$、$z_3 = 2$；$\gamma_1$：$-2 \to -3i$ 的线段，$\gamma_2$：$-3i \to 2$ 的线段，$\gamma_3$：圆心 $0$、半径 $2$ 的上半圆。计算 $\displaystyle\oint_\gamma z\, dz$。

**参数化**：

- $\gamma_1$：$z(t) = t - i\left(\dfrac{3}{2}t + 3\right)$，$t \in [-2, 0]$（过 $(-2,0)$、$(0,-3)$ 的直线 $y = -\dfrac{3}{2}x - 3$），$\dot z(t) = 1 - \dfrac{3}{2}i$；
- $\gamma_2$：$z(t) = t + i\left(\dfrac{3}{2}t - 3\right)$，$t \in [0, 2]$，$\dot z(t) = 1 + \dfrac{3}{2}i$；
- $\gamma_3$：$z(t) = 2\cos t + 2i\sin t = 2e^{it}$，$t \in [0, \pi]$，$\dot z(t) = 2ie^{it}$。

**计算**：

$$\int_{\gamma_1} z\, dz = \int_{-2}^{0} \left[t - i\left(\frac{3}{2}t+3\right)\right]\left(1-\frac{3}{2}i\right) dt = -\frac{13}{2},$$

$$\int_{\gamma_2} z\, dz = \int_{0}^{2} \left[t + i\left(\frac{3}{2}t-3\right)\right]\left(1+\frac{3}{2}i\right) dt = \frac{13}{2},$$

$$\int_{\gamma_3} z\, dz = \int_{0}^{\pi} 2e^{it}\cdot 2ie^{it}\, dt = 4i\int_0^\pi e^{2it}\, dt = 2\big[e^{2it}\big]_0^\pi = 2(e^{2\pi i} - 1) = 0.$$

$$\oint_\gamma z\, dz = -\frac{13}{2} + \frac{13}{2} + 0 = 0.$$

（$z$ 是整函数，闭路径积分为 $0$，与复微积分基本定理一致。）

### 例 10 【考点：非解析函数用参数化；解析函数用基本定理】

**(1)** $\displaystyle\int_\gamma \mathrm{Re}\, z\, dz$，$\gamma$：抛物线 $y = 1 + \dfrac{1}{2}(x-1)^2$ 从 $1+i$ 到 $3+3i$。

$\mathrm{Re}\, z$ 非解析 → 参数化：$z(t) = t + i\left[1 + \dfrac{(t-1)^2}{2}\right]$，$t \in [1,3]$；$\dot z(t) = 1 + (t-1)i$，$\mathrm{Re}\, z = t$，

$$\int_\gamma \mathrm{Re}\, z\, dz = \int_1^3 t\big[1 + (t-1)i\big]\, dt = 4 + \frac{14}{3}i.$$

**(2)** $\displaystyle\int_\gamma \mathrm{Im}\, z^2\, dz$，$\gamma$：逆时针三角形 $0 \to 1 \to i \to 0$。

先判断解析性：$\mathrm{Im}\, z^2 = 2xy$（取 $u = 2xy$，$v = 0$），$u_x = 2y \ne v_y = 0$，C–R 方程不成立 → 处处不解析 → 必须逐段参数化。

- $\gamma_1$（$0 \to 1$，$y = 0$）：被积函数为 $0$，积分为 $0$；
- $\gamma_2$（$1 \to i$）：$z(t) = (1-t) + it$，$t \in [0,1]$；$\dot z = -1 + i$，$\mathrm{Im}\, z^2 = 2xy = 2(1-t)t$，

$$\int_{\gamma_2} \mathrm{Im}\, z^2\, dz = \int_0^1 (2t - 2t^2)(-1+i)\, dt = -\frac{1}{3} + \frac{1}{3}i;$$

- $\gamma_3$（$i \to 0$，$x = 0$）：积分为 $0$。

$$\int_\gamma \mathrm{Im}\, z^2\, dz = 0 + \left(-\frac{1}{3} + \frac{1}{3}i\right) + 0 = \frac{-1+i}{3}.$$

（$\gamma_2$ 也可参数化为 $z(t) = t + i(1-t)$，$t \in [0,1]$，结果相同。）

**(3)** $\displaystyle\int_\gamma e^z\, dz$，$\gamma$：从 $\pi i$ 到 $2\pi i$ 的最短路径。

$e^z$ 是整函数 → 用复微积分基本定理：

$$\int_\gamma e^z\, dz = \big[e^z\big]_{\pi i}^{2\pi i} = e^{2\pi i} - e^{\pi i} = 1 - (-1) = 2.$$

**(4)\*** $\displaystyle\int_\gamma \sec^2 z\, dz$，$\gamma$：从 $\dfrac{\pi}{4}$ 到 $\dfrac{\pi i}{4}$ 的任意路径。

**思路**：$\sec^2 z = (\tan z)'$。$\sec^2 z$ 在 $\cos z \ne 0$ 处解析（零点为 $\dfrac{\pi}{2} + n\pi$）；由 Cauchy 积分公式与 Morera 定理可证（见答案附录）绕过零点的任意闭路径积分为 $0$，故积分与路径无关，取原函数 $\tan z$：

$$\int_\gamma \sec^2 z\, dz = \big[\tan z\big]_{\pi/4}^{\pi i/4} = \tan\frac{\pi i}{4} - \tan\frac{\pi}{4} = i\tanh\frac{\pi}{4} - 1 = -1 + i\,\frac{e^{\pi/2} - 1}{e^{\pi/2} + 1}.$$

（用到 $\tan(iz) = i\tanh z$，$\tanh\dfrac{\pi}{4} = \dfrac{e^{\pi/2}-1}{e^{\pi/2}+1}$。）

**Morera 定理（Morera's Theorem，Cauchy 积分定理之逆）**：若 $f$ 在单连通区域 $D$ 上连续，且对 $D$ 中每条闭路径 $C$ 都有 $\displaystyle\oint_C f(z)\, dz = 0$，则 $f$ 在 $D$ 上解析。

## 三、期末复习要点

### 3.1 高频考点

1. $e^z$ 的定义、$|e^z| = e^x$、周期 $2\pi i$、求实部虚部（例 1）。
2. 复对数：$\ln z = \ln|z| + i\arg z$ 的多值性；主值 $\mathrm{Ln}\, z$ 及 $\ln z = \mathrm{Ln}\, z + 2n\pi i$；$\mathrm{Ln}$ 的解析区域与导数 $(\mathrm{Ln}\, z)' = 1/z$。
3. 幂函数 $z^c = e^{c\ln z}$：求所有值（如 $i^i = e^{-(\pi/2 + 2n\pi)}$）；$c$ 为整数时单值的理由。
4. 三角/双曲函数的指数定义、恒等式、互化公式（$\cos(iz) = \cosh z$ 等）、实虚部分解式（$\sin z$、$\cosh z$）、无界性。
5. 解复方程：$\ln z = w$、$\sin z = w$、$\cosh z = w$（实虚部比较法，注意退化情形）。
6. 曲线参数化：线段、圆/圆弧、抛物线；参数化与几何描述互译；定向（逆/顺时针）。
7. 线积分：定义（黎曼和极限）、参数化四步法、三大性质（线性、反向、分割）、ML 不等式。
8. 解析函数的积分：复微积分基本定理、路径无关性；找原函数代端点。

### 3.2 易错点

- **对数多值性**：$\ln$ 的结果必须带 $+2n\pi i$；只有主值 $\mathrm{Ln}$ 唯一。$\ln 1 = 2n\pi i \neq 0$！
- $\mathrm{Ln}(z_1 z_2) \neq \mathrm{Ln}\, z_1 + \mathrm{Ln}\, z_2$（一般情形）；成立条件为 $\mathrm{Arg}\, z_1 + \mathrm{Arg}\, z_2 \in (-\pi, \pi]$。
- 复三角函数/双曲函数**无界**：$\sin z = 100$ 有解；不能按实函数直觉判断“无解”。
- $\sin z = 0 \iff z = n\pi$（$n \in \mathbb{Z}$，不只 $0, \pi$），所以 $\csc z$ 在所有 $n\pi$ 处不解析。
- **路径方向**：反向路径积分变号；参数化方向与题意相反时要加负号（讲义 $\oint \bar z\, dz$ 例题中的 $\gamma_2, \gamma_3$）。
- **先判断解析性再选方法**：$\mathrm{Re}\, z$、$\bar z$、$\mathrm{Im}\, z^2$ 不解析 → 只能参数化；解析函数 → 优先基本定理（找原函数），与路径无关。
- $\mathrm{Arg}(e^i) = 1$（1 弧度，不是度数）；$\ln(e^i)$ 的所有值为 $(1 + 2n\pi)i$，主值为 $i$。
- 求 $z^c$ 所有值不要丢因子 $e^{2n\pi c i}$；$c$ 非整数时必为多值。
- $|e^z| = e^x$ 与虚部 $y$ 无关；计算 $\lvert z^c \rvert$ 用定义 $\lvert z^c \rvert = \lvert e^{c\ln z} \rvert = e^{\mathrm{Re}(c\ln z)}$，不要想当然写成 $\lvert z \rvert^c$。
- 分段路径要逐段积分再相加；ML 不等式用于“估计上界”，$L$ 是路径长度（如 $0 \to 1+i$ 线段 $L = \sqrt{2}$）。

### 3.3 解题套路 / 模板

- **求实部虚部**：$z = x+iy$ 代入 → $e^{u+iv} = e^u(\cos v + i\sin v)$ → 分离实虚。
- **解 $e^z = w$**：$z = \ln|w| + i(\mathrm{Arg}\, w + 2n\pi)$，$n \in \mathbb{Z}$。
- **求 $\ln w$ 所有值**：$\ln|w| + i(\mathrm{Arg}\, w + 2n\pi)$。
- **求 $w^c$ 所有值**：$w^c = e^{c(\mathrm{Ln}\, w + 2n\pi i)}$ → 化为 $e^{\text{实部} + i\cdot\text{虚部}}$ → $e^{\text{实部}}[\cos(\cdot) + i\sin(\cdot)]$。
- **解 $\ln z = w$**：$\ln|z| = \mathrm{Re}\, w$、$\arg z = \mathrm{Im}\, w$ ⇒ $z = e^{\mathrm{Re}\, w} e^{i\,\mathrm{Im}\, w}$。
- **解 $\sin z = w$ / $\cosh z = w$**：套实虚部分解式 → 实虚部分别相等 → 讨论退化情形（$\sinh y = 0$、$\cos x = 0$、$\cosh x > 0$ 等）。
- **线积分四步**：参数化 $z(t)$ → 求 $\dot z(t)$ → 代入 $f(z(t))$ → 实积分 $\int_a^b$；分段路径逐段做再加总。
- **解析函数线积分**：找原函数 $F$（$F' = f$）→ 答案 $= F(\text{终点}) - F(\text{起点})$。
- **估计积分上界**：ML 不等式 $\left|\int_\gamma f\, dz\right| \le ML$，$L$ 为路径长度，$M$ 取 $\lvert f \rvert$ 在路径上的上界。
