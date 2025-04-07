---
tags:
  - RL
doc_type: 
aliases: 
finished: true
creation: 2025-03-23 21:56
---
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
\begin{array}{rl}
r_{\pi}(s)&\triangleq\sum_{a}\pi(a|s)\sum_{r}p(r|s,a)r \\
p_{\pi}(s'|s)&\triangleq \sum_{a}\pi(a|s)p(s'|s,a)
\end{array}
$$
- 假设状态可以被indexed为$s_{i}(i=1,\dots,n)$.
- 对于状态$s_{i}$，贝尔曼公式为：
$$
v_{\pi}(s_{i})=r_{\pi}(s_{i})+\gamma \sum_{s_{j}}p_{\pi}(s_{j}|s_{i})v_{\pi}(s_{j})
$$- 把所有状态的等式放到一起，重写为矩阵-向量形式：
$$
v_{\pi}=r_{\pi}+\gamma P_{\pi}v_{\pi}
$$
- 其中
- $v_{\pi}=[v_{\pi}(s_{i}),\dots,v_{\pi}(s_{n})]^T\in\mathbb{R}^n$
- $r_{\pi}=[r_{\pi}(s_{1}),\dots,r_{\pi}(s_{n})]^T\in\mathbb{R}^n$
- $P_{\pi}\in\mathbb{R}^{n \times n}$，其中$[P_{\pi}]_{ij}=p_{\pi}(s_{j}|s_{i})$是状态转移矩阵
# Bellman equation: Solve the state value
为什么要求解状态值？
- 给定一个策略，找到其相应的状态值称为`policy evaluation`（策略评价）！这是RL中的基础问题。这也是找到更好策略的基础。
- 理解如何求解贝尔曼公式非常重要
## 求解
### 闭式解
- 贝尔曼公式的闭式解为：
$$
v_{\pi}=(I-\gamma P_{\pi})^{-1}r_{\pi}
$$

- 事实上，需要使用数值计算工具来计算矩阵的逆
- 能否避免求逆操作吗？回答是肯定的，通过迭代算法来实现
### 迭代求解
$$
v_{k+1}=r_{\pi}+\gamma P_{\pi}v_{k}
$$
This algorithm leads to a sequence $\{v_{0},v_{1},v_{2},\dots\}$. We can show that
$$
v_{k}\to v_{\pi}=(I-\gamma P_{\pi})^{-1}r_{\pi},\ k \to \infty
$$
证明如下：
![[bellman-eq-iter-solve-proof.png]]

# Action value
state value->action value:
- State value: 一个智能体从某一状态开始能获得的平均return
- Action Value：一个智能体从某一状态开始并采取某一action能获得的平均return
为什么我们关心action-value？因为我们想知道哪一个行为更好。action-value会被经常用到
## 定义
$$
q_{\pi}(s,a)=\mathbb{E}[G_{t}|S_{t}=s,A_{t}=a]
$$
- $q_{\pi}(s,a)$是关于状态-行为对的函数
- $q_{\pi}(s,a)$依赖于策略$\pi$
It follows from the properties of conditional expectation that
$$
\mathbb{E}[G_{t}|S_{t}=s]=\sum_{a}\mathbb{E}[G_{t}|S_{t}=s,A_{t}=a]\pi(a|s)
$$
其中，$\mathbb{E}[G_{t}|S_{t}=s]=v_{\pi}(s)$，因此
$$
v_{\pi}(s)=\sum_{a}\pi(a|s)q_{\pi}(s,a) \tag{1}
$$
Recall that
$$
v_{\pi}(s)=\sum_{a}\pi(a|s)\left[ \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{\pi}(s')\right]
$$
那么：
$$
q_{\pi}(s,a)=\sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{\pi}(s') \tag{2}
$$
公式(1)和(2)属于一枚硬币的两面：
- (1)展示了如何从行为值获取状态值
- (2)展示了如何从状态值获取行为值

# Summary
关节概念和结论：
- State Value: $v_{\pi}(s)=\mathbb{E}[G_{t}|S_{t}=s]$
- Action value: $q_{\pi}(s,a)=\mathbb{E}[G_{t}|S_{t}=s,A_{t}=a]$
- The Bellman equation(elementwise form) :
$$
\begin{array}{rl}
v_{\pi}(s)&=\sum_{a}\pi(a|s)\left[ \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{\pi}(s')\right] \\
&=\sum_{a}\pi(a|s)q_{\pi}(s,a)
\end{array}
$$
- The Bellman equation(matrix-vector form) :
$$
v_{\pi}=r_{\pi}+\gamma P_{\pi}v_{\pi}
$$
- 如何求解贝尔曼公式：closed-form solution, iterative solution
