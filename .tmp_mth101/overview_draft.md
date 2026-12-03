---
title: MTH101 期末复习总览
tags: [MTH101, 课程笔记, 期末复习, 索引]
course: MTH101 Engineering Mathematics I
---

# MTH101 期末复习总览 · Engineering Mathematics I
# 复分析 · 拉普拉斯变换 · ODE 级数解

> **MTH101 Engineering Mathematics I（工程数学 I）**
> 教材：Kreyszig, *Advanced Engineering Mathematics*（10/11 版）
> 笔记结构：按 Week 逐周单独成篇，全部位于 MTH101/Note/ 下。
> 说明：库里只有 Week 1~12 的讲义与 Tutorial；Week 13 是 Revision 周（无课件）。

## 考试信息 Exam Info

- **Final Exam：2.5 小时，占 55%**——MCQ + 计算题 + 综合题（Learning Outcomes ABC：复变函数与积分、拉普拉斯变换、ODE 级数解）；
- Coursework 30%（小组报告）；Online Quiz 15%。

## 一、各周主题速览

| Week | 主题 Topic | Tutorial | 笔记 Note |
|---|---|---|---|
| 1 | 复数与几何表示 Complex Numbers | 复数四则运算、共轭、模与辐角 | [[Week 01 复数与极坐标]] |
| 2 | 复导数、C-R 方程、拉普拉斯方程 | 解析性判定、调和函数 | [[Week 02 解析函数与CR方程]] |
| 3 | 初等复函数与线积分 | 参数化求线积分 | [[Week 03 初等函数与复积分]] |
| 4 | 柯西积分定理与积分公式 | 柯西积分公式求环路积分 | [[Week 04 柯西定理与积分公式]] |
| 5 | 幂级数与洛朗级数 | Taylor / Laurent 展开 | [[Week 05 泰勒与洛朗级数]] |
| 6 | 奇点、零点与留数积分 | 留数定理求积分 | [[Week 06 奇点分类与留数定理]] |
| 7 | 拉普拉斯变换入门 | 求 L、L⁻¹、解 IVP | [[Week 07 拉普拉斯变换]] |
| 8 | 拉普拉斯技巧（Heaviside、δ、导数/积分变换） | 时间移位、部分分式、IVP | [[Week 08 拉普拉斯变换应用]] |
| 9 | 卷积 + ODE 幂级数解入门 | 卷积定理、幂级数解 ODE | [[W9_PLACEHOLDER]] |
| 10 | Legendre 方程与 Frobenius 方法 | 幂级数/广义幂级数解 | [[W10_PLACEHOLDER]] |
| 11 | Bessel 方程与 Jν、Yν | Bessel 函数性质与求解 | [[Week 11 贝塞尔方程]] |
| 12 | 半整数阶 Bessel、用 Bessel 方程解 ODE、Sturm-Liouville | 综合题 | [[W12_PLACEHOLDER]] |

## 二、三大板块复习路线

### 板块 A：复分析 Complex Analysis（Week 1–6）——考试大头
1. **复数运算基础（W1）**：$z=x+iy$，四则运算，共轭 $\bar z$，模 $|z|$，辐角 Arg/arg，极坐标 $z=re^{iθ}$；
2. **解析性（W2）**：极限、连续、可导；**C-R 方程** $u_x=v_y,\ u_y=-v_x$（含极坐标形式）；调和函数与拉普拉斯方程；
3. **初等函数与线积分（W3）**：$e^z$、$\ln z$（多值、主值）、$z^c$、三角函数/双曲函数；曲线参数化与 $\int_γ f(z)\,dz$；
4. **柯西定理与积分公式（W4）**：$\oint f=0$（解析）；$\oint \frac{f(z)}{z-z_0}dz=2πi f(z_0)$ 及 $f^{(n)}(z_0)=\frac{n!}{2πi}\oint\frac{f(z)}{(z-z_0)^{n+1}}dz$；
5. **级数（W5）**：幂级数收敛半径；Taylor/Maclaurin 展开；**Laurent 级数**（含负幂）；
6. **留数（W6）**：孤立奇点分类（可去/极点/本性）；零点阶数；**留数定理** $\oint f = 2πi\sum \text{Res}$；实积分应用。

