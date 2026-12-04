---
tags: [MTH101, 课程笔记, 期末复习]
week: 02
course: MTH101 Engineering Mathematics I
---

# Week 02 解析函数与CR方程

> 本周内容 = **Lecture 3（复变函数与微分：Complex Functions; Differentiation）** + **Lecture 4（柯西-黎曼方程与拉普拉斯方程：Cauchy-Riemann Equations; Laplace's Equation）**，配套 Tutorial 2。核心主线：**复变函数的极限 → 连续 → 可微 → 解析（analytic）**，以及判断解析性的工具——**柯西-黎曼（C-R）方程**。

---

## 一、讲义部分 ①（Lecture 3：复变函数与微分）

### 1.1 复平面上的重要点集

| 名称                | 记号 / 定义                                                                                                                                                                                    |         |                                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- | ---------------------------------------------------------------------------------------------- |
| 圆 (circle)        | $\{ z \in \mathbb{C} :z - z_0= R \}$，即到圆心 $z_0$ 距离为 $R$ 的点集                                                                                                                                |         |                                                                                                |
| 开圆盘 (open disk)   | $\{ z \in \mathbb{C} :z - z_0< R \}$，圆盘的内部                                                                                                                                                 | z - z_0 | < R \}$，圆盘的内部                                                                                  |
| 闭圆盘 (closed disk) | $D := \{ z \in \mathbb{C} :                                                                                                                                                                | z - z_0 | \le R \}$                                                                                      |
| 边界 (boundary)     | 上述圆 $\{ z :                                                                                                                                                                                | z-z_0   | = R \}$ 称为圆盘 $D$ 的边界                                                                           |
| 邻域 (neighborhood) | 以 $z_0$ 为圆心的**开圆盘**（即 $z_0$ 的一个"附近"）                                                                                                                                                       |         |                                                                                                |
| 圆环 (annulus)      | 固定 $\rho_1 \ge 0,\ \rho_2 > 0,\ a \in \mathbb{C}$：$\rho_1 <                                                                                                                                | z - a   | < \rho_2$；若 $\rho_1 = 0$ 称为**去心圆盘** (punctured disk)；把 $<$ 换成 $\le$ 称为**闭圆环** (closed annulus) |
| 半平面 (half-plane)  | 开上半平面 $\{z \in \mathbb{C} \mid \operatorname{Im} z > 0\}$；开下半平面 $\{z \mid \operatorname{Im} z < 0\}$；开左半平面 $\{z \mid \operatorname{Re} z < 0\}$；开右半平面 $\{z \mid \operatorname{Re} z > 0\}$ |         |                                                                                                |

**开集 (open set)**：若对 $S$ 中任意一点 $z_0$，都存在一个完全含于 $S$ 的邻域，则称 $S$ 为开集。例：开圆盘是开集。

**连通 (connected)**：$S$ 中任意两点都能用完全含于 $S$ 的有限段折线（line segments）连接起来。

**区域 (domain)**：**开且连通**的集合。

### 1.2 复变函数（complex function）

定义在 $S \subseteq \mathbb{C}$ 上、取值于 $\mathbb{C}$ 的函数称为（单变量）复变函数，记

$$f : S \subseteq \mathbb{C} \to \mathbb{C}.$$

- $S$ 称为 $f$ 的**定义域** (domain)，$\{ f(z) \mid z \in S \}$ 称为 $f$ 的**值域** (range)。
- 令 $z = x + iy$，则任何复变函数可分解为

$$f(z) = u(x, y) + i\,v(x, y),$$

其中 $u, v : \mathbb{R}^2 \to \mathbb{R}$ 为实值函数：

$$u(x,y) = \operatorname{Re} f(z) \quad \text{（实部）}, \qquad v(x,y) = \operatorname{Im} f(z) \quad \text{（虚部）}.$$

**例**：$f(z) = z^2$，$z = x+iy$，求 $u, v$。

$$f(z) = (x+iy)^2 = x^2 + 2ixy - y^2 \;\Rightarrow\; u(x,y) = x^2 - y^2,\ \ v(x,y) = 2xy.$$

### 1.3 极限（limit）

**定义**：若对任意 $\epsilon > 0$，存在 $\delta > 0$，使得

