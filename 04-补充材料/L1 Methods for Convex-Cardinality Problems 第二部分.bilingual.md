# ℓ1-norm Methods for Convex-Cardinality Problems, Part II（凸基数问题的 ℓ1 范数方法 · 第二部分）

> 源文件：`04-补充材料/L1 Methods for Convex-Cardinality Problems 第二部分.pdf`，EE364b，Stanford University，21 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲结构

- total variation（全变差）
- iterated weighted $\ell_1$ heuristic（迭代加权 $\ell_1$ 启发式）
- matrix rank constraint（矩阵秩约束）

## Slide 2 · total variation reconstruction

- 用分段常数 $\hat x$ 拟合 $x_{\text{cor}}$，跳变不超过 $k$ 个。
- convex-cardinality 问题：minimize $\lVert \hat x - x_{\text{cor}}\rVert_2$ subject to $\operatorname{card}(D\hat x) \le k$（$D$ 是一阶差分矩阵）。
- 启发式：minimize $\lVert \hat x - x_{\text{cor}}\rVert_2 + \gamma\lVert D\hat x\rVert_1$；调整 $\gamma$ 改变跳变个数。
- $\lVert D\hat x\rVert_1$ 就是信号 $\hat x$ 的 total variation（全变差）。
- 这个方法叫 total variation reconstruction（TVR）。
- 与基于 $\ell_2$ 的重建不同，TVR 滤掉高频噪声的同时**保留尖锐跳变**。

最后一句是 TVR 存在的全部理由：$\ell_2$ 平滑会平等地压掉所有高频（包括你想要的跳变），TVR 则因为 $\ell_1$ 稀疏性而「允许少数几个任意大的跳变，同时把其余位置压成完全平坦」——它不是变模糊，而是把噪声变成平台。

## Slide 3 · 例子（BV 书 §6.3.3）

信号 $x \in \mathbb{R}^{2000}$，污染后信号 $x_{\text{cor}} \in \mathbb{R}^{2000}$。

[Figure 1：上下两幅折线图，横轴 $i$ 从 0 到 2000，纵轴 $-2$ 到 $2$。上为原始方波状信号 $x$（分段常数，含几次大幅跳变）；下为含噪的 $x_{\text{cor}}$，整体形状还在但每个平台都被噪声搅乱。]

## Slide 4 · TVR 在三个 $\gamma$ 下的结果

[Figure 2：三幅 $i$ 对 $\hat x$ 的折线图（横轴 0–2000，纵轴 $-2$ 到 $2$），从上到下 $\gamma$ 依次减小：最上面的图跳变最少（可能只剩 2–3 个），平台最平；最下面的图跳变增多，逐渐贴合原始信号的所有台阶。]

这张图是「$\gamma$ 就是模型复杂度旋钮」的直观证据：$\gamma$ 大 → 惩罚强 → 跳变少 → 欠拟合；$\gamma$ 小 → 跳变多 → 过拟合噪声。选 $\gamma$ 的本质是在「分段常数的段数」这个离散量上做模型选择。

## Slide 5 · $\ell_2$ 重建在三个 $\gamma$ 下的结果

[Figure 3：与图 2 同构的三幅图，但曲线是连续的、处处有小幅波动——没有任何一段真正平坦，跳变被抹成斜坡，噪声也未被消除。]

对比图 2 与图 3 是这页的全部内容：$\ell_2$ 正则（Tikhonov 平滑）在任何 $\gamma$ 下都得不到「分段常数」这种结构，因为 $\ell_2$ 惩罚的是幅度而非差分个数，它只会把信号整体拉向零或抹平，不会产生**恰好相等**的相邻样本。

## Slide 6 · 二维 TV 重建

