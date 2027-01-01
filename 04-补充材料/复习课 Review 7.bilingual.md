# EE364a Review Session 7（复习课 7）

> 源文件：`04-补充材料/复习课 Review 7.pdf`，EE364a 复习课第 7 次，24 页。行内双语；数学行内 `$...$`、块级 ```math 围栏；MATLAB 代码逐字保留、注释译中文。

## 本讲提纲

- derivatives and chain rule（导数与链式法则，教材附录 A.4）
- numerical linear algebra（数值线性代数，教材附录 C）
  - factor and solve method（分解—求解方法）
  - exploiting structure and sparsity（利用结构与稀疏性）

## Slide 2 · 导数与梯度

当 $f$ 是实值函数（$f : \mathbb{R}^n \to \mathbb{R}$）时，导数 $Df(x)$ 是一个 $1\times n$ 矩阵，即行向量。

- 它的转置称为函数的 gradient：$\nabla f(x) = Df(x)^{T}$，是（列）向量，即 $\mathbb{R}^n$ 中的元素。
- 其分量是 $f$ 的偏导数：$\nabla f(x)_i = \frac{\partial f(x)}{\partial x_i}$，$i = 1,\dots,n$。
- $f$ 在点 $x$ 的一阶近似可写成（关于 $z$ 的 affine 函数）：

```math
f(x) + \nabla f(x)^{T}(z - x)
```

「行向量 vs 列向量」这个约定不是形式主义：它让 chain rule 变成纯粹的矩阵乘法（$Dg \cdot Df$ 的维度自然对上），而把「梯度」统一成列向量，是为了让 Hessian 的二次型 $\nabla f^{T} H \nabla f$ 写得出来。数值优化里所有公式都靠这套约定自洽。

## Slide 3 · 例：log-sum-exp 的梯度

求 $g : \mathbb{R}^m \to \mathbb{R}$、$g(y) = \log\sum_{i=1}^{m}\exp(y_i)$ 的梯度。

解答：

```math
\nabla g(y) = \frac{1}{\sum_{i=1}^{m}\exp y_i}\begin{bmatrix} \exp y_1 \\ \vdots \\ \exp y_m \end{bmatrix}
```

这个梯度有一个漂亮的解释：它正好是 **softmax 权重**——每个分量是 $\exp(y_i)/\sum_j \exp(y_j)$，非负且和为 1。所以 log-sum-exp 天然是「最大值的光滑版本」：它的梯度是「谁最大的概率分布」。这也是 log-sum-exp 在机器学习里到处都是的原因。

## Slide 4 · 链式法则

设 $f : \mathbb{R}^n \to \mathbb{R}^m$、$g : \mathbb{R}^m \to \mathbb{R}^p$ 可微，定义 $h : \mathbb{R}^n \to \mathbb{R}^p$ 为 $h(x) = g(f(x))$，则

```math
Dh(x) = Dg(f(x))\,Df(x)
```

- 与 affine 函数复合：设 $g : \mathbb{R}^m \to \mathbb{R}^p$ 可微，$A \in \mathbb{R}^{m\times n}$、$b \in \mathbb{R}^m$，定义 $h : \mathbb{R}^n \to \mathbb{R}^p$ 为 $h(x) = g(Ax+b)$，则

```math
Dh(x) = Dg(Ax+b)\,A
```

当 $g$ 是实值函数（$p = 1$）时：

```math
\nabla h(x) = A^{T}\nabla g(Ax+b)
```

注意最后这条的形状：$A$ 出现在**前面**是 $Dh$，转置之后才变成 $\nabla h = A^{T}\nabla g$。这个「$A$ 变 $A^T$」是伴随（adjoint）关系，也正是反向传播里「前向用 $A$、反向用 $A^{T}$」的根源。

## Slide 5 · 例 A.2：复合后的梯度

求 $h : \mathbb{R}^n \to \mathbb{R}$、$h(x) = \log\sum_{i=1}^{m}\exp(a_i^{T}x + b_i)$ 的梯度，其中 $a_1,\dots,a_m \in \mathbb{R}^n$、$b_1,\dots,b_m \in \mathbb{R}$。

提示：$h$ 是 affine 函数 $Ax+b$ 与 $g(y) = \log\left(\sum_{i=1}^{m}\exp y_i\right)$ 的复合，其中 $A \in \mathbb{R}^{m\times n}$ 的行是 $a_1^{T},\dots,a_m^{T}$。

解答：先有

```math
\nabla g(y) = \frac{1}{\sum_{i=1}^{m}\exp y_i}\begin{bmatrix} \exp y_1 \\ \vdots \\ \exp y_m \end{bmatrix}
```

再由复合公式得

```math
\nabla h(x) = \frac{1}{\mathbf{1}^{T}z}A^{T}z
```

其中 $z_i = \exp(a_i^{T}x + b_i)$，$i = 1,\dots,m$。

把两步合起来看：内层产生 $z$（逐元素 exp），外层产生 $A^{T}z$（加权求和），分母归一化。整个表达式就是「对 $A$ 的行做 softmax 加权平均」——这与 Slide 3 的解释完全一致。

## Slide 6 · 二阶导数

当 $f$ 是实值函数时，二阶导数（或 Hessian 矩阵）$\nabla^2 f(x)$ 是 $n\times n$ 矩阵，分量为

```math
\nabla^2 f(x)_{ij} = \frac{\partial^2 f(x)}{\partial x_i \partial x_j}, \quad i,j = 1,\dots,n
```

- $f$ 在 $x$ 处（附近）的二阶近似是由下式定义的关于 $z$ 的二次函数：

```math
\hat f(z) = f(x) + \nabla f(x)^{T}(z-x) + \frac{1}{2}(z-x)^{T}\nabla^2 f(x)(z-x)
```

这个二次近似是 Newton 法的全部依据：每一步把目标替换成这个二次函数、求它的极小点，就得到 Newton step。

## Slide 7 · 二阶导数的链式法则

- 与标量函数复合：设 $f : \mathbb{R}^n \to \mathbb{R}$、$g : \mathbb{R} \to \mathbb{R}$，$h(x) = g(f(x))$，则

```math
\nabla^2 h(x) = g'(f(x))\nabla^2 f(x) + g''(f(x))\nabla f(x)\nabla f(x)^{T}
```

- 与 affine 函数复合：设 $g : \mathbb{R}^m \to \mathbb{R}$、$A \in \mathbb{R}^{m\times n}$、$b \in \mathbb{R}^m$，$h(x) = g(Ax+b)$，则

```math
\nabla^2 h(x) = A^{T}\nabla^2 g(Ax+b)\,A
```

第一条公式是「DCP 复合规则」的微积分基础：$g$ 递增凸 + $f$ 凸 $\Rightarrow$ $h$ 凸，靠的就是这里两项都非负（$g'\ge 0$、$g''\ge 0$、$\nabla^2f \succeq 0$，且 $\nabla f\nabla f^T \succeq 0$）。

## Slide 8 · 例 A.4：log-sum-exp 的 Hessian

求 $h(x) = \log\sum_{i=1}^{m}\exp(a_i^{T}x + b_i)$ 的 Hessian。

提示：对 $g(y) = \log\left(\sum_{i=1}^{m}\exp y_i\right)$ 有

```math
\nabla g(y) = \frac{1}{\sum_{i=1}^{m}\exp y_i}\begin{bmatrix} \exp y_1 \\ \vdots \\ \exp y_m \end{bmatrix}, \qquad
\nabla^2 g(y) = \operatorname{diag}(\nabla g(y)) - \nabla g(y)\nabla g(y)^{T}
```

解答：用与 affine 函数复合的链式法则，

```math
\nabla^2 h(x) = A^{T}\left( \frac{1}{\mathbf{1}^{T}z}\operatorname{diag}(z) - \frac{1}{(\mathbf{1}^{T}z)^2}zz^{T} \right)A
```

其中 $z_i = \exp(a_i^{T}x + b_i)$，$i = 1,\dots,m$。

括号里的矩阵是 $\operatorname{diag}(p) - pp^{T}$（$p$ 为 softmax 权重），它是**协方差矩阵**：$p$ 是概率分布，$\operatorname{diag}(p) - pp^{T} = \operatorname{Cov}(e_I)$（$I$ 服从 $p$ 的多项分布）。协方差矩阵恒半正定，所以 log-sum-exp 是凸的——这就是它凸性的矩阵层面证明。

## Slide 9 · 数值线性代数：factor-solve 方法

求解 $Ax = b$ 的 factor-solve 方法：

- 考虑 $n$ 个变量、$n$ 个方程的线性方程组，即 $A$ 是方阵。
- 计算代价为 $f + s$：
  - $f$ 是分解（factorization）的浮点运算次数
  - $s$ 是求解步（solve）的浮点运算次数
- 一次分解 + $k$ 次求解的总代价是 $f + ks$。

这个「$f + ks$」是整讲的记账框架，也是最实用的工程直觉：**分解贵、求解便宜**。所以只要要对同一个 $A$ 解多次，就一定要缓存分解；反之只解一次就直接用高斯消元。

## Slide 10 · LU 分解

- 非奇异矩阵可分解为 $A = PLU$。
- $f = (2/3)n^3$（高斯消元）。
- $s = 2n^2$（前代与回代）。
- 例如，算 $n\times n$ 矩阵的逆的代价是 $f + ns = (8/3)n^3$（为什么？）

解答：

- 把 $AX = I$ 写成 $A[x_1\ \cdots\ x_n] = [e_1\ \cdots\ e_n]$。
- 然后对 $i = 1,\dots,n$ 逐个解 $Ax_i = e_i$。

于是总代价 $= (2/3)n^3 + n\cdot 2n^2 = (2/3 + 2)n^3 = (8/3)n^3$。这个算式顺带说明一件事：**求逆比解一次方程贵 4 倍**（$8/3$ vs $2/3$），而且求逆还会丢掉精度与稀疏性——所以在数值计算里「永远不要显式求逆」。

## Slide 11 · Cholesky 分解

- 对称正定矩阵可分解为 $A = LL^{T}$。
- $f = (1/3)n^3$。
- $s = 2n^2$。
- 习题 9.31a：每 $N$ 次迭代只分解一次，但每次都求解：
  - 每 $N$ 步的计算量是 $f + s = (1/3)n^3 + 2n^2$ 次浮点运算
  - 其余各步的计算量是 $s = 2n^2$ 次浮点运算

Cholesky 的 $f$ 只有 LU 的一半（$(1/3)n^3$ vs $(2/3)n^3$），因为对称性让计算量减半、正定性让主元不需要选。这解释了为什么内点法里凡是能写成 $A^{T}DA$ 的地方都尽量保持对称正定。

## Slide 12 · 利用结构：各类型矩阵的计算代价

求解 $Ax = b$ 的计算代价：

| $A$ 的结构 | $f$ | $s$ |
|---|---|---|
| 无结构 | $(2/3)n^3$ | $2n^2$ |
| 对称正定 | $(1/3)n^3$ | $2n^2$ |
| 下三角 | 0 | $n^2$ |
| $k$ 带状（$\lvert i-j\rvert \gt k$ 时 $a_{ij} = 0$） | $4nk^2$ | $6nk$ |
| 分块对角（$m$ 块） | $(2/3)n^3/m^2$ | $2n^2/m$ |
| DFT（用 FFT 求解） | 0 | $5n\log n$ |

这张表是全讲最实用的一页，读法：**结构把 $n$ 的幂次降下来**。带状矩阵从 $n^3$ 降到 $nk^2$（$k = 1000$、$n = 10^6$ 时差 $10^9$ 倍）；分块对角把 $n^3$ 降成 $n^3/m^2$（本质是「$m$ 个小问题各自求解」）；DFT 则根本不需要分解（$f = 0$），直接 FFT 求解。稀疏性不是「优化技巧」，而是「能不能算」的分界线。

## Slide 13 · 分块消元（block elimination）

解

```math
\begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} b_1 \\ b_2 \end{bmatrix}
```

- 第一式 $A_{11}x_1 + A_{12}x_2 = b_1$ 给出 $x_1 = A_{11}^{-1}(b_1 - A_{12}x_2)$。
- 第二式于是变成

```math
(A_{22} - A_{21}A_{11}^{-1}A_{12})x_2 = b_2 - A_{21}A_{11}^{-1}b_1
```

- 若 $A_{11}$ 与 $S = A_{22} - A_{21}A_{11}^{-1}A_{12}$ 都容易求逆，就有加速。

$S$ 就是 Schur complement（舒尔补）。整个消元过程把 $(n_1+n_2)$ 规模的问题化成「一个 $n_1$ 问题 + 一个 $n_2$ 问题」——只要 $A_{11}$ 稀疏/带状，代价就能从三次降到更低次。

## Slide 14 · 例：分块对角

解

```math
\begin{bmatrix} A & 0 \\ 0 & B \end{bmatrix}x = \begin{bmatrix} b \\ c \end{bmatrix}
```

其中 $A \in \mathbb{R}^{n\times n}$、$B \in \mathbb{R}^{n\times n}$ 非奇异。

- 暴力方法的浮点运算次数？

解答：$(2/3)(2n)^3 = (16/3)n^3$。

- 怎么利用结构？

解答：

- 分块 $x = (x_1,x_2)$
- $x_1 = A^{-1}b$，$x_2 = B^{-1}c$
- 浮点运算次数：$2\cdot(2/3)n^3 = (4/3)n^3$

比值正好是 4 倍——**(2n)³ = 8n³**,而两块各 n³ 只需 2n³，所以结构带来 $8/2 = 4$ 倍加速。一般地，$m$ 块分块对角的加速比是 $m^2$。

## Slide 15 · 例：$m \gg n$ 的边角结构

解

```math
\begin{bmatrix} I & B \\ C & I \end{bmatrix}x = \begin{bmatrix} b_1 \\ b_2 \end{bmatrix}
```

其中 $B \in \mathbb{R}^{m\times n}$、$C \in \mathbb{R}^{n\times m}$，$m \gg n$，并假设整个矩阵非奇异。

- 暴力方法的浮点运算次数？

解答：$(2/3)(m+n)^3$。

- 怎么利用结构？

解答：

- 用分块消元得到

```math
(I - CB)x_2 = b_2 - Cb_1, \qquad x_1 = b_1 - Bx_2
```

- 浮点运算次数：构造 $I - CB$ 花 $2mn^2$，$b_2 - Cb_1$ 花 $2mn$，解 $x_2$ 花 $(2/3)n^3$，算 $x_1$ 花 $2mn$；总体复杂度是 $2mn^2$。

这页给出了「为什么要找小维度的 Schur 补」的量化理由：原问题是 $(m+n)^3$ 量级，而 $m \gg n$ 时 $(m+n)^3 \approx m^3$，改造后只有 $2mn^2$——从 $m^3$ 降到 $mn^2$，比值约 $m^2/n^2$，可以大到几个数量级。

## Slide 16-19 · 求解「几乎可分」的方程组

考虑下面 $2n+m$ 个方程的系统

```math
\begin{aligned}
Ax + By &= c \\
Dx + Ey + Fz &= g \\
Hy + Jz &= k
\end{aligned}
```

其中 $A, J \in \mathbb{R}^{n\times n}$、$B, H \in \mathbb{R}^{n\times m}$、$D, F \in \mathbb{R}^{m\times n}$、$E \in \mathbb{R}^{m\times m}$、$c, k \in \mathbb{R}^n$、$g \in \mathbb{R}^m$，且 $n \gt m$。

需要解的是

```math
\begin{bmatrix} A & B & 0 \\ D & E & F \\ 0 & H & J \end{bmatrix}\begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} c \\ g \\ k \end{bmatrix}
```

- 朴素做法：当成稠密矩阵处理。
- 可以利用结构：先重排方程与变量的顺序：

```math
\begin{bmatrix} A & 0 & B \\ 0 & J & H \\ D & F & E \end{bmatrix}\begin{bmatrix} x \\ z \\ y \end{bmatrix} = \begin{bmatrix} c \\ k \\ g \end{bmatrix}
```

现在系统看起来像「arrow」（箭头）系统，可以用分块消元高效求解。

关键动作是**把 $y$ 挪到最后**：重排之后，(x, z) 是「两翼」、$y$ 是「箭头」，于是先解两翼、再用一个关于 $y$ 的小系统收尾。矩阵乘法的结合性保证了「重排 = 相似变换」，不改变解。

推导过程：

- 因为

```math
\begin{bmatrix} A & 0 \\ 0 & J \end{bmatrix}\begin{bmatrix} x \\ z \end{bmatrix} + \begin{bmatrix} B \\ H \end{bmatrix}y = \begin{bmatrix} c \\ k \end{bmatrix}
```

所以

```math
\begin{bmatrix} x \\ z \end{bmatrix} = \begin{bmatrix} A^{-1}c \\ J^{-1}k \end{bmatrix} - \begin{bmatrix} A^{-1}B \\ J^{-1}H \end{bmatrix}y
```

- 又已知

```math
\begin{bmatrix} D & F \end{bmatrix}\begin{bmatrix} x \\ z \end{bmatrix} + Ey = g
```

- 代入上面的表达式：

```math
\begin{bmatrix} D & F \end{bmatrix}\left( \begin{bmatrix} A^{-1}c \\ J^{-1}k \end{bmatrix} - \begin{bmatrix} A^{-1}B \\ J^{-1}H \end{bmatrix}y \right) + Ey = g
```

- 因此

```math
(E - DA^{-1}B - FJ^{-1}H)y = g - DA^{-1}c - FJ^{-1}k
```

于是可以按下面的流程利用结构高效求解：

- 计算 $M = A^{-1}B$、$n_0 = A^{-1}c$、$P = J^{-1}H$、$q = J^{-1}k$。
- 计算 $r = g - Dn_0 - Fq$。
- 计算 $S = E - DM - FP$。
- 求解

```text
y = S^{-1} r
x = n_0 - M y
z = q - P y
```

值得注意的规模关系：$S$ 是 $m\times m$ 的，而 $m \lt n$。所以全部开销压在「$m$ 维的小系统」上，$n$ 维的部分只做矩阵-向量乘（$O(nm)$ 或 $O(n^2)$）——这就是「almost separable」的含义：两组大变量通过一个小变量 $y$ 耦合。

## Slide 20 · 在 MATLAB 里使用稀疏性

- 构造用 `sparse`、`spalloc`、`speye`、`spdiags`、`spones`。
- 可视化与分析用 `spy`、`nnz`。
- 还有 `sprand`、`sprandn`、`eigs`、`svds`。
- 注意不要无意中把稀疏矩阵变成稠密矩阵。

最后一条是最常见的性能事故：在稀疏矩阵上做 `A(:)`、`A'` 的某些操作、或用 `[]` 拼接，都可能触发 densify（稠密化）。一旦变成稠密，$n = 10^5$ 时内存直接爆掉。

