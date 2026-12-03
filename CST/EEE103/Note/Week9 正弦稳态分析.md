---
title: Week 9 正弦稳态分析
tags: [EEE103, Week9, 复习]
course: EEE103 Electrical Circuits
---

# Week 9 · 正弦稳态分析
# Sinusoidal Steady-State Analysis (AC)

> 对应讲义：`Lecture/EEE103-Week9.pdf` ｜ Part 3 开始：只关心**稳态正弦响应**，暂态（真实存在）不处理
> 教材：Engineering Circuit Analysis（McGraw Hill）Chapter 10 ｜ 考试需 Casio fx-82ES 计算器（复数运算）

---

## 1. 符号记法与响应 / Notations & Responses

### 1.1 完整响应两种拆法
- **工程口径**：瞬态 transient + 稳态 steady-state；
- **本课口径**：自然响应 natural + 强迫响应 forced（数学上对应齐次解 + 特解）。
- 本章**只分析稳态正弦响应**（transient 仍真实存在，但不处理）。

### 1.2 符号记法（必分清）
| 符号 | 含义 |
|---|---|
| $v$ | 任意变量 |
| $v(t)$ | **时域**电压信号 |
| $V_m$ | 幅值/峰值/RMS（视上下文） |
| $\mathbf{V}(j\omega)$ | **相量域**电压 |
| $v(s),\ V(s)$ | **s 域**（拉普拉斯域）电压 |
- ⚠️ $s$ 是拉普拉斯域的专用符号，不要拿来当未知变量。

## 2. 正弦波形 / Sinusoidal Waveforms

$$v(t)=V_m\sin(\omega t+\theta)$$

- $V_m$ 幅值（峰值）、$\omega$ 角频率、$\theta$ 相位；
- **周期 $T$**、频率 $f=1/T$；$$\omega=\frac{2\pi}{T}=2\pi f$$
- 两种画法：$v(\omega t)$ 对相位（一周 = $2\pi$ rad）或 $v(t)$ 对时间（一周 = $T$）。

![[EEE103/Note/eee103_assets_stage/w9_waveform.png|480]]
> ▲ 正弦波形与时域/相位两种画法

### 2.1 超前与滞后 Leading & Lagging
- $v_2 = V_m\sin(\omega t+\theta)$（$\theta>0$）**超前 lead** $v_1=V_m\sin(\omega t)$ 相位 $\theta$ rad；$v_1$ **滞后 lag** $v_2$。
- **判断技巧**：一个周期内**先到达峰值**的信号超前；相位差 = 两相位角相减。
- 相位相同 → **in phase**；不同 → **out of phase**（不同频率的两波不能比较相位）。

![[EEE103/Note/eee103_assets_stage/w9_lead_lag.png|480]]
> ▲ 超前/滞后定义

### 2.2 sin ↔ cos 转换（必背）
$$-\sin(\omega t)=\sin(\omega t\pm180^\circ)\qquad -\cos(\omega t)=\cos(\omega t\pm180^\circ)$$
$$\cos(\omega t+90^\circ)=-\sin(\omega t)\qquad \sin(\omega t+90^\circ)=\cos(\omega t)$$

> **例 9.1**：$v_1=10\cos(100\pi t-30^\circ)$，$i_1=4\cos(100\pi t-45^\circ)$ → $v_1$ leads $i_1$ by $-30-(-45)=15^\circ$。
> $i_2=3\sin(100\pi t+60^\circ)=3\cos(100\pi t-30^\circ)$ → $i_1$ lags $i_2$ by $15^\circ$。

## 3. 正弦激励的稳态响应 / Forced Response to AC

- 对 RL 电路施加 $V_m\sin(\omega t)$，稳态电流也是同频正弦、相位滞后：
$$i(t)\propto V_m,\qquad i(t)\text{ 的幅值与相位都取决于电路参数和源频率}$$
- **电阻 R**：对 AC/DC 电流的"阻碍"；**感抗 $\omega L$**（inductive reactance）：电感对 **AC** 的阻碍（与频率成正比）。
- 求稳态响应：可先求戴维南等效 + 稳态电流公式（完整过程见下方例 9.2 详解）。

### 3.1 例 9.2 详解（求 RL 稳态电流的完整过程）⭐

**电路**：$v_s(t)=10\cos(1000t)$ V，$R_1=25\,\Omega$，$R_2=100\,\Omega$，$L=30$ mH，求稳态 $i_L(t)$。

