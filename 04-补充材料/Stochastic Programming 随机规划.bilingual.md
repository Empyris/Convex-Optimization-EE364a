# Stochastic programming（随机规划）

> 源文件：`04-补充材料/Stochastic Programming 随机规划.pdf`，EE364A 讲义，21 页。参考来源：Nemirovski & Shapiro。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲结构

- stochastic programming（随机规划）
- "certainty equivalent"（确定性等价）问题
- violation / shortfall constraint and penalty（违反量 / 缺口约束与惩罚）
- Monte Carlo sampling method（蒙特卡洛采样方法）
- validation（样本外验证）

## Slide 2 · 什么是随机规划

- objective 与 constraint 函数 $f_i(x,\omega)$ 同时依赖优化变量 $x$ 与 random variable（随机变量）$\omega$。
- $\omega$ 用来建模：
  - 参数变化与不确定性
  - 实现、制造、运行过程中的随机波动
- $\omega$ 的**取值未知，但分布已知**。
- 目标：选 $x$，使得
  - 约束在平均意义上成立，或以高概率成立
  - 目标在平均意义上小，或以高概率小

「分布已知」这个假设是整讲的支点：它把「不确定性」变成「可以在分布上做期望/分位数运算的对象」，从概率论问题变成优化问题。反过来说，如果分布本身也不可靠，后面所有结论的可靠性都跟着打折——这一点在 chance constraint 那一讲里会以「$\eta=0.999$ 无意义」的形式再出现一次。

## Slide 3 · 基本形式与凸性

基本的 stochastic programming problem：

```math
\begin{aligned}
\text{minimize} \quad & F_0(x) = \mathbb{E} f_0(x,\omega) \\
\text{subject to} \quad & F_i(x) = \mathbb{E} f_i(x,\omega) \le 0, \quad i = 1,\dots,m
\end{aligned}
```

- 变量是 $x$。
- 问题数据是 $f_i$ 以及 $\omega$ 的分布。
- 若对每个 $\omega$，$f_i(x,\omega)$ 关于 $x$ 是 convex 的：
  - 则 $F_i$ 也是 convex 的；
  - 因此该 stochastic programming problem 是凸问题。
- 只有极少数情形下 $F_i$ 有解析表达式；其余情形只能近似求解。

凸性为什么能保住：期望是一个**非负权重的积分**，即 $F_i(x) = \int f_i(x,\omega)\,p(\omega)\,d\omega$，而「convex 函数的非负加权和仍是 convex」对积分同样成立（Jensen 不等式的等号/不等式形式）。所以凸性在「对 $\omega$ 做平均」这一步是不丢失的——这让随机规划在概念上仍属于凸优化，代价转移到了「期望算不出来」上。

## Slide 4 · $F_i$ 有解析形式的例子

- $f(x) = \lVert Ax - b \rVert_2^2$，其中 $A$、$b$ 是随机的。
- $F(x) = \mathbb{E} f(x) = x^{T}Px - 2q^{T}x + r$，其中

```math
P = \mathbb{E}(A^{T}A), \qquad q = \mathbb{E}(A^{T}b), \qquad r = \mathbb{E}(\lVert b \rVert_2^2)
```

- 只需要 $(A,b)$ 的二阶矩（second moment）。
- 随机约束 $\mathbb{E} f(x) \le 0$ 可以写成标准的 quadratic inequality（二次不等式）。

概率在这里被彻底蒸发了：期望只把 $\mathbb{E}(A^TA)$、$\mathbb{E}(A^Tb)$、$\mathbb{E}(\lVert b\rVert^2)$ 这三个矩吞进来，之后就与原分布无关。这是「能解析求出的少数情形」的典型结构——**被积函数关于 $\omega$ 是二次型**，所以只用到二阶矩。

## Slide 5 · certainty-equivalent 问题

- certainty-equivalent（又称 mean field，均值场）问题：

