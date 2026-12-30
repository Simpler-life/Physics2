# 路欣老师开放小测 Questions 23-2｜一维势阶的反射与透射

2026-12-30 据五张照片转录。四道单选，每题 1 分，难度中。答案由理想势阶模型推得，未核对平台评分。

## 原题

图示：横轴为位置，纵轴为能量。电子从左向右入射，左侧势能为零，在 $x=0$ 突变，右侧势能一直保持为 $U_b$，延伸到正无穷。第 1 题图中能量虚线高于势阶。

1. Consider electrons moving in $x$-direction are sent to a potential step with height $U_b>0$ (see the figure below). When the energy $E$ of each electron is larger than $U_b$, how many electrons are reflected by the potential step?
2. (Continued from the above question.) How about when $E=U_b$?
3. (Continued from the above questions.) How about when $E<U_b$?
4. (Continued from the above questions.) What happens when $U_b<0$ and $E>0$?

### 四题共用选项

- A. No electrons are reflected. All are transmitted to $x\to\infty$.
- B. Some electrons are reflected, and the others are transmitted to $x\to\infty$.
- C. Some electrons are reflected, some are bound at $x=0$, and the others are transmitted to $x\to\infty$.
- D. All electrons are reflected. No electrons are transmitted.

<details>
<summary>参考答案与辨析</summary>

**B、D、D、B**。判断透射看传到右方的概率流，不能只看右侧波函数是否非零。

1. **B**。上台阶且 $E>U_b$，右侧动能减小、波长变长。两侧都能传播，但波数不同，部分反射。
2. **D**。$E=U_b$ 时右侧满足 $\psi''=0$。有界解为常数，概率流为零，全反射。
3. **D**。$0<E<U_b$ 时右侧波函数正比于 $e^{-\kappa x}$，其中 $\kappa=\sqrt{2m(U_b-E)}/\hbar$。右侧靠近界面处概率密度非零，但无透射流。若高势能区只有有限宽度，其后又能传播，则可能发生隧穿。
4. **B**。下台阶时右侧动能增大、波长变短，仍有波数突变，部分反射。单个势阶不能在界面束缚电子。

第 1、4 题均有 $E>0$ 且 $E-U_b>0$。由波函数及其一阶导数在界面连续可得

$$
k_1=\frac{\sqrt{2mE}}{\hbar},\qquad
k_2=\frac{\sqrt{2m(E-U_b)}}{\hbar},\qquad
R=\left(\frac{k_1-k_2}{k_1+k_2}\right)^2,\qquad T=1-R.
$$

两侧波数均为正且不等，故 $0<R<1$。

</details>

## 期末复测

Lecture 23 第 19–24 页讨论势阶和反射、透射系数，第 26 页转入有限势垒隧穿。现有历年卷可检索文字中未确认同款期末题。建议优先区分全反射、波函数渗入与隧穿。

- [ ] 若 $k_2=2k_1$，判断势阶方向并求反射率。
- [ ] 若把第 3 题的势能改为在 $x=L$ 后降回零，透射率是否仍为零？说明原因。
