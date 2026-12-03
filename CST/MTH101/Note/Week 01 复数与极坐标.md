---
tags: [MTH101, 课程笔记, 期末复习]
week: 01
course: MTH101 Engineering Mathematics I
---

# Week 01 复数与极坐标

> 教材：Kreyszig《Advanced Engineering Mathematics》。本周 = Lecture 1（复数的代数表示与几何表示、共轭）+ Lecture 2（模与辐角、极坐标/指数形式、幂与方根、代数基本定理）。

## 一、讲义知识点

### 1.1 虚数单位（Imaginary Unit）

- 动机：实数域内 $x^2 = -1$ 无解。
- 引入虚数单位 $i$，满足
  $$i^2 = -1,$$
  于是 $x^2 = -1$ 的解为 $x = \pm i$。

### 1.2 复数与代数表示（Complex Numbers; Algebraic Form）

- 复数集（set of complex numbers）：
  $$\mathbb{C} = \{z = x + iy \mid x, y \in \mathbb{R}\}.$$
- 代数表示（algebraic form）：$z = x + iy$，其中
  - 实部（real part）：$\operatorname{Re} z = x$；
  - 虚部（imaginary part）：$\operatorname{Im} z = y$。
  > 注意：虚部是实数 $y$，不含 $i$。例：$3+2i$ 的实部为 $3$，虚部为 $2$。

### 1.3 复数的四则运算（Operations）

设 $z_1 = x_1 + iy_1$，$z_2 = x_2 + iy_2$。

| 运算 | 公式 |
| --- | --- |
| 加法 | $z_1 + z_2 = (x_1 + x_2) + i(y_1 + y_2)$ |
| 乘法 | $z_1 z_2 = (x_1x_2 - y_1y_2) + i(x_1y_2 + x_2y_1)$（展开后用 $i^2 = -1$） |
| 加法逆元 | $-z = -x - iy$ |
| 减法 | $z_1 - z_2 = z_1 + (-z_2) = (x_1-x_2) + i(y_1-y_2)$ |
| 乘法逆元 | $z^{-1} = \dfrac{1}{x+iy} = \dfrac{x-iy}{x^2+y^2} = \dfrac{x}{x^2+y^2} - i\dfrac{y}{x^2+y^2}$ |
| 除法（$z_2 \ne 0$） | $\dfrac{z_1}{z_2} = z_1 \cdot z_2^{-1} = \dfrac{x_1x_2 + y_1y_2}{x_2^2+y_2^2} + i\dfrac{x_2y_1 - x_1y_2}{x_2^2+y_2^2}$ |

- 相等：$z_1 = z_2 \iff x_1 = x_2$ 且 $y_1 = y_2$（实部、虚部分别相等）。
- 除法口诀：分子分母同乘分母的共轭，使分母实数化。

### 1.4 $\mathbb{C}$ 是域（Field）

对任意 $z_1, z_2, z_3 \in \mathbb{C}$：

- 交换律：$z_1 + z_2 = z_2 + z_1$，$z_1 z_2 = z_2 z_1$；
- 结合律：$z_1 + (z_2+z_3) = (z_1+z_2)+z_3$，$z_1(z_2z_3) = (z_1z_2)z_3$；
- 加法单位元：$z + 0 = z$；乘法单位元：$z \cdot 1 = z$；
- 加法逆元：$z + (-z) = 0$；乘法逆元：$z \cdot z^{-1} = 1$（$z \in \mathbb{C}\setminus\{0\}$）；
- 分配律：$z_1(z_2+z_3) = z_1z_2 + z_1z_3$。

### 1.5 几何表示：复平面（Complex Plane）

- $z = x + iy$ 的几何表示是平面上的点 $(x, y)$；横轴（单位 $1$）为实轴（real axis），纵轴（单位 $i$）为虚轴（imaginary axis）。
- 特别地，虚数单位的几何表示为 $i = (0,1)$。
- 加法 $z_1 + z_2$ 即实部、虚部分别相加，对应坐标（向量）相加。

### 1.6 共轭复数（Complex Conjugate）

