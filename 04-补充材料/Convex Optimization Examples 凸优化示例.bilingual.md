# Convex optimization examples（凸优化应用示例）

> 源文件：`04-补充材料/Convex Optimization Examples 凸优化示例.pdf`，EE364A 讲义，24 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲六个例子

- multi-period processor speed scheduling（多周期处理器速度调度）
- minimum time optimal control（最小时间最优控制）
- grasp force optimization（抓取力优化）
- optimal broadcast transmitter power allocation（广播发射功率最优分配）
- phased-array antenna beamforming（相控阵天线波束成形）
- optimal receiver location（最优接收机选址）

这六个例子的共同套路值得先说破：**找一个「看起来非凸」的工程问题，用变量替换或 epigraph 化把它变成 convex / quasiconvex**。下面每一页都在做这一件事，只是对象不同。

## Slide 2-3 · 多周期处理器速度调度

模型：

- processor 在 $T$ 个时间段的每一段调整速度 $s_t \in [s_{\min}, s_{\max}]$。
- 第 $t$ 段消耗的能量是 $\varphi(s_t)$；总能量 $E = \sum_{t=1}^{T} \varphi(s_t)$。
- 有 $n$ 个 job：job $i$ 在 $t = A_i$ 到达，必须在 deadline $t = D_i$ 前完成；总工作量 $W_i \ge 0$。
- $\theta_{ti} \ge 0$ 是第 $t$ 段分给 job $i$ 的处理能力比例，满足

```math
\mathbf{1}^{T}\theta_t = 1, \qquad \sum_{t=A_i}^{D_i} \theta_{ti} s_t \ge W_i
```

- 选择速度 $s_t$ 与分配 $\theta_{ti}$，使总能量 $E$ 最小。

**非凸源在哪**：约束里出现了 $\theta_{ti} s_t$ ——两个决策变量相乘。做法是换变量：令 $S_{ti} = \theta_{ti} s_t$，于是

```math
s_t = \sum_{i=1}^{n} S_{ti}, \qquad \sum_{t=A_i}^{D_i} S_{ti} \ge W_i
```

得到凸问题：

```math
\begin{aligned}
\text{minimize} \quad & E = \sum_{t=1}^{T} \varphi(s_t) \\
\text{subject to} \quad & s_{\min} \le s_t \le s_{\max}, \quad t = 1,\dots,T \\
& s_t = \sum_{i=1}^{n} S_{ti}, \quad t = 1,\dots,T \\
& \sum_{t=A_i}^{D_i} S_{ti} \ge W_i, \quad i = 1,\dots,n
\end{aligned}
```

- 当 $\varphi$ 是 convex 时这是一个凸问题。
- 解出来后可以还原 $\theta^\star_{t}$：$\theta^\star_{ti} = (1/s^\star_t) S^\star_{ti}$。

这个替换为什么无损：约束 $\sum_t \theta_{ti}s_t \ge W_i$ 与 $\mathbf{1}^T\theta_t = 1$ 在变量 $S$ 下的可行域，恰好是 $(\theta, s)$ 可行域的像（给定 $s_t > 0$，$\theta$ 由 $S$ 唯一确定）。代价是丢掉了 $s_t = 0$ 这一点（$s_{\min} > 0$ 时不影响），而收益是把 bilinear 约束变成了线性约束。**这是凸优化里最常用的手法之一：让乘积变成新变量，把「比例 × 总量」的耦合拆开。**

## Slide 4-5 · 数值例子

- $T = 16$ 个时间段，$n = 12$ 个 job。
- $s_{\min} = 1$，$s_{\max} = 6$，$\varphi(s_t) = s_t^2$。
- job 用 $[A_i, D_i]$ 上的条形表示，条高与 $W_i$ 成正比。

