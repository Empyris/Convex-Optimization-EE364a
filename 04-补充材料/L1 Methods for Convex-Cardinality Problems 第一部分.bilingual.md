# ℓ1-norm Methods for Convex-Cardinality Problems（凸基数问题的 ℓ1 范数方法 · 第一部分）

> 源文件：`04-补充材料/L1 Methods for Convex-Cardinality Problems 第一部分.pdf`，EE364b，Stanford University，31 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲结构

- 涉及 cardinality（基数）的问题
- $\ell_1$-norm heuristic（$\ell_1$ 范数启发式）
- convex relaxation 与 convex envelope 两种解释
- 例子
- 近期理论结果

## Slide 2 · 为什么用 $\ell_1$

- cardinality problem 很常见，但**精确求解很难**。
- 一个依赖 $\ell_1$-norm 的简单 heuristic 效果很好。
- 已在很多领域用了很多年：
  - sparse design（稀疏设计）
  - LASSO、统计学中的 robust estimation
  - 机器学习中的 support vector machine（SVM）
  - 信号处理、地球物理中的 total variation reconstruction
  - compressed sensing（压缩感知）
- 新的理论结果保证这个方法至少在少数几类问题上**确实有效**。

这页值得停一下看清历史结构：先有大量「经验上管用的 $\ell_1$ 技巧」（1960s–1990s，跨统计/信号/机器学习各自独立发现），后才有 2004 年之后的 compressed sensing 理论来解释「为什么管用」。**实践领先理论四十年**，这类现象在应用数学里并不少见。

## Slide 3 · cardinality 函数

- $x \in \mathbb{R}^n$ 的 cardinality 记作 $\operatorname{card}(x)$，即 $x$ 中非零分量的个数。
- $\operatorname{card}$ 是可分的（separable）；对标量 $x$：

```math
\operatorname{card}(x) = \begin{cases} 0 & x = 0 \\ 1 & x \ne 0 \end{cases}
```

- $\operatorname{card}$ 在 $\mathbb{R}^n_+$ 上是 quasiconcave（拟凹）的（但在 $\mathbb{R}^n$ 上不是），因为

```math
\operatorname{card}(x + y) \ge \min\{\operatorname{card}(x), \operatorname{card}(y)\}
```

对 $x, y \succeq 0$ 成立。

- 除此之外它没有任何凸性。
- 它出现在很多问题里。

为什么只在 $\mathbb{R}^n_+$ 上拟凹：这个不等式靠的是「非负分量相加不会相消」——若允许负分量，$x$ 与 $-x$ 相加得零，$\operatorname{card}$ 会从 $n$ 掉到 0，不等式失效。

## Slide 4 · 一般的 convex-cardinality 问题

convex-cardinality problem 指的是：除了 $\operatorname{card}$ 出现在目标或约束里之外，其余都是凸的问题。例子（$C$、$f$ 凸）：

- convex minimum cardinality problem：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(x) \\
\text{subject to} \quad & x \in C
\end{aligned}
```

- 带基数约束的凸问题：

```math
\begin{aligned}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & x \in C, \quad \operatorname{card}(x) \le k
\end{aligned}
```

## Slide 5 · 精确求解的代价

$x \in \mathbb{R}^n$ 的 convex-cardinality problem：

- 若**固定稀疏模式**（哪些分量为零/非零），得到的是一个凸问题。
- 枚举全部 $2^n$ 个稀疏模式并各解一个凸问题，就能解出原问题（对 $n \le 10$ 也许可行；$n > 15$ 左右就不行了……）。
- 一般的 convex-cardinality problem 是（NP-）hard 的。
- 可以用 branch-and-bound（分支定界）求全局解：
  - 对特定实例有时有效（靠运气）
  - 最坏情况下退化成检查全部（或大量）$2^n$ 个稀疏模式

「$n \le 10$ 可行、$n > 15$ 不行」这组数字把指数爆炸的残酷讲清了：$2^{10} \approx 10^3$、$2^{15} \approx 3\times 10^4$，而 $n = 1000$（后面压缩感知的典型规模）是 $2^{1000}$，天文数字。所以必须换路子。

## Slide 6 · Boolean LP 是 convex-cardinality 问题

- Boolean LP：

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & Ax \preceq b, \quad x_i \in \{0,1\}
\end{aligned}
```

