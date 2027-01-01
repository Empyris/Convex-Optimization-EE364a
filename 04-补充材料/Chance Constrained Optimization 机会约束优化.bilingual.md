# Chance constrained optimization（机会约束优化）

> 源文件：`04-补充材料/Chance Constrained Optimization 机会约束优化.pdf`，EE364A 讲义，22 页。参考来源：Rockafellar & Uryasev、Nemirovski & Shapiro。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲结构

- chance constraint（机会约束）与 percentile optimization（分位数优化）
- log-concave distribution 情形下的 chance constraint
- chance constraint 的 convex approximation（凸近似）

## Slide 2 · chance constraint 与 percentile optimization

chance constraint（$\eta$ 是 confidence level，置信水平）：

```math
\operatorname{Prob}(f_i(x, \omega) \le 0) \ge \eta
```

- 在某些情形下是 convex 的（后面讲）。
- 实际关心的 $\eta$ 一般是 0.9、0.95、0.99。
- $\eta = 0.999$ 是**没有意义**的（除非你对分布的尾部真的很有把握）。

percentile optimization（$\gamma$ 是 $\eta$-percentile，$\eta$ 分位数）：

```math
\begin{aligned}
\text{minimize} \quad & \gamma \\
\text{subject to} \quad & \operatorname{Prob}(f_0(x, \omega) \le \gamma) \ge \eta
\end{aligned}
```

- 在某些情形下是 convex 或 quasi-convex 的（后面讲）。

为什么 $\eta = 0.999$ 无意义：从 0.99 提到 0.999 看起来只差一个数量级，但概率约束的解由**尾部**行为决定，而尾部恰恰是模型假设最不可靠、数据最稀薄的地方（要估 $10^{-3}$ 的分位数，你的样本量与分布族选择都在裸奔）。这不是数值问题，是建模问题。

## Slide 3 · VaR 与 CVaR

random variable $z$ 在水平 $\eta$ 下的 value-at-risk：

```math
\operatorname{VaR}(z; \eta) = \inf\{\, \gamma \mid \operatorname{Prob}(z \le \gamma) \ge \eta \,\}
```

- chance constraint $\operatorname{Prob}(f_i(x,\omega) \le 0) \ge \eta$ 等价于 $\operatorname{VaR}(f_i(x,\omega); \eta) \le 0$。

conditional value-at-risk：

```math
\operatorname{CVaR}(z; \eta) = \inf_{\beta} \left( \beta + \frac{1}{1-\eta} \mathbb{E}(z - \beta)_+ \right)
```

- $\operatorname{CVaR}(z;\eta) \ge \operatorname{VaR}(z;\eta)$（后面详述）。

一句话看清区别：VaR 问「多少分位数」，CVaR 问「最坏那 $1-\eta$ 部分的平均值」。VaR 是分位数，一般**非凸**（分布双峰时可行集被切断）；CVaR 是一个「inf over $\beta$」的表达式，天然 convex——这就是凸优化里用 CVaR 代替 VaR 的全部理由。

## Slide 4 · CVaR 的解释

（对连续分布）在 CVaR 定义中，最优的 $\beta^\star = \operatorname{VaR}(z;\eta)$：

```math
0 = \frac{d}{d\beta}\left( \beta + \frac{1}{1-\eta}\mathbb{E}(z-\beta)_+ \right) = 1 - \frac{1}{1-\eta}\operatorname{Prob}(z \ge \beta)
```

所以 $\operatorname{Prob}(z \ge \beta^\star) = 1-\eta$。

conditional tail expectation（条件尾期望，也叫 expected shortfall）：

```math
\begin{aligned}
\mathbb{E}(z \mid z \ge \beta^\star) &= \mathbb{E}(\beta^\star + (z - \beta^\star) \mid z \ge \beta^\star) \\
&= \beta^\star + \mathbb{E}((z-\beta^\star)_+) / \operatorname{Prob}(z \ge \beta^\star) \\
&= \operatorname{CVaR}(z;\eta)
\end{aligned}
```

这段推导说明 CVaR 不是一个人为定义，它就是「最坏 $1-\eta$ 尾部的平均损失」。括号里是完整的机制链：把 $z$ 拆成 $\beta^\star$ 加上超出部分，取条件期望，超出部分的条件期望刚好等于无条件期望除以尾概率。这个等式把「分位数上的点值」升级为「尾部平均值」，而后者对分布扰动是连续依赖的——VaR 不是。

## Slide 5 · log-concave 分布下的 chance constraint

假设：