## Slide 21 · 附加题 2 中的稀疏三对角矩阵

$n\times n$ 的（稀疏）三对角矩阵 $\Delta$：

```math
\Delta = \begin{bmatrix}
1 & -1 & 0 & \cdots & 0 & 0 & 0 \\
-1 & 2 & -1 & \cdots & 0 & 0 & 0 \\
0 & -1 & 2 & \cdots & 0 & 0 & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots & \vdots \\
0 & 0 & 0 & \cdots & 2 & -1 & 0 \\
0 & 0 & 0 & \cdots & -1 & 2 & -1 \\
0 & 0 & 0 & \cdots & 0 & -1 & 1
\end{bmatrix}
```

在 MATLAB 里可以这样构造：

```matlab
e = ones(n,1);
D = spdiags([-e 2*e -e],[-1 0 1], n,n);
D(1,1) = 1; D(n,n) = 1;
```

- 稀疏单位矩阵可以用 `speye` 构造。

注意 $D(1,1)$ 与 $D(n,n)$ 被改成 1：这对应 Neumann 型边界条件（一阶差分在端点退化为恒等），所以 $\Delta$ 本身是半正定但不严格——这个细节决定了后面 Cholesky 是否能成功。

## Slide 22 · 带置换的稀疏 Cholesky：下箭头矩阵