[Figure 1：左上为 $\varphi(s_t) = s_t^2$ 的曲线（$s_t \in [0,6]$，纵轴 0–40）；右侧为 12 个 job 的时间条（纵轴 job 编号 0–12，横轴 $t$ 从 0 到 18），条的长度表示可用区间 $[A_i, D_i]$。]

两种调度的对比：

- uniform schedule（均匀调度）：$S_{ti} = W_i/(D_i - A_i + 1)$，得 $E_{\text{unif}} = 204.3$。
- optimal schedule（最优调度）：$S^\star_{ti}$，得 $E^\star = 167.1$。

[Figure 2：两张并排的 $s_t$ 对 $t$ 阶梯图（optimal 与 uniform），纵轴 0–6；最优解把速度压平在较低水平、只在拥挤时段抬高，均匀解则在全程维持形状相近但能耗更高。]

差 18%（204.3 → 167.1）的来源是 $\varphi$ 的凸性：$\varphi = s^2$ 时能量对速度是**超线性**的，所以把工作挤到少数几个时间段高速跑，比全程中速跑更耗能；最优解反过来——尽量让 $s_t$ 平稳（由 Jensen 不等式，固定总工作量时平方和最小在均匀处取到），只在 deadline 压紧处才抬速。这就是「convex 目标在告诉你该怎么调度」的具体含义。

## Slide 6-7 · 最小时间最优控制

线性动力系统：

```math
x_{t+1} = Ax_t + Bu_t, \quad t = 0,1,\dots,K, \qquad x_0 = x_{\text{init}}
```

输入约束：

```math
u_{\min} \preceq u_t \preceq u_{\max}, \quad t = 0,1,\dots,K
```

到达状态 $x_{\text{des}}$ 的最小时间定义为

```math
f(u_0,\dots,u_K) = \min\left\{\, T \mid x_t = x_{\text{des}} \ \text{for} \ T \le t \le K+1 \,\right\}
```

状态转移时间 $f$ 是 $(u_0,\dots,u_K)$ 的 quasiconvex（拟凸）函数：$f(u_0,u_1,\dots,u_K) \le T$ 当且仅当对一切 $t = T,\dots,K+1$ 有

```math
x_t = A^{t}x_{\text{init}} + A^{t-1}Bu_0 + \cdots + Bu_{t-1} = x_{\text{des}}
```

也就是说，**它的 sublevel set（下水平集）是 affine 的**。

最小时间最优控制问题：

```math
\begin{aligned}
\text{minimize} \quad & f(u_0,u_1,\dots,u_K) \\
\text{subject to} \quad & u_{\min} \preceq u_t \preceq u_{\max}, \quad t = 0,\dots,K
\end{aligned}
```

变量是 $u_0,\dots,u_K$。这是一个 quasiconvex 问题，可以用 bisection（二分法）求解。

这里的机制值得讲透：「$f \le T$」这个水平集恰好是「到 $T$ 时刻已经到达并保持」的那组线性等式约束所定义的仿射集，所以 sublevel set 是凸的——而 quasiconvex 的定义就是「所有 sublevel set 凸」。于是原本「最小化一个整数时间」的组合问题，变成了「对 $T$ 二分 + 每步解一个 feasibility problem（可行性问题）」。**二分成立的前提是可行性关于 $T$ 单调**：能给 $T$ 做到，就给 $T+1$ 也能做到（allow 之后继续保持即可）。

## Slide 8-10 · 最小时间控制数值例子

[Figure 3：示意图，两输入 $u_1, u_2$ 作用在一个三质量（含两个振动模态）的物体上：$(u_t)_1$ 产生平移力，$(u_t)_2$ 用于主动振动抑制。]

- 力 $(u_t)_1$ 推动建模为 3 个质量（2 个振动模态）的物体。
- 力 $(u_t)_2$ 用于主动抑制振动。
- 目标：尽可能快地把物体移动到指令位置，满足 $\lvert (u_t)_1 \rvert \le 1$，$\lvert (u_t)_2 \rvert \le 0.1$，$t = 0,\dots,K$。

