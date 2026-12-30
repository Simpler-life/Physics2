# 路欣老师开放小测 Questions 23-3｜一维 δ 势垒

2026-12-30 据两张照片转录。两道单选各 1 分，难度中。答案由定态薛定谔方程推得，未核对平台评分。

## 1. 导数的边界条件

Consider tunneling of a quantum particle (mass $m$) in one dimension through a potential barrier given by the delta function $U(x)=U_b\delta(x)$ with $U_b>0$.

One of the boundary conditions is given by the continuity of the wave function $\phi(x)$ at $x=0$: $\phi(-0)=\phi(+0)$, where $\pm 0$ means $0\pm\epsilon$ with $\epsilon$ being an infinitesimal positive number.

Find another boundary condition related to $\phi'\equiv d\phi/dx$.

(Hint: Integrate the Schoedinger equation from $x=-\epsilon$ to $\epsilon$ and take the limit of $\epsilon\to 0$.)

- A. $\phi'(+0)=\phi'(-0)$
- B. $\phi'(+0)-\phi'(-0)=\frac{mU_b}{\hbar^2}\phi(0)$
- C. $\phi'(+0)-\phi'(-0)=\frac{2mU_b}{\hbar^2}\phi(0)$
- D. $\phi'(+0)-\phi'(-0)=\frac{\sqrt{2mU_b}}{\hbar}\phi(0)$

## 2. 反射系数

(Continued from the above question.)

Determine the reflection coefficient $R$. Now, we define $k_b\equiv mU_b/\hbar^2$.

- A. $R=\frac{k^2}{k^2+k_b^2}$
- B. $R=\frac{k_b^2}{4k^2+k_b^2}$
- C. $R=\frac{k_b^2}{k^2+4k_b^2}$
- D. $R=\frac{k_b^2}{k^2+k_b^2}$

<details>
<summary>参考答案与推导</summary>

**1. C**。与上一组有限高度的势阶不同，此处 $U_b$ 是势垒的积分强度，单位为能量乘长度。波函数连续，斜率可突变。对定态方程跨过原点积分：

$$
-\frac{\hbar^2}{2m}[\phi'(\epsilon)-\phi'(-\epsilon)]+U_b\phi(0)
=E\int_{-\epsilon}^{\epsilon}\phi(x)\,dx.
$$

区间缩至零时右侧趋于零，δ 项保留。因此

$$
\phi'(0^+)-\phi'(0^-)=2k_b\phi(0).
$$

**2. D**。取左侧入射振幅为 1，$k=\sqrt{2mE}/\hbar$，$E>0$。反射、透射振幅分别为 $r,t$。

$$
\phi(x)=\begin{cases}
e^{ikx}+r e^{-ikx},&x<0,\\
t e^{ikx},&x>0.
\end{cases}
$$

连续性给出 $t=1+r$。代入导数跳跃条件：

$$
ik[t-(1-r)]=2k_b t
\quad\Rightarrow\quad 2ikr=2k_b(1+r).
$$

两侧约去 2，得到

$$
r=\frac{k_b}{ik-k_b},\qquad
R=|r|^2=\frac{k_b^2}{k^2+k_b^2}.
$$

两侧波数相同，$T=|t|^2=1-R$，正好是选项 A。固定 $k$ 时，势垒强度趋零则 $R\to0$，趋于无穷则 $R\to1$。

</details>

## 期末对照与复测

Lecture 23 第 20–22 页涉及普通势阶的边界匹配和反射、透射系数。现有历年卷可检索文字中未确认相同的 δ 势垒题。建议复习时先掌握跨界积分与波函数匹配。

- [ ] 闭卷说明为什么普通有限势阶两侧导数连续，而 δ 势垒可使导数跳变。
- [ ] 从两个边界条件重推反射率，再求 $k=2k_b$ 时的反射率和透射率。
