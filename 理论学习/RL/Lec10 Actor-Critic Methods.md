---
tags:
  - "#RL"
doc_type: 
aliases: 
finished: false
creation: 2025-05-29 10:21
---
# QAC
- 对于标量指标$J(\theta)$
- 最大化$J(\theta)$的梯度上升算法为：
$$
\begin{array}{ll}
\theta_{t+1}&=\theta_{t}+\alpha \nabla_{\theta}J(\theta_{t}) \\
&=\theta_{t}+\alpha \mathbb{E}_{S-\eta,A-\pi}[\nabla_{\theta}\ln \pi(A|S,\theta_{t})q_{\pi}(S,A)]
\end{array}
$$
- 随机梯度上升算法为：
$$
\begin{array}{ll}
\theta_{t+1}=\theta_{t}+\alpha \nabla_{\theta}\ln \pi(a_{t}|s_{t},\theta_{t})q_{t}(s_{t},a_{t})
\end{array}
$$
> 这个算法实际上就是actor，因为它在更新策略。其中$q_{t}(s_{t},a_{t})$是critic.

- 如果$q_{t}$是通过蒙特卡洛方法得到的，那么这个算法就是REINFORCE
- 如果$q_{t}$是通过 #TD 方法得到的，那么这个算法就是actor-critic
![[attachments/QAC.png]]

# A2C
优势函数：
$$
\delta_{\pi}(S,A)\doteq q_{\pi}(S,A)-v_{\pi}(S)
$$
随机梯度上升：
$$
\theta_{t+1}=\theta_{t}+\alpha \nabla_{\theta}\ln \pi(a_{t}|s_{t},\theta_{t})\delta_{t}(s_{t},a_{t})
$$
其中：
$$
q_{t}(s_{t},a_{t})-v_{t}(s_{t})\approx r_{t+1}+\gamma v_{t}(s_{t+1})-v_{t}(s_{t})
$$
事实上，这就是 #GAE