对 downward arrow（下箭头）矩阵 $A_d$ 做分解 $A_d = L_dL_d^{T}$，$n = 3000$：

- `nnz(A_d) = 8998`（非零元个数）
- 调用 `L_d = chol(A_d,'lower')`（老版本 MATLAB 用 `L_d = chol(A_d)'`）

[Figure 1：两幅 $3000\times 3000$ 的 spy 图。左为 $A_d$，非零元集中在对角带与最后几行/列（下箭头）；右为 $L_d$，非零元同样只占窄带——填隙（fill-in）几乎为零。]

- `nnz(L_d) = 5999`；分解耗时 $t_{f,d} = 0.0022$ 秒。
- 解 $A_dx = b$ 调用 `x = L_d'\(L_d\b)`，耗时 $t_{s,d} = 0.0020$ 秒。

关键数字：$L_d$ 的非零元（5999）比 $A_d$（8998）还**少**——因为对称正定矩阵的 Cholesky 只存下三角，且这个结构没有填隙。

## Slide 23 · 上箭头矩阵：填隙灾难

现在看 upward arrow（上箭头）矩阵 $A_u = L_uL_u^{T}$：

- 同样 `nnz(A_u) = 8998`。
- 调用 `L_u = chol(A_u,'lower')`。

[Figure 2：两幅 spy 图。左为 $A_u$，非零元在对角带与最前几行/列（上箭头）；右为 $L_u$——几乎整块被填满（稠密的三角形），与左图形成强烈反差。]