### 板块 B：拉普拉斯变换 Laplace Transform（Week 7–9）
1. **基本概念（W7）**：定义 $F(s)=\int_0^∞ e^{-st}f(t)\,dt$；常用变换表；逆变换（部分分式）；**三步解 IVP**：变换→代数求解→逆变换；
2. **技巧（W8）**：存在唯一性（分段连续）；**Heaviside 单位阶跃函数**与第二移位定理（时间移位）；**δ 函数**；导数的变换 $L[f']=sF-f(0)$；解 ODE/IVP；
3. **卷积（W9）**：**卷积定理** $L[f*g]=F(s)G(s)$，$(f*g)(t)=\int_0^t f(τ)g(t-τ)dτ$；变换的微分/积分。

### 板块 C：ODE 级数解 Series Solutions（Week 9–12）
1. **幂级数法（W9）**：$y=\sum a_m x^m$ 代入 ODE 求递推关系；
2. **Legendre 方程（W10）**：$(1-x^2)y''-2xy'+n(n+1)y=0$，$n$ 整数时有多项式解（Legendre 多项式）；**Frobenius 方法**（正则奇点、指标方程）——广义幂级数 $y=x^r\sum a_m x^m$；
3. **Bessel 方程（W11）**：$x^2y''+xy'+(x^2-ν^2)y=0$；第一类 Bessel 函数 $J_ν(x)$；第二类 $Y_ν(x)$；
4. **进阶（W12）**：半整数阶 $J_{±1/2}$ 的递推求全体 $J_{±(n+1/2)}$；用 Bessel 方程求解形如 $x^2y''+xy'+(λ²x²-ν²)y=0$ 的 ODE；**Sturm-Liouville 问题**。

## 三、典型题型汇总（Tutorial 真题归纳）

- **复数运算题**：证 $|z_1z_2|=|z_1||z_2|$；给定 $z_1,z_2$ 求四则运算、$\text{Re}$/Im 的代数式；$z,\bar z$ 的关系式化成 $x,y$ 表达式。
- **解析性题**：给 $f(z)=u+iv$ 验证 C-R 方程；判定函数是否解析/调和；求调和共轭。
- **积分题**：参数化求线积分；用柯西积分公式（含 $n$ 阶导数公式）求闭曲线积分；留数定理求积分（含实积分）。
- **展开题**：Taylor/Maclaurin/Laurent 展开（指定环域）；求收敛半径。
- **拉普拉斯题**：求 $L[f]$（用表 + 移位 + 卷积）；求 $L^{-1}[F]$（部分分式分解）；用拉普拉斯解二阶 IVP；Heaviside/δ 参与的问题。
- **级数解题**：幂级数法解 ODE；Frobenius 法（求指标方程与递推式）；Legendre/Bessel 方程求多项式解或 $J_ν$ 表达式；Sturm-Liouville 特征值问题。

## 四、复习策略

1. **先过公式表**：每份周笔记的「期末复习要点」节有考点与套路清单；
2. **Tutorial 全做一遍**：题目+答案都在，题型与期末考试一致（MCQ+计算+综合）；
3. **三大板块时间分配**：复分析约占一半（W1-6 六个周），拉普拉斯与级数解各约四分之一；
4. **易错点**（详见各周笔记）：辐角主值范围、$\ln z$ 多值性、C-R 方程只是可导必要条件（配合连续偏导才充分）、洛朗级数环域不同展开不同、留数计算（极点阶数）、部分分式覆盖因子、Frobenius 指标方程两解相差整数时第二个解的形式。

## 五、分周笔记
- [[Week 01 复数与极坐标]]
- [[Week 02 解析函数与CR方程]]
- [[Week 03 初等函数与复积分]]
- [[Week 04 柯西定理与积分公式]]
- [[Week 05 泰勒与洛朗级数]]
- [[Week 06 奇点分类与留数定理]]
- [[Week 07 拉普拉斯变换]]
- [[Week 08 拉普拉斯变换应用]]
- [[W9_PLACEHOLDER]]
- [[W10_PLACEHOLDER]]
- [[Week 11 贝塞尔方程]]
- [[W12_PLACEHOLDER]]
