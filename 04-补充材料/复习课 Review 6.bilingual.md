# EE364a Review Session 6（复习课 6）

> 源文件：`04-补充材料/复习课 Review 6.pdf`，EE364a 复习课第 6 次，13 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲主题

- ML prediction with highly quantized measurements（高度量化测量下的机器学习预测）
- two-way partitioning（双向划分）

## Slide 2 · 量化测量下的估计（设置）

已知：

- 信号矩阵 $A \in \mathbb{R}^{m\times n}$
- 测量 $y = \phi(Ax + v)$，其中 $v \sim \mathcal{N}(0,\sigma^2 I)$，且 $\phi_i : \mathbb{R} \to \{1,\dots,K\}$，$\phi_i^{-1}(k) = (t_k, t_{k+1}]$
- 量化电平 $-\infty = t_1 \lt t_2 \lt t_3 \lt \cdots \lt t_K \lt t_{K+1} = \infty$

给定 $y$，求 $x$ 的最大似然估计 $\hat x$。

这里与前面「量化测量」那页的差别在于：那页只问「可行集长什么样」，这里要**在噪声下做统计推断**——量化把连续测量压成 $K$ 个区间，每次测量只提供 $\approx \log_2 K$ 比特信息，却仍希望对 $x$ 做出可靠估计。

## Slide 3 · 三种情形的直觉提问

[Figure 1：系统框图：$x \rightarrow$ 乘 $A$ → 加噪声 $v$ → 量化 $\phi$ → 观测 $y$。]

怎么找 $\hat x$：

- 无噪声、无量化（$v = 0$ 且 $\phi(z) = z$）？
- 有噪声、无量化（$\phi(z) = z$）？
- 无噪声、有量化（$v = 0$）？

三种情形的答案分别是：线性方程组（存在性）、最小二乘（Gauss-Markov）、线性可行性问题（量化把等式放松成区间）。这三种都是凸的——但**同时有噪声与量化**时，问题变成「落在区间里的概率最大」，需要概率模型。

## Slide 4 · 似然与对数似然

- 似然（likelihood）：$p(y \mid x)$ 等于

```math
p(y \mid x) = \prod_{i=1}^{m}\left( \Phi\left( \frac{t_{y_i+1} - (Ax)_i}{\sigma} \right) - \Phi\left( \frac{t_{y_i} - (Ax)_i}{\sigma} \right) \right)
```

- 对数似然：

```math
l_y(x) = \sum_{i=1}^{m} \log\left( \Phi\left( \frac{t_{y_i+1} - (Ax)_i}{\sigma} \right) - \Phi\left( \frac{t_{y_i} - (Ax)_i}{\sigma} \right) \right)
```

其中 $\Phi$ 是标准正态分布的 cdf（累积分布函数）。

- $l_y(x)$ 是 concave 的、二阶可微的。

为什么凹：单个观测 $y_i = k$ 的概率是「$(Ax)_i + v$ 落在 $(t_k, t_{k+1}]$ 内」，即 $\Phi$ 在两个点上取值之差。这个差作为 $(Ax)_i$ 的函数是**正态密度的积分**，它的对数对 $(Ax)_i$ 是凹的（因为正态密度是 log-concave，而 log-concave 在积分下封闭——与 chance constraint 那一讲的 Prékopa-Leindler 是同一事实）。于是 $l_y$ 是 $m$ 个凹函数之和（$A$ 是线性的，不破坏凹性）。

## Slide 5 · 区间对数正态 cdf 的形状

[Figure 2：$f(x) = \log\left( \Phi((x+1)/\sigma) - \Phi((x-1)/\sigma) \right)$ 的曲线，$\sigma = 0.3$，$x$ 从 $-3$ 到 $3$，纵轴 $-30$ 到 $10$；曲线在 $x = 0$ 附近有光滑峰顶，两侧快速下降，整体是单峰的凹形。]

这张图是「凹性」的可视化证据：峰在 $x=0$（几率最大的位置），两侧下降，没有第二个局部极大——所以 Newton 法从任何起点都能爬到全局最优。注意 $\sigma$ 越小（量化区间相对越窄），峰越尖；$\sigma$ 越大，曲线越平缓。

## Slide 6 · 最大似然估计

求解

```math
\text{maximize} \quad l_y(x)
```

- 这是一个凸的、无约束优化问题。
- 可以用 Newton's method 高效求解（下一个主题）。

扩展：

- MAP 估计（给 $x$ 加先验分布）
- 给 $x$ 加先验约束

## Slide 7 · 数值例子设置

问题实例：

- $n = 10$ 个变量，$m = 200$ 个测量。
- 阈值 $-\infty, -1, +1, \infty$（3 个区间，每次测量约 1.6 bit）。
- $A_{ij} \sim \mathcal{N}(0,1)$。

仿真：

- $\sigma$ 从 0.1 变到 3。
- 生成 100 组 $x, y$，$x \sim \mathcal{N}(0, I)$。
- 计算 $\hat x$。
- 评估相对估计误差 $\lVert \hat x - x\rVert_2 / \lVert x\rVert_2$。

## Slide 8 · 结果

[Figure 3：横轴 $\sigma$ 从 0.5 到 3，纵轴 $\lVert\hat x - x\rVert_2/\lVert x\rVert_2$ 从 0.1 到 0.6。虚线（ML）在 $\sigma$ 小时误差明显低于实线（least squares，把 $y_i$ 直接当 $\{-2,0,+2\}$ 处理）；$\sigma \approx 3$ 时两条线收敛到同一水平。]

