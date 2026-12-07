---
tags: [MTH101, 课程笔记, 期末复习]
week: 07
course: MTH101 Engineering Mathematics I
---

# Week 07 拉普拉斯变换

本周内容分两部分：**常微分方程（ODE）入门**（补充阅读/复习材料：方程分类、一阶与二阶解法、弹簧-质量模型）与 **Laplace 变换及其逆变换**（Lecture 13），Tutorial 7 为 Laplace 变换与逆变换的专项练习。参考教材：Kreyszig《Advanced Engineering Mathematics》§1.3–1.5、§2.1、§2.2、§2.7、§6.1（Table 6.1）。

## 一、讲义部分

### 1. 常微分方程（ODE）入门（复习材料）

#### 1.1 基本概念与分类

- **微分方程（differential equation）**：含有导数的方程。描述物理过程的微分方程称为该过程的**数学模型（mathematical model）**。大多数涉及**变化率（rate of change）**的自然现象（流体运动、电路中的电流、固体中的热传导等）都可以用微分方程表达。
- **ODE 与 PDE**：
  - 只含常导数（ordinary derivatives）的方程称为**常微分方程（ordinary differential equation, ODE）**；
  - 含偏导数（partial derivatives）的方程称为**偏微分方程（partial differential equation, PDE）**。
  - 例：RLC 电路（$L,R,C,E$ 为标量函数，$Q(t)$ 为电荷）
    $$L(t)\frac{d^2Q(t)}{dt^2}+R(t)\frac{dQ(t)}{dt}+C(t)Q(t)=E(t)$$
    是 ODE；波动方程
    $$a^2\frac{\partial^2 u(x,t)}{\partial x^2}=\frac{\partial^2 u(x,t)}{\partial t^2}$$
    是 PDE。
