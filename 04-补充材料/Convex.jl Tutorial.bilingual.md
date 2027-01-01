# Convex.jl Tutorial（Convex.jl 使用教程 · EE364A）

> 源文件：`04-补充材料/Convex.jl Tutorial.pdf`，David Zeng、Karanveer Mohan，EE364A，Stanford University，2015 年 1 月 20 日，共 9 页。行内双语；代码在 `julia` 围栏内逐字保留。

## Slide 1 · 封面

Convex.jl tutorial（Convex.jl 教程），EE364A。

## Slide 2 · Julia 语言

- 一门面向 scientific computing（科学计算）的新语言。
- 由主要来自 MIT 的一个团队开发。
- 完全开源、免费。
- 构造向量、矩阵这类数学对象时语法方便。
- 速度非常快。

## Slide 3 · 安装 Julia

- 从 http://julialang.org/downloads/ 下载 Julia v0.3。
- 按屏幕提示安装。

## Slide 4 · 学 Julia 的资源

- Julia 官方文档：http://docs.julialang.org/en/release-0.3/
- 基础教程：http://learnxinyminutes.com/docs/julia/
- 配置 IJulia 环境：https://github.com/stevengj/julia-mit

## Slide 5 · Disciplined Convex Programming

- DCP（disciplined convex programming）是一套构造表达式的体系，保证表达式有**确定的曲率**（definitive curvature：要么 affine、要么 convex、要么 concave）。
- 它覆盖很广的一类凸优化问题——但**不是全部**。
- 它让软件能自动检测「这个问题是不是凸的」。
- 更多内容：http://dcp.stanford.edu

请注意第 2 条和第 3 条是同一件事的两面：正因为 DCP 不完备（覆盖不全），它才能在语法层面做判定；如果把「是否凸」当成真的数学问题去判，那是不可判定的。

## Slide 6 · Convex.jl 是什么

- 实现 DCP 的 Julia 包。
- 它是纸上写的 convex optimization problem 与 backend solver 之间的 interface（接口）。
- 它允许用自然的数学语法描述很多凸优化问题。

## Slide 7 · 安装 Convex.jl

1. 打开 Julia 终端。
2. 更新到最新的包列表：

```julia
Pkg.update()
```

3. 安装 SCS（Convex.jl 默认的后端 solver）：

```julia
Pkg.add("SCS")
```

4. 安装 Convex.jl：

```julia
Pkg.add("Convex")
```

## Slide 8 · 最小的 Convex.jl 程序

- 跑一遍，确认安装成功：

```julia
using Convex
x = Variable()
p = minimize(x, x >= 0)
solve!(p)
```

机制一句话：`Variable()` 造一个符号变量；`minimize(x, x >= 0)` 只是**构造**一个 problem 对象（此时还没解）；`solve!(p)` 才把它 canonicalize 成 cone form、交给 SCS、并把结果填回 `x`。这个「构造 / 求解」两段式是所有 DCP 前端（CVX、CVXPY、Convex.jl）共有的结构。

## Slide 9 · 完整文档

如何在 Convex.jl 里构造并求解凸优化问题，完整文档在 http://convexjl.readthedocs.org。