忽略振动模态时：把物体当成单个质量，只用 $u_1$，有解析的 bang-bang（开关式）解。

[Figure 4：三张时间序列图（横轴 $t$ 从 $-2$ 到 20）：位置 $(x_t)_3$ 从 0 平滑升到 3；输入 $(u_t)_1$ 呈 $\pm 1$ 的方波（bang-bang）；$(u_t)_2$ 恒为 0。]

考虑振动模态时：没有解析解，但仍是 quasiconvex 问题，用 bisection 求解。

[Figure 5：与图 4 同构的三张图，但 $(u_t)_1$ 的切换次数明显增多（为压住振动而反复微调），$(u_t)_2$ 出现幅度约 $\pm 0.1$ 的抑制波形。]

两张图对照说明一件重要的事：**加入振动模态后问题仍是 quasiconvex、仍能全局最优求解**，只是最优控制从两段 bang-bang 变成了多次切换。凸优化的价值不在于「有闭式解」，而在于「没有闭式解时也能拿到可证明的最优」。

## Slide 11-12 · 抓取力优化

- 在物体上选 $K$ 个 grasping force（抓取力），要求：
  - 抵抗 external wrench（外力旋量：力 + 力矩）
  - 满足 friction cone（摩擦锥）约束
  - 最小化最大抓取力
- 这是一个凸问题（second-order cone program，SOCP）：

```math
\begin{aligned}
\text{minimize} \quad & \max_i \lVert f^{(i)} \rVert_2 & & \text{(max contact force)} \\
\text{subject to} \quad & \sum_i Q^{(i)} f^{(i)} = f_{\text{ext}} & & \text{(force equilibrium)} \\
& \sum_i p^{(i)} \times (Q^{(i)}f^{(i)}) = \tau_{\text{ext}} & & \text{(torque equilibrium)} \\
& \mu_i f^{(i)}_3 \ge \left( (f^{(i)}_1)^2 + (f^{(i)}_2)^2 \right)^{1/2} & & \text{(friction cone)} \\
\end{aligned}
```

变量是 $f^{(i)} \in \mathbb{R}^3$，$i = 1,\dots,K$（各接触点的力）。

摩擦锥那条约束的形状值得看清：$\mu_i f_3 \ge \sqrt{f_1^2 + f_2^2}$，即法向分量乘以摩擦系数不小于切向分量的大小——这正好是一个 second-order cone（二阶锥），也是「为什么机器人抓取问题能进 SOCP」的全部原因。而 $\max_i \lVert f^{(i)}\rVert_2$ 这个目标用 epigraph 化成「加一个 $t$，要求每个 $\lVert f^{(i)}\rVert_2 \le t$」。Slide 11 的标题「minimize maximum grasp force」在理论上还有个额外好处：它保证各接触点负载均衡，避免某个点被压到摩擦极限。

[Figure 6：抓取力优化的数值例图（原 PDF 该页为整幅矢量插图，文本层无内容，仅页码 12）。]

## Slide 13-14 · 广播发射功率最优分配

- $m$ 个 transmitter（发射机），$mn$ 个 receiver（接收机），全部同频。
- 发射机 $i$ 想发给 $n$ 个接收机，记作 $(i,j)$，$j = 1,\dots,n$。
- $A_{ijk}$ 是从发射机 $k$ 到接收机 $(i,j)$ 的 path gain（路径增益）。
- $N_{ij}$ 是接收机 $(i,j)$ 的自噪声功率。
- 变量：发射功率 $p_k$，$k = 1,\dots,m$。

在接收机 $(i,j)$ 处：

- 信号功率 $S_{ij} = A_{iji}p_i$
- 噪声加干扰功率 $I_{ij} = \sum_{k \ne i} A_{ijk}p_k + N_{ij}$
- signal to interference/noise ratio（SINR，信干噪比）为 $S_{ij}/I_{ij}$

问题：选择 $p_i$ 最大化最小 SINR：

