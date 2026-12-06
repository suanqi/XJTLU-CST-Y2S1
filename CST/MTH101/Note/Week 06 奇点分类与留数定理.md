---
tags: [MTH101, 课程笔记, 期末复习]
week: 06
course: MTH101 Engineering Mathematics I
---

# Week 06 奇点分类与留数定理

> 教材：Kreyszig《Advanced Engineering Mathematics》。本周包含两讲：**Lecture 11 奇点分类（Classification of singularities）** 与 **Lecture 12 留数积分法（The residue integration method）**，Tutorial 6 为复积分（留数定理）与常微分方程的综合练习。

---

## 一、讲义部分（Lecture 11：奇点分类）

### 1.1 奇点与孤立奇点（Singularities）

**定义（奇点）**：若函数 $f(z)$ 在 $z_0$ 处**不解析**（或**未定义**），但 $z_0$ 的**任意邻域**内都存在使 $f$ 解析的点，则称 $f$ 在 $z=z_0$ 处**奇异（singular）**，$z_0$ 称为 $f$ 的一个**奇点（singularity）**。

**定义（孤立奇点 isolated singularity）**：若存在 $\delta>0$，使 $f$ 在**去心邻域（punctured disk）**

$$\{z\in\mathbb{C}:\ 0<|z-z_0|<\delta\}$$

上解析，则称 $z_0$ 为 $f$ 的**孤立奇点**。

**例子**：

| 函数 | 奇点情况 |
|---|---|
| $f(z)=\dfrac{1}{z(3-z)}$ | 在 $\mathbb{C}\setminus\{0,3\}$ 上解析；$0$ 和 $3$ 都是**孤立奇点** |
| $f(z)=\mathrm{Ln}\,z$ | 在 $\mathbb{C}\setminus\{z:y=0,\ x\le 0\}$（去掉负实轴与原点）上解析；**没有**任何孤立奇点（分支切割 branch cut 上的点都是非孤立奇点） |

### 1.2 用 Laurent 级数分类孤立奇点

设 $f$ 以 $z_0$ 为孤立奇点，其在环域 $\{z\in\mathbb{C}:0<|z-z_0|<R\}$ 上的 Laurent 级数为

$$f(z)=\sum_{n=0}^{\infty} a_n(z-z_0)^{n}+\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^{n}} .$$

其中 $\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^{n}}$ 称为 **主部（principal part）**。按主部项数分类：

| 主部情况                                                                                                 | 奇点类型                                     |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| 主部只有**有限多项**：$\dfrac{b_1}{z-z_0}+\dfrac{b_2}{(z-z_0)^2}+\cdots+\dfrac{b_m}{(z-z_0)^m}$，且 $b_m\neq 0$ | **$m$ 阶极点（pole of order $m$）**           |
| 主部有限且 $m=1$                                                                                          | **简单极点（simple pole）**                    |
| 主部有**无限多个非零项**                                                                                       | **本性奇点（isolated essential singularity）** |
| 主部**没有项**（全部 $b_n=0$）                                                                                | **可去奇点（removable singularity）**          |

> 判断套路：把 $f$ 在 $z_0$ 附近展开成 Laurent 级数，数一数负幂项的个数即可。

### 1.3 分类例题

**例 1**：分类 $f(z)=\dfrac{1}{z(z-2)^2}$ 的奇点 $z=2$。

**解**：在环域 $\{z:0<|z-2|<2\}$ 上把 $f$ 写成 $z-2$ 的函数，并用几何级数展开：

$$f(z)=\frac{1}{(z-2)^2\,(z-2+2)}=\frac{1}{2(z-2)^2}\cdot\frac{1}{1+\frac{z-2}{2}}=\frac{1}{2(z-2)^2}\sum_{n=0}^{\infty}\left(-\frac{z-2}{2}\right)^{n}=\sum_{n=0}^{\infty}\frac{(-1)^n}{2^{n+1}}(z-2)^{n-2}.$$

（收敛条件：$\left|-\frac{z-2}{2}\right|<1$ 且 $z\neq 0$，即在环域 $0<|z-2|<2$ 上成立。）取 $n=0,1$ 得主部：

$$\frac{1}{2}(z-2)^{-2}-\frac{1}{4}(z-2)^{-1}.$$

主部只有两项（有限多项），故 $z=2$ 是 **2 阶极点**。

**例 2**：分类 $f(z)=\sin\dfrac{1}{z}$ 的奇点 $z=0$。