- $x \in \mathbb{R}^n$ 是 $N\times N$ 网格上像素的取值（$N = 31$，故 $n = 961$）。
- 假设：$x$ 的取值只有相对少数的大变化（即边界）。
- 有 $m = 120$ 个线性测量，$y = Fx$（$F_{ij} \sim \mathcal{N}(0,1)$）。
- 写成 convex-cardinality 问题：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{card}(x_{i,j} - x_{i+1,j}) + \operatorname{card}(x_{i,j} - x_{i,j+1}) \\
\text{subject to} \quad & y = Fx
\end{aligned}
```

- $\ell_1$ 启发式（目标即 total variation 的二维版本）：

```math
\begin{aligned}
\text{minimize} \quad & \sum \lvert x_{i,j} - x_{i+1,j} \rvert + \sum \lvert x_{i,j} - x_{i,j+1} \rvert \\
\text{subject to} \quad & y = Fx
\end{aligned}
```

规模值得停一下：$n = 961$ 个未知量、只有 $m = 120$ 个测量——**未知量是测量的 8 倍**。线性代数上这有无穷多解，唯一能做的是靠结构（分段常数的图像，即少数边界）来选解。

## Slide 7 · TV 重建结果

[Figure 4：两幅 $31\times 31$ 的灰度/伪彩热图（色标 $-0.5$ 到 $1.5$），左为 original（由几个大色块组成的图像），右为 TV reconstruction——块状结构与边界位置基本还原，块内略有纹理。]

图注：**「对未知量比测量多 8 倍的情形，这已经不错了！」**

## Slide 8 · $\ell_2$ 重建结果

[Figure 5：与图 4 同构，左为 original，右为 $\ell_2$ reconstruction——整幅图被抹成一片模糊的渐变，看不出任何块结构。]

图注：**「这就是未知量比测量多 8 倍时你会预期的结果。」**

这两句图注的对比是全讲最锋利的地方：同样 120 个测量，TV 重建能恢复图像结构，$\ell_2$ 只能给出一个「平均意义上的模糊」。**差别不在求解器，而在正则项编码了怎样的先验**——这是「模型 = 先验」的直接体现。

## Slide 9 · Iterated weighted $\ell_1$ heuristic

在 $x \in C$ 上最小化 $\operatorname{card}(x)$：

```text
w := 1
repeat
    minimize ||diag(w) x||_1 over x in C
    w_i := 1 / (epsilon + |x_i|)
