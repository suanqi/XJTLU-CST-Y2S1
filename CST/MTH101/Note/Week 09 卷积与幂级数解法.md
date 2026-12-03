---
tags: [MTH101, 课程笔记, 期末复习]
week: 09
course: MTH101 Engineering Mathematics I
---

# Week 09 卷积与幂级数解法

> 对应 Lecture 15（Differentiation and Integration of Transforms; Power Series and ODEs）与 Tutorial 9（Convolution, Differentiation and Integration of Transforms）。本周四大主题：**卷积 (Convolution)**、**变换的微分 (Differentiation of Transforms)**、**变换的积分 (Integration of Transforms)**、**幂级数 (Power Series) 与 ODE 的幂级数解法**。

## 一、卷积 (Convolution)

### 1.1 卷积定理 (Convolution Theorem)

**定理** 设函数 $f,g$ 的 Laplace 变换存在，分别记为 $F(s)=\mathcal{L}[f]$、$G(s)=\mathcal{L}[g]$，则乘积 $H=FG$ 是函数

$$h(t)=(f*g)(t):=\int_0^t f(\tau)\,g(t-\tau)\,\mathrm{d}\tau$$

的 Laplace 变换。称 $f*g$ 为 $f$ 与 $g$ 的**卷积 (convolution)**，即

$$\boxed{\;\mathcal{L}[f*g]=F(s)\,G(s)\;}$$

**证明思路**（二重积分换元）：

$$F(s)G(s)=\int_0^\infty e^{-s\tau}f(\tau)\,\mathrm{d}\tau\int_0^\infty e^{-sp}g(p)\,\mathrm{d}p=\int_0^\infty\!\!\int_0^\infty e^{-s(\tau+p)}f(\tau)g(p)\,\mathrm{d}\tau\,\mathrm{d}p.$$

令 $t=\tau+p\ (\ge\tau)$，则 $0\le t<\infty$ 且 $0\le\tau\le t$，换元得

$$F(s)G(s)=\int_0^\infty e^{-st}\left[\int_0^t g(t-\tau)f(\tau)\,\mathrm{d}\tau\right]\mathrm{d}t=\int_0^\infty e^{-st}h(t)\,\mathrm{d}t=\mathcal{L}[h(t)],$$

即乘积 $FG$ 确实是 $h=f*g$ 的 Laplace 变换。

### 1.2 卷积的性质

设 $f,g,g_1,g_2,h$ 为函数且 $\mathcal{L}[f],\mathcal{L}[g]$ 存在，则

| 性质 | 内容 |
| --- | --- |
| 定义 | $(f*g)(t)=\displaystyle\int_0^t f(\tau)\,g(t-\tau)\,\mathrm{d}\tau$ |
| 卷积定理 | $\mathcal{L}[f*g]=\mathcal{L}[f]\,\mathcal{L}[g]$ |
| 交换律 (commutative) | $f*g=g*f$ |
| 分配律 (distributive) | $f*(g_1+g_2)=f*g_1+f*g_2$ |
| 结合律 (associative) | $(f*g)*h=f*(g*h)$ |
| 零元 | $f*0=0*f=0$ |

**讲义例题（直接计算卷积）**

1. $f(t)=e^t,\ g(t)=t$（$t\ge0$）：用分部积分 (integration by parts)

$$(f*g)(t)=\int_0^t e^{\tau}(t-\tau)\,\mathrm{d}\tau=e^t-t-1.$$

2. $f(t)=\sin(\omega t),\ g(t)=\cos(\omega t)$：利用积化和差公式 $\cos\theta\sin\psi=\dfrac12\big[\sin(\theta+\psi)-\sin(\theta-\psi)\big]$，

$$\begin{aligned}(f*g)(t)&=\int_0^t\sin(\omega\tau)\cos(\omega(t-\tau))\,\mathrm{d}\tau=\int_0^t\frac12\big[\sin(\omega t)-\sin(\omega t-2\omega\tau)\big]\mathrm{d}\tau\\[2pt]&=\left[\frac12\,\tau\sin(\omega t)+\frac1{4\omega}\cos(2\omega\tau-\omega t)\right]_{\tau=0}^{\tau=t}=\frac{t}{2}\sin(\omega t).\end{aligned}$$

### 1.3 逆用卷积定理求逆变换

**思想**：$\mathcal{L}[f*g]=F\,G$ 最简单实用的用法是反过来——把 $F(s)G(s)$ 拆成两个已知逆变换的卷积。

**例 1** 求 $\mathcal{L}^{-1}\!\left[\dfrac{1}{(s+1)s^2}\right]$。

由 $\mathcal{L}^{-1}\!\left[\dfrac1{s+1}\right]=e^{-t}$，$\mathcal{L}^{-1}\!\left[\dfrac1{s^2}\right]=t$，得

