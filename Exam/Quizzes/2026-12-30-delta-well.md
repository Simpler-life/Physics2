# 路欣老师开放小测 Questions 24-3｜一维吸引型 δ 势阱

2026-12-30 据五张照片转录。前三题单选，第四题多选，每题 1 分。答案由方程推得，未核对平台评分。第 2 题保留截图中的分母。

## 1. 束缚态的波函数形式

Consider a quantum particle with mass $m$ in one dimension trapped by a delta function potential given by $U(x)=-g\delta(x)$ with $g>0$ (see figure below). We are now going to solve Schroedinger's equation for the bound state with the energy $E<0$.

What is the correct form of the wave functions $\psi_1$ and $\psi_2$ in the region 1 ($x<0$) and region 2 ($x>0$), respectively? Here, we define $\kappa\equiv\sqrt{-2mE}/\hbar$.

图中原点处为向下的箭头，其余位置势能为零。下列各项依次给出左右两侧波函数。

- A. $Ae^{i\kappa x}+Be^{-i\kappa x}$ 和 $Ce^{i\kappa x}+De^{-i\kappa x}$
- B. $Ae^{i\kappa x}$ 和 $De^{-i\kappa x}$
- C. $Ae^{\kappa x}+Be^{-\kappa x}$ 和 $Ce^{\kappa x}+De^{-\kappa x}$
- D. $Ae^{\kappa x}$ 和 $De^{-\kappa x}$
- E. $Be^{-\kappa x}$ 和 $Ce^{\kappa x}$

## 2. 束缚态能量

(Continued from the above question.) Taking account of the boundary conditions for the delta function, solve the bound state of the bound state. What is the energy of the bound state?

- A. $E=-mg^2/\hbar$
- B. $E=-mg^2/(2\hbar)$
- C. $E=-mg^2n^2/\hbar$，$n=1,2,3,\ldots$
- D. $E=-mg^2n^2/(2\hbar)$，$n=1,2,3,\ldots$

## 3. 归一化波函数

(Continued from the above questions.) What is the wave function $\psi$ of the bound state? Here, we introduce $k_g\equiv mg/\hbar^2$.

- A. $\psi(x)=e^{ik_gx}$
- B. $\psi(x)=\sqrt{k_g}e^{-k_g|x|}$
- C. $\psi(x)=\sqrt{2k_g}e^{-2k_g|x|}$
- D. $\psi(x)=\sqrt{k_g}e^{-k_g n|x|}$，$n=1,2,3,\ldots$
- E. $\psi(x)=\sqrt{2k_g}e^{-2k_g n|x|}$，$n=1,2,3,\ldots$

## 4. 束缚态性质

(Continued from the above questions.) Choose all the correct statements about the particle bound by the delta function potential.

- A. There is always only one bound state for any value of $g>0$.
- B. There is a threshold value of $g$ such that there is no bound state when $g$ is smaller than this threshold value.
- C. The binding energy $|E|$ is bigger for a heavier particle.
- D. The binding energy $|E|$ increases with increasing $g$.

<details>
<summary>参考答案与推导</summary>

**1. D**。原点以外满足 $\psi''=\kappa^2\psi$。C 是尚未筛选的通解。左边要在负无穷衰减，右边要在正无穷衰减。原点连续给出 $A=D$，于是 $\psi=Ae^{-\kappa|x|}$。

**2. 按截图无完全正确项，若分母统一补上平方则选 B**。与 [Questions 23-3](2026-12-30-delta-barrier.md) 相比，势能系数换为 $-g$。跨原点积分得到

$$
\psi'(0^+)-\psi'(0^-)=-2\kappa A=-\frac{2mg}{\hbar^2}A.
$$

因此仅有一个正的衰减常数和一个束缚态能量：

$$
\kappa=\frac{mg}{\hbar^2}=k_g,\qquad E=-\frac{\hbar^2\kappa^2}{2m}=-\frac{mg^2}{2\hbar^2}.
$$

**3. B**。取整体系数为正，归一化给出

$$
1=2|A|^2\int_0^\infty e^{-2k_g x}\,dx=\frac{|A|^2}{k_g},\qquad \psi(x)=\sqrt{k_g}e^{-k_g|x|}.
$$

**4. A、C、D**。任意正的 $g$ 都给出唯一束缚态，无正阈值。结合能 $|E|$ 与 $m$ 成正比，与 $g^2$ 成正比。

</details>

## 期末对照与复测

2024–2025 路欣班期末三维势阱题也要求求归一化常数和本征能量。现有历年卷可检索文字中未确认相同的 δ 势阱题。

- [ ] 不看答案，从左右导数的符号推导能量，再用归一化确定系数。
- [ ] 固定质量，若 $g$ 加倍，结合能与波函数衰减长度各如何变化？