**解**：由 $\sin z=\sum_{n=0}^{\infty}\dfrac{(-1)^n}{(2n+1)!}z^{2n+1}$（对一切 $z\in\mathbb{C}$），把 $z$ 换成 $1/z$（$z\neq 0$）：

$$\sin\frac{1}{z}=\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n+1)!}\,\frac{1}{z^{2n+1}}.$$

主部含**无限多项**非零项，故 $z=0$ 是**本性奇点**。

**例 3**：分类 $f(z)=\dfrac{\sin z}{z}$ 的奇点 $z=0$。

**解**：

$$\frac{\sin z}{z}=\sum_{n=0}^{\infty}\frac{(-1)^n}{(2n+1)!}z^{2n}=1-\frac{z^2}{3!}+\frac{z^4}{5!}-\cdots,\qquad z\neq 0.$$

主部**没有项**，故 $z=0$ 是**可去奇点**（补充定义 $f(0)=1$ 后 $f$ 在 $0$ 解析）。

### 1.4 解析函数的零点（Zeros of analytic functions）

**定义（$n$ 阶零点 zero of order $n$）**：设 $f$ 在开圆盘 $\{z:|z-z_0|<R\}$ 上解析。若

$$f(z_0)=f'(z_0)=\cdots=f^{(n-1)}(z_0)=0,\qquad f^{(n)}(z_0)\neq 0,$$

则称 $z_0$ 为 $f$ 的 **$n$ 阶零点**（$n=1$ 时称为**简单零点 simple zero**）。

**注**：若 $z_0$ 是 $f$ 的 $n$ 阶零点，则 $f$ 在 $z_0$ 的 Taylor 级数为

$$f(z)=\sum_{k=n}^{\infty} a_k(z-z_0)^k=\sum_{k=n}^{\infty}\frac{f^{(k)}(z_0)}{k!}(z-z_0)^k,$$

其中 $a_n\neq 0$（即级数从 $(z-z_0)^n$ 次项才开始，前 $n$ 项系数全为零）。

**常见零点示例**：

| 函数 | 零点 |
|---|---|
| $f(z)=(z-2)^3$ | $z_0=2$ 是 **3 阶零点**：$f'=3(z-2)^2,\ f''=6(z-2),\ f'''=6$，故 $f(2)=f'(2)=f''(2)=0$，$f'''(2)=6\neq 0$ |
| $1+z^2$ | 在 $\pm i$ 有**简单零点** |
| $(1-z^4)^2$ | 在 $\pm 1$、$\pm i$ 有**2 阶零点** |
| $e^z$ | **没有零点** |
| $\sin z=\dfrac{1}{2i}(e^{iz}-e^{-iz})$ | 在 $0,\ \pm\pi,\ \pm 2\pi,\cdots$ 有**简单零点** |
| $\sin^2 z$ | 有**2 阶零点** |

### 1.5 零点与极点的关系（定理 + 证明 + 例题）

**定理**：设 $g(z)$ 在 $z_0$ 解析且在 $z_0$ 有 **$n$ 阶零点**，$h(z)$ 在 $z_0$ 解析且 $h(z_0)\neq 0$，则

$$f(z)=\frac{h(z)}{g(z)}$$

在 $z_0$ 有 **$n$ 阶极点**。

**证明思路**：因 $z_0$ 是 $g$ 的 $n$ 阶零点，在 $z_0$ 邻域内可写 $g(z)=(z-z_0)^n\,\ell(z)$，其中 $\ell$ 解析且 $\ell(z_0)\neq 0$。于是

$$f(z)=\frac{m(z)}{(z-z_0)^n},\qquad m(z)=\frac{h(z)}{\ell(z)},$$

$m$ 解析且 $m(z_0)\neq 0$，故 $m(z)=\sum_{k=0}^{\infty}a_k(z-z_0)^k$（$a_0=m(z_0)\neq 0$）。因此 $f$ 的 Laurent 展开主部最高到 $(z-z_0)^{-n}$ 且 $b_n=m(z_0)\neq 0$，即 $z_0$ 是 $f$ 的 $n$ 阶极点。$\blacksquare$

**例**：$f(z)=\dfrac{z}{(z-1)^3}$ 在 $z=1$ 有孤立奇点。取 $h(z)=z$，$g(z)=(z-1)^3$：两者都在 $z=1$ 解析，$h(1)=1\neq 0$，且 $g(1)=g'(1)=g''(1)=0,\ g'''(1)\neq 0$，即 $g$ 在 $1$ 有 3 阶零点。由定理，$f$ 在 $z_0=1$ 有 **3 阶极点**。

---

## 二、讲义部分（Lecture 12：留数积分法）

