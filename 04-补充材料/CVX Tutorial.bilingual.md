# CVX tutorial session（CVX 使用教程 · EE364A）

> 源文件：`04-补充材料/CVX Tutorial.pdf`，13 页。行内双语：中文主体，English term 首次 `English（中文）`、后文只留英文；数学行内 `$...$`、块级 ```math 围栏；代码逐字保留、仅注释译中文。

## Slide 1 · 封面

EE364A 的 CVX tutorial session（CVX 教程课），Stanford University，2015 年 1 月 22 日。

## Slide 2 · What is CVX?

- CVX 是一个 modeling system（建模系统），专门描述 convex optimization problem（凸优化问题）。
- 官网：http://cvxr.com/cvx

一句话说清机制：CVX 本身**不解题**，它是一层「声明式前端」——你把问题按它允许的语法写出来，它负责 (1) 检查 DCP（disciplined convex programming，受约束的凸性构造规则）合规性，(2) 把声明翻译成 solver（求解器）能吃的标准形式，(3) 调 solver、把解填回你的变量。所以它的价值不在算法，而在把「这个问题是不是凸的」从人工判断变成语法层面的可检查性。

## Slide 3 · 在 Corn 集群上安装

终端里：

```bash
$ ssh -Y SUNETID@corn.stanford.edu
$ wget http://web.cvxr.com/cvx/cvx-a64.tar.gz
$ tar -xvf cvx-a64.tar.gz
$ module load matlab
$ matlab &
```

MATLAB 里：

```matlab
>> cd cvx
>> cvx_setup
```

`cvx_setup` 做的事：把 CVX 目录加进 MATLAB path，探测本机有哪些 solver（SeDuMi / SDPT3 / MOSEK / Gurobi 等），然后逐个做小型 smoke test（冒烟测试）——所以安装是否成功由它的自检输出判定，不是看目录在不在。

## Slide 4 · convex problem 的结构

数学写法：

```math
\begin{aligned}
\text{minimize} \quad & f_0(x) \\
\text{subject to} \quad & f_i(x) \le 0, \quad i = 1,\dots,m \\
& h_i(x) = 0, \quad i = 1,\dots,p
\end{aligned}
```

CVX 写法：

```matlab
cvx_begin
    variables x(n)
    minimize(f0(x))
    subject to
        f(x) <= 0
        A * x - b == 0
cvx_end
```

注意（NB）：$f_0, f_i$ 必须是 convex，$h_i$ 必须是 affine（仿射）。

这里有个容易被略过的要点：约束里的线性等式同样可以写成不等式，但 CVX 要求 `==`，因为等式约束在内部被消去（消元后传到 solver 的是一组 free variable），它与不等式的处理路径完全不同，混用会让 DCP 检查失效。

## Slide 5 · 返回值

退出 `cvx_end` 之后，CVX 会设置：

- `x` —— solution variable（解变量），即 $x^\star$
- `cvx_optval` —— optimal value（最优值）$p^\star$
- `cvx_status` —— solver status，取值如 `Solved`、`Unbounded`、`Infeasible`
- ……（还有 `cvx_slvitr` 迭代次数、`cvx_slvtol` 等诊断量）

工程上关键的一条：**永远先看 `cvx_status`，再看数值**。不是 `Solved` 时 `x` 里的数字是 solver 中途停下的位置，不是解。

## Slide 6 · 例：最基础的问题

优化问题：

```math
\begin{aligned}
\text{minimize} \quad & x + y \\
\text{subject to} \quad & x \ge 1, \quad y = 2
\end{aligned}
```

CVX 里：

```matlab
cvx_begin
    variables x(1) y(1)
    minimize(x + y)
    subject to
        x >= 1
        y == 2
cvx_end
```

## Slide 7 · 例：返回结果

CVX 返回解与状态：

```matlab
>> x
1
>> y
2
>> cvx_optval
3
>> cvx_status
Solved
```

## Slide 8 · 例：LP

优化问题：

```math
\begin{aligned}
\text{maximize} \quad & c^{T} x \\
\text{subject to} \quad & Ax = b \\
& x \succeq 0
\end{aligned}
```

CVX 里：

```matlab
cvx_begin
    variables x(n)
    maximize(c' * x)
    subject to
        A * x == b
        x >= 0
cvx_end
```

`x >= 0` 在 CVX 里对向量自动是逐元素（elementwise）约束；`maximize` 与 `minimize` 都可以直接写，CVX 内部取负号转成标准的最小化形式。

## Slide 9 · 例：SDP

优化问题：

```math
\begin{aligned}
\text{minimize} \quad & \lVert X - A \rVert_2 \\
\text{subject to} \quad & X \succeq 0
\end{aligned}
```

CVX 里：

```matlab
cvx_begin sdp
    variable X(n, n)
    minimize(norm(A - X))
    subject to
        X >= 0
cvx_end
```

机制要点：在 `cvx_begin sdp` 模式下，`X >= 0` 的含义从「逐元素非负」**切换为**「positive semidefinite（半正定）」。同一行符号、两种语义，区别只由 mode 决定——这是 CVX 最容易踩的语义陷阱之一。

## Slide 10 · 例：assignment 型目标

优化问题：

```math
\text{minimize} \quad \sum_{i} \lVert x - a_i \rVert_2
```

CVX 里：

```matlab
cvx_begin
    variable x(n)
    OBJ = 0
    for i = 1:n
        OBJ = OBJ + norm(x - A(:,i));
    end
    minimize(OBJ)
cvx_end
```

注意（NB）：大循环时会**非常慢**。原因是 CVX 不做数值计算，它在做符号解析——循环里每拼一次表达式就长出一层 expression tree（表达式树），树越深，后续 DCP 检查与 canonicalization（规范化）的开销越大，而且是解析期开销，不是求解期。规范做法是把循环向量化（例如用 `sum(norms(A - repmat(x,1,n)))` 这类形式），让 CVX 只看到一层结构。

## Slide 11 · CVX 的坑（pitfalls）

- 等式约束用 `==`，不要用 `=`（`=` 在 MATLAB 里是赋值，CVX 会静默当成赋值而丢掉约束）。
- 用 `>=`、`<=`，不要用 `>`、`<`（凸优化的可行域是闭集，严格不等式在数值上没有意义，solver 也无从表示）。
- 每个函数必须在**整个定义域**上 convex，不只是可行域内。这条最反直觉：DCP 是语法级的充分条件，它无法看到你的可行域，所以 `log(x)` 在 $x>0$ 上 concave 这件事必须在整个 domain 上成立，不能靠「我的 $x$ 反正大于 0」来救。

## Slide 12 · 资源

- CVX 文档：http://web.cvxr.com/cvx/doc/
- Disciplined convex programming：http://dcp.stanford.edu/

## Slide 13 · 提问

（本页为收尾页，无内容。）