$$\mathcal{L}^{-1}\!\left[\frac1{(s+1)s^2}\right]=e^{-t}*t=\int_0^t \tau\,e^{-(t-\tau)}\,\mathrm{d}\tau=e^{-t}+t-1,$$

（由交换律也可写为 $t*e^{-t}=\int_0^t e^{-\tau}(t-\tau)\,\mathrm{d}\tau$，结果相同。）

**例 2** 用卷积计算 $\mathcal{L}^{-1}\!\left[\dfrac{s}{(s^2+4)^2}\right]$。

$$\mathcal{L}^{-1}\!\left[\frac{s}{(s^2+4)^2}\right]=\frac12\,\mathcal{L}^{-1}\!\left[\frac{2}{s^2+4}\cdot\frac{s}{s^2+4}\right]=\frac12\,\sin(2t)*\cos(2t)$$

$$=\frac12\int_0^t\sin(2\tau)\cos[2(t-\tau)]\,\mathrm{d}\tau=\frac{t}{2}\sin t\cos t.$$

（其中 $\mathcal{L}^{-1}\!\left[\dfrac2{s^2+4}\right]=\sin 2t$，$\mathcal{L}^{-1}\!\left[\dfrac{s}{s^2+4}\right]=\cos 2t$。）

### 1.4 卷积在解常系数线性 ODE 中的应用

**回顾：用 Laplace 变换解 IVP 的标准步骤** 对

$$y''+ay'+by=r(t),\qquad y(0)=K_0,\quad y'(0)=K_1:$$

- **Step 1**：两边取 Laplace 变换：