### 2.1 留数的定义（Residues）

设 $z_0$ 为 $f$ 的孤立奇点，$f$ 在环域 $0<|z-z_0|<R$ 上的 Laurent 级数为

$$f(z)=\sum_{n=0}^{\infty}a_n(z-z_0)^n+\sum_{n=1}^{\infty}\frac{b_n}{(z-z_0)^n}.$$

设 $\gamma$ 为一条**简单、闭合、逆时针（counterclockwise）**且包围 $z_0$ 的路径，则

$$b_1=\frac{1}{2\pi i}\oint_{\gamma} f(z)\,dz \;=:\; \operatorname*{Res}_{z=z_0} f(z)\quad\big(\text{或记作 }\operatorname{Res}(f,z_0)\big).$$

系数 $b_1$（Laurent 展开中 $\frac{1}{z-z_0}$ 项的系数）称为 $f$ 在 $z_0$ 处的**留数（residue）**。

**为什么只有 $b_1$ 贡献**：对 Laurent 级数逐项积分，

$$\oint_{\gamma}f(z)\,dz=\oint_{\gamma}\Big(\cdots+\frac{b_2}{(z-z_0)^2}+\frac{b_1}{z-z_0}+a_0+a_1(z-z_0)+\cdots\Big)\,dz=2\pi i\,b_1=2\pi i\,\operatorname{Res}(f,z_0).$$

依据两条事实：

- 对 $n\ge 0$，$\ell(z)=(z-z_0)^n$ 解析，由 Cauchy 定理 $\oint_\gamma \ell(z)\,dz=0$；
- 一般地（**关键公式**）：

$$\oint_{\gamma}(z-z_0)^n\,dz=\begin{cases}2\pi i,& n=-1,\\[2pt]0,& n\neq -1,\ n\in\mathbb{Z}.\end{cases}$$

**关键公式的证明**：取参数化 $z=z_0+e^{it}$，$t\in[0,2\pi]$，则

$$\oint_{\gamma}(z-z_0)^n\,dz=\int_0^{2\pi}(e^{it})^n\cdot ie^{it}\,dt=i\int_0^{2\pi}e^{i(n+1)t}\,dt=\frac{1}{n+1}\Big[\cos\big((n+1)t\big)+i\sin\big((n+1)t\big)\Big]_0^{2\pi}=0,\qquad n\neq -1.$$

### 2.2 留数定理（Residue Theorem）

**定理**：设 $D$ 为**单连通区域（simply connected domain）**，$f$ 在 $D$ 上除**有限个孤立奇点** $z_1,z_2,\dots,z_n$ 外解析。设 $\gamma$ 为 $D$ 内一条逆时针方向的简单闭路径，且**包围所有**奇点 $z_1,\dots,z_n$，则

$$\boxed{\;\oint_{\gamma} f(z)\,dz=2\pi i\sum_{k=1}^{n}\operatorname*{Res}_{z=z_k} f(z)\;}$$

**证明思想**（以两个奇点 $z_1,z_2$ 为例）：在大曲线 $C$ 内沿切割线（cuts）通向每个奇点，并绕奇点挖出两个很小的圆 $C_3,C_6$（小到圆内不含其他奇点），切割线 $C_2,C_5$ 来回抵消，得闭合曲线

$$\tilde C=C_1+C_2-C_3-C_2+C_4+C_5-C_6-C_5,\qquad C=C_1+C_4.$$

$\tilde C$ 内部没有奇点，由 **Cauchy 定理** $\oint_{\tilde C}f\,dz=0$；去掉正负抵消的 $C_2,C_5$ 得

$$\oint_{C_1+C_4}f\,dz=\oint_{C_3+C_6}f\,dz.$$

再在每个小圆上用 Laurent 展开：$\oint_{C_3}f\,dz=2\pi i\,b_1=2\pi i\,\operatorname{Res}(f,z_1)$，同理 $\oint_{C_6}f\,dz=2\pi i\,\operatorname{Res}(f,z_2)$。故

$$\oint_C f\,dz=2\pi i\big[\operatorname{Res}(f,z_1)+\operatorname{Res}(f,z_2)\big].$$

推广到任意多个奇点即可。$\blacksquare$

### 2.3 留数的计算公式（三个命题）

**命题 1（简单极点）**：若 $z_0$ 是 $f$ 的**简单极点**，则

$$\operatorname*{Res}_{z=z_0} f(z)=\lim_{z\to z_0}(z-z_0)f(z).$$