读图要点：当 $\sigma$ 小（噪声相对量化步长小、量化信息可信）时 ML 大幅领先朴素的 least-squares（后者把量化标签当连续值，信息利用错误）；当 $\sigma$ 大到量化结构被噪声淹没时，两者都只能依靠均值，差距消失。**收益来自「用对了似然」而不是算法本身更强。**

## Slide 9 · 双向划分（two-way partitioning）

- $n$ 个顶点，标号 $\{1,\dots,n\}$。
- 给定顶点对上的对称权重 $w_{ij} = w_{ji}$。
- 求顶点的一个划分 $(Y, Z)$（即 $Y \cup Z = \{1,\dots,n\}$，$Y \cap Z = \emptyset$），使 cut 的总权重最大：

```math
J(Y, Z) = \sum_{i \in Y}\sum_{j \in Z} w_{ij}
```

- 用 $x \in \{-1,1\}^n$ 编码划分（$x_i = -1$ 表示 $i \in Y$）。
- 则 $J(x) = \mathbf{1}^{T}W\mathbf{1} - x^{T}Wx$。

第二个等式把组合目标写成了二次型：$\sum_{i,j} w_{ij}$ 拆分后，「跨 cut 的权重」=「总权重」减去「同侧权重」，而 $x^{T}Wx = \sum_{ij}w_{ij}x_ix_j$ 中同侧（$x_ix_j = 1$）被加、异侧（$x_ix_j = -1$）被减，正好是「同侧权重减异侧权重」。于是最大化 $J$ 等价于**最小化 $x^{T}Wx$**——这就是下一页的形式。

## Slide 10 · 形式化

可以写成

```math
\begin{aligned}
\text{minimize} \quad & x^{T}Wx \\
\text{subject to} \quad & x_i^2 = 1
\end{aligned}
```

或等价地

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{tr}(WX) \\
\text{subject to} \quad & X_{ii} = 1, \quad X \succeq 0 \\
& \operatorname{rank}(X) = 1
\end{aligned}
```

- 这是一个非凸的组合问题。
- 下面推导它的 SDP relaxation。

矩阵形式怎么来的：令 $X = xx^{T}$，则 $x^{T}Wx = \operatorname{tr}(Wxx^{T}) = \operatorname{tr}(WX)$，而 $x_i^2 = 1$ 变成 $X_{ii} = 1$，$X = xx^T$ 又恰好是「秩 1 + 半正定」。**把秩约束留着就是原问题，丢掉它就是松弛** —— 这就是下一页的全部动作。

## Slide 11 · SDP relaxation

丢掉秩约束，得到

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{tr}(WX) \\
\text{subject to} \quad & X_{ii} = 1, \quad X \succeq 0
\end{aligned}
```

随机化方案（randomized scheme）：

- 解 SDP 得 $X^\star$（给出下界）。
- 采样 $v \sim \mathcal{N}(0, X^\star)$。
- 令 $x = \operatorname{sign}(v)$。

Goemans & Williamson 证明：对 MAX-CUT 问题（$W_{ii} = 0$、$W_{ij} \ge 0$），这个下界平均而言最多只差 14%。

这个结论（$0.878$ 近似比 = $1 - 0.122$）是 SDP 松弛的里程碑：**松弛给出下界，随机取整给出可行解，两者相对差值有常数上界**。取整之所以有效，是因为 $X^\star$ 的对角是 1，所以 $X^\star$ 是一个合法的协方差矩阵，$v$ 的每个坐标在不同采样里符号随机——「用 $X^\star$ 的相关结构去决定 $x$ 的符号一致性」。

## Slide 12 · 通过对偶得到 SDP 松弛

原问题的 Lagrangian：

```math
\begin{aligned}
L(x,\nu) &= x^{T}Wx + \sum_i \nu_i(x_i^2 - 1) \\
&= \operatorname{tr}\left( (W + \operatorname{diag}(\nu))xx^{T} \right) - \mathbf{1}^{T}\nu
\end{aligned}
```

对偶函数：

```math
g(\nu) = \begin{cases} -\mathbf{1}^{T}\nu, & W + \operatorname{diag}(\nu) \succeq 0 \\ -\infty, & \text{otherwise} \end{cases}
```

这里的关键一步：$L$ 对 $x$ 取下确界。因为 $L(x,\nu) = x^{T}(W+\operatorname{diag}(\nu))x - \mathbf{1}^{T}\nu$，若矩阵 $W + \operatorname{diag}(\nu)$ 有负特征值，令 $x$ 沿该特征方向走向无穷则 $L \to -\infty$；若它半正定，则最小值在 $x = 0$ 处取到，值为 $-\mathbf{1}^{T}\nu$。**「对二次型取下确界」自动产生一个 LMI 条件**，这就是 SDP 对偶的来源。

## Slide 13 · 对偶问题与二次对偶

对偶问题：

```math
\begin{aligned}
\text{maximize} \quad & -\mathbf{1}^{T}\nu \\
\text{subject to} \quad & W + \operatorname{diag}(\nu) \succeq 0
\end{aligned}
```

对偶的对偶：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{tr}(WX) \\
\text{subject to} \quad & X_{ii} = 1, \quad X \succeq 0
\end{aligned}
```

**这与丢掉秩约束是完全一样的！**

这条链条把三件事串起来了：非凸二次问题 →（对偶）→ LMI 约束的线性目标问题 →（再对偶）→ 半定规划松弛。所以「SDP relaxation」不是凭空丢一个约束，而是**对偶一次再对偶回来**的自然结果：对偶过程把非凸性吸收进了「$X \succeq 0$ 但不再要求秩 1」这个更弱的条件里。这也解释了为什么在强对偶成立时，SDP 最优值就是原问题的下界。
