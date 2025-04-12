---
tags:
  - "#RL"
doc_type: 
aliases: 
finished: false
creation: 2025-04-07 10:39
---

Stochastic approximation(SA):
- SA 指代一大类随机迭代算法，用于求解寻根问退和优化问题
- 跟很多其他的寻根算法（例如基于梯度的算法）比较，SA的强大之处在于其不需要知道目标函数及其导数。

# Robbins-Monro algorithm
- RM是SA领域的探索工作.
- 著名的随机梯度下降算法是RM算法的一种特殊形式.
- It can be used tio analyze the mean estimation algorithms introduced in the beginning.
## Algorithm description
- 问题表述：假设我们想要求解下列等式：
$$
g(w)=0
$$
where $w=\mathbb{R}$ is the variable to be solved and $g:\mathbb{R}\to \mathbb{R}$ is a function.
很多问题都能转换为寻根问题.

## Illustrative examples
## Convergence analysis
在RM算法中，如果：
1. $0<c_{1}\le \nabla_{w}g(w) \le c_{2}$ for all $w$;
2. $\sum_{k=1}^{\infty}a_{k}=\infty$ and $\sum_{k=1}^{\infty}a_{k}^2<\infty$.
3. $\mathbb{E}[n_{k}|H_{k}]=0$ and $\mathbb{E}[n_{k}^2|H_{k}]<\infty$.
where $H_{k}=\{w_{k},w_{k-1},\dots\}$, then $w_{k}$ 依概率1收敛(w.p.1)到根$w^*$，满足$g(w^*)=0$.


## Application to mean estimation

## Stochastic Gradient Descent(SGD)
- SGD在机器学习（以及RL）领域广泛应用
- SGD是一种特殊的RM算法
- The mean estimation algorithm is a special SGD algorithm.
假设我们要求解下列优化问题：
$$
\min_{w}J(w)=\mathbb{E}[f(w,X)]
$$
- $w$是需要被优化的参数
- $X$是随机变量。期望与$X$相关
- $w$ and $X$既可以是常数也可以是向量。函数$f(\cdot)$是标量。
求解方法：
- 方法一： 梯度下降(gradient descent, GD)
$$
w_{k+1}=w_{k}-\alpha_{k}\nabla_{w}\mathbb{E}[f(w_{k},X)]=w_{k}-\alpha_{k}\mathbb{E}[\nabla_{w}f(w_{k},X)]
$$
> 缺点：期望值难以获得.
- 方法二：批量梯度下降(batch gradient descent, BGD)
$$
\mathbb{E}[\nabla_{w}f(w_{k},X)]\approx \frac{1}{n}\sum_{i=1}^n\nabla _{w}f(w_{k},X)
$$
$$
w_{k+1}=w_{k}-\alpha_{k} \frac{1}{n}\sum_{i=1}^n\nabla _{w}f(w_{k},X)
$$
- 方法三：随机梯度下降(Stochastic Gradient Descent, SGD)
$$
w_{k+1}=w_{k}-\alpha_{k}\nabla_{w}f(w_{k},x_{k})
$$
	- 跟GD比较：用随机梯度替代真实梯度
	- 跟BGD比较：let $n=1$.
### 证明SGD是一种特殊的RM算法
SGD的目标是最小化：
$$
J(w)=\mathbb{E}[f(w,X)]
$$
该问题可以转换为求根问题：
$$
\nabla_{w}J(w)=\mathbb{E}[\nabla_{w}f(w,X)]=0
$$
Let
$$
g(w)=\nabla_{w}J(w)=\mathbb{E}[\nabla_{w}f(w,X)]
$$
所以，SGD的目标就是求解$g(w)=0$.
What we can measure is
$$
\begin{array}{rl}
\tilde{g}(w,\eta)&=\nabla_{w}f(w,x) \\
&=\mathbb{E}[\nabla_{w}f(w,X)]+\nabla_{w}f(w,x)-\mathbb{E}[\nabla_{w}f(w,X)]
\end{array}
$$
Then, 用于求解$g(w)=0$的RM算法是：
$$
w_{k+1}=w_{k}-\alpha_{k}\tilde{g}(w_{k},\eta_{k})=w_{k}-\alpha_{k}\nabla_{w}f(w_{k},x_{k})
$$
- 这正是SGD算法.
- 因此，SGD是一种特殊的RM算法.

# BGD, MBGD, and SGD

# Summary
- Mean estimation: compute $\mathbb{E}[X]$ using $\{x_{k}\}$
$$
w_{k+1}=w_{k}-\frac{1}{k}(w_{k}-x_{k})
$$
- RM 算法：使用$\{\tilde{g}(w_{k},x_{k})\}$求解$g(w)=0$ 
$$
w_{k+1}=w_{k}-\alpha_{k}\tilde{g}(w_{k},\eta_{k})
$$
- SGD算法：使用$\{\nabla_{w}f(w_{k},x_{k})\}$最小化$J(w)=\mathbb{E}[f(w,X)]$
$$
w_{k+1}=w_{k}-\alpha_{k}\nabla_{w}f(w_{k},x_{k})
$$
