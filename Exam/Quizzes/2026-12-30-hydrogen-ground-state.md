# 路欣老师开放小测 Questions 25-3｜氢原子基态的平均值与不确定度

2026-12-30 据六张照片转录。六道单选各 1 分，后五题沿用第 1 题的基态。参考答案由计算得到，未核对平台评分。

## 1. 归一化

Consider an electron in the ground state of a hydrogen atom whose wave function is given by $\psi(r)=Ae^{-r/a_B}$. Determine its normalization constant $A$.

- A. $1/(8\pi a_B^3)$
- B. $1/\sqrt{\pi a_B^3}$
- C. $1/a_B$
- D. $\sqrt{2/a_B}$

## 2. 平均半径

(Continued from the above question.) What is the average value $\bar r$ of the radial coordinate of the electron?

- A. $0$
- B. $a_B/2$
- C. $a_B$
- D. $3a_B/2$

## 3. 平均坐标

(Continued from the above questions.) What is the average position $\bar x$ of the electron?

- A. $0$
- B. $a_B/2$
- C. $a_B$
- D. $3a_B/2$

## 4. 平均动量分量

(Continued from the above questions.) What is the average momentum $\overline{p_x}$ of the electron?

- A. $0$
- B. $\hbar/a_B$
- C. $\hbar/a_B$
- D. $\hbar/(2a_B)$

截图中 B、C 显示相同。

## 5. 位置不确定度

(Continued from the above questions.) What is the uncertainty in the position $\Delta x\equiv\sqrt{\overline{(x-\bar x)^2}}$ of the electron? Notice $\overline{x^2}-\bar x^2$ and

$$
\overline{x^\alpha}=\int x^\alpha|\psi(x,y,z)|^2\,dx\,dy\,dz.
$$

- A. $0$
- B. $a_B$
- C. $\sqrt{3}a_B$
- D. $2a_B$

## 6. 动量不确定度

(Continued from the above questions.) What is the uncertainty in the momentum $\Delta p_x\equiv\sqrt{\overline{(p_x-\overline{p_x})^2}}$ of the electron? Here, $\overline{p_x^\alpha}$ is given by

$$
\overline{p_x^\alpha}=\int\psi^*(-i\hbar\partial_x)^\alpha\psi\,dx\,dy\,dz.
$$

- A. $0$
- B. $\hbar/a_B$
- C. $\hbar/(\sqrt{2}a_B)$
- D. $\hbar/(\sqrt{3}a_B)$

<details>
<summary>参考答案与推导</summary>

**B、D、A、A、B、D**。记 $a=a_B$。

### 第 1、2 题

球对称时半径在 $r$ 到 $r+dr$ 之间的概率是 $4\pi r^2|\psi|^2dr$。用分部积分可得 $\int_0^\infty r^n e^{-br}dr=n!/b^{n+1}$（非负整数 $n$，$b>0$）。

$$
1=4\pi |A|^2\int_0^\infty r^2e^{-2r/a}dr=\pi a^3|A|^2.
$$

取正实的 $A=1/\sqrt{\pi a^3}$，则

$$
\langle r\rangle=\frac{4}{a^3}\int_0^\infty r^3e^{-2r/a}dr=\frac{3a}{2},\qquad
\langle r^2\rangle=\frac{4}{a^3}\int_0^\infty r^4e^{-2r/a}dr=3a^2.
$$

### 第 3、4 题

$x$ 有正负，$r$ 是距离。基态在 $x\to-x$ 下不变，$x|\psi|^2$ 与 $\psi^*(-i\hbar\partial_x)\psi$ 均为奇函数，全空间积分为零。

### 第 5、6 题

球对称性给出 $\langle x^2\rangle=\langle r^2\rangle/3=a^2$，因此 $\Delta x=a$。由于 $\partial_x\psi=-x\psi/(ar)$，分部积分且无穷远边界项为零，

$$
\langle p_x^2\rangle
=\hbar^2\int|\partial_x\psi|^2d^3r
=\frac{\hbar^2}{a^2}\left\langle\frac{x^2}{r^2}\right\rangle
=\frac{\hbar^2}{3a^2}.
$$

最后一步用 $x^2/r^2+y^2/r^2+z^2/r^2=1$ 且三项平均相等。故 $\Delta p_x=\hbar/(\sqrt{3}a)$，乘积为 $\hbar/\sqrt{3}>\hbar/2$。

</details>

## 期末对照与复测

Lecture 25 第 22–24 页讲基态与概率，第 25 页的 Quiz 25-1 对应本组第 3–6 题。平台组号按照片保留。2024–2025 和 2025–2026 王业伍班期末资料均涉及求径向概率密度最大处，未确认路欣班期末原题。

- [ ] 对基态区分空间概率密度最大处、径向概率密度最大处和平均距离。分别为 $0$、$a_B$、$3a_B/2$。
- [ ] 不查公式，利用球对称性和分部积分重算两个标准差。
