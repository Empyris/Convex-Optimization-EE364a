# EE364a Review Session 5（复习课 5）

> 源文件：`04-补充材料/复习课 Review 5.pdf`，EE364a 复习课第 5 次，20 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## Slide 1 · 通知

- HW1、HW2 已批改。
- HW4 的解答已发（看 additional problem 1 的解法）。
- SCPD 电话答疑：每周二 18:00–19:00（650-723-1156）。

## Slide 2 · complementary slackness（互补松弛）

考虑（不必是凸的）优化问题

```math
\begin{aligned}
\text{minimize} \quad & f_0(x) \\
\text{subject to} \quad & f_i(x) \le 0, \quad i = 1,\dots,m \\
& h_i(x) = 0, \quad i = 1,\dots,p
\end{aligned}
```

设 $x^\star$ 与 $(\lambda^\star,\nu^\star)$ 分别是原问题与对偶问题的最优点，并假定 strong duality 成立（即 $p^\star = d^\star$）。于是

```math
\begin{aligned}
f_0(x^\star) &= g(\lambda^\star,\nu^\star) \\
&= \inf_x \left( f_0(x) + \sum_{i=1}^{m}\lambda^\star_i f_i(x) + \sum_{i=1}^{p}\nu^\star_i h_i(x) \right) \\
&\le f_0(x^\star) + \sum_{i=1}^{m}\lambda^\star_i f_i(x^\star) + \sum_{i=1}^{p}\nu^\star_i h_i(x^\star) \\
&\le f_0(x^\star)
\end{aligned}
```

这串不等式是整讲的发动机，值得逐行读：**第一行**是强对偶假设；**第二行**是 $g$ 的定义；**第三行**把 inf 换成具体的 $x^\star$（inf ≤ 任一点的值）；**第四行**用 $f_i(x^\star) \le 0$、$\lambda^\star_i \ge 0$、$h_i(x^\star) = 0$ 说明加出来的项非正。首尾都是 $f_0(x^\star)$，所以**每一步都必须取等号**——这正是下面所有结论的来源。

## Slide 3 · 三个结论

- $x^\star$ 在 $x$ 上最小化 $L(x,\lambda^\star,\nu^\star)$（注意 $L(x,\lambda^\star,\nu^\star)$ 可能还有别的极小点）。
- 另一个结论：

```math
\sum_{i=1}^{m}\lambda^\star_i f_i(x^\star) = 0
```

这是什么意思？答案：

```math
\lambda^\star_i f_i(x^\star) = 0, \quad i = 1,\dots,m
```

等价地：

```math
\lambda^\star_i \gt 0 \Rightarrow f_i(x^\star) = 0, \qquad f_i(x^\star) \lt 0 \Rightarrow \lambda^\star_i = 0
```

这就是 complementary slackness 的字面含义：**「约束松（$f_i \lt 0$）」与「乘子紧（$\lambda_i \gt 0$）」不能同时成立**。物理上，$\lambda_i$ 是这条约束的「价格」；一条没起作用的约束不该有价格。

## Slide 4 · 例：矩形上的线性函数最小化

