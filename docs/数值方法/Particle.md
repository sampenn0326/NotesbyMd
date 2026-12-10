WarpX 中的**粒子形状**是宏粒子与网格交换信息时使用的空间权重。宏粒子有一个位置 \(\mathbf{x}_p\)、一个动量和一个统计权重 \(w_p\)。计算电荷密度时，它所代表的总电荷 \(Q_p=q_s w_p\) 按形状函数分配到邻近网格点。计算洛伦兹力时，WarpX 再从邻近网格点插值得到粒子位置处的 \(\mathbf E_p,\mathbf B_p\)。电流沉积还要考虑粒子在一步内怎样移动。



WarpX 用 `algo.particle_shape` 指定各空间方向的样条阶数。有粒子种类或激光源时，需要显式写这个参数。 [WarpX 26.09 documentation](https://warpx.readthedocs.io/en/26.09/usage/parameters.html?utm_source=chatgpt.com)

| `algo.particle_shape` | 权重函数    | 一维常规电荷沉积点数 | 二维 / 三维常规电荷沉积点数 |
| --------------------- | ----------- | -------------------- | --------------------------- |
| `1`                   | 线性，CIC   | 2                    | 4 / 8                       |
| `2`                   | 二次，TSC   | 3                    | 9 / 27                      |
| `3`                   | 三次 B 样条 | 4                    | 16 / 64                     |
| `4`                   | 四次 B 样条 | 5                    | 25 / 125                    |

表里的点数

## 2. 一维例子：一个电子宏粒子的电荷怎样分配

设电荷采样点为 \(z_i=z_{\min}+i\Delta z\)，粒子位于 \(z_p=z_{10}+0.25\Delta z\)。

**线性形状 `1`。** 粒子离第 10 个点近，那个点就分到更多电荷。若粒子位于 \(i\) 和 \(i+1\) 之间，记 \(f=(z_p-z_i)/\Delta z\)，两个权重分别为 \(1-f\) 和 \(f\)。

**二次形状 `2`。** 以最近的采样点 \(j\) 为中心，记 \(d=(z_p-z_j)/\Delta z\)，三个权重为

\[ W_{j-1}=\tfrac12(\tfrac12-d)^2,\qquad W_j=\tfrac34-d^2,\qquad W_{j+1}=\tfrac12(\tfrac12+d)^2. \]

这里 \(j=10\)、\(d=0.25\)。将粒子放在同一个位置，两个阶数的结果如下。 [warpx.readthedocs.io](https://warpx.readthedocs.io/en/26.09/_static/doxyhtml/_shape_factors_8_h_source.html?utm_source=chatgpt.com)

| 形状 | 第 9 点 | 第 10 点 | 第 11 点 | 权重之和 |
| ---- | ------- | -------- | -------- | -------- |
| 线性 | 0       | 0.75     | 0.25     | 1        |
| 二次 | 0.03125 | 0.68750  | 0.28125  | 1        |

每列乘上 \(Q_p\) 就得到分到该点的电荷。除以对应网格体积后得到电荷密度贡献。两种形状的总电荷一样，但二次形状的分布更宽，而且粒子移动时，单个网格点上的权重变化更平滑。如果该量存储在**单元中心**，WarpX 在算权重前还会把归一化坐标减去 \(1/2\)。因此同一粒子对节点量和单元中心量可以有不同的权重。 [warpx.readthedocs.io](https://warpx.readthedocs.io/en/26.09/_static/doxyhtml/_shape_factors_8_h_source.html?utm_source=chatgpt.com)

从数学上看，令 \(S_0(u)\) 为宽度等于 1 的单位面积方窗，反复与这个方窗卷积便得到居中的 B 样条 \(S_p\)。WarpX 使用的权重可以写成

\[ W_i^{(p)}=S_p\!\left(\frac{z_p-z_i}{\Delta z}\right). \]

\(p\) 阶样条的完整支撑宽度是 \((p+1)\Delta z\)。例如，三次形状覆盖的连续区间以粒子为中心，左右各延伸 \(2\Delta z\)。这个宽度随网格间距变化，所以即使整个算例都用 `particle_shape = 3`，细网格上的权重分布在物理空间里也比粗网格上的窄。 