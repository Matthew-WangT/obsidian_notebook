# 回顾
- Root Finding
- Newton‘s Method
- Minimization
- Regularization
# 内容
- Line Search
- Constrained Minimization
# Line Search
- Often $\Delta x$ step from Newton is too big and overshots the minimum
- To fix this, check $f(x+\Delta x)$ and "bach track" until we get a “good” reduction
- Many strategies exist
- A simple and effective one is "Armijo rule"
	- $\alpha=1\in$ "step length"
	- while $f(x+\alpha\Delta x)>f(x)+b\alpha\nabla f(x)^T\Delta x$. where $b$ is tolerance, $\alpha\nabla f(x)^T\Delta x$ is “expected reduction from gradient”
		- $\alpha \gets c\alpha$. where $c<1$ is a scalar.
	- end
- Intuition:
	- Make sure step agree with linearization within sometolerance.
- Typical Values:
	- $c=1/2,b=10^{-4}\sim0.1$
- Take Away Messages
	- newton with simple + cheap modifications ("globalization strategies") is extremely effective at finding local minima
# Equality Constraints
$$
\begin{aligned} \min_{x}f(x),f(x):\mathbb{R}^n\to\mathbb{R}\\
s.t. c(x)=0, c(x):\mathbb{R}^n\to\mathbb{R}^m
\end{aligned}
$$
- 一阶必要条件：
	- Need $\nabla f(x)=0$ in free directions.
	- Need $c(x)=0$.
- Any non-zero component of $\nabla f$ must be in normal to the constraint surface/manifold.
	- $\nabla f+\lambda\nabla c=0$ for some $\lambda \in \mathbb{R}$, where $\lambda$ called "Lagrange multiplier" or "Dual variable"
- In general:
	- $\frac{\partial f}{\partial x}+\lambda^T\frac{\partial c}{\partial x}=0,\lambda \in\mathbb{R}^m$
-  Based on this gradient condition, we define:
	- $L(x,\lambda)=f(x)+\lambda^Tc(x)$
- Such that:
$$
	KKT~Condition
	\left\{\begin{aligned}
	\nabla_xL(x, \lambda)=\nabla f+(\frac{\partial c}{\partial x})^T\lambda\\
	\nabla_{\lambda}L(x, \lambda)=c(x)=0
	\end{aligned}\right.$$
- We can solve this with Newton:
	- $\nabla_xL(x+\Delta x,\lambda+\Delta \lambda)\approx \nabla_xL(x,\lambda)+\frac{\partial^2L}{\partial x^2}\Delta x+\frac{\partial^2L}{\partial x\partial \lambda}\Delta \lambda=\nabla_xL(x,\lambda)+\frac{\partial^2L}{\partial x^2}\Delta x+(\frac{\partial c}{\partial x})^T\Delta \lambda=0$
	- $\nabla_{\lambda}L(x+\Delta x,\lambda)\approx c(x)+\frac{\partial c}{\partial x}\Delta x=0$
	- then, we get
		- $$\left[ \begin{matrix}
\frac{\partial^2L}{\partial x^2}&(\frac{\partial c}{\partial x})^T\\
\frac{\partial c}{\partial x}&0
\end{matrix}\right]
\left[ \begin{matrix}\Delta x\\\Delta\lambda\end{matrix}\right]=
\left[ \begin{matrix}\nabla_xL(x, \lambda)\\-c(x)\end{matrix}\right]$$
	- $x\gets x+\Delta x,\lambda\gets \lambda+\Delta \lambda$
	- 优缺点：
		- 理论上收敛更快
		- 计算耗时
		- 保留了二阶项，可能会往错误方向迭代
- 高斯牛顿法：
	- $\frac{\partial^2 L}{\partial x^2}=\nabla^2f+\frac{\partial}{\partial x}\left[(\frac{\partial c}{\partial x})^T\lambda\right]$, we often drop the $2^{nd}$ "constraint curvature",  called "Gauss-Newton"
	- 优缺点：
		- 计算cheap
		- 在非线性约束下更Robust
		- 收敛速度较慢
- Example:
	- Start at [-1,-1],[-3,2], Newton gets stuck, Gauss-Newton doesn't.
- Take away Message:
	- May still need to regularize $\frac{\partial^2L}{\partial x^2}$ in Newton, even if $\nabla^2 f>0$
	- 高斯牛顿法在实践中常用。
# Inequality Constraints(不等式约束)
$$\begin{aligned}\min_x f(x)\\
s.t. ~ c(x)\ge 0
\end{aligned}$$
- We'll just look at inequalities for now
- In general, these method are combined with the previous constraints.
- 一阶必要条件：
	- Need $\nabla f=0$ in free directions.
	- Need $c(x)\ge0$.
- KKT condition
	- $\nabla f-(\frac{\partial c}{\partial x})^T=0\gets$"stationarity"
	- $c(x)\ge0\gets$"primal feasibility"
	- $\lambda \ge0\gets$"dual feasibility"
	- $\lambda^Tc(x)=0\gets$"complementarity"
- Intuition:
	- If constraint is "active"($c(x)=0\to \lambda>0$)
	- If constraint is "inactive"($c(x)>0\to \lambda>0$)
	- Complementarity encodes "on/off" switching
- Algorithms:
	- Much harder than equility case.
	- Can't directly apply Newton to KKT.
	- Many options trade offs
- Active-Set
	- Have some way of guessing active/inactive constraints
	- fast solve an equality-constrained problem
	- Very fast if you can guess well.
	- Very bad otherwise.
- Barrier/Interior Point
	- Replace inequalities with "barrier function" in objective  flot goes to infinity aat constraint boundary
	- $\min f(x)$
	- Gold standard for small~medium convex problems
	- Require lots of tricks/hacks for non-convex problems
- Penalty
	- Replace inequality with objective term to penalize violations:
	- $\left.\begin{aligned}\min_x f(x)\\s.t.c(x)\ge0 \end{aligned}\right\}\to \min_x f(x)+\frac{p}{z}\left[min(0,c(x))\right]^2$
	- Easy to implement.
	- Has issues with numerical ill-condition.
	- Difficult to achieve high accuracy.