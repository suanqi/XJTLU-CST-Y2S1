---
tags: [MTH101, 课程笔记, 期末复习]
week: 12
course: MTH101 Engineering Mathematics I
---

# Week 12 贝塞尔应用与Sturm-Liouville问题

> 教材：Kreyszig《Advanced Engineering Mathematics》第 5 章。本周三大主题：**半整数阶 Bessel 函数**（$J_{pm 1/2}$ 及递推）→ **用 Bessel 方程求解二阶 ODE**（换元法）→ **Sturm-Liouville 问题**（特征值与特征函数）。
> 说明：Tutorial 12 官方答案文件未上传，本笔记中的 Tutorial 解法为按标准方法推导的参考解法（已逐题核算），如与老师发布版有出入以官方为准。

## 一、讲义部分

### 1. 半整数阶 Bessel 函数（Bessel Functions with Half-Integer $\nu$）

**定理（自学内容，掌握结论即可）**：
$$J_{1/2}(x)=\sqrt{\frac{2}{\pi x}}\sin x,\qquad J_{-1/2}(x)=\sqrt{\frac{2}{\pi x}}\cos x.$$

**证明思路（四步）**：
1. 由 $J_\nu$ 的级数定义写出 $J_{1/2}$、$J_{-1/2}$；
2. 利用 $2^m m!=(2m)(2m-2)\cdots 2$ 与 $2^{m+1}\Gamma(m+\tfrac32)=(2m+1)(2m-1)\cdots 3\cdot 1\cdot\sqrt{\pi}$ 化简系数，其中用到 $\Gamma(\tfrac12)=\sqrt{\pi}$；
3. $\Gamma(\tfrac12)$ 的证明：$\Gamma(\tfrac12)=\int_0^\infty e^{-t}t^{-1/2}dt=2\int_0^\infty e^{-u^2}du=\sqrt{\pi}$；
4. $J_{-1/2}$ 由递推式 $\left[x^\nu J_\nu(x)\right]'=x^\nu J_{\nu-1}(x)$ 取 $\nu=\tfrac12$ 得到。

**求全体半整数阶**：只需 $J_{1/2}$、$J_{-1/2}$ 两个"种子"，用递推式
$$J_{\nu-1}(x)+J_{\nu+1}(x)=\frac{2\nu}{x}J_\nu(x)$$
（或 $[x^\nu J_\nu]'=x^\nu J_{\nu-1}$）即可写出任意 $J_{\pm(n+\frac12)}$（如 $J_{3/2}=\sqrt{\frac{2}{\pi x}}\left(\frac{\sin x}{x}-\cos x\right)$）。

### 2. 用 Bessel 方程解 ODE（Using Bessel Equations to solve ODEs）

**核心思路**：凡能通过换元化成 Bessel 方程
$$z^2\frac{d^2u}{dz^2}+z\frac{du}{dz}+(z^2-\nu^2)u=0$$
（或 $z^2u''+zu'+(\lambda^2 z^2-\nu^2)u=0$）的二阶 ODE，其解都可用 $J_\nu$、$Y_\nu$ 写出。

**例 1**：$4xy''+4y'+y=0$。

令 $\sqrt{x}=z$（即 $x=z^2$），则
$$y'=\frac{1}{2z}\frac{dy}{dz},\qquad y''=\frac{1}{4z^2}\frac{d^2y}{dz^2}-\frac{1}{4z^3}\frac{dy}{dz},$$
代入得 $z\dfrac{d^2y}{dz^2}+\dfrac{dy}{dz}+zy=0$，这是 **$\nu=0$ 的 Bessel 方程**，故
$$y(x)=C_1J_0(\sqrt{x})+C_2Y_0(\sqrt{x}).$$

**例 2**：$xy''+11y'+xy=0$。

令 $y(x)=x^{-5}u(x)$（消去 $y'$ 项的经典套路），则
$$y'=-5x^{-6}u+x^{-5}u',\qquad y''=30x^{-7}u-10x^{-6}u'+x^{-5}u'',$$
代入化简得 $x^2u''+xu'+(x^2-25)u=0$，即 **$\nu=5$** 的 Bessel 方程，故
$$y(x)=x^{-5}\big[C_1J_5(x)+C_2Y_5(x)\big].$$