$$0 < |z - z_0| < \delta \ \Rightarrow\ |f(z) - L| < \epsilon,$$

则称 $z \to z_0$ 时 $f(z)$ 的极限为 $L$，记 $\displaystyle \lim_{z \to z_0} f(z) = L$。（形式上与实函数的 $\epsilon$-$\delta$ 定义一致，只是 $|z-z_0|$ 是复平面上的距离。）

> 关键结论：**极限存在 ⟺ 沿任何路径（任何方向）趋近 $z_0$ 都得到同一值**。找两条路径极限不同即可证明极限不存在。

### 1.4 连续性（continuity）

**定义**：$f(z)$ 在点 $z_0$ 连续 ⟺

$$\lim_{z \to z_0} f(z) = f(z_0).$$

### 1.5 可微性（differentiability）与求导法则

**定义**：若极限

$$f'(z_0) = \lim_{\Delta z \to 0} \frac{f(z_0 + \Delta z) - f(z_0)}{\Delta z}$$

存在，则称 $f$ 在 $z_0$ **可微**，$f'(z_0)$ 称为 $f$ 在 $z_0$ 的**导数** (derivative)。（与实函数定义形式完全相同，但 $\Delta z \to 0$ 是沿复平面任意方向。）

**求导法则**（设 $f, g$ 可微）：

| 法则 | 公式 |
| --- | --- |
| 常数倍 | $(cf)' = c f'$（$c \in \mathbb{C}$ 为常数） |
| 加法 | $(f + g)' = f' + g'$ |
| 乘法 | $(fg)' = f' g + f g'$ |
| 除法 | $\left( \dfrac{f}{g} \right)' = \dfrac{f'g - fg'}{g^2}$，$g \neq 0$ |

**例**：求 $f(z) = (z - 2i)^3$ 在 $z = 5 + 2i$ 处的导数。

由链式法则（幂函数求导）：$f'(z) = 3(z - 2i)^2$，在 $z = 5+2i$ 处 $z - 2i = 5$，故

$$f'(5 + 2i) = 3 \cdot 5^2 = 75.$$

### 1.6 解析函数（analytic functions）

**定义**：

1. $f$ 在**区域 $D$ 内解析**：$f$ 在 $D$ 的**每一点**都有定义且可微。
2. $f$ 在**点 $z_0$ 解析**：$f$ 在 $z_0$ 的**某个邻域内**解析。
3. $f$ 为**整函数** (entire function)：$f$ 在整个复平面 $\mathbb{C}$ 上解析。

> 注意区分：**在一点可微 ≠ 在一点解析**。解析要求在某个邻域内处处可微，比"只在一点可微"强得多。

**例（多项式）**：多项式

$$f(z) = c_n z^n + c_{n-1} z^{n-1} + \cdots + c_1 z + c_0 \quad (n \ge 0 \text{ 为非负整数},\ c_k \in \mathbb{C})$$

是**整函数**。如 $f(z) = z+1$，$g(z) = z^5 + i$，$h(z) = i z^{27} - (2-i) z^{10} + 5z$。

**例（有理函数）**：有理函数 $f(z) = \dfrac{P(z)}{Q(z)}$（$P, Q$ 为多项式）在**所有使 $Q(z) \neq 0$ 的点**处解析。

**例**：$f(z) = \dfrac{z^2 + 3z}{z - 1}$，其中 $P(z) = z^2 + 3z$，$Q(z) = z - 1$。其定义域为

$$D = \{ z \in \mathbb{C} : Q(z) \neq 0 \} = \{ z \in \mathbb{C} : z - 1 \neq 0 \} = \{ z \in \mathbb{C} : z \neq 1 \},$$

故 $f$ 在**去心平面** (punctured plane) $D = \{ z \in \mathbb{C} : z \neq 1 \}$ 上解析。

---

## 二、讲义部分 ②（Lecture 4：柯西-黎曼方程与拉普拉斯方程）

### 2.1 柯西-黎曼方程（Cauchy-Riemann equations，直角坐标形式）

**定理**：设 $D \subseteq \mathbb{C}$ 为区域，$f(z) = u(x,y) + iv(x,y)$ 定义在 $D$ 上。则以下两条**等价**：

