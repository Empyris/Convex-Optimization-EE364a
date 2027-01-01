# EE364a Review Session 4（复习课 4）

> 源文件：`04-补充材料/复习课 Review 4.pdf`，EE364a 复习课第 4 次，13 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲提纲

- transformations（变换）
- dual problem（对偶问题）
- homework hints（作业提示）

## Slide 2 · 两类变换

- 目标的变换
- 约束的变换

核心思想先摆出来：**很多看起来非凸的问题，换个变量或换个等价形式就是凸的**。本讲后面五个例子都是这套手法的不同变体。

## Slide 3 · 例：目标函数的变换

```math
\begin{aligned}
\text{minimize} \quad & \int_{-\infty}^{c^{T}x} \frac{1}{\sqrt{2\pi}} e^{-t^2/2}\, dt \\
\text{subject to} \quad & Ax \preceq b \\
& Hx = g
\end{aligned}
```

- 这是凸问题吗？
- 这是 quasiconvex 问题吗？

† 原 PDF 文本层此式中指数项的负号与上下限抽丢，按标准正态积分还原为 $\int_{-\infty}^{c^{T}x}\frac{1}{\sqrt{2\pi}}e^{-t^2/2}dt$。

## Slide 4 · 解答

- 非凸：目标函数本身不是凸的（S 形，先凸后凹）。
- 但它是 quasiconcave 的：sublevel set 是凸的。
- 关键恒等式

```math
\int_{-\infty}^{c^{T}x} \frac{1}{\sqrt{2\pi}} e^{-t^2/2}\, dt = \Phi(c^{T}x)
```

其中 $\Phi(u)$ 关于 $u$ 单调递增，所以**最小化 $\Phi(c^{T}x)$ 与最小化 $c^{T}x$ 等价**。
- 因此等价的（凸）问题是 LP：

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & Ax \preceq b \\
& Hx = g
\end{aligned}
```

机制一句话：$\Phi$ 是**严格单调**的概率分布函数，单调变换不改变最优点。所以「非凸目标」这件事可以是假象——它可能只是一个凸目标的单调函数。这是变换类题目的第一招：**先看目标是不是某个简单函数的单调变换**。

## Slide 5-6 · 例：把含 max 的约束化成线性约束

把下面这条约束变换成一组线性约束：

```math
a_1^{T}x + b_1 + \max(a_2^{T}x + b_2,\ a_3^{T}x + b_3) \le 0
```

解法 1（引入新变量）：

```math
\begin{aligned}
a_1^{T}x + b_1 + t &\le 0 \\
a_2^{T}x + b_2 - t &\le 0 \\
a_3^{T}x + b_3 - t &\le 0
\end{aligned}
```

解法 2（把 $a_1^{T}x + b_1$ 放进 max 里）：

```math
\begin{aligned}
(a_1 + a_2)^{T}x + (b_1 + b_2) &\le 0 \\
(a_1 + a_3)^{T}x + (b_1 + b_3) &\le 0
\end{aligned}
```

两个解法都正确的理由不同：解法 1 靠 epigraph 等价（$t \ge \max(\cdot)$ 且 $a_1^Tx + b_1 + t \le 0$，最优点处 $t$ 取到 max）；解法 2 靠 $\max$ 的分配律（$s + \max(u,v) = \max(s+u, s+v)$，于是「max 的每支都 $\le 0$」）。**解法 2 少一个变量，但它只在 max 外层的项是同一仿射函数时才成立。**

## Slide 7 · 例：减号版（不可线性化）

那么下面这条约束呢？

```math
a_1^{T}x + b_1 - \max(a_2^{T}x + b_2,\ a_3^{T}x + b_3) \le 0
```

解答：

- 这是 non-convex constraint。
- 不能变换成一组线性不等式。
- 考虑问题

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & \bar Ax - \bar b \preceq 0 \\
& Hx - g = 0 \\
& a_1^{T}x + b_1 - \max(a_2^{T}x + b_2,\ a_3^{T}x + b_3) \le 0
\end{aligned}
```

这不是 LP，但**可以方便地通过解两个 LP 求解**。

为什么减号就非凸：约束等价于「对 max 的每支都成立」需要 $\max$ 在不等式的**凹侧**。这里 $-\max$ 在左边，展开后是「$s \le \max(u,v)$」，即「$s \le u$ 或 $s \le v$」——一个**析取（union）**，可行域是两块凸集的并，非凸。这正是后面「解两个 LP 取较小目标值」的来源。

## Slide 8 · 用两个 LP 求解

看最后那条不等式：

- 若 $a_2^{T}x + b_2 \ge a_3^{T}x + b_3$，则 $a_1^{T}x + b_1 - a_2^{T}x - b_2 \le 0$
- 若 $a_2^{T}x + b_2 \le a_3^{T}x + b_3$，则 $a_1^{T}x + b_1 - a_3^{T}x - b_3 \le 0$

于是最优解可以通过解两个 LP 找到：

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & \bar Ax - \bar b \preceq 0 \\
& Hx - g = 0 \\
& a_2^{T}x + b_2 \ge a_3^{T}x + b_3 \\
& a_1^{T}x + b_1 - a_2^{T}x - b_2 \le 0
\end{aligned}
```

以及

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & \bar Ax - \bar b \preceq 0 \\
& Hx - g = 0 \\
& a_2^{T}x + b_2 \le a_3^{T}x + b_3 \\
& a_1^{T}x + b_1 - a_3^{T}x - b_3 \le 0
\end{aligned}
```

然后取目标值较小的那个解。

