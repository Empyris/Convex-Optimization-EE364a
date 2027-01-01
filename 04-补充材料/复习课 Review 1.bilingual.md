# EE364a Review Session 1（复习课 1）

> 源文件：`04-补充材料/复习课 Review 1.pdf`，EE364a 复习课第 1 次，12 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## Slide 1 · 行政信息

- office hour：周二 16:00–18:00，周三 16:00–20:00，Packard 277。
- review session 内容：例题与作业提示。
- 作业每周四 17:00 前交。
- 工作人员邮箱：ee364a-win0708-staff@lists.stanford.edu。

## Slide 2 · 组合（combination）与包（hull）

$y = \theta_1 x_1 + \cdots + \theta_k x_k$ 称为：

- $x_1,\dots,x_k$ 的 linear combination（线性组合）
- 若 $\sum_i \theta_i = 1$，称为 affine combination（仿射组合）
- 若 $\sum_i \theta_i = 1$ 且 $\theta_i \ge 0$，称为 convex combination（凸组合）
- 若 $\theta_i \ge 0$，称为 conic combination（锥组合）

$S = \{x_1,\dots,x_k\}$ 的（linear / affine / …）hull 就是 $S$ 中元素所有（linear / affine / …）组合构成的集合：

| hull | 记号 |
|---|---|
| linear hull | $\operatorname{span}(S)$ |
| affine hull | $\operatorname{aff}(S)$ |
| convex hull | $\operatorname{conv}(S)$ |
| conic hull | $\operatorname{cone}(S)$ |

四个定义的差别只在**对系数加什么约束**：无约束（linear）、和为 1（affine）、和为 1 且非负（convex）、只需非负（conic）。所以包含关系是「约束越少、集合越大」。

## Slide 3 · 简单关系与例子

关系：

```math
\operatorname{conv}(S) \subseteq \operatorname{aff}(S) \subseteq \operatorname{span}(S), \qquad
\operatorname{conv}(S) \subseteq \operatorname{cone}(S) \subseteq \operatorname{span}(S)
```

例子：$S = \{(1,0,0),(0,1,0),(0,0,1)\} \subseteq \mathbb{R}^3$，它的四种 hull 分别是什么？

- linear hull：$\mathbb{R}^3$
- affine hull：过 $(1,0,0)$、$(0,1,0)$、$(0,0,1)$ 的超平面
- convex hull：以 $(1,0,0)$、$(0,1,0)$、$(0,0,1)$ 为顶点的三角形
- conic hull：$\mathbb{R}^3_+$

这个例子把四种 hull 的「体量」摆在一起：span 是整空间（3 维）、affine 是平面（2 维）、convex 是三角形（有界 2 维）、cone 是正卦限（3 维但只有八分之一）。**conic hull 的维数可以和 span 一样，但形状被非负性切掉了一大块。**

## Slide 4 · 重要规则

- 交集：若对 $\alpha \in A$ 每个 $S_\alpha$ 都是（subspace / affine / convex / convex cone），则 $\bigcap_{\alpha \in A} S_\alpha$ 也是。

  例子：polyhedron（多面体）是有限多个 halfspace（半空间）与 hyperplane 的交。

- 保凸函数：例子有 affine、perspective、linear fractional 函数。若 $C$ 凸，$f$ 是 affine / perspective / linear fractional 函数，则 $f(C)$ 凸、$f^{-1}(C)$ 凸。

这条「交集保凸」是凸集理论最基础的工具：几乎所有具体凸集（多面体、半正定锥、norm ball）都是用「交集」或「保凸映射的原像」定义的——因为交集保凸不需要任何附加条件，而并集连两个半空间都保不住。

## Slide 5 · 量化测量（quantized measurement）

考虑测量设置

```math
y = 0.1\,\lfloor 10Ax \rfloor
```

其中 $x \in \mathbb{R}^2$ 是输入，$y \in \mathbb{R}^5$ 是测量，$A \in \mathbb{R}^{5\times 2}$。

给定测量 $y$，想找出与测量**相容**的输入集合，即

```math
X = \{ x \mid 0 \le a_i^{T}x - y_i \le 0.1,\ i = 1,\dots,5 \}
```

我们可以通过模拟来探索这个集合：在平面里画点，落在 $X$ 内的就画出来。随机取 $x \in \mathbb{R}^2$，若它与 $y$ 相容就画出 $x$，重复多次。下图中蓝色圆圈是 $X$ 内的点，红点是 least squares 解 $x_{\text{ls}} = A^{\dagger}y$。

`floor` 的作用机制值得看清：量化把「等式 $y = Ax$」变成「区间 $y_i \le a_i^Tx \le y_i + 0.1$」，于是每条测量从超平面变成一块 slab（板），5 条 slab 相交就是多面体。**量化把等式约束放松成了双侧不等式**，这正是它能用凸集/线性规划处理的原因。

## Slide 6 · 可行集散点图

[Figure 1：$x_1$–$x_2$ 平面散点图（横轴 0–2，纵轴 1.8–3.4），蓝色圆圈密集落在一个狭长多边形区域内，中间有一个红点（最小二乘解 $x_{\text{ls}}$），它在多边形内部但不在中心。]

## Slide 7 · $X$ 是多面体

从模拟结果猜测 $X$ 是一个 polyhedron，即 $X = \{x \mid Fx \le g\}$。容易验证：

```math
F = \begin{bmatrix} -a_1^{T} \\ a_1^{T} \\ \vdots \\ -a_5^{T} \\ a_5^{T} \end{bmatrix}, \qquad
g = \begin{bmatrix} -y_1 \\ y_1 + 0.1 \\ \vdots \\ -y_5 \\ y_5 + 0.1 \end{bmatrix}
```