1. $f$ 在 $D$ 上解析；
2. $u, v$ 具有**连续的一阶偏导数**，且在 $D$ 的所有点满足

$$u_x = v_y \tag{1}$$

$$u_y = -v_x \tag{2}$$

(1)(2) 称为**柯西-黎曼（C.-R.）方程**。此外，$f$ 的导数可表示为

$$f'(z) = u_x + i v_x = v_y - i u_y.$$

**方法步骤（判断 $f$ 是否解析）**：
1. 写出 $u(x,y) = \operatorname{Re} f$，$v(x,y) = \operatorname{Im} f$；
2. 计算四个一阶偏导 $u_x, u_y, v_x, v_y$，并说明它们连续；
3. 检查 $u_x = v_y$ 且 $u_y = -v_x$ 是否在区域上**处处**成立；
4. 全成立 ⇒ 解析；否则（哪怕只在个别点不成立）⇒ 不解析。

**例 1**：$f(z) = (\bar z)^2$，判断 $f$ 是否在 $\mathbb{C}$ 上解析。

对 $z = x + iy$：

$$f(z) = (\bar z)^2 = (x - iy)^2 = x^2 - y^2 - i\,2xy,$$

故 $u = x^2 - y^2$，$v = -2xy$。计算偏导：

$$u_x = 2x,\quad u_y = -2y,\quad v_x = -2y,\quad v_y = -2x,$$

均为连续函数。检验 C-R 方程：

- $u_x = v_y$ 即 $2x = -2x$，只在 $x = 0$ 成立；
- $u_y = -v_x$ 即 $-2y = 2y$，只在 $y = 0$ 成立。

故 C-R 方程**只在 $(x,y) = (0,0)$ 一点成立**，因此 $f(z) = \bar z^2$ **在 $\mathbb{C}$ 上不解析**。

**例 2**：$f(z) = e^{x}(\cos y + i \sin y)$（事实上这就是 $e^z$），判断解析性并求 $f'(z)$。

$u = e^x \cos y$，$v = e^x \sin y$，则

$$u_x = e^x \cos y = v_y, \qquad u_y = -e^x \sin y = -v_x,$$

且各偏导连续，C-R 方程处处成立 ⇒ **$f$ 在 $\mathbb{C}$ 上处处解析（整函数）**。且

$$f'(z) = u_x + i v_x = e^x \cos y + i\, e^x \sin y = f(z),$$

即 $(e^z)' = e^z$。

### 2.2 极坐标形式的柯西-黎曼方程

令 $z = r e^{i\theta} = r(\cos\theta + i\sin\theta)$，且 $f(z) = f(re^{i\theta}) = u(r,\theta) + iv(r,\theta)$，则**极坐标 C-R 方程**为

$$u_r = \frac{1}{r} v_\theta \quad \Longleftrightarrow \quad r u_r = v_\theta,$$

$$v_r = -\frac{1}{r} u_\theta \quad \Longleftrightarrow \quad u_\theta = -r v_r.$$

**引理**：若 $f$ 在点 $z_0 = r_0 e^{i\theta_0} \neq 0$ 可微，则在该点极坐标 C-R 方程成立，且

$$f'(z_0) = e^{-i\theta_0} \left( u_r + i v_r \right) = \frac{e^{-i\theta_0}}{r_0} \left( v_\theta - i u_\theta \right).$$

> 注：这说明 C-R 方程在**旋转与伸缩变换下不变** (invariant under rotation and dilation)。

**例**：$z \neq 0$ 时 $f(z) = \dfrac{1}{z^2}$，判断 $f$ 是否在 $\mathbb{C} \setminus \{0\}$ 上解析。

令 $z = r e^{i\theta}$，则

$$f(z) = \frac{1}{r^2 e^{2i\theta}} = \frac{1}{r^2} \big( \cos 2\theta - i \sin 2\theta \big),$$

故 $u = \dfrac{1}{r^2}\cos 2\theta$，$v = -\dfrac{1}{r^2}\sin 2\theta$。求偏导：

$$u_r = -\frac{2}{r^3}\cos 2\theta, \qquad u_\theta = -\frac{2}{r^2}\sin 2\theta,$$

$$v_r = \frac{2}{r^3}\sin 2\theta, \qquad v_\theta = -\frac{2}{r^2}\cos 2\theta.$$

