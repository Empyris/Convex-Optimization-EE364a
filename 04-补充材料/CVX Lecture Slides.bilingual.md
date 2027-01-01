# Disciplined Convex Programming and CVX（受约束凸规划与 CVX）

> 源文件：`04-补充材料/CVX Lecture Slides.pdf`，Stephen Boyd，Stanford 电气工程系，配套教材 *Convex Optimization*（Boyd & Vandenberghe），共 29 页。行内双语；数学行内 `$...$`、块级 ```math`；代码逐字保留。

## 目录（Outline）

- cone program solver（锥规划求解器）
- modeling system（建模系统）
- disciplined convex programming（DCP，受约束凸规划）
- CVX（以及 CVXPY、Convex.jl）

## Slide 2-3 · cone program solver 现状

- LP solver：数量很多，开源与商业都有。
- cone solver：每个只处理 LP、SOCP、SDP、EXP 这几类 cone 的**某个子集**的组合。
  - 开源：SDPT3、SeDuMi、CVXOPT、CSDP、ECOS、SCS……
  - 商业：Mosek、Gurobi、Cplex……
- 这门课后面你会自己写一个 basic cone solver。

为什么是「子集」：cone solver 的能力由它实现的 cone 原语（primal/dual scaling、Nesterov-Todd 方向、对 cone 的 membership oracle）决定。一个只会 SOC 的 solver 面对 SDP 约束无从下手，这不是性能问题而是能力问题——所以上层必须先知道「我的问题属于哪类 cone」，而这正是 modeling system 要自动化掉的第一件事。

## Slide 4 · 把问题变换成 cone form

把问题改写成等价 cone program 的一堆技巧：

- 引入 slack variable（松弛变量）
- 引入上界表达式的新变量（即 epigraph 化：$t \ge f(x)$ 把 $f$ 挪到约束里）

这些技巧极大扩展了 cone solver 的适用范围，但**手写这段变换代码很痛苦**。modeling system 就是把这步自动化。

一句话看清成本结构：solver 只认标准 cone form，人工做变换时每个原子函数（`norm`、`quad_over_lin`、`lambda_max`…）都要一段手写推导 + 正确性自查，代码量与出错率随问题规模线性甚至超线性增长；而变换本身是纯机械的，所以值得交给程序——这就是整个 CVX 生态存在的理由。

## Slide 5 · 一个典型 modeling system 做什么

- 自动完成到 cone form 的变换；支持：
  - 声明 optimization variable（优化变量）
  - 描述 objective function
  - 描述 constraint
  - 选择并配置 solver
- 给定问题实例后调用 solver
- 解释并返回 solver 的 status（optimal、infeasible……）
- 求解成功时把解变回原来的形式

## Slide 6 · 现有 modeling system

- AMPL & GAMS（proprietary）：1980 年代开发，在传统 OR（operations research）里仍广泛使用；**不支持 convex optimization**。
- YALMIP（"Yet Another LMI Parser"，MATLAB）：第一个面向对象的凸优化 modeling system。
- CVX（MATLAB）
- CVXPY（python，GPL）
- Convex.jl（Julia，GPL，正在并入 JUMP）
- CVX、CVXPY、Convex.jl 合称 CVX\*。

## Slide 7 · DCP 的核心思想

用下面两类东西构造 objective 与 constraint 的表达式：

- 一组 basic atom（affine / convex / concave 函数）
- 一组**受限的**运算规则（这些规则保持凸性）

modeling system 全程跟踪每个子表达式的属性：affine、convex、concave。

这些规则保证：

- 被判为 convex 的表达式**确实是** convex（soundness，可靠性）
- 但**有些** convex 表达式不会被判为 convex（completeness 不完备）

用 DCP 描述的问题 by construction 就是 convex 的。所有凸优化 modeling system 都用 DCP。

这里是全篇最该记住的一句：DCP 是一套**语法级的充分条件**。它用「原子 + 保凸组合规则」做归纳判定，所以判定的一定真（不会把非凸误判成凸），但会漏（`sqrt(sum(square(x)))` 明明凸却过不了）。它的价值是把「这问题凸不凸」从不可判定的数学问题降级成可机械检查的语法问题——用不完备换可自动化。