```math
\begin{aligned}
\text{maximize} \quad & \min_{i,j} \frac{A_{iji}p_i}{\sum_{k \ne i} A_{ijk}p_k + N_{ij}} \\
\text{subject to} \quad & 0 \le p_i \le p_{\max}
\end{aligned}
```

这是一个（广义的）linear fractional program（线性分式规划）。

它其实等价于一个凸问题：把每条 SINR 约束写成 $A_{iji}p_i \ge \gamma\left(\sum_{k\ne i}A_{ijk}p_k + N_{ij}\right)$，对固定 $\gamma$ 这是**关于 $p$ 的线性可行性问题**，于是「最大化 $\gamma$」可以用 bisection 解。这就是广义分式规划的标准处理：分式本身非凸，但「$\text{SINR} \ge \gamma$ 是否可行」是线性的。

## Slide 15-17 · 相控阵天线波束成形

- 全向天线单元放在位置 $(x_1,y_1),\dots,(x_n,y_n)$。
- 从角度 $\theta$ 入射的单位平面波，在第 $i$ 个单元上感应出信号

```math
e^{j(x_i\cos\theta + y_i\sin\theta - \omega t)}
```

（$j = \sqrt{-1}$，频率 $\omega$，波长 $2\pi$。）

- 解调后得到 $e^{j(x_i\cos\theta + y_i\sin\theta)} \in \mathbb{C}$。
- 用复权重 $w_i$ 线性组合：

```math
y(\theta) = \sum_{i=1}^{n} w_i e^{j(x_i\cos\theta + y_i\sin\theta)}
```

- $y(\theta)$ 是（复）antenna array gain pattern（天线阵列增益方向图）。
- $\lvert y(\theta)\rvert$ 给出阵列灵敏度随入射角 $\theta$ 的变化。
- 它取决于设计变量 $\operatorname{Re} w$、$\operatorname{Im} w$（称为 antenna array weight 或 shading coefficient）。

设计问题：选 $w$ 得到期望的增益方向图。

## Slide 17 · 旁瓣电平最小化（最小二乘版）

让 $\lvert y(\theta)\rvert$ 在 $\lvert \theta - \theta_{\text{tar}} \rvert > \alpha$ 时尽量小（$\theta_{\text{tar}}$ 是目标方向，$2\alpha$ 是 beamwidth 波束宽度）。用 least-squares（最小二乘，需离散化角度）：

```math
\begin{aligned}
\text{minimize} \quad & \sum_{i} \lvert y(\theta_i) \rvert^2 \\
\text{subject to} \quad & y(\theta_{\text{tar}}) = 1
\end{aligned}
```

（求和只对波束之外的角度。）

这是一个带两条（实）线性等式约束的 least-squares problem。

为什么约束是两条：$y(\theta_{\text{tar}}) = 1$ 是复数等式，拆成实部、虚部就是两条实线性等式。这也说明目标函数 $\sum \lvert y(\theta_i)\rvert^2$ 是 $w$ 的二次型，本身 convex，所以整个问题就是 LS。

## Slide 18-20 · 旁瓣电平最小化（minimax 版）

```math
\begin{aligned}
\text{minimize} \quad & \max_{i} \lvert y(\theta_i) \rvert \\
\text{subject to} \quad & y(\theta_{\text{tar}}) = 1
\end{aligned}
```

（max 只取波束之外的角度。）可以写成 SOCP：

```math
\begin{aligned}
\text{minimize} \quad & t \\
\text{subject to} \quad & \lvert y(\theta_i) \rvert \le t \\
& y(\theta_{\text{tar}}) = 1
\end{aligned}
```

[Figure 7：极坐标下的 $\lvert y(\theta)\rvert$ 方向图，$\theta_{\text{tar}} = 30^\circ$，标注 beamwidth 从 $10^\circ$ 到 $50^\circ$，箭头指示 sidelobe level（旁瓣电平）；对应 Slide 17 的 LS 解。]