![[EEE103/Note/eee103_assets_stage/w9_ex92_circuit.png|520]]
> ▲ 例 9.2 原电路（求电感电流 → 对电感两端做戴维南等效）

**Step 1 · 戴维南等效（从电感两端 A–B 看进去）**：
- 开路电压（分压）：
$$v_{oc}=v_{Th}=v_s\cdot\frac{R_2}{R_1+R_2}=10\cos(1000t)\times\frac{100}{25+100}=8\cos(1000t)\ \text{V}$$
- 等效电阻（独立电压源置零 = 短路）：
$$R_{Th}=R_1\parallel R_2=\frac{25\times100}{25+100}=20\ \Omega$$

![[EEE103/Note/eee103_assets_stage/w9_ex92_thevenin.png|520]]
> ▲ 戴维南等效电路（$v_{Th}=8\cos1000t$、$R_{Th}=20\,\Omega$ 串 $L=30$ mH）

**Step 2 · RL 串联电路的稳态电流公式**（讲义 p21–23 推导结论）：
$$i_{ss}(t)=\frac{V_m}{\sqrt{R^2+\omega^2L^2}}\cos\big(\omega t-\phi\big),\qquad \phi=\tan^{-1}\frac{\omega L}{R}$$

**Step 3 · 代入数值**：
- $\omega=1000$ rad/s → $\omega L=1000\times0.03=30\ \Omega$；
- $|Z|=\sqrt{R^2+(\omega L)^2}=\sqrt{20^2+30^2}=\sqrt{1300}\approx36.06\ \Omega$；
- 幅值 $I_m=\dfrac{V_m}{|Z|}=\dfrac{8}{\sqrt{1300}}\approx0.222$ A；
- 相位 $\phi=\tan^{-1}\dfrac{30}{20}=\tan^{-1}1.5\approx56.3^\circ$（**感性 → 电流滞后电压**）；

$$\boxed{i_L(t)\approx0.222\cos(1000t-56.3^\circ)\ \text{A}}$$

**Step 4 · 相量法验算**（与 Step 2 等价，更快）：
$$\mathbf{V}=8\angle0^\circ,\qquad \mathbf{Z}=20+j30=36.06\angle56.31^\circ$$
$$\mathbf{I}=\frac{\mathbf{V}}{\mathbf{Z}}=\frac{8\angle0^\circ}{36.06\angle56.31^\circ}=0.222\angle-56.31^\circ\ \text{A}\ \Rightarrow\ i_L(t)=0.222\cos(1000t-56.31^\circ)\ \text{A}$$

## 4. 复数激励与相量 / Complex Forcing Function & Phasors ⭐

### 4.1 复数激励（为什么能这么干）
- 欧拉恒等式：$e^{j\theta}=\cos\theta+j\sin\theta$；
- $V_m e^{j(\omega t+\theta)}=V_m\cos(\omega t+\theta)+j\,V_m\sin(\omega t+\theta)$（实源 + 虚源）→ 线性电路按**叠加**分别求响应，最后**取实部**。

### 4.2 相量表示 Phasor
- 所有稳态电压/电流都含公共因子 $e^{j\omega t}$，可消去 → 只留复常数：
$$\mathbf{V}=V_m e^{j\theta}=V_m\angle\theta \qquad\text{(粗体 = 相量)}$$
- **相量 → 时域（怎么还原）**：给相量 $\mathbf{V}=V_m\angle\theta$，还原时域只需把它"装回" $e^{j\omega t}$ 再取实部：
$$v(t)=\operatorname{Re}\big\{V_me^{j\theta}\,e^{j\omega t}\big\}=V_m\cos(\omega t+\theta)$$
  - 例：$\mathbf{V}=20\angle30^\circ$ → $v(t)=20\cos(\omega t+30^\circ)$ V（写成 $20\sin(\omega t+30^\circ)$ 也**可以——sin/cos 均可，除非题目指定**）。
  - 相量只携带两个信息：**幅值 $V_m$ 和相位 $\theta$**。

- **为什么 $\omega$ 不能从相量读出？** 相量是把**所有量共有的因子 $e^{j\omega t}$ 约掉**后留下的"快照"——它只描述"在这个频率下幅值和相位是多少"，频率本身是被约掉的公共量。所以同一个相量 $20\angle30^\circ$：源若是 50 Hz → $20\cos(2\pi\,50t+30^\circ)$；源若是 1000 rad/s → $20\cos(1000t+30^\circ)$。**$\omega$ 必须由题目给出的源决定**（后面的阻抗 $j\omega L$、$1/j\omega C$ 也都要用这个 $\omega$ 算）。

