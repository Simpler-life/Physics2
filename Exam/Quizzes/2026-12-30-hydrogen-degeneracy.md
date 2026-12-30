# 路欣老师开放小测 Questions 25-2｜氢原子能级与简并度

2026-12-30 据两张照片转录，每题 1 分。参考答案依据 Lecture 25 第 21 页的氢原子模型，未核对平台评分。

## 1. 判断题

The energy of the electron in a hydrogen atom depends on the principle quantum number $n$ and the orbital quantum number $l$.

- A. True.
- B. False.

## 2. 单选题

The situation where several different states have the same energy is called degeneracy, and such states are called degenerate states. For the electron in a hydrogen atom, how many degenerate states are there among the states with the same principal quantum number $n$?

- A. $n$
- B. $2n-1$
- C. $n^2$
- D. $2n^2-1$

<details>
<summary>参考答案与辨析</summary>

**1. B（False）**。题中 principle quantum number 指主量子数（principal quantum number）。在无外场、忽略精细结构等修正的氢原子库仑模型中，$E_n=-13.6\,\mathrm{eV}/n^2$，只依赖 $n$。例如 $2s$ 与 $2p$ 的角量子数不同，能量相同。

**2. C**。课件用 $(n,\ell,m_\ell)$ 标记空间态。固定 $n$，$\ell=0,1,\ldots,n-1$。每个 $\ell$ 对应 $m_\ell=-\ell,\ldots,\ell$，共 $2\ell+1$ 个取值。

$$
g_n=\sum_{\ell=0}^{n-1}(2\ell+1)=1+3+\cdots+(2n-1)=n^2.
$$

选项 B 只统计最大 $\ell=n-1$ 的那一组。例如 $n=2$ 时，一个 $2s$ 态加三个 $2p$ 态，共四个空间态。若同时计入两种电子自旋且能量不分裂，则共有 $2n^2$ 个态。

</details>

## 期末对照与复测

2024–2025 路欣班期末三维势阱题要求计算简并度。计数原则相同，能量公式不同，不能直接套用氢原子的 $n^2$。

- [ ] 列出氢原子 $n=3$ 的各个 $\ell$ 及对应的磁量子数，分别计算不计和计入自旋时的态数。