熟悉的问题：

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & 0 \preceq x \preceq 1
\end{aligned}
```

- 解是什么？

答案：若 $c_i \gt 0$ 则 $x^\star_i = 0$；若 $c_i \lt 0$ 则 $x^\star_i = 1$；若 $c_i = 0$ 则 $0 \le x^\star_i \le 1$。

- 换个视角看：把对偶变量 $\lambda$ 配给约束 $0 \preceq x$，$\mu$ 配给 $x \preceq 1$。Lagrangian 为

```math
L(x,\lambda,\mu) = c^{T}x - \lambda^{T}x + \mu^{T}(x - \mathbf{1})
```

它在 $c = \lambda - \mu$ 时有界。任何对偶最优点 $(\lambda^\star,\mu^\star)$ 必满足 $c = \lambda^\star - \mu^\star$。

有界的条件是从 $L$ 里提取 $x$ 的系数得到的：$L = (\lambda - \mu - c)^{T}x + \text{const}$（符号按本页写法），若该系数不为零，$x$ 沿反方向走就得到 $-\infty$。**「对偶函数有界」=「$x$ 的系数为零」**，这条模式在后面会反复出现。

## Slide 5 · 用互补松弛定出乘子

- 若 $c_i \gt 0$，关于 $\lambda^\star_i x^\star_i$ 与 $\mu^\star_i$ 能说什么？

答案：$\lambda^\star_i \gt 0$，由互补松弛得 $x^\star_i = 0$，因此 $\mu^\star_i = 0$。

- 若 $c_i \lt 0$ 呢？

答案：$\mu^\star_i \gt 0$，由互补松弛得 $x^\star_i = 1$，因此 $\lambda^\star_i = 0$。

- $c_i = 0$ 时呢？

答案：此时 $\lambda^\star_i - \mu^\star_i = 0$。但不能同时有 $\lambda^\star_i \gt 0$ 与 $\mu^\star_i \gt 0$，因为那会同时要求 $x_i = 0$ 与 $x_i = 1$。所以必须有 $\lambda^\star_i = 0$、$\mu^\star_i = 0$。

- 能写出 $\lambda^\star$、$\mu^\star$ 吗？

答案：能。$\lambda^\star$ 是 $c$ 的正部，$\mu^\star$ 是 $c$ 的负部，即 $\lambda^\star = \max(c,0)$、$\mu^\star = \min(c,0)$。

这个例子把互补松弛当成**代数工具**用了一遍：未知量是 $x^\star, \lambda^\star, \mu^\star$，方程只有 $c = \lambda^\star - \mu^\star$ 和两条互补条件，但分段讨论后解是唯一的。**互补松弛提供的是「哪一对必须为零」的组合信息**，往往比数值条件更有力。

## Slide 6 · 乘子作为敏感度

- Lagrange 乘子 $\lambda$、$\nu$ 也是约束在最优点「有多紧」的度量。例如把第一条约束放松成 $-u_1 \le x_1$，则

```math
\lambda^\star_1 = -\left.\frac{\partial p^\star}{\partial u_1}\right|_{u_1 = 0}
```

最优 Lagrange 乘子是**最优值对约束扰动的局部敏感度**。

这是「影子价格（shadow price）」的数学表述：$\lambda^\star_i$ 告诉你「把第 $i$ 条约束放松一点点，最优值能改善多少」。工程上正是靠它判断「该先修哪个约束」。

## Slide 7 · 从对偶最优构造原问题最优

设强对偶成立（$p^\star = d^\star$，且二者都可达）。

- 什么时候能从对偶最优点 $(\lambda^\star,\nu^\star)$ 找到原问题最优点 $x^\star$？

考虑在 $(\lambda^\star,\nu^\star)$ 处取值的 Lagrangian：

```math
L(x,\lambda^\star,\nu^\star) = f_0(x) + \sum_{i=1}^{m}\lambda^\star_i f_i(x) + \sum_{i=1}^{p}\nu^\star_i h_i(x)
```

设 $L(x,\lambda^\star,\nu^\star)$ 的最小点 $\tilde x$ **唯一**。因为 $x^\star$ 也最小化 $L(x,\lambda^\star,\nu^\star)$，所以必有 $\tilde x = x^\star$。

唯一性在这里不可省：若不唯一，最小点集合里可能混着非原问题最优的点（下一页的 LP 例子正是如此）。

## Slide 8 · 例：多面体上的最小范数解

```math
\begin{aligned}
\text{minimize} \quad & x^{T}x \\
\text{subject to} \quad & Ax \preceq b
\end{aligned}
```

其中 $x \in \mathbb{R}^{1000}$、$A \in \mathbb{R}^{10\times 1000}$，并假设 $A$ 行满秩。

Lagrangian：

```math
L(x,\lambda) = x^{T}x + \lambda^{T}(Ax - b)
```

其最小点为 $x = -(1/2)A^{T}\lambda$。对偶问题可写成

```math
\begin{aligned}
\text{maximize} \quad & -(1/4)\lambda^{T}AA^{T}\lambda - b^{T}\lambda \\
\text{subject to} \quad & \lambda \succeq 0
\end{aligned}
```

- 强对偶成立吗？

答案：成立，因为我们可以解 $Ax = b$（可行域非空，Slater 条件满足）。

## Slide 9 · 构造原问题解

- 设 $\lambda^\star$ 是对偶问题的最优解，能找到原问题最优点吗？若可以，唯一吗？

答案：能，$\tilde x = -(1/2)A^{T}\lambda^\star$ 最小化 Lagrangian，而且 $\tilde x$ 唯一，所以 $\tilde x = x^\star$。

- 在这个例子里，给定对偶最优 $\lambda^\star$ 可以唯一构造出原问题最优 $x^\star$。
- 原问题有多少变量？答：1000。
- 对偶问题有多少变量？答：10。
- 这就是「先解对偶、再从对偶解构造原问题解」的一个优势。但后面会看到，如果充分利用原问题的结构，解这两个问题所花的时间差不多。

最后一句很重要，它校准了「对偶更小所以更快」这个直觉：**对偶问题的变量少，但每步迭代往往更贵**（$AA^T$ 是稠密的、约束更复杂），所以规模差异并不自动变成时间差异。真正决定速度的是能否利用稀疏性。

## Slide 10 · 例：线性规划

现在考虑

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & Ax \preceq b
\end{aligned}
```