- **为什么时域微积分方程变成代数方程？** 正弦稳态下：**对时间求导 = 乘 $j\omega$，积分 = 除以 $j\omega$**：
$$\frac{d}{dt}e^{j\omega t}=j\omega\,e^{j\omega t}\qquad\Rightarrow\qquad \frac{dv}{dt}\ \longleftrightarrow\ j\omega\,\mathbf{V}$$
  - 例（RL 串联）：时域 KVL 是微分方程 $v_s=Ri+L\dfrac{di}{dt}$；相量域变成 $\mathbf{V}_s=R\mathbf{I}+j\omega L\,\mathbf{I}=(R+j\omega L)\mathbf{I}$ —— 一次**复数除法**就解出 $\mathbf{I}$。
  - 因此 **KCL/KVL、串并联阻抗、节点/网孔、叠加、源变换、戴维南/诺顿全部照用**——只是把电阻换成复阻抗、加减乘除换成复数运算。

### 4.3 R、L、C 的相量关系（核心）
| 元件 | 时域 | 相量域 | 阻抗 Impedance |
|---|---|---|---|
| R | $v=Ri$ | $\mathbf{V}=R\mathbf{I}$ | $Z_R=R$ |
| L | $v=L\frac{di}{dt}$ | $\mathbf{V}=j\omega L\,\mathbf{I}$ | $Z_L=j\omega L$ |
| C | $i=C\frac{dv}{dt}$ | $\mathbf{V}=\frac{1}{j\omega C}\mathbf{I}$ | $Z_C=\frac{1}{j\omega C}=-\frac{j}{\omega C}$ |

> 💡 **"V_R 同相、V_L 超前 90°、V_C 滞后 90°"是默认性质还是阻抗决定的？——两者是同一件事。**
> 这是 R/L/C 元件的**固有相移性质**，可直接由时域微分关系推出（以正弦电流 $i=I_m\cos\omega t$ 为例）：
> - **R**：$v=Ri$——电压与电流**逐点成比例**，无相移 → **同相**（$Z_R=R$ 是实数，不旋转）；
> - **L**：$\dfrac{di}{dt}=-\omega I_m\sin\omega t=\omega I_m\cos(\omega t+90^\circ)$ → $v_L=L\dfrac{di}{dt}$ **超前电流 90°**；
> - **C**：对 $v=V_m\cos\omega t$，$i_C=C\dfrac{dv}{dt}=\omega CV_m\cos(\omega t+90^\circ)$ → 电流超前电压 90°，即**电压滞后电流 90°**。
> 而阻抗里的 $j$ 就是"旋转 90°"的数学记号：$j=e^{+j90^\circ}$（$Z_L=j\omega L$ = 幅值 $\omega L$ 且相位 +90°）、$-j=e^{-j90^\circ}$（$Z_C$ = 幅值 $1/\omega C$ 且相位 −90°）。所以**"阻抗表"和"默认相移"互为等价写法**——记住 $Z_L=j\omega L$、$Z_C=1/(j\omega C)$ 就自动包含了这三个相移，不是额外的规定。

![[EEE103/Note/eee103_assets_stage/w9_rlc_phasors.png|520]]
> ▲ R/L/C 的相量电压电流关系

### 4.4 阻抗与导纳 Impedance & Admittance
- **阻抗** $Z=R+jX$：$R$ 电阻、$X$ **电抗 reactance** [Ω]；$Z=\mathbf{V}/\mathbf{I}$——相量域的"电阻"，串并联同电阻规则；
- **导纳** $Y=G+jB=1/Z$：$G$ **电导 conductance**、$B$ **电纳 susceptance** [S]（西门子，$1\ \mathrm{S}=1/\Omega$）。

**电抗 reactance 是什么？**（阻抗的**虚部**）
- 电抗 = 电感/电容对**交流**的"阻碍"，与电阻的区别：**电阻耗能（发热），电抗不耗能**——能量在源与元件之间来回储存/释放（Week 10 会看到 $P_L=P_C=0$，电抗只贡献无功功率）。
- **感抗 inductive reactance**：$X_L=\omega L$（**正**）——频率越高阻碍越大（$\omega\to\infty$ 相当于开路；直流 $\omega=0$ → $X_L=0$，短路）；
- **容抗 capacitive reactance**：$X_C=-\dfrac{1}{\omega C}$（**负**）——频率越高阻碍越小（$\omega\to\infty$ 相当于短路；直流相当于开路）。
- 阻抗角 $\phi=\tan^{-1}(X/R)$：$X>0$（感性）电压超前电流；$X<0$（容性）电压滞后电流。