```math
\begin{aligned}
\text{minimize} \quad & f_0(x, \mathbb{E}\omega) \\
\text{subject to} \quad & f_i(x, \mathbb{E}\omega) \le 0, \quad i = 1,\dots,m
\end{aligned}
```

- 粗略地说：**忽略参数变化**（把随机量换成它的均值）。
- 若对每个 $x$，$f_i$ 关于 $\omega$ 是 convex 的，那么
  - $f_i(x, \mathbb{E}\omega) \le \mathbb{E} f_i(x,\omega)$（Jensen 不等式）
  - 所以 certainty-equivalent 问题的最优值是 stochastic 问题最优值的**下界**（lower bound）。

这条下界的意义要说清：CE 问题总是「乐观」的，因为凸函数在均值处的值不超过均值处的函数值——把随机性抹平等于免费获得了 Jensen 给的好处。所以 CE 解不是一个可行解，而是一个标杆：真实的最优值不会低于它，二者之差就是「为不确定性付的价」（price of robustness）。

## Slide 6 · 例子：PDF 对比

- 最小化 $\mathbb{E}\lVert Ax-b\rVert_1$；$A_{ij}$ 在 $\bar A_{ij} \pm \gamma_{ij}$ 上均匀分布，$b_i$ 在 $\bar b_i \pm \delta_i$ 上均匀分布。
- 给出 stochastic 最优解与 certainty-equivalent 解的目标值 PDF。
- CE 问题给出的下界是 5.96。

[Figure 1：两张 $\lVert Ax-b\rVert_1$ 的直方图（横轴 0–18，纵轴频数 0–18 左右）：左侧为 stochastic solution，分布明显左移且集中；右侧为 certainty equivalent solution，分布右移且更散。]

图读法：CE 解在**每个具体 $\omega$ 上**都比随机解差（分布整体右移），但它的最优值（按 $\mathbb{E}$ 算）反而更低——这不矛盾：CE 解是照着 $\mathbb{E}\omega$ 定制的，一旦真实参数偏离均值就崩；而随机解是「对各种 $\omega$ 都好」的折中。这就是为什么 CE 的下界听上去很乐观、实际表现却常常更差。

## Slide 7 · 期望违反量约束与惩罚

把 $\mathbb{E} f_i(x,\omega) \le 0$ 换成：

- $\mathbb{E} f_i(x,\omega)_+ \le \epsilon$（左边是 expected violation，期望违反量）
- $\mathbb{E}\left(\max_i f_i(x,\omega)_+\right) \le \epsilon$（左边是 expected worst violation，期望最坏违反量）

变体：把 violation / shortfall penalty 加到目标里

```math
\text{minimize} \quad \mathbb{E}\left( f_0(x,\omega) + \sum_{i=1}^{m} c_i f_i(x,\omega)_+ \right)
```

其中 $c_i > 0$ 是违反约束的 penalty rate（惩罚费率）。

- 若 $f_i$ 关于 $x$ 是 convex 的，这些都是凸问题。

为什么要用 $(\cdot)_+$ 而不是直接用 $f_i$：$\mathbb{E} f_i \le 0$ 允许「一半严重违反、一半超额满足」相互抵消——平均值达标但实际天天出事。取正部后，超额满足的部分不再能「挣钱」抵账，只剩下真正的违反量被计费。这是风险管理里非常实用的一步，代价是 $(\cdot)_+$ 引入一个不可微点（对优化无害，convex 且可分片线性）。

## Slide 8 · chance constraint 与 percentile optimization

- chance constraint（$\eta$ 是 confidence level）：

```math
\operatorname{Prob}(f_i(x,\omega) \le 0) \ge \eta
```

  - 某些情形下是 convex 的
  - 一般关心 $\eta = 0.9, 0.95, 0.99$
  - $\eta = 0.999$ 无意义（除非你对分布尾部有把握）

- percentile optimization（$\gamma$ 是 $\eta$-percentile）：

