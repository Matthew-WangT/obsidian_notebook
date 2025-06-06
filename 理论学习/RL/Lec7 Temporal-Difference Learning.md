---
tags:
  - "#RL"
  - "#TD"
doc_type: 
aliases: 
finished: false
creation: 2025-04-12 20:46
---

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
#TD 算法在数学上是在求解给定策略$\pi$下的贝尔曼公式。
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
- 另一个调整是$v_{\pi}(s')$替换为该值的估计，因为我们无法事先知道他的值.
# TD learning of action value: Sarsa
- #TD 只能估计状态值
- Sarsa能够估计action value
目标：估计给定策略$\pi$下的action value.
假设我们有一些经验$\{(s_{t},a_{t},r_{t+1},s_{t+1},a_{t+1})\}_{t}$.
我们可以使用下列的Sarsa算法估计action value：
$$
q_{t+1}(s_{t},a_{t})=q_{t}(s_{t},a_{t})-\alpha_{t}(s_{t},a_{t})[q_{t}(s_{t},a_{t})-[r_{t+1}+\gamma q_{t}(s_{t+1},a_{t+1})]]
$$
$$
q_{t+1}(s,a)=q_{t}(s,a), \forall(s,a)\ne (s_{t},a_{t})
$$
where $t=0,1,2,\dots$
- $q_{t}(s_{t},a_{t})$是对$q_{\pi}(s_{t},a_{t})$的估计
- $\alpha(a_{t},s_{t})$是关于$(s_{t},a_{t})$的学习率
Q&A
Sarsa和TD算法的联系：是action-value版本的TD算法
Sarsa数学上在做什么？：Sarsa是求解下列问题的随机近似算法：
$$
q_{\pi}(s,a)=E[R+\gamma q_{\pi}(S',A')|s,a], \forall s,a.
$$
这是一种使用行为值表达的贝尔曼公式。
## n-step Sarsa
统一了Sarsa和MC算法

# Q-learning

$$
q_{t+1}(s_{t},a_{t})=q_{t}(s_{t},a_{t})-\alpha_{t}(s_{t},a_{t})[q_{t}(s_{t},a_{t})-[r_{t+1}+\gamma \max_{a\in \mathcal{A}} q_{t}(s_{t+1},a)]]
$$
$$
q_{t+1}(s,a)=q_{t}(s,a), \forall(s,a)\ne (s_{t},a_{t})
$$
where $t=0,1,2,\dots$
Q-learning和Sarsa的区别只在于TD target项：
- Q-learning的TD target是$r_{k+1}+\gamma \max_{a\in\mathcal{A}}q_{t}(s_{t+1},a)$
- Sarsa的是$r_{k+1}+\gamma q_{t}(s_{t+1},a_{t+1})$
Q-learning在数学上解决的是什么？
它是为了解决：
$$
q(s,a)=E[R_{t+1}+\gamma \max_{a}q(S_{t+1},a)|S_{t}=s,A_{t}=a],\forall s,a
$$
这是在求解贝尔曼最优方程。

## on-policy learning and off-policy learning
在TD学习任务中存在两类策略
- The `behavior policy` is used to generate experience samples
- The `target policy` is cosntantly updated toward an optimal policy, such kind of learning is called on-policy.
On-policy vs Off-policy
- 当 `behavior policy` 与 `target policy` 相同时，就是on-policy的learning
- 否则是off-policy
