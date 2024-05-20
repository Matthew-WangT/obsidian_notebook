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
\begin{array}{l}{{{\cal H}\approx\nabla^{2}{\cal Z}+\sum_{i=1}^{n e}\rho\nabla g_{i}\nabla g_{i}^{T}+\sum_{i=1}^{n o s t}\frac{\mu}{\hbar_{i}^{2}}\nabla h_{i}\nabla h_{i}\nabla h_{i}^{i}\mathbf{\nabla}}}\\ {{\qquad\qquad\qquad}}\end{array}
$$

这会导致Hessian矩阵的 #条件数 较大，导致收敛困难
## Quadratically Relaxed Log Barrier
- 将对书障碍函数与一个外部二次惩罚组合起来， 消除了可行区域边界处的奇点。
- 






# refer 
https://www.youtube.com/watch?v=j3bygd5p4vY