> 证明：$f(z)=\dfrac{b_1}{z-z_0}+a_0+a_1(z-z_0)+\cdots$，故 $(z-z_0)f(z)=b_1+a_0(z-z_0)+a_1(z-z_0)^2+\cdots$，取 $z\to z_0$ 得 $b_1$。

**命题 2（$m$ 阶极点）**：若 $z_0$ 是 $f$ 的 **$m$ 阶极点**，则

$$\operatorname*{Res}_{z=z_0} f(z)=\frac{1}{(m-1)!}\lim_{z\to z_0}\frac{d^{m-1}}{dz^{m-1}}\Big[(z-z_0)^m f(z)\Big].$$

**命题 3（商的公式）**：若 $f(z)=\dfrac{p(z)}{q(z)}$，其中 $p,q$ 在 $z_0$ 解析、$p(z_0)\neq 0$，且 $q$ 在 $z_0$ 有**简单零点**，则

$$\operatorname*{Res}_{z=z_0} f(z)=\frac{p(z_0)}{q'(z_0)}.$$

> 证明：$\operatorname{Res}_{z=z_0}f(z)=\lim_{z\to z_0}(z-z_0)\dfrac{p(z)}{q(z)}=p(z_0)\lim_{z\to z_0}\dfrac{z-z_0}{q(z)}$。因 $z_0$ 是 $q$ 的简单零点，$q$ 的 Taylor 展开为 $q(z)=(z-z_0)q'(z_0)+\dfrac{(z-z_0)^2}{2!}q''(z_0)+\cdots$，故 $\lim_{z\to z_0}\dfrac{z-z_0}{q(z)}=\dfrac{1}{q'(z_0)}$。$\blacksquare$

> **口诀**：简单极点——把对应因子"约掉"后代值；$m$ 阶极点——把 $(z-z_0)^m$ 乘进去后求 $m-1$ 阶导数，再除以 $(m-1)!$；$p/q$ 型——分子在 $z_0$ 的值除以 $q'(z_0)$。

### 2.4 例题

**例 1（留数定理 + Laurent 展开）**：计算 $\displaystyle\oint_{\gamma}\frac{\sin z}{z^4}\,dz$，$\gamma$ 为单位圆（逆时针）。

**解**：由 $\sin z=z-\dfrac{z^3}{3!}+\dfrac{z^5}{5!}-\cdots$ 得

$$f(z)=\frac{\sin z}{z^4}=\frac{1}{z^3}-\frac{1}{3!\,z}+\frac{z}{5!}-\frac{z^3}{7!}+\cdots\qquad(|z|>0).$$

$z=0$ 是 **3 阶极点**，留数 $b_1=-\dfrac{1}{3!}=-\dfrac{1}{6}$。故

$$\oint_{\gamma}\frac{\sin z}{z^4}\,dz=2\pi i\,b_1=2\pi i\left(-\frac{1}{6}\right)=-\frac{\pi i}{3}.$$

**例 2（$m$ 阶极点公式 + 简单极点公式）**：求 $f(z)=\dfrac{7z+1}{(z-2)(z+1)^3}$ 在各奇点处的留数。

**解**：奇点为 $-1$ 和 $2$。

- **$z=-1$（3 阶极点）**：把 $f$ 写成 $f=\dfrac{h}{g}$，$h(z)=\dfrac{7z+1}{z-2}$，$g(z)=(z+1)^3$。$h$ 在 $-1$ 解析且 $h(-1)=\dfrac{-6}{-3}=2\neq 0$，$g$ 在 $-1$ 有 3 阶零点，故 $-1$ 是 3 阶极点。

$$\operatorname*{Res}_{z=-1} f(z)=\frac{1}{(3-1)!}\lim_{z\to -1}\frac{d^{2}}{dz^{2}}\Big[(z+1)^3 f(z)\Big]=\frac{1}{2}\lim_{z\to -1}\frac{d^{2}}{dz^{2}}\left(\frac{7z+1}{z-2}\right)=\frac{1}{2}\lim_{z\to -1}\frac{30}{(z-2)^3}=\frac{1}{2}\cdot\frac{30}{-27}=-\frac{5}{9}.$$

- **$z=2$（简单极点）**：取 $h(z)=\dfrac{7z+1}{(z+1)^3}$，$g(z)=z-2$，$h(2)=\dfrac{15}{27}\neq 0$，$g$ 在 $2$ 有 1 阶零点。

$$\operatorname*{Res}_{z=2} f(z)=\lim_{z\to 2}(z-2)f(z)=\lim_{z\to 2}\frac{7z+1}{(z+1)^3}=\frac{15}{27}=\frac{5}{9}.$$