- 定义：若 $z = x + iy$，则 $\bar z = x - iy$；几何上 $\bar z$ 是 $z$ 关于实轴的反射（reflection）。
- 性质：
  $$\operatorname{Re} z = \frac{z+\bar z}{2}, \qquad \operatorname{Im} z = \frac{z-\bar z}{2i};$$
  $$\overline{z_1+z_2} = \bar z_1+\bar z_2,\quad \overline{z_1-z_2} = \bar z_1-\bar z_2,\quad \overline{z_1 z_2} = \bar z_1 \,\bar z_2,\quad \overline{\left(\frac{z_1}{z_2}\right)} = \frac{\bar z_1}{\bar z_2}.$$
  即：共轭运算与四则运算"可交换"。

### 1.7 模（Modulus）

- 定义：$|z| = \sqrt{x^2 + y^2}$，即点 $z$ 到原点的距离。
- 性质（$n \in \mathbb{N}$）：
  - 三角不等式（triangle inequality）：$|z_1 \pm z_2| \le |z_1| + |z_2|$；
  - $|z_1 z_2| = |z_1|\,|z_2|$；
  - $|z^n| = |z|^n$；
  - $|z|^2 = z\bar z$；
  - $z^{-1} = \dfrac{\bar z}{|z|^2}$。
- 三角不等式证明（思路）：$|z_1+z_2| = |(x_1+x_2) + i(y_1+y_2)| = \sqrt{(x_1+x_2)^2 + (y_1+y_2)^2} \le \sqrt{x_1^2+y_1^2} + \sqrt{x_2^2+y_2^2} = |z_1|+|z_2|$，最后一步用到 Cauchy–Schwarz 不等式
  $$x_1x_2 + y_1y_2 \le \sqrt{(x_1^2+y_1^2)(x_2^2+y_2^2)}.$$
  $|z_1-z_2| \le |z_1|+|z_2|$ 由 $|z_1-z_2| = |z_1 + (-z_2)|$ 同理可得。
- **复数不能比较大小**："$z_2 > z_1$" 无意义。例：$z_1 = 1+2i$，$z_2 = 3+4i$ 时不能写 $z_2 > z_1$，只能比较模：$|z_2| = 5 > \sqrt{5} = |z_1|$。

### 1.8 辐角（Argument）

- 主辐角（principal argument）$\operatorname{Arg}(z)$：实轴正向到射线 $Oz$ 的夹角，单位为**弧度**，取值 $\operatorname{Arg}(z) \in (-\pi, \pi]$。
  - 逆时针方向：$\operatorname{Arg}(z) > 0$；顺时针方向：$\operatorname{Arg}(z) < 0$。
- 辐角（argument）：$\arg(z) = \operatorname{Arg}(z) + 2k\pi$，$k \in \mathbb{Z}$。每个 $z \neq 0$ 对应无穷多个辐角。
- 主辐角的分象限公式（$z = x+iy \neq 0$，$\theta = \operatorname{Arg}(z)$）：

| 位置 | $\theta = \operatorname{Arg}(z)$ |
| --- | --- |
| $x > 0$（一、四象限） | $\arctan\dfrac{y}{x}$ |
| $x < 0$ 且 $y \ge 0$（二象限、负实轴） | $\arctan\dfrac{y}{x} + \pi$ |
| $x < 0$ 且 $y < 0$（三象限） | $\arctan\dfrac{y}{x} - \pi$ |
| $x = 0$ 且 $y > 0$ | $\dfrac{\pi}{2}$ |
| $x = 0$ 且 $y < 0$ | $-\dfrac{\pi}{2}$ |

- 例：$z_1 = 1+i$：$\operatorname{Arg} = \arctan 1 = \frac{\pi}{4}$；$z_2 = 1-i$：$\operatorname{Arg} = -\frac{\pi}{4}$；$z_3 = -1-i$：$\operatorname{Arg} = \arctan 1 - \pi = -\frac{3\pi}{4}$；$z_4 = -1+i$：$\operatorname{Arg} = \arctan(-1) + \pi = \frac{3\pi}{4}$。
- 例：$z = -\sqrt{3} - i$（第三象限）：$\operatorname{Arg}(z) = \arctan\dfrac{-1}{-\sqrt{3}} - \pi = \dfrac{\pi}{6} - \pi = -\dfrac{5\pi}{6}$，$\arg(z) = -\dfrac{5\pi}{6} + 2n\pi$（$n \in \mathbb{Z}$）。
- 例：$z = -\sqrt{3} + i$（第二象限）：$\arctan\dfrac{1}{-\sqrt{3}} = -\dfrac{\pi}{6}$，故 $\operatorname{Arg}(z) = -\dfrac{\pi}{6} + \pi = \dfrac{5\pi}{6}$，$\arg(z) = \dfrac{5\pi}{6} + 2n\pi$。（讲义此处给出 $\frac{2\pi}{3}$，系 PDF 错位/笔误，经核算正确值为 $\frac{5\pi}{6}$。）

