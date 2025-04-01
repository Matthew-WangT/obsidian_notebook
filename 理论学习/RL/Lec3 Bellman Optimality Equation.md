In this lecture:
- 核心概念：optimal state value and `optimal policy`(RL的目的)
- 一个基础工具：the Bellman optimality equation(BOE)
# Motivating examples

# Definition of optimal policy
State value可以被用来评价是否一个策略是好还是坏：如果
$$
v_{\pi_{1}}(s)\ge v_{\pi_{2}}(s), \forall s\in \mathbf{S}
$$
那么$\pi_{1}$优于$\pi_{2}$。
定义：
- 如果对于所有的$s$和任意策略$\pi$都有$v_{\pi^*}(s)\ge v_{\pi}(s)$，那么策略$\pi^*$是最优的
这个定义引出一些问题：
- 最优策略是否存在？
- 最优策略是否唯一？
- 最有策略是非确定性的还是确定性的？
- 如何获得最有策略？
## BOE
### Intro
Bellman optimality equation(elementwise form):
$$
\begin{array}{rl}
v(s)&=\max_{\pi}\sum_{a}\pi(a|s)\left( \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v(s') \right), \forall s\in S  \\
&=\max_{\pi}\sum_{a}\pi(a|s)q(s,a),\forall s\in S
\end{array}
$$
Remarks:
- $p(r|s,a),p(s'|s,a)$ are known.
- $v(s),v(s')$ are unknown and to be calculated.
- Is $\pi(s)$ known or unknown?
对应的矩阵-向量形式为：
$$
v=\max_{\pi}(r_{\pi}+\gamma P_{\pi}v)
$$
where the elements corresponding to $s$ or $s'$ are
$$
[r_{\pi}]_{s}\triangleq\sum_{a}\pi(a|s)\sum_{r}p(r|s,a)r
$$
$$
[P_{\pi}]_{s,s'}=p(s'|s)\triangleq \sum_{a}\pi(a|s)p(s'|s,a)
$$
where $\max_{\pi}$ is performed elementwise.
### Maxmization on the right-hand side
#BOE is `tricky` yet `elegant`!
- Why elegant?它用一种优雅的方式描述了最有策略和最优状态值的关系。
- Why tricky?There is a maximization on the right-hand side, which may not be straightforward to see how to compute.
问题：
- 算法：如何求解？
- 存在性：等式是否有解？
- 唯一性：解是否唯一？
- 最优性：how is it related to optimal policy?
Fix $v'(s)$ first and solve $\pi$:
$$
\begin{array}{rl}
v(s)&=\max_{\pi}\sum_{a}\pi(a|s)\left( \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v(s') \right) \\
&=\max_{\pi}\sum_{a}\pi(a|s)q(s,a)
\end{array}
$$
> Exaple (How to solve $\max_{\pi}\sum_{a}\pi(a|s)q(s,a)$
	假设$q_{1},q_{2},q_{3}\in\mathbb{R}$已知。找到最优的$c_{1}^*,c_{2}^*,c_{3}^*$:
$$
\max_{c_{1},c_{2},c_{3}}c_{1}q_{1}+c_{2}q_{2}+c_{3}q_{3}
$$
	where $c_{1}+c_{2}+c_{3}=1$ and $c_{1},c_{2},c_{3}\ge 0$.
	假设$q_{3}\geq 1,q_{2}$.那么，最优解就是$c_{3}^*=1$, $c_{1}^*=c_{2}^*=0$. 这是因为对于任意的$c_{1}+c_{2}+c_{3}$，都有$q_{3}=(c_{1}+c_{2}+c_{3})q_{3}\ge c_{1}q_{1}+c_{2}q_{2}+c_{3}q_{3}$

受上述例子的启发，考虑到$\sum_{a}\pi(a|s)=1$，我们可以得到：
$$
\max_{\pi}\sum_{a}\pi(a|s)q(s,a)=\max_{a\in\mathcal{A}(s)}q(s,a)
$$
where the optimality is achieved when
$$
\pi(a|s)=\left\{ \begin{align}
&1 \ \ a=a^* \\
&0 \ \ a\neq a^*
\end{align}\right.
$$
where $a^*=\arg \max_{a}q(s,a)$.
### Rewrite as $v=f(v)$ 
The #BOE is $v=\max_{\pi}(r_{\pi}+\gamma P_{\pi}v)$. Let
$$
f(v):=\max_{\pi}(r_{\pi}+\gamma P_{\pi}v)
$$
Then, 贝尔曼最优公式变为：
$$
v=f(v)
$$
where
$$
[f(v)]_{s}=\max_{\pi}\sum_{a}\pi(a|s)q(s,a), \forall s\in S
$$
Next, how to solve the equation?
### Contraction mapping theorem
一些概念：
- 不动点：$x\in \mathcal{X}$ 是$f：X\to X$的一个不动点，如果：
$$
f(x)=x
$$
- 压缩映射（或压缩函数）：$f$ is a contraction mapping if
$$
\mid\mid f(x_{1})-f(x_{2}) \mid\mid \le\gamma\mid\mid x_{1}-x_{2}\mid\mid
$$
where $\gamma\in(0,1)$.
- $\gamma$ 必须严格小于1，这样很多极限例如$\gamma^k\to 0$ as $k\to 0$ hold.
- Here $\mid\mid \cdot \mid\mid$ can be any vector norm.
# Analyzing optimal policies
- 什么因素决定最优策略？
- 可以从 #BOE 中清晰看出：
$$
v(s)=\max_{\pi}\sum_{a}\pi(a|s)\left( \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v(s') \right)
$$
- 这里有三个因素：
	- Reward design: $r$
	- System model: $p(s'|s,a),p(r|s,a)$
	- Discount rate: $\gamma$
	- $v(s),v(s'),\pi(a|s)$ 都是未知的需要求解
## Questions about the BOE
- 存在性：BOE是否存在解？
	- Yes，通过压缩映射定理得到
- 唯一性：解是否唯一？
	- Yes，通过压缩映射定理得到
- 算法：如何求解？
	- 受压缩映射定理启发的迭代算法
- 最优性：为什么学这个公式？
	- 因为该解跟最优状态值和最优策略相关