它包含很多著名（且难）的问题，例如 3-SAT、traveling salesman（旅行商）。

- 它可以写成

```math
\begin{aligned}
\text{minimize} \quad & c^{T}x \\
\text{subject to} \quad & Ax \preceq b, \quad \operatorname{card}(x) + \operatorname{card}(1 - x) \le n
\end{aligned}
```

因为 $\operatorname{card}(x) + \operatorname{card}(1-x) \le n \iff x_i \in \{0,1\}$。

- 结论：一般的 convex-cardinality problem 是难的。

这条等价关系的机制：$x_i \in \{0,1\}$ 时 $x_i$ 与 $1-x_i$ 恰有一个非零，每对贡献 1，总和 $n$；若某个 $x_i$ 落在 $(0,1)$ 内，$x_i$ 与 $1-x_i$ **都非零**，贡献 2，总数超过 $n$。所以「两个 cardinality 之和不超过 $n$」精确刻画了二值性。这是「用基数约束表达离散性」的标准桥。

## Slide 7 · 稀疏设计

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(x) \\
\text{subject to} \quad & x \in C
\end{aligned}
```

- 找出满足一组规格的**最稀疏**设计向量 $x$。
- $x$ 的零值使设计简化，或者对应根本不需要的部件。
- 例子：
  - FIR filter design（零系数减少所需硬件）
  - antenna array beamforming（零系数对应不需要的天线单元）
  - truss design（桁架设计；零系数对应不需要的杆件）
  - wire sizing（线宽优化；零系数对应不需要的导线）

这四个例子的共同点：**零值是一个物理上可实现的「不存在」**，不是「很小的数」。所以 $\ell_1$ 启发式在这些领域不只省计算，还直接省硬件——但代价是 $\ell_1$ 解通常只是「小」而非「恰好为零」，工程上还要加一步阈值截断。

## Slide 8 · 稀疏建模 / regressor 选择

把向量 $b \in \mathbb{R}^m$ 拟合成 $k$ 个 regressor（从 $n$ 个可选 regressor 中挑）的线性组合：

```math
\begin{aligned}
\text{minimize} \quad & \lVert Ax - b \rVert_2 \\
\text{subject to} \quad & \operatorname{card}(x) \le k
\end{aligned}
```

- 得到 k-term model（$k$ 项模型）。
- 选择 $k$ 个 regressor 的子集，使它们（合起来）最好地拟合或解释 $b$。
- 原则上可以尝试全部 $\binom{n}{k}$ 种选择来求解。
- 变体：
  - 约束 $\lVert Ax-b\rVert_2 \le \epsilon$，最小化 $\operatorname{card}(x)$
  - 最小化 $\lVert Ax-b\rVert_2 + \lambda\operatorname{card}(x)$

$\binom{n}{k}$ 与 $2^n$ 的差别值得注意：真正要枚举的是「组合数」而不是「模式数」，但两者同阶指数——$n=30, k=5$ 时已是 14 万，$n=100$ 时不可算。

## Slide 9 · 稀疏信号重建

- 估计信号 $x$，已知：
  - 含噪测量 $y = Ax + v$，$v \sim \mathcal{N}(0, \sigma^2 I)$（$A$ 已知，$v$ 未知）
  - 先验信息 $\operatorname{card}(x) \le k$
- 最大似然估计 $\hat x_{\text{ml}}$ 是下面问题的解：

```math
\begin{aligned}
\text{minimize} \quad & \lVert Ax - y \rVert_2 \\
\text{subject to} \quad & \operatorname{card}(x) \le k
\end{aligned}
```

这里「最大似然 $\Rightarrow$ 最小二乘」来自高斯噪声：$-\log p(y\mid x) = \lVert Ax-y\rVert_2^2/(2\sigma^2) + \text{const}$，而 $\operatorname{card}(x)\le k$ 是把先验写成硬约束（而非先验密度）。所以这个问题的两项各有出处：一项来自似然，一项来自先验。

## Slide 10 · 含 outlier 的估计

- 有测量 $y_i = a_i^{T}x + v_i + w_i$，$i = 1,\dots,m$。
- 噪声 $v_i \sim \mathcal{N}(0,\sigma^2)$ 独立。
- 对 $w$ 的唯一假设是稀疏：$\operatorname{card}(w) \le k$。
- $B = \{i \mid w_i \ne 0\}$ 是坏测量或 outlier（离群点）的集合。
- $x$ 的最大似然估计由下式求得：

```math
\begin{aligned}
\text{minimize} \quad & \sum_{i \notin B} (y_i - a_i^{T}x)^2 \\
\text{subject to} \quad & \lvert B \rvert \le k
\end{aligned}
```

变量是 $x$ 与 $B \subseteq \{1,\dots,m\}$。

- 等价于

```math
\begin{aligned}
\text{minimize} \quad & \lVert y - Ax - w \rVert_2^2 \\
\text{subject to} \quad & \operatorname{card}(w) \le k
\end{aligned}
```

两个等价写法各有用途：第一个直接表达「剔除 $k$ 个最坏的测量」，语义清楚；第二个把 $w$ 当变量，形式上落进了标准 convex-cardinality 框架，于是 $\ell_1$ 启发式可以直接套用——这正是下一页之后的入口。

## Slide 11 · 最小违反个数

- 一组凸不等式 $f_1(x) \le 0, \dots, f_m(x) \le 0$，$x \in C$。
- 选 $x$ 使**被违反的不等式个数**最少：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(t) \\
\text{subject to} \quad & f_i(x) \le t_i, \quad i = 1,\dots,m \\
& x \in C, \quad t \ge 0
\end{aligned}
```