### 1.9 极坐标形式与指数形式（Polar & Exponential Forms）

- 极坐标形式（polar form）：$z = r(\cos\theta + i\sin\theta)$，其中 $r = |z| > 0$，$\theta = \operatorname{Arg}(z) \in (-\pi,\pi]$。
- 欧拉公式（Euler's formula）：对任意 $\theta \in \mathbb{R}$，
  $$e^{i\theta} = \cos\theta + i\sin\theta.$$
- 指数形式（exponential form）：
  $$z = r(\cos\theta + i\sin\theta) = re^{i\theta}.$$
- 例：$z = -\sqrt{3} - i$：$r = \sqrt{(-1)^2 + (-\sqrt{3})^2} = \sqrt{4} = 2$，$\theta = -\dfrac{5\pi}{6}$，故
  $$z = 2\left[\cos\left(-\frac{5\pi}{6}\right) + i\sin\left(-\frac{5\pi}{6}\right)\right] = 2e^{-5\pi i/6}.$$
- 乘除的几何意义（极坐标/指数形式下的乘法与除法）：
  $$z_1 z_2 = r_1r_2\left[\cos(\theta_1+\theta_2) + i\sin(\theta_1+\theta_2)\right] = r_1r_2\, e^{i(\theta_1+\theta_2)},$$
  $$\frac{z_1}{z_2} = \frac{r_1}{r_2}\left[\cos(\theta_1-\theta_2) + i\sin(\theta_1-\theta_2)\right] = \frac{r_1}{r_2}\, e^{i(\theta_1-\theta_2)}.$$
  口诀：**模相乘（除）、辐角相加（减）**。

### 1.10 复数的 $n$ 次幂（De Moivre 公式）

若 $z = re^{i\theta} = r(\cos\theta + i\sin\theta)$，则对 $n = 0, 1, 2, \dots$：
$$z^n = r^n\left[\cos(n\theta) + i\sin(n\theta)\right] = r^n e^{in\theta}.$$

- 例：$i = e^{i\pi/2}$，故 $i^0 = 1$，$i^2 = e^{i\pi} = -1$，$i^3 = e^{3\pi i/2} = -i$，$i^4 = e^{2\pi i} = 1$。

### 1.11 复数的 $n$ 次方根（nth Roots）

- 对给定 $z \in \mathbb{C}$，方程 $\omega^n = z$ **恰有 $n$ 个不同的解**。若 $z = re^{i\theta}$，则
  $$\omega_k = \sqrt[n]{z} = r^{1/n}\, e^{i(\theta + 2k\pi)/n}, \qquad k = 0, 1, \dots, n-1.$$
- 所有 $n$ 次根有相同的模 $r^{1/n}$，辐角依次相差 $\dfrac{2\pi}{n}$；几何上它们是以原点为圆心、半径 $r^{1/n}$ 的圆的内接正 $n$ 边形的顶点。
- 例（5 次单位根）：求 1 的所有 5 次根。$1 = e^{i0}$，故
  $$\omega_k = e^{2k\pi i/5}, \qquad k = 0,1,2,3,4,$$
  即 $\omega_0 = 1$，$\omega_1 = e^{2\pi i/5}$，$\omega_2 = e^{4\pi i/5}$，$\omega_3 = e^{6\pi i/5} = e^{-4\pi i/5}$，$\omega_4 = e^{8\pi i/5} = e^{-2\pi i/5}$。

### 1.12 代数基本定理（Fundamental Theorem of Algebra）

