---
title: Week 10 交流电路功率分析
tags: [EEE103, Week10, 复习]
course: EEE103 Electrical Circuits
---

# Week 10 · 交流电路功率分析
# AC Circuit Power Analysis

> 对应讲义：`Lecture/EEE103-Week10.pdf` ｜ 教材：Engineering Circuit Analysis Chapter 11
> 关键词：瞬时功率、平均功率、最大功率传输、RMS、视在功率/功率因数、复功率

---

## 1. 瞬时功率 / Instantaneous Power

$$p(t)=v(t)\,i(t)$$

- **R**：$p_R=Ri_R^2=v_R^2/R$（恒 ≥ 0，一直消耗）；
- **L**：$p_L=Li_L\frac{di_L}{dt}$；**C**：$p_C=Cv_C\frac{dv_C}{dt}$（可正可负——储能与释能）；
- **功率守恒**：$p_{source}=p_R+p_L$。

## 2. 平均功率 / Average Power ⭐

- 定义（任意区间 $t_1\sim t_2$，周期信号取一个周期 $T$）：
$$P=\frac{1}{t_2-t_1}\int_{t_1}^{t_2}p(t)\,dt \qquad(\text{周期: } P=\frac{1}{T}\int_{t_1}^{t_1+T}p(t)\,dt)$$

### 2.1 正弦稳态的平均功率（核心公式）
$v(t)=V_m\cos(\omega t+\theta)$、$i(t)=I_m\cos(\omega t+\phi)$ 时：
$$p(t)=\frac{V_mI_m}{2}\cos(\theta-\phi)+\frac{V_mI_m}{2}\cos(2\omega t+\theta+\phi)$$

- 第一项 = **常数** → 平均功率；第二项以 **2ω** 振荡、平均为零（"来回振荡的功率"，不是有功）。

$$\boxed{P=\tfrac12 V_mI_m\cos(\theta-\phi)=\tfrac12\operatorname{Re}\{\mathbf{V}\mathbf{I}^*\}=V_{eff}I_{eff}\cos(\theta-\phi)}$$

其中 $\mathbf{V}\mathbf{I}^*=V_me^{j\theta}\cdot I_me^{-j\phi}=V_mI_me^{j(\theta-\phi)}$。

![[EEE103/Note/eee103_assets_stage/w10_avg_power.png|520]]
> ▲ 正弦稳态平均功率推导与例题（p=2+4cos(πt/6−60°) W）

### 2.2 各元件的平均功率（必背）
| 元件 | 相位差 $\theta-\phi$（**电压相位 − 电流相位**） | 平均功率 |
|---|---|---|
| **R** | $0^\circ$ | $P_R=\tfrac12 I_m^2R=\dfrac{V_m^2}{2R}$ |
| **L** | $+90^\circ$（电压**超前**电流） | $P_L=0$ |
| **C** | $-90^\circ$（电压**滞后**电流） | $P_C=0$ |

- **纯电抗元件平均功率为零**：只有电阻消耗平均功率。

> 🔗 **这里和 5 节 lagging/leading 的关系（不矛盾！）**：
> - 2.2 的 $\theta-\phi=+90^\circ$（L）说的是"**电压相对电流**"：电压超前电流 90°；
> - 5 节的 lagging/leading 说的是"**电流相对电压**"：电流滞后电压 = **lagging**（感性）。
> - "电压超前电流" ⟺ "电流滞后电压"——**同一事实的两面**。所以：L 在 2.2 是 $+90^\circ$、在 5 节是 lagging；C 是 $-90^\circ$、leading。符号正好相反只是因为**换了个参考对象**（谁相对谁）。

![[EEE103/Note/eee103_assets_stage/w10_rlc_power.png|500]]
> ▲ R/L/C 平均功率对照

> **例 10.1**：$Z_L=8-j11\,\Omega$、$I=5e^{j20^\circ}$ A → 只有 8 Ω 消耗：$P=\tfrac12(5)^2(8)=100$ W。
> **例 10.2**：$V_{load}=10\angle20^\circ$ V、$Z=3-j4$ Ω → $I=2\angle73.13^\circ$ A → $P=\tfrac12(2)^2(3)=6$ W。
> **例 10.3**：网孔分析求两源回路电流 → $P_{2\Omega}=\tfrac12|I_1-I_2|^2(2)=25$ W；两源功率用 $\tfrac12 V_mI_m\cos(\theta_v-\theta_i)$ 分别算（注意方向：吸收/供出正负号）。

## 3. 最大功率传输 / Maximum Power Transfer ⭐

