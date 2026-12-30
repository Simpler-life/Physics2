# 路欣老师开放小测｜一维相互作用双粒子系统

2026-12-30 据照片收录。截图未显示组号，选项公式右端有截断，以下保留可辨认的关键差异。完整方程为推导结果，未核对平台评分。

## 原题

Consider two particles (mass $m_1$ and $m_2$) in one dimension interacting with each other through the interaction potential $V$ (so that they are no longer independent). Choose the correct form of the Schoedinger equation for this system.

## 选项要点

- A. $\psi_1(x,t)\psi_2(x,t)$，两个动能项都对 $x$ 求导，势能为 $V(x)$。
- B. $\psi_1(x_1,t)\psi_2(x_2,t)$，两个动能项分别对 $x_1,x_2$ 求导，势能为 $V(x_1,x_2)$。
- C. $\psi(x_1,x_2,t)$，两个动能项分别对 $x_1,x_2$ 求导，势能为 $V(x_1,x_2)$。
- D. 使用 $\psi(x_1,x_2,t_1,t_2)$，左边相加两个时间偏导项。

<details>
<summary>参考答案与辨析</summary>

**C**。在同一时刻描述两粒子各自的位置，使用联合波函数。忽略自旋时，标准非相对论含时薛定谔方程为

$$
i\hbar\frac{\partial\psi}{\partial t}=
\left[-\frac{\hbar^2}{2m_1}\frac{\partial^2}{\partial x_1^2}
-\frac{\hbar^2}{2m_2}\frac{\partial^2}{\partial x_2^2}
+V(x_1,x_2)\right]\psi(x_1,x_2,t).
$$

A 无法分别描述两个位置。B 预先限制为乘积态，不能描述一般的相互作用演化。即使初态可分离，相互作用也可能使两粒子产生纠缠。D 为两个粒子分别引入时间，标准方程共用一个时间。

与三维长方体势阱中写 $X(x)Y(y)Z(z)$ 的区别在于，那里可对可分离势构造乘积本征态。这里没有依据要求一般态始终可按两个粒子分离。

</details>

## 期末对照与复测

现有历年卷可检索文字中未确认同款相互作用双粒子题。2024–2025 路欣班期末三维势阱分离变量题可用于对照。

- [ ] 两个粒子都在一条直线上运动，为什么需要两个位置变量？
- [ ] 若势能为 $V(x_1-x_2)$，能否仅由其只依赖相对距离就断定波函数可写为两个单粒子波函数的乘积？
