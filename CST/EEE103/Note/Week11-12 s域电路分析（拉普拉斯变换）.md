---
title: Week 11-12 s域电路分析（拉普拉斯变换）
tags: [EEE103, Week11, Week12, 复习]
course: EEE103 Electrical Circuits
---

# Week 11–12 · s 域电路分析（拉普拉斯变换）
# Circuit Analysis in the s-Domain (Laplace Transform)

> 对应讲义：`Lecture/EEE103-Week11-12.pdf`（Week 11：变换/反变换/元件 s 域模型；Week 12：IVT/FVT、s 域电路分析、传递函数）
> 教材：Engineering Circuit Analysis Chapter 14
> ⚠️ 讲义强调：**推导不要求，会用表格/结论即可**；复数计算器必备。

---

## 1. 复频率 / Complex Frequency

- 指数衰减正弦：$v(t)=V_me^{\sigma t}\cos(\omega t+\theta)$，一般形式 $f(t)=\mathbf{K}e^{\mathbf{s}t}$，$\mathbf{s}=\sigma+j\omega$ 叫**复频率**：
  - $\sigma=\omega=0$ → 直流 $v=V_0$（$s=0$）；
  - $\omega=0$ → 指数 $v=V_0e^{\sigma t}$（$s=\sigma$）；
  - $\sigma=0$ → 正弦 $v=V_m\cos(\omega t+\theta)$（$s=\pm j\omega$，两个共轭复频率）；
  - 一般 → 衰减正弦（$s=\sigma\pm j\omega$）。

![[EEE103/Note/eee103_assets_stage/w1112_complex_freq.png|500]]
> ▲ 复频率的三种特例与一般形式

## 2. 拉普拉斯变换 / Laplace Transform

- **双边**：$F(s)=\int_{-\infty}^{\infty}e^{-st}f(t)\,dt$；**单边**（电路用，$t<0$ 无意义）：$F(s)=\int_{0^-}^{\infty}e^{-st}f(t)\,dt$；
- 记法 $F(s)=\mathcal{L}\{f(t)\}$；反变换 $f(t)=\mathcal{L}^{-1}\{F(s)\}$；
- 实际解题**几乎不用积分定义**，查**变换对表**即可。

### 2.1 变换对表（必背）Transform Pairs（含推导过程）

> 通用套路：代入定义式 $F(s)=\int_{0^-}^{\infty}e^{-st}f(t)\,dt$ 算积分。考试只要求**背结果**，这里给出过程方便理解。

| $f(t)$ | $F(s)$ | 推导过程（积分求法） |
|---|---|---|
| $u(t)$ 单位阶跃 | $\dfrac{1}{s}$ | $\int_0^{\infty}e^{-st}\cdot1\,dt=\Big[-\frac{e^{-st}}{s}\Big]_0^{\infty}=0-(-\frac{1}{s})=\frac{1}{s}$ |
| $\delta(t)$ 单位冲激 | $1$ | $\int_0^{\infty}e^{-st}\delta(t)\,dt=e^{-s\cdot0}=1$（冲激的筛选性质） |
| $\delta(t-t_0)$ | $e^{-st_0}$ | 同上，冲激在 $t_0$ 处取值：$e^{-st_0}$ |
| $e^{-\alpha t}u(t)$ | $\dfrac{1}{s+\alpha}$ | $\int_0^{\infty}e^{-(s+\alpha)t}\,dt=\Big[-\frac{e^{-(s+\alpha)t}}{s+\alpha}\Big]_0^{\infty}=\frac{1}{s+\alpha}$ |
| $t\,u(t)$ 斜坡 | $\dfrac{1}{s^2}$ | 分部积分：$\int te^{-st}dt=-\frac{te^{-st}}{s}\Big\rvert_0^{\infty}+\frac{1}{s}\int e^{-st}dt=0+\frac{1}{s}\cdot\frac{1}{s}=\frac{1}{s^2}$ |
| $te^{-\alpha t}u(t)$ | $\dfrac{1}{(s+\alpha)^2}$ | 同上，把 $s$ 换成 $s+\alpha$ |
| $\cos(\omega t)\,u(t)$ | $\dfrac{s}{s^2+\omega^2}$ | $\cos=\frac{e^{j\omega t}+e^{-j\omega t}}{2}$ → $\frac12\Big[\frac{1}{s-j\omega}+\frac{1}{s+j\omega}\Big]=\frac{s}{s^2+\omega^2}$ |
| $\sin(\omega t)\,u(t)$ | $\dfrac{\omega}{s^2+\omega^2}$ | $\sin=\frac{e^{j\omega t}-e^{-j\omega t}}{2j}$ → $\frac{1}{2j}\Big[\frac{1}{s-j\omega}-\frac{1}{s+j\omega}\Big]=\frac{\omega}{s^2+\omega^2}$ |

