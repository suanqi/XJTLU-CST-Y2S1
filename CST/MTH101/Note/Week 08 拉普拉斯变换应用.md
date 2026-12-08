---
tags: [MTH101, 课程笔记, 期末复习]
week: 08
course: MTH101 Engineering Mathematics I
---

# Week 08 拉普拉斯变换应用

> 教材：Kreyszig《Advanced Engineering Mathematics》第 6 章。本周内容：拉氏变换的存在性与唯一性、Heaviside 阶跃函数与第二平移定理、导数与积分的拉氏变换、用拉氏变换解常微分方程初值问题（IVP）、Dirac $\delta$ 函数及其变换、部分分式分解补充。

---

## 一、讲义部分（Lecture 14: Laplace transform for special functions）

### 1. 存在性与唯一性（Existence and Uniqueness）

**定义（分段连续，Piecewise Continuous）**
- 函数 $f$ 在无限区间 $\mathbb{R}_{\ge 0}=[0,\infty)$ 上**分段连续**：指 $f$ 在任意有限子区间 $[a,b]$ 上都分段连续。
- $f$ 在有限区间 $[a,b]$ 上分段连续，需满足：
  1. $[a,b]$ 可划分为有限多个开子区间 $(a_j,a_{j+1})$，$a=a_0<a_1<\cdots<a_n=b$，且 $f$ 在每个开子区间上连续；
  2. 对 $j=0,1,\dots,n-1$，单侧极限 $\lim_{t\to a_j^+}f(t)$ 与 $\lim_{t\to a_{j+1}^-}f(t)$ 存在且有限；
  3. 在边界点 $a_j$ 处，$f$ 可取任意（有限）值。

**定理（拉氏变换的存在性与唯一性）**
- **存在性（Existence）**：若 $f(t)$ 在 $\mathbb{R}_{\ge 0}$ 上有定义且分段连续，并满足**增长限制条件（growth restriction）**
  $$|f(t)| \le M e^{kt},\qquad M,k\in\mathbb{R},$$
  则 $L[f]$ 存在，且对所有 $s>k$ 都有定义。
- **唯一性（Uniqueness）**：若 $L[f]=L[g]$，则 $f(t)=g(t)$ **几乎处处成立（almost everywhere）**，即对集合 $S:=\{t: f(t)\neq g(t)\}$，有 $\int_S 1\,dt = 0$。

**证明思路（只需理解）**
- 存在性：只需证明 $s>k$ 时 $|L[f]|$ 有界：
  $$|L[f]|=\left|\int_0^\infty e^{-st}f(t)\,dt\right| \le \int_0^\infty |f(t)|e^{-st}\,dt \le \int_0^\infty Me^{kt}e^{-st}\,dt=\frac{M}{s-k}.$$
- 唯一性：先对多项式情形证明，再用 $\epsilon$-论证推广到一般 $f,g$。

---

### 2. Heaviside 阶跃函数（Heaviside / Unit Step Function）

**定义**
$$u(t-\alpha)=\begin{cases} 0, & t<\alpha,\\ 1, & t>\alpha. \end{cases}$$
- 工程意义：模拟"信号"的接通/断开（switch off/on）。$t=\alpha$ 处可留作未定义。
- $u(t-2)$：$t>2$ 时取 $1$，否则取 $0$；$f(t)u(t-2)$：$t>2$ 时等于 $f(t)$，否则为 $0$。

**Heaviside 函数的拉氏变换**（$s>0$）
$$L[u(t-\alpha)]=\int_0^\infty e^{-st}u(t-\alpha)\,dt=\int_\alpha^\infty e^{-st}\,dt=-\frac{e^{-st}}{s}\Big|_{t=\alpha}^{\infty}=\frac{e^{-s\alpha}}{s}.$$

**定理（第二平移定理 Second Shifting Theorem，$t$-Shifting）**
设 $L[f(t)]=F(s)$，则
$$L\big[f(t-\alpha)\,u(t-\alpha)\big]=e^{-\alpha s}F(s),$$
等价地（反变换形式）
$$f(t-\alpha)\,u(t-\alpha)=L^{-1}\big[e^{-\alpha s}F(s)\big].$$

**证明（要点）**：由定义，
$$e^{-\alpha s}F(s)=e^{-\alpha s}\int_0^\infty e^{-s\tau}f(\tau)\,d\tau=\int_0^\infty e^{-s(\tau+\alpha)}f(\tau)\,d\tau \overset{t=\tau+\alpha}{=}\int_\alpha^\infty e^{-st}f(t-\alpha)\,dt=\int_0^\infty e^{-st}f(t-\alpha)u(t-\alpha)\,dt.$$

> 记忆口诀：**"$s$ 域乘 $e^{-\alpha s}$，$t$ 域整体右移 $\alpha$ 并乘上 $u(t-\alpha)$"**。

**讲义例题 1（分段函数求正变换）**：求
$$f(t)=\begin{cases} 2, & 0<t<1,\\ \tfrac{1}{2}t^2, & 1<t<\tfrac{\pi}{2},\\ \cos t, & t>\tfrac{\pi}{2} \end{cases}$$
的拉氏变换。

**解**（关键步骤）：
1. 用 Heaviside 函数表示分段函数：
   $$f(t)=2[1-u(t-1)]+\frac{1}{2}t^2\Big[u(t-1)-u\Big(t-\frac{\pi}{2}\Big)\Big]+\cos t\cdot u\Big(t-\frac{\pi}{2}\Big).$$