- $\omega$ 的密度 $p(\omega)$ 是 log-concave（对数凹）的；
- 集合 $C = \{(x,\omega) \mid f(x,\omega) \le 0\}$ 关于 $(x,\omega)$ 是 convex 的。

那么

```math
\operatorname{Prob}(f(x,\omega) \le 0) = \int \mathbf{1}((x,\omega) \in C)\, p(\omega)\, d\omega
```

是 log-concave 的，因为被积函数是对数凹的（指示函数取 $\exp$ 后是 $-\infty$/$0$ 的凹函数，乘以 log-concave 密度仍是 log-concave，而 log-concave 对积分封闭——Prékopa-Leindler 不等式）。

于是 chance constraint $\operatorname{Prob}(f(x,\omega)\le 0) \ge \eta$ 可以写成 convex constraint：

```math
\log \operatorname{Prob}(f(x,\omega) \le 0) \ge \log \eta
```

这条路的妙处：不做任何近似，直接得到凸约束。代价是左边的概率往往没有闭式，实际计算要么用高维积分，要么在特殊分布（如 Gaussian $\Rightarrow$ SOCP）下才落地。

## Slide 6 · 参数服从正态分布的线性不等式

考虑 $a^{T}x \le b$，其中 $a \sim \mathcal{N}(\bar a, \Sigma)$。则

```math
a^{T}x - b \sim \mathcal{N}(\bar a^{T}x - b,\ x^{T}\Sigma x)
```

因此

```math
\operatorname{Prob}(a^{T}x \le b) = \Phi\left( \frac{b - \bar a^{T}x}{\sqrt{x^{T}\Sigma x}} \right)
```

于是

```math
\operatorname{Prob}(a^{T}x \le b) \ge \eta \iff b - \bar a^{T}x \ge \Phi^{-1}(\eta)\,\lVert \Sigma^{1/2}x \rVert_2
```

当 $\eta \ge 0.5$（即 $\Phi^{-1}(\eta) \ge 0$）时，这是一个 second-order cone constraint（二阶锥约束）。

这一步是全讲最实用的转换：**概率约束 $\to$ 一个均值项减范数项**。直觉上「以概率 $\eta$ 满足」被翻译成「均值满足，并留出与标准差成正比的 margin（余量）」，系数 $\Phi^{-1}(\eta)$ 就是「几个 $\sigma$」。$x^{T}\Sigma x$ 化成 $\lVert\Sigma^{1/2}x\rVert_2^2$，再开方成范数，正是它能变成 SOC 的原因。

## Slide 7 · 组合优化例子

- $x \in \mathbb{R}^n$ 是 portfolio allocation（资产配置），$x_i$ 是资产 $i$ 的（比例）position（持仓）。
- $x$ 必须满足 $\mathbf{1}^{T}x = 1$，$x \in C$（$C$ 是凸的 portfolio 约束集）。
- portfolio return（以百分比计）是 $p^{T}x$，其中 $p \sim \mathcal{N}(\bar p, \Sigma)$（更现实的模型是 $p$ 服从 log-normal）。
- 目标：在「亏损概率有上限」的约束下最大化 expected return。

## Slide 8 · 问题形式

```math
\begin{aligned}
\text{maximize} \quad & \mathbb{E}\, p^{T}x \\
\text{subject to} \quad & \operatorname{Prob}(p^{T}x \le 0) \le \beta \\
& \mathbf{1}^{T}x = 1, \quad x \in C
\end{aligned}
```

在 $\beta \le 1/2$ 时可以写成凸问题：

```math
\begin{aligned}
\text{maximize} \quad & \bar p^{T}x \\
\text{subject to} \quad & \bar p^{T}x \ge \Phi^{-1}(1-\beta)\,\lVert \Sigma^{1/2}x \rVert_2 \\
& \mathbf{1}^{T}x = 1, \quad x \in C
\end{aligned}
```

（当 $C$ 是多面体时，这是一个 SOCP。）

注意 $\beta \le 1/2$ 这个条件不是技术性赘述：$\beta$ 是「亏损概率上限」，若允许 $\beta > 1/2$，$\Phi^{-1}(1-\beta) < 0$，约束退化成 $\bar p^{T}x \ge$ 负数乘范数，本身就非凸（右边是 $-\lVert\cdot\rVert$，concave 的函数下界不构成凸可行域）。

## Slide 9 · 数值例子

- $n = 10$ 个资产，$\beta = 0.05$，$C = \{x \mid x \succeq -0.1\}$（允许最多 10% 卖空）。
- 比较三个组合：最优组合 / 去掉亏损风险约束的最优组合 / 均匀组合 $(1/n)\mathbf{1}$。