> 📌 **δ(t)（单位冲激 / unit impulse）是什么？**
> - 一个**理想化的"瞬间脉冲"**：宽度趋近 0、幅度趋近 ∞，但**面积（积分）= 1**：
>   $$\delta(t)=0\ (t\ne0),\qquad \int_{-\infty}^{\infty}\delta(t)\,dt=1,\qquad \int_{-\infty}^{\infty} f(t)\,\delta(t-t_0)\,dt=f(t_0)\ \text{（筛选性质 sifting）}$$
> - 它和阶跃函数互为"导数/积分"：$\delta(t)=\dfrac{du(t)}{dt}$、$u(t)=\int_{-\infty}^{t}\delta(\tau)\,d\tau$——这解释了变换对的自洽性：$\mathcal{L}\{u\}=1/s$、$\mathcal{L}\{\delta\}=1$（微分性质：$s\cdot\dfrac{1}{s}=1$ ✓）。
> - **电路意义**：模拟**瞬间事件**——雷击、静电放电（ESD）、极窄强脉冲；单位冲激**电流**在瞬间给电容充 **1 C 电荷**（$\int i\,dt=1$）→ 电容电压瞬间跳变 $\Delta v=1/C$。这正是例 12.1 里 $v_s=\delta(t)+u(t)$ 那种输入的含义。

**手算例题（跟着走一遍就明白"变换过程"了）**：

> **例 11.1**：$f(t)=2u(t)$。
> $F(s)=\int_0^{\infty}e^{-st}\cdot2\,dt=2\Big[-\dfrac{e^{-st}}{s}\Big]_0^{\infty}=2\Big(0-\big(-\frac{1}{s}\big)\Big)=\dfrac{2}{s}$ ✓（常数 2 提到积分外 → 线性性）
>
> **例 11.2**：$f(t)=2u(t-3)$。
> $F(s)=\int_3^{\infty}e^{-st}\cdot2\,dt=2\Big[-\dfrac{e^{-st}}{s}\Big]_3^{\infty}=2\Big(0+\dfrac{e^{-3s}}{s}\Big)=\dfrac{2}{s}e^{-3s}$ ✓
> 对比例 11.1：**延迟 3 秒 = 多乘一个 $e^{-3s}$**（时移性质）。
>
> **例（cos 手算）**：$f(t)=\cos(2t)u(t)$。
> $F(s)=\dfrac12\int_0^{\infty}\big[e^{-(s-j2)t}+e^{-(s+j2)t}\big]dt=\dfrac12\Big[\dfrac{1}{s-j2}+\dfrac{1}{s+j2}\Big]=\dfrac{s}{s^2+4}$ ✓（通分：$\frac{(s+j2)+(s-j2)}{2(s^2+4)}=\frac{s}{s^2+4}$）

### 2.2 变换性质 Theorems
- **线性**：$\mathcal{L}\{f_1+f_2\}=F_1+F_2$，$\mathcal{L}\{kv\}=kV(s)$；
- **时移**：$\mathcal{L}\{f(t-a)u(t-a)\}=e^{-as}F(s)$（延迟 $a$ 秒 → 乘 $e^{-as}$）；
- **微分**：$\mathcal{L}\{dv/dt\}=sV(s)-v(0^-)$；
- **积分**：$\mathcal{L}\{\int_{0^-}^t v\,dx\}=V(s)/s$；
- 卷积（了解）：$\mathcal{L}\{f_1*f_2\}=F_1F_2$。