2. 逐项变换。**技巧**：把 $t$ 的幂写成 $(t-\alpha)$ 的多项式：
   - $L[2(1-u(t-1))]=2L[1]-2L[u(t-1)]=\dfrac{2}{s}-\dfrac{2}{s}e^{-s}$；
   - $\dfrac{1}{2}t^2=\dfrac{1}{2}(t-1)^2+(t-1)+\dfrac{1}{2}$，故
     $$L\Big[\tfrac{1}{2}t^2u(t-1)\Big]=\Big(\frac{1}{s^3}+\frac{1}{s^2}+\frac{1}{2s}\Big)e^{-s};$$
   - $\dfrac{1}{2}t^2=\dfrac{1}{2}\Big(t-\dfrac{\pi}{2}\Big)^2+\dfrac{\pi}{2}\Big(t-\dfrac{\pi}{2}\Big)+\dfrac{\pi^2}{8}$，故
     $$-L\Big[\tfrac{1}{2}t^2u(t-\tfrac{\pi}{2})\Big]=-\Big(\frac{1}{s^3}+\frac{\pi}{2s^2}+\frac{\pi^2}{8s}\Big)e^{-\pi s/2};$$
   - $\cos t=\cos\big[(t-\tfrac{\pi}{2})+\tfrac{\pi}{2}\big]=-\sin(t-\tfrac{\pi}{2})$，故
     $$L\Big[\cos t\cdot u(t-\tfrac{\pi}{2})\Big]=L\Big[-\sin(t-\tfrac{\pi}{2})\,u(t-\tfrac{\pi}{2})\Big]=-\frac{1}{s^2+1}e^{-\pi s/2}.$$
3. 合并得最终答案：
$$L[f]=\frac{2}{s}-\frac{2}{s}e^{-s}+\Big(\frac{1}{s^3}+\frac{1}{s^2}+\frac{1}{2s}\Big)e^{-s}-\Big(\frac{1}{s^3}+\frac{\pi}{2s^2}+\frac{\pi^2}{8s}\Big)e^{-\pi s/2}-\frac{1}{s^2+1}e^{-\pi s/2}.$$

**讲义例题 2（含 $e^{-\alpha s}$ 的反变换）**：求
$$F(s)=\frac{e^{-s}}{s^2+\pi^2}+\frac{e^{-2s}}{s^2+\pi^2}+\frac{e^{-3s}}{(s+2)^2}$$
的反变换。

**解**：注意到 $L^{-1}\Big[\dfrac{1}{s^2+\pi^2}\Big]=\dfrac{1}{\pi}\sin(\pi t)$，$L^{-1}\Big[\dfrac{1}{(s+2)^2}\Big]=te^{-2t}$。由 $t$-平移定理：
$$f(t)=\frac{1}{\pi}\sin[\pi(t-1)]\,u(t-1)+\frac{1}{\pi}\sin[\pi(t-2)]\,u(t-2)+(t-3)e^{-2(t-3)}\,u(t-3).$$

---

### 3. 导数的拉普拉斯变换（Laplace Transform of Derivatives）

**定理（$n$ 阶导数的变换）**
设 $f(t),f'(t),\dots,f^{(n-1)}(t)$ 在 $(0,\infty)$ 连续，且满足 $\big|f^{(i)}(t)\big|\le M_i e^{k_i t}$（$i=0,1,\dots,n-1$）；若 $f^{(n)}(t)$ 在 $t\ge 0$ 分段连续，则
$$L\big[f^{(n)}\big](s)=s^n L[f]-s^{n-1}f(0)-s^{n-2}f'(0)-\cdots-f^{(n-1)}(0).$$