- **定理**：每个非常数（单变量、复系数）多项式在复平面内至少有一个复根。
- 证明思路（讲义图示）：对 $p(z) = a_n z^n + \dots + a_1z + a_0$（$a_n \ne 0$），令 $z = re^{i\theta}$。固定 $r$ 时 $p(re^{i\theta})$ 是一条闭曲线；$r$ 很大时最高次项主导，曲线近似圆心在原点、半径 $|a_n|r^n$ 的大圆（原点在其内部）；$r$ 很小时 $p(z) \approx a_0$，曲线是以 $a_0$ 为中心的小圆（原点在其外部）。连续缩小 $r$，曲线必在某个 $r_0$ 处穿过原点，即存在 $\theta_0$ 使 $p(r_0 e^{i\theta_0}) = 0$。例：$p(z) = z^2 + 1$ 的根为 $z = \pm i$。
- 推论 1（$n$ 次分解）：$n$ 次多项式恰有 $n$ 个复根（重根按重数计），且
  $$p(z) = C(z-b_1)(z-b_2)\cdots(z-b_n),$$
  即任何 $n$ 次多项式总能分解为 $n$ 个一次因式之积。
- 推论 2（实系数多项式）：若实系数多项式以 $z_0$ 为根，则 $\bar z_0$ 也是根（非实复根成对出现）；故实系数多项式可分解为实系数一次因式与不可约二次因式的乘积，其非实复根的个数必为偶数。
- 例：求 $x^2 - 4x + 29$ 的根。由求根公式
  $$x = \frac{4 \pm \sqrt{(-4)^2 - 4 \cdot 1 \cdot 29}}{2} = \frac{4 \pm \sqrt{-100}}{2} = \frac{4 \pm 10i}{2} = 2 \pm 5i,$$
  两根 $2+5i$ 与 $2-5i$ 互为共轭。

## 二、典型例题

### 例 1【考点：模的性质证明】Tutorial Q1

**题目**：证明对任意 $z_1, z_2 \in \mathbb{C}$，有 $|z_1 z_2| = |z_1|\,|z_2|$。

**思路**：设 $z_1 = x_1 + iy_1$，$z_2 = x_2 + iy_2$，直接按定义计算并配方。

**解**：
$$z_1z_2 = x_1x_2 - y_1y_2 + i(x_1y_2 + x_2y_1),$$
$$|z_1z_2| = \sqrt{(x_1x_2 - y_1y_2)^2 + (x_1y_2 + x_2y_1)^2} = \sqrt{x_1^2x_2^2 + y_1^2y_2^2 + x_1^2y_2^2 + x_2^2y_1^2} = \sqrt{(x_1^2+y_1^2)(x_2^2+y_2^2)} = |z_1|\,|z_2|. \quad \square$$

### 例 2【考点：四则运算、Re/Im、共轭的综合计算】Tutorial Q2

**题目**：设 $z_1 = -2+5i$，$z_2 = 3-i$，求下列各式（写出过程）。

**(1) 乘积与商**：
$$z_1z_2 = (-2+5i)(3-i) = -6 + 2i + 15i - 5i^2 = -1 + 17i,$$
$$\frac{z_1}{z_2} = \frac{z_1\bar z_2}{|z_2|^2} = \frac{(-2+5i)(3+i)}{10} = -\frac{11}{10} + \frac{13}{10}i, \qquad \frac{z_2}{z_1} = \frac{(3-i)(-2-5i)}{29} = -\frac{11}{29} - \frac{13}{29}i.$$

**(2) Re 与 1/Re 的区别**：
- $z_1^2 = (-2+5i)^2 = -21-20i$，故 $\operatorname{Re}(z_1^2) = -21$；
- $(\operatorname{Re} z_1)^2 = (-2)^2 = 4$；
- $z_2^2 = 8-6i$，$\dfrac{1}{z_2^2} = \dfrac{1}{8-6i} = \dfrac{8+6i}{100} = \dfrac{2}{25} + \dfrac{3}{50}i$，故 $\operatorname{Re}\!\left(\dfrac{1}{z_2^2}\right) = \dfrac{2}{25}$；
- $\dfrac{1}{\operatorname{Re}(z_2^2)} = \dfrac{1}{8}$。

> 注意：$\operatorname{Re}(z^2) \ne (\operatorname{Re} z)^2$，且 $\operatorname{Re}(1/z^2) \ne 1/\operatorname{Re}(z^2)$。

**(3) 平方差**：
$$(z_1-z_2)^2 = (-5+6i)^2 = -11-60i,$$
$$z_1^2 - z_2^2 = (-21-20i) - (8-6i) = -29-14i \quad \left(\text{或} = (z_1+z_2)(z_1-z_2)\right).$$

