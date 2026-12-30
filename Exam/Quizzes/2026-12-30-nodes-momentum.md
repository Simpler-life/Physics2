# 路欣老师开放小测 Questions 24-1｜势阱节点与动量算符

2026-12-30 据三张照片转录，三道单选各 1 分。答案由公式推得，未核对平台评分。

## 1. 基态（易）

Consider a quantum particle bound in a potential well. How many nodes does the wave function of its ground state have?

- A. 0
- B. 1
- C. 2
- D. 3

## 2. 第一激发态（中）

(Continued from the above question.)

How about the 1st excited state?

- A. 0
- B. 1
- C. 2
- D. 3

## 3. 动量算符（中）

From the wave function of a free particle (mass $m$) in the form of the plain wave, $\psi=e^{i(kx-\omega t)}$, and the de Broglie relation, identify an expression of the momentum $p$ in quantum mechanics.

- A. $p=\hbar\partial_x$
- B. $p=i\hbar\partial_x$
- C. $p=-i\hbar\partial_x$
- D. $p=-im\hbar\partial_x$

<details>
<summary>参考答案与推导</summary>

**1. A。2. B。** 按一维束缚态的内部节点计数，基态无内部节点，第一激发态有一个。以 $0<x<L$ 的无限深方势阱为例：

$$
\phi_n(x)=\sqrt{\frac{2}{L}}\sin\frac{n\pi x}{L},\qquad n=1,2,\ldots
$$

内部零点为 $x=jL/n$，其中 $j=1,\ldots,n-1$。两端为边界零点，不计入内部节点。基态 $n=1$，第一激发态 $n=2$ 的唯一内部节点在 $L/2$。一般非对称势阱的节点不必在中点。

**3. C。** 原题 plain wave 指 plane wave（平面波）。由 $\partial_x\psi=ik\psi$ 和 $p_x=\hbar k$，

$$
\hat p_x\psi=-i\hbar\partial_x\psi=(-i)i\hbar k\psi=\hbar k\psi.
$$

注意区分算符与本征值。选 B 会得到相反的符号。

</details>

## 期末对照与复测

- Lecture 24 第 8、18 页对照固定端驻波和有限势阱边界。数内部节点时排除端点。
- 《历年卷整理.md》2024–2025 路欣班期末考过三维势阱基态和前两个激发态的能量及简并度，未确认同款数节点题。方明虎班资料有默写动量算符的记录，文件名与期末目录分类冲突，仅作补充参考。
- [ ] 第二激发态在一维无限深方势阱内有几个节点？分别在哪里？
- [ ] 对 $\psi=e^{i(-kx-\omega t)}$ 作用动量算符，所得动量本征值是多少？
