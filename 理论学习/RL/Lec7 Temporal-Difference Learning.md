# motivating example
## Ex1
考虑简单的平均估计问题：计算
$$
w=\mathbb{E}[X]
$$
based on some i.i.d samples $\{x\}$ of $X$.
写为$g(w)=w-\mathbb{E}[X]$，那么可以转换为求根问题：
$$
g(w)=0
$$
由于我们只能获得$X$的采样$\{x\}$，噪声观测为：
$$
\tilde{g}(w,\eta)=w-x=(w-\mathbb{E}[X])+(\mathbb{E}[X]-x)=g(w)+\eta.
$$
那么，可以用RM算法求解：
$$
w_{k+1}=w_{k}-\alpha_{k}\tilde{g}(w_{k},\eta_{k})=w_{k}-\alpha_{k}(w_{k}-x_{k})
$$
## Ex2
计算$v(X)$的平均值
$$
w=E[v(X)]
$$
based on some i.i.d samples $\{x\}$ of $X$.
我们定义:
$$
g(w)=w-E[v(X)]
$$
$$
\tilde{g}(w,\eta)=w-v(x)=(w-E[v(X)])+(E[v(X)]-v(x))=g(w)+\eta
$$
RM算法来求解：
$$
w_{k+1}=w_{k}-\alpha_{k}\tilde{g}(w_{k},\eta_{k})=w_{k}-\alpha_{k}[w_{k}-v(x_{k})]
$$
## Ex3
计算
$$
w=E[R+\gamma v(x)]
$$
based on some i.i.d samples $\{x\}$ of $X$.
我们定义:
$$
g(w)=w-E[R+\gamma v(X)]
$$
$$
\tilde{g}(w,\eta)=w-[r+\gamma v(x)]=(w-E[R+\gamma v(X)])+(E[R+\gamma v(X)]-v(x))=g(w)+\eta
$$
RM算法来求解：
$$
w_{k+1}=w_{k}-\alpha_{k}\tilde{g}(w_{k},\eta_{k})=w_{k}-\alpha_{k}\{w_{k}-[r+\gamma v(x_{k})]\}
$$
## Quick Summary
- 上述三个问题逐步变得困难
- 都可以使用RM算法求解
- 事实上，TD算法也会有类似的表达式
# TD learning of state value