> 注意：$(z_1-z_2)^2 \ne z_1^2 - z_2^2$。

**(4) 共轭运算**（PDF 中上划线丢失，实为 $\overline{z_1}\,\overline{z_2}$ 与 $\overline{z_1}/\overline{z_2}$）：
$$\bar z_1\,\bar z_2 = (-2-5i)(3+i) = -1-17i = \overline{z_1z_2},$$
$$\frac{\bar z_1}{\bar z_2} = \frac{-2-5i}{3+i} = \frac{(-2-5i)(3-i)}{10} = -\frac{11}{10} - \frac{13}{10}i = \overline{\left(\frac{z_1}{z_2}\right)}.$$

### 例 3【考点：用 $x, y$ 表出 Re/Im；$(1+i)$ 的高次幂】Tutorial Q3

**题目**：设 $z = x + iy$，用 $x, y$ 表示下列各式。

**(1)** $\operatorname{Re}\!\left[(1+i)^{16}z^2\right]$：
$$1+i = \sqrt{2}\,e^{i\pi/4} \implies (1+i)^{16} = (\sqrt{2})^{16} e^{4\pi i} = 256,$$
故 $\operatorname{Re}\!\left[(1+i)^{16}z^2\right] = 256 \cdot \operatorname{Re}(z^2) = 256(x^2-y^2)$。

**(2)** $\operatorname{Re}(z/\bar z)$ 与 $\operatorname{Im}(z/\bar z)$：利用 $z\bar z = |z|^2$，
$$\frac{z}{\bar z} = \frac{z^2}{z\bar z} = \frac{(x^2-y^2) + 2xyi}{x^2+y^2} \implies \operatorname{Re}\!\left(\frac{z}{\bar z}\right) = \frac{x^2-y^2}{x^2+y^2},\quad \operatorname{Im}\!\left(\frac{z}{\bar z}\right) = \frac{2xy}{x^2+y^2}.$$

**(3)** $\operatorname{Im}(1/\bar z^2)$：
$$\operatorname{Im}\!\left(\frac{1}{\bar z^2}\right) = \operatorname{Im}\!\left(\frac{z^2}{(z\bar z)^2}\right) = \frac{2xy}{(x^2+y^2)^2}.$$

### 例 4【考点：主辐角的象限判断与辐角调整】Tutorial Q4

**题目**：求下列复数的主辐角 $\operatorname{Arg}(z)$。

**(1)** $\dfrac{\sqrt{2} + \frac{i}{3}}{-\sqrt{8} - \frac{2i}{3}}$：分母实数化（乘分母共轭），
$$z = \frac{(\sqrt{2} + \frac{i}{3})(-\sqrt{8} + \frac{2i}{3})}{8 + \frac{4}{9}} = \frac{-38/9}{76/9} = -\frac{1}{2} \implies \operatorname{Arg}(z) = \pi.$$

**(2)** $1 + \frac{1}{2}\pi i$ 位于第一象限，$\operatorname{Arg}(z) = \arctan\dfrac{\pi/2}{1} = \arctan\left(\dfrac{\pi}{2}\right)$。

**(3)** $(1-i)^{20}$：由 $1 - i = \sqrt{2}\,e^{-i\pi/4}$，
$$z = (\sqrt{2})^{20}e^{-5\pi i} = 2^{10}e^{(-5\pi + 6\pi)i} = 1024\,e^{i\pi} \implies \operatorname{Arg}(z) = \pi.$$
> 关键：$-5\pi \notin (-\pi, \pi]$，须加 $2\pi$ 的整数倍（此处 $+6\pi$）把辐角调回主值区间。

### 例 5【考点：四象限 Arg、指数形式与极坐标乘除】Tutorial Q5

**题目**：求 $z_1 = 1+i$，$z_2 = -1+i$，$z_3 = \sqrt{3}-i$，$z_4 = -\sqrt{3}-i$ 的 $\arg(z)$ 与 $\operatorname{Arg}(z)$；写出指数形式并计算 $z_1z_2$，$\dfrac{z_2}{z_3}$，$z_3z_4$，$\dfrac{z_1}{z_4}$。

**解**（先判象限，再用分象限公式）：

