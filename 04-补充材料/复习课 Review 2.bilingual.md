# EE364a Review Session 2（复习课 2）

> 源文件：`04-补充材料/复习课 Review 2.pdf`，EE364a 复习课第 2 次，14 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲提纲

- dual cone（对偶锥）
- convex function（凸函数）
- conjugate function（共轭函数）

## Slide 2 · 对偶锥

对锥 $K$，其 dual cone 为

```math
K^{*} = \{ y \mid y^{T}x \ge 0 \ \text{for all} \ x \in K \}
```

$y \in K^{*}$ 当且仅当半空间 $\{z \mid y^{T}z \ge 0\}$ 包含 $K$。

[Figure 1：二维示意图，锥 $K$ 与其对偶锥 $K^{*}$ 分居一条直线两侧，标注两处 $90^\circ$ 夹角——$K$ 的边界与 $K^{*}$ 的边界互相垂直。]

几何含义一句话：$K^{*}$ 是所有「与 $K$ 中每个向量夹角不超过 $90^\circ$」的向量集合。这解释了图里的直角：$K$ 的两条边界法向正好划出 $K^{*}$ 的两条边界。

## Slide 3 · 例子 2.32：$\{Ax \mid x \succeq 0\}$ 的对偶锥

设 $A \in \mathbb{R}^{m\times n}$，求 $K = \{Ax \mid x \succeq 0\}$ 的 dual cone。

解答：

```math
\begin{aligned}
K^{*} &= \{ y \mid y^{T}x \ge 0 \ \text{for all} \ x \in K \} \\
&= \{ y \mid (A^{T}y)^{T}x \ge 0 \ \text{for all} \ x \succeq 0 \}
\end{aligned}
```

它等价于

```math
K^{*} = \{ y \mid A^{T}y \succeq 0 \}
```

- 充分性：$A^{T}y \succeq 0$ 意味着对一切 $x \succeq 0$ 有 $(A^{T}y)^{T}x \ge 0$。
- 必要性：假设某个 $i$ 有 $(A^{T}y)_i \lt 0$，则取 $x = e_i$ 得 $(A^{T}y)^{T}e_i \lt 0$，矛盾。

必要性的论证值得记住：**测试向量取坐标基 $e_i$**。因为 $x \succeq 0$ 允许任意单坐标方向，若某个分量系数为负，选 $e_i$ 就能让内积为负——所以非负性必须逐个坐标成立。这种「用 $e_i$ 探针把一个整体条件劈成 $n$ 个标量条件」的手法在锥理论里反复出现。

## Slide 4 · 凸函数的工具清单

判定 convexity 的工具：

- 凸性的定义
- first-order condition（一阶条件）
- second-order condition（二阶条件）
- restriction to a line（限制到直线上）
- 简单例子（negative log、norm、quadratic-over-linear、log-sum-exp……）

保凸运算：

- 非负加权和
- 与 affine 函数复合
- pointwise maximum 与 supremum
- （在凸集上）取极小
- composition（复合）
- perspective（透视）

## Slide 5 · 例：sigmoid / logistic 函数

```math
f(x) = \frac{1}{1 + e^{-x}}
```

问题：

- 它是 convex 还是 concave？
- 它是 quasiconvex 还是 quasiconcave？
- 它是 log-convex 还是 log-concave？

## Slide 6 · 凸性判定

[Figure 2：$f(x) = 1/(1+e^{-x})$ 的 S 形曲线，$x$ 从 $-10$ 到 $10$，纵轴 $-0.2$ 到 $1$；在 $x \lt 0$ 一侧上凸、$x \gt 0$ 一侧下凸，拐点在 0。]

解答：

- 从图形看，它既不是 convex 也不是 concave。
- 也可以直接算二阶导数：

```math
f''(x) = -\frac{e^{-x}(1 - e^{-x})}{(1 + e^{-x})^3}
\begin{cases} \gt 0 & \text{if} \ x \lt 0 \\ \le 0 & \text{if} \ x \ge 0 \end{cases}
```

二阶导数**变号**就说明两种性质都不成立：凸要求 $f'' \ge 0$ 处处成立，凹要求 $f'' \le 0$ 处处成立，而这里在 0 两侧各成立一半。这也解释了 S 形的来源——它是「左半凸 + 右半凹」。

## Slide 7 · 拟凸与拟凹

解答：

