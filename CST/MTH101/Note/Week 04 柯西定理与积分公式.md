---
tags: [MTH101, 课程笔记, 期末复习]
week: 04
course: MTH101 Engineering Mathematics I
---

# Week 04 柯西定理与积分公式

> 本周内容对应教材 Kreyszig《Advanced Engineering Mathematics》第 14 章核心部分：**Cauchy 积分定理（Cauchy's Integral Theorem）**与 **Cauchy 积分公式（Cauchy's Integral Formula）**及其对导数的推广，是复积分求值与整个复分析理论的基石。

---

## 1. 讲义部分（Lecture 7 & 8）

### 1.1 Cauchy 积分定理（Cauchy's Integral Theorem）

**定理（Cauchy 积分定理）**：若 $f(z)$ 在单连通域（simply connected domain）$D$ 上解析（analytic），则对 $D$ 内任意**简单闭路径（simple closed path）** $\gamma$，有

$$
\oint_{\gamma} f(z)\,dz = 0 .
$$

**直接推论**：由于 $e^z,\ \cos z,\ \sinh z,\ z^n+1\ (n\ge 0)$ 等函数在整个复平面解析，故沿任何闭路径都有

$$
\oint_{\gamma} e^z\,dz = 0,\qquad \oint_{\gamma} \cos z\,dz = 0,\qquad \oint_{\gamma} \sinh z\,dz = 0,\qquad \oint_{\gamma} (z^n+1)\,dz = 0,\ \dots
$$

**证明思路（Green 定理 + Cauchy–Riemann 方程）**：设 $f = u + iv$，则

$$
\oint_{\gamma} f(z)\,dz = \oint_{\gamma} (u+iv)(dx+i\,dy)
= \oint_{\gamma} (u\,dx - v\,dy) + i\oint_{\gamma} (v\,dx + u\,dy).
$$

对实部用 Green 定理（$D$ 为 $\gamma$ 所围区域）：

$$
\oint_{\gamma} u\,dx - v\,dy = \iint_D (-v_x - u_y)\,dxdy = 0,
$$

因为 C–R 方程给出 $u_y = -v_x$；对虚部同理：

$$
\oint_{\gamma} v\,dx + u\,dy = \iint_D (u_x - v_y)\,dxdy = 0,
$$

因为 C–R 方程给出 $u_x = v_y$。两部分均为 0，故积分为 0。

**"单连通"条件必不可少**。反例：$f(z)=\dfrac{1}{z}$ 在**去心圆盘** $D=\{z: 0<|z|<R\}$ 上解析，但 $D$ **不是单连通域**（原点被挖去，构成一个"洞"），故不能直接用 Cauchy 定理。取 $\gamma_2$ 为单位圆（圆心 0，逆时针），参数化 $z(t)=e^{it}$，$t\in[0,2\pi]$，$z'(t)=ie^{it}$，得

$$
\oint_{\gamma_2} \frac{1}{z}\,dz = \int_0^{2\pi} \frac{1}{e^{it}}\, ie^{it}\,dt = \int_0^{2\pi} i\,dt = 2\pi i \neq 0 .
$$

对比：**圆心为 2、半径为 1 的圆 $\gamma_1$** 不包含原点，可找到包含 $\gamma_1$ 的单连通域使 $1/z$ 解析，故 $\oint_{\gamma_1} \frac{1}{z}\,dz = 0$。

> ⭐ **重要结论**：对逆时针（正向）简单闭曲线 $\gamma$，$\dfrac{1}{z}$ 的积分只取两个可能值：
>
> $$
> \oint_{\gamma} \frac{1}{z}\,dz =
> \begin{cases}
> 0, & \text{原点在 } \gamma \text{ 之外},\\[4pt]
> 2\pi i, & \text{原点在 } \gamma \text{ 之内}.
> \end{cases}
> $$

### 1.2 积分与路径无关（Independence of Path）

**定理**：若 $f(z)$ 在单连通域 $D$ 上解析，则 $f(z)$ 在 $D$ 内的积分**与路径无关**，只与起终点有关。

证明思路：连接两条路径 $C_1$（去程）、$C_2$（回程）构成闭路径，对 $C_1 - C_2$ 应用 Cauchy 定理得 $\int_{C_1} f\,dz = \int_{C_2} f\,dz$。

### 1.3 多重连通域上的 Cauchy 定理（Multiply Connected Domains）