- 戴维南等效（$\mathbf{V}_{Th}$、$Z_{Th}=R_{Th}+jX_{Th}$）接负载 $Z_L=R_L+jX_L$，负载获得最大平均功率 **当且仅当负载阻抗 = 戴维南阻抗的共轭**：
$$\boxed{Z_L=Z_{Th}^*}\qquad\Longleftrightarrow\qquad R_L=R_{Th},\quad X_L=-X_{Th}$$
- 推导**不要求**（结论必须会用）；直觉：先让 $X_L=-X_{Th}$ 抵消电抗，再 $R_L=R_{Th}$。

![[EEE103/Note/eee103_assets_stage/w10_mpt.png|500]]
> ▲ AC 最大功率传输条件

> **例 10.4**：$3\cos(100t-3^\circ)$ V、500 Ω、0.03 H（$j\omega L=j3$ Ω）→ $Z_{Th}=500+j3$ → $Z_L=\mathbf{500-j3\,\Omega}$。

## 4. 有效值（RMS）/ Effective Values ⭐

- **定义**：周期电压与某直流电压在相同电阻上产生相同功率时，称二者同样"有效"：
$$I_{eff}=\sqrt{\frac{1}{T}\int_0^T i^2\,dt}$$
- **正弦**：$I_{eff}=I_m/\sqrt2\approx0.7071\,I_m$，同理 $V_{eff}=V_m/\sqrt2$；
- 市电 220 V/230 V/120 V 都是 **RMS 值**；
- 平均功率：$P=\tfrac12 I_m^2R=I_{eff}^2R=V_{eff}^2/R=V_{eff}I_{eff}\cos(\theta-\phi)$；
- **多频信号**：各频率分量功率直接相加：
$$I_{eff}=\sqrt{I_{1eff}^2+I_{2eff}^2+\cdots},\qquad P=\big(I_{1eff}^2+I_{2eff}^2+\cdots\big)R$$
> 例：$v=2\sqrt2\cos(2\pi50t)+\sqrt2\cos(2\pi150t)$，$R=10$ Ω → $I_{50}=0.2$、$I_{150}=0.1$ → $I_{eff}=\sqrt{0.2^2+0.1^2}=0.224$ A rms，$P=(0.04+0.01)(10)=0.5$ W。

## 5. 视在功率与功率因数 / Apparent Power & Power Factor

- **视在功率**：$S=V_{eff}I_{eff}$ [**VA**]；
- **功率因数**：$PF=\cos(\theta-\phi)=P/S$，$(\theta-\phi)$ 叫功率因数角；
- 特例：纯 R → $PF=1$（unity）；纯 L → $PF=0$（lagging）；纯 C → $PF=0$（leading）；一般 $0\le PF\le1$；
- ⚠️ PF 本身不区分超前/滞后 → **感性负载 lagging PF（电流滞后电压）、容性负载 leading PF**。

![[EEE103/Note/eee103_assets_stage/w10_pf.png|500]]
> ▲ 视在功率与功率因数定义

## 6. 复功率 / Complex Power ⭐

$$\boxed{\mathbf{S}=P+jQ=\mathbf{V}_{eff}\mathbf{I}_{eff}^*=V_{eff}I_{eff}\,e^{j(\theta-\phi)}}$$

- **平均（有功）功率**：$P=V_{eff}I_{eff}\cos(\theta-\phi)$ [W]；
- **无功功率**：$Q=V_{eff}I_{eff}\sin(\theta-\phi)$ [VAR]——源与电抗元件之间"来回流动"的能量；
- **视在功率**：$|\mathbf{S}|=S=\sqrt{P^2+Q^2}=V_{eff}I_{eff}$ [VA]；
- **功率三角形**：$\mathbf{S}=P+jQ$，$PF=P/S=\cos\theta_{pf}$；
- **守恒**：$\mathbf{S}=\mathbf{S}_1+\mathbf{S}_2+\cdots$（复功率可相加）。

![[EEE103/Note/eee103_assets_stage/w10_complex_power.png|520]]
> ▲ 复功率定义与功率三角形

![[EEE103/Note/eee103_assets_stage/w10_power_table.png|520]]
> ▲ 功率量总表（P/Q/S/|S| 符号、公式、单位）

> **例 10.5**：$I=12\angle-53.1^\circ$ Arms → 源 $\mathbf{S}_s=432+j576$ VA；$Z_1=2-j$：$\mathbf{S}_1=|I|^2Z_1^*=288-j144$ VA；$Z_2=1+j5$：$\mathbf{S}_2=144+j720$ VA；$PF=\cos(0-(-53.1^\circ))=0.6$。

### 6.1 无功功率的另一种理解
把 $\mathbf{I}_{eff}$ 分解为与 $\mathbf{V}_{eff}$ **同相**分量和**正交（90°）**分量：同相分量 → 有功 P；正交分量 → 无功 Q。

## 7. 功率因数校正 / Power Factor Correction ⭐