> 技巧总结（"约掉因子"法）：
> - $z=2$（1 阶零点）→ 约掉 $(z-2)$ 后代入 $z=2$：$\left.\dfrac{7z+1}{(z+1)^3}\right|_{z=2}=\dfrac{15}{27}$；
> - $z=-1$（3 阶零点）→ 约掉 $(z+1)^3$ 后求 2 阶导再除以 $2!$：$\left.\dfrac{1}{2}\dfrac{d^2}{dz^2}\left(\dfrac{7z+1}{z-2}\right)\right|_{z=-1}=-\dfrac{5}{9}$。

**例 3（命题 3 + 留数定理）**：计算 $\displaystyle\oint_{\gamma}\frac{5-2z}{z(z+3)}\,dz$，$\gamma$ 为圆心 $z_0=-1$、半径 $R=3$ 的逆时针圆。

**解**：奇点 $z_1=0$、$z_2=-3$，且都在 $\gamma$ 内部（$|0-(-1)|=1<3$，$|-3-(-1)|=2<3$），故

$$\oint_{\gamma}f\,dz=2\pi i\left[\operatorname*{Res}_{z=0}f+\operatorname*{Res}_{z=-3}f\right].$$

- $z_1=0$：取 $p(z)=\dfrac{5-2z}{z+3}$，$q(z)=z$。$p(0)=\dfrac{5}{3}\neq 0$，$q'(0)=1$，

