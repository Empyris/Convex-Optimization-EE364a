# Filter design（滤波器设计）

> 源文件：`04-补充材料/Filter Design and Equalization 滤波器设计.pdf`，EE364A 讲义，31 页。行内双语；数学行内 `$...$`、块级 ```math 围栏。

## 本讲结构

- FIR filter（有限脉冲响应滤波器）
- Chebychev design（切比雪夫设计）
- linear phase filter design（线性相位滤波器设计）
- equalizer design（均衡器设计）
- filter magnitude specification（幅频指标）

## Slide 2 · FIR 滤波器

finite impulse response（FIR）滤波器：

```math
y(t) = \sum_{\tau=0}^{n-1} h_\tau u(t-\tau), \quad t \in \mathbb{Z}
```

- 序列 $u : \mathbb{Z} \to \mathbb{R}$ 是输入信号。
- 序列 $y : \mathbb{Z} \to \mathbb{R}$ 是输出信号。
- $h_i$ 称为 filter coefficient（滤波器系数）。
- $n$ 是 filter order（阶数）或 length（长度）。

这是整讲所有优化问题的载体：**设计变量就是那 $n$ 个系数 $h_0,\dots,h_{n-1}$**，而所有指标（幅频、相位、时域拖尾）都是 $h$ 的线性或二次函数。FIR 的优势正在于「设计 = 选有限维向量」，没有 IIR 那种极点稳定性约束。

## Slide 3 · 频率响应

滤波器频率响应 $H : \mathbb{R} \to \mathbb{C}$：

```math
\begin{aligned}
H(\omega) &= h_0 + h_1 e^{-i\omega} + \cdots + h_{n-1}e^{-i(n-1)\omega} \\
&= \sum_{t=0}^{n-1} h_t \cos t\omega + i \sum_{t=0}^{n-1} h_t \sin t\omega
\end{aligned}
```

- （EE 传统用 $j = \sqrt{-1}$ 而不是 $i$。）
- $H$ 是周期的，且共轭对称（conjugate symmetric），所以只需在 $0 \le \omega \le \pi$ 上刻画。

FIR filter design problem：选 $h$，使它与 $H$ 满足或优化给定指标。

第二行是关键的结构事实：$H$ 的实部与虚部分别是 $h$ 的**线性**函数（余弦/正弦基上的投影）。所以只要指标是「$H(\omega)$ 的线性函数的范数」，设计问题就是凸的——整个讲解里所有 LP/SOCP 都从这里来。

## Slide 4-5 · 例子：21 阶低通 FIR

[Figure 1：冲激响应 $h(t)$ 的杆状图，$t = 0,\dots,20$，纵轴 $-0.2$ 到 $0.2$；关于 $t = 10$ 对称（线性相位），中间系数最大。]

[Figure 2：两幅图。上为幅频响应 $\lvert H(\omega)\rvert$ 对数纵轴（$10^{-3}$ 到 $10^{1}$），横轴 $\omega \in [0,\pi]$，通带在低频平坦、高频迅速下坠；下为相频响应 $\angle H(\omega)$，横轴 $\omega \in [0,\pi]$，纵轴 $-3$ 到 $3$，呈严格直线（线性相位）。]

注意上图的纵轴是**对数刻度**（$10^{-3}$ 到 $10^{1}$）：滤波器设计里 dB 是自然单位，衰减要看数量级而不是绝对差。这也解释了为什么后面有 log-Chebychev 设计——在 log 尺度上做 minimax 拟合，等价于在 dB 尺度上等波纹。

## Slide 6 · Chebychev 设计

```math
\text{minimize} \quad \max_{\omega \in [0,\pi]} \lvert H(\omega) - H_{\text{des}}(\omega) \rvert
```

- $h$ 是优化变量。
- $H_{\text{des}} : \mathbb{R} \to \mathbb{C}$ 是（给定的）期望传递函数。
- 这是凸问题。
- 可以加约束，例如 $\lvert h_i \rvert \le 1$。

对频率采样（离散化）：

```math
\text{minimize} \quad \max_{k=1,\dots,m} \lvert H(\omega_k) - H_{\text{des}}(\omega_k) \rvert
```

- 采样点 $0 \le \omega_1 < \cdots < \omega_m \le \pi$ 固定（例如 $\omega_k = k\pi/m$）。
- $m \gg n$（经验规则：$m = 15n$）。
- 得到的是原问题的近似（relaxation，松弛）。

为什么凸：$\lvert H(\omega_k) - H_{\text{des}}(\omega_k)\rvert$ 是 $h$ 的**仿射函数的范数**（2-范数），一组这种范数的最大值仍是凸函数，取最小即凸。为什么是 relaxation：只约束了 $m$ 个采样点，采样点之间可能超差——$m = 15n$ 就是在用冗余把「点约束」逼近成「区间约束」。

## Slide 7 · 用 SOCP 实现 Chebychev 设计

```math
\begin{aligned}
\text{minimize} \quad & t \\
\text{subject to} \quad & \lVert A^{(k)}h - b^{(k)} \rVert \le t, \quad k = 1,\dots,m
\end{aligned}
```

其中

```math
A^{(k)} = \begin{bmatrix} 1 & \cos\omega_k & \cdots & \cos(n-1)\omega_k \\ 0 & -\sin\omega_k & \cdots & -\sin(n-1)\omega_k \end{bmatrix}
```

```math
b^{(k)} = \begin{bmatrix} \Re H_{\text{des}}(\omega_k) \\ \Im H_{\text{des}}(\omega_k) \end{bmatrix}, \qquad
h = \begin{bmatrix} h_0 \\ \vdots \\ h_{n-1} \end{bmatrix}
```

矩阵 $A^{(k)}$ 的两行正是 $H(\omega_k)$ 的实部与虚部对 $h$ 的系数：第 1 行是余弦基、第 2 行是负正弦基（虚部除 $i$ 之后）。所以 $A^{(k)}h - b^{(k)}$ 就是复误差的实虚部对，取 2-范数恰好等于 $\lvert H(\omega_k) - H_{\text{des}}(\omega_k)\rvert$。

## Slide 8-9 · 线性相位滤波器

设：

- $n = 2N+1$ 为奇数；
- 冲激响应关于中点对称：$h_t = h_{n-1-t}$，$t = 0,\dots,n-1$。

那么

```math
\begin{aligned}
H(\omega) &= h_0 + h_1e^{-i\omega} + \cdots + h_{n-1}e^{-i(n-1)\omega} \\
&= e^{-iN\omega}\left( 2h_0\cos N\omega + 2h_1\cos(N-1)\omega + \cdots + h_N \right) \\
&\triangleq e^{-iN\omega}\,\widetilde{H}(\omega)
\end{aligned}
```

- 因子 $e^{-iN\omega}$ 表示 $N$ 个采样周期的 delay（延迟）。
- $\widetilde{H}(\omega)$ 是实值的。
- $\lvert H(\omega) \rvert = \lvert \widetilde{H}(\omega) \rvert$。
- 称为 linear phase filter（线性相位滤波器）：$\angle H(\omega)$ 除 $\pm\pi$ 的跳变外是线性的。

这条分解的意义是**降维 + 去复数**：相位被强制成纯延迟 $e^{-iN\omega}$，于是设计只需关心实函数 $\widetilde{H}$，自由度从 $n$ 降到 $N+1$（对称性让系数成对出现）。工程上线性相位的价值是「所有频率分量延迟相同，波形不失真」——这也是为什么音频、通信几乎只用线性相位 FIR。

## Slide 10-11 · 低通滤波器指标

[Figure 3：低通指标示意图。横轴 $\omega$ 从 0 到 $\pi$，画出 $\delta_1$、$1/\delta_1$ 两条水平带（通带纹波）、$\delta_2$ 水平线（阻带上界），并标出通带边界 $\omega_p$、阻带起点 $\omega_s$。]

思路：

- 通带 $[0,\omega_p]$ 内的频率通过
- 阻带 $[\omega_s, \pi]$ 内的频率被阻挡

具体指标：

- 最大通带纹波（$\pm 20\log_{10}\delta_1$ dB）：

```math
1/\delta_1 \le \lvert H(\omega) \rvert \le \delta_1, \quad 0 \le \omega \le \omega_p
```

- 最小阻带衰减（$-20\log_{10}\delta_2$ dB）：

```math
\lvert H(\omega) \rvert \le \delta_2, \quad \omega_s \le \omega \le \pi
```

注意 $\delta_1 > 1$ 是「通带允许的最大增益偏离」，所以下界写成 $1/\delta_1$ —— 上下界是**关于 1 对称的乘性区间**（$1/\delta_1$ 与 $\delta_1$ 的几何平均是 1）。用乘性而非加性刻画，是因为 dB 尺度上是等波纹的。

## Slide 12 · 线性相位低通设计

- 对频率采样。
- 不失一般性可设 $\widetilde{H}(0) > 0$，于是纹波指标变成

```math
1/\delta_1 \le \widetilde{H}(\omega_k) \le \delta_1
```

设计目标：最大化阻带衰减，即

```math
\begin{aligned}
\text{minimize} \quad & \delta_2 \\
\text{subject to} \quad & 1/\delta_1 \le \widetilde{H}(\omega_k) \le \delta_1, \quad 0 \le \omega_k \le \omega_p \\
& -\delta_2 \le \widetilde{H}(\omega_k) \le \delta_2, \quad \omega_s \le \omega_k \le \pi
\end{aligned}
```

## Slide 13 · 性质与变体

- 通带纹波 $\delta_1$ 给定。
- 这是变量为 $h, \delta_2$ 的 **LP**（线性规划）。
- 1960 年代起就为人所知并被使用。
- 可以加其他约束，例如 $\lvert h_i \rvert \le \alpha$。

变体与扩展：

- 固定 $\delta_2$，最小化 $\delta_1$（凸，但不是 LP）
- 固定 $\delta_1$ 与 $\delta_2$，最小化 $\omega_s$（quasiconvex）
- 固定 $\delta_1$ 与 $\delta_2$，最小化阶数 $n$（quasiconvex）

为什么这是 LP 而不是 SOCP：线性相位把问题里所有量都变成了 $\widetilde{H}(\omega_k) = h^{T}a(\omega_k)$ 这种**实线性**形式，误差用上下界（而非范数）夹住，于是每个约束都是两个线性不等式。这是「利用结构把 SOCP 降级成 LP」的典型案例——牺牲通用性（必须线性相位）换来求解器的绝对可靠。

## Slide 14-15 · 例子

- 线性相位滤波器，$n = 21$。
- 通带 $[0, 0.12\pi]$；阻带 $[0.24\pi, \pi]$。
- 最大纹波 $\delta_1 = 1.012$（$\pm 0.1$ dB）。
- 设计目标：最大阻带衰减。

[Figure 4：冲激响应杆状图，$t = 0,\dots,20$，纵轴 $-0.2$ 到 $0.2$，严格关于 $t=10$ 对称。]

[Figure 5：上为 $\lvert H(\omega)\rvert$ 对数图（$10^{-3}$ 到 $10^{1}$）：通带 0 到 $0.12\pi$ 内有可见纹波，随后快速滚降到 $10^{-2}$ 量级；下为相频响应，直线。]

## Slide 16-17 · 均衡器设计

[Figure 6：框图，信号先过 $G(\omega)$（待均衡系统）再过 $H(\omega)$（均衡器）。]

equalization（均衡）：给定

- $G$（未均衡的频率响应）
- $G_{\text{des}}$（期望频率响应）

设计（FIR 均衡器）$H$，使 $\widetilde{G} \triangleq GH \approx G_{\text{des}}$。

- 常见选择：$G_{\text{des}}(\omega) = e^{-iD\omega}$（纯延迟），也就是说均衡就是 deconvolution（去卷积），允许整体延迟。
- 可以加 $H$ 的约束，例如 $\lvert h_i\rvert$ 的上限或 $\max_\omega \lvert H(\omega)\rvert$ 的上限。

Chebychev 均衡器设计：

```math
\text{minimize} \quad \max_{\omega \in [0,\pi]} \left\lvert \widetilde{G}(\omega) - G_{\text{des}}(\omega) \right\rvert
```

它是凸的；频率采样后是 SOCP。

为什么允许整体延迟：物理上因果系统必有延迟，把 $e^{-iD\omega}$ 作为目标相当于「不惩罚延迟，只惩罚失真」。这是均衡与滤波器设计的一个本质差别——这里的目标函数是 $G$ 与 $H$ 的**乘积**与目标的差，而 $H$ 只在乘积里出现（$G$ 固定），所以对 $h$ 仍具仿射性。

## Slide 18 · 时域均衡

时域做法：优化均衡后系统的冲激响应 $\tilde g$。例如取 $G_{\text{des}}(\omega) = e^{-iD\omega}$ 时，

```math
g_{\text{des}}(t) = \begin{cases} 1 & t = D \\ 0 & t \ne D \end{cases}
```

采样设计：

```math
\begin{aligned}
\text{minimize} \quad & \max_{t \ne D} \lvert \tilde g(t) \rvert \\
\text{subject to} \quad & \tilde g(D) = 1
\end{aligned}
```

- 这是一个 LP。
- 目标也可用 $\sum_{t\ne D}\tilde g(t)^2$ 或 $\sum_{t\ne D}\lvert \tilde g(t)\rvert$。

时域视角和频域视角在这里是等价的（傅里叶变换），但**稀疏性偏好不同**：$\max_{t\ne D}$ 惩罚最坏的单个拖尾（minimax），$\sum \lvert\cdot\rvert$ 惩罚总拖尾。通信里前者对应 ISI 峰值受限，后者对应总干扰功率受限。

## Slide 19 · 扩展

- 可以加（凸的）约束。
- 可以混用时间域与频率域的指标。
- 可以同时均衡多个系统：选 $H$ 使 $G^{(k)}H \approx G_{\text{des}}$，$k = 1,\dots,K$。
- 可以均衡 multi-input multi-output（MIMO）系统（此时 $G$ 与 $H$ 是矩阵）。
- 可以推广到多维系统，例如图像处理。

## Slide 20-25 · 均衡器设计例子

未均衡系统 $G$ 是 10 阶 FIR：

[Figure 7：$g(t)$ 杆状图，$t = 0,\dots,9$，纵轴 $-0.4$ 到 $1$；主峰在 $t=0$ 附近，之后有振荡拖尾。]

[Figure 8：$\lvert G(\omega)\rvert$（对数纵轴 $10^{-1}$ 到 $10^{1}$）与 $\angle G(\omega)$（纵轴 $-3$ 到 $3$），横轴 $\omega \in [0,\pi]$。]

设计 30 阶 FIR 均衡器，使 $\widetilde{G}(\omega) \approx e^{-i10\omega}$。

Chebychev 均衡器设计：

```math
\text{minimize} \quad \max_{\omega} \left\lvert \widetilde{G}(\omega) - e^{-i10\omega} \right\rvert
```

均衡后系统的冲激响应 $\tilde g$：

[Figure 9：$\tilde g(t)$ 杆状图，$t = 0,\dots,35$，纵轴 $-0.2$ 到 $1$；$t=10$ 处有主峰，其余位置被压到远小于 0.1。]

[Figure 10：均衡后的 $\lvert\widetilde{G}(\omega)\rvert$（对数纵轴）与 $\angle\widetilde{G}(\omega)$——幅频已平坦在接近 $10^{0}$，相位趋近直线（对应延迟 10）。]

时域均衡器设计：

```math
\text{minimize} \quad \max_{t \ne 10} \lvert \tilde g(t) \rvert
```

[Figure 11：时域设计的 $\tilde g(t)$ 杆状图，形状与图 9 相近，但旁瓣被压成等高的等波纹（minimax 的特征）。]

[Figure 12：时域设计的 $\lvert\widetilde{G}(\omega)\rvert$ 与 $\angle\widetilde{G}(\omega)$。]

两组图的对比说明一件实用的事：**频域 minimax 与 时域 minimax 得到的冲激响应不同**。频域 minimax 让幅频误差等波纹，时域旁瓣不规则；时域 minimax 让旁瓣等高，但幅频误差在低频段可能变大。选哪个取决于你把哪一侧当作「规格」。

## Slide 26 · 幅频指标的一般形式

传递函数幅度指标形如

```math
L(\omega) \le \lvert H(\omega) \rvert \le U(\omega), \quad \omega \in [0,\pi]
```

其中 $L, U : \mathbb{R} \to \mathbb{R}_+$ 给定。

- **下界关于滤波器系数 $h$ 不是凸的**。
- 这类指标在很多应用中都会出现，例如音频、频谱整形。
- 可以通过换变量用凸优化求解。

为什么非凸：$\lvert H(\omega)\rvert$ 是 $h$ 的范数（半范数），「范数 $\ge L$」定义的是范数球**外部**，那是非凸集（补集）。而「范数 $\le U$」是凸的。所以单边约束凸、双边约束非凸——这解释了为什么前面对称纹波指标要写成 $1/\delta_1 \le \widetilde{H} \le \delta_1$（用实值 $\widetilde H$ 的线性上下界，绕开范数）。

## Slide 27 · 自相关系数

与冲激响应 $h = (h_0,\dots,h_{n-1}) \in \mathbb{R}^n$ 关联的 autocorrelation coefficient（自相关系数）为

```math
r_t = \sum_{\tau} h_\tau h_{\tau+t}
```

（约定 $h_k = 0$ 当 $k < 0$ 或 $k \ge n$。）

- $r_t = r_{-t}$；$\lvert t \rvert \ge n$ 时 $r_t = 0$。
- 因此只需指定 $r = (r_0,\dots,r_{n-1}) \in \mathbb{R}^n$。

## Slide 28 · 自相关的傅里叶变换

自相关系数的傅里叶变换是

```math
R(\omega) = \sum_{\tau} e^{-i\omega\tau} r_\tau = r_0 + \sum_{t=1}^{n-1} 2r_t \cos\omega t = \lvert H(\omega) \rvert^2
```

- 恒有 $R(\omega) \ge 0$ 对所有 $\omega$。
- 于是幅度指标可以写成

```math
L(\omega)^2 \le R(\omega) \le U(\omega)^2, \quad \omega \in [0,\pi]
```

……**关于 $r$ 是凸的**。

这是本讲最漂亮的一步：把「$h$ 的二次函数 $L^2 \le \lvert H\rvert^2 \le U^2$」换成新变量 $r$ 后，$\lvert H\rvert^2 = R$ 关于 $r$ 是**线性**的，于是原来非凸的双边幅度约束变成两个线性不等式。代价是可行域从「$h$ 空间」搬到「$r$ 空间」，并且必须补上「$r$ 真的来自某个 $h$」这个条件——这就是下一页的 spectral factorization。

## Slide 29 · 谱分解

问题：$r \in \mathbb{R}^n$ 什么时候是某个 $h \in \mathbb{R}^n$ 的自相关系数？

答案（spectral factorization theorem，谱分解定理）：**当且仅当 $R(\omega) \ge 0$ 对所有 $\omega$。**

- 谱分解条件是关于 $r$ 的凸约束。
- 有很多算法做谱分解，即找出 $h$ 使 $R(\omega) = \lvert H(\omega)\rvert^2$。

用自相关系数做幅度设计：

- 用 $r$ 而不是 $h$ 作变量。
- 加上谱分解条件 $R(\omega) \ge 0$ 对所有 $\omega$。
- 在 $r$ 上优化。
- 用谱分解还原 $h$。

为什么这个条件能保证凸：$R(\omega)$ 关于 $r$ 线性，所以「对所有 $\omega$，$R(\omega) \ge 0$」是一个线性函数族的非负约束族，即半无穷线性不等式，可行集是凸的（在采样后就是 $m$ 条线性不等式）。而它是一个**存在性条件**（$\exists h$），却在 $r$ 空间里表现为凸集——这种「投影掉变量后仍凸」的现象，本质上是 Fejér 定理 + Toeplitz 半正定性的结果。

## Slide 30 · 对数 Chebychev 幅度设计

选 $h$ 最小化

```math
\max_{\omega} \left\lvert 20\log_{10}\lvert H(\omega)\rvert - 20\log_{10}D(\omega) \right\rvert
```

- $D$ 是期望的传递函数幅度（$D(\omega) > 0$ 对所有 $\omega$）。
- 即求 minimax 的对数（dB）拟合。

重写成

```math
\begin{aligned}
\text{minimize} \quad & t \\
\text{subject to} \quad & D(\omega)^2/t \le R(\omega) \le tD(\omega)^2, \quad 0 \le \omega \le \pi
\end{aligned}
```

- 关于变量 $r, t$ 是凸的。
- 该约束已包含谱分解条件（因为 $R \ge D^2/t > 0$）。

注意这里凸性的来源：$D^2/t \le R$ 即 $D^2 \le tR$，两边都是 $(r,t)$ 的正项乘积——这是**双线性**的，但因为它出现在「$\le$」的一侧且 $R > 0$、$t > 0$，可以用 perspective 的论证说明整体凸（等价于原问题的 $t$ 变量在 log 域里的凸性）。指数 $1/t$、$t$ 的配置使 dB 误差被均匀化：$\log R - \log D^2$ 落在 $[-\log t, \log t]$ 里。

## Slide 31 · 例子：1/f（粉红噪声）滤波器

$D(\omega) = 1/\sqrt{\omega}$，$n = 50$，在 $0.01\pi \le \omega \le \pi$ 上做 log-Chebychev 设计。

[Figure 13：双对数坐标下的 $\lvert H(\omega)\rvert^2$ 对 $\omega$ 图（横轴 $\omega$ 从 $10^{-1}$ 附近到 $\pi$，纵轴 $10^{-2}$ 到 $10^{1}$），目标曲线是 $1/\omega$ 的斜率，实际设计为等波纹地贴着目标——最优拟合误差标注为 $\pm 0.5$ dB。]

这张图说明 log-Chebychev 的实际效果：在设计频段内，$\lvert H\rvert^2$ 以 **$\pm 0.5$ dB 的等波纹**围绕 $1/\omega$ 的斜率上下摆动——这正是 minimax 在 log 尺度上的定义。粉红噪声滤波器的用途是「让白噪声通过后功率谱按 $1/f$ 衰减」，即生成具有 $1/f$ 特性的信号。
