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
TD算法在数学上是在求解给定策略$\pi$下的贝尔曼公式。
贝尔曼公式的新表达：
$\pi$的状态值定义为：
$$
v_{\pi}(s)=E[R+{\gamma}G|S=s], s\in S \tag{1}
$$
where $G$ is discounted return. 因此
$$
E[G|S=s]=\sum_{a}\pi(a|s) \sum_{s'}p(s'|s,a)v_{\pi}(s')=E[v_{\pi}(S')|S=s']
$$
这里的$S'$是下个状态，可以重写(1)为：
$$
v_{\pi}(s)=E[R+{\gamma}v_{\pi}(S')|S=s], s\in S \tag{2}
$$
公式$(2)$是贝尔曼公式的另一种表达。因此有时其也被称作贝尔曼期望公式，这是分析和设计TD算法的重要工具。
使用RM算法求解公式$(2)$:
定义：
$$
g(v(s))=v(s)-E[R+\gamma v_{\pi}(S')|s]
$$
那么，公式(2)就是$g(v(s))=0$.
Since we can only obtain the samples $r,r',R,S'$, the noisy observation we have is:
$$
\begin{array}{rl}
\tilde{g}(v(s))&=v(s)-[r+\gamma v_{\pi}(s')] \\
&=\{v(s)-E[R+\gamma v_{\pi}(s')]\}+\{E[R+\gamma v_{\pi}(s')-[r+\gamma v_{\pi}(s')]\}
\end{array}
$$
因此，求解$g(v(s))=0$的RM算法为：
$$
\begin{array}{rl}
v_{k+1}&=v_{k}-\alpha_{k}\tilde{g}(v_{k}(s)) \\
&=v_{k}-\alpha_{k}\left\{ v_{k}(s)-[r_{k}+\gamma v_{\pi}(s_{k}')] \right\},k=1,2,3,\dots \tag{3}
\end{array}
$$
where $v_{k}(s)$ is the estimate of $v_{\pi}(s)$ at the $k$-th step. $r_{k}$ and $s_{k}'$ are the samples of $R$ and $S'$ obtained at the $k$-th step.

公式$(3)$值得注意的两点假设：
- 我们必须有经验集$\{(s,r,s')\}$ for $k=1,2,3,\dots$
- 我们假设对于任意$s'$，$v_{\pi}(s')$都是已知的。
为了消除这两个假设，我们需要修改：
- 把$\{s,r,s'\}$转换为$\{s_{t},r_{t+1},s_{t+1}\}$，这样就能实现在一个episode里进行序列采样。
- 