![[EEE103/Note/eee103_assets_stage/w1112_lt_table.png|520]]
> ▲ 变换对与性质汇总表

> **例 11.3**：$tu(t)\to1/s^2$；$4\delta(t-2)-3tu(t)\to4e^{-2s}-3/s^2$；$(t-1)u(t-1)\to e^{-s}/s^2$；$\sin2t\,u(t)\to2/(s^2+4)$；$\cos100t\,u(t)\to s/(s^2+10000)$。
> **例 11.8**：矩形脉冲 $u(t-2)-u(t-5)\to(e^{-2s}-e^{-5s})/s$。

## 3. 反变换与部分分式 / Inverse Transform & Partial Fractions ⭐

- $V(s)=N(s)/D(s)$：$N(s)=0$ 的根 = **零点 zeros**；$D(s)=0$ 的根 = **极点 poles**；
- 用部分分式拆成表里有的项再反变换；**前提：分子次数 < 分母次数**（否则先**长除法**，如 $2(s+2)/s=2+4/s\to2\delta(t)+4u(t)$）。

### 3.1 不同实极点 Distinct real poles
$$\frac{1}{(s+\alpha)(s+\beta)}=\frac{A}{s+\alpha}+\frac{B}{s+\beta},\qquad A=\frac{1}{s+\beta}\bigg|_{s=-\alpha},\ B=\frac{1}{s+\alpha}\bigg|_{s=-\beta}$$
$$\mathcal{L}^{-1}\left\{\frac{1}{(s+\alpha)(s+\beta)}\right\}=\frac{1}{\beta-\alpha}\big(e^{-\alpha t}-e^{-\beta t}\big)u(t)$$

### 3.2 复极点 Complex poles
$$\mathcal{L}^{-1}\left\{\frac{1}{(s+1-j)(s+1+j)}\right\}=e^{-t}\sin t\,u(t)$$
（拆成共轭对 $\frac{1/2j}{s+1-j}-\frac{1/2j}{s+1+j}$，用欧拉公式合成衰减正弦。）

### 3.3 重极点 Repeated poles
$$\frac{N(s)}{(s-p)^n}=\frac{a_n}{(s-p)^n}+\frac{a_{n-1}}{(s-p)^{n-1}}+\cdots+\frac{a_1}{s-p},\qquad a_{n-k}=\frac{1}{k!}\frac{d^k}{ds^k}\Big[(s-p)^nV(s)\Big]\bigg|_{s=p}$$

![[EEE103/Note/eee103_assets_stage/w1112_partial_frac.png|520]]
> ▲ 部分分式（不同极点/重极点）公式

> **例 11.7**：$V(s)=\dfrac{2}{s(s+6)^2}=\dfrac{1/18}{s}-\dfrac{1/3}{(s+6)^2}-\dfrac{1/18}{s+6}\to v(t)=\dfrac{1}{18}\big[1-(1+6t)e^{-6t}\big]u(t)$。

## 4. R、L、C 的 s 域模型 ⭐

| 元件 | 时域 | s 域关系 | 阻抗（零初值） |
|---|---|---|---|
| R | $v=Ri$ | $V(s)=RI(s)$ | $Z(s)=R$ |
| L | $v=L\frac{di}{dt}$ | $V(s)=sLI(s)-Li(0^-)$ | $Z(s)=sL$ |
| C | $i=C\frac{dv}{dt}$ | $I(s)=sCV(s)-Cv(0^-)$ | $Z(s)=1/(sC)$ |

- **初值非零时**：L 等效为 $sL$ **串联电压源** $Li(0^-)$（或并联电流源 $i(0^-)/s$）；C 等效为 $1/sC$ **串联电压源** $v(0^-)/s$（或并联电流源 $Cv(0^-)$）。
- 讲义推荐：L 用**串联**形式（电流一致性）、C 用**并联**形式（电压一致性）较方便。

![[EEE103/Note/eee103_assets_stage/w1112_inductor_s.png|480]]
> ▲ 电感 s 域模型（串联电压源 / 并联电流源）