[Figure 8：同一极坐标方向图，对应 Slide 19 的 minimax / SOCP 解；旁瓣包络被压成等高的「平顶」，主瓣略宽。]

LS 与 minimax 的差别从这两张图就能读出：LS 最小化的是旁瓣的**平方和**，会把能量集中压掉个别大的旁瓣而放任其余；minimax 最小化的是**最大的那一个**旁瓣，所以得到等高的旁瓣包络（equiripple，等波纹），代价是主瓣变宽。选择取决于你更怕「总泄漏能量」还是「最坏方向上的干扰」。

## Slide 21 · 扩展

convex（以及 quasiconvex）扩展：

- $y(\theta_0) = 0$（在方向 $\theta_0$ 上置 null，即零陷）
- $w$ 取实值（只做幅度加权）
- $\lvert w_i \rvert \le 1$（只做衰减加权）
- 最小化 $\sigma^2 \sum_{i=1}^{n} \lvert w_i \rvert^2$（$y$ 中的热噪声功率）
- 给定最大旁瓣电平时最小化 beamwidth

nonconvex 扩展：

- 最大化零权重的个数（即稀疏加权，这就是后面 L1 methods 要处理的类型）

最后一条划清了边界：一旦要求「有多少个 $w_i$ 恰好为零」，可行集变成非凸的稀疏约束集，凸优化就不再直接适用——这类 cardinality（基数）约束正是 L1 方法那一讲的入口。

## Slide 22-24 · 最优接收机选址

- 有 $N$ 个发射频率 $1,\dots,N$。
- 位于 $a_i, b_i \in \mathbb{R}^2$ 的发射机使用频率 $i$。
- 位于 $a_1,a_2,\dots,a_N$ 的是**有用**发射机，位于 $b_1,b_2,\dots,b_N$ 的是**干扰**发射机。
- 接收机位置 $x \in \mathbb{R}^2$。

[Figure 9：平面示意图，标出 $a_1, a_2, a_3$（有用发射机，空心三角）与 $b_1, b_2, b_3$（干扰发射机，实心方块），以及接收机位置 $x$。]

- 来自 $a_i$ 的（信号）接收功率：$\lVert x - a_i \rVert_2^{-\alpha}$（$\alpha \approx 2.1$）。
- 来自 $b_i$ 的（干扰）接收功率：$\lVert x - b_i \rVert_2^{-\alpha}$（$\alpha \approx 2.1$）。
- 在所有频率上的最坏信干比为

```math
S/I = \min_i \frac{\lVert x - a_i \rVert_2^{-\alpha}}{\lVert x - b_i \rVert_2^{-\alpha}}
```

- 问：接收机放在哪个 $x$ 使 $S/I$ 最大？

$S/I$ 在集合 $\{x \mid S/I \ge 1\}$ 上是 quasiconcave（拟凹）的，也就是在

```math
\{x \mid \lVert x - a_i \rVert_2 \le \lVert x - b_i \rVert_2,\ i = 1,\dots,N\}
```

上。可以用 bisection（二分）；每次迭代是一个 convex quadratic feasibility problem（凸二次可行性问题）。

这里要看清指数 $-\alpha$ 的妙用：因为 $\alpha > 0$，$\lVert x-a_i\rVert^{-\alpha}$ 是距离的**递减**函数，所以「$\text{ratio} \ge 1$」等价于「$\lVert x-a_i\rVert \le \lVert x-b_i\rVert$」——距离比较，没有指数。而 $\lVert x-a_i\rVert^2 \le \lVert x-b_i\rVert^2$ 展开后 $x^{T}x$ 相消，得到一条**线性**不等式：到两点的距离比较等价于在中垂线的一侧。于是整个可行域是若干半平面的交（一个多面体），每步二分只是解一个 LP 型的可行性问题。这正是「quasiconvex + bisection」在几何上最漂亮的一个实例。