## Slide 8 · CVX 本身

- 使用 DCP
- 在 MATLAB 中运行，代码写在 `cvx_begin` 与 `cvx_end` 之间
- 依赖 SDPT3 或 SeDuMi（LP / SOCP / SDP）
- 更多信息见 user guide 与在线帮助
- CVX 示例库有 100 多个例子

## Slide 9 · 例：带约束的 norm 最小化

```matlab
A = randn(5, 3);
b = randn(5, 1);
cvx_begin
    variable x(3);
    minimize(norm(A*x - b, 1))
    subject to
        -0.5 <= x;
        x <= 0.3;
cvx_end
```

- 在 `cvx_begin` 与 `cvx_end` 之间，`x` 是一个 CVX variable（不是数值向量）。
- `subject to` 这句本身什么都不做，加它只是为了可读性。
- 不等式按 elementwise（逐元素）解释。

## Slide 10 · `cvx_end` 之后 CVX 做了什么

- 把问题变换成一个 LP
- 调用 solver SDPT3
- 用数值最优解**覆盖**原来的对象 `x`
- 把问题最优值赋给 `cvx_optval`
- 把问题 status（这里是 `Solved`）赋给 `cvx_status`

若问题 infeasible，则 `cvx_status` 为 `Infeasible`，而 `x` 会是 `NaN`。

## Slide 11 · 变量与 affine 表达式

声明变量：`variable name[(dims)] [attributes]`

```matlab
variable x(3);
variable C(4,3);
variable S(3,3) symmetric;
variable D(3,3) diagonal;
variables y z;
```

构造 affine 表达式：

```matlab
A = randn(4, 3);
variables x(3) y(4);
3*x + 4
A*x - y
x(2:3)
sum(x)
```

attribute（`symmetric`、`diagonal` 等）不是注释，它会真的减少自由度：CVX 只对被约束后的独立元做 canonicalization，所以 `variable S(3,3) symmetric` 比声明普通 `3×3` 再手写 `S == S'` 更省、更稳。

## Slide 12 · 常用函数表

| function | meaning | attributes |
|---|---|---|
| `norm(x, p)` | $\lVert x \rVert_p$ | cvx |
| `square(x)` | $x^2$ | cvx |
| `square_pos(x)` | $(x_+)^2$ | cvx, nondecr |
| `pos(x)` | $x_+$ | cvx, nondecr |
| `sum_largest(x,k)` | $x_{[1]} + \cdots + x_{[k]}$ | cvx, nondecr |
| `sqrt(x)` | $\sqrt{x}$（$x \ge 0$） | ccv, nondecr |
| `inv_pos(x)` | $1/x$（$x > 0$） | cvx, nonincr |
| `max(x)` | $\max\{x_1,\dots,x_n\}$ | cvx, nondecr |
| `quad_over_lin(x,y)` | $x^2/y$（$y > 0$） | cvx, nonincr in $y$ |
| `lambda_max(X)` | $\lambda_{\max}(X)$（$X = X^{T}$） | cvx |
| `huber(x)` | $x^2$ 当 $\lvert x\rvert \le 1$；$2\lvert x\rvert - 1$ 当 $\lvert x\rvert > 1$ | cvx |

表里 `nondecr` / `nonincr` 这两列不是性能说明，而是**组合规则的接口**：要判断 $h(g(x))$ 的曲率，DCP 必须知道 $h$ 在自己每个参数上的单调性（monotonicity），否则无法决定「内层凸 + 外层递增」这条规则能不能用。

## Slide 13 · 组合规则（composition rules）

可以用合法的组合规则拼接 atom，例如：

- convex 函数作用于 affine 函数 → convex
- convex 函数取负 → concave
- convex 且 nondecreasing 的函数作用于 convex 函数 → convex
- concave 且 nondecreasing 的函数作用于 concave 函数 → concave

## Slide 14 · 多参数版本的组合规则

对 convex 的 $h$，$h(g_1,\dots,g_k)$ 被判为 convex，当且仅当对每个 $i$ 满足下列之一：

