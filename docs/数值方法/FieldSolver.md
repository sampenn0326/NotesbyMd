> PIC中的场求解器。









## Yee





























## CKC

CKC 是一种**显式、交错网格的有限差分时域方法（FDTD）**。它保留 Yee 方法的时空交错和蛙跳推进，在更新**磁场**时，把每个方向上的差分与其横向相邻位置的差分做加权。这一改动调整了网格对不同方向、不同波长的电磁波的传播速度，也放宽了真空场推进的 CFL 限制。在合适的网格和时间步下，**沿坐标轴传播的真空平面波可以具有精确的离散色散关系**。

（名称中的 CK 指 Cole–Karkkainen，最后的 C 指 Cowan 系数。Cole 和 Karkkainen 的工作建立了扩展差分模板的思路，Cowan 等人研究了非立方网格上如何选择系数和控制传播误差。WarpX 将其实现称为 `ckc`。）

**WarpX 的 RZ 几何不支持 CKC。** 

```
algo.maxwell_solver = ckc
```

















# 三、PSATD

WarpX 的标准 PSATD 可以分成三层来理解。**空间上，把 Maxwell 方程变成每个波数各自的方程。时间上，给定一步内的电流模型，把这些方程解析积分。PIC 循环中，用粒子从旧位置到新位置的运动来提供这一步的电流。** 

采用 **SI 单位、笛卡尔网格、标准显式 PSATD**，以单层、无子循环、一步内电流恒定为例，可以对基本原理进行说明。

## 3.1 连续理论：Maxwell 方程加粒子运动

连续 Maxwell 方程写成


$$
\begin{aligned} \frac{\partial\mathbf E}{\partial t} &=c^2\nabla\times\mathbf B-\frac{\mathbf J}{\epsilon_0}, & \frac{\partial\mathbf B}{\partial t} &=-\nabla\times\mathbf E,\\[2pt] \nabla\cdot\mathbf E&=\frac{\rho}{\epsilon_0}, & \nabla\cdot\mathbf B&=0  \end{aligned}
$$


粒子遵循相对论 Lorentz 力方程


$$
\frac{d\mathbf x_p}{dt}=\mathbf v_p,\qquad \frac{d\mathbf p_p}{dt} =q_p\big[\mathbf E(\mathbf x_p,t) +\mathbf v_p\times\mathbf B(\mathbf x_p,t)\big], \qquad \mathbf p_p=\gamma_p m_p\mathbf v_p
$$


两部分通过 \(\rho,\mathbf J\) 耦合起来。场决定粒子的运动，粒子的分布和运动又决定电荷密度与电流密度。连续系统还满足


$$
\frac{\partial\rho}{\partial t}+\nabla\cdot\mathbf J=0 
$$


这一条对离散实现很重要。对 Ampère 方程取散度可得


$$
\frac{\partial}{\partial t} \left(\nabla\cdot\mathbf E-\frac{\rho}{\epsilon_0}\right) =-\frac{1}{\epsilon_0} \left(\nabla\cdot\mathbf J+\frac{\partial\rho}{\partial t}\right)=0 
$$


所以只要初始场满足 Gauss 定律，且后续的电荷、电流满足同一个连续性方程，Maxwell 推进就会保持 Gauss 定律。离散 PSATD 要保留的正是这个关系。

## 3.2 对空间做傅里叶变换

采用 \(e^{i\mathbf k\cdot\mathbf x}\) 的傅里叶展开，对每个空间模式有 $\nabla\longrightarrow i\mathbf k$ 。在离散网格上，记 \(\mathbf K=\mathbf k_{\rm eff}(\mathbf k)\) 为**谱求导实际使用的波矢**。无限阶时 \(\mathbf K=\mathbf k\)，有限阶时两者的差别由空间离散决定。于是每个模式满足

\[ \begin{aligned} \frac{d\widehat{\mathbf E}}{dt} &=ic^2\mathbf K\times\widehat{\mathbf B} -\frac{\widehat{\mathbf J}}{\epsilon_0},\\ \frac{d\widehat{\mathbf B}}{dt} &=-i\mathbf K\times\widehat{\mathbf E}. \end{aligned} \]