每一条测量贡献两行：$a_i^{T}x \ge y_i$ 与 $a_i^{T}x \le y_i + 0.1$。$F$ 有 $10$ 行而 $x$ 只有 2 维，所以这个多面体是 10 个半平面围出的多边形——散点图里的狭长形状就是这么来的。

## Slide 8 · 二次不等式的解集

设 $C \subseteq \mathbb{R}^n$ 是二次不等式的解集

```math
C = \{ x \in \mathbb{R}^n \mid x^{T}Ax + b^{T}x + c \le 0 \}
```

其中 $A \in S^n$、$b \in \mathbb{R}^n$、$c \in \mathbb{R}$。

- 证明：若 $A \succeq 0$，则 $C$ 是凸的。

证明思路：只需说明 $C$ 与任意直线 $\{\hat x + tv \mid t \in \mathbb{R}\}$ 的交是凸的。展开得

```math
(\hat x + tv)^{T}A(\hat x + tv) + b^{T}(\hat x + tv) + c = \alpha t^2 + \beta t + \gamma
```

其中

```math
\alpha = v^{T}Av, \qquad \beta = b^{T}v + 2\hat x^{T}Av, \qquad \gamma = c + b^{T}\hat x + \hat x^{T}A\hat x
```

## Slide 9 · 证明完成

$C$ 与由 $\hat x$、$v$ 确定的直线的交集是

```math
\{ \hat x + tv \mid \alpha t^2 + \beta t + \gamma \le 0 \}
```

它在 $\alpha \ge 0$ 时是凸的。若 $A \succeq 0$，则对任意 $v$ 都有 $\alpha = v^{T}Av \ge 0$。

证明的巧妙之处在于**把「集合凸性」归约成「一维二次不等式的解集是区间」**：凸性的定义只要求「与任意直线相交为凸」，而一维情形下 $t$ 的可行集是二次不等式解集，$\alpha \ge 0$ 时它是区间（可以是空集、单点、有界或无界区间），全都凸。$\alpha < 0$ 时解集是两条射线之外的部分，非凸。

## Slide 10 · Voronoi 集与多面体分解

设 $x_0,\dots,x_K \in \mathbb{R}^n$。考虑比其它 $x_i$ 更靠近 $x_0$（Euclidean norm 意义下）的点集：

```math
V = \{ x \in \mathbb{R}^n \mid \lVert x - x_0 \rVert_2 \le \lVert x - x_i \rVert_2,\ i = 1,\dots,K \}
```

- $V$ 是什么类型的集合？

答案：$V$ 是 polyhedron，可写成 $V = \{x \mid Ax \preceq b\}$，其中

```math
A = 2\begin{bmatrix} x_1 - x_0 \\ x_2 - x_0 \\ \vdots \\ x_K - x_0 \end{bmatrix}, \qquad
b = \begin{bmatrix} x_1^{T}x_1 - x_0^{T}x_0 \\ x_2^{T}x_2 - x_0^{T}x_0 \\ \vdots \\ x_K^{T}x_K - x_0^{T}x_0 \end{bmatrix}
```

（自行验证！）

机制：$\lVert x - x_0\rVert_2^2 \le \lVert x - x_i\rVert_2^2$ 两边展开后 $x^{T}x$ 相消，只剩线性不等式 $(x_i - x_0)^{T}x \le \frac{1}{2}(x_i^{T}x_i - x_0^{T}x_0)$。**平方距离比较 = 线性不等式**，这是 Voronoi 图（以及 k-means 的 assignment 步）能写成 LP 的根本原因。

## Slide 11 · outer product 的 conic hull

考虑秩为 $k$ 的 outer product 集合

```math
\{ XX^{T} \mid X \in \mathbb{R}^{n\times k},\ \operatorname{rank} X = k \}
```

用简单的话描述它的 conic hull。

解答：$XX^{T} \succeq 0$ 且 $\operatorname{rank}(XX^{T}) = k$。这类矩阵的正组合秩**最多到 $n$，但不会低于 $k$**。事实上，设 $A$、$B$ 是秩为 $k$ 的半正定矩阵，假设 $v \in \mathcal{N}(A + B)$，则

```math
(A + B)v = 0 \iff v^{T}(A+B)v = 0 \iff v^{T}Av + v^{T}Bv = 0
```

由此得到

```math
v^{T}Av = 0 \iff Av = 0, \qquad v^{T}Bv = 0 \iff Bv = 0
```

因此 $\mathcal{N}(A+B)$ 中任何向量必在 $\mathcal{N}(A)$ 与 $\mathcal{N}(B)$ 中。

## Slide 12 · 结论

这说明 $\dim \mathcal{N}(A+B)$ 不可能大于 $\dim \mathcal{N}(A)$ 或 $\dim \mathcal{N}(B)$，故半正定矩阵的正组合**只会增加秩**。

于是秩为 $k$ 的 outer product 集合的 conic hull，等于**秩不小于 $k$ 的半正定矩阵集合加上零矩阵**。

这里的关键技巧是「用零空间（null space）比较秩」：秩 $= n - \dim\mathcal{N}$，所以「秩只增不减」等价于「零空间只缩不涨」。而后者的证明只用到了 $A + B$ 半正定这一个事实——若非负系数加权，$v^{T}Av \ge 0$ 与 $v^{T}Bv \ge 0$ 之和为零就迫使两者都为零。