| $z$ | 象限 | $\operatorname{Arg}(z)$ | $\arg(z) = \operatorname{Arg} + 2n\pi$ | $|z|$ | 指数形式 |
| --- | --- | --- | --- | --- | --- |
| $z_1 = 1+i$ | 一 | $\frac{\pi}{4}$ | $\frac{\pi}{4} + 2n\pi$ | $\sqrt{2}$ | $\sqrt{2}\,e^{i\pi/4}$ |
| $z_2 = -1+i$ | 二 | $\frac{3\pi}{4}$ | $\frac{3\pi}{4} + 2n\pi$ | $\sqrt{2}$ | $\sqrt{2}\,e^{3\pi i/4}$ |
| $z_3 = \sqrt{3}-i$ | 四 | $-\frac{\pi}{6}$ | $-\frac{\pi}{6} + 2n\pi$ | $2$ | $2e^{-i\pi/6}$ |
| $z_4 = -\sqrt{3}-i$ | 三 | $-\frac{5\pi}{6}$ | $-\frac{5\pi}{6} + 2n\pi$ | $2$ | $2e^{-5\pi i/6}$ |

（$n \in \mathbb{Z}$。）运算（模相乘除、辐角相加减）：

$$z_1z_2 = \sqrt{2}\sqrt{2}\,e^{i(\pi/4 + 3\pi/4)} = 2e^{i\pi} = -2,$$
$$\frac{z_2}{z_3} = \frac{\sqrt{2}}{2}\,e^{i[3\pi/4 - (-\pi/6)]} = \frac{\sqrt{2}}{2}\,e^{11\pi i/12},$$
$$z_3z_4 = 4e^{i(-\pi/6 - 5\pi/6)} = 4e^{-i\pi} = -4 \quad (\text{即 } 4e^{i\pi}),$$
$$\frac{z_1}{z_4} = \frac{\sqrt{2}}{2}\,e^{i[\pi/4 - (-5\pi/6)]} = \frac{\sqrt{2}}{2}\,e^{13\pi i/12} = \frac{\sqrt{2}}{2}\,e^{-11\pi i/12}.$$

### 例 6【考点：$z^n = c$ 型方程、$n$ 次方根公式】Tutorial Q6

**题目**：(1) 解 $z^4 = i$；(2) 解 $z^3 - i - 1 = 0$。

**(1)** $i = e^{i\pi/2}$，故
$$z = e^{i(\pi/2 + 2k\pi)/4} = e^{i(\pi/8 + k\pi/2)}, \qquad k \in \{0,1,2,3\},$$
四个根：
$$z_1 = e^{i\pi/8},\quad z_2 = e^{5\pi i/8},\quad z_3 = e^{9\pi i/8} = e^{-7\pi i/8},\quad z_4 = e^{13\pi i/8} = e^{-3\pi i/8}.$$

**(2)** $z^3 = 1+i = \sqrt{2}\,e^{i\pi/4}$，故
$$z = 2^{1/6}\,e^{i(\pi/4 + 2k\pi)/3}, \qquad k \in \{0,1,2\},$$
三个根：
$$z_1 = 2^{1/6}e^{i\pi/12},\quad z_2 = 2^{1/6}e^{3\pi i/4},\quad z_3 = 2^{1/6}e^{17\pi i/12} = 2^{1/6}e^{-7\pi i/12}.$$

### 例 7【考点：极坐标形式的乘除】讲义例题

**题目**：设 $z_1 = -\sqrt{3}-i$，$z_2 = 1+i$，计算 $z_1z_2$ 与 $\dfrac{z_1}{z_2}$。

**解**：$z_1 = 2e^{-5\pi i/6}$，$z_2 = \sqrt{2}\,e^{i\pi/4}$，故
$$z_1z_2 = 2\sqrt{2}\,e^{i(-5\pi/6 + \pi/4)} = 2\sqrt{2}\,e^{-7\pi i/12},$$
$$\frac{z_1}{z_2} = \frac{2}{\sqrt{2}}\,e^{i(-5\pi/6 - \pi/4)} = \sqrt{2}\,e^{-13\pi i/12} = \sqrt{2}\,e^{11\pi i/12}.$$

### 例 8【考点：实系数多项式求根 / 共轭根成对】讲义例题

**题目**：求 $x^2 - 4x + 29$ 的根。