- 判定「能否零违反」是一个（容易的）凸可行性问题。

机制：$t_i > 0$ 表示第 $i$ 条不等式被违反（$t_i$ 是违反量）。所以 $\operatorname{card}(t)$ 精确数出违反了几条，而 $t \ge 0$ 保证「超额满足」不被误算成违反。

## Slide 12 · 错误最少的线性分类器

- 给定数据 $(x_1,y_1),\dots,(x_m,y_m) \in \mathbb{R}^n \times \{-1,1\}$。
- 找线性（affine）分类器 $y \approx \operatorname{sign}(w^{T}x + v)$。
- 分类错误的充要条件是 $y_i(w^{T}x_i + v) \le 0$。
- 找错得最少的 $w, v$：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(t) \\
\text{subject to} \quad & y_i(w^{T}x_i + v) + t_i \ge 1, \quad i = 1,\dots,m
\end{aligned}
```

变量是 $w, v, t$（这里用到了 $w,v$ 的齐次性）。

为什么用 $+t_i \ge 1$ 而不是 $\ge 0$：右侧取 1 是**规范化**（否则把 $w,v$ 同时缩放就能让任何点满足 $\ge 0$）。$t_i \ge 0$ 的量恰好是「该点到 margin 边界差多少」，$\operatorname{card}(t)$ 就是错分个数——这是 SVM 的 $\ell_1$ 版本的 0-1 loss 精确表达。

## Slide 13 · 最小的相互不可行不等式子集

- 给定一组相互不可行的凸不等式 $f_1(x)\le 0,\dots,f_m(x)\le 0$。
- 找其中最小的（按 cardinality）不可行子集。
- 不可行性的 certificate（证明书）是 $g(\lambda) = \inf_x \left(\sum_{i=1}^m \lambda_i f_i(x)\right) \ge 1$，$\lambda \succeq 0$。
- 找最小基数的不可行子集，解：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(\lambda) \\
\text{subject to} \quad & g(\lambda) \ge 1, \quad \lambda \succeq 0
\end{aligned}
```

（假设满足某些 constraint qualification。）

这页是 Farkas 型对偶的应用：$g(\lambda) \ge 1 > 0$ 意味着「用非负权重把不等式加权相加后得到一个恒正的量」，这只能是不可行性的证明。而 $\operatorname{card}(\lambda)$ 挑出「哪几条不等式参与了这次证明」——这就是最小不可行子集。$g$ 是 $\lambda$ 的凹函数（inf of affine），所以 $g(\lambda)\ge 1$ 是凹函数的**下**水平集，恰好凸。

## Slide 14 · 含线性成本与固定成本的组合投资

- 用预算 $B$ 买入股票 $i$ 的（美元）金额 $x_i \ge 0$。
- 交易费 = 固定成本 + 线性成本：$\beta\operatorname{card}(x) + \alpha^{T}x$。
- 预算约束：$\mathbf{1}^{T}x + \beta\operatorname{card}(x) + \alpha^{T}x \le B$。
- 期望收益 $\mu^{T}x$，方差 $x^{T}\Sigma x$。
- 在期望收益 $\ge R_{\min}$ 下最小化投资方差（风险）：