| portfolio | $\mathbb{E}\,p^{T}x$ | $\operatorname{Prob}(p^{T}x \le 0)$ |
|---|---|---|
| optimal | 7.51 | 5.0% |
| w/o loss constraint | 10.66 | 20.3% |
| uniform | 3.41 | 18.9% |

这张表是全讲的承重点：加入 5% 亏损概率约束后，期望收益从 10.66 掉到 7.51（**约 30% 的收益是为 15 个百分点的尾部风险付的价**）。而「均匀组合」的亏损概率 18.9% 居然和「无约束最优」的 20.3% 差不多，收益却只有三分之一——说明 naive 分散并不自动带来尾部保护，风险来自协方差结构而非持仓集中度。

## Slide 10 · 收益分布

[Figure 1：三张并列的收益分布图（optimal / w/o loss constraint / uniform），横轴 $-20$ 到 $30$（百分比收益），纵轴为频数；用于直观对比三种组合的分布形状与左尾厚度。原图为矢量散点，PDF 文本层无可抽取数据。]

## Slide 11 · chance constraint 上界的凸近似（核心构造）

- 假设 $f_i(x,\omega)$ 关于 $x$ 是 convex 的。
- 设 $\varphi : \mathbb{R} \to \mathbb{R}$ 非负、convex、nondecreasing，且 $\varphi(0) = 1$。
- 对任意 $\alpha_i > 0$，恒有 $\varphi(z/\alpha_i) \ge \mathbf{1}(z > 0)$（对所有 $z$），于是

```math
\mathbb{E}\,\varphi(f_i(x,\omega)/\alpha_i) \ge \operatorname{Prob}(f_i(x,\omega) > 0)
```

- 因此下面这个（convex 的）约束

```math
\mathbb{E}\,\varphi(f_i(x,\omega)/\alpha_i) \le 1 - \eta
```

保证 chance constraint $\operatorname{Prob}(f_i(x,\omega)\le 0) \ge \eta$ 成立。
- 这对任意 $\alpha_i > 0$ 都成立；接下来讲如何在 $\alpha_i$ 上做优化。

这段是整讲的发动机，值得把机制拆开：$\varphi$ 在 $\mathbb{R}_+$ 上压制指示函数（$\varphi(z/\alpha) \ge \mathbf{1}(z>0)$），取期望就得到「用可积的量控制不可积的指示函数」。$\varphi(0)=1$ 保证在 $z=0$ 处恰好贴合，不浪费松弛。**约束变紧了（conservative），但换来了凸性与可计算性**——所有 chance constraint 的凸近似都是这个模板的特例。

## Slide 12 · 对 $\alpha_i$ 也做优化

- 把约束写成

```math
\mathbb{E}\,\alpha_i \varphi(f_i(x,\omega)/\alpha_i) \le \alpha_i(1-\eta)
```

- （perspective function，透视函数）$v\varphi(u/v)$ 在 $v > 0$ 上关于 $(u,v)$ convex，且关于 $u$ nondecreasing。
- 所以复合 $\alpha_i\varphi(f_i(x,\omega)/\alpha_i)$ 关于 $(x,\alpha_i)$ 在 $\alpha_i>0$ 上是 convex 的。
- 因此上面的约束关于 $x$ 与 $\alpha_i$ 是 convex 的。
- 于是可以用凸优化同时在 $x$ 与 $\alpha_i > 0$ 上优化。
- 这样得到一个 convex stochastic optimization problem，它是 chance-constrained problem 的 conservative approximation（保守近似）。
- 下面看几个特例。

透视函数在这里不是装饰：它把「分母里也有变量」这件事变成合法操作。$\alpha\varphi(f/\alpha)$ 是 $(\alpha, f)$ 的 perspective，perspective 保凸，所以原来「$\varphi$ 只能作用于定标后的量」的限制被解除，$\alpha$ 顺理成章变成决策变量——**这是把不等式调紧/调松的自由度交还给优化的关键一步**。

## Slide 13 · Markov 型上界

- 取 $\varphi(u) = (u+1)_+$，得到 Markov bound：对任意 $\alpha_i > 0$，

```math
\operatorname{Prob}(f_i(x,\omega) > 0) \le \mathbb{E}(f_i(x,\omega)/\alpha_i + 1)_+
```

- convex 近似约束

```math
\mathbb{E}\,\alpha_i (f_i(x,\omega)/\alpha_i + 1)_+ \le \alpha_i(1-\eta)
```

可写成

```math
\mathbb{E}(f_i(x,\omega) + \alpha_i)_+ \le \alpha_i(1-\eta)
```