- sublevel set $C_\alpha$ 是凸的，故 quasiconvex：
  - $\alpha \le 0$ 时 $C_\alpha = \emptyset$
  - $\alpha \ge 1$ 时 $C_\alpha = \mathbb{R}$
  - $0 \lt \alpha \lt 1$ 时 $C_\alpha = (-\infty, f^{-1}(\alpha)]$
- 同理 superlevel set 也是凸的，故 quasiconcave。
- 对 $x \in \mathbb{R}$ 上的函数，$f$ 单调 $\iff$ 既 quasiconvex 又 quasiconcave。

最后一条是很有用的判据：单调函数的所有 sublevel set 与 superlevel set 都是射线（凸），所以单调 $\Rightarrow$ 双拟。反过来，双拟在一维情形下迫使函数单调——所以 sigmoid 满足「既拟凸又拟凹」却**不** convex 也不 concave，这正好说明拟凸是严格更弱的条件。

## Slide 8 · 对数凸性

[Figure 3：$\log f(x)$ 的曲线，$x$ 从 $-10$ 到 $10$，纵轴约 $-12$ 到 $2$；曲线是一条凹的、单调递增且两端斜率趋零的曲线。]

解答：

- 不是 log-convex。
- 是 log-concave：$\log f(x)$ 等于 log-sum-exp 取负，在 $z_1 = 1$、$z_2 = -x$ 处取值。

推导：$\log\frac{1}{1+e^{-x}} = 0 - \log(e^{1\cdot 0} + e^{-x}) = -\operatorname{lse}(0, -x)$，而 log-sum-exp 是凸函数，取负即凹。**sigmoid 是 log-concave 的这个事实**在统计里非常重要（logistic 分布的密度是 log-concave 的，于是它的似然是 log-concave，MLE 唯一）。

## Slide 9 · 复合判定：一个三项例子

判断下式在 $x, y, z \in \mathbb{R}$ 上是否为凸函数：

```math
f(x, y, z) = \frac{(x-z)^2}{y+1} + \max\left( 1 + \lvert x\rvert - y,\ \frac{1}{\sqrt{z}},\ 0 \right)
```

（定义域为 $y + 1 \gt 0$、$z \gt 0$。）

解答（按步骤拆开）：

- $\lvert x\rvert$ 关于 $x$ 凸，$1 - y$ 是 affine，所以 $1 + \lvert x\rvert - y$ 凸。
- $\frac{1}{\sqrt{z}}$ 是负幂函数，关于 $z$ 凸。
- max 项凸，因为它的每个参数都凸（pointwise maximum 保凸）。
- $\frac{(x-z)^2}{y+1}$ 是 quadratic-over-linear $s^2/t$ 与 affine 映射 $(x,y,z) \mapsto (x-z, y+1)$ 的复合，故凸。
- 左右两项之和是凸的。

这个例子说明「按语法树自底向上判定」的实操流程：先给每个原子定曲率，再用保凸运算一层层往上爬。max 与 quadratic-over-linear 是这套语法里的两个高频原子。

## Slide 10 · 复合规则与证明

$g : \mathbb{R}^n \to \mathbb{R}^k$ 与 $h : \mathbb{R}^k \to \mathbb{R}$ 的复合：

```math
f(x) = h(g(x)) = h(g_1(x), g_2(x), \dots, g_k(x))
```

例如：$g_i$ 凹、$h$ 凸、且 $h$ 对每个参数 nonincreasing，则 $f$ 凸。

证明（取 $n = 1$，$g$、$h$ 可微）：

```math
f''(x) = g'(x)^{T}\,\nabla^2 h(g(x))\, g'(x) + \nabla h(g(x))^{T} g''(x)
```

其中 $\nabla^2 h(g(x)) \succeq 0$、$\nabla h(g(x)) \preceq 0$、$g''(x) \preceq 0$，三项合起来 $\ge 0$。

这条二阶证明把复合规则拆成两项：第一项 = 「$h$ 凸」乘「$g'$ 的二次型」，非负（因为 $\nabla^2h \succeq 0$）；第二项 = 「$h$ 单调递减」乘「$g$ 凹」，两个负号相乘得非负。**两条看似独立的假设，正好各自管住一项。**

## Slide 11 · 例子 3.22(b)：几何均值型函数

证明下式凸：

```math
f(x, u, v) = -\sqrt{uv - x^{T}x}
```

定义域 $\operatorname{dom} f = \{(x,u,v) \mid uv \gt x^{T}x,\ u, v \gt 0\}$。可用的两个事实：$x^{T}x/u$ 关于 $(x,u)$ 在 $u \gt 0$ 上凸；$-\sqrt{x_1 x_2}$ 在 $\mathbb{R}^2_{++}$ 上凸。