- $g_i$ 是 affine；或
- $g_i$ 是 convex 且 $h$ 在其第 $i$ 个参数上 nondecreasing；或
- $g_i$ 是 concave 且 $h$ 在其第 $i$ 个参数上 nonincreasing

对 concave 的 $h$，$h(g_1,\dots,g_k)$ 被判为 concave，当且仅当对每个 $i$：

- $g_i$ 是 affine；或
- $g_i$ 是 convex 且 $h$ 在其第 $i$ 个参数上 nonincreasing；或
- $g_i$ 是 concave 且 $h$ 在其第 $i$ 个参数上 nondecreasing

注意「逐参数独立成立」这一点：规则是**逐位置**检查的，混着来的参数（一个凸、一个凹）不会彼此干扰判定，只要每个位置各自命中一条即可。

## Slide 15 · 能通过（被识别）的例子

设 $u, v, x, y$ 为 scalar variable，$X$ 为 symmetric $3\times 3$ variable。

convex：

```matlab
norm(A*x - y) + 0.1*norm(x, 1)
quad_over_lin(u - v, 1 - square(v))
lambda_max(2*X - 4*eye(3))
norm(2*X - 3, 'fro')
```

concave：

```matlab
min(1 + 2*u, 1 - max(2, v))
sqrt(v) - 4.55*inv_pos(u - v)
```

第二个 convex 例值得停一下：`quad_over_lin(u-v, 1-square(v))` 之所以合法，是因为 `quad_over_lin` 对第二个参数 nonincreasing，而 `1 - square(v)` 是 concave 的，于是「凹的内层 + 外层递减」正好落在规则里——换成 `square(v)` 就立刻被拒。

## Slide 16 · 被拒绝的例子

设 $u, v, x, y$ 为 scalar variable。

既非 convex 也非 concave：

- `square(x) - square(y)`
- `norm(A*x - y) - 0.1*norm(x, 1)`

因 DCP ruleset 能力有限而被拒（其实凸）：

- `sqrt(sum(square(x)))`：本身是 convex；可以改写为 `norm(x)`。
- `square(1 + x^2)`：本身是 convex；可以写 `square_pos(1 + x^2)`，或展开成 `1 + 2*pow_pos(x, 2) + pow_pos(x, 4)`。

这页是 DCP 不完备性的实证：被拒 ≠ 非凸。`square(1+x^2)` 的困境在于外层 `square` 是 convex 但只在**正半轴**上 nondecreasing，DCP 无法验证 `1 + x^2` 恒正，所以拒绝；`square_pos` 等价于 $(\cdot)_+^2$，它在全轴上 nondecreasing，规则就能过。这解释了为什么 CVX 里有一堆 `_pos` 后缀的函数：**它们是为了让 DCP 能看见你已经知道的非负性**。

## Slide 17 · set（集合）

- 有些约束用 convex set 表达更自然。
- CVX 里 set 的用法：创建一个**无名变量**，并把它约束在该 set 里。
- 例子：`semidefinite(n)`、`nonnegative(n)`、`simplex(n)`、`lorentz(n)`。
- 例如 `semidefinite(n)` 返回一个无名 symmetric matrix variable，并被约束为 positive semidefinite。

## Slide 18 · 使用 semidefinite cone

变量：`X`（symmetric matrix）、`z`（vector）、`t`（scalar）；常量：`A`、`B`（matrices）。

- `X == semidefinite(n)` 表示 $X \in S^n_+$（即 $X \succeq 0$）。
- `A*X*A' - X == B*semidefinite(n)*B'` 表示存在 $Z \succeq 0$ 使 $AXA^{T} - X = BZB^{T}$。
- `[X z; z' t] == semidefinite(n+1)` 表示

```math
\begin{bmatrix} X & z \\ z^{T} & t \end{bmatrix} \succeq 0
```

第三条是 Schur complement（舒尔补）的标准用法：这个分块 PSD 条件等价于 $X \succeq 0$ 且 $t \ge z^{T}X^{\dagger}z$。它就是「把二次型约束 $z^{T}X^{-1}z \le t$ 变成线性矩阵不等式」的桥，SDP 里几乎所有非线性都从这里来。

