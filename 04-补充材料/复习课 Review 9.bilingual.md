# EE364a Final Review Session（期末复习课）

> 源文件：`04-补充材料/复习课 Review 9.pdf`，EE364a 期末复习课，17 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲提纲

- optimizing processor speed（处理器速度优化）
- $\ell_{1.5}$ optimization（$\ell_{1.5}$ 优化）
- brief course overview（课程简要回顾）

## Slide 2 · 处理器速度优化：设置

- 有 $n$ 个任务由 $n$ 个处理器计算。
- 处理器功率为 $f(s_i)$，其中 $s_{\min} \le s_i \le s_{\max}$ 是速度。
- 任务 $i$ 的完成时间是 $\tau_i = \alpha_i/s_i$。
- 总处理器能量

```math
E = \sum_i (\alpha_i/s_i)f(s_i)
```

- precedence constraint（先后约束）集合 $P \subseteq \{1,\dots,n\}\times\{1,\dots,n\}$，由 DAG（有向无环图）描述。

[Figure 1：6 个节点的 DAG：$1 \to 2$、$1 \to 3$、$2 \to 4$、$3 \to 4$、$4 \to 5$、$4 \to 6$ 一类的依赖结构，箭头表示「必须先完成」。]

能量公式的物理含义：$\alpha_i/s_i$ 是任务 $i$ 占用的时间，$f(s_i)$ 是那一刻的功率，二者相乘即能耗。所以 $E$ 是「功率 × 时间」沿时间的积分（这里假定每段只跑一个任务）。

## Slide 3 · 要解决的问题

1. 把「在 $E \le E_{\max}$ 约束下最小化完成时间 $T$」表述成一个凸优化问题。
2. 对 $f(s) = 1 + s + s^2 + s^3$ 生成 $E$ 与 $T$ 的最优权衡曲线。

难点：

- 怎么处理 $E \le E_{\max}$？
- 怎么处理 precedence constraint？

两点正是本讲的技巧所在：能量约束看起来非凸（$f(s_i)/s_i$ 的比值），先后约束看起来是组合的。

## Slide 4 · 能量约束的处理

- 能量函数

```math
E = \sum_i (\alpha_i/s_i)f(s_i)
```

一般**不是** $s$ 的凸函数。

- 用 $\tau_i = \alpha_i/s_i$ 改写 $E$：

```math
E = \sum_{i=1}^{n}\tau_i f(\alpha_i/\tau_i)
```

- 它是凸的（perspective，透视）。
- 速度约束变成时间约束：

```math
\alpha_i/s_{\max} \le \tau_i \le \alpha_i/s_{\min}, \quad i = 1,\dots,n
```

这一步是全讲的核心技巧：$\tau f(\alpha/\tau) = \alpha\cdot\frac{f(\alpha/\tau)}{\alpha/\tau}$ 正是函数 $g(s) = f(s)/s$ 在点 $s = \alpha/\tau$ 处的 **perspective**（缩放后取值）。而 perspective 保凸：$f$ 凸 $\Rightarrow$ $\tau f(\alpha/\tau)$ 关于 $(\tau,\alpha)$ 凸。**换变量把「除法的非凸」变成「透视的凸」。**

## Slide 5 · 完成时间

- 引入变量 $t$。
- $t_i$ 是任务 $i$ 完成时间的上界。
- 由构造有 $T \le \max_i t_i$。
- 先后约束可以写成

```math
t_j \ge t_i + \tau_j, \quad (i,j) \in P
```

以及

```math
t_i \ge \tau_i, \quad i = 1,\dots,n
```

第二条是「任务本身至少要跑 $\tau_i$」（若用 $t_i$ 表示「完成时刻」则从 0 开始计时）。第一条是 DAG 上的关键路径递推：$j$ 开始前 $i$ 必须完成，故 $t_j \ge t_i + \tau_j$。这正是 CPM（critical path method）的线性形式。

## Slide 6 · 凸形式

```math
\begin{aligned}
\text{minimize} \quad & \max_i t_i \\
\text{subject to} \quad & \sum_{i=1}^{n}\tau_i f(\alpha_i/\tau_i) \le E_{\max} \\
& \alpha_i/s_{\max} \le \tau_i \le \alpha_i/s_{\min}, \quad i = 1,\dots,n \\
& t_i \ge \tau_i, \quad i = 1,\dots,n \\
& t_j \ge t_i + \tau_j, \quad (i,j) \in P
\end{aligned}
```

- 变量是 $t$ 与 $\tau$。
- 能量约束是凸的。
- 先后约束是 affine 的。
- 所以问题凸。

注意目标 $\max_i t_i$ 也是凸的（pointwise maximum），所以整个问题可以直接写成 LP + 一个凸的能量约束——实际上若把 $\max$ 也 epigraph 化，它就是一个「LP + 一条非线性凸约束」的形式，用内点法解很自然。

## Slide 7 · 最优权衡曲线

[Figure 2：横轴 Time（0–20），纵轴 Energy（0–4000）的曲线，从左上到右下单调下降：时间越短能耗越高，曲线呈凸形（斜率随 Time 增大而变缓）。]

这条曲线就是「时间—能量」的 Pareto 前沿。它的凸性来自问题本身的凸性：对 $E_{\max}$ 做参数扫描（把约束右端当参数），最优值 $T^\star(E_{\max})$ 是凸函数——所以「多给一点能量能换多少时间」的边际收益递减。

## Slide 8 · $\ell_{1.5}$ 优化问题

```math
\text{minimize} \quad \lVert Ax - b \rVert_{1.5} = \left( \sum_{i=1}^{m}\lvert a_i^{T}x - b_i \rvert^{3/2} \right)^{2/3}
```