```math
\begin{aligned}
\text{minimize} \quad & x^{T}\Sigma x \\
\text{subject to} \quad & \mu^{T}x \ge R_{\min}, \quad x \succeq 0 \\
& \mathbf{1}^{T}x + \beta\operatorname{card}(x) + \alpha^{T}x \le B
\end{aligned}
```

固定成本 $\beta\operatorname{card}(x)$ 是现实中「每开一个仓位就要付一笔固定手续费」的建模，这正是「少而集中」的仓位结构受欢迎的原因——$\ell_1$ 惩罚是 $\alpha\lVert x\rVert_1$（按金额比例），而 $\beta\operatorname{card}$ 是按**个数**，两者形状完全不同。这也是 $\ell_1$ 启发式在组合优化里不够用的场合。

## Slide 15 · 分段常数拟合

- 用至多 $k$ 个跳变的分段常数信号 $\hat x$ 拟合被污染的 $x_{\text{cor}}$。
- 一旦跳变位置（下标）固定，问题就是凸的。
- $\hat x$ 是至多 $k$ 跳变的分段常数 $\iff \operatorname{card}(D\hat x) \le k$，其中

```math
D = \begin{bmatrix} 1 & -1 & & & \\ & 1 & -1 & & \\ & & \ddots & \ddots & \\ & & & 1 & -1 \end{bmatrix} \in \mathbb{R}^{(n-1)\times n}
```

- 写成 convex-cardinality 问题：

```math
\begin{aligned}
\text{minimize} \quad & \lVert \hat x - x_{\text{cor}} \rVert_2 \\
\text{subject to} \quad & \operatorname{card}(D\hat x) \le k
\end{aligned}
```

差分矩阵 $D$ 在这里充当「稀疏性探测器」：$\hat x$ 在第 $t$ 处跳变 $\iff (D\hat x)_t \ne 0$。所以「信号本身稀疏」与「信号的一阶差分稀疏」是同一套机器处理的两件事——这就是 total variation（全变差）的来源。

## Slide 16 · 分段线性拟合

- 用至多 $k$ 个 kink（折点）的分段线性信号 $\hat x$ 拟合 $x_{\text{cor}}$。
- 写成 convex-cardinality 问题：

```math
\begin{aligned}
\text{minimize} \quad & \lVert \hat x - x_{\text{cor}} \rVert_2 \\
\text{subject to} \quad & \operatorname{card}(\nabla^2 \hat x) \le k
\end{aligned}
```

其中

```math
\nabla^2 = \begin{bmatrix} -1 & 2 & -1 & & \\ & -1 & 2 & -1 & \\ & & \ddots & \ddots & \ddots \\ & & & -1 & 2 & -1 \end{bmatrix}
```

注意 $\nabla^2$ 的第二差分在折点处非零、在直线段上为零，所以 $\operatorname{card}(\nabla^2\hat x)$ 正是折点个数。这张表与上一页构成一个漂亮的规律：**对信号施加 $k$ 阶差分后取 cardinality，就是「$k$ 阶意义下的稀疏」**。

## Slide 17 · $\ell_1$-norm heuristic

- 把 $\operatorname{card}(z)$ 换成 $\gamma\lVert z \rVert_1$，或在目标里加正则项 $\gamma\lVert z \rVert_1$。
- $\gamma > 0$ 是用来达到期望稀疏度的参数（当 $\operatorname{card}$ 出现在约束里，或作为目标中的一项时）。
- 更精细的版本用 $\sum_i w_i \lvert z_i \rvert$ 或 $\sum_i w_i (z_i)_+ + \sum_i v_i (z_i)_-$，其中 $w, v$ 是正权重。

为什么 $\ell_1$ 而不是 $\ell_2$：$\ell_1$ 的单位球（在 2 维是菱形）在坐标轴上有**尖点**，而与凸集 $C$ 相切的切点很容易落在尖点上，于是解的分量恰好为零；$\ell_2$ 的球是圆的，切点几乎不会在坐标轴上，只能得到「小但不为零」。这是「$\ell_1$ 产生稀疏性」的几何本质，也是 Slide 29 数值对比里 $\ell_2$ 重建失败的根本原因。