```math
\begin{aligned}
\text{minimize} \quad & \gamma \\
\text{subject to} \quad & \operatorname{Prob}(f_0(x,\omega) \le \gamma) \ge \eta
\end{aligned}
```

  - 某些情形下是 convex 或 quasi-convex 的

- 这些内容下一讲展开。

## Slide 9 · 怎么解

- 特殊情形有解析解，例如期望能解析求出时：
  - $\omega$ 在 $f_i$ 中以二次形式出现
  - $\omega$ 只取有限多个值
- 一般情形：用（Monte Carlo）sampling 求近似解。

## Slide 10 · 有限事件集（scenario）

- 设 $\omega \in \{\omega_1,\dots,\omega_N\}$，$\pi_j = \operatorname{Prob}(\omega = \omega_j)$。
- 有时称为 scenario（情景）；常见 $\pi_j = 1/N$。
- 随机规划问题变成

```math
\begin{aligned}
\text{minimize} \quad & F_0(x) = \sum_{j=1}^{N} \pi_j f_0(x,\omega_j) \\
\text{subject to} \quad & F_i(x) = \sum_{j=1}^{N} \pi_j f_i(x,\omega_j) \le 0, \quad i = 1,\dots,m
\end{aligned}
```

- 若 $f_i$ 关于 $x$ 是 convex 的，这是一个（标准）凸问题。
- 计算复杂度随 scenario 数 $N$ **线性**增长。

线性增长这一条是全部实用性的来源：通用随机规划是无穷维的（每个 $\omega$ 一条约束），有限 scenario 把它变成 $N$ 倍的规模，而且结构是「同一个 $x$ 被 $N$ 份副本共享」——这种结构后来在分布式优化里发展成 dual decomposition / ADMM 的标准形态。

## Slide 11 · Monte Carlo 采样法

- 求解随机规划问题的通用（近似）方法。
- 生成 $N$ 个 sample（realization）$\omega_1,\dots,\omega_N$，配以概率 $\pi_1,\dots,\pi_N$（通常 $\pi_j = 1/N$）。
- 构造 sample average approximation（样本均值近似）：

```math
\hat F_i(x) = \sum_{j=1}^{N} \pi_j f_i(x,\omega_j), \quad i = 0,\dots,m
```

- 这些量是 random variable（通过 $\omega_1,\dots,\omega_N$ 随机），均值为 $\mathbb{E} f_i(x,\omega) = F_i(x)$。

## Slide 12 · 解 sample average 问题

```math
\begin{aligned}
\text{minimize} \quad & \hat F_0(x) \\
\text{subject to} \quad & \hat F_i(x) \le 0, \quad i = 1,\dots,m
\end{aligned}
```

- 解 $x^\star_{\text{mcs}}$ 与最优值 $\hat F_0(x^\star_{\text{mcs}})$ 都是 random variable（希望接近原问题的 $x^\star$ 与 $p^\star$）。
- 理论上：
  - （在一定技术条件下）当 $N \to \infty$ 时 $x^\star_{\text{mcs}} \to x^\star$；
  - $\mathbb{E}\hat F_0(x^\star_{\text{mcs}}) \le p^\star$。

第二条为什么是「≤」而不是「≈」：$\hat F_0$ 是 $F_0$ 的无偏估计，但**在最小值处取期望**与**在期望处取最小值**不是一回事（$x^\star_{\text{mcs}}$ 依赖样本，是一个随机变量，而样本平均问题总是比真实问题更容易被拟合），所以 $\mathbb{E}$ 与 $\min$ 交换方向后只能得到不等式。这条偏差的量级正是 Slide 13 的验证要盯的东西。

## Slide 13 · 样本外验证

- 检验 $N$ 是否「足够大」的实用方法。
- 用第二组样本（validation set，验证集）$\omega_1^{\text{val}},\dots,\omega_M^{\text{val}}$，概率 $\pi^{\text{val}}_1,\dots,\pi^{\text{val}}_M$（通常 $M \gg N$）；原来的样本集称为 training set（训练集）。
- 计算