其中 $A$ 是瘦高且行满秩的。还假设强对偶成立且 $p^\star$、$d^\star$ 可达。

Lagrangian：

```math
L(x,\lambda) = c^{T}x + \lambda^{T}(Ax - b)
```

它有界当且仅当 $A^{T}\lambda + c = 0$。对偶问题可写成

```math
\begin{aligned}
\text{maximize} \quad & -b^{T}\lambda \\
\text{subject to} \quad & A^{T}\lambda + c = 0 \\
& \lambda \succeq 0
\end{aligned}
```

## Slide 11 · LP 的反例：构造不唯一

- 能从 $\lambda^\star$ 通过最小化 Lagrangian 得到 $x^\star$ 吗？

答案：不能。此时 $L(x,\lambda^\star) = -b^{T}\lambda^\star$，**任何** $x$ 都最小化 $L(x,\lambda^\star)$，但不是每个 $x$ 都是原问题最优。

- 有别的办法吗？

答案：用互补松弛。若 $\lambda^\star_i \gt 0$，则必有 $a_i^{T}x^\star = b_i$。所以若由此得到的线性方程组解唯一，它就是原问题最优点。

- 结论：**即使强对偶成立，也并非总能从对偶最优解构造出原问题最优解。**

这个反例的价值在于划清边界：Slide 7 的结论依赖「Lagrangian 最小点唯一」，而 LP 恰好是平坦的（$x$ 的系数为零，Lagrangian 对 $x$ 完全无感）。这时必须借助互补松弛给出的**等式组**来定位顶点——这正是单纯形法读对偶信息的原理。

## Slide 12 · 择一定理（theorems of alternatives）

想判定下面这组（不必是凸的）线性不等式与等式的可行性：

```math
f_i(x) \le 0,\ i = 1,\dots,m, \qquad h_i(x) = 0,\ i = 1,\dots,p \tag{1}
```

假定区域 $D = \bigcap_{i=1}^{m}\operatorname{dom} f_i \cap \bigcap_{i=1}^{p}\operatorname{dom} h_i$ 非空。可以把问题写成

```math
\begin{aligned}
\text{minimize} \quad & 0 \\
\text{subject to} \quad & f_i(x) \le 0, \quad i = 1,\dots,m \\
& h_i(x) = 0, \quad i = 1,\dots,p
\end{aligned}
```

于是

```math
p^\star = \begin{cases} 0 & (1) \ \text{is feasible} \\ \infty & (1) \ \text{is infeasible} \end{cases}
```

把可行性问题写成「最小化 0」的妙处：最优值恰好变成可行性的指示器，于是对偶理论可以直接搬过来用。

## Slide 13 · 对偶函数

对偶函数是

```math
g(\lambda,\nu) = \inf_{x \in D}\left( \sum_{i=1}^{m}\lambda_i f_i(x) + \sum_{i=1}^{p}\nu_i h_i(x) \right)
```

- 若存在 $\lambda \succeq 0$ 与 $\nu$ 使 $g(\lambda,\nu) \gt 0$，会怎样？

答案：$d^\star = \infty$。

- 若不存在这样的 $(\lambda,\nu)$ 呢？

答案：$d^\star = 0$。

机制：$d^\star$ 是对偶问题（最大化 $g$、约束 $\lambda \succeq 0$）的最优值。若某个可行对偶点让 $g \gt 0$，则 $d^\star \gt 0$；但 $g$ 是「一族仿射函数的 inf」，若它能取正值，沿该方向放大就趋于 $+\infty$——所以只能是 $d^\star = \infty$。

## Slide 14 · 弱择一

于是

```math
d^\star = \begin{cases} \infty & \lambda \succeq 0,\ g(\lambda,\nu) \gt 0 \ \text{is feasible} \\ 0 & \lambda \succeq 0,\ g(\lambda,\nu) \gt 0 \ \text{is infeasible} \end{cases}
```

回忆 $d^\star \le p^\star$。若 (1) 可行，则 $p^\star = 0$，故 $d^\star = 0$，这意味着系统

```math
\lambda \succeq 0, \quad g(\lambda,\nu) \gt 0 \tag{2}
```

不可行。若 (2) 可行，则 $d^\star = \infty$，这意味着 $p^\star = \infty$，于是 (1) 不可行。注意：**两个系统可能都不可行**。

- (1) 与 (2) 称为 weak alternatives（弱择一），因为两者至多一个可行。
- 若两者恰有一个可行，则称为 strong alternatives（强择一）。

## Slide 15 · 严格不等式的差别