- 可以在 $x$ 与 $\alpha_i \ge 0$ 上一起优化。

## Slide 14 · 通过 CVaR 解释

- 把保守近似写成

```math
\frac{\mathbb{E}(f_i(x,\omega) + \alpha_i)_+}{1-\eta} - \alpha_i \le 0
```

- 左边关于 $(x,\alpha_i)$ 是 convex 的，所以对 $\alpha_i$ 取下确界

```math
\inf_{\alpha_i > 0}\left( \frac{\mathbb{E}(f_i(x,\omega)+\alpha_i)_+}{1-\eta} - \alpha_i \right)
```

关于 $x$ 是 convex 的。
- 这个下确界正是 $\operatorname{CVaR}(f_i(x,\omega); \eta)$（可证明 $\alpha_i>0$ 这个限制可以去掉）。
- 所以该 convex 近似是把 $\operatorname{VaR}(f_i(x,\omega);\eta) \le 0$ 替换成 $\operatorname{CVaR}(f_i(x,\omega);\eta) \le 0$，而后者关于 $x$ 是 convex 的。

这一页解释了 Slide 13 的 Markov 界**其实就是 CVaR**。所以「Markov 界」和「CVaR 约束」不是两条独立技巧，而是同一个东西的两种写法；Markov 这个名字给的是概率不等式视角，CVaR 给的是风险度量视角，而在优化里后者能直接写成线性规划（$\alpha$ 换成分段线性的辅助变量，$(z)_+$ 变成一把不等式）。

## Slide 15 · Chebyshev 型上界

- 取 $\varphi(u) = (u+1)_+^2$，得到 Chebyshev bound：对任意 $\alpha_i > 0$，

```math
\operatorname{Prob}(f_i(x,\omega) > 0) \le \mathbb{E}(f_i(x,\omega)/\alpha_i + 1)_+^2
```

- convex 近似约束

```math
\mathbb{E}\,\alpha_i (f_i(x,\omega)/\alpha_i + 1)_+^2 \le \alpha_i(1-\eta)
```

可写成

```math
\mathbb{E}(f_i(x,\omega)+\alpha_i)_+^2 / \alpha_i \le \alpha_i(1-\eta)
```

## Slide 16 · 传统 Chebyshev 界

- 去掉下标 $+$（即把截断去掉），得到更保守的约束

```math
\mathbb{E}\,\alpha_i(f_i(x,\omega)/\alpha_i + 1)^2 \le \alpha_i(1-\eta)
```

可写成

```math
2\,\mathbb{E} f_i(x,\omega) + (1/\alpha_i)\,\mathbb{E} f_i(x,\omega)^2 + \alpha_i \eta \le 0
```

- 对 $\alpha_i$ 最小化给出 $\alpha_i = (\mathbb{E} f_i(x,\omega)^2 / \eta)^{1/2}$，于是得到约束

```math
\mathbb{E} f_i(x,\omega) + \left( \eta\, \mathbb{E} f_i(x,\omega)^2 \right)^{1/2} \le 0
```

它只依赖 $f_i$ 的一阶与二阶矩。

这一路正是「去掉 $+$ 截断」换来的代价与收益：代价是更保守（对 $f_i \le 0$ 的样本不再免罚），收益是 $\alpha$ 可以**闭式**求得，最后剩下一个只用 mean 与 second moment 的约束。这就是「均值 + 若干倍标准差」这种工程习惯的理论来源。

## Slide 17 · 例子：线性约束的 Chebyshev 近似

- $f_i(x) = a^{T}x - b$，其中 $a$ 随机，$\mathbb{E} a = \bar a$，$\mathbb{E} aa^{T} = \Sigma$。
- chance constraint 的传统 Chebyshev 近似是

```math
\bar a^{T}x - b + \eta^{1/2}\left( x^{T}\Sigma x - 2b\bar a^{T}x + b^2 \right)^{1/2} \le 0
```

- 可写成 second-order cone constraint

```math
\bar a^{T}x - b + \eta^{1/2}\lVert (z, y) \rVert_2 \le 0
```

其中

```math
z = \Sigma^{1/2}x - b\Sigma^{-1/2}\bar a, \qquad y = b\left(1 - \bar a^{T}\Sigma^{-1}\bar a\right)^{1/2}
```

- 可以解释成 certainty-equivalent constraint（确定性等价约束），范数项就是「额外 margin」。

## Slide 18 · Chernoff 型上界

- 取 $\varphi(u) = \exp u$，得到 Chernoff bound：对任意 $\alpha_i > 0$，

