# 路欣老师开放小测 Questions 21-2｜康普顿散射

2026-12-30 据四张照片转录。三道单选各 1 分，答案由公式推得，未核对平台评分。

## 1. 康普顿波长（易）

The Compton wavelength $\lambda_C$ of a heavier particle is:

- A. shorter
- B. longer
- C. $\lambda_C$ is independent of mass.

## 2. 电子反冲角（中）

Consider the Compton scattering of a photon by an electron with mass $m$. The scattering angle $\theta$ of the electron and $\phi$ of the photon are defined as in the figure below.

Suppose the initial wavelength of the photon $\lambda$ is much larger than the Compton wavelength $\lambda_C$ of the electron, $\lambda\gg\lambda_C$. When the photon is scattered at $\phi=0$, what is the value of the scattering angle $\theta$ of the electron?

(First, derive the expression of $\theta$ in terms of $\lambda$ and $\phi$.)

图示方向：入射光子水平向右，散射光子向右上，反冲电子向右下。两个角都从入射方向量起，均取正值。

- A. $0$
- B. $\pi/4$
- C. $\pi/2$
- D. $\pi$

## 3. 反冲角的变化趋势（中）

(Continued from the above question 2.)

For a fixed $\phi$, how does $\theta$ change with increasing $\lambda/\lambda_C$ from $0$ to $\infty$?

- A. Monotonically increases.
- B. Monotonically decreases.
- C. First increases and then decreases.
- D. First decreases and then increases.

<details>
<summary>答案与推导（先独立复测）</summary>

**1. A**。康普顿波长 $\lambda_C=h/(mc)$ 与粒子的静质量成反比。

**2. 按极限选 C**。设自由电子初始静止，散射后光子波长为 $\lambda'$，电子动量大小为 $p_e$。水平向右、竖直向上取正。由动量守恒，电子向下的动量大小等于光子向上的动量分量。

$$
\begin{aligned}
p_e\cos\theta &= \frac h\lambda-\frac h{\lambda'}\cos\phi,\\
p_e\sin\theta &= \frac h{\lambda'}\sin\phi.
\end{aligned}
$$

两式相除并代入康普顿位移 $\lambda'-\lambda=\lambda_C(1-\cos\phi)$，对 $0<\phi<\pi$ 有

$$
\begin{aligned}
\tan\theta
&=\frac{\sin\phi}{\lambda'/\lambda-\cos\phi}\\
&=\frac{\sin\phi}{(1+\lambda_C/\lambda)(1-\cos\phi)}\\
&=\frac{\lambda}{\lambda+\lambda_C}\cot\frac{\phi}{2}.
\end{aligned}
$$

长波条件下 $\theta\approx(\pi-\phi)/2$。当 $\phi\to0^+$ 时，$\theta\to\pi/2$，此极限对任意固定正波长成立。若严格取 $\phi=0$，则 $\lambda'=\lambda$，电子动量为零，方向无定义，四项均非严格答案。

**3. A**。本问改变波长比，要用未近似的表达式。固定 $0<\phi<\pi$，令 $x=\lambda/\lambda_C$。因 $x/(1+x)=1-1/(1+x)$ 单调增大，故 $\theta$ 从趋近于零增大至趋近于 $(\pi-\phi)/2$。若 $\phi=\pi$，则 $\theta$ 恒为零。

</details>

## 期末对照与复测

据《历年卷整理.md》，同一知识点有以下考法，未确认路欣班期末考过相同的反冲角极限题。

- 2025 秋冬 CC 和 LLK 小测（题库 Q18）考 $h/(mc)$ 的量纲。
- 2024–2025 秋冬 fmh 期末第 12 题要求写出康普顿波长变化公式。
- 2024–2025 王业伍班期末回忆卷第 5 题涉及波长差推导及电子动量、能量。回忆稿中“波长减小”与静止自由电子模型矛盾，勿照搬。
- 2025–2026 王业伍班期末第 8 题比较同角度下可见光与 X 射线的波长及能量变化。

建议优先练波长变化和动量分解，再练极限。以下待独立复测。

- [ ] 固定同一靶粒子和非零光子散射角，改变入射波长，波长增量和电子反冲角各如何变化？
- [ ] 取 $\phi=\pi/2$、$\lambda=\lambda_C$，独立求 $\tan\theta$。