**电纳 susceptance 是什么？**（导纳的**虚部**）
- 导纳 $Y=1/Z$ 是"相量域的电导"，并联时**直接相加**（$Y=Y_1+Y_2$，就像串联阻抗直接相加）；
- $G=\operatorname{Re}\{Y\}$（直流电导概念的推广），$B=\operatorname{Im}\{Y\}$。
- ⚠️ **$B\neq1/X$**！复数的倒数要整体算：$Y=\dfrac{1}{R+jX}=\dfrac{R-jX}{R^2+X^2}\ \Rightarrow\ G=\dfrac{R}{R^2+X^2},\ B=\dfrac{-X}{R^2+X^2}$；只有**纯电抗**（$R=0$）时才有 $B=-1/X$。

| 元件 | 阻抗 $Z$ | 电抗 $X$ | 导纳 $Y$ | 电纳 $B$ |
|---|---|---|---|---|
| R | $R$ | 0 | $G=1/R$ | 0 |
| L | $j\omega L$ | $+\omega L$ | $\dfrac{1}{j\omega L}=-\dfrac{j}{\omega L}$ | $-\dfrac{1}{\omega L}$ |
| C | $\dfrac{1}{j\omega C}=-\dfrac{j}{\omega C}$ | $-\dfrac{1}{\omega C}$ | $j\omega C$ | $+\omega C$ |

- 记忆：**电抗 = 阻抗虚部（Ω）；电纳 = 导纳虚部（S）**；电感"感抗正、电纳负"，电容正好相反。

> 📌 **电抗什么时候相加？（串联才加，并联加的是电纳！）**
> - **串联**：阻抗直接相加 → **电抗相加**（带符号，容抗为负所以实际是相减）：
>   $$X_{总}=X_L+X_C=\omega L+\left(-\frac{1}{\omega C}\right)=\omega L-\frac{1}{\omega C}$$
> - **并联**：导纳直接相加 → **电纳相加**（**不是电抗相加！**）：
>   $$B_{总}=B_L+B_C=\left(-\frac{1}{\omega L}\right)+\omega C,\qquad X_{总}=\operatorname{Im}\left\{\frac{1}{Y_{总}}\right\}$$
> - ❌ **反例**（例 B 并联 RLC，$\omega=1000$）：$X_L=20\,\Omega$、$|X_C|=10\,\Omega$——若按"相减"得 $+10\,\Omega$ 就错了：实际 $Y=0.02+j0.05$ S → $Z=1/Y=6.90-j17.24\ \Omega$，总电抗是 **$-17.24\ \Omega$**。并联必须先算总导纳再取倒数。

![[EEE103/Note/eee103_assets_stage/w9_impedance.png|520]]
> ▲ 阻抗/导纳定义与元件阻抗表

> **例 9.4**（求 $Z_{eq}$，$\omega=5$ rad/s）：$Z_L=j\omega L=j10\,\Omega$、$Z_C=1/(j\omega C)=-j20\,\Omega$ → 串并联化简得 $Z_{AB}$（用计算器做复数运算）。

![[EEE103/Note/eee103_assets_stage/w9_zeq_example.png|500]]
> ▲ 例 9.4 等效阻抗电路

## 5. 相量域电路分析 / Circuit Analysis with Phasors

- **全部技巧照用**：KCL/KVL、节点/网孔、叠加、源变换、戴维南/诺顿——只是把微分方程换成复数代数。
- 例 9.5：节点分析求 $\mathbf{V}_1,\mathbf{V}_2$（KCL 用导纳/阻抗写出，计算器解 2×2 复数方程）；若给 $\omega$ 再还原成时域（**同频**）。
- 例 9.6：叠加 + 相量图。

## 6. 相量图 Phasor Diagram

- 相量图 = 复平面上画出各相量电压/电流的关系（如 $\mathbf{V}_1=6+j8$）。

![[EEE103/Note/eee103_assets_stage/w9_phasor_diagram.png|480]]
> ▲ 相量图示例（$\mathbf{V}_1=6+j8$）

### 6.1 参考相量怎么选
- **串联 RLC**：已知源电压 → 以 $\mathbf{V}_s$ 为参考；未知 → 以 **I** 为参考（画图时可取幅值 1，其余按比例）；
- **并联 RLC**：已知源电流 → 以 $\mathbf{I}_s$ 为参考；否则以 **V** 为参考。