问题：

1. 给出这个问题的简单最优性条件。
2. 把它表述成 SDP。

这里的 $\ell_{1.5}$ 介于 $\ell_1$（完全可解、产生稀疏）与 $\ell_2$（完全可解、平滑）之间，是一个「既非 LP 也非 QP」的范数——正是练习如何用 SDP 处理高阶幂的例子。

## Slide 9 · 最优性条件

等价问题

```math
\text{minimize} \quad f(x) = \sum_{i=1}^{m}\lvert a_i^{T}x - b_i \rvert^{3/2}
```

- 目标可微。
- 用一阶最优性条件：

```math
\nabla f(x) = \sum_{i=1}^{m}(3/2)\operatorname{sgn}(a_i^{T}x - b_i)\lvert a_i^{T}x - b_i \rvert^{1/2}a_i = 0
```

为什么要换成 $\sum(\cdot)^{3/2}$ 而不是原来的 $\lVert\cdot\rVert_{1.5}$：原式外面有 $2/3$ 次幂，$2/3 \lt 1$ 是**凹**的单调变换，它不改变最优点（单调变换保 argmin），但会把目标变成 concave 复合的形态；而平方去掉外层幂后，$\sum\lvert\cdot\rvert^{3/2}$ 才是良态的可微凸目标。

## Slide 10 · SDP 形式的第一步

等价问题

```math
\begin{aligned}
\text{minimize} \quad & \mathbf{1}^{T}t \\
\text{subject to} \quad & s^{3/2} \preceq t, \\
& -s_i \le a_i^{T}x - b_i \le s_i, \quad i = 1,\dots,m
\end{aligned}
```

- 变量是 $x \in \mathbb{R}^n$ 与 $s, t \in \mathbb{R}^m$。
- 问题是凸的，但**不是** SDP。
- 需要把 $s^{3/2} \preceq t$ 变成 LMI。

注意 $s^{3/2} = (s^{1/2})^3 = s\cdot s^{1/2}$，所以 $s^{3/2} \le t$ 等价于 $s \le t/s^{1/2}$，即 $s \cdot s \le t\cdot s^{1/2}$——这正是下一页 2×2 分块 PSD 条件能表达的形状。

## Slide 11 · LMI 变换

利用

```math
\begin{bmatrix} u & v \\ v & w \end{bmatrix} \succeq 0 \iff u \ge 0,\ uw \ge v^2
```

可知约束 $s_i^{3/2} \le t_i$ 等价于

```math
\begin{bmatrix} \sqrt{s_i} & s_i \\ s_i & t \end{bmatrix} \succeq 0
```

它又进一步等价于 LMI（引入 $y_i = \sqrt{s_i}$）

```math
\begin{bmatrix} y_i & s_i \\ s_i & t_i \end{bmatrix} \succeq 0, \qquad \begin{bmatrix} s_i & y_i \\ y_i & 1 \end{bmatrix} \succeq 0
```

变换链条要看清：$s^{3/2}\le t$ 本身是「$s\cdot s \le t\cdot s^{1/2}$」，即「$v = s$、$u = s^{1/2}$、$w = t$」时的 Schur 条件；但 $s^{1/2}$ 出现在 PSD 条件里是非线性的，于是再引入 $y$ 把 $y = \sqrt s$ 表达成第二个 PSD 条件（$s \le y$ 且 $y^2 \le s$，即 $y^2 = s$）。**两次 Schur 补，一次处理乘积，一次处理平方根。**

## Slide 12 · 完整的 SDP

把各步合起来：

```math
\begin{aligned}
\text{minimize} \quad & \mathbf{1}^{T}t \\
\text{subject to} \quad & -s_i \le a_i^{T}x - b_i \le s_i, \quad i = 1,\dots,m \\
& \begin{bmatrix} y_i & s_i \\ s_i & t_i \end{bmatrix} \succeq 0, \quad \begin{bmatrix} s_i & y_i \\ y_i & 1 \end{bmatrix} \succeq 0, \quad i = 1,\dots,m
\end{aligned}
```

- 这是一个 SDP，变量为 $x$、$s$、$t$、$y$。
- 同样的技巧可用于其它涉及多项式的（polynomial）问题。
- 参见 sum of squares（SOS）方法的相关文献。

这里值得记住方法论：**任何「$s^{\alpha} \le t$（$\alpha$ 是有理数）」的约束，都能通过引入中间变量 + 反复使用 Schur 补变成 LMI**。这正是 SOS（平方和）规划的构造原理——把多项式的非负性表达成若干 PSD 约束。

## Slide 13-16 · 课程回顾

学了什么？

- theory（理论）
- applications（应用）
- algorithms（算法）

理论：

- convex set 与 convex function
- 保凸运算
- 凸优化问题
- duality（对偶）

应用：

- approximation 与 fitting
  - least-norm 问题
  - robust approximation
  - function fitting
- statistical estimation
  - 参数估计
  - 最优检测器设计
  - experiment design
- 几何问题
  - classification
  - placement 问题
  - floor planning
- 还有很多……

算法：

- 利用结构
- unconstrained minimization（无约束极小化）
  - gradient descent
  - steepest descent
  - Newton's method
- 等式约束下的 Newton 法
- interior-point methods（内点法）

这张清单可以当作整门课的「地图」：**理论（集合/函数/对偶）→ 建模（把工程问题写成凸的）→ 算法（怎么算出数值）**。三层的顺序也就是学习顺序——先能判断「这问题凸不凸」，再能把它写出来，最后才是选求解器。

## Slide 17 · 结语

祝考试顺利！