```

- 第一次迭代就是基本的 $\ell_1$ 启发式。
- 之后逐步**加大对小 $x_i$ 的相对权重**。
- 通常在 5 次或更少迭代内收敛。
- 相对基本 $\ell_1$ 启发式常常带来适度改进（即 $\operatorname{card}(x)$ 减少）。

机制一句话：$\ell_1$ 惩罚对所有非零分量一视同仁，会把真正重要的**大**系数也压小（bias）；加权 $\ell_1$ 用 $1/(\epsilon + \lvert x_i\rvert)$ 给小分量加重罚、给大分量减罚，于是下一轮更容易把小分量推到**恰好为零**，而大分量几乎不被压。这是一个「用上一次解重新分配惩罚预算」的 self-reweighting 过程，本质是 $\ell_0$ 的凹近似做 MM（majorization-minimization）。

## Slide 10-11 · 它的来源：对数近似的线性化

- 不失一般性可设 $x \succeq 0$（写 $x = x^+ - x^-$，$x^+, x^- \succeq 0$，把 $\operatorname{card}(x)$ 换成 $\operatorname{card}(x^+) + \operatorname{card}(x^-)$）。
- 使用近似 $\operatorname{card}(z) \approx \log(1 + z/\epsilon)$，其中 $\epsilon > 0$、$z \in \mathbb{R}_+$。
- 于是得到（非凸）问题

```math
\begin{aligned}
\text{minimize} \quad & \sum_{i=1}^{n} \log(1 + x_i/\epsilon) \\
\text{subject to} \quad & x \in C, \quad x \succeq 0
\end{aligned}
```

- 在当前点线性化目标：

```math
\sum_{i=1}^{n}\log(1 + x_i/\epsilon) \approx \sum_{i=1}^{n}\log(1 + x_i^{(k)}/\epsilon) + \sum_{i=1}^{n}\frac{x_i - x_i^{(k)}}{\epsilon + x_i^{(k)}}
```

再解得到的凸问题

```math
\begin{aligned}
\text{minimize} \quad & \sum_{i=1}^{n} w_i x_i \\
\text{subject to} \quad & x \in C, \quad x \succeq 0
\end{aligned}
```

其中 $w_i = 1/(\epsilon + x_i)$，得到下一迭代点。

- 重复直到收敛，得到一个局部解。

为什么 $\log(1+z/\epsilon)$ 是 $\operatorname{card}$ 的好近似：$\operatorname{card}$ 在 $\mathbb{R}_+$ 上是阶跃（0 处取 0、正处取 1），而 $\log(1+z/\epsilon)$ 在 $z=0$ 处为 0、$z \gg \epsilon$ 时缓慢增长到 1 的量级——**它是一条光滑的凹爬升曲线**。凹性是关键：凹函数的线性化给出的是**上界**，最小化上界（MM 算法）保证目标不增，所以迭代单调收敛。$\epsilon$ 控制「多小才算零」的尺度。

## Slide 12 · 例子：线性不等式的稀疏解

- 在多面体 $\{x \mid Ax \preceq b\}$ 上最小化 $\operatorname{card}(x)$，$A \in \mathbb{R}^{100\times 50}$。
- $\ell_1$ 启发式找到的 $x \in \mathbb{R}^{50}$ 有 $\operatorname{card}(x) = 44$。
- 迭代加权 $\ell_1$ 启发式找到 $\operatorname{card}(x) = 36$（用 branch & bound 得到的全局解是 $\operatorname{card}(x) = 32$）。

[Figure 6：横轴 iteration 1–6，纵轴 $\operatorname{card}(x)$ 从 0 到 50；两条下降曲线，iterated $\ell_1$ 从 44 降到约 36 后趋平，$\ell_1$ 停在 44。]

这组数字值得记：基本 $\ell_1$ 给出 44（离 50 只差 6），已接近满，说明这个多面体本身就很「胖」；迭代加权把它拉到 36，逼近全局最优 32。**改进幅度不大但稳定**——这也是讲义说「modest improvement」的意思。

## Slide 13 · 检测时间序列模型的变化

- AR(2) 标量时间序列模型：

```math
y(t+2) = a(t)y(t+1) + b(t)y(t) + v(t), \quad v(t) \text{ IID } \mathcal{N}(0, 0.5^2)
```

- 假设：$a(t)$ 与 $b(t)$ 分段常数、不常变化。
- 给定 $y(t)$，$t = 1,\dots,T$，估计 $a(t), b(t)$，$t = 1,\dots,T-2$。
- 启发式：对变量 $a(t), b(t)$，$t = 1,\dots,T-1$ 最小化

```math
\sum_{t=1}^{T-2}\left( y(t+2) - a(t)y(t+1) - b(t)y(t) \right)^2 + \gamma\sum_{t=1}^{T-2}\left( \lvert a(t+1) - a(t)\rvert + \lvert b(t+1) - b(t)\rvert \right)
```

- 调整 $\gamma$ 在拟合与 $a, b$ 的变化次数之间做权衡。

这个模型把两件工具拼在一起：第一项是 AR(2) 的最小二乘拟合（数据保真），第二项是对**系数的差分**取 $\ell_1$（结构先验：系数是分段常数）。同一套 TV 思想，只是作用在「模型参数的时间序列」上而非「信号本身」上。

## Slide 14 · 时间序列与真实系数

[Figure 7：上为 $y(t)$ 折线（横轴 $t$ 0–300，纵轴 $-3$ 到 $3$，噪声大、看不出结构）；下为真实系数 $a(t)$（实线）与 $b(t)$（虚线），横轴 $t$ 50–300，纵轴 $-1$ 到 $1$——两条都是分段常数台阶，各只有两三次跳变。]

## Slide 15 · TV 与迭代 TV 的估计结果

左：TV with $\gamma = 10$；右：iterated TV，5 次迭代，$\epsilon = 0.005$。

[Figure 8：两幅 $a(t), b(t)$ 估计图（横轴 50–300，纵轴 $-1$ 到 $1$）。左图估计出的系数在平台内有可见的锯齿与漂移；右图（迭代 TV）平台更平、跳变更锐利，更接近图 7 的真实台阶。]

这张对比说明加权机制在这里更值钱：AR 系数估计的噪声会让 $\ell_1$ 解在平台内留下许多**小幅非零差分**（因为 $\ell_1$ 无法把它们完全压到零），而迭代加权用「越接近零罚越重」的规则把这些小差分逐个清零，于是平台真的变平。

## Slide 16 · 推广到矩阵：rank 是 card 的类比

- Rank 是矩阵情形下 $\operatorname{card}$ 的自然类比。
- convex-rank problem：除了目标或约束中出现 Rank 之外都是凸的问题。
- 矩阵为对角时 rank 问题退化为 card 问题：$\operatorname{Rank}(\operatorname{diag}(x)) = \operatorname{card}(x)$。
- $\ell_1$ 启发式的类比：用 nuclear norm（核范数）$\lVert X\rVert_* = \sum_i \sigma_i(X)$（奇异值之和；spectral norm 的对偶）。
- 对 $X \succeq 0$，退化为 $\operatorname{Tr} X$（对 $x \succeq 0$，$\lVert x\rVert_1$ 退化为 $\mathbf{1}^{T}x$）。

为什么核范数是「正确的」类比：奇异值向量 $\sigma(X)$ 的 $\ell_1$ 范数就是 $\lVert X\rVert_*$，而 $\sigma(X)$ 的 $\ell_0$「范数」正是 $\operatorname{Rank} X$ 的计数。于是「对角矩阵 + $\ell_1$」这条特例把两者的对应关系钉死了：$\operatorname{diag}(x)$ 的奇异值就是 $\lvert x_i\rvert$，所以 $\lVert \operatorname{diag}(x)\rVert_* = \lVert x\rVert_1$。核范数还是 spectral norm 的对偶范数（正如 $\ell_1$ 是 $\ell_\infty$ 的对偶）。

## Slide 17 · factor modeling（因子模型）

- 给定矩阵 $\Sigma \in S^n_+$，找形如 $\hat\Sigma = FF^{T} + D$ 的近似，其中 $F \in \mathbb{R}^{n\times r}$，$D$ 是非负对角。
- 对应底层因子模型（$r$ 个因子）：

```math
x = Fz + v, \quad v \sim \mathcal{N}(0, D), \quad z \sim \mathcal{N}(0, I)
```

- 因子最少的模型：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{Rank} X \\
\text{subject to} \quad & X \succeq 0, \quad D \succeq 0 \text{ diagonal} \\
& X + D \in C
\end{aligned}
```