## Slide 18-19 · 两个模板

最小基数问题：从（难的）

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(x) \\
\text{subject to} \quad & x \in C \quad (C \text{ 凸})
\end{aligned}
```

应用 heuristic，得到（容易的）$\ell_1$ 最小化问题：

```math
\begin{aligned}
\text{minimize} \quad & \lVert x \rVert_1 \\
\text{subject to} \quad & x \in C
\end{aligned}
```

基数约束问题：从（难的，$f$、$C$ 凸）

```math
\begin{aligned}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & x \in C, \quad \operatorname{card}(x) \le k
\end{aligned}
```

应用 heuristic，得到（容易的）$\ell_1$ 约束问题：

```math
\begin{aligned}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & x \in C, \quad \lVert x \rVert_1 \le \beta
\end{aligned}
```

或 $\ell_1$ 正则化问题：

```math
\begin{aligned}
\text{minimize} \quad & f(x) + \gamma \lVert x \rVert_1 \\
\text{subject to} \quad & x \in C
\end{aligned}
```

$\beta$、$\gamma$ 调到使 $\operatorname{card}(x) \le k$。

约束形式与惩罚形式是**对偶的一对**：对同一个 $\beta$，惩罚形式存在唯一的 $\gamma$ 使解相同（Lagrangian 对偶），所以二者只能二选一，不能同时调。实践中常用惩罚形式，因为它对 $\gamma$ 连续可调、且能直接接 warm start。

## Slide 20 · Polishing（打磨）

- 用 $\ell_1$ 启发式找到满足稀疏度要求的 $\hat x$。
- 固定 $\hat x$ 的稀疏模式。
- 在这个稀疏模式上重新解（凸）优化问题，得到最终的（启发式）解。

Polishing 修的是 $\ell_1$ 的系统性偏差：$\ell_1$ 惩罚会**额外压缩非零分量的幅度**（把大系数往零拉，这叫 shrinkage），所以 $\hat x$ 的非零值偏小。固定支撑集后去掉 $\ell_1$ 项重解，就能在同一个支撑集上恢复无偏的系数值。这两步合起来（LASSO + debias）是统计学习里的标准做法。

## Slide 21-22 · 作为 convex relaxation 的解释

从

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(x) \\
\text{subject to} \quad & x \in C, \quad \lVert x \rVert_\infty \le R
\end{aligned}
```

出发，等价于混合 Boolean 凸问题：

```math
\begin{aligned}
\text{minimize} \quad & \mathbf{1}^{T}z \\
\text{subject to} \quad & \lvert x_i \rvert \le R z_i, \quad i = 1,\dots,n \\
& x \in C, \quad z_i \in \{0,1\}, \quad i = 1,\dots,n
\end{aligned}
```

变量是 $x, z$。

现在把 $z_i \in \{0,1\}$ 松弛成 $z_i \in [0,1]$，得到

```math
\begin{aligned}
\text{minimize} \quad & \mathbf{1}^{T}z \\
\text{subject to} \quad & \lvert x_i \rvert \le R z_i, \quad i = 1,\dots,n \\
& x \in C \\
& 0 \le z_i \le 1, \quad i = 1,\dots,n
\end{aligned}
```

它等价于

```math
\begin{aligned}
\text{minimize} \quad & (1/R)\lVert x \rVert_1 \\
\text{subject to} \quad & x \in C \\
& \lVert x \rVert_\infty \le R
\end{aligned}
```

也就是 $\ell_1$ 启发式。

- 这个问题的最优值是原问题的**下界**。

为什么会等价：松弛后 $z_i$ 的最优取值一定是 $z_i = \lvert x_i\rvert/R$（因为目标是最小化 $\sum z_i$，且上界约束不紧时取等号），于是 $\mathbf{1}^T z = \lVert x\rVert_1/R$。**「$\ell_1$ 启发式 = Boolean 规划的 LP 松弛」**——这句话把启发式从「聪明技巧」提升为「有系统来源的松弛」，也解释了为什么它的最优值天然是下界。

## Slide 23 · 用 convex envelope 解释

