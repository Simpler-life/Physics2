# 路欣老师开放小测 Questions 23-1｜薛定谔方程的性质

2026-12-30 据三张照片转录。每题 1 分，难度易。答案依据标准含时方程推得，未核对平台评分。

## 1. 多选

Select all the correct statements about Schroedinger's equation.

- A. Schroedinger's equation is a nonlinear differential equation.
- B. Schroedinger's equation is a linear differential equation.
- C. Schroedinger's equation is an inhomogeneous equation.
- D. Schroedinger's equation is a homogeneous equation.

## 2. 单选

What is the order of the time derivative in Schroedinger's equation?

- A. 0th order
- B. 1st order
- C. 2nd order
- D. 3rd order

## 3. 单选

What is the order of the space derivative in Schroedinger's equation?

- A. 0th order
- B. 1st order
- C. 2nd order
- D. 3rd order

<details>
<summary>参考答案与辨析</summary>

对给定的、与波函数无关的势能 $U(x,t)$，一维含时薛定谔方程可写为

$$
i\hbar\frac{\partial\psi}{\partial t}
+\frac{\hbar^2}{2m}\frac{\partial^2\psi}{\partial x^2}
-U(x,t)\psi=0.
$$

1. **BD**。线性（linear）指波函数及其各阶导数均一次出现，彼此不相乘。齐次（homogeneous）指没有独立于波函数及其导数的源项。势能乘着波函数，故即使势能非零也仍齐次。同一含时方程的解可以线性叠加。
2. **B**。对时间求一次导数。定态方程已分离出时间因子，不出现时间导数。
3. **C**。对空间求两次导数。$\partial^2\psi/\partial x^2$ 与 $(\partial\psi/\partial x)^2$ 不同，前者线性，后者非线性。

</details>

## 课件与期末对照

- Lecture 23 第 7–8 页可对照含时方程和定态方程。
- 《历年卷整理.md》2024–2025 lx 班期末涉及三维定态方程、分离变量、归一化与能量本征值。同学年 fmh 班期末第 13 题要求默写一维定态方程。两者与本组相关，未确认出现过相同选项。
- [ ] 闭卷复测：分别写出一维含时和定态方程，圈出各自的最高阶导数，并解释势能项为何不破坏齐次性。