```math
\hat F_i^{\text{val}}(x^\star_{\text{mcs}}) = \sum_{j=1}^{M} \pi^{\text{val}}_j f_i(x^\star_{\text{mcs}}, \omega^{\text{val}}_j), \quad i = 0,\dots,m
```

- 若 $\hat F_i(x^\star_{\text{mcs}}) \approx \hat F_i^{\text{val}}(x^\star_{\text{mcs}})$，我们对 $x^\star_{\text{mcs}} \approx x^\star$ 的信心增强。
- 否则增大 $N$，重新计算 $x^\star_{\text{mcs}}$。

## Slide 14 · 例子设置

考虑问题

```math
\begin{aligned}
\text{minimize} \quad & F_0(x) = \mathbb{E} \max_i (Ax+b)_i \\
\text{subject to} \quad & F_1(x) = \mathbb{E} \max_i (Cx+d)_i \le 0
\end{aligned}
```

变量 $x \in \mathbb{R}^n$；$A \in \mathbb{R}^{m\times n}$、$b \in \mathbb{R}^m$、$C \in \mathbb{R}^{k\times n}$、$d \in \mathbb{R}^k$ 是随机的。

- 实例：$n = 10$，$m = 20$，$k = 5$。
- certainty-equivalent 最优值给出下界 19.1。
- 用 Monte Carlo sampling，$N = 10, 100, 1000$。
- validation set 用 $M = 10000$。

## Slide 15 · 采样量对结果的影响

| 量 | $N=10$ | $N=100$ | $N=1000$ |
|---|---|---|---|
| $F_0$（training） | 51.8 | 54.0 | 55.4 |
| $F_0$（validation） | 56.0 | 54.8 | 55.2 |
| $F_1$（training） | 0 | 0 | 0 |
| $F_1$（validation） | 1.3 | 0.7 | −0.03 |

结论：

- $N = 10$ 样本太少。
- $N = 100$ 更好，但仍不够。
- $N = 1000$ 大概可以了。

这张表的诊断逻辑是全讲最实用的一段：**看 training 与 validation 的差**。$N=10$ 时 $F_0$ 训练 51.8、验证 56.0（差 4.2），且约束 $F_1$ 在训练集上恰好等于 0（被样本平均「顶死」在边界），验证却有 1.3 的违反——典型的 overfitting：样本太少时，优化会精确利用样本的噪声把约束压到等于零，出去就失效。$N=1000$ 时训练 55.4、验证 55.2，且验证违反量 −0.03（负值即满足），说明估计已经稳定。

## Slide 16 · 生产计划（需求不确定）

- 生产 $m$ 种成品，产量 $q = (q_1,\dots,q_m)$。
- 采购 $n$ 种原料，数量 $r = (r_1,\dots,r_n)$，单价 $c = (c_1,\dots,c_n)$，总成本 $c^{T}r$。
- 生产过程要求 $r \succeq Aq$；$A_{ij}$ 是每单位成品 $j$ 所需的原料 $i$ 的量。
- 产品需求 $d = (d_1,\dots,d_m)$ 是随机的，分布已知。
- 产品价格 $p = (p_1,\dots,p_m)$，总收入为 $p^{T}\min(d,q)$。
- 最大化（期望）净收入（变量 $q$、$r$）：

```math
\begin{aligned}
\text{maximize} \quad & \mathbb{E}\, p^{T}\min(d,q) - c^{T}r \\
\text{subject to} \quad & r \succeq Aq, \quad q \succeq 0, \quad r \succeq 0
\end{aligned}
```

`min(d,q)` 是这里的核心：产出超过需求的部分**卖不出去**，所以收入对 $q$ 是 $\min$ 型而非线性型。$\min$ 是 concave，故 $-c^Tr$ 加上它是 concave，最大化 concave 目标合法；而 $\min$ 关于 $q$ 的分段线性结构也让它能写成 LP（引入 $s \le d, s \le q$ 两个线性约束）。

## Slide 17-18 · 生产计划的数值结果

