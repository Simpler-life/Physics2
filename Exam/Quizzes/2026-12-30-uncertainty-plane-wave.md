# 路欣老师开放小测 Questions 22-2｜不确定性原理与平面波

2026-12-30 据三张照片转录。三道多选各 1 分，难度中。参考答案依据课件和题意推断，未核对平台答案。

## 1. 同时测量与先后测量

Select all the correct statements.

- A. According to Heisenberg's uncertainty principle, it is **impossible** to measure the momentum $p_x$ of a particle and then next very precisely measure the position $x$ wherever the particle happens to show up.
- B. According to Heisenberg's uncertainty principle, it is **impossible** to measure the momentum $p_x$ and the position $x$ of a particle at the same time with arbitrary accuracy.
- C. According to Heisenberg's uncertainty principle, it is **possible** to measure the momentum $p_x$ and the position $y$ of a particle at the same time with arbitrary accuracy.
- D. According to Heisenberg's uncertainty principle, it is **possible** to measure the momentum $p_x$ of a particle and then next very precisely measure the position $x$ wherever the particle happens to show up.

## 2. 不确定关系的配对

Heisenberg's uncertainty principle can also be interpreted as the consequence of the wave nature of matter: According to the Fourier transform of the wave packet, a wave packet localized in a small region of space (i.e., small $\Delta x$) contains Fourier components in a wide range of the wave number $k=p/h$ (i.e., large $\Delta p$), so that the product $\Delta x\cdot\Delta p$ should be nonzero.

From the above observation, one can understand that similar uncertainty relations hold between other pairs of physical quantities as well.

Select all the correct uncertainty relations.

(Here, $t$ is time, $E$ is energy, $c$ is speed of light, $p_x$, $p_y$, and $p_z$ are $x$, $y$, and $z$ components of the momentum, respectively.)

- A. $\Delta t\cdot\Delta E\ge\hbar$
- B. $\Delta x\cdot\Delta p_y\ge\hbar$
- C. $\Delta t\cdot c\Delta p_x\ge\hbar$
- D. $\Delta z\cdot\Delta p_z\ge\hbar$

## 3. 电子平面波

Consider an electron whose wave function is given by $\psi(x)\propto e^{i(kx-\omega t)}$, where $k$ is the wave number and $\omega$ is the angular frequency of the matter wave.

Select all the correct statements.

- A. The probability density to observe the electron shows a fringe pattern.
- B. The probability density to observe the electron is uniform in space.
- C. In the classical picture, it corresponds to the electron undergoing a linear motion at a constant momentum $\hbar k$ in $x$ direction.
- D. In the classical picture, it corresponds to the electron undergoing an oscillatory motion at a frequency $f=\omega/(2\pi)$ in $\pm x$ direction.

<details>
<summary>参考答案与课件核对</summary>

**1. B、C、D**。同一状态下，$x$ 与 $p_x$ 不能同时任意精确。$y$ 与 $p_x$ 对易，可以同时精确测量。可以先测动量再精确测位置，后一次测量改变状态，原先测得的动量不再能作为此刻的确定动量。见 Lecture 22 第 24–26 页。

**2. 按小测配对意图建议 A、D**。时间与能量、同方向的位置与动量分别配对。B 的方向不同，C 中 $c p_x$ 一般不等于能量，量纲相同不足以推出关系。

- Lecture 22 第 24 页（合并 PDF 第 121 页）确实把同方向的下限写成 $\hbar$。Lecture 23 第 16 页（合并 PDF 第 144 页）写为 $\hbar/2$。若用标准差，严格下限为 $\Delta z\,\Delta p_z\ge\hbar/2$，故 D 的字面不等式并非普遍成立。
- A 是按傅里叶配对推断。时间宽度须先定义，若取归一化时间信号及其频谱的标准差，结合 $E=\hbar\omega$，下限也是 $\hbar/2$。题中 A 不能作为普适精确公式。
- 原题第 2 题写 $p/h=1/\lambda$，表示每单位长度的周期数。第 3 题相位中的角波数为 $k=2\pi/\lambda=p/\hbar$。

**3. B、C**。理想平面波 $\psi=Ae^{i(kx-\omega t)}$ 满足

$$
|\psi|^2=|A|^2,\qquad -i\hbar\frac{\partial\psi}{\partial x}=\hbar k\psi.
$$

概率密度均匀，动量确定。变化的是复相位，电子没有因此左右振荡。无限空间的理想平面波不可作普通归一化，可在有限周期盒中理解。见 Lecture 22 第 26–27 页。

</details>

## 期末复测

现有《历年卷整理.md》可检索文字中未确认同款期末题。建议优先复测第 1、3 题，均可直接对照 Lecture 22。

- [ ] 先精确测量动量，再精确测量位置，随后立即复测动量，能否保证得到第一次的值？
- [ ] 把第 3 题的波换为 $Ae^{i(kx-\omega t)}+Ae^{i(-kx-\omega t)}$，概率密度还均匀吗？