## Slide 19 · objective 与 constraint 的合法形式

objective 可以是：

- `minimize(convex expression)`
- `maximize(concave expression)`
- 省略（feasibility problem，可行性问题）

constraint 可以是：

- convex expression `<=` concave expression
- concave expression `>=` convex expression
- affine expression `==` affine expression
- 省略（unconstrained problem）

## Slide 20 · 一个更复杂的例子

```matlab
A = randn(5);
A = A'*A;
cvx_begin
    variable X(5, 5) symmetric;
    variable y;
    minimize(norm(X) - 10*sqrt(y))
    subject to
        X - A == semidefinite(5);
        X(2,5) == 2*y;
        X(3,1) >= 0.8;
        y <= 4;
cvx_end
```

逐条读：目标里 `norm(X)` 是 convex，`-10*sqrt(y)` 也是 convex（`sqrt` 是 concave，取负号后成为 convex），两项之和 convex 才合法；`X - A == semidefinite(5)` 把 PSD 约束写成等式，这是 CVX 的固定句式：**右边是 set，左边是要落进 set 的表达式**。

## Slide 21 · 自定义函数

可以用已有 atom 组合出新函数。例子：convex 的 deadzone 函数

```math
f(x) = \max\{|x| - 1,\ 0\} = \begin{cases} 0, & |x| \le 1 \\ x - 1, & x > 1 \\ 1 - x, & x < -1 \end{cases}
```

写一个文件 `deadzone.m`：

```matlab
function y = deadzone(x)
y = max(abs(x) - 1, 0)
```

`deadzone` 在 CVX 内外都能用：在 CVX 内它会被解析成 atom 的组合（因此带 DCP 属性），在 CVX 外它就是普通数值函数。

## Slide 22 · 用「不完全指定」的问题定义函数

设 $f_0,\dots,f_m$ 关于 $(x, z)$ 都是 convex。令 $\varphi(x)$ 为下面这个以 $z$ 为变量、$x$ 为 parameter 的凸问题的最优值：

```math
\begin{aligned}
\text{minimize} \quad & f_0(x, z) \\
\text{subject to} \quad & f_i(x, z) \le 0, \quad i = 1,\dots,m \\
& A_1 x + A_2 z = b
\end{aligned}
```

则 $\varphi$ 是 convex 函数。上面的问题有时称为 incompletely specified（不完全指定），因为 $x$ 还没给定。

对应的：一个不完全指定的 concave maximization 问题定义出一个 concave 函数。

这是 partial minimization（部分最小化）保凸性的直接应用：对 $(x,z)$ 联合凸的函数，在 $z$ 上取下确界（infimal projection）后关于 $x$ 仍然凸。这就是「优化问题本身可以作为建模语言里的函数」的理论依据。

## Slide 23 · 用不完全指定问题实现 CVX 函数

用 CVX 实现：

```matlab
function cvx_optval = phi(x)
cvx_begin
    variable z;
    minimize(f0(x, z))
    subject to
        f1(x, z) <= 0; ...
        A1*x + A2*z == b;
cvx_end
```

- 对数值 `x`，函数 `phi` 正常工作（真的去解这个问题）。
- 函数 `phi` 也能用在 CVX 声明内部，位置等同于一个 convex 函数。

## Slide 24 · 简单例子：两元素 max

建立文件 `max2.m`：

```matlab
function cvx_optval = max2(x, y)
cvx_begin
    variable t;
    minimize(t)
    subject to
        x <= t;
        y <= t;
cvx_end
```

- 这两个约束正好定义了 max 函数的 epigraph（上境图）。
- 可以加一段逻辑：当 `x`、`y` 是数值时直接返回 `max(x,y)`——否则为了算两个数的最大值居然要解一个 LP！

这页点破了 epigraph 视角的实用价值：`max` 本身不是 atom，但它能被 epigraph 化写成「有变量 + 线性约束 + 最小化」的形式；而「是不是凸函数」等价于「它的 epigraph 是不是凸集」，所以这段代码的正确性不是靠信任，而是靠几何。