- 一个 **$p$ 重连通域（$p$-fold connected domain）** 有 $p$ 条互不相交的边界和 $p-1$ 个"洞"（holes）。
- **定理（双连通域）**：设 $D$ 为双连通域（doubly connected），内外边界分别为 $\gamma_1$ 与 $\gamma_2$，**两者均取逆时针（正向）方向**。若 $f$ 在包含 $D$ 的域 $D^*$ 上解析，则

$$
\oint_{\gamma_1} f(z)\,dz = \oint_{\gamma_2} f(z)\,dz .
$$

- **证明思路一（"切一刀"）**：用两条方向相反的割线 $C_3$、$-C_3$ 把两边界连起来，$C_1 + C_3 - C_2 - C_3$ 所围区域成为单连通域，由 Cauchy 定理：

$$
\int_{C_1+C_3-C_2-C_3} f(z)\,dz = 0 \implies \int_{C_1} f\,dz = \int_{C_2} f\,dz .
$$

- **证明思路二（辅助路径）**：在 $\gamma_1$ 上取点 $A,D$、$\gamma_2$ 上取点 $B,C$，用割线 $\gamma_7,\gamma_8$ 连接。两条闭路径 $\gamma_6\cup\gamma_7\cup\gamma_5\cup\gamma_8$ 与 $\gamma_3\cup(-\gamma_8)\cup\gamma_4\cup(-\gamma_7)$ 分别应用 Cauchy 定理后相加，即得结论。

- **推广（多洞）**：若 $f$ 在区域 $R$ 上解析，$C_1 - C_2 - C_3 - C_4$ 为区域 $R$ 的边界（$C_1$ 为外边界正向，$C_2,C_3,C_4$ 为洞的边界，**均取逆时针**），则

$$
\int_{C_1} f\,dz = \int_{C_2} f\,dz + \int_{C_3} f\,dz + \int_{C_4} f\,dz,
\quad\text{即}\quad \oint_{C_1-C_2-C_3-C_4} f\,dz = 0 .
$$

> ⭐ **应用套路**：求沿"绕 0 的大闭曲线"的 $\oint \frac{1}{z}\,dz$ 时，把大曲线**换成内部以 0 为圆心的小圆** $C_3:\ z=re^{it}$，由扩展 Cauchy 定理：
>
> $$
> \oint_{C_2} \frac{1}{z}\,dz = \oint_{C_3} \frac{1}{z}\,dz = \int_0^{2\pi} i\,dt = 2\pi i.
> $$

**Lecture 7 小结（Take home message）**：Cauchy 积分定理；多重连通域上的 Cauchy 定理。

---

### 1.4 Cauchy 积分公式（Cauchy's Integral Formula）

**定理（Cauchy 积分公式）**：若 $f(z)$ 在单连通域 $D$ 上解析，$z_0\in D$，$C$ 为 $D$ 内包围 $z_0$ 的任意**逆时针**简单闭路径，则

$$
\oint_C \frac{f(z)}{z - z_0}\,dz = 2\pi i\, f(z_0),
\qquad\text{或}\qquad
f(z_0) = \frac{1}{2\pi i}\oint_C \frac{f(z)}{z - z_0}\,dz .
$$

**意义**：解析函数在区域**内部**任意点的值完全由**边界**上的值决定（"平均值"思想的体现）。

**证明思路**：
1. 在 $C$ 内取以 $z_0$ 为圆心、半径 $r$ 足够小的小圆 $C_r$。因 $f(z)/(z-z_0)$ 在 $C$ 与 $C_r$ 之间的环域解析，由扩展 Cauchy 定理：

$$
\frac{1}{2\pi i}\oint_C \frac{f(z)}{z-z_0}\,dz = \frac{1}{2\pi i}\oint_{C_r} \frac{f(z)}{z-z_0}\,dz .
$$

2. 拆项：

$$
\frac{1}{2\pi i}\oint_{C_r}\frac{f(z)}{z-z_0}\,dz
= \frac{1}{2\pi i}\oint_{C_r}\frac{f(z)-f(z_0)}{z-z_0}\,dz
+ f(z_0)\cdot\underbrace{\frac{1}{2\pi i}\oint_{C_r}\frac{dz}{z-z_0}}_{=1}.
$$

3. 由 $f$ 在 $z_0$ 连续：$\forall \varepsilon>0$，$\exists \delta>0$，当 $|z-z_0|<\delta$ 时 $|f(z)-f(z_0)|<\varepsilon$。取 $r<\delta$，估计第一项：