- **阶数（order）**：方程中最高阶导数的阶数。$n$ 阶 ODE 的一般形式为
  $$F(t,y,y',\dots,y^{(n)})=0.$$
  例：$y'''+2y''+yy'=t^4$ 是三阶 ODE。
- **线性与非线性**：若 $F$ 关于 $y,y',\dots,y^{(n)}$ 是线性函数，则方程是**线性的（linear）**；否则是**非线性的（nonlinear）**。$n$ 阶线性 ODE 的标准形式为
  $$a_0(t)y^{(n)}+a_1(t)y^{(n-1)}+\cdots+a_n(t)y=g(t),$$
  其中 $a_0,\dots,a_n$ 与 $g$ 为标量函数。例：$y''+y=t$ 是线性 ODE；$y'''+2y''+yy'=t^4$（含 $yy'$）是非线性 ODE。
- **解（solution）**：函数 $\varphi$ 在区间 $(a,b)$ 上是 ODE $y^{(n)}=f(t,y,y',\dots,y^{(n-1)})$ 的解，若 $\varphi',\varphi'',\dots,\varphi^{(n)}$ 存在且对一切 $t\in(a,b)$ 满足
  $$\varphi^{(n)}(t)=f\left(t,\varphi(t),\varphi'(t),\dots,\varphi^{(n-1)}(t)\right).$$
  例：$\varphi(t)=e^t$ 是 $y'=y$ 的解（因为 $\varphi'(t)=e^t$）。

#### 1.2 一阶 ODE 的解法一览

| 类型 | 方程形式 | 解法与结果 |
| :--- | :--- | :--- |
| 齐次线性（homogeneous linear） | $y'=p(x)y$ | $y=Ce^{\int p(x)\,dx}$ |
| 非齐次线性（nonhomogeneous linear） | $y'+p(x)y=r(x)$ | $y=e^{-\int p\,dx}\left[\int e^{\int p\,dx}r(x)\,dx+C\right]$（积分因子法） |
| 可分离（separable） | $g(y)y'=f(x)$ | $\int g(y)\,dy=\int f(x)\,dx+C$ |
| 恰当方程（exact） | $M(x,y)dx+N(x,y)dy=0$，且 $\dfrac{\partial M}{\partial y}=\dfrac{\partial N}{\partial x}$ | 存在 $u$ 使 $du=M\,dx+N\,dy$，通解 $u(x,y)=C$ |
| Bernoulli 方程 | $y'+p(x)y=g(x)y^a$ | 令 $u=y^{1-a}$，化为线性 $u'+(1-a)pu=(1-a)g$ |

#### 1.3 二阶 ODE 的降阶法（Reduction of Order）

- **Case I：$F(x,y',y'')=0$（方程不含 $y$）**。令 $z=y'$，方程化为一阶。
  - 例：解 $2xy''=3y'$。令 $z=y'$ 得 $2xz'=3z$，分离变量 $\dfrac{dz}{z}=\dfrac{3}{2}\dfrac{dx}{x}$，积分得 $\ln|z|=\dfrac{3}{2}\ln|x|+C$，故 $z=C_1x^{3/2}$；再积分 $y'=C_1x^{3/2}$ 得
    $$y=\frac{2}{5}C_1x^{5/2}+C_2.$$
- **Case II：$F(y,y',y'')=0$（方程不含 $x$）**。令 $z=y'$，由链式法则
  $$y''=\frac{dz}{dx}=\frac{dz}{dy}\cdot\frac{dy}{dx}=z\frac{dz}{dy},$$
  方程化为关于 $y$ 的一阶方程。
  - 例：解 $yy''=3(y')^2$。令 $z=y'$，得 $yz\dfrac{dz}{dy}=3z^2$，分离变量 $\dfrac{dz}{z}=3\dfrac{dy}{y}$，积分得 $\ln|z|=3\ln|y|+C$，即 $z=C_1y^3$；再解 $\dfrac{dy}{dx}=C_1y^3$：$\dfrac{dy}{y^3}=C_1\,dx$，积分得 $-\dfrac{1}{2}y^{-2}=C_1x+C_2$，即
    $$y^2=\frac{1}{C_1x+C_2}\quad(\text{常数重新记号}).$$
- **Case III：已知一个解 $y_1$（降阶公式）**。对二阶线性齐次方程 $y''+p(t)y'+q(t)y=0$，若已知解 $y_1$，则第二个解为
  $$y_2(t)=y_1(t)\int\frac{e^{-\int p(t)\,dt}}{y_1(t)^2}\,dt.$$
  - 例：求 $(\sin t)y''-2(\cos t)y'-(\sin t)y=0$ 的第二解，已知 $y_1=\cos t$。
    先化为标准形 $y''-2(\cot t)y'-y=0$，即 $p(t)=-2\cot t$，故 $e^{-\int p\,dt}=e^{2\ln|\sin t|}=\sin^2t=1-\cos^2t$。于是
    $$y_2=\cos t\int\frac{1-\cos^2t}{\cos^2t}\,dt=\cos t\int\left(\sec^2t-1\right)dt=\cos t(\tan t-t)=\sin t-t\cos t.$$

#### 1.4 二阶常系数齐次线性 ODE

$$ay''+by'+cy=0 \tag{1}$$
令 $y=e^{rt}$ 代入得**特征方程（characteristic equation）**
$$ar^2+br+c=0.$$
记判别式 $\Delta=b^2-4ac$，通解分三种情形：

| 判别式 | 特征根 | 通解 |
| :--- | :--- | :--- |
| $\Delta>0$ | 相异实根 $r_{\pm}=\dfrac{-b\pm\sqrt{\Delta}}{2a}$ | $y=c_+e^{r_+t}+c_-e^{r_-t}$ |
| $\Delta<0$ | 共轭复根 $\alpha\pm i\beta$ | $y=c_+e^{\alpha t}\sin\beta t+c_-e^{\alpha t}\cos\beta t$（讲义写法；等价于 $y=e^{\alpha t}(A\cos\beta t+B\sin\beta t)$） |
| $\Delta=0$ | 重根 $r=-b/(2a)$ | $y=(c_1+c_2t)e^{rt}$ |

其中 $\alpha=-\dfrac{b}{2a}$，$\beta=\dfrac{1}{2a}\sqrt{|b^2-4ac|}$（即 $\beta=\dfrac{\sqrt{4ac-b^2}}{2a}$）。

#### 1.5 应用：弹簧-质量系统（Mass-Spring System）

质量 $m$ 的物体挂在弹簧上，其位移 $y$ 满足
$$my''+cy'+ky=0,$$
其中 $m>0$，$c,k$ 为正常数：$my''$ 为惯性力（force of inertia），$cy'$ 为阻尼力（damping force），$ky$ 为弹簧力（spring force）。特征方程为 $mr^2+cr+k=0$，按 $c^2-4mk$ 的符号分类：

| 条件 | 类型 | 解 |
| :--- | :--- | :--- |
| $c=0$ | 无阻尼简谐运动（undamped simple harmonic motion） | $y=c_1\cos\beta t+c_2\sin\beta t$ |
| $c^2-4mk>0$ | 过阻尼（overdamping） | $y=c_1e^{r_1t}+c_2e^{r_2t}$ |
| $c^2-4mk=0$ | 临界阻尼（critical damping） | $y=(c_1+c_2t)e^{-rt}$ |
| $c^2-4mk<0$ | 欠阻尼（underdamping） | $y=e^{-\alpha t}(c_1\cos\beta t+c_2\sin\beta t)$ |

### 2. Laplace 变换及其逆变换（Lecture 13）

**背景**：复习二阶线性 ODE 与初值问题（IVP）
$$y''+ay'+by=r(t),\quad y(t_0)=K_0,\ y'(t_0)=K_1$$
（对应教材 §1.5、§2.1、§2.2、§2.7，自学内容）。本讲介绍解 ODE 的另一种方法——**Laplace 变换法**。

**用 Laplace 变换解 IVP 的三步策略**：
1. 对 IVP 作 Laplace 变换，把它化为**辅助方程（subsidiary equation）**（代数方程）；
2. 用代数方法解出辅助方程的解；
3. 用 $\mathcal{L}^{-1}$ 把代数解变回原 IVP 的解。

#### 2.1 定义与基本性质

对 $t\ge0$ 上有定义的函数 $f(t)$，其 **Laplace 变换**定义为
$$F(s)=\mathcal{L}[f](s)=\int_0^{\infty}e^{-st}f(t)\,dt.$$
若 $F(s)$ 存在，则称 $f(t)$ 为 $F(s)$ 的**逆 Laplace 变换（inverse Laplace transform）**：
$$f(t)=\mathcal{L}^{-1}[F](t),\quad\text{或简写 } f=\mathcal{L}^{-1}[F].$$

**基本公式的推导**：
- $\mathcal{L}[1]=\dfrac{1}{s}$（$s>0$；$s\le0$ 时不存在）：
  $$\mathcal{L}[1]=\int_0^\infty e^{-st}dt=\left[-\frac{1}{s}e^{-st}\right]_0^\infty=\frac{1}{s}.$$
- $\mathcal{L}[e^{\alpha t}]=\dfrac{1}{s-\alpha}$（$s>\alpha$；$s-\alpha\le0$ 时不存在）：
  $$\mathcal{L}[e^{\alpha t}]=\int_0^\infty e^{-st}e^{\alpha t}dt=\left.\frac{1}{\alpha-s}e^{-(s-\alpha)t}\right|_0^\infty=\frac{1}{s-\alpha}.$$
- **线性性（linearity）**：$\mathcal{L}[af+bg]=a\mathcal{L}[f]+b\mathcal{L}[g]$；且有 $f=\mathcal{L}^{-1}[\mathcal{L}[f]]$，$F=\mathcal{L}[\mathcal{L}^{-1}[F]]$。
- $\mathcal{L}[\cosh\alpha t]=\dfrac{s}{s^2-\alpha^2}$（$s>|\alpha|$；$s\le|\alpha|$ 时不存在）：由 $\cosh\alpha t=\dfrac{e^{\alpha t}+e^{-\alpha t}}{2}$ 与线性性，
  $$\mathcal{L}[\cosh\alpha t]=\frac{1}{2}\left(\frac{1}{s-\alpha}+\frac{1}{s+\alpha}\right)=\frac{s}{s^2-\alpha^2}.$$
- $\mathcal{L}[\cos\omega t]=\dfrac{s}{s^2+\omega^2}$，$\mathcal{L}[\sin\omega t]=\dfrac{\omega}{s^2+\omega^2}$：记 $L_c=\mathcal{L}[\cos\omega t]$，$L_s=\mathcal{L}[\sin\omega t]$，对两个积分分别做一次分部积分（$s>0$）得联立方程
  $$L_c=\frac{1}{s}-\frac{\omega}{s}L_s,\qquad L_s=\frac{\omega}{s}L_c,$$
  解出 $L_c=\dfrac{s}{s^2+\omega^2}$，$L_s=\dfrac{\omega}{s^2+\omega^2}$。
- $\mathcal{L}[t^n]=\dfrac{n!}{s^{n+1}}$（$n=0,1,2,\dots$；$s>0$）：分部积分给出递推
  $$\mathcal{L}[t^{n+1}]=\frac{n+1}{s}\mathcal{L}[t^n]=\frac{(n+1)!}{s^{n+1}}\mathcal{L}[1]=\frac{(n+1)!}{s^{n+2}}.$$

#### 2.2 常用 Laplace 变换表

| $f(t)$                         | $F(s)=\mathcal{L}[f](s)$                  | 条件         |
| :----------------------------- | :---------------------------------------- | :--------- |
| $1$                            | $\dfrac{1}{s}$                            | $s>0$      |
| $e^{\alpha t}$                 | $\dfrac{1}{s-\alpha}$                     | $s>\alpha$ |
| $\cos\omega t$                 | $\dfrac{s}{s^2+\omega^2}$                 | $s>0$      |
| $\sin\omega t$                 | $\dfrac{\omega}{s^2+\omega^2}$            | $s>0$      |
| $\cosh\alpha t$                | $\dfrac{s}{s^2-\alpha^2}$                 | $s>\alpha$ |
| $\sinh\alpha t$                | $\dfrac{\alpha}{s^2-\alpha^2}$            | $s>\alpha$ |
| $t^n$（$n=0,1,2,\dots$）         | $\dfrac{n!}{s^{n+1}}$                     | $s>0$      |
| $t^{\alpha}$（$\alpha>0$）       | $\dfrac{\Gamma(\alpha+1)}{s^{\alpha+1}}$  | $s>0$      |
| $e^{\alpha t}\cos\omega t$     | $\dfrac{s-\alpha}{(s-\alpha)^2+\omega^2}$ | $s>\alpha$ |
| $e^{\alpha t}\sin\omega t$     | $\dfrac{\omega}{(s-\alpha)^2+\omega^2}$   | $s>\alpha$ |
| $1-\cos\omega t$（Tutorial 补充）  | $\dfrac{\omega^2}{s(s^2+\omega^2)}$       | $s>0$      |
| $f(t-a)u(t-a)$（Tutorial 补充，时移） | $e^{-as}F(s)$                             | —          |

#### 2.3 Gamma 函数与 $t^{\alpha}$ 的变换

**Gamma 函数**定义为
$$\Gamma(\alpha)=\int_0^\infty e^{-x}x^{\alpha-1}\,dx,\quad \alpha>0.$$
分部积分得递推式 $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$；又 $\Gamma(1)=1$，故
$$\Gamma(n+1)=n!,\quad n\in\mathbb{N}\cup\{0\}.$$
对 $\alpha>0$，作换元 $st=x$ 可得
$$\mathcal{L}[t^\alpha]=\int_0^\infty e^{-st}t^\alpha\,dt=\frac{1}{s^{\alpha+1}}\int_0^\infty e^{-x}x^\alpha\,dx=\frac{\Gamma(\alpha+1)}{s^{\alpha+1}}.$$

#### 2.4 第一平移定理（First Shifting Theorem，s-平移）

**定理**：若 $F(s)=\mathcal{L}[f](s)$（对 $s>k$ 成立，$k$ 为某实数），则
$$\mathcal{L}\left[e^{\alpha t}f(t)\right](s)=F(s-\alpha),\qquad \mathcal{L}^{-1}[F(s-\alpha)]=e^{\alpha t}f(t).$$

**证明**：$F(s-\alpha)=\int_0^\infty e^{-(s-\alpha)t}f(t)\,dt=\int_0^\infty e^{-st}e^{\alpha t}f(t)\,dt=\mathcal{L}[e^{\alpha t}f(t)]$，再对 $F(s-\alpha)=\mathcal{L}[e^{\alpha t}f(t)]$ 两边取逆变换即得。

**推论**：
$$\mathcal{L}\left[e^{\alpha t}\cos\omega t\right]=\frac{s-\alpha}{(s-\alpha)^2+\omega^2},\qquad
\mathcal{L}\left[e^{\alpha t}\sin\omega t\right]=\frac{\omega}{(s-\alpha)^2+\omega^2}.$$

#### 2.5 逆 Laplace 变换的求法

逆变换也是线性的：
$$\mathcal{L}^{-1}[aF(s)+bG(s)]=a\mathcal{L}^{-1}[F]+b\mathcal{L}^{-1}[G].$$
常用四种手法：

1. **查表配系数**。例：求 $\mathcal{L}^{-1}\left[\dfrac{1}{s^2+9}\right]$。
   由表知 $\mathcal{L}^{-1}\left[\dfrac{3}{s^2+9}\right]=\sin 3t$，故
   $$\mathcal{L}^{-1}\left[\frac{1}{s^2+9}\right]=\frac{1}{3}\mathcal{L}^{-1}\left[\frac{3}{s^2+3^2}\right]=\frac{1}{3}\sin 3t.$$
2. **配方法（completing the square）**。例：求 $\mathcal{L}^{-1}\left[\dfrac{3s-137}{s^2+2s+401}\right]$。
   配方 $s^2+2s+401=(s+1)^2+400=(s+1)^2+20^2$，
   $$\frac{3s-137}{(s+1)^2+20^2}=\frac{3(s+1)-140}{(s+1)^2+20^2}=3\frac{s+1}{(s+1)^2+20^2}-7\frac{20}{(s+1)^2+20^2},$$
   由 s-平移（$\alpha=-1$）得
   $$f(t)=3e^{-t}\cos 20t-7e^{-t}\sin 20t.$$
3. **部分分式（partial fractions）**。例：求 $\mathcal{L}^{-1}\left[\dfrac{3s^2-28}{(s-4)(s^2+4)}\right]$。
   设
   $$\frac{3s^2-28}{(s-4)(s^2+4)}=\frac{A}{s-4}+\frac{Bs+C}{s^2+4}=\frac{(A+B)s^2+(C-4B)s+4(A-C)}{(s-4)(s^2+4)},$$
   比较系数得方程组
   $$A+B=3,\qquad C-4B=0,\qquad 4A-4C=-28\ \Longrightarrow\ A=1,\ B=2,\ C=8.$$
   于是
   $$\begin{aligned}
   y(t)&=\mathcal{L}^{-1}\left[\frac{1}{s-4}+\frac{2s+8}{s^2+4}\right]\\
   &=\mathcal{L}^{-1}\left[\frac{1}{s-4}\right]+2\mathcal{L}^{-1}\left[\frac{s}{s^2+2^2}\right]+4\mathcal{L}^{-1}\left[\frac{2}{s^2+2^2}\right]\\
   &=e^{4t}+2\cos 2t+4\sin 2t.
   \end{aligned}$$
4. **平移逆变换与重根部分分式**。
   - 例：$\mathcal{L}^{-1}\left[\dfrac{1}{(s-6)^3}\right]$。令 $X=s-6$，则 $F(X)=\dfrac{1}{X^3}$，而 $\mathcal{L}^{-1}\left[\dfrac{1}{s^3}\right]=\dfrac{1}{2}\mathcal{L}^{-1}\left[\dfrac{2!}{s^{2+1}}\right]=\dfrac{1}{2}t^2$，故
     $$\mathcal{L}^{-1}\left[\frac{1}{(s-6)^3}\right]=\frac{1}{2}t^2e^{6t}.$$
   - 例：$\mathcal{L}^{-1}\left[\dfrac{2s^2}{(s-6)^3}\right]$。设
     $$\frac{2s^2}{(s-6)^3}=\frac{A}{(s-6)^3}+\frac{B}{(s-6)^2}+\frac{C}{s-6}=\frac{A+B(s-6)+C(s-6)^2}{(s-6)^3},$$
     即 $2s^2=A+B(s-6)+C(s-6)^2$，比较系数：$C=2$，$B-12C=0\Rightarrow B=24$，$A-6B+36C=0\Rightarrow A=72$。于是
     $$y(t)=\mathcal{L}^{-1}\left[\frac{72}{(s-6)^3}+\frac{24}{(s-6)^2}+\frac{2}{s-6}\right]=36t^2e^{6t}+24te^{6t}+2e^{6t}.$$

#### 2.6 存在性与唯一性定理

- **存在性定理（Existence）**：若 $f(t)$ 在 $t\ge0$ 的每个有限区间上**分段连续（piecewise continuous）**，且满足增长条件 $|f(t)|\le Me^{kt}$（$M,k$ 为常数），则 $\mathcal{L}(f)$ 对所有 $s>k$ 存在。
- **唯一性（Uniqueness）**：若一个函数的 Laplace 变换存在，则它被**唯一确定**。特别地，对连续函数 $f,g$：$\mathcal{L}[f]=\mathcal{L}[g]\ \Rightarrow\ f=g$。

## 二、典型例题（Tutorial 7）

### 例题 1｜概念题：变换的唯一性

- **题目**：$f(t)$ 连续（$t\ge0$），满足 $\mathcal{L}[f]=\mathcal{L}[g]$ 的连续函数 $g$ 有多少个？
- **答案**：**C. 只有一个**。由唯一性，若 $\mathcal{L}[f]=\mathcal{L}[g]$，则 $f=g$。
- **题型**：Laplace 变换唯一性（概念理解）。

### 例题 2｜求 Laplace 变换（正变换）

**(1) $e^{-t}\sinh4t$**
- 思路（法一，线性性）：$\sinh4t=\dfrac{e^{4t}-e^{-4t}}{2}$，故 $e^{-t}\sinh4t=\dfrac{e^{3t}-e^{-5t}}{2}$，
  $$\mathcal{L}\left[e^{-t}\sinh4t\right]=\frac{1}{2}\left(\frac{1}{s-3}-\frac{1}{s+5}\right)=\frac{4}{(s+1)^2-16}.$$
- 思路（法二，s-平移）：取 $\alpha=-1$，$f(t)=\sinh4t$，$F(s)=\dfrac{4}{s^2-16}$，故 $\mathcal{L}[e^{-t}\sinh4t]=F(s+1)=\dfrac{4}{(s+1)^2-16}$。
- **答案**：$\dfrac{4}{(s+1)^2-16}$。**题型**：指数×双曲函数（线性性 / s-平移）。

**(2) 图形给出的分段函数**
- **题目**：函数图形对应
  $$f(t)=\begin{cases}t,&0\le t<1,\\1,&1\le t<2,\\0,&t\ge2.\end{cases}$$
- 思路：按定义分段积分，
  $$F(s)=\int_0^1 e^{-st}t\,dt+\int_1^2 e^{-st}\cdot1\,dt+\int_2^\infty e^{-st}\cdot0\,dt.$$
  分部积分得 $\int_0^1e^{-st}t\,dt=-\dfrac{e^{-s}}{s}+\dfrac{1-e^{-s}}{s^2}$，又 $\int_1^2e^{-st}dt=\dfrac{e^{-s}-e^{-2s}}{s}$，合并得
  $$F(s)=\frac{1-e^{-s}}{s^2}-\frac{e^{-2s}}{s}.$$
- **答案**：$F(s)=\dfrac{1-e^{-s}}{s^2}-\dfrac{e^{-2s}}{s}$。**题型**：分段函数的 Laplace 变换（按定义直接计算）。

**(3) $\dfrac{\cos at-\cos bt}{b^2-a^2}$（$a^2\neq b^2$）**
- 思路：线性性 + 查表，
  $$\mathcal{L}\left[\frac{\cos at-\cos bt}{b^2-a^2}\right]=\frac{1}{b^2-a^2}\left(\frac{s}{s^2+a^2}-\frac{s}{s^2+b^2}\right)=\frac{s}{(s^2+a^2)(s^2+b^2)}.$$
- **答案**：$\dfrac{s}{(s^2+a^2)(s^2+b^2)}$。**题型**：线性性与查表。

**(4) $5[1-\cos(2t-4)]u(t-2)+[1-\cos(3t-9)]u(t-3)$**
- 思路：用**时移定理（t-shifting）** $\mathcal{L}[f(t-a)u(t-a)]=e^{-as}F(s)$ 与公式 $\mathcal{L}[1-\cos\omega t]=\dfrac{\omega^2}{s(s^2+\omega^2)}$：
  $$\begin{aligned}
  &\mathcal{L}\left[5(1-\cos(2t-4))u(t-2)+(1-\cos(3t-9))u(t-3)\right]\\
  &=5e^{-2s}\mathcal{L}[1-\cos2t]+e^{-3s}\mathcal{L}[1-\cos3t]\\
  &=\frac{20e^{-2s}}{s(s^2+4)}+\frac{9e^{-3s}}{s(s^2+9)}.
  \end{aligned}$$
  （公式可由线性性验证：$\mathcal{L}[1]-\mathcal{L}[\cos\omega t]=\dfrac{1}{s}-\dfrac{s}{s^2+\omega^2}=\dfrac{\omega^2}{s(s^2+\omega^2)}$。）
- **答案**：$\dfrac{20e^{-2s}}{s(s^2+4)}+\dfrac{9e^{-3s}}{s(s^2+9)}$。**题型**：单位阶跃函数×时移（t-shifting）。

### 例题 3｜已知 $F(s)$ 求 $f(t)$（逆变换）

**(1) $F(s)=\dfrac{4s+32}{s^2-16}$**
- 思路：配成表的形式 $\dfrac{4s+32}{s^2-16}=4\dfrac{s}{s^2-4^2}+8\dfrac{4}{s^2-4^2}$。
- **答案**：$f(t)=4\cosh4t+8\sinh4t=6e^{4t}-2e^{-4t}$。**题型**：查表配系数。

**(2) $F(s)=\dfrac{4}{s^2-2s-3}$**
- 思路：配方 $s^2-2s-3=(s-1)^2-4$，于是 $\dfrac{4}{(s-1)^2-4}=2\cdot\dfrac{2}{(s-1)^2-2^2}=2G(s-1)$，其中 $G(s)=\dfrac{2}{s^2-4}$ 的逆变换为 $g(t)=\sinh2t$。由 s-平移得 $\mathcal{L}[2e^tg(t)]=2G(s-1)$。
- **答案**：$f(t)=2e^t\sinh2t=e^{3t}-e^{-t}$。**题型**：配方 + s-平移。

**(3) $F(s)=\dfrac{4s}{s^2-2s-3}$**
- 思路：$\dfrac{4s}{(s-1)^2-4}=\dfrac{4(s-1)+4}{(s-1)^2-2^2}=4\dfrac{s-1}{(s-1)^2-2^2}+2\dfrac{2}{(s-1)^2-2^2}$，逐项用 s-平移（$\alpha=1$）及 $\mathcal{L}^{-1}\left[\dfrac{s}{s^2-2^2}\right]=\cosh2t$、$\mathcal{L}^{-1}\left[\dfrac{2}{s^2-2^2}\right]=\sinh2t$。
- **答案**：$f(t)=e^t[4\cosh2t+2\sinh2t]=3e^{3t}+e^{-t}$。**题型**：配方 + s-平移。

### 例题 4｜含参数的分式逆变换（$a\neq b$，$a^2\neq b^2$）

| 序号 | $F(s)$ | 部分分式（关键步骤） | 答案 $f(t)=\mathcal{L}^{-1}[F]$ |
| :---: | :--- | :--- | :--- |
| (1) | $\dfrac{1}{(s+a)(s+b)}$ | $=\dfrac{1}{b-a}\left(\dfrac{1}{s+a}-\dfrac{1}{s+b}\right)$ | $\dfrac{e^{-at}-e^{-bt}}{b-a}$ |
| (2) | $\dfrac{s}{(s+a)(s+b)}$ | $=\dfrac{1}{a-b}\left(\dfrac{a}{s+a}-\dfrac{b}{s+b}\right)$ | $\dfrac{ae^{-at}-be^{-bt}}{a-b}$ |
| (3) | $\dfrac{1}{(s^2+a^2)(s^2+b^2)}$ | $=\dfrac{1}{b^2-a^2}\left(\dfrac{1}{s^2+a^2}-\dfrac{1}{s^2+b^2}\right)$ | $\dfrac{1}{a^2-b^2}\left(\dfrac{\sin bt}{b}-\dfrac{\sin at}{a}\right)$ |
| (4) | $\dfrac{s^2}{(s^2+a^2)(s^2+b^2)}$ | $=\dfrac{1}{a^2-b^2}\left(\dfrac{a^2}{s^2+a^2}-\dfrac{b^2}{s^2+b^2}\right)$ | $\dfrac{a\sin at-b\sin bt}{a^2-b^2}$ |

**题型**：部分分式 + 查表（含参数，可直接当公式记忆）。

## 三、期末复习要点

### 1. 常见考点
- ODE 分类判断：ODE/PDE、阶数、线性/非线性（出现 $yy'$、$y^2$、$\sin y$ 等非线性项即为非线性）。
- 一阶 ODE 五类解法：可分离、齐次/非齐次线性（积分因子）、恰当方程、Bernoulli。
- 二阶降阶法三种情形：缺 $y$（令 $z=y'$）、缺 $x$（令 $z=y'$，$y''=z\frac{dz}{dy}$）、已知一解（公式 $y_2=y_1\int\dfrac{e^{-\int p\,dt}}{y_1^2}dt$）。
- 二阶常系数齐次方程特征方程三情形（相异实根 / 共轭复根 / 重根）通解公式。
- 弹簧-质量系统四种阻尼情形的解的形式（无阻尼、过阻尼、临界阻尼、欠阻尼）。
- Laplace 变换定义、基本公式表、线性性、s-平移定理与 t-平移（时移）定理。
- 逆变换三法：查表配系数、配方法、部分分式（含重根）。
- 存在性（分段连续 + $|f|\le Me^{kt}$）与唯一性（连续函数变换相同则函数相同）。

### 2. 解题套路（模板）
- **求正变换 $\mathcal{L}[f]$**：① 先看能否用表 + 线性性 / s-平移 / t-平移直接写出；② 否则按定义分段积分（分段函数、含 $u(t-a)$ 的情形）。
- **求逆变换 $\mathcal{L}^{-1}[F]$**：① 分母含不可分解二次因子 → 配方（配成 $(s-a)^2+\omega^2$ 或 $(s-a)^2-\omega^2$）；② 分母为乘积/高次幂 → 部分分式（二次因子分子设 $Bs+C$；重根处每个幂次都要设项）；③ 对照变换表配系数；④ 含 $(s-a)$ 平移 → 最后乘上 $e^{at}$。
- **用 Laplace 变换解 IVP**：变换 → 解辅助代数方程 → 逆变换（三步策略）。
- **二阶常系数齐次 ODE**：写特征方程 → 按判别式分类 → 直接写通解。

### 3. 易错点
1. 收敛条件：$\mathcal{L}[1]$ 要求 $s>0$，$\mathcal{L}[e^{\alpha t}]$ 要求 $s>\alpha$；条件不满足时变换不存在。
2. 三角与双曲记混：分母 $s^2+\omega^2$ 对应 $\cos/\sin$；分母 $s^2-\alpha^2$ 对应 $\cosh/\sinh$。
3. 配方法要把常数项凑出 $\omega$：如 $\dfrac{-140}{(s+1)^2+400}=-7\cdot\dfrac{20}{(s+1)^2+20^2}$，对应 $-7e^{-t}\sin20t$，而不是 $-140e^{-t}\sin20t$。
4. 部分分式：分子为二次式时设 $Bs+C$；重根处 $\dfrac{1}{(s-6)^3}$、$\dfrac{1}{(s-6)^2}$、$\dfrac{1}{s-6}$ 三类项都要写全。
5. 系数细节：$\mathcal{L}[t^2]=\dfrac{2!}{s^3}$，故 $\mathcal{L}^{-1}\left[\dfrac{1}{(s-6)^3}\right]=\dfrac12t^2e^{6t}$，**别漏 $\frac12$**。
6. 两个平移定理方向相反：**时移**（$t$ 域右移 $a$）对应乘 $e^{-as}$；**s-平移**（$s\to s-\alpha$）对应 $t$ 域乘 $e^{\alpha t}$。
7. 特征方程重根（$\Delta=0$）时通解为 $(c_1+c_2t)e^{rt}$，**不能漏掉 $te^{rt}$ 项**。
8. 降阶法 Case II 的换元：$y''=z\dfrac{dz}{dy}$（对 $y$ 求导），不是 $\dfrac{dz}{dx}$。
9. 唯一性结论：连续函数若 $\mathcal{L}[f]=\mathcal{L}[g]$，则 $f=g$（Tutorial 概念题，选 C）。
10. 时移题先"剥掉平移"再查表：$\mathcal{L}[f(t-a)u(t-a)]=e^{-as}F(s)$ 中的 $F(s)$ 是**未平移函数** $f(t)$ 的变换。