## Slide 25 · 更复杂的例子：implicit inverse

- $f(x) = x + x^{1.5} + x^{2.5}$，$\operatorname{dom} f = \mathbb{R}_+$，是 convex、单调递增的函数。
- 其反函数 $g = f^{-1}$ 是 concave、单调递增，$\operatorname{dom} g = \mathbb{R}_+$。
- $g$ 没有闭式表达式（closed form）。
- $g(y)$ 是下面问题的最优值：

```math
\begin{aligned}
\text{maximize} \quad & t \\
\text{subject to} \quad & t_+ + t_+^{1.5} + t_+^{2.5} \le y
\end{aligned}
```

（当 $y < 0$ 时该问题 infeasible，故最优值为 $-\infty$。）

为什么这样能得到 concave 函数：这是 Slide 22 的凹版本——$g$ 被表示成「一个 concave maximization 问题的最优值」，因此 $g$ 自动 concave。而且由于 $f$ 严格增，最优解处约束取等号，最大化 $t$ 给出的就是 $f^{-1}(y)$。

## Slide 26 · 把它实现成 CVX 函数

```matlab
function cvx_optval = g(y)
cvx_begin
    variable t;
    maximize(t)
    subject to
        pos(t) + pow_pos(t, 1.5) + pow_pos(t, 2.5) <= y;
cvx_end
```

用法一：像普通函数那样 `g(14.3)`。用法二：在 CVX 内部当 concave 函数用：

```matlab
cvx_begin
    variables x y;
    minimize(quad_over_lin(x, y) + 4*x + 5*y)
    subject to
        g(x) + 2*g(y) >= 2;
cvx_end
```

## Slide 27-28 · 例：LP 最优值作为参数的函数

LP 的最优值

```math
f(c) = \inf\{\, c^{T}x \mid Ax \preceq b \,\}
```

是 $c$ 的 concave 函数。

由 duality（对偶），在 $Ax \preceq b$ 可行时：

```math
f(c) = \sup\{\, -\lambda^{T}b \mid A^{T}\lambda + c = 0,\ \lambda \succeq 0 \,\}
```

在 CVX 里定义 $f$：

```matlab
function cvx_optval = lp_opt_val(A,b,c)
cvx_begin
    variable lambda(length(b));
    maximize(-lambda'*b);
    subject to
        A'*lambda + c == 0; lambda >= 0;
cvx_end
```

注意：在 `lp_opt_val(A,b,c)` 里 `A`、`b` 必须是常量；`c` 可以是 affine 表达式。

这页的价值在于它示范了「换到对偶侧建模」这个通用手法：primal 的最优值关于 $c$ 是 concave 的，但 primal 形式里 $c$ 出现在目标中、判定不出凹性；写到 dual 里，$c$ 只出现在**线性等式约束** $A^{T}\lambda + c = 0$ 中，于是凹性由「最大化一个 affine 目标」直接读出。凸优化里很多「表达不出来」的函数，换个等价形式就表达得出来。

## Slide 29 · CVX 提示与警告

- 当心 `=`（赋值）与 `==`（等式约束）的区别。
- `X >= 0` 对矩阵 `X` 是 elementwise inequality（逐元素不等式）。
- `X >= semidefinite(n)` 的意思是：$X$ 逐元素大于某个 PSD 矩阵（这大概不是你想要的）。
- 写 `subject to` 不是必需的（但看起来更清楚）。
- 很多传统上用 convex quadratic form 表述的问题可以改写成 norm 形式（数值性质更好）：$x^{T}Px \le 1$ 可以换成 `norm(chol(P)*x) <= 1`。

最后一条值得记：$x^{T}Px \le 1$ 与 $\lVert P^{1/2}x \rVert_2 \le 1$ 数学等价，但后者在 solver 里是 SOC 约束，前者的判据依赖 $P$ 的数值条件数；写成 norm 形式把「$P$ 是否 PSD」这件事从数值判断（特征值符号）变成了结构判断（`chol` 是否成功），更稳。