- 实例：$n = 10$，$m = 5$，$d$ 服从 log-normal（对数正态）。
- certainty-equivalent 问题给出**上界** 170.7（注意这里是最大化，方向反过来）。
- 用 Monte Carlo sampling，$N = 2000$ 个训练样本。
- 用 $M = 10000$ 个验证样本。

| 量 | 值 |
|---|---|
| $F_0$ training | 155.7 |
| $F_0$ validation | 155.1 |
| CE（用 $\bar d$） | 170.7 |
| CE validation | 141.1 |

[Figure 2：三张直方图（横轴 100–300），分别为 training set stochastic solution、validation set stochastic solution、validation set CE solution。前两张几乎重合，第三张（CE 解在真实需求下的表现）明显左移且更散。]

这张表是全讲的「结论页」：CE 解报出 170.7 的高分，那是在**用均值需求评估自己**的情况下；把它放到真实随机需求下验证，只有 141.1——比随机解的 155.1 低了 9%。而随机解的训练值 155.7 与验证值 155.1 只差 0.6。一句话：**只报 in-sample 数值的解，跨出样本就可能崩；CE 的高分是自我评估的产物。**

## Slide 19 · 最小平均损失预测

- $(x,y) \in \mathbb{R}^n \times \mathbb{R}$ 服从某个 joint distribution（联合分布）。
- 找权重向量 $w \in \mathbb{R}^n$，使 $w^{T}x$ 是 $y$ 的好估计。
- 选 $w$ 最小化 convex loss function $l$ 的期望值：

```math
J(w) = \mathbb{E}\, l(w^{T}x - y)
```

  - $l(u) = u^2$：mean-square error（均方误差）
  - $l(u) = \lvert u \rvert$：mean-absolute error（平均绝对误差）

- 联合分布未知，但有独立样本（training data）$(x_i,y_i)$，$i = 1,\dots,N$。

这一段把「随机规划」直接连到了机器学习：期望风险 $J(w)$ 就是 stochastic programming 的目标函数，而后面用的 sample average 就是 empirical risk（经验风险）。**结构风险最小化那套语言换了个名字而已。**

## Slide 20 · 训练与验证

- Monte Carlo 采样法（这里就叫 training）：

```math
w_{\text{sa}} = \arg\min_{w}\left( \frac{1}{N}\sum_{i=1}^{N} l(w^{T}x_i - y_i) \right)
```

并记对应的 sample average loss 为 $J_{\text{sa}}$。

- 在另一组 $M$ 个样本上验证预测器 $y \approx w_{\text{sa}}^{T}x$：

```math
J_{\text{val}} = \frac{1}{M}\sum_{i=1}^{M} l(w_{\text{sa}}^{T}x^{\text{val}}_i - y^{\text{val}}_i)
```

- 若 $J_{\text{sa}} \approx J_{\text{val}}$（且 $M$ 足够大），我们说这个 predictor generalizes（泛化）。

## Slide 21 · 非对称损失例子

- $n = 10$；$N = 1000$ 个训练样本；$M = 10000$ 个验证样本。
- $l(u) = (u)_+ + 4(u)_-$（under-predicting 的代价是 4 倍）。

[Figure 3：上下两张预测误差直方图（横轴 −0.2 到 0.4）：上图为 training set prediction errors（纵轴 0–200 左右），下图为 validation set prediction errors（纵轴 0–2000 左右）；两者形状一致，误差分布明显偏右（低估侧被 4 倍惩罚压住，故略偏于高估）。]

非对称损失的意义：$l(u) = (u)_+ + 4(u)_-$ 里 $(u)_+$ 是 $w^Tx - y > 0$（高估）的代价，$(u)_-$ 是低估的代价，后者乘 4。于是最优预测会**故意偏高**（宁可高估四次、不愿低估一次），这正好对应「库存备货」这类场景的真实成本结构。而 training 与 validation 两张直方图形状一致，说明 $N = 1000$ 足够。