- 函数 $f$ 在集合 $C$ 上的 convex envelope（凸包络）$f^{\text{env}}$，是 $C$ 上 $f$ 的**最大**的凸 underestimator（下方估计）。
- $\operatorname{epi}(f^{\text{env}}) = \operatorname{Co}(\operatorname{epi}(f))$。
- $f^{\text{env}} = (f^{*})^{*}$（在若干技术条件下）。
- 对标量 $x$，$\lvert x \rvert$ 是 $\operatorname{card}(x)$ 在 $[-1,1]$ 上的 convex envelope。
- 对 $x \in \mathbb{R}^n$，$(1/R)\lVert x\rVert_1$ 是 $\operatorname{card}(x)$ 在 $\{z \mid \lVert z\rVert_\infty \le R\}$ 上的 convex envelope。

这一条比「松弛」更强：松弛只是「某个」凸下界，而 convex envelope 是**最紧的那个**。所以 $\ell_1$ 启发式不是随便选的替代品——在 $\ell_\infty$ 球内，它是理论上能给出的最好的凸替代。这是 $\ell_1$ 有效性的最本质解释。

## Slide 24 · 加权与非对称 $\ell_1$ 启发式

- 在凸集 $C$ 上最小化 $\operatorname{card}(x)$。
- 假设已知 $x_i$ 在 $C$ 上的上下界：$x \in C \Rightarrow l_i \le x_i \le u_i$（最好的这类界可以通过解 $2n$ 个凸问题得到）。
- 若 $u_i < 0$ 或 $l_i > 0$，则对所有 $x \in C$ 有 $\operatorname{card}(x_i) = 1$（即 $x_i \ne 0$）。
- 假设 $l_i < 0$、$u_i > 0$，则 convex relaxation 与 convex envelope 都提示用

```math
\sum_{i=1}^{n}\left( \frac{(x_i)_+}{u_i} + \frac{(x_i)_-}{-l_i} \right)
```

作为 $\operatorname{card}(x)$ 的 surrogate（替代品，同时也是下界）。

这里的权重不是魔法：把它看成「每个分量各自在 $[l_i, u_i]$ 上做 $\operatorname{card}$ 的凸包络」，端点不同的区间给出不同的斜率，于是 $\lvert x_i\rvert$ 的系数变成 $1/u_i$ 与 $1/(-l_i)$。原始 $\ell_1$ 是 $l_i = -1, u_i = 1$ 的特例。**加权 $\ell_1$ 不是调参技巧，而是把已知的界注入凸包络**——这也是为什么加权 $\ell_1$（reweighted $\ell_1$）能显著改善恢复效果。

## Slide 25 · Regressor 选择的具体做法

```math
\begin{aligned}
\text{minimize} \quad & \lVert Ax - b \rVert_2 \\
\text{subject to} \quad & \operatorname{card}(x) \le k
\end{aligned}
```

heuristic：

- 最小化 $\lVert Ax-b\rVert_2 + \gamma\lVert x\rVert_1$
- 找出使 $\operatorname{card}(x) \le k$ 的**最小** $\gamma$
- 固定对应的稀疏模式（即选中的 regressor 子集），再求使 $\lVert Ax-b\rVert_2$ 最小的 $x$

第三步就是 Slide 20 的 polishing。「找最小 $\gamma$」通常用二分或连续路径（path following）：$\gamma$ 大时解全零，随着 $\gamma$ 减小支撑集逐步变大，所以可以在一次求解的路径上读出「$\gamma$ 对应几个非零」，不必反复扫。

## Slide 26 · 例子（BV 书 6.4）

- $A \in \mathbb{R}^{10\times 20}$，$x \in \mathbb{R}^{20}$，$b \in \mathbb{R}^{10}$。
- 虚线：精确最优（枚举法）。
- 实线：带 polishing 的 $\ell_1$ 启发式。

[Figure 1：横轴 $\operatorname{card}(x)$ 从 0 到 4，纵轴 $\lVert Ax-b\rVert_2$ 从 0 到 10；两条曲线都随 cardinality 增大而下降，实线（$\ell_1$ + polishing）几乎与虚线（精确最优）重合，只在 $\operatorname{card} = 1$ 处略差。]

这张图的结论很硬：**20 个变量、4 个非零的穷举规模下，$\ell_1$ 启发式给出的曲线与精确最优几乎重合**。这不是「近似可接受」，而是「在这个规模上就是最优」——这正是后面 compressed sensing 理论要解释的现象。