- `nnz(L_u) = 4501500`，计算耗时 $t_{f,u} = 3.7288$ 秒。
- 调用 `x = L_u'\(L_u\b)` 已不再高效，耗时 $t_{s,u} = 0.5673$ 秒。

这是全讲最震撼的一组数字：**同一个矩阵，只把箭头从下面翻到上面，分解时间从 0.0022 秒涨到 3.73 秒（约 1700 倍），非零元从 6×10³ 涨到 4.5×10⁶（约 750 倍）**。输入同样稀疏，输出却几乎稠密——这就是 fill-in（填隙）。

## Slide 24 · 用置换消除填隙

改为带置换的分解 $A_u = PL_pL_p^{T}P^{T}$：

- 调用 `[L_p,pp,P] = chol(A_u,'lower')`。

[Figure 3：两幅 spy 图。左为 $L_p$，非零元重新回到窄带状（与图 1 的 $L_d$ 相似）；右为置换矩阵 $P$，一条次对角线与右上角一个元素。]

- $P$ 是 Toeplitz 矩阵：次对角线上全为 1，且右上角 $P_{1,n} = 1$、$P_{k+1,k} = 1$（$k = 1,\dots,n$），其余元素全为 0。
- 分解只需 $t_{f,p} = 0.0028$ 秒。
- 解 $A_ux = b$ 调用 `x = P'\(L_p'\(L_p\(P\b)))`，耗时 $t_{s,p} = 0.0042$ 秒。

结论一句话：**填隙不是矩阵的性质，而是「矩阵 + 消元顺序」的共同性质**。图 2 的灾难完全是「按自然顺序消元」造成的；加一个循环移位置换 $P$（把上箭头转成下箭头），代价立刻回落到 $10^{-3}$ 秒量级。这就是稀疏 Cholesky 里 minimum-degree / nested dissection 这些 ordering 算法的存在理由——**排序比算法本身更决定性能**。