![[EEE103/Note/eee103_assets_stage/w1112_capacitor_s.png|480]]
> ▲ 电容 s 域模型（并联电流源 / 串联电压源）

## 5. s 域电路分析 / Circuit Analysis in the s-Domain ⭐

**两条等价路线**：
1. 时域列方程（含积分/微分）→ 逐项拉氏变换 → 解代数方程 → 反变换；
2. **直接把电路重画成 s 域**（元件换阻抗 + 初值源，源信号换 $V(s)$）→ 列方程解 → 反变换（**更快，推荐**）。

- KCL/KVL、节点/网孔、源变换、戴维南/诺顿、叠加**全部照用**（例 12.5 网孔、12.6 节点、12.7 诺顿、12.8 戴维南）。

> **例 11.6**（RC，零初值）：$v_s=2t\,u(t)\to V_s=2/s^2$；KCL：$\frac{V_s-V}{R}=C[sV-v(0^-)]\Rightarrow V(s)=\frac{4}{s^2(s+2)}=\frac{2}{s^2}-\frac{1}{s}+\frac{1}{s+2}\Rightarrow v(t)=\big[(2t-1)+e^{-2t}\big]u(t)$。
> **例 11.9**（RC 有初值 9 V）：$V(s)=\frac{1/s+RC\,v(0^-)}{1+sRC}=\frac{1}{s}+\frac{8}{s+4}\Rightarrow v(t)=\big[1+8e^{-4t}\big]u(t)$。
> **例 12.1**（RL，$v_s=\delta(t)+u(t)$）：$I(s)=\frac{5(s+1)}{s(s+20)}=\frac{0.25}{s}+\frac{4.75}{s+20}\Rightarrow i(t)=\big[0.25+4.75e^{-20t}\big]u(t)$。
> **例 12.2**（RL 有初值 $i(0^-)=1$ A，$v_s=3e^{-8t}u(t)$）：$V(s)=L[sI(s)-i(0^-)]$，部分分式得 $v(t)=\big[3.2e^{-8t}-1.2e^{-0.5t}\big]u(t)$ V。

## 6. 初值/终值定理 / IVT & FVT ⭐

$$\boxed{f(0^+)=\lim_{s\to\infty}sF(s)\quad(\text{IVT})}\qquad \boxed{f(\infty)=\lim_{s\to0}sF(s)\quad(\text{FVT})}$$

- 用途：不完整反变换，直接求 $t=0^+$ 与稳态终值；
- ⚠️ **FVT 适用条件**：$sF(s)$ 的极点不能在虚轴或右半平面（即极点实部必须 < 0，否则持续振荡/发散，终值不存在）。

![[EEE103/Note/eee103_assets_stage/w1112_ivt_fvt.png|480]]
> ▲ IVT/FVT 定理

> **例 12.4**：$F(s)=\dfrac{1}{s(s+2)}$ → IVT：$\lim_{s\to\infty}\frac{1}{s+2}=0$；FVT：$\lim_{s\to0}\frac{1}{s+2}=0.5$（对应 $f(t)=0.5(1-e^{-2t})u(t)$）。

## 7. 传递函数 / Transfer Function ⭐

- **定义**：频域中输出与输入之比：$H(s)=\dfrac{\text{Output}(s)}{\text{Input}(s)}=\dfrac{\text{Numerator}(s)}{\text{Denominator}(s)}$；
- 分子根 → **零点**，分母根 → **极点**；不同输出/输入组合有不同的 TF，但**分母相同**；
- 例（RC，输入 $V_{in}$、输出 $V_{out}$）：$H(s)=\dfrac{1/(sC)}{R+1/(sC)}=\dfrac{1}{1+sRC}=\dfrac{1/RC}{s+1/RC}$。

![[EEE103/Note/eee103_assets_stage/w1112_transfer.png|500]]
> ▲ RC 电路传递函数推导