> **例 10.6**：50 kW 电机 PF=0.8（滞后），230 Vrms 60 Hz，想把 PF 提到 0.95（滞后）。
> ① $S_1=50k/0.8=62.5$ kVA，$Q_1=\sqrt{S_1^2-P_1^2}=37.5$ kVar；
> ② 目标 $S=50k/0.95=52.63$ kVA，$Q=\sqrt{S^2-P^2}=16.43$ kVar；
> ③ 补偿器件不发有功（$P_2=0$）：$Q_2=Q-Q_1=-21.07$ kVar（**负 = 电容**）；
> ④ **由 $\mathbf{S}_2$ 求补偿电流 $\mathbf{I}_2$**（关键中间步，注意复功率公式里是**电流的共轭** $\mathbf{S}=\mathbf{V}\mathbf{I}^*$）：
> $$\mathbf{S}_2=P_2+jQ_2=-j21070\ \text{VA},\qquad \mathbf{I}_2^*=\frac{\mathbf{S}_2}{\mathbf{V}}=\frac{-j21070}{230\angle0^\circ}=-j91.6\ \text{A}\ \Rightarrow\ \mathbf{I}_2=\left(\mathbf{I}_2^*\right)^*=j91.6\ \text{A}$$
> ⑤ **由 V、I₂ 求补偿阻抗**：$Z_2=\dfrac{\mathbf{V}}{\mathbf{I}_2}=\dfrac{230\angle0^\circ}{j91.6}=-j2.51\,\Omega$（负电抗 = 电容）
> ⑥ **算电容值**：$X_C=-\dfrac{1}{2\pi fC}=-2.51\ \Rightarrow\ C=\dfrac{1}{2\pi f\,|X|}=\dfrac{1}{2\pi(60)(2.51)}=1.057$ mF。
> （等价的免 I₂ 捷径：$Z_2=\dfrac{V^2}{\mathbf{S}_2^*}=\dfrac{230^2}{j21070}=-j2.51\,\Omega$，结果一致。）

- **规律**：感性负载（滞后 PF）→ **并联电容**补偿；校正器件只提供无功、不消耗有功。

### 7.1 阻抗匹配应用（例 10.7）
放大器输出 100 Ω 接 50 Ω 天线（31.83 MHz）：并 50 pF（$Z_C=-j100$）→ $Z_{eq}=50-j50$；再串 $j50$（L=250 nH）→ 匹配 $Z_L=Z_{Th}^*$，功率从 27.78 mW 提升到 31.26 mW（+25%）。

---

## 8. 易错点 / Common Mistakes

1. 平均功率**只有电阻消耗**（L/C 相位 ±90° → cos=0）；
2. 用幅值还是有效值要一致：$\tfrac12 V_mI_m\cos\theta=V_{eff}I_{eff}\cos\theta$（不要又乘 0.5 又用有效值）；
3. $P=Q=0$？不对——纯电感 $P=0$ 但 $Q\ne0$；复功率 $\mathbf{S}=P+jQ$ 别丢 j；
4. PF 不体现超前/滞后，答题要加 **leading/lagging**；
5. RMS：正弦 $\div\sqrt2$；**多频分量先各自求 RMS 再平方和开根**（不是直接相加）；
6. MPT：AC 是**共轭匹配** $Z_L=Z_{Th}^*$（不是 $Z_L=Z_{Th}$）；只适用"戴维南 + 串联负载"结构；
7. PF 校正：目标是给定 PF 时，先算 $S$ 与 $Q$，差值 $Q_2$ 为负 → 电容，$C=1/(2\pi f|X|)$。

---

## 9. 公式速查 / Formula Summary

$$p(t)=v(t)i(t),\qquad P=\frac{1}{T}\int p\,dt,\qquad P=\tfrac12 V_mI_m\cos(\theta-\phi)=V_{eff}I_{eff}\cos(\theta-\phi)$$
$$P_R=\tfrac12 I_m^2R=\frac{V_m^2}{2R},\qquad P_L=P_C=0,\qquad V_{eff}=\frac{V_m}{\sqrt2}\approx0.7071V_m$$
$$S=V_{eff}I_{eff}\ [\text{VA}],\qquad PF=\cos(\theta-\phi)=\frac{P}{S},\qquad \mathbf{S}=P+jQ=\mathbf{V}_{eff}\mathbf{I}_{eff}^*$$
$$Q=V_{eff}I_{eff}\sin(\theta-\phi)\ [\text{VAR}],\qquad |\mathbf{S}|=\sqrt{P^2+Q^2},\qquad Z_L=Z_{Th}^*\ \text{(MPT)}$$
$$I_{eff}=\sqrt{I_{1eff}^2+I_{2eff}^2+\cdots}\ \text{(多频)}$$