$$[s^2Y-sy(0)-y'(0)]+a[sY-y(0)]+bY=R(s)\ \Rightarrow\ (s^2+as+b)Y=(sK_0+K_1+aK_0)+R(s),$$

其中 $Y(s)=\mathcal{L}[y]$，$R(s)=\mathcal{L}[r]$。

- **Step 2**：记 $Q(s)=\dfrac{1}{s^2+as+b}$，则

$$Y(s)=\big[(s+a)K_0+K_1\big]\,Q(s)+Q(s)R(s),\qquad y(t)=\mathcal{L}^{-1}[Y(s)].$$

其中第二项 $Q(s)R(s)$ 对应卷积 $q(t)*r(t)$（$q=\mathcal{L}^{-1}[Q]$）。

**讲义例 3（分段输入 + 卷积）** 解

$$y''+3y'+2y=r(t),\qquad y(0)=y'(0)=0,\qquad r(t)=\begin{cases}1,&1<t<2,\\0,&\text{otherwise}.\end{cases}$$

Step 1：$Q(s)=\dfrac{1}{s^2+3s+2}=\dfrac{1}{(s+1)(s+2)}=\dfrac{1}{s+1}-\dfrac{1}{s+2}$，故 $q(t)=e^{-t}-e^{-2t}$，且

$$y(t)=\mathcal{L}^{-1}[Q(s)R(s)]=q(t)*r(t)=\int_0^t\Big[e^{-(t-\tau)}-e^{-2(t-\tau)}\Big]r(\tau)\,\mathrm{d}\tau.$$

Step 2：按 $t$ 的取值分段（$r$ 只在 $1<\tau<2$ 上等于 1）：

- $0\le t\le1$：$y(t)=\int_0^t[\cdots]\cdot 0\,\mathrm{d}\tau=0$；
- $1<t<2$：$y(t)=\int_1^t\Big[e^{-(t-\tau)}-e^{-2(t-\tau)}\Big]\mathrm{d}\tau=\dfrac12-e^{-(t-1)}+\dfrac12e^{-2(t-1)}$；
- $t\ge2$：$y(t)=\int_1^2\Big[e^{-(t-\tau)}-e^{-2(t-\tau)}\Big]\mathrm{d}\tau=e^{-(t-2)}-\dfrac12e^{-2(t-2)}-e^{-(t-1)}+\dfrac12e^{-2(t-1)}$。

即

$$y(t)=\begin{cases}0,&0\le t\le1,\\[2pt]\dfrac12-e^{-(t-1)}+\dfrac12e^{-2(t-1)},&1<t<2,\\[6pt]e^{-(t-2)}-\dfrac12e^{-2(t-2)}-e^{-(t-1)}+\dfrac12e^{-2(t-1)},&t\ge2.\end{cases}$$

**讲义例 4（非零初值 + 分段输入）** 解

$$y''(t)+y(t)=r(t),\qquad y(0)=0,\quad y'(0)=1,\qquad r(t)=\begin{cases}10\sin 2t,&0<t<\pi,\\0,&t\ge\pi.\end{cases}$$

Step 1：两边取变换得

$$\mathcal{L}[y]=\frac{\mathcal{L}[r(t)]}{s^2+1}+\frac{1}{s^2+1}.$$

Step 2：取逆变换（注意 $\mathcal{L}^{-1}\!\left[\dfrac1{s^2+1}\right]=\sin t$）：

$$y=r(t)*\sin t+\sin t.$$

Step 3：把 $r(\tau)=10\sin(2\tau)\,[1-u(\tau-\pi)]$ 代入卷积（$u$ 为 Heaviside 单位阶跃函数）：

$$r(t)*\sin t=\int_0^t\sin(t-\tau)\,\big\{10\sin(2\tau)[1-u(\tau-\pi)]\big\}\,\mathrm{d}\tau.$$

- **若 $t<\pi$**（用 $\sin(t-\tau)=\sin t\cos\tau-\cos t\sin\tau$ 与 $\sin2\tau=2\sin\tau\cos\tau$）：

$$\begin{aligned}r(t)*\sin t&=10\int_0^t(\sin t\cos\tau-\cos t\sin\tau)\sin(2\tau)\,\mathrm{d}\tau\\[2pt]&=10\sin t\int_0^t 2\sin\tau\cos^2\tau\,\mathrm{d}\tau-10\cos t\int_0^t 2\sin^2\tau\cos\tau\,\mathrm{d}\tau\\[2pt]&=\frac{20}{3}\sin t-\frac{20}{3}\sin t\cos t=\frac{20}{3}\sin t-\frac{10}{3}\sin 2t.\end{aligned}$$

- **若 $t\ge\pi$**（积分上限换成 $\pi$；$\int_0^\pi 2\sin\tau\cos^2\tau\,\mathrm{d}\tau=\frac43$，$\int_0^\pi 2\sin^2\tau\cos\tau\,\mathrm{d}\tau=0$）：

$$r(t)*\sin t=10\left[\sin t\cdot\frac43-\cos t\cdot 0\right]=\frac{40}{3}\sin t.$$

合并（用阶跃函数统一写出）：

$$r(t)*\sin t=\frac{20}{3}\sin t-\frac{10}{3}\sin 2t+\left[\frac{20}{3}\sin t+\frac{10}{3}\sin 2t\right]u(t-\pi),$$

从而

$$y(t)=\frac{23}{3}\sin t-\frac{10}{3}\sin 2t+\left[\frac{20}{3}\sin t+\frac{10}{3}\sin 2t\right]u(t-\pi),$$

（其中 $\frac{23}{3}=\frac{20}{3}+1$，多出的 $1$ 来自初值项 $\sin t$。）

## 二、变换的微分 (Differentiation of Transforms)

**定理** 设 $f(t)$ 的 Laplace 变换为 $F(s)$，则

$$\boxed{\;\mathcal{L}[t\,f(t)]=-F'(s)\;}$$

**证明**：由定义 $F(s)=\int_0^\infty e^{-st}f(t)\,\mathrm{d}t$，对 $s$ 求导（把导数移入积分号）：

$$F'(s)=\frac{\mathrm{d}}{\mathrm{d}s}\int_0^\infty e^{-st}f(t)\,\mathrm{d}t=\int_0^\infty(-t)e^{-st}f(t)\,\mathrm{d}t=-\mathcal{L}[t\,f(t)].$$

**例题** 求下列函数的 Laplace 变换。

1. $t\sin(\omega t)$：

$$\mathcal{L}[t\sin(\omega t)]=-\frac{\mathrm{d}}{\mathrm{d}s}\mathcal{L}[\sin(\omega t)]=-\frac{\mathrm{d}}{\mathrm{d}s}\!\left[\frac{\omega}{s^2+\omega^2}\right]=\frac{2s\omega}{(s^2+\omega^2)^2}.$$

2. $t\cos(\omega t)$：

$$\mathcal{L}[t\cos(\omega t)]=-\frac{\mathrm{d}}{\mathrm{d}s}\!\left[\frac{s}{s^2+\omega^2}\right]=-\frac{(s^2+\omega^2)-2s^2}{(s^2+\omega^2)^2}=\frac{s^2-\omega^2}{(s^2+\omega^2)^2}.$$

3. $\sin(\omega t)+\omega t\cos(\omega t)$：注意到 $\big(t\sin(\omega t)\big)'=\sin(\omega t)+\omega t\cos(\omega t)$，再用导数公式 $\mathcal{L}[f']=sF(s)-f(0)$：

$$\mathcal{L}[\sin(\omega t)+\omega t\cos(\omega t)]=\mathcal{L}\big[(t\sin\omega t)'\big]=s\,\mathcal{L}[t\sin(\omega t)]-[t\sin(\omega t)]\big|_{t=0}=\frac{2s^2\omega}{(s^2+\omega^2)^2}.$$

## 三、变换的积分 (Integration of Transforms) 与尺度变换

**定理（变换的积分）** 设 $f(t)$ 的 Laplace 变换为 $F(s)$。若 $\lim_{t\to0^+}\dfrac{f(t)}{t}$ 存在，则

$$\boxed{\;\mathcal{L}\!\left[\frac{f(t)}{t}\right]=\int_s^{\infty}F(\tilde{s})\,\mathrm{d}\tilde{s}\;}$$

**证明**（交换积分次序）：

$$\int_s^\infty F(\tilde{s})\,\mathrm{d}\tilde{s}=\int_s^\infty\!\!\int_0^\infty e^{-\tilde{s}t}f(t)\,\mathrm{d}t\,\mathrm{d}\tilde{s}=\int_0^\infty f(t)\left[\int_s^\infty e^{-\tilde{s}t}\,\mathrm{d}\tilde{s}\right]\mathrm{d}t=\int_0^\infty\frac{f(t)}{t}\,e^{-st}\,\mathrm{d}t=\mathcal{L}\!\left[\frac{f(t)}{t}\right].$$

**例题** 求 $F(s)=\ln\!\left(1+\dfrac{\omega^2}{s^2}\right)$ 的逆 Laplace 变换。两种解法：

**解法 1（先微分再逆变换）**：因 $F(s)=\ln(s^2+\omega^2)-\ln(s^2)$，

$$F'(s)=\frac{2s}{s^2+\omega^2}-\frac{2}{s}\ \Rightarrow\ \mathcal{L}^{-1}[F'(s)]=2\cos\omega t-2=-t\,f(t)\ \Rightarrow\ f(t)=\frac{2(1-\cos\omega t)}{t}.$$

**解法 2（积分定理 + 逆变换）**：令 $G(s)=\dfrac{2s}{s^2+\omega^2}-\dfrac{2}{s}$，则 $g(t)=\mathcal{L}^{-1}[G]=2(\cos\omega t-1)$，而

$$\mathcal{L}\!\left[\frac{g(t)}{t}\right]=\int_s^\infty G(\tilde{s})\,\mathrm{d}\tilde{s}=-F(s)\ \Rightarrow\ f(t)=\mathcal{L}^{-1}[F(s)]=-\frac{g(t)}{t}=\frac{2(1-\cos\omega t)}{t}.$$

**定理（尺度变换）** 设 $f$ 分段连续，$\alpha$ 为常数，则

$$\boxed{\;\mathcal{L}[f(\alpha t)](s)=\frac{1}{\alpha}\,\mathcal{L}[f(t)]\!\left(\frac{s}{\alpha}\right)\;}$$

**证明**：令 $\tau=\alpha t$，则 $\mathrm{d}t=\dfrac{\mathrm{d}\tau}{\alpha}$，

$$\mathcal{L}[f(\alpha t)]=\int_0^\infty e^{-st}f(\alpha t)\,\mathrm{d}t=\int_0^\infty e^{-\frac{s}{\alpha}\tau}f(\tau)\,\frac{\mathrm{d}\tau}{\alpha}=\frac1\alpha\,\mathcal{L}[f(t)]\!\left(\frac{s}{\alpha}\right).$$

## 四、幂级数 (Power Series) 与 ODE

**动机**：用幂级数求解**变系数**线性 ODE；同时引出在工程与数学建模中起重要作用的**特殊函数 (special functions)**。

### 4.1 热身例：用幂级数解 $y'-y=0$

设 $y(x)=\sum_{m=0}^{\infty}a_mx^m$，则 $y'(x)=\sum_{m=0}^{\infty}ma_mx^{m-1}=\sum_{m=0}^{\infty}(m+1)a_{m+1}x^m$，代入：

$$0=y'-y=\sum_{m=0}^{\infty}\big[(m+1)a_{m+1}-a_m\big]x^m\ \Rightarrow\ a_{m+1}=\frac{a_m}{m+1}.$$

递推：$a_{m+1}=\dfrac1{m+1}\cdot\dfrac1m\,a_{m-1}=\cdots=\dfrac{a_0}{(m+1)!}$，于是

$$y(x)=a_0\left(1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots\right)=a_0\,e^x.$$

### 4.2 解的解析性定理（幂级数法的理论依据）

**定理** 考虑 ODE

$$y''+p(x)y'+q(x)y=r(x).$$

若 $p(x),q(x),r(x)$ 在点 $x=x_0$ 处**解析 (analytic)**，则该 ODE 的**每个解**都在 $x_0$ 处解析，并且可以表示为关于 $x-x_0$ 的幂级数（具有某个收敛半径 $R>0$）。

### 4.3 幂级数法的一般步骤（标准形式 IVP）

$$y''+p(x)y'+q(x)y=r(x),\qquad y(x_0)=k_0,\quad y'(x_0)=k_1,$$

其中 $p,q,r$ 在 $x_0$ 处解析。

1. **展开**。把 $p,q,r,y$ 都展开为 $x-x_0$ 的幂级数：

$$y(x)=\sum_{m=0}^{\infty}a_m(x-x_0)^m,\quad p(x)=\sum_{m=0}^{\infty}p_m(x-x_0)^m,\quad q(x)=\sum_{m=0}^{\infty}q_m(x-x_0)^m,\quad r(x)=\sum_{m=0}^{\infty}r_m(x-x_0)^m,$$

其中系数由 Taylor 公式给出（$p,q,r$ 已知，故这些系数已知）：

$$p_m=\frac{p^{(m)}(x_0)}{m!},\qquad q_m=\frac{q^{(m)}(x_0)}{m!},\qquad r_m=\frac{r^{(m)}(x_0)}{m!}.$$

2. **求导并平移指标**：

$$y'(x)=\sum_{m=0}^{\infty}ma_m(x-x_0)^{m-1}=\sum_{n=0}^{\infty}(n+1)a_{n+1}(x-x_0)^n,$$

$$y''(x)=\sum_{m=0}^{\infty}m(m-1)a_m(x-x_0)^{m-2}=\sum_{n=0}^{\infty}(n+1)(n+2)a_{n+2}(x-x_0)^n.$$

3. **乘积项用 Cauchy 乘积合并**（取 $n=m+l$）：

$$q(x)y(x)=\left[\sum_{m=0}^{\infty}q_m(x-x_0)^m\right]\left[\sum_{l=0}^{\infty}a_l(x-x_0)^l\right]=\sum_{n=0}^{\infty}c_n(x-x_0)^n,\qquad c_n=\sum_{m=0}^{n}q_m\,a_{n-m},$$

$$p(x)y'(x)=\left[\sum_{m=0}^{\infty}p_m(x-x_0)^m\right]\left[\sum_{l=0}^{\infty}(l+1)a_{l+1}(x-x_0)^l\right]=\sum_{n=0}^{\infty}d_n(x-x_0)^n,\qquad d_n=\sum_{m=0}^{n}(n-m+1)\,p_m\,a_{n-m+1}.$$

4. **比较系数得递推关系 (recurrence relation)**。$(x-x_0)^n$ 的系数方程为

$$(n+1)(n+2)\,a_{n+2}+\sum_{m=0}^{n}(n-m+1)\,p_m\,a_{n-m+1}+\sum_{m=0}^{n}q_m\,a_{n-m}-r_n=0.$$

初值给出 $a_0=y(x_0)=k_0$、$a_1=y'(x_0)=k_1$，于是所有 $a_k$（$k\in\mathbb{Z}_{\ge0}$）由递推关系唯一确定。这就是幂级数解 IVP 的基本思路。

### 4.4 例题：用幂级数法解 $y''-xy=0$（在 $x_0=0$ 处展开）

设 $y=\sum_{k=0}^{\infty}a_kx^k$，则 $y''=\sum_{k=2}^{\infty}k(k-1)a_kx^{k-2}$。代入：

$$0=y''-xy=\sum_{k=2}^{\infty}k(k-1)a_kx^{k-2}-\sum_{k=0}^{\infty}a_kx^{k+1}.$$

指标平移后合并同类项：

$$0=2a_2+\sum_{k=1}^{\infty}\big[(k+2)(k+1)a_{k+2}-a_{k-1}\big]x^k.$$

比较系数：

$$a_2=0,\qquad a_{k+2}=\frac{a_{k-1}}{(k+2)(k+1)}\quad(k\ge1).$$

- 系数"每跳三步"出现：由 $a_2=0$ 得 $a_5=a_8=a_{11}=\cdots=0$，一般地 $a_{3n+2}=0$；
- $a_0,a_1$ 任意，前几项：

$$a_3=\frac{a_0}{3\cdot2},\qquad a_4=\frac{a_1}{4\cdot3},\qquad a_6=\frac{a_3}{6\cdot5}=\frac{a_0}{6\cdot5\cdot3\cdot2},\qquad a_7=\frac{a_4}{7\cdot6}=\frac{a_1}{7\cdot6\cdot4\cdot3}.$$

- 一般公式：

$$a_{3n}=\frac{a_0}{2\cdot3\cdot5\cdot6\cdots(3n-1)(3n)},\qquad a_{3n+1}=\frac{a_1}{3\cdot4\cdot6\cdot7\cdots(3n)(3n+1)}.$$

故通解为 $y(x)=a_0y_1(x)+a_1y_2(x)$，其中两个线性无关的特解为

$$y_1(x)=1+\frac{x^3}{6}+\frac{x^6}{180}+\cdots+\frac{x^{3n}}{2\cdot3\cdot5\cdot6\cdots(3n-1)(3n)}+\cdots,$$

$$y_2(x)=x+\frac{x^4}{12}+\frac{x^7}{504}+\cdots+\frac{x^{3n+1}}{3\cdot4\cdot6\cdot7\cdots(3n)(3n+1)}+\cdots.$$

（$y''-xy=0$ 即 **Airy 方程**，其解属于工程中典型的特殊函数。）

## 五、典型例题（Tutorial 9）

### 例 1【题型：卷积求逆变换 + 阶跃函数】

**题目** 已知 $\mathcal{L}[f]=\dfrac{e^{-as}}{s(s-2)}$，求 $f(t)$。

**思路** 拆成两个已知逆变换之积，再用卷积定理：

$$\mathcal{L}^{-1}\!\left[\frac{e^{-as}}{s}\right]=u(t-a),\qquad \mathcal{L}^{-1}\!\left[\frac1{s-2}\right]=e^{2t},$$

$$f(t)=u(t-a)*e^{2t}=\int_0^t u(\tau-a)\,e^{2(t-\tau)}\,\mathrm{d}\tau.$$

按 $u(\tau-a)$ 分段：$t>a$ 时 $f(t)=e^{2t}\!\int_a^t e^{-2\tau}\,\mathrm{d}\tau=\dfrac{e^{2t}}{2}\big(e^{-2a}-e^{-2t}\big)=\dfrac{e^{2(t-a)}-1}{2}$；$t<a$ 时 $f(t)=0$。

**答案**

$$f(t)=\begin{cases}\dfrac{e^{2(t-a)}-1}{2},&t>a,\\[8pt]0,&t<a.\end{cases}$$

### 例 2【题型：卷积型积分方程】

**题目** 用 Laplace 变换解方程

$$y(t)-\int_0^t y(\tau)\sin 2(t-\tau)\,\mathrm{d}\tau=\sin 2t.$$

**思路** 积分项恰为卷积 $y(t)*\sin 2t$。两边取变换，由 $\mathcal{L}[\sin 2t]=\dfrac2{s^2+4}$：

$$Y-Y\cdot\frac2{s^2+4}=\frac2{s^2+4}\ \Rightarrow\ \frac{s^2+2}{s^2+4}\,Y=\frac2{s^2+4}\ \Rightarrow\ (s^2+2)Y=2\ \Rightarrow\ Y=\frac2{s^2+2}.$$

**答案** $y(t)=\mathcal{L}^{-1}\!\left[\dfrac2{s^2+2}\right]=\sqrt2\,\sin(\sqrt2\,t)$。

### 例 3【题型：卷积解二阶 IVP（分段输入）】

**题目** 解 $y''+3y'+2y=r(t)$，$y(0)=y'(0)=0$，其中 $r(t)=\begin{cases}1,&0<t<1,\\0,&t>1.\end{cases}$

**思路** 取变换得

$$(s^2+3s+2)Y=\mathcal{L}[r]\ \Rightarrow\ Y=\frac{\mathcal{L}[r]}{(s+1)(s+2)}=\frac{\mathcal{L}[r]}{s+1}-\frac{\mathcal{L}[r]}{s+2}.$$

由卷积定理（$\mathcal{L}[r]\cdot\mathcal{L}[e^{-at}]$ 对应 $r(t)*e^{-at}$）：

$$y=r(t)*e^{-t}-r(t)*e^{-2t},\qquad r(t)*e^{-at}=\int_0^t e^{-a(t-\tau)}\big[u(\tau)-u(\tau-1)\big]\mathrm{d}\tau.$$

分段计算：$t<1$ 时 $r*e^{-at}=\int_0^t e^{-a(t-\tau)}\,\mathrm{d}\tau=\dfrac{1-e^{-at}}{a}$；$t>1$ 时 $r*e^{-at}=\int_0^1 e^{-a(t-\tau)}\,\mathrm{d}\tau=\dfrac{e^{-at}(e^{a}-1)}{a}$。

**答案**

$$y(t)=\begin{cases}\dfrac12-e^{-t}+\dfrac12e^{-2t},&t<1,\\[8pt]e^{-(t-1)}-e^{-t}-\dfrac12e^{-2(t-1)}+\dfrac12e^{-2t},&t>1,\end{cases}$$

等价地写成

$$y(t)=\left[\frac12-e^{-t}+\frac12e^{-2t}\right]+\left[-\frac12+e^{-(t-1)}-\frac12e^{-2(t-1)}\right]u(t-1).$$

（与 Tutorial 8 中用部分分式法得到的结果一致。）

### 例 4【题型：卷积解二阶 IVP（截断三角函数输入）】

**题目** 解 $y''+y=r(t)$，$y(0)=y'(0)=0$，其中 $r(t)=\begin{cases}\cos t,&0\le t\le\pi,\\0,&t\notin[0,\pi].\end{cases}$

**思路** 取变换得 $(s^2+1)Y=\mathcal{L}[r]$。因 $\mathcal{L}^{-1}\!\left[\dfrac1{s^2+1}\right]=\sin t$：

$$y(t)=\mathcal{L}^{-1}\!\left[\mathcal{L}[r]\cdot\frac1{s^2+1}\right]=r(t)*\sin t=\int_0^t\sin(t-\tau)\,r(\tau)\,\mathrm{d}\tau.$$

- $t<\pi$：

$$\int_0^t\sin(t-\tau)\cos\tau\,\mathrm{d}\tau=\sin t\int_0^t\cos^2\tau\,\mathrm{d}\tau-\cos t\int_0^t\sin\tau\cos\tau\,\mathrm{d}\tau=\sin t\left(\frac t2+\frac{\sin2t}{4}\right)-\cos t\cdot\frac{\sin^2t}{2}=\frac{t\sin t}{2};$$

- $t>\pi$：

$$\int_0^\pi\sin(t-\tau)\cos\tau\,\mathrm{d}\tau=\sin t\cdot\frac\pi2-0=\frac\pi2\sin t.$$

**答案**

$$y(t)=\begin{cases}\dfrac t2\sin t,&t<\pi,\\[8pt]\dfrac\pi2\sin t,&t>\pi.\end{cases}$$

### 例 5【题型：变换的微分 + s-位移】

**题目** 求 $\mathcal{L}[f]$，其中 $f(t)=t\,e^{-kt}\sin t$。

**思路** 先由 s-位移（第一位移）定理：$\mathcal{L}[e^{-kt}\sin t]=\dfrac1{(s+k)^2+1}$；再由 $\mathcal{L}[t\,f(t)]=-F'(s)$：

$$\mathcal{L}[t\,e^{-kt}\sin t]=-\frac{\mathrm{d}}{\mathrm{d}s}\!\left[\frac1{(s+k)^2+1}\right]=\frac{2(s+k)}{\big[(s+k)^2+1\big]^2}.$$

**答案** $\mathcal{L}[f]=\dfrac{2(s+k)}{\big[(s+k)^2+1\big]^2}$。

### 例 6【题型：变换的积分求逆变换】

**题目** 已知 $\mathcal{L}[f]=\dfrac{2s+6}{(s^2+6s+10)^2}$，求 $f(t)$。

**思路** 注意 $s^2+6s+10=(s+3)^2+1$。用"变换的积分"定理倒推：

$$\int_s^\infty F(\tilde{s})\,\mathrm{d}\tilde{s}=\int_s^\infty\frac{2(\tilde{s}+3)}{\big[(\tilde{s}+3)^2+1\big]^2}\,\mathrm{d}\tilde{s}=\int_s^\infty\frac{\mathrm{d}\big[(\tilde{s}+3)^2\big]}{\big[(\tilde{s}+3)^2+1\big]^2}=-\frac1{(\tilde{s}+3)^2+1}\bigg|_s^\infty=\frac1{(s+3)^2+1}.$$

而 $\mathcal{L}^{-1}\!\left[\dfrac1{(s+3)^2+1}\right]=e^{-3t}\sin t$，且 $\int_s^\infty F(\tilde{s})\,\mathrm{d}\tilde{s}=\mathcal{L}\!\left[\dfrac{f(t)}t\right]$，故 $\dfrac{f(t)}t=e^{-3t}\sin t$。

**答案** $f(t)=t\,e^{-3t}\sin t$。

## 六、期末复习要点

### 6.1 常见考点

1. **卷积定理**：$\mathcal{L}[f*g]=F\cdot G$；求 $\mathcal{L}^{-1}[F\cdot G]$ 时"先分别求逆变换、再卷起来"。
2. **卷积的代数性质**：交换律、分配律、结合律；做题时常用交换律选择更好积的次序。
3. **卷积解非齐次 IVP**：$Y(s)=Q(s)R(s)+$ 初值项 $\Rightarrow y=q*r+$ 对应项；分段输入必须分段算卷积。
4. **变换的微分**：$\mathcal{L}[tf]=-F'$；典型结果 $\mathcal{L}[t\sin\omega t]=\dfrac{2s\omega}{(s^2+\omega^2)^2}$、$\mathcal{L}[t\cos\omega t]=\dfrac{s^2-\omega^2}{(s^2+\omega^2)^2}$。
5. **变换的积分**：$\mathcal{L}\!\left[\dfrac{f(t)}t\right]=\int_s^\infty F(\tilde{s})\,\mathrm{d}\tilde{s}$；适合含 $\ln$ 的逆变换、或 $F$ 恰好是某函数导数（积分后变简单）的情形。
6. **尺度变换**：$\mathcal{L}[f(\alpha t)](s)=\dfrac1\alpha F\!\left(\dfrac{s}{\alpha}\right)$。
7. **幂级数解 ODE**：设解 → 代入 → 指标平移合并 → 比较系数得递推关系 → 用 $a_0,a_1$ 表出 $y=a_0y_1+a_1y_2$。

### 6.2 易错点

- 卷积**不是**普通乘积：$f*f\ne f^2$，$f*1=\int_0^t f(\tau)\,\mathrm{d}\tau\ne f(t)$，且 $\mathcal{L}[f\cdot g]\ne F\cdot G$（时域乘积对应卷积）。
- 卷积的积分上限是 $t$、积分变量是 $\tau$；被积函数形如 $f(\tau)\,g(t-\tau)$，不要写成 $f(t)\,g(\tau)$。
- 分段输入的卷积必须按 $t$ 所在区间取积分区间：如 $1<t<2$ 时从 $1$ 积到 $t$，$t\ge2$ 时从 $1$ 积到 $2$；注意 $u(\tau-a)$ 在 $\tau<a$ 时为 0。
- 变换微分**勿丢负号**：$\mathcal{L}[tf]=-F'(s)$，而不是 $F'(s)$。
- 变换积分**上下限勿写反**：从 $s$ 积到 $\infty$，且定理要求 $\lim_{t\to0^+}\dfrac{f(t)}t$ 存在。
- 幂级数代入时 $y''$ 的求和从 $k=2$ 开始，**指标平移要对齐**（例如把 $x^{k-2}$ 换成 $x^k$ 时 $a_k$ 要同步换成 $a_{k+2}$），否则系数方程出错。
- 递推关系可能"跳步"（如 $a_{3n+2}=0$），应按 $a_{3n},a_{3n+1},a_{3n+2}$ 分类归纳。
- 二次三项式先配平方：$s^2+6s+10=(s+3)^2+1$，再配合 s-位移使用。

### 6.3 解题套路 / 模板

**模板 A：卷积求逆变换** $\mathcal{L}^{-1}[F(s)G(s)]$

1. 分别求 $f=\mathcal{L}^{-1}[F]$、$g=\mathcal{L}^{-1}[G]$；
2. 写出 $f*g=\int_0^t f(\tau)\,g(t-\tau)\,\mathrm{d}\tau$（可用交换律挑好算的次序）；
3. 若含 $u(t-a)$，按 $t<a$、$t>a$ 分段计算。

**模板 B：卷积解常系数非齐次 IVP** $y''+ay'+by=r(t)$

1. 取变换：$(s^2+as+b)Y=\text{初值项}+R(s)$；
2. 记 $Q(s)=\dfrac1{s^2+as+b}$、$q=\mathcal{L}^{-1}[Q]$，则 $y=\mathcal{L}^{-1}[\text{初值项}\cdot Q]+q(t)*r(t)$；
3. 分段输入时对卷积分段积分，最后用 $u(t-a)$ 或分段表达式写出答案。

**模板 C：变换微分 / 积分技巧**

- 遇 $t^n f(t)$：$\mathcal{L}[t^n f(t)]=(-1)^nF^{(n)}(s)$（本周定理的推广）；
- 遇 $\dfrac{f(t)}t$ 或逆变换含 $\ln$：用 $\mathcal{L}\!\left[\dfrac{f(t)}t\right]=\int_s^\infty F\,\mathrm{d}\tilde{s}$；
- 反过来，若 $F(s)=G'(s)$ 且 $G$ 的逆变换已知，则 $f(t)=-t\,g(t)$（$g=\mathcal{L}^{-1}[G]$）；若 $H(s)=\int_s^\infty F\,\mathrm{d}\tilde{s}$ 的逆变换已知，则 $f(t)=t\,\mathcal{L}^{-1}[H]$。

**模板 D：幂级数解 IVP**

1. 设 $y=\sum a_n(x-x_0)^n$；
2. 写出 $y',y''$ 并平移指标，统一为 $(x-x_0)^n$；
3. 代入 ODE，合并同类项；
4. 令各幂次系数为 0，得递推关系（$a_0,a_1$ 由初值给定）；
5. 用 $a_0,a_1$ 表出通解 $y=a_0y_1+a_1y_2$，必要时求收敛半径。

---

**本周小结 (Take home message)**：① 卷积（$\mathcal{L}[f*g]=FG$ 及其在解 ODE 中的应用）；② 变换的微分（$\mathcal{L}[tf]=-F'$）；③ 变换的积分（$\mathcal{L}[f/t]=\int_s^\infty F$）；④ 幂级数与幂级数解 ODE。