- 对择一定理来说，不等式系统是否严格（strict）会有影响。例如若有系统

```math
f_i(x) \lt 0,\ i = 1,\dots,m, \qquad h_i(x) = 0,\ i = 1,\dots,p \tag{3}
```

那么 (2) 就不再是弱择一；对应的弱择一变成

```math
\lambda \succeq 0, \quad \lambda \ne 0, \quad g(\lambda,\nu) \ge 0 \tag{4}
```

严格性为什么改变结论：非严格版本里「$g \gt 0$」可以用乘子的缩放来放大，而严格版本允许 $g = 0$ 的情形也构成择一——因为严格不等式的可行性对应「存在一个正的 margin」，而 $g \ge 0$ 恰好刻画「不存在负 margin」。这就是为什么 (4) 里多了 $\lambda \ne 0$（排除平凡的零乘子）。

## Slide 16 · Farkas 引理

不等式系统

```math
Ax \preceq 0, \quad c^{T}x \lt 0
```

（$A \in \mathbb{R}^{m\times n}$、$c \in \mathbb{R}^n$）与不等式系统

```math
A^{T}y + c = 0, \quad y \succeq 0
```

是 strong alternatives。

- 怎么证明？

## Slide 17 · 证明

用 LP 对偶。考虑 LP

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & Ax \preceq 0
\end{aligned}
```

与其对偶

```math
\begin{aligned}
\text{maximize} \quad & 0 \\
\text{subject to} \quad & A^{T}y + c = 0 \\
& y \succeq 0
\end{aligned}
```

原 LP 是齐次的，所以：若原不等式系统不可行，则最优值为 0（原点是可行点），否则为 $-\infty$（沿可行方向可以无界下降）。对偶最优值：若对偶系统可行则为 0，否则为 $-\infty$。由于 $p^\star = d^\star$（为什么？——因为原问题可行域是包含原点的锥，Slater 条件在相对内部成立），两个系统是强择一。

## Slide 18 · 应用：套利（arbitrage）

考虑 $n$ 种资产，价格 $p_1,\dots,p_n$。投资期末资产价值为 $v_1,\dots,v_n$。$x_1,\dots,x_n$ 表示对每种资产的初始投资（$x_j \lt 0$ 表示欠 $-x_j$ 数量的资产 $j$）。

- 初始投资成本为 $p^{T}x$，期末价值为 $v^{T}x$。
- $v$ 不确定，有 $m$ 个可能情形 $v^{(1)},\dots,v^{(m)}$。若第 $i$ 个情形发生，期末价值为 $v^{(i)T}x$。
- 若存在投资 $x$ 使 $p^{T}x \lt 0$ 且 $v^{(i)T}x \ge 0$（$i = 1,\dots,m$），则称存在 arbitrage（套利）。

套利的定义值得读两遍：**期初净收入（$p^Tx \lt 0$ 表示买东西还倒赚钱）、期末在所有情形下都不亏**。这是严格意义上的「白拿钱」，与「有风险的高收益」完全不是一回事。

## Slide 19 · 无套利假设与 Farkas

- 金融里常假设无套利，即不等式系统

```math
Vx \succeq 0, \quad p^{T}x \lt 0
```

不可行（$V$ 的行是 $v^{(1)T},\dots,v^{(m)T}$）。

- 由 Farkas 引理，上述系统不可行当且仅当存在 $y$ 使

```math
V^{T}y = p, \quad y \succeq 0
```

- 设 $V$ 已知，除最后一个价格 $p_n$ 外所有价格已知。想找出与无套利假设相容的 $p_n$ 集合。这是什么类型的集合？

解答：显然必须有 $p \succeq 0$，这与直觉一致。该集合必是一个**区间**（它是多面体在 $\mathbb{R}$ 上的投影）。可以用一对 LP 求出这个区间。

这一步是 Farkas 引理最漂亮的应用：$V^{T}y = p$、$y \succeq 0$ 说的是「价格向量 $p$ 落在 $V$ 的行向量（各情形的期末价值）生成的锥里」——金融上这对应「存在一个非负的 state price（状态价格）向量」。所以「无套利」$\iff$「存在正的定价测度」，这与资产定价第一基本定理完全一致。

## Slide 20 · 求 $p_n$ 的上下界

求最小 $p_n$，解

```math
\begin{aligned}
\text{minimize} \quad & p_n \\
\text{subject to} \quad & V^{T}y = p \\
& y \succeq 0
\end{aligned}
```

求最大 $p_n$，把同一个 LP 改成最大化。

两个 LP 的可行域相同（一个多面体），目标函数是同一个坐标，所以它们给出的正是这个多面体在该坐标上的投影区间端点——这就是「解一对 LP 得到区间」的具体含义。
