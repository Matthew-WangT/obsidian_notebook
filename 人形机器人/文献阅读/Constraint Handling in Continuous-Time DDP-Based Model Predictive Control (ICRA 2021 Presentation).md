# 非线性优化的约束
## 障碍函数
原始约束问题
$$
\left\{\begin{array}{l l}{{\operatorname*{min}\;\;f(z)}}\\ {{z\colon\;\;g_{i}(z)=0}}&{{\;\;\;\forall i=1,...,n_{e q}}}\\ {{h_{i}(z)\geq0}}&{{\;\;\;\forall i=1,...,n_{i n e q}}}\end{array}\right.
$$

Perturbed Unconstrained Problem
$$
\operatorname*{min}_{x}~f(z)+\sum_{i=1}^{n+\varepsilon}{\frac{\rho}{2}}\cdot||g_{i}||^{2}+\sum_{i=1}^{n+\varepsilon_{i}}-\mu\ln(h_{i}|)
$$
> Relaxed problem approaches original problem for large values of the penalty parameter and small values of the barrier parameter
$$
\begin{array}{l}{{{\cal H}\approx\nabla^{2}{\cal L}+\sum_{i=1}^{n e}\rho\nabla g_{i}\nabla g_{i}^{T}+\sum_{i=1}^{n o s t}\frac{\mu}{\hbar_{i}^{2}}\nabla h_{i}\nabla h_{i}\nabla h_{i}^{i}\mathbf{\nabla}}}\\ {{\qquad\qquad\qquad}}\end{array}
$$

这会导致Hessian矩阵的 #条件数 较大，导致收敛困难
## Quadratically Relaxed Log Barrier
![[🌟OCS2源码阅读#RelaxedBarrierPenalty(RBF)]]
- 将对数障碍函数与一个外部二次惩罚组合起来， 消除了可行区域边界处的奇点。
- Allow for infeasible iterates

可能会出现下面的问题：
1. Hessian矩阵病态(stiff barrier)
2. Tightened Constraints + Shifted Minimizer(conservative barrier)
3. Constraint Violation(overly relaxed barrier)
# Augmented-Lagrangian SLQ-MPC
- 添加惩罚项到拉格朗日函数->增广拉格朗日法
- Inner Loop：使用固定值的拉格朗日乘子和罚参数来最小化增广拉格朗日函数
- Outer Loop：更新拉格朗日乘子和罚参数
$$
\nu_{k+1}\gets \nabla c P|_{\nu_{k},c_{k+1}}
$$
## 拉格朗日惩罚项
拉格朗日惩罚项存在多种选择，其中最流行的是Powell-Hestenes-Rockafellar(PHR)方法
 - PHR
$$
P_{1}(h,\nu,\rho)=\sum_{i^{*}}^{n_{\mathrm{max}}}\frac{1}{2\rho}(\operatorname*{max}\{0,\nu_{i}-\rho h_{i}\}^{2}-\nu_{i}^{2}\}
$$
- Smooth PHR(这样可以保证二次可微)
$$
\begin{array}{r}{p_{3}(h,\nu,\rho)=\sum_{i=1}^{n_{ineq}}{\frac{\nu_{i}}{\rho}}\psi\left({\frac{\rho h_{i}}{\nu_{i}}}\right)}\end{array}
$$
拉格朗日乘子更新：
 - PHR
$$
\nu_{i_{k+1}}=\operatorname*{max}\left\{\nu_{i_{k}}-\alpha h_{i_{k+1}},\left(1-{\frac{\alpha}{\rho}}\right)\cdot\nu_{i_{k}}\right\}
$$
- Smooth PHR
$$
\nu_{i_{k+1}}=-\nu_{i_{k}}\psi^{\prime}\biggl(\frac{\alpha h_{i_{k+1}}}{\nu_{i_{k-}}}\biggr)
$$

# 框架 - 受约束SLQ-MPC
ocs2原始的约束处理方法：
- 状态、输入(x,u)等式约束：投影法
- 状态(x)约束：二次罚函数
- 状态、输入(x,u)不等式约束：松弛对数障碍函数
ocs2团队后面的改进：
- 状态、输入(x,u)等式约束：投影法保持不变
- 状态(x)约束：二次罚函数->增广拉格朗日法
- 状态、输入(x,u)不等式约束：松弛对数障碍函数->增广拉格朗日法

# refer 
https://www.youtube.com/watch?v=j3bygd5p4vY