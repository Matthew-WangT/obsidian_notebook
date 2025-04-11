# 回顾
1. 线搜索
2. 等式
3. kkt条件
# 今日
1. algorithms for constrained minimization
2. 增广拉格朗日方法
3. 二次规划
4. move on regulation line search
# 不等式约束线搜索
$$
\begin{align}
min_{x}f(x) \\
s.t. c(k)\le_{0}
\end{align}
$$
- KKT条件：
$$
\begin{align}
\nabla f-\left( \frac{ \partial l }{ \partial x }  \right)^T \lambda&=0  \\
c(x)&\le 0 \\
\lambda &\ge 0 \\
\lambda c(x)&=0
\end{align}
$$
# 优化算法
## 主动集方法（Active-Set Methods）
- Guess active/inactive constaints
- Solve equality constrained problem
- Used when U have a good heuristic for active set
## Barrier/Interior-Point
- Replace inequalities with barrier function in objective.
$$
\left.
\begin{align}
\min \quad f(x) \\
s.t. \quad c(x)\le 0
\end{align}
\right \}\Rightarrow 
\min_{x}f(x)-\sum_{i=1}^M \frac{1}{\rho}\log(-c_{i}(x))
$$
- Gold standard for convex problems
## Penalty（外部惩罚）
- Replace constraints with penalty term that penalizes violations:
$$
\left.
\begin{align}
\min \quad f(x) \\
s.t. \quad c(x)\le 0
\end{align}
\right \}\Rightarrow 
\min_{x}f(x)+ \frac{\rho}{2}[\max(0,c(x))]^2
$$
- Easy to implements
- Has issues with numerical ill conditions
- Can't achieve high-accuracy
点评：一般只有在将该项的惩罚值设置为**足够大**时才能work
## 增广拉格朗日法
- Add lagrange multiplier estimate to penalty method.
$$
\min_{x}\quad \underbrace{ f(x)+\tilde{\lambda}^Tc(x)+\frac{\rho}{2}[\max(0,c(x))]^2BB }_{ L_{p}(x,\tilde{\lambda}) \quad \text{“Augmented Lagrangian”}}
$$
- Update $\tilde{\lambda}$ by "offloading" penalty term into $\tilde{\lambda}$ at each i iteration:
$$
\frac{ \partial f }{ \partial x }+\tilde{\lambda}\frac{ \partial c }{ \partial x } +\rho c^T(x)\frac{ \partial c }{ \partial x } =\frac{ \partial f }{ \partial x } +[\underbrace{ \tilde{\lambda}+pc(x) }_{ \tilde{\lambda}\gets \tilde{\lambda} +pc(x)}]^T\frac{ \partial c }{ \partial x } =0
$$
- Repeat until convergence
$$
\begin{align}
1)&\min_{x}L_{p}(x,\tilde{\lambda}) \\
2)&\tilde{\lambda}\gets \max(0,\tilde{\lambda} +pc(x)) \\
3)&p\gets\alpha p
\end{align}
$$
- Fixes ill-conditioning of penalty method.
- Converages with finite $p$.
- Works well on non-convex problems
## Quadratic Problem
$$
\begin{align}
\min_{x} \frac{1}{2}x^TQx+q^Tx \\
s.t.\quad Ax\le 6 \\
cx=d
\end{align}
$$
- Super useful in control.
- Can be solved very fast(~kHz)