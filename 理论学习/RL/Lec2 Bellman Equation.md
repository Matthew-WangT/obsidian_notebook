# Target
- 核心概念：状态值 state value
- 基础工具：贝尔曼公式
# Motivating example 
- **Return** 用于评估策略
- Bellman公式：
$$
v=y+\gamma Pv
$$
# State Value(all called state-value function)
考虑下列单步过程：
$$
S_{t} \stackrel{A_{t}}{\to}R_{t+1},S_{t+1}
$$
Note that $S_{t},A_{t},R_{t+1}$are all random variables.
这一单步过程受到下面的概率分布值支配：
- $S_{t}\to A_{t}$ is governed by $\pi(A_{t}=a|S_{t}=s)$
- $S_{t}，A_t\to R_{t+1}$ is governed by $p(R_{t+1}=r|S_{t}=s,A_{t}=a)$
- $S_{t}，A_t\to S_{t+1}$ is governed by $p(S_{t+1}=s'|S_{t}=s,A_{t}=a)$
At this moment, we assume we know the model.
$G_t$的期望被定义为状态值：
$$
v_{\pi}(s)=E[G_{t}|S_{t}=s]
$$
Remarks:
- 是一个s的函数
- 是一个策略$\pi$的函数
- 表达状态的价值
Q：return和state-value的区别？
A：state-value是所有从某个状态值触发得到的returns的均值.如果所有的$\pi(a|s),p(r|s,a),p(s'|s,a)$是确定的，那么状态值与return相等。


# Bellman equation: Derivation
- 贝尔曼公式描述了所有状态的值的关系
- 对于一条随机轨迹，return $G_{t}$可以写成
$$
G_{t}=R_{t+1}+\gamma G_{t+1}
$$
- 考虑状态值的定义
$$
\begin{array}{ll}
v_{\pi}(s)&=\mathbf{E}[G_{t}|S_{t}=s]  \\
&=\mathbf{E}[R_{t+1}+\gamma G_{t+1}|S_{t}=s] \\
&=\mathbf{E}[R_{t+1}|S_{t}=s]+\gamma \mathbf{E}[G_{t+1}|S_{t}=s]
\end{array}
$$
- 接下来分别计算上述两项
    - 计算第一项，这事实上是即时奖励的期望
$$
\begin{array}{rl}
\mathbf{E}[R_{t+1}|S_{t}=s]&=\sum_{a}\pi(a|s)\mathbf{E}[R_{t+1}|S_{t}=s,A_{t}=a] \\
&=\sum_{a}\pi(a|s)\sum_{r}p(r|s,a)r
\end{array}
$$
	- 第二项，是未来奖励的均值
$$
\begin{array}{rl}
\mathbf{E}[G_{t+1}|S_{t}=s]&=\sum_{s'}\mathbf{E}[G_{t+1}|S_{t}=s,S_{t+1}=s']p(s'|s) \\
&=\sum_{s'}\mathbf{E}[G_{t+1}|S_{t+1}=s']p(s'|s)  \\
&=\sum_{s'}v_{\pi}(s')p(s'|s) \\
&=\sum_{s'}v_{\pi}(s')\sum_{a}p(s'|s,a)\pi(a|s)
\end{array}
$$
- 综上，可以得到：
$$
\begin{array}{rl}
v_{\pi}(s)&=\sum_{a}\pi(a|s)\sum_{r}p(r|s,a)r+\gamma\sum_{s'}v_{\pi}(s')\sum_{a}p(s'|s,a)\pi(a|s) \\
&=\sum_{a}\pi(a|s)\left[ \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{\pi}(s')\right]，\forall s \in S
\end{array}
$$
- Highlights:
	- 上述贝尔曼公式描述了不同状态之间的状态值函数关系。
	- 贝尔曼公式包含两项：即时奖励项和未来奖励项
	- 一系列公式：每个状态都有一个这样的等式
	- $v_{\pi}(s)$and$v_{\pi}(s')$ are state values to be calculated. Bootstrapping!
	- $\pi(a|s)$ is a given policy.Solving the equation is called policy evaluation.
	- $p(r|s,a)$ and $p(s'|s,a)$ 代表dynamic model. What if the model is known or unknown?
# Bellman equation: Matrix-vector form and solution
## 为什么要考虑贝尔曼公式的矩阵-向量形式？
- 如何求解贝尔曼公式？：一个未知项依赖于其他未知项
- 如果我们把所有等式放在一起，我们就有一系列等式，能够很方便的写成矩阵-向量形式
- 矩阵-向量形式非常优雅且重要！
- Racall that:
$$
\begin{array}{rl}
v_{\pi}(s)&=\sum_{a}\pi(a|s)\left[ \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{\pi}(s')\right]
\end{array}
$$
- 重写贝尔曼公式为：
$$
v_{\pi}(s)=r_{\pi}(s)+\gamma \sum_{s'}p_{\pi}(s'|s)v_{\pi}(s')
$$
- where
$$
r_{\pi}(s)\triangleq\sum_{a}\pi(a|s)\sum_{r}p(r|s,a)r,\ p_{\pi}(s'|s)\triangleq \sum_{a}\pi(a|s)p(s'|s,a)
$$
- 假设状态可以被
    