这里的 FFT 给出的是网格数据的空间谱。对长度 \(L=N\Delta x\) 的一维周期网格，FFT 模式仍是 \(k_m=2\pi m/L\)。\(\mathbf K\) 出现在**更新方程的求导算子**里，FFT 模式本身仍由 \(\mathbf k\) 标记。[warpx.readthedocs.io](https://warpx.readthedocs.io/en/24.05/theory/pic.html?utm_source=chatgpt.com)

以 \(z\) 方向的二阶导数离散为例，代入一个傅里叶模式就能看到区别：

| 空间求导格式                         | 导数的 Fourier 符号                       |
| ------------------------------------ | ----------------------------------------- |
| 同位网格二阶中心差分                 | \(iK_z=i\sin(k_z\Delta z)/\Delta z\)      |
| 交错网格二阶差分，以输出点为相位参考 | \(iK_z=i\,2\sin(k_z\Delta z/2)/\Delta z\) |
| 无限阶谱导数                         | \(iK_z=ik_z\)                             |

高阶有限阶 PSATD 使用更高阶的修正波数，使 \(K_z\) 在更宽的波数范围内接近 \(k_z\)。WarpX 的 `psatd.nox/noy/noz` 控制的是这一部分的**空间阶数**。场分量若在空间上交错半格，做谱更新时还要对齐各分量的相位参考。空间交错和下面讨论的时间交错是两回事。[warpx.readthedocs.io](https://warpx.readthedocs.io/en/23.10/_static/doxyhtml/namespacestencil.html?utm_source=chatgpt.com)

## 3. 一个时间步如何解析积分

设时间步从 \(t^n\) 到 \(t^{n+1}=t^n+\Delta t\)。标准格式在该步内采用

\[ \widehat{\mathbf J}(t)=\widehat{\mathbf J}^{\,n+1/2}. \]

这里的 \(n+1/2\) 表示**这一时间区间的电流**。在 PIC 中它由粒子这一步的运动沉积得到，可以理解为该步的等效电流。

对于 \(\mathbf K\ne0\)，把任意矢量分解成平行和垂直于 \(\mathbf K\) 的两部分：

\[ \widehat{\mathbf A}_L =\frac{\mathbf K(\mathbf K\cdot\widehat{\mathbf A})}{K^2}, \qquad \widehat{\mathbf A}_T =\widehat{\mathbf A}-\widehat{\mathbf A}_L, \qquad K=|\mathbf K| . \]

### 横向部分负责电磁波传播

在一步内 \(\partial_t\widehat{\mathbf J}=0\)，因此对 Ampère 方程再求一次时间导数，有

\[ \frac{d^2\widehat{\mathbf E}_T}{dt^2} =-c^2K^2\widehat{\mathbf E}_T. \]

横向电流通过这一步开始时的斜率进入解：

\[ \left.\frac{d\widehat{\mathbf E}_T}{dt}\right|_{t^n} =ic^2\mathbf K\times\widehat{\mathbf B}^{\,n} -\frac{\widehat{\mathbf J}_T^{\,n+1/2}}{\epsilon_0}. \]

令 \(\Omega=cK\)、\(C=\cos(\Omega\Delta t)\)、\(S=\sin(\Omega\Delta t)\)，谐振子的解析解直接给出

\[ \boxed{ \widehat{\mathbf E}^{\,n+1}_T =C\widehat{\mathbf E}^{\,n}_T +\frac{S}{\Omega} \left( ic^2\mathbf K\times\widehat{\mathbf B}^{\,n} -\frac{\widehat{\mathbf J}^{\,n+1/2}_T}{\epsilon_0} \right) . } \]

再把步内的 \(\widehat{\mathbf E}_T(t)\) 代回 Faraday 方程并积分，得到

\[ \boxed{ \widehat{\mathbf B}^{\,n+1} =C\widehat{\mathbf B}^{\,n} -i\frac{S}{\Omega}\mathbf K\times\widehat{\mathbf E}^{\,n} +i\frac{1-C}{\epsilon_0\Omega^2} \mathbf K\times\widehat{\mathbf J}^{\,n+1/2} . } \]

磁场式采用满足 \(\mathbf K\cdot\widehat{\mathbf B}^{\,n}=0\) 的初始场。两条式子都使用已知的 \(n\) 层场和同一份半步电流，所以可以直接计算 \(n+1\) 层电磁场。这里“解析推进”的具体含义就是：**对给定的空间离散和步内电流模型，直接用正弦、余弦积分一整步。** [warpx.readthedocs.io](https://warpx.readthedocs.io/en/24.05/theory/pic.html?utm_source=chatgpt.com)

### 纵向部分由电流或电荷决定

旋度项在 \(\mathbf K\) 方向上的投影为零。因此纵向电场满足

\[ \frac{d\widehat{\mathbf E}_L}{dt} =-\frac{\widehat{\mathbf J}_L}{\epsilon_0}, \qquad \boxed{ \widehat{\mathbf E}^{\,n+1}_L =\widehat{\mathbf E}^{\,n}_L -\frac{\Delta t}{\epsilon_0} \widehat{\mathbf J}^{\,n+1/2}_L. } \]

把横向和纵向相加，就得到一种只显式使用电流的电场更新式。另一种写法在电场更新式中显式使用 \(\widehat\rho^n,\widehat\rho^{n+1}\)，对应 WarpX 的 `psatd.update_with_rho`。当初始场满足 Gauss 定律、源项满足离散连续性时，纵向电场也可以直接写成

\[ \widehat{\mathbf E}^{\,n+1}_L =-\frac{i\mathbf K}{\epsilon_0 K^2}\widehat\rho^{\,n+1}. \]

因此，含 \(\rho\) 的更新公式可以用这个**横向传播、纵向由电荷约束**的分解来理解。对于 \(\mathbf K=0\) 的模式，直接回到方程取极限，得到 \(\widehat{\mathbf B}^{\,n+1}=\widehat{\mathbf B}^{\,n}\) 和 \(\widehat{\mathbf E}^{\,n+1}=\widehat{\mathbf E}^{\,n}-\Delta t\,\widehat{\mathbf J}^{\,n+1/2}/\epsilon_0\)。[WarpX documentation](https://warpx.readthedocs.io/en/20.10/running_cpp/parameters.html?utm_source=chatgpt.com)

## 4. 怎么嵌入 WarpX 的 PIC 循环

对这里的标准显式流程，步开始时可以把已知状态写成

\[ \boxed{\mathbf E^n,\quad \mathbf B^n,\quad \mathbf x_p^n,\quad \mathbf p_p^{\,n-1/2}.} \]

注意，**这里 \(\mathbf E,\mathbf B\) 都在整数时间层，粒子动量在半整数时间层**。一个完整的步可以按下面的依赖顺序理解。实际代码还会插入边界处理、保护单元交换和粒子跨盒重分配等操作。[warpx.readthedocs.io](https://warpx.readthedocs.io/en/24.05/theory/pic.html?utm_source=chatgpt.com)

| 顺序          | 动作                                                         | 得到什么                                                     |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1. 场插值     | 把网格上的 \(\mathbf E^n,\mathbf B^n\) 插值到 \(\mathbf x_p^n\) | 粒子位置处的场                                               |
| 2. 粒子推进   | 用这些场将 \(\mathbf p_p^{n-1/2}\) 推到 \(\mathbf p_p^{n+1/2}\)，再推进位置 | \(\mathbf x_p^{n+1}=\mathbf x_p^n+\Delta t\,\mathbf v_p^{n+1/2}\) |
| 3. 源项沉积   | 根据这一步的粒子运动沉积电流。需要电荷时，在相应端点沉积电荷 | \(\mathbf J^{n+1/2}\)，以及所需的 \(\rho^n,\rho^{n+1}\)      |
| 4. 谱空间推进 | 同步网格源项，正变换场和所需源项。启用谱电流修正时先修正电流，随后应用 PSATD 更新公式 | \(\widehat{\mathbf E}^{n+1},\widehat{\mathbf B}^{n+1}\)      |
| 5. 回到实空间 | 逆变换并完成场的边界处理                                     | 下一步可插值的 \(\mathbf E^{n+1},\mathbf B^{n+1}\)           |

第 2、3 步在概念上可以拆开，实际实现可以在同一粒子遍历中推进和沉积。这里也能看出为什么它是**显式**的：粒子只用已知的 \(n\) 层场推进，得到本步电流后才求 \(n+1\) 层场。场和粒子之间无需为这一步求联立迭代解。[WarpX 24.08 documentation](https://warpx.readthedocs.io/en/24.08/developers/repo_organization.html?utm_source=chatgpt.com)

### 为什么有时要做电流修正

PSATD 的场推进使用 \(i\mathbf K\) 作为散度算子，因此与它相容的离散连续性方程是

\[ \frac{\widehat\rho^{\,n+1}-\widehat\rho^{\,n}}{\Delta t} +i\mathbf K\cdot\widehat{\mathbf J}^{\,n+1/2}=0. \]

若沉积得到的电流与这个谱散度有残差，标准谱电流修正可以写成

\[ \widehat{\mathbf J}_{\rm corr} = \widehat{\mathbf J} -\frac{\mathbf K}{K^2} \left[ \mathbf K\cdot\widehat{\mathbf J} -i\frac{\widehat\rho^{\,n+1}-\widehat\rho^{\,n}}{\Delta t} \right],\qquad \mathbf K\ne0 . \]

因为修正量平行于 \(\mathbf K\)，它只改纵向电流，横向电流维持原值。代回离散连续性方程，残差恰好消失。**这解释了为什么即使电场更新式写成只含 \(\mathbf J\)，启用电流修正的计算仍可能需要 \(\rho^n,\rho^{n+1}\)。** 电荷此时进入的是电流修正那一步。[WarpX 26.11 documentation](https://warpx.readthedocs.io/en/26.11/usage/parameters.html?utm_source=chatgpt.com)

## 5. 用一个一维真空模式看清数值色散

沿 \(+z\) 传播的模式取 \(E_x\) 和 \(B_y=E_x/c\)，且 \(\mathbf J=0\)。把它代入横向更新式，在 \(K_z>0\) 时就有

\[ \widehat E_x^{\,n+1} =\big[\cos(cK_z\Delta t)-i\sin(cK_z\Delta t)\big]\widehat E_x^n =e^{-icK_z\Delta t}\widehat E_x^n. \]

所以**每一步的传播相位就是 \(cK_z\Delta t\)**。这给出两个直接结论：

- **无限阶 PSATD** 中 \(K_z=k_z\)，已解析的真空模式按物理色散关系 \(\omega=ck_z\) 传播。
- **有限阶 PSATD** 中 \(K_z\) 由空间离散给定。时间推进准确积分的是这个离散模式，所以仍可能有相速度和群速度误差。理想真空模式的推进因子模长始终为 1，因此场推进本身没有 Yee 型 CFL 稳定性上限。实际 PIC 的步长仍需解析粒子和源项的变化。[warpx.readthedocs.io](https://warpx.readthedocs.io/en/24.05/theory/pic.html?utm_source=chatgpt.com)

WarpX 的多盒运行还多了一层**空间分块**。常见做法是在带保护单元的盒子上做局部 FFT，盒子之间靠保护单元交换场和源项。周期单盒可以用 `psatd.periodic_single_box_fft = 1` 做全域 FFT，并可结合 `inf` 空间阶数作为理想谱推进的对照。因此，分析实际传播误差时要看两处：**\(K(k)\) 决定盒内模式的传播相位，局部 FFT 和保护单元决定多盒结果对全域谱解的逼近程度。** [WarpX 26.11 documentation](https://warpx.readthedocs.io/en/26.11/usage/parameters.html?utm_source=chatgpt.com)























