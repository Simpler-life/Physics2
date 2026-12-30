# 路欣老师开放小测 Questions 26-1｜轨道角动量与同时测量

2026-12-30 据四张照片转录。每题 1 分，前三题单选，最后一题多选。答案按题意推导，未核对平台评分。

## 1. 球对称态

Angular momentum of the spherically symmetric state $\psi(r,\theta,\phi)=f(r)$ is:

- A. always zero
- B. always nonzero
- C. either zero or nonzero depending on the case

## 2. 方位角相位

Angular momentum of the state $\psi(r,\theta,\phi)=f(r)e^{in\phi}$ is:

- A. zero
- B. $n$
- C. $-n$
- D. $n\hbar$
- E. $-n\hbar$

## 3. 线动量与角动量分量

Choose the correct statement.

- A. $x$ and $y$ components of the momentum can be measured simultaneously to arbitrary accuracy, and $x$ and $y$ components of the angular momentum can also be measured simultaneously to arbitrary accuracy.
- B. $x$ and $y$ components of the momentum can be measured simultaneously to arbitrary accuracy, but $x$ and $y$ components of the angular momentum cannot be measured simultaneously to arbitrary accuracy.
- C. $x$ and $y$ components of the momentum cannot be measured simultaneously to arbitrary accuracy, but $x$ and $y$ components of the angular momentum can be measured simultaneously to arbitrary accuracy.
- D. $x$ and $y$ components of the momentum cannot be measured simultaneously to arbitrary accuracy, nor $x$ and $y$ components of the angular momentum cannot be measured simultaneously to arbitrary accuracy.

## 4. 角动量大小与分量

Choose all the correct statements. Here, $L$ is the magnitude of the angular momentum, $L_x$ and $L_z$ are the $x$- and $z$-components of the angular momentum, respectively.

- A. $L$ and $L_z$ can be measured simultaneously to arbitrary accuracy.
- B. $L$ and $L_z$ can be measured simultaneously to arbitrary accuracy, but $L$ and $L_x$ cannot be measured simultaneously to arbitrary accuracy.
- C. $L$ and $L_z$ can be measured simultaneously to arbitrary accuracy. Similarly, $L$ and $L_x$ can also be measured simultaneously to arbitrary accuracy.
- D. $L$, $L_x$, and $L_z$ cannot be measured simultaneously to arbitrary accuracy.

<details>
<summary>参考答案与辨析</summary>

**1. A**。波函数只依赖半径，属于 $\ell=0$ 的 s 态，轨道角动量大小 $L=\sqrt{\ell(\ell+1)}\hbar=0$。电子自旋另计。

**2. D**。题干笼统写 angular momentum，按选项应理解为绕 z 轴的角动量分量。对方位角求导：

$$
\hat L_z\psi=-i\hbar\frac{\partial\psi}{\partial\phi}
=-i\hbar(in)\psi=n\hbar\psi.
$$

这里的 $n$ 是方位角指数中的整数，对应磁量子数，不能据此认定角动量大小为 $n\hbar$。

**3. B**。正则动量分量对易，$[p_x,p_y]=0$。轨道角动量分量一般不对易，$[L_x,L_y]=i\hbar L_z$。

**4. A、C、D**。$L^2$ 与每个角动量分量都对易，因此可选 $L$ 与 $L_z$，也可另选 $L$ 与 $L_x$。但 $[L_x,L_z]=-i\hbar L_y$，两种分量一般不能一起精确测量。C 说的是两种可选的配对，D 说的是三个量一起测。第 1 题的零角动量态是各分量都确定为零的特殊情形。

</details>

## 课件与期末对照

Lecture 26 第 9–12 页讨论轨道角动量算符、量子数以及 s、p 轨道。2024–2025 和 2025–2026 王业伍班期末资料均有从氢原子态求能量和角动量的题目，未确认路欣班期末同题。

- [ ] 若波函数含 $e^{-2i\phi}$，其余因子与 $\phi$ 无关，求 $L_z$。
- [ ] 对 $\ell=1,m_\ell=0$ 的态，比较 $L$ 和 $L_z$，解释为什么一个为零而另一个不为零。