### 7.1 用运放合成传递函数（必考题型）
- 反相运放（s 域）：$H(s)=\dfrac{V_{out}}{V_{in}}=-\dfrac{Z_f(s)}{Z_1(s)}$；同相：$H(s)=1+\dfrac{Z_f(s)}{Z_1(s)}$；
- **单极点**（反馈 R∥C）：$H(s)=-\dfrac{1/(R_1C_f)}{s+1/(R_fC_f)}$；
- **单零点**（输入 R∥C）：$H(s)=-R_fC_1\left(s+\dfrac{1}{R_1C_1}\right)$。

![[EEE103/Note/eee103_assets_stage/w1112_opamp_tf.png|520]]
> ▲ 运放合成极点/零点

> **例 12.9**：合成 $H(s)=\dfrac{10(s+2)}{s+5}$：
> ① 极点 −5：反馈 $R_{fA}=100k$、$C_{fA}=2\mu$（$1/(R_fC_f)=5$）；
> ② 零点 −2：输入 $R_{1B}=100k$、$C_{1B}=5\mu$（$1/(R_1C_1)=2$）；
> ③ 增益匹配：$R_{fB}=100k$、$R_{1A}=25k$ → 总增益 10。

### 7.2 应用：Wein-bridge 振荡器（了解）
正反馈网络 $V_i/V_o=\dfrac{sRC}{1+3sRC+s^2R^2C^2}$；$s=j\omega$ 时若 $\omega=1/(RC)$，$V_i/V_o=1/3\angle0^\circ$ → 同相放大器增益设 3（$R_f=2R_1$）即振荡，$f=\dfrac{1}{2\pi RC}$。

---

## 8. 易错点 / Common Mistakes

1. **换域时源信号要一起变**：$u(t)\to1/s$、$\delta(t)\to1$、$e^{-\alpha t}\to1/(s+\alpha)$、$\cos\omega t\to s/(s^2+\omega^2)$；
2. **初值处理**：$L\to sL$ 串 $Li(0^-)$（正极性沿电流方向）；$C\to 1/sC$ 并 $Cv(0^-)$；微分性质 $sV(s)-v(0^-)$ 的**减号**；
3. 部分分式前先检查**分子次数**（不满足先长除法）；重极点求系数用**求导公式**；
4. 反变换结果别忘乘 $u(t)$；复极点结果写成**衰减正弦**（$e^{-\alpha t}\sin\omega t$）形式；
5. FVT 只在**极点实部 < 0** 时可用；
6. 传递函数是 $V_{out}/V_{in}$ 的**比**，同一电路随输出选取不同而不同；
7. 运放 TF 公式 $H=-Z_f/Z_1$ 中 $Z_f$ 在分子、$Z_1$ 在分母——写反是高频错误。

---

## 9. 公式速查 / Formula Summary

$$F(s)=\int_{0^-}^{\infty}e^{-st}f(t)\,dt,\qquad f(t)=\mathbf{K}e^{\mathbf{s}t},\ \mathbf{s}=\sigma+j\omega$$
$$u(t)\leftrightarrow\frac{1}{s},\quad \delta(t)\leftrightarrow1,\quad e^{-\alpha t}u(t)\leftrightarrow\frac{1}{s+\alpha},\quad tu(t)\leftrightarrow\frac{1}{s^2}$$
$$\sin\omega t\,u(t)\leftrightarrow\frac{\omega}{s^2+\omega^2},\quad \cos\omega t\,u(t)\leftrightarrow\frac{s}{s^2+\omega^2}$$
$$f(t-a)u(t-a)\leftrightarrow e^{-as}F(s),\quad \frac{df}{dt}\leftrightarrow sF(s)-f(0^-),\quad \int f\,dt\leftrightarrow\frac{F(s)}{s}$$
$$Z_R=R,\quad Z_L(s)=sL,\quad Z_C(s)=\frac{1}{sC}$$
$$f(0^+)=\lim_{s\to\infty}sF(s),\qquad f(\infty)=\lim_{s\to0}sF(s)\ (\text{极点实部<0})$$
$$H(s)=\frac{V_{out}}{V_{in}}=-\frac{Z_f}{Z_1}\ (\text{反相}),\qquad 1+\frac{Z_f}{Z_1}\ (\text{同相})$$