$$\operatorname*{Res}_{z=0}f(z)=\frac{p(0)}{q'(0)}=\frac{5}{3}.$$

- $z_2=-3$：取 $p(z)=\dfrac{5-2z}{z}$，$q(z)=z+3$。$p(-3)=\dfrac{11}{-3}\neq 0$，$q'(-3)=1$，

$$\operatorname*{Res}_{z=-3}f(z)=\frac{p(-3)}{q'(-3)}=-\frac{11}{3}.$$

于是

$$\oint_{\gamma}f(z)\,dz=2\pi i\left(\frac{5}{3}-\frac{11}{3}\right)=-\frac{12\pi i}{3}=-4\pi i.$$

> 技巧总结：$z=0$ → 约掉 $z$ 后代入：$\left.\dfrac{5-2z}{z+3}\right|_{z=0}=\dfrac{5}{3}$；$z=-3$ → 约掉 $(z+3)$ 后代入：$\left.\dfrac{5-2z}{z}\right|_{z=-3}=-\dfrac{11}{3}$。

---

## 三、典型例题（Tutorial 6）

### Q1【考点：留数定理 + 本性奇点的留数（Laurent 展开取 $z^{-1}$ 系数）】

**题目**：计算 $\displaystyle\oint_{\gamma} f(z)\,dz$，其中 $\gamma$ 是圆心为 $0$、半径为 $2$ 的逆时针圆，$f(z)=z\,e^{1/z}+\dfrac{z}{(z+1)^3}$。

**思路**：
1. 奇点 $z_0=0$ 与 $z_1=-1$ 都在 $\gamma$ 内（$|-1|=1<2$），用留数定理：$\oint f\,dz=2\pi i\big[\operatorname{Res}_{z=0}f+\operatorname{Res}_{z=-1}f\big]$。
2. **$z=0$**：用定义（Laurent 展开的 $z^{-1}$ 系数）。$z\,e^{1/z}=z\sum_{n=0}^{\infty}\dfrac{1}{n!\,z^{n}}=\sum_{n=0}^{\infty}\dfrac{z^{-n+1}}{n!}$（$0<|z|<\infty$），$z^{-1}$ 项来自 $n=2$，系数为 $\dfrac{1}{2!}=\dfrac{1}{2}$；而 $\dfrac{z}{(z+1)^3}$ 在圆盘 $0<|z|<1$ 内解析（展开为幂级数），不含负幂项。故 $\operatorname{Res}_{z=0}f=\dfrac{1}{2}$。
3. **$z=-1$**：$-1$ 是分母 $(z+1)^3$ 的 3 阶零点、分子 $z$ 在 $-1$ 解析非零，故 $-1$ 是 $\dfrac{z}{(z+1)^3}$ 的 3 阶极点（$z\,e^{1/z}$ 在 $-1$ 解析无贡献）：

$$\operatorname*{Res}_{z=-1}f=\frac{1}{2!}\lim_{z\to -1}\frac{d^2}{dz^2}\left[(z+1)^3\cdot\frac{z}{(z+1)^3}\right]=\frac{1}{2}\lim_{z\to -1}\frac{d^2}{dz^2}(z)=0.$$

**答案**：$\displaystyle\oint_{\gamma} f(z)\,dz=2\pi i\left(\frac{1}{2}+0\right)=\pi i$。

### Q2【考点：一阶线性 ODE 的通解公式 + 初值条件】

**题目**：解初值问题 $y'+2y=4\cos 2x$，$y\!\left(\dfrac{\pi}{4}\right)=3$。

**思路**（Kreyszig Sec.1.5 公式）：$p(x)=2$，$r(x)=4\cos 2x$，$h(x)=\int p\,dx=2x$。通解

$$y=e^{-h}\left(\int e^{h}\,r\,dx+c\right)=e^{-2x}\left(\int e^{2x}\cdot 4\cos 2x\,dx+c\right).$$

由 $\displaystyle\int e^{2x}\cos 2x\,dx=\frac{e^{2x}}{4}(\cos 2x+\sin 2x)$，得 $y=\cos 2x+\sin 2x+c\,e^{-2x}$。代入 $y(\pi/4)=3$：

$$1+c\,e^{-\pi/2}=3\;\Longrightarrow\; c=2e^{\pi/2}.$$

**答案**：$y=\cos 2x+\sin 2x+2e^{\pi/2-2x}$。

### Q3【考点：降阶法（reduction of order）】

**题目**：用降阶法解 $xy''+2y'+xy=0$，已知一个解 $y_1=\dfrac{\cos x}{x}$。

**思路**（Kreyszig Sec.2.1）：
1. 化为标准形：$y''+\dfrac{2}{x}y'+y=0$，即 $p(x)=\dfrac{2}{x}$，$q(x)=1$。
2. 设 $y_2=u\,y_1$，则

$$U=u'=\frac{1}{y_1^2}\,e^{-\int p\,dx}=\frac{x^2}{\cos^2 x}\,e^{-2\ln x}=\frac{1}{\cos^2 x}=\sec^2 x.$$

3. $u=\int U\,dx=\tan x$，故 $y_2=u\,y_1=\tan x\cdot\dfrac{\cos x}{x}=\dfrac{\sin x}{x}$。

**答案**：$y=c_1\dfrac{\cos x}{x}+c_2\dfrac{\sin x}{x}$。

### Q4【考点：二阶常系数齐次 ODE——共轭复根 / 二重实根 + 初值条件】

**题目**：(1) $y''+4y'+(\pi^2+4)y=0$，$y\!\left(\tfrac12\right)=1$，$y'\!\left(\tfrac12\right)=-2$；(2) $y''+2k^2y'+k^4y=0$，$y(0)=1$，$y'(0)=-k^2$。

**思路与答案**：

(1) 特征方程 $\lambda^2+4\lambda+(\pi^2+4)=0\;\Longrightarrow\;\lambda=-2\pm i\pi$（共轭复根）。通解

$$y=e^{-2x}\big(C_1^*\cos\pi x+C_2^*\sin\pi x\big)\qquad\Big(\text{或 }y=C_1e^{(-2+i\pi)x}+C_2e^{(-2-i\pi)x}\Big).$$

由 $y\!\left(\tfrac12\right)=e^{-1}C_2^*=1\Rightarrow C_2^*=e$；$y'\!\left(\tfrac12\right)=-e^{-1}(C_1^*\pi+2C_2^*)=-2\Rightarrow C_1^*=0$。

**答案**：$y=e^{1-2x}\sin\pi x$。

(2) 特征方程 $\lambda^2+2k^2\lambda+k^4=0\;\Longrightarrow\;(\lambda+k^2)^2=0$，二重实根 $\lambda=-k^2$。通解

$$y=(C_1+C_2x)\,e^{-k^2x}.$$

由 $y(0)=C_1=1$；$y'(0)=C_2-k^2C_1=-k^2\Rightarrow C_2=0$。

**答案**：$y=e^{-k^2x}$。

### Q5【考点：二阶常系数非齐次 ODE——待定系数法 + 初值条件】

**题目**：$y''+6y'+9y=e^{-x}\cos 2x$，$y(0)=1$，$y'(0)=-1$。

**思路**（Kreyszig Sec.2.7，三步法）：

1. **齐次解**：$y''+6y'+9y=0$，$\lambda^2+6\lambda+9=0$，二重实根 $\lambda=-3$，故 $y_h=(c_1+c_2x)e^{-3x}$。
2. **特解**：右端 $e^{-x}\cos 2x$ 对应特征值 $-1\pm 2i$（不是特征根），查表取

$$y_p=e^{-x}\big(A\cos 2x+B\sin 2x\big).$$

代入原方程（可利用 $y_p'=e^{-x}\big[(2B-A)\cos 2x-(B+2A)\sin 2x\big]$、$y_p''=e^{-x}\big[-(4B+3A)\cos 2x-(3B-4A)\sin 2x\big]$）比较系数得 $A=0$，$B=\dfrac{1}{8}$，故 $y_p=\dfrac{e^{-x}}{8}\sin 2x$。
3. **初值**：$y=(c_1+c_2x)e^{-3x}+\dfrac{e^{-x}}{8}\sin 2x$。$y(0)=c_1=1$；$y'(0)=c_2-3c_1+\dfrac{1}{4}=-1\Rightarrow c_2=\dfrac{7}{4}$。

**答案**：$y=\left(1+\dfrac{7x}{4}\right)e^{-3x}+\dfrac{e^{-x}}{8}\sin 2x$。

### Q6【考点：RLC 电路建模 + 非齐次 ODE（Kreyszig Sec.2.9）】

**题目**：$R=8\,\Omega$，$L=0.2\,\text{H}$，$C=12.5\times10^{-3}\,\text{F}$，$E(t)=100\sin(10t)\,\text{V}$，初始电流与电荷为零，求电流 $I(t)$。

**思路**：

1. **建模**：对 $LI'+RI+\dfrac{Q}{C}=E(t)$ 求导，得 $LI''+RI'+\dfrac{1}{C}I=E'(t)$，即

$$0.2I''+8I'+80I=1000\cos(10t)\quad\Longleftrightarrow\quad I''+40I'+400I=5000\cos(10t).$$

（其中 $\dfrac{1}{C}=\dfrac{1}{0.0125}=80$，$E'(t)=1000\cos(10t)$。）

2. **齐次解**：$\lambda^2+40\lambda+400=0$，二重实根 $\lambda=-20$，$I_h=(c_1+c_2t)e^{-20t}$。
3. **特解**：右端为 $\cos 10t$（$\pm 10i$ 不是特征根），设 $I_p=A\cos 10t+B\sin 10t$。代入得 $A=6$，$B=8$，故

$$I(t)=(c_1+c_2t)e^{-20t}+6\cos 10t+8\sin 10t.$$

4. **初值**：
   - $I(0)=c_1+6=0\Rightarrow c_1=-6$；
   - 由 $LI'(0)+RI(0)+\dfrac{Q(0)}{C}=E(0)$ 及 $Q(0)=0$、$E(0)=0$，得 $0.2I'(0)=0\Rightarrow I'(0)=0$；
   - $I'(0)=c_2-20c_1+80=c_2+120+80=0\Rightarrow c_2=-200$。

**答案**：$I(t)=-(6+200t)e^{-20t}+6\cos 10t+8\sin 10t$。

---

## 四、期末复习要点

### 4.1 常见考点

1. **奇点分类**：给定函数，判断奇点是极点（及阶数）、本性奇点还是可去奇点——标准做法是在奇点附近展开 Laurent 级数，看主部。
2. **零点阶数**：用导数定义 $f(z_0)=f'(z_0)=\cdots=f^{(n-1)}(z_0)=0,\ f^{(n)}(z_0)\neq 0$ 判断；或直接看因式 $(z-z_0)^n$ 的幂次。
3. **零点 ↔ 极点**：$h/g$ 型函数，$g$ 的 $n$ 阶零点（且 $h(z_0)\neq 0$）⇒ $f$ 的 $n$ 阶极点。
4. **留数计算**：三个公式——简单极点 $\lim(z-z_0)f$；$m$ 阶极点 $\dfrac{1}{(m-1)!}\lim\dfrac{d^{m-1}}{dz^{m-1}}[(z-z_0)^m f]$；$p/q$ 型 $\dfrac{p(z_0)}{q'(z_0)}$。本性奇点只能靠 Laurent 展开取 $z^{-1}$ 的系数。
5. **留数定理**：$\oint_\gamma f\,dz=2\pi i\sum_{k}\operatorname{Res}_{z=z_k}f$（只对**位于 $\gamma$ 内部**的奇点求和）。
6. **ODE 综合**（Tutorial 复习）：一阶线性公式法；二阶常系数齐次（两实根 / 二重根 / 共轭复根）；降阶法；非齐次待定系数法；RLC 电路建模。

### 4.2 易错点

- **奇点是否在围道内**：必须先算 $|z_k-\text{圆心}|<R$ 再决定是否计入留数（如 Q1 中 $-1$ 在半径为 2 的圆内；例 3 中 $0,-3$ 都在半径 3、圆心 $-1$ 的圆内）。
- **可去奇点的留数为 $0$**；**本性奇点**（如 $e^{1/z}$、$\sin(1/z)$）不能用极限公式，必须展开 Laurent 级数取 $z^{-1}$ 系数（Q1：$ze^{1/z}$ 的 $z^{-1}$ 系数是 $1/2!$）。
- **$m$ 阶极点公式**：先乘 $(z-z_0)^m$ 再求 $m-1$ 阶导，**还要除以 $(m-1)!$**；求导和代入时注意符号（如 $\dfrac{d^2}{dz^2}\left(\dfrac{7z+1}{z-2}\right)=\dfrac{30}{(z-2)^3}$，代入 $-1$ 得负值，留数为 $-5/9$）。
- **$p/q$ 公式**只适用于 $q$ 的**简单零点**；若 $q$ 有 $m>1$ 阶零点，请改用 $m$ 阶极点公式。
- **留数定理方向**：积分取**逆时针**；若路径为顺时针，结果加负号。
- **降阶法**：公式 $U=u'=\dfrac{1}{y_1^2}e^{-\int p\,dx}$ 中的 $p$ 取自**标准形** $y''+py'+qy=0$ 的系数（Q3 中 $p=2/x$，别漏除 $x$）；积分常数取 0 即可。
- **待定系数法**：特解形式必须与齐次解**线性无关**（不重复）。Q5 中 $e^{-x}\cos 2x$ 对应 $\lambda=-1\pm2i$，与特征根 $-3$（二重）不同，故直接设 $e^{-x}(A\cos 2x+B\sin 2x)$。
- **共轭复根通解**：$\lambda=\alpha\pm i\beta\Rightarrow y=e^{\alpha x}(A\cos\beta x+B\sin\beta x)$，**别丢 $e^{\alpha x}$**（Q4(1) 中 $\alpha=-2$）。
- **RLC 电路**：非齐次项是 $E'(t)$（不是 $E(t)$）；初始条件除 $I(0)$ 外还要 $I'(0)$，后者通常由 $LI'(0)+RI(0)+\dfrac{Q(0)}{C}=E(0)$ 反解（Q6 中由此得 $I'(0)=0$）。

### 4.3 解题套路 / 模板

**① 围道积分（留数定理）模板**：
1. 找 $f$ 的全部孤立奇点 $z_k$；
2. 判断哪些在 $\gamma$ 内（$|z_k-\text{圆心}|<R$）；
3. 逐个求留数（简单极点用"约掉代值"或 $p/q'$ 公式；$m$ 阶极点用导数公式；本性奇点用 Laurent 展开取 $z^{-1}$ 系数）；
4. 代 $\oint_\gamma f\,dz=2\pi i\sum\operatorname{Res}$。

**② 奇点分类模板**：把 $f$ 写成 $z-z_0$ 的函数（配几何级数 $\dfrac{1}{1-w}=\sum w^n$ 或代入已知 Taylor 级数），看主部：
- 无主部 → 可去；有限 $m$ 项 → $m$ 阶极点；无限项 → 本性。

**③ 二阶常系数齐次 ODE 模板**：特征方程 $\lambda^2+a\lambda+b=0$：
- 两相异实根 $\lambda_1\ne\lambda_2$：$y=c_1e^{\lambda_1x}+c_2e^{\lambda_2x}$；
- 二重实根 $\lambda$：$y=(c_1+c_2x)e^{\lambda x}$；
- 共轭复根 $\alpha\pm i\beta$：$y=e^{\alpha x}(c_1\cos\beta x+c_2\sin\beta x)$。

**④ 非齐次 ODE 三步模板**：① 求 $y_h$（特征方程）；② 按右端形式设 $y_p$（查表 2.1：$e^{ax}\cos bx$ → $e^{ax}(A\cos bx+B\sin bx)$，注意与 $y_h$ 不重复），代入定系数；③ 用初值定 $c_1,c_2$。

**⑤ 降阶法模板**：标准形 $y''+p(x)y'+q(x)y=0$，已知 $y_1$：$U=u'=\dfrac{e^{-\int p\,dx}}{y_1^2}$，$u=\int U\,dx$，$y_2=u\,y_1$，通解 $y=c_1y_1+c_2y_2$。

**⑥ RLC 电路模板**：$LI''+RI'+\dfrac{1}{C}I=E'(t)$ → 除以 $L$ 化标准形 → 同④三步 → 初始条件用 $I(0)$ 与 $LI'(0)+RI(0)+\dfrac{Q(0)}{C}=E(0)$。