$$
\left| \frac{1}{2\pi i}\oint_{C_r}\frac{f(z)-f(z_0)}{z-z_0}\,dz \right|
\le \frac{1}{2\pi}\oint_{C_r}\frac{|f(z)-f(z_0)|}{|z-z_0|}\,|dz|
= \frac{1}{2\pi r}\oint_{C_r}|f(z)-f(z_0)|\,|dz|
< \frac{\varepsilon}{2\pi r}\cdot 2\pi r = \varepsilon .
$$

令 $\varepsilon\to 0$，第一项为 0，公式得证。

**例题（讲义）**：$\displaystyle \oint_{\gamma}\frac{e^{2z}}{z+4}\,dz$，$\gamma$ 为圆心 $-3$、半径 2 的逆时针圆。
解：$f(z)=e^{2z}$ 整函数（entire），$z_0=-4$ 在 $\gamma$ 内部（$|-4+3|=1<2$），故

$$
\oint_{\gamma}\frac{e^{2z}}{z+4}\,dz = 2\pi i\, f(-4) = 2\pi i\, e^{-8} = 2e^{-8}\pi i.
$$

### 1.5 多重连通域上的 Cauchy 积分公式

**定理**：若 $f$ 在包含两条曲线 $C_1$、$C_2$ 及点 $z_0$ 的域上解析（$z_0$ 位于 $C_1$、$C_2$ 之间），$C_1,C_2$ 均取逆时针方向，则

$$
\oint_{C_1} \frac{f(z)}{z-z_0}\,dz + \oint_{C_2} \frac{f(z)}{z-z_0}\,dz = 2\pi i\, f(z_0).
$$

**例题（讲义）**：$\displaystyle \oint_{C}\frac{\sin z}{4z^2-8iz}\,dz$，$C$ = 逆时针大正方形（顶点 $\pm3,\pm3i$）∪ 顺时针小正方形（顶点 $\pm1,\pm i$）。
解：$4z^2-8iz = 4z(z-2i)$，奇点为 $z=0$ 和 $z=2i$，其中**只有 $z=2i$ 位于两个正方形之间的环域**内。取 $f(z)=\dfrac{\sin z}{4z}$（在环域解析），$z_0=2i$，由多重连通域上的积分公式：

$$
\oint_C \frac{\sin z}{4z^2-8iz}\,dz
= \oint_{C_1} \frac{f(z)}{z-2i}\,dz + \oint_{C_2} \frac{f(z)}{z-2i}\,dz
= 2\pi i\, f(2i)
= 2\pi i\cdot \frac{\sin(2i)}{8i}
= \frac{\pi}{4}\sinh 2 .
$$

（用了 $\sin(iz)=i\sinh z$。）

### 1.6 导数的 Cauchy 积分公式（Generalized Cauchy Integral Formula）

**定理（推广的 Cauchy 积分公式）**：若 $f$ 在域 $D$ 上解析，$z_0\in D$，$\gamma$ 为 $D$ 内包围 $z_0$ 的逆时针简单闭路径，则对任意正整数 $n$：

$$
\oint_{\gamma} \frac{f(z)}{(z-z_0)^{n+1}}\,dz = \frac{2\pi i}{n!}\, f^{(n)}(z_0),
\qquad\text{或}\qquad
f^{(n)}(z_0) = \frac{n!}{2\pi i}\oint_{\gamma} \frac{f(z)}{(z-z_0)^{n+1}}\,dz .
$$

**重要推论**：解析函数**无限次可导**，且它的各阶导数仍是解析函数（解析 $\Rightarrow$ $C^\infty$，这是复分析与实分析的巨大差别）。

**证明直觉**：对 Cauchy 积分公式两边关于 $z_0$ 形式求导（$z$ 固定）：

$$
f'(z_0) = \frac{1}{2\pi i}\frac{d}{dz_0}\oint_C \frac{f(z)}{z-z_0}\,dz
= \frac{1}{2\pi i}\oint_C \frac{f(z)}{(z-z_0)^2}\,dz .
$$

严格证明：用导数定义估计差商

$$
\frac{f(z_0+h)-f(z_0)}{h} - \frac{1}{2\pi i}\oint_C \frac{f(z)}{(z-z_0)^2}\,dz
= \frac{h}{2\pi i}\oint_C \frac{f(z)}{(z-z_0-h)(z-z_0)^2}\,dz ,
$$

取 $|z-z_0|=2d$ 的圆 $C_{2d}$，选 $0<|h|<d$，则对 $z\in C$ 有 $|z-z_0|>d$、$|z-z_0-h|>d$；设 $|f(z)|\le M$、$C$ 全长 $L$，估计得