检验：$r u_r = -\dfrac{2}{r^2}\cos 2\theta = v_\theta$ ✓；$u_\theta = -\dfrac{2}{r^2}\sin 2\theta = -r v_r$ ✓。故 $f$ 在 $z \neq 0$ 处可微、**解析**。又

$$f'(z) = e^{-i\theta}\left( -\frac{2}{r^3}\cos 2\theta + i\,\frac{2}{r^3}\sin 2\theta \right) = -\frac{2}{r^3} e^{-i\theta} e^{-2i\theta} = -\frac{2}{r^3} e^{-3i\theta} = -\frac{2}{z^3},$$

与实函数求导公式 $\left( \dfrac{1}{z^2} \right)' = -\dfrac{2}{z^3}$ 一致。

### 2.3 拉普拉斯方程与调和函数

**定理**：若 $f(z) = u(x,y) + iv(x,y)$ 在区域 $D$ 上解析，则 $f$ 满足**拉普拉斯方程** (Laplace's equation)

$$\nabla^2 f = f_{xx} + f_{yy} = 0,$$

从而 $u, v$ 分别满足

$$\nabla^2 u = u_{xx} + u_{yy} = 0 \quad \text{和} \quad \nabla^2 v = v_{xx} + v_{yy} = 0,$$

且 $u, v$ 在 $D$ 上有连续的**二阶**偏导数。此时称 $u, v$ 为**调和函数** (harmonic functions)。

### 2.4 调和共轭函数（harmonic conjugate）

**定义**：若两个调和函数 $u, v$ 在区域 $D$ 上满足 C-R 方程，则 $f := u + iv$ 是 $D$ 上的解析函数，并称 $v$ 为 $u$ 的**调和共轭** (harmonic conjugate)。

**注**：给定调和函数 $u$，其调和共轭 $v$ 在**相差一个任意实常数的意义下唯一确定**（即解为 $v + K$，$K \in \mathbb{R}$）。

**例**：验证 $u(x,y) = x^4 - 6x^2 y^2 + y^4 + 7$ 调和，并求其调和共轭。

**第一步（验证调和）**：

$$u_x = 4x^3 - 12xy^2, \qquad u_{xx} = 12x^2 - 12y^2,$$

$$u_y = -12x^2 y + 4y^3, \qquad u_{yy} = -12x^2 + 12y^2,$$

故 $u_{xx} + u_{yy} = (12x^2 - 12y^2) + (-12x^2 + 12y^2) = 0$，$u$ 调和 ✓。

**第二步（用 C-R 方程建立 $v$ 的偏导）**：设 $v$ 为调和共轭，则

$$v_x = -u_y = 12x^2 y - 4y^3 \tag{1}$$

$$v_y = u_x = 4x^3 - 12xy^2 \tag{2}$$

**第三步（对 $x$ 积分 (1)）**：

$$v(x,y) = 4x^3 y - 4y^3 x + g(y),$$

其中 $g(y)$ 为待定的 $y$ 的函数。

**第四步（用 (2) 定 $g$）**：对 $y$ 求导得

$$v_y = 4x^3 - 12xy^2 + g'(y) = u_x = 4x^3 - 12xy^2 \;\Rightarrow\; g'(y) = 0,$$

即 $g(y) = K$ 为常数。故

$$v(x,y) = 4x^3 y - 4y^3 x + K \quad (K \in \mathbb{R}).$$

---

## 三、典型例题（Tutorial 2）

### 例 1【考点：连续性与极限的存在性】

设 $f(0) = 0$，$z \neq 0$ 时分别定义 $f$ 为 (1) $\dfrac{\operatorname{Im} z^2}{|z|^2}$，(2) $\dfrac{\operatorname{Re} z^2}{|z|}$。判断 $f$ 在 $z=0$ 处是否连续。

**(1) $f(z) = \dfrac{\operatorname{Im} z^2}{|z|^2}$：不连续。**

- 法一（极坐标）：令 $z = r(\cos\theta + i\sin\theta)$，$r > 0$。$\operatorname{Im} z^2 = r^2 \sin 2\theta$，故

$$f(z) = \frac{r^2 \sin 2\theta}{r^2} = \sin 2\theta,$$

$z \to 0$ 时 $\theta$ 随路径变化，极限值 $\sin 2\theta$ 不唯一 ⇒ 极限不存在 ⇒ 不连续。

- 法二（两条路径）：令 $z = x + iy$，$z^2 = x^2 - y^2 + 2xy i$，则 $f = \dfrac{2xy}{x^2 + y^2}$。
  - 沿 $y = 0$：$f \equiv 0 \to 0$；
  - 沿 $y = x$：$f = \dfrac{2x^2}{2x^2} = 1 \to 1$。

  两条路径极限不同 ⇒ 极限不存在 ⇒ **不连续**。

**(2) $f(z) = \dfrac{\operatorname{Re} z^2}{|z|}$：连续。**

- 极坐标：$\operatorname{Re} z^2 = r^2 \cos 2\theta$，故 $f(z) = \dfrac{r^2 \cos 2\theta}{r} = r \cos 2\theta$，且

$$\lim_{z \to 0} f(z) = \lim_{r \to 0} r \cos 2\theta = 0 = f(0),$$

故**连续** ✓。

- 直角坐标 + 夹逼：$f = \dfrac{x^2 - y^2}{\sqrt{x^2 + y^2}}$，由三角不等式

$$\left| \frac{x^2 - y^2}{\sqrt{x^2+y^2}} \right| \le \frac{x^2 + y^2}{\sqrt{x^2+y^2}} = \sqrt{x^2 + y^2} \to 0,$$

由夹逼定理 $\displaystyle \lim_{(x,y)\to(0,0)} f = 0 = f(0)$，故连续 ✓。

### 例 2【考点：可微性判断与 $f'(0)$ 的计算】

判断以下函数在 $z = 0$ 是否可微；可微则求 $f'(0)$，不可微则说明理由。

**(1) $f(z) = i(1-z)^n$，$n \in \mathbb{N}$：可微。**

$f$ 是多项式 ⇒ 整函数 ⇒ 处处可微。由链式法则：

$$f'(0) = i \cdot n(1-z)^{n-1} \cdot (-1)\Big|_{z=0} = -ni.$$

**(2) $f(z) = \operatorname{Re} z$：不可微。**

用导数定义，令 $z = x + iy$：

$$\frac{f(z+\Delta z) - f(z)}{\Delta z} = \frac{\operatorname{Re} \Delta z}{\Delta z}.$$

- 取 $\Delta z = i\Delta t$（纯虚方向，此时 $\operatorname{Re} \Delta z = 0$）：差商 $= 0$；
- 取 $\Delta z = \Delta x$（实轴方向，此时 $\operatorname{Re} \Delta z = \Delta z$）：差商 $= 1$。

两个方向的差商极限不同 ⇒ $\displaystyle \lim_{\Delta z \to 0} \frac{f(z+\Delta z)-f(z)}{\Delta z}$ 不存在 ⇒ $f$ 在 $0$ 不可微。

**(3) $f(z) = \dfrac{z - i}{z + i}$：可微。**

$f$ 是有理函数，除 $z = -i$ 外处处解析，故在 $z = 0$ 可微。由商法则：

$$f'(z) = \frac{1 \cdot (z+i) - (z-i) \cdot 1}{(z+i)^2} = \frac{2i}{(z+i)^2},$$

故

$$f'(0) = \frac{2i}{i^2} = -2i.$$

### 例 3【考点：复变函数的实部虚部分解】

求以下函数的 $u := \operatorname{Re} f$ 与 $v := \operatorname{Im} f$。

**(1) $f(z) = |z|^2 + \bar z - 5z$**。令 $z = x + iy$：

$$f(z) = x^2 + y^2 + (x - iy) - 5(x + iy) = x^2 + y^2 - 4x - i\,6y,$$

故

$$u(x,y) = x^2 + y^2 - 4x, \qquad v(x,y) = -6y.$$

**(2) $f(z) = \dfrac{1}{\bar z}$**（$z \neq 0$）。技巧：利用 $\bar z^{-1} = \dfrac{z}{|z|^2}$：

$$f(z) = \frac{1}{\bar z} = (\bar z)^{-1} = \frac{z}{|z|^2} = \frac{x + iy}{x^2 + y^2},$$

故

$$u(x,y) = \frac{x}{x^2 + y^2}, \qquad v(x,y) = \frac{y}{x^2 + y^2}.$$

### 例 4【考点：解析性判断（C-R 方程 / 整函数 / 有理函数）】

判断下列函数是否解析；若解析，说明解析区域。

**(1) $f(z) = i z \bar z = i|z|^2$：不解析。**

$u = 0$，$v = |z|^2 = x^2 + y^2$。则 $u_x = u_y = 0$，$v_x = 2x$，$v_y = 2y$。

C-R 方程 $u_x = v_y$（即 $0 = 2y$）只在 $y = 0$ 成立；$u_y = -v_x$（即 $0 = -2x$）只在 $x = 0$ 成立。C-R 方程仅可能在原点成立，而解析要求在**某邻域内处处**可微 ⇒ **$f$ 不解析**。

**(2) $f(z) = e^{y}(\sin x + i\cos x)$：整函数，在 $\mathbb{C}$ 上解析。**

$u = e^y \sin x$，$v = e^y \cos x$，则

$$u_x = e^y \cos x, \qquad u_y = e^y \sin x,$$

$$v_x = -e^y \sin x, \qquad v_y = e^y \cos x.$$

可见 $u_x = v_y$、$u_y = -v_x$ 对**所有** $x, y \in \mathbb{R}$ 成立（且偏导连续）⇒ $f$ 是整函数，在 $\mathbb{C}$ 上解析。

**(3) $f(z) = \dfrac{1}{z - z^5}$：在 $\mathbb{C} \setminus \{0, \pm 1, \pm i\}$ 上解析。**

$f$ 是有理函数，解析 ⟺ 分母 $z - z^5 \neq 0$。由

$$z - z^5 = z(1 - z^4) = 0 \;\Longleftrightarrow\; z = 0 \ \text{或}\ z^4 = 1 \;\Longleftrightarrow\; z \in \{ 0,\ 1,\ -1,\ i,\ -i \},$$

故 $f$ 在

$$\mathbb{C} \setminus \{ 0, 1, -1, i, -i \}$$

上解析。

### 例 5【考点：调和函数验证 + 求调和共轭 + 构造解析函数】

验证 $v(x,y) = xy$ 调和，并求一个解析函数 $f = u + iv$（$u$ 为实值且二阶连续可微）。

**(i) 验证调和**：

$$v_x = y,\quad v_{xx} = 0; \qquad v_y = x,\quad v_{yy} = 0,$$

故 $v_{xx} + v_{yy} = 0$，$v$ 调和 ✓。

**(ii) 求 $u$（使 $u + iv$ 解析，即 $u, v$ 满足 C-R 方程）**：

$$u_x = v_y = x, \qquad u_y = -v_x = -y.$$

对 $u_x = x$ 关于 $x$ 积分：

$$u(x,y) = \frac{x^2}{2} + g(y),$$

代入 $u_y = -y$：

$$-y = u_y = \left( \frac{x^2}{2} + g(y) \right)_y = g'(y) \;\Rightarrow\; g'(y) = -y \;\Rightarrow\; g(y) = -\frac{y^2}{2} + K \ (K \in \mathbb{R}).$$

故

$$u(x,y) = \frac{x^2 - y^2}{2} + K,$$

从而

$$f(z) = u + iv = \frac{x^2 - y^2}{2} + ixy + K = \frac{z^2}{2} + K.$$

---

## 四、期末复习要点

### 4.1 常见考点

1. **极限与连续性**：判断 $\lim_{z\to z_0} f(z)$ 是否存在、$f$ 在 $z_0$ 是否连续（路径法 / 极坐标法 / 夹逼）。
2. **可微性判断**：用导数定义（差商极限）判断在一点是否可微并求 $f'(z_0)$。
3. **解析性判断**：C-R 方程 + 偏导连续；多项式、$e^z$ 等整函数；有理函数在分母 $\neq 0$ 处解析。
4. **实部/虚部分解**：$f(z) \to u(x,y) + iv(x,y)$（含 $|z|^2$、$\bar z$、$1/\bar z$ 等）。
5. **C-R 方程（直角 / 极坐标）**及导数公式 $f' = u_x + iv_x = v_y - iu_y$。
6. **调和函数验证**（$u_{xx} + u_{yy} = 0$）与**求调和共轭**、构造解析函数。

### 4.2 易错点

- **极限存在必须与路径无关**：沿一两条路径极限相同不能证明极限存在；沿两条路径极限不同即可证明极限不存在。
- **C-R 方程成立只是解析的必要条件**：解析还要求 $u, v$ 偏导连续，且在**整个邻域**内处处满足 C-R；只在个别点满足（如 $\bar z^2$、$iz\bar z$ 只在原点满足）⇒ **不解析**。
- **可微 ≠ 解析**：解析 = 邻域内处处可微。
- **常见"陷阱"函数**：$\operatorname{Re} z$、$\operatorname{Im} z$、$\bar z$、$|z|$、$\bar z^2$ 都连续但**不可微/不解析**（含 $\bar z$ 的函数一般都不解析，如 $z\bar z = |z|^2$）。
- **极坐标 C-R 别丢系数**：$u_r = \frac{1}{r} v_\theta$、$v_r = -\frac{1}{r} u_\theta$，求导公式里还有因子 $e^{-i\theta_0}$ 和 $\frac{1}{r_0}$。
- **调和共轭有方向性且不唯一**：$v$ 是 $u$ 的调和共轭时 $f = u + iv$ 解析，$v$ 只确定到相差实常数 $K$（若 $v$ 是 $u$ 的调和共轭，则 $-u$ 是 $v$ 的调和共轭）。
- **代换化简**：$z = x + iy$、$\bar z = x - iy$、$z\bar z = |z|^2$、$\dfrac{1}{\bar z} = \dfrac{z}{|z|^2}$、$\dfrac{1}{z} = \dfrac{\bar z}{|z|^2}$；复平面中 $\operatorname{Im} z^2 = 2xy$、$\operatorname{Re} z^2 = x^2 - y^2$。

### 4.3 解题套路 / 模板

**模板 A：判断连续（极限）**
1. 若怀疑极限不存在：取 $z = re^{i\theta}$，看结果是否依赖 $\theta$；或取两条路径（如 $y = 0$ 与 $y = x$）求极限，不同 ⇒ 极限不存在 ⇒ 不连续。
2. 若怀疑连续：极坐标化后用 $r \to 0$ 算极限，或用不等式放缩 + 夹逼，与 $f(z_0)$ 比较。

**模板 B：判断一点是否可微（求 $f'(z_0)$）**
1. 能看出函数类型（多项式 / 有理函数）→ 直接用求导法则 + 链式法则 / 商法则代入 $z_0$；
2. 否则用定义：算差商 $\dfrac{f(z_0 + \Delta z) - f(z_0)}{\Delta z}$，沿两个不同方向（实轴 $\Delta z = \Delta x$、虚轴 $\Delta z = i\Delta t$）取极限比较。

**模板 C：判断解析性及解析区域**
1. 写出 $u, v$；
2. 求 $u_x, u_y, v_x, v_y$，说明连续；
3. 检验 C-R 方程：处处成立 ⇒ 解析（并给出区域）；只在某些点成立 ⇒ 不解析；
4. 有理函数直接解 $Q(z) \neq 0$ 得解析区域；多项式、$e^z$ 直接写"整函数"。

**模板 D：求调和共轭 $v$（已知调和函数 $u$）**
1. 验证：算 $u_{xx} + u_{yy} = 0$（$v$ 同理）；
2. 由 C-R：$v_x = -u_y$，$v_y = u_x$；
3. 对 $v_x = -u_y$ 关于 $x$ 积分：$v = \int (-u_y)\, dx + g(y)$；
4. 令 $v_y$ 与 $u_x$ 相等，解出 $g'(y)$，积分得 $g(y)$；
5. 写出 $v(x,y) = \cdots + K$，并凑出 $f(z) = u + iv$（最好化成 $z$ 的表达式，如 $\frac{z^2}{2} + K$）。

**速记结论**：多项式是整函数；有理函数 $\frac{P}{Q}$ 在 $Q \neq 0$ 处解析；$e^z$ 是整函数且 $(e^z)' = e^z$；解析函数的实部、虚部都是调和函数；解析函数满足拉普拉斯方程 $\nabla^2 f = 0$。