**解**：判别式 $\Delta = 16 - 116 = -100 < 0$，由求根公式
$$x = \frac{4 \pm \sqrt{-100}}{2} = \frac{4 \pm 10i}{2} = 2 \pm 5i.$$
两根 $2+5i$ 与 $2-5i$ 互为共轭——体现"实系数多项式的非实根成对出现"。

## 三、期末复习要点

### 常见考点

1. 复数四则运算：尤其除法（分子分母同乘 $\bar z_2$，化为 $\dfrac{z_1\bar z_2}{|z_2|^2}$）。
2. 实部、虚部、共轭、模的复合运算：$\operatorname{Re}(z^2)$、$\operatorname{Re}(1/z^2)$、$z/\bar z$ 等；活用 $z\bar z = |z|^2$、$\operatorname{Re} z = \frac{z+\bar z}{2}$、$\operatorname{Im} z = \frac{z-\bar z}{2i}$。
3. 求 $|z|$、$\operatorname{Arg}(z)$（注意象限）、$\arg(z)$（$+2k\pi$）。
4. 代数式 $\leftrightarrow$ 极坐标/指数形式互化：$z = x+iy = r(\cos\theta + i\sin\theta) = re^{i\theta}$。
5. 用指数形式做乘、除、乘方（De Moivre 公式 $z^n = r^n e^{in\theta}$）。
6. 解 $z^n = c$：恰有 $n$ 个根，$k = 0, 1, \dots, n-1$；根均匀分布在圆上（正 $n$ 边形顶点）。
7. 代数基本定理：$n$ 次多项式有 $n$ 个复根；实系数多项式非实根成对（共轭），如已知一根 $2+5i$，另一根必为 $2-5i$。

### 易错点

- **复数不能比较大小**：$z_2 > z_1$ 无意义，只能比较模 $|z_2| > |z_1|$。
- $\operatorname{Im} z$ 是实数 $y$，不含 $i$。
- $\operatorname{Arg}(z) \in (-\pi, \pi]$：算出的辐角超出区间要 $\pm 2\pi$ 调整（如 $e^{-5\pi i} \to e^{i\pi}$，$e^{13\pi i/12} \to e^{-11\pi i/12}$）。
- $\arctan$ 值域是 $(-\pi/2, \pi/2)$：第二、三象限必须 $\pm\pi$ 修正；纯虚数（$x=0$）用 $\pm\frac{\pi}{2}$，不能用 $\arctan\frac{y}{x}$。
- $\arg(z)$ 与 $\operatorname{Arg}(z)$ 的区别：前者多值（$\operatorname{Arg} + 2k\pi$），后者唯一；$z = 0$ 无辐角。
- $\operatorname{Re}(z^2) \ne (\operatorname{Re} z)^2$；$\operatorname{Re}(1/z^2) \ne 1/\operatorname{Re}(z^2)$；$(z_1-z_2)^2 \ne z_1^2 - z_2^2$。
- $z^n = c$ 恰有 $n$ 个根：$k$ 只取 $0$ 到 $n-1$，不要漏根、也不要多写重复的根。
- 角度一律用**弧度**。

### 解题套路 / 模板

- **除法模板**：$\dfrac{z_1}{z_2} = \dfrac{z_1 \bar z_2}{|z_2|^2}$（分母实数化）。
- **化指数形式三步**：① $r = |z| = \sqrt{x^2+y^2}$；② 按象限求 $\theta = \operatorname{Arg}(z)$（先画图定象限）；③ 写 $z = re^{i\theta}$。
- **求 $\operatorname{Arg}$ 模板**：先判象限（$x, y$ 符号）→ 选分象限公式 → 必要时把结果调整进 $(-\pi, \pi]$。
- **乘、除、幂模板**：统一化指数形式后，"模相乘除、辐角相加减"；乘方用 $z^n = r^n e^{in\theta}$。
- **$n$ 次根模板**：$z = re^{i\theta}$ → $\omega_k = r^{1/n}e^{i(\theta+2k\pi)/n}$（$k = 0,\dots,n-1$）→ 各根辐角按需调整到 $(-\pi, \pi]$；作图即正 $n$ 边形顶点。
- **二次方程模板**：$\Delta < 0$ 时 $x = \dfrac{-b \pm i\sqrt{-\Delta}}{2a}$，两根为共轭对。