注意两个 LP 在边界 $a_2^Tx + b_2 = a_3^Tx + b_3$ 上重叠，所以「取小」不会漏掉最优解。这是**穷举析取分支**的标准做法：分支只有 2 个时直接解 2 次；分支数为 $k$ 时就要解 $k$ 次（指数爆炸的种子）。

## Slide 9 · 求对偶问题的标准流程

- primal problem：

```math
\begin{aligned}
\text{maximize} \quad & f_0(x) \\
\text{subject to} \quad & f(x) \preceq 0 \\
& h(x) = 0
\end{aligned}
```

- Lagrangian：$L(x,\lambda,\nu) = f_0(x) + \lambda^{T}f(x) + \nu^{T}h(x)$
- Lagrange dual function：$g(\lambda,\nu) = \inf_x L(x,\lambda,\nu)$
- dual problem：

```math
\begin{aligned}
\text{maximize} \quad & g(\lambda,\nu) \\
\text{subject to} \quad & \lambda \succeq 0
\end{aligned}
```

这四行是整个对偶理论的骨架。要记住的机制：$g$ 是「一族 affine 函数（对 $(\lambda,\nu)$）的逐点下确界」，所以 $g$ 必然是 **concave** 的——这就是对偶问题「最大化 $g$」总是凸问题的原因，与原问题是否凸无关。weak duality（$d^\star \le p^\star$）由此自动成立。

## Slide 10 · 例：熵最大化

```math
\begin{aligned}
\text{minimize} \quad & f_0(x) = \sum_{i=1}^{n} x_i \log x_i \\
\text{subject to} \quad & Ax \preceq b \\
& \mathbf{1}^{T}x = 1
\end{aligned}
```

解答：

- Lagrangian：

```math
L(x,\lambda,\nu) = f_0(x) + \lambda^{T}(Ax - b) + \nu(\mathbf{1}^{T}x - 1)
```

- 求 Lagrange dual function：

```math
\begin{aligned}
g(\lambda,\nu) &= \inf_x \left( f_0(x) + \lambda^{T}(Ax-b) + \nu(\mathbf{1}^{T}x-1) \right) \\
&= -b^{T}\lambda - \nu - \sup_x \left( (-A^{T}\lambda - \nu\mathbf{1})^{T}x - f_0(x) \right) \\
&= -b^{T}\lambda - \nu - f_0^{*}(-A^{T}\lambda - \nu\mathbf{1})
\end{aligned}
```

其中

```math
f_0^{*}(y) = \sup_x \left( y^{T}x - f_0(x) \right) = \sum_{i=1}^{n} e^{y_i - 1}
```

这一步是「用共轭函数把 inf 算完」的标准套路：把 Lagrangian 整理成「$y^{T}x - f_0(x)$」的形式，那个 $\sup$ 就是 $f_0$ 的共轭，闭式已知。负熵 $x\log x$ 的共轭是 $e^{y-1}$——两者互为 Legendre 变换。

## Slide 11 · 整理出对偶问题

- 得到对偶问题

```math
\begin{aligned}
\text{maximize} \quad & -b^{T}\lambda - \nu - \sum_{i=1}^{n} e^{-a_i^{T}\lambda - \nu - 1} \\
\text{subject to} \quad & \lambda \succeq 0
\end{aligned}
```

- 化简：先在 $\nu$ 上最小化 $g(\lambda,\nu)$（即 $\nu^\star = \log\sum_{i=1}^{n} e^{-a_i^{T}\lambda} - 1$）：

```math
\begin{aligned}
\text{maximize} \quad & -\log\left( \sum_{i=1}^{n} e^{-a_i^{T}\lambda} \right) - b^{T}\lambda \\
\text{subject to} \quad & \lambda \succeq 0
\end{aligned}
```

- 最终得到一个 convex form 的 GP（为什么？）

为什么是 GP（geometric program）：目标里的 $-\log\sum e^{-a_i^T\lambda}$ 是 log-sum-exp 取负（concave），$-b^T\lambda$ 是 affine，约束 $\lambda \succeq 0$ 是单调的——把 $\lambda$ 看成 $\log$ 变量后就是标准的 GP 形式。$-\log\sum\exp$ 这类结构在「熵 / 配分函数 / 极大似然」的对偶里几乎必然出现。

## Slide 12 · 作业提示 P4.29

- 怎么处理 $\operatorname{prob}(c^{T}x \ge \alpha)$？

  见 robust LP 例子（通过 SOCP 的随机方法）：

```math
\operatorname{prob}(c^{T}x \ge \alpha) = 1 - \Phi\left( \frac{\alpha - \bar c^{T}x}{\sqrt{x^{T}\Sigma x}} \right)
```

- 怎么处理非凸/非凹的目标？

  $\Phi(u)$ 关于 $u$ 单调递增，把目标变换成 quasiconvex 问题再解。

## Slide 13 · FIR 滤波器设计提示

- 怎么表示 (b) 中的目标 $\omega_c$？

  回想 HW3 里的 approximation width（近似宽度）问题：

```math
W(x) = \sup\left\{ T \ \middle|\ \left\lvert x_1 f_1(t) + \cdots + x_n f_n(t) - f_0(t) \right\rvert \le \epsilon \ \text{for} \ 0 \le t \le T \right\}
```

† 原 PDF 此式把求和项误抽成 `x1f1(t) + ... + x1f1(t)`（首末项相同），按其含义还原为 $x_1f_1(t) + \cdots + x_nf_n(t) - f_0(t)$。

- 怎么表示 (c) 中的目标 $N$？

  把长度为 $N$ 的滤波器用系数 $a_i$ 表示出来，然后套用关于 $\omega_c$ 的提示。
