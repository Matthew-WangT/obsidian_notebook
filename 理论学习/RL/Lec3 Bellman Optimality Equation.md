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
BOE is `tricky` yet `elegant`!
- Why elegant?它用一种优雅的方式描述了最有策略和最优状态值的关系。
- Why tricky?There is a maximization on the right-hand side, which may not be straightforward to see how to compute.
问题：
- 算法：