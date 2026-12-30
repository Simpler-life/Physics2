# 路欣老师开放小测 Questions 24-1｜势阱节点与动量算符

2026-12-30 据三张照片转录，三道单选各 1 分。答案据同学反馈更正。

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

**本组答案为 C、D、C。** 前两题的答案与把一维无限深方势阱两端均计为节点的约定一致。原题只写 potential well，未明说边界条件。以 $0<x<L$ 的无限深方势阱为例：

$$
\phi_n(x)=\sqrt{\frac{2}{L}}\sin\frac{n\pi x}{L},\qquad n=1,2,\ldots
$$

第 1 题基态的节点为 $0,L$，共 2 个，选 C。第 2 题第一激发态的节点为 $0,L/2,L$，共 3 个，选 D。计入两端时总数为 $n+1$。若明确问内部节点（internal nodes），则只数 $n-1$ 个。有限深势阱的边界一般不为零，不能直接加两个。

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
- [ ] 第二激发态在一维无限深方势阱中计入两端和只数内部时，各有几个节点？分别在哪里？
- [ ] 对 $\psi=e^{i(-kx-\omega t)}$ 作用动量算符，所得动量本征值是多少？
