





| 模块                             | 输入                                                     | 输出                                     | 常见选择                                           |
| -------------------------------- | -------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------- |
| **Field gather**，场插值         | 网格 \(\mathbf E,\mathbf B\)，粒子位置                   | 粒子位置处的 \(\mathbf E_p,\mathbf B_p\) | `algo.field_gathering`，配合 `algo.particle_shape` |
| **Particle pusher**，粒子推进    | 粒子位置、动量、局部场和 \(q/m\)                         | 更新后的位置与动量                       | `boris`、`vay`、`higuera`                          |
| **Current deposition**，电流沉积 | 粒子权重、电荷及推进信息                                 | 网格电流 \(\mathbf J\)                   | `esirkepov`、`direct` 等                           |
| **Field solver**，场求解         | 旧场、网格 \(\mathbf J\)，以及算法所需的 \(\rho\) 等数据 | 更新后的网格 \(\mathbf E,\mathbf B\)     | `yee`、`ckc`、`psatd`                              |
| **AMReX 基础设施**               | 网格布局和并行分配                                       | 分块数据、通信、粒子容器                 | `BoxArray`、`DistributionMapping`、`MultiFab`      |

这

![下载 (1)](./WarpX%E5%9F%BA%E6%9C%AC%E7%BB%93%E6%9E%84.assets/%E4%B8%8B%E8%BD%BD%20(1).png)