**常用特例**：
$$L[f']=sL[f]-f(0), \tag{1}$$
$$L[f'']=s^2L[f]-sf(0)-f'(0), \tag{2}$$
$$L[f''']=s^3L[f]-s^2f(0)-sf'(0)-f''(0). \tag{3}$$

**证明思路**：对 (1) 做分部积分：
$$L[f']=\int_0^\infty e^{-st}f'(t)\,dt=\big[e^{-st}f(t)\big]_0^\infty+s\int_0^\infty e^{-st}f(t)\,dt=0-f(0)+sL[f].$$
由 (1) 推出 (2)：$L[f'']=sL[f']-f'(0)=s^2L[f]-sf(0)-f'(0)$；再用数学归纳法得一般公式。

> 这就是拉氏变换能解微分方程的核心：**微分运算在 $s$ 域变成乘法**。

---

### 4. 积分的拉普拉斯变换（Laplace Transform of Integrals）

**定理**
设 $F(s)=L[f(t)]$，$f$ 在 $t\ge 0$ 分段连续且满足增长限制 $|f(t)|\le Me^{kt}$（$M>0,\ k\in\mathbb{R}$）。则对 $s>k>0$ 有
$$L\Big[\int_0^t f(\tau)\,d\tau\Big]=\frac{1}{s}F(s),\qquad \int_0^t f(\tau)\,d\tau=L^{-1}\Big[\frac{1}{s}F(s)\Big].$$

**证明思路**：令 $g(t)=\int_0^t f(\tau)\,d\tau$。由 $f$ 分段连续知 $g$ 连续，且 $g(0)=0$、$g'(t)=f(t)$，并可证 $|g(t)|\le \frac{M}{k}e^{kt}$。于是由 (1)：
$$L[f]=L[g']=sL[g]-g(0)=sL[g],$$
即 $L[g]=F(s)/s$。

> 记忆：**"$t$ 域积分一次，$s$ 域除以 $s$"**；反之 $s$ 域除以 $s$，反变换就是 $0$ 到 $t$ 的积分。

---

### 5. 常微分方程与初值问题（ODEs and Initial Value Problems）

**标准流程**：考虑初值问题
$$y''+ay'+by=r(t),\qquad y(0)=K_0,\ y'(0)=K_1,$$
其中 $a,b,K_0,K_1$ 为常数。

- **Step 1（变换）**：对方程两边取拉氏变换，令 $Y=L[y]$、$R(s)=L[r(t)]$：
  $$[s^2Y-sy(0)-y'(0)]+a[sY-y(0)]+bY=R(s)$$
  $$\Rightarrow (s^2+as+b)Y=(sK_0+K_1+aK_0)+R(s).$$
- **Step 2（求解反变换）**：令传递函数（辅助函数）
  $$Q(s)\equiv\frac{1}{s^2+as+b}=\frac{1}{\left(s+\tfrac{a}{2}\right)^2+\left(b-\tfrac{a^2}{4}\right)},$$
  则
  $$Y(s)=[(s+a)K_0+K_1]\,Q(s)+Q(s)R(s),$$
  $$y(t)=L^{-1}\big[[K_0(s+a)+K_1]\,Q(s)\big]+L^{-1}\big[Q(s)R(s)\big].$$
  第一项只含初值（齐次解），第二项含激励 $r(t)$（特解）。

**一般步骤总结（Comment）**：
1. 对 $t$ 域 ODE 两边取 $L$，把 $y,y',y'',\dots$ 换成 $Y,\ sY-y(0),\ s^2Y-sy(0)-y'(0),\dots$；
2. 方程化为 $s$ 域的**代数方程**，解出 $Y(s)$；
3. 求反变换 $L^{-1}[Y]$ 得 $y(t)$。

**注意（Remark）**：并非每个函数都有拉氏变换，故不是每个方程都能这样解；且若方程**不是线性常系数** ODE，取变换后一般得不到代数方程。

**讲义例题 3（标准 IVP）**：解 $y''(t)+y(t)=\cos(2t),\ y(0)=0,\ y'(0)=1$。

**解**：取变换，注意 $L[\cos(2t)]=\dfrac{s}{s^2+4}$：
$$s^2Y-sy(0)-y'(0)+Y=\frac{s}{s^2+4}\ \Rightarrow\ Y(s)=\frac{s}{(s^2+1)(s^2+4)}+\frac{1}{s^2+1}.$$
部分分式：
$$Y(s)=\frac{1}{3}\cdot\frac{s}{s^2+1}-\frac{1}{3}\cdot\frac{s}{s^2+4}+\frac{1}{s^2+1}.$$
反变换得：
$$y(t)=\frac{1}{3}\cos t-\frac{1}{3}\cos(2t)+\sin t.$$

**讲义例题 4（分段激励）**：解 $y''+y=u(t-1),\ y(0)=0,\ y'(0)=0$。

**解**：取变换：
$$s^2Y+Y=\frac{e^{-s}}{s}\ \Rightarrow\ Y=\frac{e^{-s}}{(s^2+1)s}=e^{-s}\Big(\frac{1}{s}-\frac{s}{s^2+1}\Big).$$
由 $t$-平移定理：
$$y(t)=[1-\cos(t-1)]\,u(t-1).$$
（物理意义：$t<1$ 时无激励，解恒为 $0$；$t>1$ 后开始振动。）

**讲义例题 5（平移初值问题 Shifted Data Problem）**：解
$$y''+y=2t,\qquad y\Big(\frac{\pi}{4}\Big)=\frac{\pi}{2},\qquad y'\Big(\frac{\pi}{4}\Big)=2-\sqrt{2}.$$

**解（关键步骤）**：初值不在 $t=0$，先做变量替换**把初值平移到 0**：
令 $t=\tilde{t}+\dfrac{\pi}{4}$，$\tilde y(\tilde t)=y(t)$，则
$$\tilde y''(\tilde t)+\tilde y(\tilde t)=2\tilde t+\frac{\pi}{2},\qquad \tilde y(0)=\frac{\pi}{2},\qquad \tilde y'(0)=2-\sqrt{2}.$$
取变换（记 $\tilde Y=L[\tilde y]$）：
$$s^2\tilde Y-s\cdot\frac{\pi}{2}-\big(2-\sqrt{2}\big)+\tilde Y=\frac{2}{s^2}+\frac{\pi/2}{s},$$
$$\Rightarrow \tilde Y=\frac{2}{s^2(s^2+1)}+\frac{\pi/2}{s(s^2+1)}+\frac{\pi/2\cdot s}{s^2+1}+\frac{2-\sqrt{2}}{s^2+1}.$$
用积分定理逐项反变换：
$$L^{-1}\Big[\frac{1}{s^2+1}\Big]=\sin t,\qquad L^{-1}\Big[\frac{1}{s(s^2+1)}\Big]=\int_0^t\sin\tau\,d\tau=1-\cos t,$$
$$L^{-1}\Big[\frac{1}{s^2(s^2+1)}\Big]=\int_0^t(1-\cos\tau)\,d\tau=t-\sin t.$$
于是
$$\tilde y=2(\tilde t-\sin\tilde t)+\frac{\pi}{2}(1-\cos\tilde t)+\frac{\pi}{2}\cos\tilde t+(2-\sqrt{2})\sin\tilde t=2\tilde t+\frac{\pi}{2}-\sqrt{2}\,\sin\tilde t.$$
换回原变量 $t=\tilde t+\pi/4$：
$$y(t)=2\Big(t-\frac{\pi}{4}\Big)+\frac{\pi}{2}-\sqrt{2}\sin\Big(t-\frac{\pi}{4}\Big)=2t-\sqrt{2}\sin\Big(t-\frac{\pi}{4}\Big)=2t-\sin t+\cos t.$$

---

### 6. Dirac $\delta$ 函数（Dirac's Delta Function）

**定义**：设 $c\ge 0$，Dirac $\delta$ 函数定义为
$$\delta(x-c)=\begin{cases} \infty, & x=c,\\ 0, & \text{其它}, \end{cases}$$
且具有**筛选性质（sifting property）**：对任意连续函数 $f:\mathbb{R}_{\ge 0}\to\mathbb{R}$，
$$\int_0^\infty f(x)\,\delta(x-c)\,dx=f(c).$$
- 取 $f(x)=1$ 得 $\displaystyle\int_0^\infty \delta(x-c)\,dx=1$（总"质量"为 $1$）。
- **重要备注**：$\delta$ **并不是真正的函数**（在 $x=c$ 处不取有限值），它是一种**分布（distribution）**。

**极限表示**：设 $k\ge 0,\ a\ge 0$，矩形脉冲
$$f_k(t-a)=\begin{cases} \dfrac{1}{k}, & a\le t\le a+k,\\ 0, & \text{其它}, \end{cases}$$
则
$$\delta(t-a)=\lim_{k\to 0}f_k(t-a).$$
即 $\delta$ 可看作"宽度趋于 0、高度趋于 $\infty$、面积恒为 1"的脉冲极限。

**定理**：$\delta(t-a)$ 的拉氏变换为
$$L[\delta(t-a)]=e^{-as}.$$

**证明**：用 $f_k(t-a)=\dfrac{1}{k}\big[u(t-a)-u(t-(a+k))\big]$，
$$L[\delta(t-a)]=L\Big[\lim_{k\to 0}f_k(t-a)\Big]=\lim_{k\to 0}L[f_k(t-a)]=\lim_{k\to 0}\frac{1}{k}\Big(\frac{e^{-as}}{s}-\frac{e^{-(a+k)s}}{s}\Big)=\lim_{k\to 0}\frac{e^{-as}-e^{-(a+k)s}}{ks}=e^{-as}.$$

**讲义例题 6（$\delta$ 激励 IVP）**：解 $y''+3y'+2y=\delta(t-1),\ y(0)=0,\ y'(0)=0$。

**解**：取变换：
$$s^2Y+3sY+2Y=e^{-s}\ \Rightarrow\ Y=\frac{e^{-s}}{(s+1)(s+2)}=\Big(\frac{1}{s+1}-\frac{1}{s+2}\Big)e^{-s}.$$
由 $t$-平移定理：
$$y(t)=e^{-(t-1)}u(t-1)-e^{-2(t-1)}u(t-1).$$
（物理意义：$t=1$ 时刻的瞬时冲量使系统从 $t=1$ 起产生响应，$t<1$ 时响应为零。）

---

### 7. 部分分式补充（More on Partial Fractions）

**一般结论**：设 $g(x),h(x)$ 为多项式，且 $\deg g<\deg h$。由代数基本定理，$h(x)$ 可分解为
$$h(x)=c\,(x-\alpha_1)^{a_1}\cdots(x-\alpha_k)^{a_k}\,\big[(x-\beta_1)^2+\gamma_1^2\big]^{b_1}\cdots\big[(x-\beta_l)^2+\gamma_l^2\big]^{b_l},$$
其中 $\alpha_i$ 为实根（重数 $a_i$），$(x-\beta_i)^2+\gamma_i^2$ 为不可约二次因子（重数 $b_i$）。则
$$\frac{g(x)}{h(x)}=\sum_{i=1}^{k}\sum_{j=1}^{a_i}\frac{A_{ij}}{(x-\alpha_i)^j}+\sum_{i=1}^{l}\sum_{j=1}^{b_i}\frac{B_{ij}x+C_{ij}}{\big[(x-\beta_i)^2+\gamma_i^2\big]^{j}},$$
其中 $A_{ij},B_{ij},C_{ij}\in\mathbb{R}$。

> 规则：**实根对应 $\dfrac{A}{(x-\alpha)^j}$ 项；不可约二次因子对应 $\dfrac{Bx+C}{[(x-\beta)^2+\gamma^2]^j}$ 项；重根要从 $1$ 次写到 $j$ 次幂**。

**讲义中的四个范例**：
| 原式 | 分解结果 |
|---|---|
| $\dfrac{3x+5}{2x^2-5x-3}$ | $\dfrac{2}{x-3}-\dfrac{1}{2x+1}$ |
| $\dfrac{3x+1}{(x-1)^2(x+2)}$ | $\dfrac{5}{9(x-1)}+\dfrac{4}{3(x-1)^2}-\dfrac{5}{9(x+2)}$ |
| $\dfrac{5x}{(x^2+x+1)(x-2)}$ | $\dfrac{5(-2x+1)}{7(x^2+x+1)}+\dfrac{10}{7(x-2)}$ |
| $\dfrac{2x^3+8x}{(x^2+2)^2}$ | $\dfrac{2x}{x^2+2}+\dfrac{4x}{(x^2+2)^2}$ |

**Take home message（本周要点）**：存在性与唯一性；Heaviside 函数与 $t$-平移定理；导数与积分的拉氏变换；用拉氏变换解 IVP；Dirac $\delta$ 函数及其变换。

---

## 二、典型例题（Tutorial 8）

> 常用基本变换表（Kreyszig Table 6.1，解题时反复用到）：
> $L[1]=\dfrac{1}{s}$，$L[t^n]=\dfrac{n!}{s^{n+1}}$，$L[e^{at}]=\dfrac{1}{s-a}$，$L[\cos\omega t]=\dfrac{s}{s^2+\omega^2}$，$L[\sin\omega t]=\dfrac{\omega}{s^2+\omega^2}$，$L[\cosh at]=\dfrac{s}{s^2-a^2}$，$L[\sinh at]=\dfrac{a}{s^2-a^2}$。

### 题型 A：$t$-平移定理求反变换（Q1）

**Q1** 用时间平移定理求 $f(t)=L^{-1}[F]$：

**(1)** $\displaystyle F(s)=\frac{54(1-e^{-2s})}{s^4+18s^2+81}=\frac{54(1-e^{-2s})}{(s^2+9)^2}$。

**思路**：先求 $L^{-1}\Big[\dfrac{54}{(s^2+9)^2}\Big]$，再用 $t$-平移处理 $e^{-2s}$ 项。利用（证明见下方"常用技巧"）：
$$L^{-1}\Big[\frac{1}{(s^2+3^2)^2}\Big]=\frac{1}{2\cdot 3^3}\big[\sin(3t)-3t\cos(3t)\big].$$
**答案**：
$$f(t)=\sin(3t)-3t\cos(3t)-\big[\sin(3t-6)-3(t-2)\cos(3t-6)\big]\,u(t-2).$$

**(2)** $\displaystyle F(s)=\frac{3e^{-s}+e^{-3s}}{s^3+4s}=\frac{3e^{-s}+e^{-3s}}{s(s^2+4)}$。

**思路**：先求 $L^{-1}\Big[\dfrac{1}{s(s^2+2^2)}\Big]=\dfrac{1}{4}[1-\cos(2t)]$（可用部分分式 $\dfrac{1}{s(s^2+4)}=\dfrac{1}{4}\Big(\dfrac{1}{s}-\dfrac{s}{s^2+4}\Big)$ 验 byh证），再做平移。
**答案**：
$$f(t)=\frac{3}{4}\big[1-\cos(2t-2)\big]\,u(t-1)+\frac{1}{4}\big[1-\cos(2t-6)\big]\,u(t-3).$$

**(3)** $\displaystyle F(s)=\frac{e^{-3s}}{s^2+\pi^2}+\frac{e^{-5s}}{(s+2)^2}$。

**思路**：$L^{-1}\Big[\dfrac{1}{s^2+\pi^2}\Big]=\dfrac{1}{\pi}\sin(\pi t)$（$t$-平移），$L^{-1}\Big[\dfrac{1}{(s+2)^2}\Big]=te^{-2t}$（$s$-平移 + $t$-平移）。
**答案**：
$$f(t)=\frac{1}{\pi}\sin[\pi(t-3)]\,u(t-3)+(t-5)e^{-2(t-5)}\,u(t-5).$$

> **常用技巧（变换的微分，Differentiation of Transform）**：若 $L[f(t)]=F(s)$，则
> $$L[-tf(t)]=F'(s),\qquad\text{即}\quad L[tf(t)]=-F'(s).$$
> 证明：$\displaystyle F'(s)=\frac{d}{ds}\int_0^\infty f(t)e^{-st}dt=\int_0^\infty f(t)\frac{d}{ds}e^{-st}dt=\int_0^\infty[-tf(t)]e^{-st}dt.$
> **Q1(1) 中 $L^{-1}\Big[\dfrac{1}{(s^2+3^2)^2}\Big]$ 的推导**：取 $G(s)=\dfrac{1}{s^2+3^2}$，则 $g(t)=\dfrac{1}{3}\sin(3t)$，且 $G'(s)=-\dfrac{2s}{(s^2+3^2)^2}$。于是
> $$L^{-1}[G'(s)]=-\frac{t}{3}\sin(3t),\qquad \frac{1}{(s^2+3^2)^2}=-\frac{1}{2s}G'(s).$$
> 再用**积分定理** $\displaystyle L^{-1}\Big[\frac{1}{s}F(s)\Big]=\int_0^t f(\tau)d\tau$：
> $$L^{-1}\Big[\frac{1}{(s^2+3^2)^2}\Big]=-\frac{1}{2}L^{-1}\Big[\frac{G'(s)}{s}\Big]=\frac{1}{2}\cdot\frac{1}{3}\int_0^t\tau\sin(3\tau)\,d\tau=\frac{1}{2\cdot 3^3}\big[\sin(3t)-3t\cos(3t)\big].$$

### 题型 B：正/反变换综合（Q2）

**(1) 求 $L[\cos^2(2t)]$（考点：导数变换公式 / 半角公式）**

**法一（导数变换）**：令 $f=\cos^2(2t)$，则 $f'=-2\sin(4t)$，$f(0)=1$，$f'(0)=0$。由 $L[f']=sL[f]-f(0)$：
$$L[-2\sin(4t)]=-\frac{8}{s^2+16}=sL[f]-1\ \Rightarrow\ L[f]=\frac{1}{s}\Big(-\frac{8}{s^2+16}+1\Big).$$
**法二（半角公式）**：$\cos^2\alpha=\dfrac{\cos(2\alpha)+1}{2}$，即 $\cos^2(2t)=\dfrac{1+\cos(4t)}{2}$，
$$L[\cos^2(2t)]=\frac{1}{2}\Big(\frac{s}{s^2+16}+\frac{1}{s}\Big).$$
**答案**（两种方法一致）：
$$L[\cos^2(2t)]=\frac{s^2+8}{s(s^2+16)}.$$

**(2) 求 $L[t\cosh(kt)]$（考点：导数变换 / $L[tf(t)]=-F'(s)$）**

**法一（二阶导数变换）**：$f=t\cosh(kt)$，$f'=\cosh(kt)+kt\sinh(kt)$，$f''=2k\sinh(kt)+k^2t\cosh(kt)$，$f(0)=0$，$f'(0)=1$。由 $L[f'']=s^2L[f]-sf(0)-f'(0)$：
$$s^2L[f]-1=\frac{2k^2}{s^2-k^2}+k^2L[f]\ \Rightarrow\ (s^2-k^2)L[f]=\frac{2k^2}{s^2-k^2}+1=\frac{s^2+k^2}{s^2-k^2}.$$
**法二（变换的微分）**：$F(s)=L[\cosh(kt)]=\dfrac{s}{s^2-k^2}$，$F'(s)=-\dfrac{s^2+k^2}{(s^2-k^2)^2}$，故 $L[t\cosh(kt)]=-F'(s)$。
**答案**：
$$L[t\cosh(kt)]=\frac{s^2+k^2}{(s^2-k^2)^2}.$$

**(3) 求 $L^{-1}\Big[\dfrac{3s+4}{s^4+k^2s^2}\Big]$（考点：积分定理 / 部分分式）**

**法一（积分定理，用两次）**：先求 $L^{-1}\Big[\dfrac{3s+4}{s^2+k^2}\Big]=3\cos(kt)+\dfrac{4}{k}\sin(kt)$；则
$$L^{-1}\Big[\frac{3s+4}{s(s^2+k^2)}\Big]=\int_0^t\Big(3\cos(k\tau)+\frac{4}{k}\sin(k\tau)\Big)d\tau=\frac{3}{k}\sin(kt)-\frac{4}{k^2}\big[\cos(kt)-1\big],$$
再积分一次：
$$L^{-1}\Big[\frac{3s+4}{s^2(s^2+k^2)}\Big]=\int_0^t\Big(\frac{3}{k}\sin(k\tau)-\frac{4}{k^2}[\cos(k\tau)-1]\Big)d\tau=-\frac{3}{k^2}[\cos(kt)-1]-\frac{4}{k^3}\sin(kt)+\frac{4t}{k^2}.$$
**法二（部分分式）**：设 $\dfrac{3s+4}{s^2(s^2+k^2)}=\dfrac{As+B}{s^2}+\dfrac{Cs+D}{s^2+k^2}$，比较系数得 $A=\dfrac{3}{k^2},\ B=\dfrac{4}{k^2},\ C=-\dfrac{3}{k^2},\ D=-\dfrac{4}{k^2}$，逐项反变换。
**答案**：
$$L^{-1}\Big[\frac{3s+4}{s^4+k^2s^2}\Big]=\frac{4t}{k^2}+\frac{3}{k^2}-\frac{3}{k^2}\cos(kt)-\frac{4}{k^3}\sin(kt).$$

**(4) 求 $L^{-1}\Big[\dfrac{2(e^{-s}-e^{-3s})}{s^2-4}\Big]$（考点：$t$-平移 + 双曲函数）**

**思路**：$L^{-1}\Big[\dfrac{2}{s^2-4}\Big]=\sinh(2t)$，再对两个指数项分别平移。
**答案**：
$$f(t)=\sinh[2(t-1)]\,u(t-1)-\sinh[2(t-3)]\,u(t-3).$$

### 题型 C：RLC 电路（Q3，工程应用）

**Q3** 用拉氏变换求 RLC 电路的电流 $i(t)$。数据：$R=4\,\Omega$，$L=1\,\mathrm{H}$，$C=0.05\,\mathrm{F}$，初始电流与电荷为零，电压
$$v(t)=\begin{cases} 34e^{-t}\ \mathrm{V}, & 0<t<4,\\ 0, & t>4. \end{cases}$$

**思路**：由基尔霍夫定律（提示式）
$$L\frac{di}{dt}+Ri+\frac{1}{C}\int_0^t i(\tau)\,d\tau=v(t),$$
代入数据（$1/C=20$）：
$$i'+4i+20\int_0^t i(\tau)\,d\tau=34e^{-t}\,[1-u(t-4)],\qquad i(0)=0.$$
取变换（记 $I=L[i]$）：
$$sI+4I+\frac{20}{s}I=34\Big(\frac{1}{s+1}-\frac{e^{-4s-4}}{s+1}\Big)\ \Rightarrow\ I=\frac{34s}{(s+1)(s^2+4s+20)}\big(1-e^{-4s-4}\big).$$
部分分式：$\dfrac{34s}{(s+1)(s^2+4s+20)}=-\dfrac{2}{s+1}+\dfrac{2s+40}{s^2+4s+20}$，其中
$$\frac{2s+40}{s^2+4s+20}=\frac{2(s+2)}{(s+2)^2+16}+9\cdot\frac{4}{(s+2)^2+16}\ \longleftrightarrow\ 2e^{-2t}\cos(4t)+9e^{-2t}\sin(4t).$$
**答案**：
$$i(t)=-2e^{-t}+e^{-2t}\big(2\cos(4t)+9\sin(4t)\big)+u(t-4)\Big[2e^{-t}-e^{-2(t-2)}\big(2\cos[4(t-4)]+9\sin[4(t-4)]\big)\Big].$$

### 题型 D：拉氏变换解 IVP（Q4–Q7）

**Q4** 解 $y''+0.04y=0.02t^2,\ y(0)=-25,\ y'(0)=0$。

**解**：取变换（$L[t^2]=2/s^3$）：
$$s^2Y-sy(0)-y'(0)+0.04Y=0.02\cdot\frac{2}{s^3}\ \Rightarrow\ (s^2+0.04)Y+25s=\frac{0.04}{s^3},$$
$$Y=\frac{0.04-25s^4}{s^3(s^2+0.04)}=\frac{(1-25s^2)(s^2+0.04)}{s^3(s^2+0.04)}=\frac{1}{s^3}-\frac{25}{s}.$$
**答案**：$\displaystyle y(t)=\frac{t^2}{2}-25.$（可直接代入验证。）

**Q5** 解 $y''+3y'+2y=r(t),\ y(0)=y'(0)=0$，其中 $r(t)=\begin{cases}1,&0<t<1,\\0,&t>1.\end{cases}$

**解**：$r(t)=u(t)-u(t-1)$，$L[r]=\dfrac{1}{s}-\dfrac{e^{-s}}{s}$。取变换：
$$(s^2+3s+2)Y=\frac{1}{s}-\frac{e^{-s}}{s}\ \Rightarrow\ Y=\frac{1}{s(s+1)(s+2)}-\frac{e^{-s}}{s(s+1)(s+2)}.$$
部分分式：$\dfrac{1}{s(s+1)(s+2)}=\dfrac{1}{2s}+\dfrac{1}{2(s+2)}-\dfrac{1}{s+1}$。
**答案**：
$$y(t)=\Big[\frac{1}{2}+\frac{1}{2}e^{-2t}-e^{-t}\Big]-\Big[\frac{1}{2}+\frac{1}{2}e^{-2(t-1)}-e^{-(t-1)}\Big]\,u(t-1).$$

**Q6** 解 $y''+4y'+5y=\delta(t-1),\ y(0)=0,\ y'(0)=3$。

**解**：取变换（$L[\delta(t-1)]=e^{-s}$）：
$$[s^2Y-sy(0)-y'(0)]+4[sY-y(0)]+5Y=e^{-s}\ \Rightarrow\ Y=\frac{3+e^{-s}}{s^2+4s+5}=\frac{3}{(s+2)^2+1}+\frac{e^{-s}}{(s+2)^2+1}.$$
用 $s$-平移（$L^{-1}\Big[\dfrac{1}{(s+2)^2+1}\Big]=e^{-2t}\sin t$）与 $t$-平移：
**答案**：
$$y(t)=3e^{-2t}\sin t+u(t-1)\,e^{-2(t-1)}\sin(t-1).$$

**Q7** 解 $y''+3y'+2y=10[\sin t+\delta(t-1)],\ y(0)=1,\ y'(0)=-1$。

**解**：取变换：
$$[s^2Y-sy(0)-y'(0)]+3[sY-y(0)]+2Y=\frac{10}{s^2+1}+10e^{-s},$$
$$(s^2+3s+2)Y=s+2+\frac{10}{s^2+1}+10e^{-s}\ \Rightarrow\ Y=\frac{1}{s+1}+\frac{10}{(s+1)(s+2)(s^2+1)}+\frac{10e^{-s}}{(s+1)(s+2)}.$$
对第二项部分分式：设 $\dfrac{10}{(s+1)(s+2)(s^2+1)}=\dfrac{A}{s+1}+\dfrac{B}{s+2}+\dfrac{Cs+D}{s^2+1}$，比较系数得 $A=5,\ B=-2,\ C=-3,\ D=1$；第三项 $\dfrac{10}{(s+1)(s+2)}=10\Big(\dfrac{1}{s+1}-\dfrac{1}{s+2}\Big)$。
**答案**：
$$y(t)=6e^{-t}-2e^{-2t}-3\cos t+\sin t+10\,u(t-1)\big[e^{-(t-1)}-e^{-2(t-1)}\big].$$

---

## 三、期末复习要点

### 常见考点
1. **存在性**：判断某函数（是否分段连续、是否满足增长限制 $|f(t)|\le Me^{kt}$）的拉氏变换在 $s>k$ 上是否存在；唯一性（$L[f]=L[g]\Rightarrow f=g$ a.e.）只考结论。
2. **Heaviside 函数与 $t$-平移定理**：分段函数 $\leftrightarrow$ $u(t-\alpha)$ 表示；$L[f(t-\alpha)u(t-\alpha)]=e^{-\alpha s}F(s)$ 及其反变换。
3. **导数/积分变换公式**：$L[f']=sF-f(0)$、$L[f'']=s^2F-sf(0)-f'(0)$、$L\Big[\int_0^t f\Big]=\dfrac{F}{s}$——解 ODE 的三大支柱。
4. **用拉氏变换解二阶线性常系数 IVP**：标准五步（取变换 → 代入初值 → 解出 $Y$ → 部分分式 → 反变换）。
5. **Dirac $\delta$ 函数**：筛选性质、$L[\delta(t-a)]=e^{-as}$、$\delta$ 激励的 IVP。
6. **平移初值问题**：先换元 $t=\tilde t+t_0$ 把初值移到 $0$，解完再换回。
7. **部分分式**：实根、重根、不可约二次因子三种情况都要会。
8. **变换的微分**：$L[tf(t)]=-F'(s)$（常与积分定理联用求 $L^{-1}\Big[\dfrac{1}{(s^2+a^2)^2}\Big]$ 类问题）。

### 易错点
- **$t$-平移前必须把函数写成 $(t-\alpha)$ 的形式**：如 $L[t^2u(t-1)]$ 要把 $t^2=(t-1)^2+2(t-1)+1$ 展开；$L[\cos t\cdot u(t-\pi/2)]$ 要写成 $-\sin(t-\pi/2)$，不能直接套 $\dfrac{s}{s^2+1}$。
- **两个平移定理不要混淆**：$t$-平移 $L[f(t-\alpha)u(t-\alpha)]=e^{-\alpha s}F(s)$（$s$ 域乘指数）；$s$-平移 $L[e^{at}f(t)]=F(s-a)$（$s$ 域整体平移）。$(s+2)^2$ 这种 $s$-平移与 $e^{-5s}$ 的 $t$-平移常同时出现（如 Q1(3)）。
- **反变换结果要带 $u(t-\alpha)$ 因子**：凡含 $e^{-\alpha s}$ 的项，反变换后是 $f(t-\alpha)u(t-\alpha)$，忘记 $u$ 因子会丢掉"$t<\alpha$ 时响应为零"的信息。
- **导数公式的初值项**：$L[y'']=s^2Y-sy(0)-y'(0)$，符号和次序（$s$ 乘 $y(0)$，$1$ 乘 $y'(0)$）容易写错。
- **部分分式漏项**：重根 $(x-\alpha)^2$ 要写 $\dfrac{A}{x-\alpha}+\dfrac{B}{(x-\alpha)^2}$ 两项；二次因子分子要写成 $Bx+C$（不能只写常数）。
- **积分定理条件**：$s>k>0$；且 $\dfrac{F(s)}{s}$ 的反变换是从 $0$ 到 $t$ 的定积分，积分下限是 $0$。
- **$\delta$ 不是普通函数**：它是分布，只在积分号下有意义；$L[\delta(t-a)]=e^{-as}$（不是 $\dfrac{1}{s}$）。
- **平移初值问题忘记换回变量**：解出 $\tilde y(\tilde t)$ 后必须代回 $\tilde t=t-t_0$。

### 解题套路 / 模板
**① 分段函数求 $L[f]$**：写 $f=$（各段函数）$\times$（$u$ 的组合，如 $u(t-a)-u(t-b)$ 表示区间 $(a,b)$）→ 每段写成 $(t-a)$ 的多项式 → 用 $t$-平移定理逐项变换。
**② 含 $e^{-\alpha s}$ 的反变换**：先忽略 $e^{-\alpha s}$ 求 $L^{-1}[F(s)]=f(t)$ → 答案直接写 $f(t-\alpha)\,u(t-\alpha)$。
**③ 解线性常系数 IVP**：$L$ 两边 → 代入 $L[y'']=s^2Y-sy(0)-y'(0)$、$L[y']=sY-y(0)$ → 解代数方程得 $Y(s)$ → 部分分式分解 → 逐项反变换（注意 $u$ 因子）→（可选）代回验证。
**④ RLC 电路**：列方程 $Li'+Ri+\dfrac{1}{C}\displaystyle\int_0^t i(\tau)d\tau=v(t)$ → 取 $L$ 得 $I(s)$ 的代数方程 → 部分分式 → 反变换得 $i(t)$；分段电压用 $u$ 函数表示。
**⑤ $\delta(t-a)$ 激励**：$L[\delta(t-a)]=e^{-as}$ → 解出 $Y(s)=e^{-as}G(s)$ → $y(t)=g(t-a)u(t-a)$。
**⑥ 平移初值**：令 $t=\tilde t+t_0$ 使 $y(t_0),y'(t_0)$ 变成 $\tilde y(0),\tilde y'(0)$ → 按 ③ 解 → 换回 $t$。