![[EEE103/Note/eee103_assets_stage/w9_series_rlc.png|480]]
> ▲ 串联 RLC 相量图（Vs 为参考）

### 6.2 例题：参考相量的选择（串联 vs 并联）⭐

**例 A · 串联 RLC（源电压已知 → 以 $\mathbf{V}_s$ 为参考）**

电路：$R=20\,\Omega$、$L=30$ mH、$C=200\,\mu$F，$v_s(t)=10\cos(1000t)$ V。求各相量并画相量图。

1. **选参考**：$v_s$ 已知 → $\mathbf{V}_s=10\angle0^\circ$（画在实轴正方向）；
2. **算阻抗**（$\omega=1000$）：$Z_L=j30$、$Z_C=-j5$ → $Z=20+j25=32.02\angle51.34^\circ\ \Omega$；
3. **求公共量**（串联的公共量是**电流**）：$\mathbf{I}=\dfrac{\mathbf{V}_s}{Z}=\dfrac{10\angle0^\circ}{32.02\angle51.34^\circ}=0.312\angle-51.34^\circ$ A（负角 = 电流滞后，感性）；
4. **各元件电压**（串联元件电压**以 I 为基准**：$V_R$ 同相、$V_L$ 超前 90°、$V_C$ 滞后 90°）：
   - $\mathbf{V}_R=R\mathbf{I}=6.25\angle-51.34^\circ$ V
   - $\mathbf{V}_L=j\omega L\,\mathbf{I}=30\angle90^\circ\times0.312\angle-51.34^\circ=9.37\angle38.66^\circ$ V
   - $\mathbf{V}_C=\dfrac{\mathbf{I}}{j\omega C}=5\angle-90^\circ\times0.312\angle-51.34^\circ=1.56\angle-141.34^\circ$ V
5. **画图**：先画参考 $\mathbf{V}_s$（0°）→ $\mathbf{I}$（−51.34°）→ $\mathbf{V}_R$ 与 $\mathbf{I}$ 平行、$\mathbf{V}_L$ 垂直超前、$\mathbf{V}_C$ 垂直滞后——三者向量和回到 $\mathbf{V}_s$（KVL ✓）。

| 相量 | 幅值 | 相位角（以 $\mathbf{V}_s=0^\circ$ 为参考） |
|---|---|---|
| $\mathbf{V}_s$ | 10 V | 0° |
| $\mathbf{I}$ | 0.312 A | −51.34° |
| $\mathbf{V}_R$ | 6.25 V | −51.34°（与 I 同相） |
| $\mathbf{V}_L$ | 9.37 V | +38.66°（超前 I 90°） |
| $\mathbf{V}_C$ | 1.56 V | −141.34°（滞后 I 90°） |

**例 A′ · 串联 RLC（源电压未知 → 以 $\mathbf{I}$ 为参考）**
- 串联电流处处相同：若 $\mathbf{V}_s$ 未知，取 $\mathbf{I}=1\angle0^\circ$ 画示意图——
  $V_R$ 与 I 同方向（长 $R$）、$V_L$ 逆时针转 90°（长 $\omega L$）、$V_C$ 顺时针转 90°（长 $1/\omega C$）、$\mathbf{V}_s=\mathbf{V}_R+\mathbf{V}_L+\mathbf{V}_C$（向量和）。

**例 B · 并联 RLC（源电流已知 → 以 $\mathbf{I}_s$ 为参考）**

电路：$R=50\,\Omega$、$L=20$ mH、$C=100\,\mu$F，$i_s(t)=2\cos(1000t)$ A。求各相量并画相量图。

1. **选参考**：$i_s$ 已知 → $\mathbf{I}_s=2\angle0^\circ$；
2. **算导纳**（并联**用导纳直接相加**，$\omega=1000$）：$Y=\dfrac{1}{R}+\dfrac{1}{j\omega L}+j\omega C=0.02-j0.05+j0.10=0.02+j0.05=0.0539\angle68.2^\circ$ S；