```math
\operatorname{Prob}(f_i(x,\omega) > 0) \le \mathbb{E}\exp(f_i(x,\omega)/\alpha_i)
```

- convex 近似约束

```math
\mathbb{E}\,\alpha_i \exp(f_i(x,\omega)/\alpha_i) \le \alpha_i(1-\eta)
```

可写成

```math
\log \mathbb{E}\exp(f_i(x,\omega)/\alpha_i) \le \log(1-\eta)
```

（左边是 $f_i(x,\omega)$ 的 cumulant generating function，在 $1/\alpha_i$ 处取值。）

三种上界（Markov / Chebyshev / Chernoff）的差别只在 $\varphi$ 的选择：$\varphi$ 增长越快，上界越紧，但代价函数也越难保持凸性与可计算性。Chernoff 用的是指数函数，紧度最好，可它把问题从 SOCP 拉到了 exponential cone（EXP cone）——这就是为什么 ECOS / SCS 这类支持 EXP cone 的 solver 在风险约束里重要。

## Slide 19 · 例子：随机线性约束下的收益最大化

- 最大化一个线性 revenue function（收益函数），要求随机线性约束以概率 $\eta$ 成立：

```math
\begin{aligned}
\text{maximize} \quad & c^{T}x \\
\text{subject to} \quad & \operatorname{Prob}(\max(Ax - b) \le 0) \ge \eta
\end{aligned}
```

变量 $x \in \mathbb{R}^n$；$A \in \mathbb{R}^{m\times n}$、$b \in \mathbb{R}^m$ 是随机（Gaussian）的。

- Markov / CVaR 近似：

```math
\begin{aligned}
\text{maximize} \quad & c^{T}x \\
\text{subject to} \quad & \mathbb{E}(\max(Ax-b) + \alpha)_+ \le \alpha(1-\eta)
\end{aligned}
```

变量 $x \in \mathbb{R}^n$、$\alpha \in \mathbb{R}$。

注意这里 `max(Ax - b)` 把 $m$ 个随机约束**聚合**成一个标量：全部满足 $\iff$ 最大值 $\le 0$。这是处理「多个约束同时以概率满足」的标准技巧——否则你要处理 $m$ 个联合概率约束，而联合概率不分解。

## Slide 20 · Chebyshev 近似

```math
\begin{aligned}
\text{maximize} \quad & c^{T}x \\
\text{subject to} \quad & \mathbb{E}(\max(Ax-b)+\alpha)_+^2 / \alpha \le \alpha(1-\eta)
\end{aligned}
```

变量 $x \in \mathbb{R}^n$、$\alpha \in \mathbb{R}$。

- 这些近似问题的最优值是原问题的**下界**（lower bound）。

为什么一定是下界：近似把可行域收紧了（conservative），可行域变小 $\Rightarrow$ 最大化时最优值只会更低。所以近似解的收益是可保证的，而「它保守多少」才是要评估的量。

## Slide 21 · 数值对比

- 实例：$n = 5$，$m = 10$，$\eta = 0.9$。
- 用 sampling method（采样法）求解近似：$N = 1000$ 个 training sample，用 $M = 10000$ 个样本做验证。
- 与确定性问题的解比较：

```math
\begin{aligned}
\text{maximize} \quad & c^{T}x \\
\text{subject to} \quad & \mathbb{E} Ax \le \mathbb{E} b
\end{aligned}
```

- $\operatorname{Prob}(\max(Ax-b)\le 0)$ 在 training / validation 数据上的估计：

| 方法 | $c^{T}x$ | train | validate |
|---|---|---|---|
| Markov | 3.60 | 0.97 | 0.96 |
| Chebyshev | 3.43 | 0.97 | 0.96 |
| deterministic | 7.98 | 0.04 | 0.03 |

读表要点：确定性解（把随机量换成均值）收益几乎是近似解的两倍，但**满足概率只有 3–4%**，而要求是 90%——用均值代替随机变量，把这个约束彻底作废了。两种近似都超额满足（0.96 vs 要求 0.90），说明保守性真实存在，代价是收益砍半；Markov 与 Chebyshev 差别很小（3.60 vs 3.43），在这个实例里更紧的那类界没换来更多收益。

## Slide 22 · 数值结果图

[Figure 2：Markov 近似解下 $\max(Ax-b)$ 的 PDF（probability density），横轴约 $-25$ 到 $15$；曲线质量几乎全在 0 左侧，对应表中约 0.96 的满足概率。原图为矢量图，PDF 文本层只抽到坐标轴刻度。]