变量是 $D$、$X \in S^n$；$C$ 是可接受的、对 $\Sigma$ 的近似所构成的凸集。

模型含义：协方差分解成「低秩共同因子 $FF^T$」加「对角特质噪声 $D$」。这个分解在金融（因子模型）、心理测量学（因子分析）、推荐系统里都是标准形态。**「因子个数最少」= 让共同部分的秩最小**，于是核范数（这里退化成 trace）成了自然的凸替代。

## Slide 18 · 用 KL 散度刻画 $C$，以及 trace heuristic

- 例如用 KL divergence：

```math
C = \left\{ \hat\Sigma \ \middle|\ -\log\det(\Sigma^{-1/2}\hat\Sigma\Sigma^{-1/2}) + \operatorname{Tr}(\Sigma^{-1/2}\hat\Sigma\Sigma^{-1/2}) - n \le \epsilon \right\}
```

- trace heuristic：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{Tr} X \\
\text{subject to} \quad & X \succeq 0, \quad D \succeq 0 \text{ diagonal} \\
& X + D \in C
\end{aligned}
```

变量是 $d \in \mathbb{R}^n$、$X \in S^n$。

KL 散度那串表达式值得看：$-\log\det + \operatorname{Tr} - n$ 正是两个高斯分布之间的 KL 散度（矩阵形式），它在 $\hat\Sigma = \Sigma$ 处取 0、在别处为正。所以 $C$ 是「与原协方差足够接近」的集合，用 KL 而不是 Frobenius 距离是因为 KL 对**尺度差异**更敏感，也更符合高斯模型下的似然。

## Slide 19 · 例子设置

- $x = Fz + v$，$z \sim \mathcal{N}(0,I)$，$v \sim \mathcal{N}(0,D)$，$D$ 对角；$F \in \mathbb{R}^{20\times 3}$。
- $\Sigma$ 是由 $N = 3000$ 个样本估计的经验协方差矩阵。
- 可接受近似的集合

```math
C = \left\{ \hat\Sigma \ \middle|\ \lVert \Sigma^{-1/2}(\hat\Sigma - \Sigma)\Sigma^{-1/2} \rVert \le \beta \right\}
```

- trace heuristic：

```math
\begin{aligned}
\text{minimize} \quad & \operatorname{Tr} X \\
\text{subject to} \quad & X \succeq 0, \quad d \succeq 0 \\
& \lVert \Sigma^{-1/2}(X + \operatorname{diag}(d) - \Sigma)\Sigma^{-1/2} \rVert \le \beta
\end{aligned}
```

## Slide 20 · trace 近似的结果

[Figure 9：左图横轴 $\beta$（$10^{-2}$ 到 $10^{0}$ 对数），纵轴 $\operatorname{Rank}(X)$（2 到 16）；曲线在 $\beta \approx 0.1357$ 处出现明显的 knee（拐点）：$\beta$ 稍小则秩飙升。右图同一 $\beta$ 轴，纵轴 $\lambda_i(X)$（$10^{-4}$ 到 $10^{2}$ 对数），画出各奇异值随 $\beta$ 的衰减，可见在 knee 处只有前 3 个奇异值显著。]

## Slide 21 · 结论

- 在 $\beta = 0.1357$（权衡曲线的 knee）处，得到
  - $\angle(\operatorname{range}(X), \operatorname{range}(FF^{T})) = 6.8^\circ$
  - $\lVert d - \operatorname{diag}(D)\rVert / \lVert \operatorname{diag}(D)\rVert = 0.07$
- 也就是说，我们**从经验协方差中恢复出了因子模型**。

两个指标各查一件事：第一行查「子空间对不对」——$X$ 的列空间与真实 $F$ 的列空间夹角只有 $6.8^\circ$，说明三个因子方向被找回来了；第二行查「特质噪声对不对」——对角部分相对误差 7%。而这一切的输入只是 $N = 3000$ 个样本、没有任何关于 $r = 3$ 的先验提示，$r$ 是从 $\beta$ 的 knee 自动浮现的。这就是 trace heuristic 的价值：**用一个凸问题替代「枚举因子个数」这个离散模型选择**。