$$
\left| \frac{h}{2\pi i}\oint_C \frac{f(z)}{(z-z_0-h)(z-z_0)^2}\,dz \right| \le \frac{|h|\,ML}{2\pi d^3} \xrightarrow{h\to 0} 0,
$$

故 $f'(z_0)=\dfrac{1}{2\pi i}\oint_C\dfrac{f(z)}{(z-z_0)^2}\,dz$。对 $n$ 用数学归纳法即得一般公式（$n=1,2,3,\dots$）。

**例题（讲义）**：$\displaystyle I = \oint_{C}\frac{e^{2z}}{z^4}\,dz$，$C:|z|=1$（逆时针）。
解：$f(z)=e^{2z}$，$z_0=0$，$n=3$：

$$
I = \frac{2\pi i}{3!} f'''(0) = \frac{2\pi i}{6}\cdot 8 = \frac{8\pi i}{3}.
$$

**例题（讲义）**：$\displaystyle \oint_{\gamma}\frac{\sin z+\cos z}{(z+i)^3}\,dz$，$\gamma$ 为圆心 $1$、半径 2 的圆。
解：奇点 $z=-i$（$|{-i}-1|=\sqrt2<2$ 在内部）。$f(z)=\sin z+\cos z$ 整函数，$z_0=-i$，$n=2$：

$$
\oint_{\gamma}\frac{\sin z+\cos z}{(z+i)^3}\,dz
= \frac{2\pi i}{2!}\left[\sin z+\cos z\right]''_{z=-i}
= \pi i\left[-\sin z-\cos z\right]_{z=-i}
= -\pi i\,[\sin(-i)+\cos(-i)]
= -\pi i\,[\cosh 1 - i\sinh 1].
$$

（用了 $\sin(iz)=i\sinh z$、$\cos(iz)=\cosh z$。）

### 1.7 应用：Cauchy 不等式（Cauchy's Inequality）

**定理**：设 $f$ 在域 $D$ 上解析，$C_r$ 为以 $z_0$ 为圆心、半径 $r$ 的圆且完全包含在 $D$ 内，$|f(z)|\le M$ 在 $C_r$ 上（$M>0$），则

$$
|\,f^{(n)}(z_0)\,| = \left|\frac{n!}{2\pi i}\oint_{C_r}\frac{f(z)}{(z-z_0)^{n+1}}\,dz\right|
\le \frac{n!}{2\pi}\cdot \frac{M}{r^{n+1}}\cdot 2\pi r
= \frac{n!\,M}{r^{n}} .
$$

即 **Cauchy 不等式**：

$$
\boxed{\;|\,f^{(n)}(z_0)\,| \le \frac{n!\,M}{r^{n}}\;}
$$

**Lecture 8 小结（Take home message）**：Cauchy 积分公式；Cauchy 积分公式的应用（求积分、导数公式、Cauchy 不等式）。

---

## 2. 典型例题

### 2.1 路径无关 + 原函数法（考点：解析函数积分与路径无关）

**例 1（Tutorial Q1）**：计算 $\displaystyle \int_C z\sinh(z^2)\,dz$，$C$ 为从 $0$ 到 $\dfrac{\pi i}{2}$ 的**任意**曲线。
- 思路：被积函数 $z\sinh(z^2)$ 在整个复平面解析，故积分与路径无关，可用原函数（antiderivative）：$\dfrac{d}{dz}\left[\dfrac{1}{2}\cosh(z^2)\right] = z\sinh(z^2)$。
- 答案：

$$
\int_C z\sinh(z^2)\,dz = \left[\frac{1}{2}\cosh(z^2)\right]_0^{\pi i/2}
= \frac{1}{2}\cosh\!\left(-\frac{\pi^2}{4}\right) - \frac{1}{2}\cosh(0)
= \frac{1}{2}\cosh\!\left(\frac{\pi^2}{4}\right) - \frac{1}{2} .
$$

### 2.2 非解析被积函数 → 必须参数化（考点：Cauchy 定理的使用条件）

**例 2（Tutorial Q2）**：计算 $\displaystyle \oint_C (|z|+z)\,dz$，$C$ 为单位圆，**顺时针**。
- 思路：$\oint_C z\,dz=0$（$z$ 解析、闭路径）；$|z|$ 在圆内部和圆上都不解析，不能用 Cauchy 定理，只能参数化。顺时针取 $z(t)=e^{-it}$，$t\in[0,2\pi]$，$z'(t)=-ie^{-it}$，$|z|=1$：

$$
\oint_C |z|\,dz = \int_0^{2\pi} 1\cdot(-ie^{-it})\,dt = \big[e^{-it}\big]_0^{2\pi} = 1-1 = 0.
$$

- 答案：$\displaystyle \oint_C (|z|+z)\,dz = 0$。

### 2.3 Cauchy 定理直接应用（考点：闭路径解析函数积分为 0）

**例 3（Tutorial Q3）**：计算 $\displaystyle \oint_C e^{-z^2}\,dz$，$C$ 为单位圆（逆时针）。
- 思路：$e^{-z^2}$ 整个复平面解析，由 Cauchy 积分定理直接得 0。
- 答案：$0$。

**例 4（Tutorial Q9 情形一）**：计算 $\displaystyle \oint_{\gamma_R}\frac{2z^2-iz+\sqrt3}{(z+3)(2z-3)}\,dz$，$\gamma_R$ 为圆心 $-\dfrac32$、半径 $R=1$ 的逆时针圆。
- 思路：奇点 $z_1=-3$、$z_2=\dfrac32$；圆心 $-\dfrac32$ 到两奇点距离分别为 $\dfrac32>1$ 与 $3>1$，**都在圆外** $\Rightarrow$ 被积函数在圆内解析 $\Rightarrow$ 积分为 0。
- 答案：$0$。

**例 5（讲义）**：$\displaystyle \oint_{\gamma}\frac{1}{z}\,dz$，$\gamma$ 为圆心 2、半径 1 的逆时针圆 $\Rightarrow$ 0（原点在圆外）。

### 2.4 Cauchy 积分公式（一阶极点）（考点：$2\pi i\,f(z_0)$）

**例 6（Tutorial Q4）**：计算 $\displaystyle \oint_C \frac{1}{2z-1}\,dz$，$C$ 为单位圆（逆时针）。
- 思路：奇点 $z=\dfrac12$ 在单位圆内。改写 $\dfrac{1}{2z-1} = \dfrac{\frac12}{z-\frac12}$，取 $f(z)=\dfrac12$（常数），由积分公式：

$$
\oint_C \frac{1}{2z-1}\,dz = \oint_C \frac{f(z)}{z-\frac12}\,dz = 2\pi i \cdot \frac12 = \pi i.
$$

- 答案：$\pi i$。

**例 7（Tutorial Q6）**：计算 $\displaystyle \oint_C \frac{dz}{z^2+4}$，$C:\ 4x^2+(y-2)^2=4$（逆时针椭圆）。
- 思路：$z^2+4=0$ 的根为 $\pm 2i$；椭圆中心 $(0,2)$，只有 $(0,2)$ 即 $z_0=2i$ 在椭圆内部（$z=-2i$ 在外）。取 $f(z)=\dfrac{1}{z+2i}$ 在 $C$ 内解析：

$$
\oint_C \frac{dz}{z^2+4} = \oint_C \frac{f(z)}{z-2i}\,dz = 2\pi i\, f(2i) = 2\pi i\cdot \frac{1}{4i} = \frac{\pi}{2}.
$$

- 答案：$\dfrac{\pi}{2}$。

**例 8（Tutorial Q10）**：计算 $\displaystyle \oint_\gamma \frac{\cos^2 z}{(e^z-1)(z-\pi i)}\,dz$，$\gamma:\ |z-\pi i|=2$（逆时针）。
- 思路：$f(z)=\dfrac{\cos^2 z}{e^z-1}$ 的奇点为 $z=2n\pi i$（$n\in\mathbb Z$）；其中 $z_0=\pi i$ 在圆内（圆心 $\pi i$），而 $0,\ \pm 2\pi i,\dots$ 均在圆外（距离圆心至少 $\pi>2$）。由积分公式：

$$
\oint_\gamma \frac{\cos^2 z}{(e^z-1)(z-\pi i)}\,dz
= 2\pi i\, f(\pi i)
= 2\pi i\,\frac{\cos^2(\pi i)}{e^{\pi i}-1}
= 2\pi i\,\frac{\cosh^2\pi}{-2}
= -\pi i\cosh^2\pi .
$$

（用了 $\cos(iz)=\cosh z$、$e^{i\pi}=-1$。）
- 答案：$-\pi i\cosh^2\pi$。

### 2.5 多个奇点：部分分式 + 积分公式（考点：部分分式分解）

**例 9（Tutorial Q5）**：计算 $\displaystyle \oint_C \frac{2z-1}{z^2-z}\,dz$，$C$ 为图所示包含 $0$ 与 $1$ 的曲线。
- 思路：部分分式 $\dfrac{2z-1}{z^2-z} = \dfrac{1}{z}+\dfrac{1}{z-1}$；$z=0$ 与 $z=1$ 都在 $C$ 内，两项各贡献 $2\pi i$：

$$
\oint_C \frac{2z-1}{z^2-z}\,dz = \oint_C \frac{dz}{z} + \oint_C \frac{dz}{z-1} = 2\pi i + 2\pi i = 4\pi i.
$$

- 答案：$4\pi i$。

### 2.6 导数的 Cauchy 公式（高阶极点）（考点：$\dfrac{2\pi i}{n!}f^{(n)}(z_0)$）

**例 10（Tutorial Q8）**：计算 $\displaystyle \oint_C \frac{\tan \pi z}{z^2}\,dz$，$C$ 为椭圆 $16x^2+y^2=1$（**顺时针**）。
- 思路：$f(z)=\tan\pi z$ 在椭圆内解析（奇点 $\pm\frac{2n+1}{2}$ 均在椭圆外），$z_0=0$，$n=1$。因 $C$ 顺时针，公式要变号：

$$
\oint_C \frac{\tan \pi z}{z^2}\,dz = -2\pi i\, f'(0)
= -2\pi i\cdot \pi\sec^2 0 = -2\pi i \cdot \pi \cdot 1 = -2\pi^2 i .
$$

- 答案：$-2\pi^2 i$。⚠️ **易错点：顺时针必须加负号**。

**例 11（Tutorial Q11）**：计算 $\displaystyle \oint_\gamma \frac{\sinh z}{z^2(z+2-3i)}\,dz$，$\gamma:\ (x-1)^2+y^2=4$（顺时针圆，圆心 $1$、半径 2）。
- 思路：取 $f(z)=\dfrac{\sinh z}{z+2-3i}$，其奇点 $z_1=-2+3i$ 在圆外（$|{-2+3i}-1|=\sqrt{18}>2$），而 $z_0=0$ 在圆内。$n=1$，顺时针变号：

$$
\oint_\gamma \frac{\sinh z}{z^2(z+2-3i)}\,dz
= -\oint_{-\gamma}\frac{f(z)}{(z-0)^{2}}\,dz
= -2\pi i\, f'(0),
$$

其中 $f'(z)=\dfrac{(z+2-3i)\cosh z-\sinh z}{(z+2-3i)^2}$，$f'(0)=\dfrac{2-3i}{(2-3i)^2}=\dfrac{1}{2-3i}$，故

$$
\oint_\gamma = -\frac{2\pi i}{2-3i}
= -2\pi i\cdot\frac{2+3i}{13}
= \frac{6\pi}{13} - \frac{4\pi}{13}\,i .
$$

- 答案：$\dfrac{6\pi}{13}-\dfrac{4\pi}{13}\,i$。

**例 12（讲义）**：$\displaystyle \oint_C \frac{e^{2z}}{z^4}\,dz$，$C:|z|=1$ $\Rightarrow$ $\dfrac{8\pi i}{3}$（见 1.6）。

**例 13（讲义）**：$\displaystyle \oint_\gamma \frac{\sin z+\cos z}{(z+i)^3}\,dz$ $\Rightarrow$ $-\pi i[\cosh 1 - i\sinh 1]$（见 1.6）。

### 2.7 奇点位置逐案讨论（考点：按围线围住的奇点选公式）

**例 14（讲义）**：计算 $\displaystyle \oint_\gamma \frac{dz}{z^2(z-2)}$：
- (a) $\gamma_1$：顶点 $1\pm i$、$-1\pm i$ 的逆时针正方形（围住 $z_1=0$，不含 $z_2=2$）：

$$
\oint_{\gamma_1}\frac{dz}{z^2(z-2)}
= \oint_{\gamma_1}\frac{\frac{1}{z-2}}{z^2}\,dz
= \frac{2\pi i}{1!}\left[\frac{1}{z-2}\right]'_{z=0}
= 2\pi i\left[-\frac{1}{(z-2)^2}\right]_{z=0}
= -\frac{\pi i}{2}.
$$

- (b) $\gamma_2$：圆心 $2.5$、半径 1 的**顺时针**圆（围住 $z_2=2$，不含 $z_1=0$）：

$$
\oint_{\gamma_2}\frac{dz}{z^2(z-2)}
= -\oint_{-\gamma_2}\frac{\frac{1}{z^2}}{z-2}\,dz
= -2\pi i\left[\frac{1}{z^2}\right]_{z=2}
= -2\pi i\cdot\frac14 = -\frac{\pi i}{2}.
$$

- (c) $\gamma_3$：圆心 $-2$、半径 1 的逆时针圆（两个奇点都不在内）：由 Cauchy 定理 $\Rightarrow 0$。
- 答案：(a) $-\dfrac{\pi i}{2}$；(b) $-\dfrac{\pi i}{2}$；(c) $0$。

**例 15（Tutorial Q9 情形二）**：同例 4，但 $2<R<3$（圆心 $-\dfrac32$）。
- 思路：$z_1=-3$ 在圆内（距离 $1.5< R$），$z_2=\dfrac32$ 在圆外（距离 $3>R$）。取 $f(z)=\dfrac{2z^2-iz+\sqrt3}{2z-3}$（在圆内解析），$z_0=z_1=-3$：

$$
\oint_{\gamma_R}\frac{2z^2-iz+\sqrt3}{(z+3)(2z-3)}\,dz
= \oint_{\gamma_R}\frac{f(z)}{z+3}\,dz
= 2\pi i\, f(-3)
= 2\pi i\cdot\frac{18+3i+\sqrt3}{-9}
= \frac{2\pi}{3} - i\left(4+\frac{2\sqrt3}{9}\right)\pi .
$$

- 答案：$R=1$ 时 $0$；$2<R<3$ 时 $\dfrac{2\pi}{3}-i\left(4+\dfrac{2\sqrt3}{9}\right)\pi$。

### 2.8 多重连通域（两边界围成环域）（考点：环域公式 $\oint_{C_1}+\oint_{C_2}=2\pi i f(z_0)$）

**例 16（Tutorial Q7）**：计算 $\displaystyle \oint_C \frac{e^{z^2}}{z^2(z-1-i)}\,dz$，其中 $C_2:|z|=2$ 逆时针，$C_1:|z|=1$ **顺时针**，$C=C_1\cup C_2$。
- 思路：奇点 $z=0$ 与 $z=1+i$ 中，**只有 $z=1+i$ 位于两圆之间的环域**（$1<|1+i|=\sqrt2<2$）。取 $f(z)=\dfrac{e^{z^2}}{z^2}$ 在环域解析，$z_0=1+i$，由多重连通域积分公式：

$$
\oint_C \frac{e^{z^2}}{z^2(z-1-i)}\,dz
= \oint_{C_1}\frac{f(z)}{z-(1+i)}\,dz + \oint_{C_2}\frac{f(z)}{z-(1+i)}\,dz
= 2\pi i\, f(1+i)
= 2\pi i\cdot\frac{e^{(1+i)^2}}{(1+i)^2}
= 2\pi i\cdot\frac{e^{2i}}{2i}
= \pi\, e^{2i}.
$$

- 答案：$\pi e^{2i}$。

**例 17（讲义）**：$\displaystyle \oint_C \frac{\sin z}{4z^2-8iz}\,dz = \dfrac{\pi}{4}\sinh 2$（见 1.5）。

---

## 3. 期末复习要点

### 3.1 高频考点

| 考点 | 核心工具 | 结果 |
|---|---|---|
| 闭路径上解析函数的积分 | Cauchy 积分定理 | $\oint f\,dz = 0$ |
| 一阶极点（奇点 $z_0$ 在围线内） | Cauchy 积分公式 | $\oint \dfrac{f(z)}{z-z_0}\,dz = 2\pi i\, f(z_0)$ |
| 高阶极点（$(z-z_0)^{n+1}$） | 导数公式 | $\oint \dfrac{f(z)}{(z-z_0)^{n+1}}\,dz = \dfrac{2\pi i}{n!} f^{(n)}(z_0)$ |
| 双边界环域 | 多重连通域公式 | $\oint_{C_1}+\oint_{C_2} = 2\pi i\, f(z_0)$（两边界**同向**） |
| 导数估计 | Cauchy 不等式 | $\lvert f^{(n)}(z_0)\rvert \le \dfrac{n!M}{r^n}$ |
| 非闭路径 / 解析函数 | 路径无关 + 原函数 | $F(b)-F(a)$ |
| 非解析被积函数（如 $\lvert z\rvert$） | 参数化直接算 | — |

### 3.2 易错点清单

1. **方向（最常考！）**：Cauchy 定理/公式默认**逆时针（正向）**；围线顺时针时要**加负号**（如 Tutorial Q8、Q11、讲义 $z^2(z-2)$ 的 (b)）。多重连通域两条边界要**同向**，若一顺一逆则方向不同处要变号。
2. **先找奇点、再判断谁在围线内**：围线内没有奇点 $\Rightarrow$ 积分为 0；奇点在围线上 $\Rightarrow$ 公式不适用。圆的方程（如 $4x^2+(y-2)^2=4$、$16x^2+y^2=1$）要先识别中心和半轴，才能判断奇点位置。
3. **极点阶数与 $n$ 对应**：$\dfrac{1}{z^2}$ 用 $n=1$（$f'$），$\dfrac{1}{z^4}$ 用 $n=3$（$f'''$），$\dfrac{1}{(z+i)^3}$ 用 $n=2$；$n$ 数错直接丢分。
4. **拆项要规范**：$\dfrac{1}{2z-1}=\dfrac{\frac12}{z-\frac12}$（不要漏 $\frac12$ 的系数）；$z^2-4$ 型先分解再选在内部的根；两个奇点都在内时用**部分分式**逐项套公式。
5. **Cauchy 定理需要单连通 + 解析**：$1/z$ 在含原点的围线上**不适用**（结果 $2\pi i\neq 0$）；$|z|$ 不解析只能参数化。
6. **三角/双曲恒等式**：$e^{\pi i}=-1$，$\sin(iz)=i\sinh z$，$\cos(iz)=\cosh z$，$\sinh z=\dfrac{e^z-e^{-z}}{2}$ —— 化简最终答案常需要它们。
7. **符号与代数**：负号、$\dfrac{1}{2\pi i}$ 与 $2\pi i$ 的位置、$f^{(n)}$ 求导别算错（商法则常考，如 Tutorial Q11）。

