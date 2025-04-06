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
- Starting from $(s,a)$, follo
# Use data more efficiently: MC Exploring Starts

# MC without exploring starts: MC $\epsilon$-Greedy

