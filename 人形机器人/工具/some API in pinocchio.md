# Matrix6x Ag
获取质心动量矩阵
```cpp
// const PinocchioInterfaceTpl<SCALAR_T>& interface;
interface.getData().Ag
```
据GPT解答，线速度动量在前，角动量在后。

# translateForceSet
功能：将一个力集合（Fin）沿着一个向量（v3）平移，并将结果存储在另一个力集合（Fout）
$$
F_{\mathrm{out}}={\left[\begin{array}{l}{f_{\mathrm{out}}}\\ {m_{\mathrm{out}}}\end{array}\right]}={\left[\begin{array}{c}{f_{\mathrm{in}}}\\ {m_{\mathrm{in}}-v_{3}\times f_{\mathrm{in}}}\end{array}\right]}
$$
# dccrba
描述：根据当前的配置和速度向量计算质心动量矩阵（CMM）的时间导数，即$\dot{A}_{g}(q, \dot{q})$：
$$
\dot{h}=A_{g}\ddot{q}+\dot{A}_{g}(q,\dot{q})\dot{q}
$$
# ccrba
Des: Computes `the Centroidal Momentum Matrix`, `the Composite Ridig Body Inertia` as well as `the centroidal momenta` according to the current joint configuration and velocity.