> **套路**：方程形如 $xy''+(2\nu+1)y'+xy=0$ 时，令 $y=x^{-\nu}u$ 即化为 $\nu$ 阶 Bessel 方程。

**例 3**：$x^2y''-5xy'+9(x^6-8)y=0$。

令 $y(x)=x^3u$，$z=x^3$。由链式法则
$$y'=3x^2u+3x^5\frac{du}{dz},\qquad y''=6xu+24x^4\frac{du}{dz}+9x^7\frac{d^2u}{dz^2},$$
代入化简得 $z^2\dfrac{d^2u}{dz^2}+z\dfrac{du}{dz}+(z^2-9)u=0$，即 **$\nu=3$** 的 Bessel 方程，故
$$y(x)=x^3\big[C_1J_3(x^3)+C_2Y_3(x^3)\big].$$

**讲义练习**：
1. $x^2y''-3xy'+4(x^4-3)y=0$，换元 $y=x^2u,\ x^2=z$；
2. $9x^2y''+9xy'+(9x^4-4)y=0$，换元 $z=x^2/2$。
（做法同上：消元化成 Bessel 方程后用 $J_\nu,Y_\nu$ 写解。）

### 3. Sturm-Liouville 问题（Sturm-Liouville Problems）

**动机**：含未知参数 $\lambda$ 的 ODE（如 $y''+\lambda y=0$、$x^2y''+2xy'+\lambda x^2y=0$）可统一写成
$$\big[p(x)y'\big]'+\big[q(x)+\lambda r(x)\big]y=0.$$

**定义（Sturm-Liouville 问题）**：求区间 $[a,b]$ 上满足
$$\big[p(x)y'\big]'+\big[q(x)+\lambda r(x)\big]y=0 \tag{1}$$
及边界条件
$$k_1y(a)+k_2y'(a)=0\quad(k_1^2+k_2^2>0), \tag{2}$$
$$\ell_1y(b)+\ell_2y'(b)=0\quad(\ell_1^2+\ell_2^2>0) \tag{3}$$
的解。其中 $\lambda$ 为未知参数，$k_i,\ell_i$ 为给定实常数，$r(x)>0$ 称为**权函数（weight function）**；(1) 称为 **Sturm-Liouville 方程**。

**特征值与特征函数**：
- 称 S-L 问题的解 $y(x)$ 为**特征函数（eigenfunctions）**；
- 使特征函数存在的 $\lambda$ 称为**特征值（eigenvalues）**。

**例题**：求 $y''+\lambda y=0,\ y(0)=0,\ y(\pi)=0$ 的特征值与特征函数。

解：按 $\lambda$ 分三种情况（特征方程 $\alpha^2+\lambda=0$，$\alpha_{1,2}=\pm\sqrt{-\lambda}$）：

| 情形 | 通解 | 代入边界条件的结果 |
|---|---|---|
| $\lambda<0$ | $y=Ae^{\sqrt{|\lambda|}x}+Be^{-\sqrt{|\lambda|}x}$ | 只能 $A=B=0$，即 $y\equiv0$，无特征函数 |
| $\lambda=0$ | $y=Ex+F$ | $y(0)=F=0$，$y(\pi)=E\pi+F=0$ 得 $E=0$，亦平凡 |
| $\lambda>0$ | $y=C\cos\sqrt{\lambda}x+D\sin\sqrt{\lambda}x$ | $y(0)=C=0$；$y(\pi)=D\sin\sqrt{\lambda}\pi=0$，取 $D\neq0$ 需 $\sqrt{\lambda}\in\mathbb{Z}_{>0}$ |

故**特征值**为 $\lambda_\nu=\nu^2$（$\nu\in\mathbb{Z}_{>0}$），**特征函数**为 $y_\nu(x)=\sin\nu x$。

**推广**：$y''+\lambda y=0,\ 0<x<L,\ y(0)=y(L)=0$ 的特征值为 $\lambda_n=\dfrac{n^2\pi^2}{L^2}$，特征函数为 $y_n(x)=\sin\dfrac{n\pi x}{L}$。

**讲义练习**：$y''+\lambda y=0,\ 0<x<\tfrac{\pi}{2},\ y(0)=0,\ y'(\tfrac{\pi}{2})=0$ 的答案为特征值 $\lambda_n=(2n-1)^2$、特征函数 $y_n(x)=\sin[(2n-1)x]$。

---

## 二、典型例题（Tutorial 12，参考解法）

### Q1【考点：标准 Bessel 方程直接写解】

**题**：求 $x^2y''+xy'+(x^2-\tfrac19)y=0$ 的通解（用 $J_\nu$ 与 $J_{-\nu}$ 表示，若不行请说明）。

**解**：这是标准 Bessel 方程，$\nu^2=\tfrac19$，$\nu=\tfrac13$。因 $2\nu=\tfrac23\notin\mathbb{Z}$，$J_{1/3}$ 与 $J_{-1/3}$ **线性无关**，故
$$y(x)=C_1J_{1/3}(x)+C_2J_{-1/3}(x).$$

### Q2【考点：换元化为 Bessel 方程】

**题**：用换元 $y=2u\sqrt{x},\ x=z^2$ 求 $x^2y''+(\tfrac{x^2}{4}+\tfrac{3}{16})y=0$ 的通解（用 $J_\nu,Y_\nu$；能否改用 $J_\nu,J_{-\nu}$？）

> 注：原 PDF 此题公式提取有歧义，这里按"配合该换元能化成 Bessel 方程"的标准形式给出（若你的纸质原题与此不同，以原题为准）。

**解**：$y=2zu(z)$，$x=z^2$，则
$$y'=\frac{1}{z}(u+zu_z),\qquad y''=\frac{1}{2z^3}(zu_z+z^2u_{zz}-u),$$
代入得 $z^2u_{zz}+zu_z+(z^4-\tfrac14)u=0$。再令 $w=z^2$：
$$w^2v_{ww}+wv_w+(\tfrac{w^2}{4}-\tfrac{1}{16})v=0,$$
这是参数 $\lambda=\tfrac12$、$\nu=\tfrac14$ 的 Bessel 方程，故
$$y(x)=2\sqrt{x}\Big[C_1J_{1/4}\big(\tfrac{x}{2}\big)+C_2Y_{1/4}\big(\tfrac{x}{2}\big)\Big].$$
$2\nu=\tfrac12\notin\mathbb{Z}$，$J_{\pm1/4}$ 线性无关，所以**可以**改用 $J_{1/4}$ 与 $J_{-1/4}$ 表示。

### Q3【考点：$y=x^{-\nu}u$ 消 $y'$ 项（讲义例 2 的变式）】

**题**：用换元 $y=u/x^2$ 求 $xy''+5y'+xy=0$ 的通解（$J_\nu,Y_\nu$；能否用 $J_\nu,J_{-\nu}$？）

**解**：$y=x^{-2}u$，则 $y'=-2x^{-3}u+x^{-2}u'$，$y''=6x^{-4}u-4x^{-3}u'+x^{-2}u''$。代入：
$$xy''+5y'+xy=x^{-1}u''+x^{-2}u'+(6-10)x^{-3}u+x^{-1}u=0,$$
乘以 $x^3$ 得 $x^2u''+xu'+(x^2-4)u=0$，即 **$\nu=2$** 的 Bessel 方程：
$$y(x)=x^{-2}\big[C_1J_2(x)+C_2Y_2(x)\big].$$
因 $2\nu=4\in\mathbb{Z}$，$J_2$ 与 $J_{-2}$ **线性相关**（$J_{-2}=(-1)^2J_2=J_2$），故**不能**用 $J_\nu,J_{-\nu}$ 表示，必须用 $Y_2$。

### Q4【考点：Airy 方程化为 Bessel 方程（标准结论，必背）】

**题**：用换元 $y=u\sqrt{x},\ z=\tfrac23x^{3/2}$ 求 $y''+xy=0$ 的通解（$J_\nu,Y_\nu$；能否用 $J_\nu,J_{-\nu}$？）

**解**：$z=\tfrac23x^{3/2}$，$\tfrac{dz}{dx}=x^{1/2}$，$y=x^{1/2}u$：
$$y'=\tfrac12x^{-1/2}u+x\,u_z,\qquad y''=-\tfrac14x^{-3/2}u+\tfrac32u_z+x^{3/2}u_{zz}.$$
代入 $y''+xy=0$（注意 $xy=x^{3/2}u=\tfrac{3z}{2}u$，$x^{-3/2}=\tfrac{2}{3z}$）：
$$u_{zz}+\frac{1}{z}u_z+\Big(1-\frac{1}{9z^2}\Big)u=0,$$
即 $\nu=\tfrac13$ 的 Bessel 方程（$z^2u_{zz}+zu_z+(z^2-\tfrac19)u=0$）。故
$$y(x)=\sqrt{x}\Big[C_1J_{1/3}\big(\tfrac23x^{3/2}\big)+C_2Y_{1/3}\big(\tfrac23x^{3/2}\big)\Big].$$
$2\nu=\tfrac23\notin\mathbb{Z}$，**可以**改用 $J_{-1/3}$ 替代 $Y_{1/3}$。

### Q5【考点：Sturm-Liouville 周期边界特征值问题】

**题**：求 $y''+\lambda y=0,\ y(0)=y(1),\ y'(0)=y'(1)$ 的特征值与特征函数。

**解**：分三种情形讨论。

- **$\lambda=0$**：$y=Ax+B$。$y(0)=y(1)$ 得 $B=A+B\Rightarrow A=0$；$y'(0)=y'(1)$ 自动满足。故 $\lambda_0=0$ 是特征值，特征函数 $y_0=$ 非零常数。
- **$\lambda<0$**：$y=Ae^{\mu x}+Be^{-\mu x}$（$\mu=\sqrt{-\lambda}>0$）。由 $y(0)=y(1)$、$y'(0)=y'(1)$ 得
$$A(1-e^\mu)+B(1-e^{-\mu})=0,\qquad A(1-e^\mu)-B(1-e^{-\mu})=0,$$
两式相减得 $2B(1-e^{-\mu})=0\Rightarrow B=0$，回代 $A(1-e^\mu)=0\Rightarrow A=0$。无非平凡解。
- **$\lambda>0$**：$y=A\cos\sqrt{\lambda}x+B\sin\sqrt{\lambda}x$。边界条件给出
$$A(1-\cos\sqrt{\lambda})-B\sin\sqrt{\lambda}=0,\qquad A\sin\sqrt{\lambda}+B(1-\cos\sqrt{\lambda})=0.$$
有非平凡解 $\iff$ 系数行列式 $=(1-\cos\sqrt{\lambda})^2+\sin^2\sqrt{\lambda}=2-2\cos\sqrt{\lambda}=0$，即 $\cos\sqrt{\lambda}=1$，$\sqrt{\lambda}=2n\pi$（$n\in\mathbb{Z}_{>0}$）。此时两式恒成立，$A,B$ 任意。

**答案**：特征值 $\lambda_0=0$（特征函数为常数）与 $\lambda_n=4n^2\pi^2$（$n\ge1$，对应两个线性无关的特征函数 $\cos 2n\pi x$ 与 $\sin 2n\pi x$）。

---

## 三、期末复习要点

### 常见考点

1. $J_{1/2}=\sqrt{\frac{2}{\pi x}}\sin x$、$J_{-1/2}=\sqrt{\frac{2}{\pi x}}\cos x$（必背结论，常直接用于写解）；
2. 用换元把非标准方程化成 Bessel 方程：$y=x^{-\nu}u$ 消 $y'$ 项（$xy''+(2\nu+1)y'+xy=0$ 型）；$z=x^k$ 换自变量（$\lambda^2x^{2k}$ 型）；$y=x^a u,\ z=x^b$ 组合换元；
3. Airy 方程 $y''+xy=0$ 的标准化：$y=\sqrt{x}\,Z_{1/3}\big(\tfrac23x^{3/2}\big)$；
4. 何时用 $J_\nu,J_{-\nu}$：$2\nu\notin\mathbb{Z}$ 时二者线性无关可用；$2\nu\in\mathbb{Z}$ 时必须用 $Y_\nu$（尤其整数阶 $J_{-n}=(-1)^nJ_n$）；
5. Sturm-Liouville 问题：识别标准形式 $[py']'+[q+\lambda r]y=0$ 与边界条件 $k_1^2+k_2^2>0$、权函数 $r(x)>0$；
6. 特征值问题按 $\lambda<0,\ =0,\ >0$ **三种情况**逐一讨论，解出非平凡解的条件。

### 易错点

- 换元后忘记把自变量换回 $x$（答案必须写成 $x$ 的函数，如 $J_0(\sqrt{x})$ 而非 $J_0(z)$）；
- 链式法则少乘 $dz/dx$：$y'=\frac{dy}{dz}\frac{dz}{dx}$，$y''$ 要连乘两次；
- 换元 $y=x^{-\nu}u$ 的指数取错（应使 $y'$ 项消失：方程 $xy''+ay'+xy=0$ 取 $\nu=(a-1)/2$，如 $a=11\Rightarrow\nu=5$）；
- $J_{-n}=(-1)^nJ_n$ 只对**整数阶**成立；非整数阶 $J_\nu$ 与 $J_{-\nu}$ 线性无关；
- 特征值问题漏掉 $\lambda=0$ 或 $\lambda<0$ 的讨论（有的题 $\lambda=0$ 也是特征值，如 Q5）；
- 周期边界条件（$y(0)=y(1),\ y'(0)=y'(1)$）下每个正特征值对应**两个**线性无关特征函数，别只写 $\sin$；
- 求非平凡解时不要默认 $A=B=0$；要令系数行列式 $=0$ 解出 $\lambda$。

### 解题模板

**模板 A：化 Bessel 方程三步**
1. 识别方程类型，选择换元（$y=x^a u$ 消 $y'$，$z=x^b$ 调 $x^2$ 项）；
2. 用链式法则算 $y'$、$y''$，代入原方程并化简到 $z^2u_{zz}+zu_z+(\lambda^2z^2-\nu^2)u=0$ 的标准形式；
3. 读出 $\nu$，写出 $u=C_1J_\nu(\lambda z)+C_2Y_\nu(\lambda z)$（或 $J_{\pm\nu}$），**再换回 $x$**。

**模板 B：Sturm-Liouville 特征值问题四步**
1. 写特征方程 $\alpha^2+\lambda=0$（对 $y''+\lambda y=0$）；
2. 按 $\lambda<0$（指数型）、$\lambda=0$（线性型）、$\lambda>0$（三角型）写出通解；
3. 逐一代入边界条件，找非平凡解条件（行列式法）；
4. 汇总特征值 $\lambda_n$ 与对应特征函数 $y_n$（可差常数倍）。

### 速记公式

- $J_{1/2}(x)=\sqrt{\frac{2}{\pi x}}\sin x$，$J_{-1/2}(x)=\sqrt{\frac{2}{\pi x}}\cos x$；
- 递推：$\left[x^\nu J_\nu(x)\right]'=x^\nu J_{\nu-1}(x)$；
- $y''+xy=0\Rightarrow y=\sqrt{x}\left[C_1J_{1/3}\left(\tfrac{2}{3}x^{3/2}\right)+C_2J_{-1/3}\left(\tfrac{2}{3}x^{3/2}\right)\right]$；
- $y''+\lambda y=0,\ y(0)=y(L)=0\Rightarrow \lambda_n=\frac{n^2\pi^2}{L^2},\ y_n=\sin\frac{n\pi x}{L}$。
