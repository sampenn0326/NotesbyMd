

# 一、基本原理

WarpX 的网格细化（Mesh Refinement，MR）是在**覆盖整个计算域的粗网格上，叠加一个或多个局部细网格**。粗层和细层都推进电磁场。粒子根据所在位置，选择在哪一层沉积电荷、电流，以及从哪一层取场。WarpX 的电磁细化还有一个关键步骤：用粗、细两套局部场解构造细区的取场结果，使细区粒子既感受到局域的高分辨率响应，也感受到细区外传来的场。

## 1.1 细化之后计算域里的网格分层

假设整个域的粗网格为 \(128\times512\)，细化区域覆盖粗网格中的 \(64\times128\) 个单元，两个方向的细化比都是 2。



$$
\Delta x_1=\frac{\Delta x_0}{2},\qquad \Delta z_1=\frac{\Delta z_0}{2}
$$



细化区域内每个粗单元对应 \(2\times2=4\) 个细单元。整个 \(128\times512\) 的 Level 0 仍然存在，并且继续求场，包括被 Level 1 覆盖的部分。 单层细化时，可以把参与电磁算法的场分成下面四种。 [WarpX 26.09 documentation](https://warpx.readthedocs.io/en/26.09/usage/parameters.html)

| 记号  | 存放位置                                | 分辨率 | 用途                                                   |
| ----- | --------------------------------------- | ------ | ------------------------------------------------------ |
| \(s\) | 父层主网格 \(L_0\) 中与细化区重叠的部分 | 粗     | 提供包含全域源贡献的父层场                             |
| \(r\) | Level 1 的 fine patch                   | 细     | 求解细化区域贡献的细分辨率场                           |
| \(c\) | Level 1 对应的 coarse patch             | 粗     | 求解同一区域贡献的粗分辨率场                           |
| \(a\) | Level 1 的 auxiliary field              | 细     | **组合**父层场、局部粗场和局部细场，供细层内部粒子取场 |

其中值得注意的是 \(s\) 和 \(c\) ：两者覆盖近似相同的物理范围，网格间距也相同，但求解问题不同。\(s\) 是**全域粗解的一部分**，能包含从远处传播过来的波。\(c\) 是**局部粗解**，有自己的局部边界，负责估计细化区域的源在粗分辨率下产生了多少场。

还有一个常见混淆。一个 refinement patch 可以被 AMReX 切成多个 **box**，交给多个 MPI rank。两个相邻 Level 1 box 的接缝仍然是同分辨率接缝，主要涉及 guard cell 交换和共享节点同步。**Level 1 覆盖区的外缘**才是粗细层接口。把 `amr.max_grid_size` 改小会改变 box 划分和并行通信，细网格间距由 refinement ratio 决定。 [WarpX 26.09 documentation](https://warpx.readthedocs.io/en/26.09/usage/parameters.html)

## 1.2 为什么细化区域需要额外的粗场

WarpX 的电磁网格加密在 Level 1（以及所有大于 0 的加密层）额外维护一套**粗场（Coarse Patch，后缀 `_cp`）**，根本原因在于它采用了基于麦克斯韦方程线性叠加原理的**替换法（Substitution Method）**，用以彻底避免传统双向耦合网格在粗细交界面产生的**虚假电磁波反射**和**虚假自作用力（spurious self-forces）**。   

### 1.2.1 物理与数学原理：为什么必须有 `_cp`

在传统的电磁 PIC 网格加密中，粗细网格在交界面直接交换边界条件。由于粗、细网格的数值色散关系不同，电磁波穿过交界面时会发生严重的非物理反射，粒子靠近交界面时也会受到虚假自作用力。   

WarpX 采取的策略是**解耦各层求解器，并用 PML（完美匹配层）包裹加密区边界**：   

- **Level 0（父层）** 求解的是**全局所有粒子**（Level 1 内部 + 外部）产生的粗分辨率电磁场。
- **Level 1 细网格（`_fp`）** 只求解 **Level 1 内部粒子** 产生的高分辨率电磁场，其边界由 PML 吸收，外部的波不会直接传进来。   

此时面临一个问题：Level 1 内部的粒子需要感受到**总电磁场 = 内部源的高精度场 + 外部源传进来的场**。为了从 Level 0 的全局场中“剥离”出纯粹的**外部源场**，就必须减掉“由 Level 1 内部源在粗网格上产生的那部分场”——这就是额外维护的 **Level 1 粗场（`_cp`）**。   

最终，Level 1 上供粒子使用的总场（存于辅助网格 `_aux`）通过以下公式合成


$$
F_1^{\text{aux}} = F_1^{\text{fp}} + \mathcal{I}\left[ F_0^{\text{aux}} - F_1^{\text{cp}} \right]
$$


- $F_0^{\text{aux}}$：Level 0 的总场（内部源粗解 + 外部源粗解）。
- $F_1^{\text{cp}}$：Level 1 粗场补丁，**分辨率与 Level 0 完全相同**，物理范围仅限于 Level 1 区域，只包含**内部源粗解**。
- $F_0^{\text{aux}} - F_1^{\text{cp}}$：同分辨率直接相减，内部源的粗解被精确抵消，剩下的就是**纯粹的外部源场**。
- $\mathcal{I}[\cdot]$：粗到细的插值算子，将外部源场插值到 Level 1 的细网格上。
- $F_1^{\text{fp}}$：Level 1 细网格求解的**内部源高精度场**。

### 1.2.2 结合 WarpX 具体实现过程

在 WarpX 代码中，Level 0 只需要细场（即自身分辨率的 `_fp`）和辅助场（`_aux`），而 Level 1 及以上每一层都会在 `MultiFabRegister` 中额外分配 `_cp` 字段。一个典型时间步的执行流程如下：   

#### 1. 场数据结构分配（以 Level 1 为例）

- **Fine Patch (`_fp`)**：`Efield_fp`, `Bfield_fp`, `current_fp`, `rho_fp`（细分辨率，覆盖 Level 1 区域）。
- **Coarse Patch (`_cp`)**：`Efield_cp`, `Bfield_cp`, `current_cp`, `rho_cp`（与 Level 0 同分辨率，覆盖 Level 1 区域）。
- **Auxiliary Grid (`_aux`)**：`Efield_aux`, `Bfield_aux`（细分辨率，仅存电磁场，专门用于粒子场收集）。

#### 2. 电流沉积与跨层传递（Deposition & Restriction）

1. Level 1 内的粒子将电流沉积到 `current_fp`（靠近加密区边缘 deposition buffer 内的粒子会直接沉积到 `current_buf` / `rho_buf`，避免边界截断误差）。
2. 将 `current_fp` 通过限制算子（插值）投影到同层的 `current_cp`。
3. 将 Level 1 的 `current_cp`（以及 buffer 电流）累加到父层 Level 0 的 `current_fp` 中。这样 Level 0 就拥有了全局完整的电流源。

#### 3. 独立推进麦克斯韦方程（`EvolveE` / `EvolveB`）

求解器在三个网格上**完全独立**地推进电磁场，互不干扰：

- **Level 0**：用全局电流推进 Level 0 的 `Efield_fp` 和 `Bfield_fp`。
- **Level 1 细场**：用 `current_fp` 推进 Level 1 的 `Efield_fp` 和 `Bfield_fp`，四周由 PML 吸收边界包裹。
- **Level 1 粗场**：用 `current_cp` 推进 Level 1 的 `Efield_cp` 和 `Bfield_cp`，四周**同样**由 PML 吸收边界包裹。   

#### 4. 合成辅助场（`UpdateAuxiliaryData`）   

调用 `WarpX::UpdateAuxiliaryDataSameType`（或 `UpdateAuxiliaryDataStagToNodal`）：   

1. 在粗网格分辨率下，计算 Level 0 对应子区域的场与 Level 1 `Efield_cp` / `Bfield_cp` 的差值。
2. 将差值插值到细网格，并与 `Efield_fp` / `Bfield_fp` 相加，结果写入 `Efield_aux` 和 `Bfield_aux`。

#### 5. 粒子场收集与推进（Gather & Push）   

- Level 1 内部绝大部分粒子直接从 `Efield_aux` 和 `Bfield_aux` 收集电磁场并推进。
- 靠近加密区边缘（gather buffer）的粒子，则从 `Efield_cax` / `Bfield_cax`（即 Level 0 辅助场的拷贝）收集场，进一步平滑过渡区、抑制虚假自作用力。

这种以“多算一套小范围粗场”为代价的设计，换取了**父层完全不受子层干扰**的特性：内部波在细网格和粗场补丁中各自被 PML 吸收，外部波只在同分辨率的粗网格上传播，从而在根本上消除了粗细网格交界面的波反射问题。 

## 1. 3 与其它模块/参数的兼容性

Yee 和 PSATD 与 MR 相关的参数差异

| 参数                                        | Yee                                                          | PSATD                                                        |
| ------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `warpx.do_subcycling`                       | 显式推进支持 `1`，要求一级细化且各方向细化比为 2。关闭时，各层共用时间步。 | 仅支持 `0`，各层共用时间步。                                 |
| `warpx.cfl` / `warpx.const_dt`              | 用 `cfl` 控制自动计算的时间步。开启 subcycling 后，各层按各自的网格间距确定时间步。也可用 `const_dt` 指定固定步长。 | 可用 `const_dt` 指定各层共用的固定步长。                     |
| `algo.current_deposition`                   | 默认采用 `esirkepov`。                                       | 标准 PSATD 默认采用 `direct`，也可显式选择 `esirkepov`。     |
| `psatd.current_correction`                  | 不适用。                                                     | 控制谱空间电流修正。标准 PSATD 使用 `direct` 沉积时通常默认开启。采用 Esirkepov 等电荷守恒沉积，或启用文档列出的散度清理设置时，默认行为会改变。 |
| `psatd.periodic_single_box_fft`             | 不适用。                                                     | `0` 使用包含保护单元的局部 FFT。`1` 仅适用于全域周期且只有一个网格块的情形。 |
| `psatd.nox` / `psatd.noz`                   | 不适用。                                                     | 控制各方向的谱求解阶数，26.09 默认均为 `16`。                |
| `psatd.nx_guard` / `psatd.nz_guard`         | 不适用。Yee 的保护单元由其数值模板和通信需求决定。           | 控制局部 FFT 的保护单元宽度。默认自动设定，文档给出的规则是交错网格取求解阶数的一半，同位网格取求解阶数。 |
| `amr.max_grid_size` / `amr.blocking_factor` | 控制网格块划分与对齐。                                       | 同样控制网格块划分与对齐。使用局部 FFT 时，网格块划分还决定 FFT 子域的布局。 |

其中最直接最切题的还是 `do_subcycing` 。WarpX 26.09 的 `warpx.do_subcycling = 1` 只支持 `amr.max_level = 1`，且每个模拟方向的空间细化比都必须是 2。 这里的 `max_level = 1` 表示有 Level 0 和 Level 1 两级网格。粗层走 1 个时间步，细层走 2 个半步。该功能还要求使用显式 FDTD 场求解器，例如 Yee、CKC 或 ECT。

这意味着如果选取 `amr.max_level = 2` ，只可能在空间分辨率上节省计算，而不能拉长时间步长， `dt` 此时必须将就最细的 `level` 。

此外还有一些两边共有、但容易和 PSATD guard cells 混淆的参数

- `warpx.n_current_deposition_buffer` 控制细化边缘多宽的区域内，粒子把电荷和电流沉积到粗层。默认自动取值，以容纳细网格上的粒子形状。
- `warpx.n_field_gather_buffer` 控制细化边缘多宽的区域内，粒子从粗层取场。默认比电流沉积缓冲带多一个细格。
- `warpx.pml_ncell`、`warpx.pml_delta` 控制 PML 的格数和吸收剖面参数。

这三类区域的用途不同：粒子缓冲带决定粒子与哪一层耦合，FFT guard cells 给局部谱推进提供邻域数据，PML 用来吸收波。

![Gemini_Generated_Image_1z6rhl1z6rhl1z6r](./AMR.assets/Gemini_Generated_Image_1z6rhl1z6rhl1z6r.jpg)

# 二、算例测试

## 2.1 平面CH靶的平面波加速

联合比较 MR 和 `Yee/PSATD` 求解器的搭配问题，理论上具有四种组合，但视细节参数可能有补充，比如 `subcycling` 是否开启，这在 `PSATD` 中是不支持的。





### 2.1.1 Setup

物理参数相同。

| 参数         | 数值                                  |
| ------------ | ------------------------------------- |
| 激光CP/波长  | $a_0 =100/ \lambda =1 \mu \mathrm{m}$ |
| 横/纵profile | 平面波/平台型 $ 1+8+1 T_0$            |
| CH混合靶厚度 | $100 \mathrm{nm}$                     |
| C/H密度      | $60 n_c /60n_c$                       |

数值参数，差异仅在mesh。

- 基准版本： $\Delta x =\Delta z = 5 \mathrm{nm}$ ；

- mesh level 1：全局 $\Delta x= \Delta z = 10 \mathrm{nm}$ ，mesh范围内细化为 $5 \mathrm{nm}$ 。

基准版本的高分辨率是考虑到足以分辨不稳定性。

![CH_mesh_geometry](./AMR.assets/CH_mesh_geometry.png)

### 2.2.2 基本结果

#### 运算成本比较

- mesh level 1：25 min 25s
- base：67 min 15 s

#### 基本能谱比较

![image-20261130122329433](./AMR.assets/image-20261130122329433.png)

#### 场和密度分布比较

初步比较

![image-20261130125756357](./AMR.assets/image-20261130125756357.png)

![image-20261130130115786](./AMR.assets/image-20261130130115786.png)

mesh是否影响物理，不能仅看场分布是否对不上，更重要的是模的差异。

横向密度演化：

![image-20261130130828258](./AMR.assets/image-20261130130828258.png)

空间FT

![image-20261130141911762](./AMR.assets/image-20261130141911762.png)

`mesh level = 1` 对于能谱影响较小，对于场分布、不稳定性会稍有改变。本案例中mesh区域占 $0.375$ ，而运算时间为全基准的 $\sim 0.373$ 。



### 2.2.3 场求解器比较

PSATD+MR和Yee+MR的比较。这两者由于求解器不同，其它模块也有连带差异，例如电荷沉积等等。

基本能谱比较

![image-20261130162139377](./AMR.assets/image-20261130162139377.png)

其中K95表示从零到能谱权重 $95 \%$ 分位置的动能。（注意并非截止能量的 $0.95$ 倍）

场和密度比较

![image-20261130162212609](./AMR.assets/image-20261130162212609.png)

![image-20261130162227610](./AMR.assets/image-20261130162227610.png)

















