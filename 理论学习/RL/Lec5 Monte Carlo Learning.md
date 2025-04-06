# Motivating example-Monte Carlo


# The simplest MC-based RL algorithm: MC Basic
- 简单到没法在实际中使用
- 理解这个算法的核心是理解`如何将策略迭代算法转换为model-free的`

- 关于sction-value的两种表达式
- Expression 1 requires the model:
$$
q_{\pi_{k}}(s,a)=\sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{\pi_{k}}(s')
$$
- Expression 2 does not require the model:
$$
q_{\pi_{k}}(s,a)=\mathbb{E}[G_{t}|S_{t}=s,A_{t}=a]
$$
- Idea to achieve model-free RL: We can use expression 2 to calculate $q_{\pi_{k}}(s,a)$ based on data(samples or experiences)!
## The procedure of Monte Carlo estimation of action values:
- Starting from $(s,a)$, following policy $\pi_{k}$, generate an episode.
- The return of this episode is $g(s,a)$.
- $g(s,a)$ is a sample of $G_{t}$ in
$$
q_{\pi_{k}}(s,a)=\mathbb{E}[G_{t}|S_{t}=s, A_{t}=a]
$$
- Suppose we have s set of episodes and hence $\{g^{(j)}(s,a)\}$. Then,
$$
q_{\pi_{k}}(s,a)=\mathbb{E}[G_{t}|S_{t}=s, A_{t}=a] \approx \frac{1}{N}\sum_{i=1}^Ng^{(i)}(s,a)
$$
Foundamental idea: When model is unavailable, we can use data.
## MC basic algorithm
Given an initial policy $\pi_{0}$, there are two steps at the k-th iteration.
- Step 1: `policy evaluation`. This step is to obtain $q_{\pi_{k}}(s,a)$ for all $(s,a)$.对于每个行为-状态对$(s,a)$, 通过无限步（或者足够充分）的采样获取回报来近似$q_{\pi_{k}}(s,a)$.
- Step 2: `policy improvement`. This step is to solve $\pi_{k+1}(s)=\arg \max_{\pi}\sum_{a}\pi(a|s)q_{\pi_{k}}(s,a)$ for all $s\in \mathbf{S}$. 
# Use data more efficiently: MC Exploring Starts

# MC without exploring starts: MC $\epsilon$-Greedy

