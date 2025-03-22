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