### 3.3 解题套路 / 模板

**闭围线积分四步法**：
1. 分解分母，求出全部奇点 $z_1,z_2,\dots$（含根与极点阶数）；
2. 画/判断围线，确定**哪些奇点在围线内部**、哪些在外部、哪些在环域中；
3. 逐个套公式：
   - 内部无奇点 $\to$ $0$；
   - 内部一个一阶奇点 $z_0$ $\to$ 令 $f(z)=$ 被积函数去掉 $\dfrac{1}{z-z_0}$ 后剩余部分，答案为 $2\pi i\, f(z_0)$（围线逆时针；顺时针加负号）；
   - 内部一个 $(n+1)$ 阶极点 $z_0$ $\to$ 答案为 $\pm\dfrac{2\pi i}{n!}f^{(n)}(z_0)$；
   - 两个奇点都在内 $\to$ 部分分式后各项相加；
   - 奇点在内外边界之间（双环域）$\to$ 环域公式；
4. 用 $e^{i\theta}$、双曲/三角恒等式化简答案。

**其他模板**：
- **任意路径的非闭积分**：验证被积函数在整个复平面（或包含路径的单连通域）解析 $\Rightarrow$ 积分与路径无关 $\Rightarrow$ 找原函数 $F$（$\cosh$、$\sinh$、$e^z$ 等的导数要熟），答案 $F(b)-F(a)$。
- **含 $|z|$ 等非解析量**：只能参数化（$z=e^{it}$ 逆时针 / $z=e^{-it}$ 顺时针，$dz=ie^{it}dt$ / $-ie^{-it}dt$）。
- **Cauchy 不等式题**：记住 $\lvert f^{(n)}(z_0)\rvert\le \dfrac{n!M}{r^n}$，其中 $M$ 是 $f$ 在圆 $|z-z_0|=r$ 上的最大模。

---

## 附：本周核心公式速查

$$
\oint_\gamma f(z)\,dz = 0 \qquad (f \text{ 在单连通域 } D \text{ 解析},\ \gamma\subset D \text{ 简单闭路径})
$$

$$
\oint_{\gamma_1} f\,dz = \oint_{\gamma_2} f\,dz \qquad (\text{双连通域，两边界同向})
$$

$$
f(z_0) = \frac{1}{2\pi i}\oint_C \frac{f(z)}{z-z_0}\,dz \qquad (C \text{ 逆时针包围 } z_0)
$$

$$
f^{(n)}(z_0) = \frac{n!}{2\pi i}\oint_C \frac{f(z)}{(z-z_0)^{n+1}}\,dz
$$

$$
\oint_C \frac{dz}{z} = \begin{cases} 0, & 0\notin \mathrm{Int}(C),\\ 2\pi i, & 0\in \mathrm{Int}(C) \end{cases}
\qquad (C \text{ 逆时针})
$$

$$
|\,f^{(n)}(z_0)\,| \le \frac{n!M}{r^{n}} \qquad (\text{Cauchy 不等式},\ |f|\le M \text{ on } |z-z_0|=r)
$$