解答：

- 改写 $f(x,u,v) = -\sqrt{u\left(v - x^{T}x/u\right)}$。
- $g_1(u,v,x) = u$ 与 $g_2(u,v,x) = v - x^{T}x/u$ 都是 concave（后者是 concave 减去 convex）。
- 函数

```math
h(z_1, z_2) = \begin{cases} -\sqrt{z_1 z_2} & \text{if} \ z \succeq 0 \\ 0 & \text{otherwise} \end{cases}
```

凸，且对每个参数 decreasing。

- 于是 $f(u,v,x) = h(g(u,v,x))$ 凸。

这页的技巧值得学：**把「$-\sqrt{\text{凹}}$」改写成「凹的 $h$ 复合凹的 $g$」**。原始的 $-\sqrt{uv - x^Tx}$ 直接看是「凹函数的平方根取负」，规则不匹配；抽出因子 $u$ 之后，内层变成 $v - x^Tx/u$（凹，因为 $x^Tx/u$ 凸），外层 $-\sqrt{z_1z_2}$ 在自己定义域上凸且递减，正好命中复合规则。

## Slide 12 · 共轭函数

函数 $f$ 的 conjugate 为

```math
f^{*}(y) = \sup_{x \in \operatorname{dom} f} \left( y^{T}x - f(x) \right)
```

一句话直觉：$f^{*}(y)$ 量的是「用斜率 $y$ 的线性函数去贴 $f$，最多能高出多少」。它是 slope 与 intercept 的对偶表示，永远凸（无论 $f$ 是否凸，因为它是一族 affine 函数的上确界）。

## Slide 13 · 例子 3.36(a)：max 函数的共轭

求 $f(x) = \max_{i=1,\dots,n} x_i$ 在 $\mathbb{R}^n$ 上的共轭。先看 $n = 2$。

- 第一步：确定 conjugate 的定义域，即 $y^{T}x - f(x)$ 有上界的那些 $y$。
- 试某个 $y_k \lt 0$ 的情形：
  - 例如取 $y = (-1, 0)$
  - 令 $x = -te_1$，则 $y^{T}x - \max x_i = t - 0 \to \infty$（$t \to \infty$）
  - 所以必须有 $y \succeq 0$
- （下一页继续……）

## Slide 14 · 继续：$y \succeq 0$ 的情形

- 看 $y \succeq 0$：
  - 试 $y = (0.7, 0.7)$
  - 令 $x = t\mathbf{1}$，则 $y^{T}x - \max x_i = t(\mathbf{1}^{T}y) - t = 1.4t - t \to \infty$（$t \to \infty$）
  - 所以 $y = (0.7,0.7) \notin \operatorname{dom} f^{*}$
  - 对 $x = t\mathbf{1}$（$y \succeq 0$），要使 $y^{T}x - \max x_i$ 有上界，必须有 $\mathbf{1}^{T}y = 1$
- 对 $y \in \{y \succeq 0 \mid \mathbf{1}^{T}y = 1\}$，求 $\sup_{x \in \operatorname{dom} f}\left( y^{T}x - \max_{i=1,\dots,n} x_i \right)$：
  - 可以证明 $y^{T}x \le \max x_i$（为什么？），且 $x = 0$ 时取等号
  - 所以对 $y \succeq 0$ 且 $\mathbf{1}^{T}y = 1$，上确界总是有限
  - 因此

```math
f^{*}(y) = \begin{cases} 0 & \text{if} \ y \succeq 0 \ \text{and} \ \mathbf{1}^{T}y = 1 \\ \infty & \text{otherwise} \end{cases}
```

整个推导是同一种手法的两次使用：**沿一个让目标线性增长的射线取极限**。第一次沿 $-e_1$ 排除负分量，第二次沿 $\mathbf{1}$ 排除「和不为 1」——因为沿 $\mathbf{1}$ 方向，$y^{T}x$ 以 $\mathbf{1}^{T}y$ 的速率增长，而 $\max x_i$ 以速率 1 增长，只有两者相等时差值才不爆掉。最后 $\sup = 0$ 的结论也顺带给出了一个重要事实：$y \succeq 0$、$\mathbf{1}^{T}y = 1$ 的 $y$ 满足 $y^{T}x \le \max_i x_i$，即概率向量的加权平均不超过最大值。