> 🔎 **验算（用 $Y=1/Z$ 算，结果一致）**：先算总并联阻抗 $Z=R\parallel j\omega L\parallel\dfrac{1}{j\omega C}=50\parallel j20\parallel(-j10)=6.90-j17.24\ \Omega$，再取倒数 $Y=\dfrac{1}{Z}=\dfrac{1}{6.90-j17.24}=0.02+j0.05$ S ✓——**$Y=1/Z$ 是定义，两条路永远等价**；并联时 $1/Z=1/Z_1+1/Z_2+1/Z_3$（各项先取倒数再相加），**不是** $1/(Z_1+Z_2+Z_3)$。
3. **求公共量**（并联的公共量是**电压**）：$\mathbf{V}=\dfrac{\mathbf{I}_s}{Y}=\dfrac{2\angle0^\circ}{0.0539\angle68.2^\circ}=37.1\angle-68.2^\circ$ V；
4. **各支路电流**（并联支路电流**以 V 为基准**：$I_R$ 同相、$I_C$ 超前 90°、$I_L$ 滞后 90°）：
   - $\mathbf{I}_R=\mathbf{V}/R=0.743\angle-68.2^\circ$ A
   - $\mathbf{I}_L=\dfrac{\mathbf{V}}{j\omega L}=\dfrac{37.1\angle-68.2^\circ}{20\angle90^\circ}=1.86\angle-158.2^\circ$ A
   - $\mathbf{I}_C=j\omega C\,\mathbf{V}=0.1\angle90^\circ\times37.1\angle-68.2^\circ=3.71\angle21.8^\circ$ A
5. **画图**：先画 $\mathbf{I}_s$（0°）→ $\mathbf{V}$（−68.2°）→ $\mathbf{I}_R$ 与 $\mathbf{V}$ 平行、$\mathbf{I}_C$ 垂直超前、$\mathbf{I}_L$ 垂直滞后——三者向量和回到 $\mathbf{I}_s$（KCL ✓）。

| 相量 | 幅值 | 相位角（以 $\mathbf{I}_s=0^\circ$ 为参考） |
|---|---|---|
| $\mathbf{I}_s$ | 2 A | 0° |
| $\mathbf{V}$ | 37.1 V | −68.2° |
| $\mathbf{I}_R$ | 0.743 A | −68.2°（与 V 同相） |
| $\mathbf{I}_L$ | 1.86 A | −158.2°（滞后 V 90°） |
| $\mathbf{I}_C$ | 3.71 A | +21.8°（超前 V 90°） |

**例 B′ · 并联 RLC（源电流未知 → 以 $\mathbf{V}$ 为参考）**
- 并联电压处处相同：若 $\mathbf{I}_s$ 未知，取 $\mathbf{V}=1\angle0^\circ$ 画示意图——
  $I_R$ 与 V 同方向（长 $1/R$）、$I_C$ 逆时针转 90°（长 $\omega C$）、$I_L$ 顺时针转 90°（长 $1/\omega L$）、$\mathbf{I}_s=\mathbf{I}_R+\mathbf{I}_L+\mathbf{I}_C$（向量和）。

> 💡 **选择规律**：**谁已知就用谁当参考**；源未知时，用**公共量**当参考——串联的公共量是电流 I、并联的公共量是电压 V（画示意图时可取幅值 1，其余长度按比例缩放）。

---

## 7. 易错点 / Common Mistakes

1. 相位比较前先**统一 sin/cos**（用 2.2 转换），且两波必须**同频**；
2. 相量不写 $e^{j\omega t}$；相量 → 时域时**乘回 $\cos(\omega t+\theta)$** 并注意 $\omega$ 由题意给；
3. $Z_C$ 是 **$-j/(\omega C)$**（负虚部），符号别丢；$Z_L=j\omega L$（正虚部）；
4. 阻抗串并联用**复数**运算，别当实数电阻直接算；
5. 超前/滞后："先到峰值者超前"；相位差 = 被比较者减参考者，正负号对应 lead/lag；
6. 计算器角度模式（DEG/RAD）与 $\pi$ 换算要一致。

---

## 8. 公式速查 / Formula Summary

$$\omega=2\pi f=\frac{2\pi}{T},\qquad \mathbf{V}=V_m\angle\theta,\qquad v(t)=V_m\cos(\omega t+\theta)$$
$$Z_R=R,\qquad Z_L=j\omega L,\qquad Z_C=\frac{1}{j\omega C}=-\frac{j}{\omega C}$$
$$Z=R+jX,\qquad Y=\frac{1}{Z}=G+jB,\qquad e^{j\theta}=\cos\theta+j\sin\theta$$
$$\cos(\omega t+90^\circ)=-\sin(\omega t),\qquad \sin(\omega t+90^\circ)=\cos(\omega t)$$
