# data
refer:[pinocchio: DataTpl](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/master/doxygen-html/structpinocchio_1_1DataTpl.html#a261c90e67030338171ff9d1cc2fe2188)

- `Ag`: Centroidal Momentum Matrix.linear在前
- `dAg`: Centroidal Momentum Matrix Time Variation.
- `dhg`: Centroidal momentum time derivative.
- `g`: Vector of generalized gravity (dim model.nv).
- `hg`: Centroidal momentum quantity.
- `Ig`: Centroidal Composite Rigid Body Inertia.$h_{G}=I_{G}v_{mean}$.[[⛳动力学#人形机器人的平均空间速度]]
- `J`: Jacobian of joint placements.
- `Jcom`: Jacobian of center of mass.$v_{CoM}=J_{CoM}\dot{q}$
- `nle`: Vector of Non Linear Effects (dim model.nv). It corresponds to concatenation of the Coriolis, centrifugal and gravitational effects.对于多刚体动力学$M \ddot{q}+b(q, \dot{q})=\tau$，nle对应$b$项。
- `com`: 子树的质心。所以$com[0]$代表整个机器人的质心。
- `dFda`: 力相对于关节加速度的变化。
- `dHdq`: 空间动量相对于关节构型的变化。
- `oMf`: 一个向量，其中包含了所有这些操作框架相对于世界坐标系的绝对位置和方向


# 安装&&源码构建
https://stack-of-tasks.github.io/pinocchio/download.html