## Slide 27 · 稀疏信号重建

convex-cardinality 问题：

```math
\begin{aligned}
\text{minimize} \quad & \lVert Ax - y \rVert_2 \\
\text{subject to} \quad & \operatorname{card}(x) \le k
\end{aligned}
```

$\ell_1$ 启发式：

```math
\begin{aligned}
\text{minimize} \quad & \lVert Ax - y \rVert_2 \\
\text{subject to} \quad & \lVert x \rVert_1 \le \beta
\end{aligned}
```

（称为 LASSO。）

另一种形式：

```math
\text{minimize} \quad \lVert Ax - y \rVert_2 + \gamma \lVert x \rVert_1
```

（称为 basis pursuit denoising，基追踪去噪。）

## Slide 28-29 · 例子：$\ell_1$ 与 $\ell_2$ 的对比

- 信号 $x \in \mathbb{R}^n$，$n = 1000$，$\operatorname{card}(x) = 30$。
- $m = 200$ 个（随机）含噪测量：$y = Ax + v$，$v \sim \mathcal{N}(0,\sigma^2 I)$，$A_{ij} \sim \mathcal{N}(0,1)$。
- 左：原始；右：$\gamma = 10^{-3}$ 的 $\ell_1$ 重建。

[Figure 2：两幅 $x$ 的杆状图（横轴下标 100–1000，纵轴 $-1$ 到 $1$）：左为原始信号，只有 30 个非零尖峰；右为 $\ell_1$ 重建，尖峰位置与高度几乎完全对应，其余位置接近零。]

$\ell_2$ 重建：最小化 $\lVert Ax-y\rVert_2 + \gamma\lVert x\rVert_2$，$\gamma = 10^{-3}$。

[Figure 3：同样两幅图，左为原始信号，右为 $\ell_2$ 重建——右侧**没有任何尖峰**，全部 1000 个坐标都被填上小幅度的非零值，稀疏结构完全丢失。]

这组对比是全讲最强的证据：**在同样的测量数（$m = 200$）与同样的小正则参数下，$\ell_1$ 完美恢复 30 个尖峰，$\ell_2$ 则把所有坐标都点亮**。原因就是 Slide 17 说的几何：$\ell_2$ 球光滑，最优解落在球面上没有坐标为零的方向；$\ell_1$ 球有尖点，最优解被吸到坐标轴上。这不是参数没调好，是几何决定的。

## Slide 30 · 近期理论问题的提法

- 设 $y = Ax$，$A \in \mathbb{R}^{m\times n}$，$\operatorname{card}(x) \le k$。
- 要重建 $x$，显然需要 $m \ge k$。
- 若 $m \ge n$ 且 $A$ 满秩，不用任何基数假设也能重建 $x$。
- 问题：$\ell_1$ 启发式（在 $Ax = y$ 下最小化 $\lVert x\rVert_1$）**什么时候能精确**重建 $x$？

这个三行对比把悬念拉满：欠定（$m < n$）时方程组有无穷多解，其中只有一个是 $k$-稀疏的；$\ell_1$ 启发式要在无穷多解里挑出那个稀疏解——凭什么？

## Slide 31 · 近期结果

Candès、Donoho、Romberg、Tao 等人的结果：

- （对某些 $A$）若 $m \ge (C\log n)k$，$\ell_1$ 启发式以 overwhelming probability（压倒性概率）精确重建 $x$。
- $C$ 是绝对常数；有效的 $A$ 包括：
  - $A_{ij} \sim \mathcal{N}(0,\sigma^2)$
  - $Ax$ 给出 $x$ 在 $m$ 个频率处的傅里叶变换，频率从均匀分布中取

这条定理的形状值得记住：所需测量数 $m \sim k\log n$，**关于维数 $n$ 是对数的**。对比朴素要求 $m \ge n$（满秩才能解任意 $x$），稀疏性把「必须测全部维」变成「只需测 $k\log n$ 个」，这就是 compressed sensing 能成立的全部原因。而 $\log n$ 这个因子来自「从 $n$ 个位置里选 $k$ 个」的组合复杂度 $n^k$ 的对数——信息论上 $k\log(n/k)$ 是下界，$k\log n$ 与之同阶。
