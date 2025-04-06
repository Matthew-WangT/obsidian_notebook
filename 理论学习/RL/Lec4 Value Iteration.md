# Value iteration algorithm
- 回顾上节课的迭代求解算法：
$$
v_{k+1}=max_{\pi}(r_{\pi}+\gamma P_{\pi}v_{k}) \tag{1}
$$
- 这个算法能最终找到最优状态值和最优策略
- 这个算法名为值迭代
- 该算法可以被分为两部分：
		1. policy update. 这一步是在求解：$\pi_{k+1}=\arg \max_{\pi}(r_{\pi}+\gamma P_{\pi v_{k}})$.
		2. value update.$v_{k+1}=r_{\pi_{k+1}}+\gamma P_{\pi_{k+1}}v_{k}$.
- 问题：$v_{k}$是状态值吗？不，因为他无法保证$v_{k}$满足贝尔曼公式。
## elementwise form
- 区别
	- elementwise form->便于编程
	- 矩阵向量形式->便于理论分析
- 步骤：
1. 策略更新
公式$(1)$的elementwise form为：
$$
\pi_{k+1}(s)=\arg \max_{\pi}\sum_{a}\pi(a|s)\left( \sum_{r}p(r|s,a)r+\gamma \sum_{s'}p(s'|s,a)v_{k}(s') \right)
$$
上述优化问题的最优策略为：
$$
\pi_{k+1}(a|s)=\left\{ \begin{align}
&1 \ \ a=a_{k}^*(s) \\
&0 \ \ a\neq a_{k}^*(s)
\end{align}\right.
$$
这里，$a_{k}^*(s)=\arg \max_{a}q_{k}(a,s)$.$\pi_{k+1}$被称为`greedy policy`,因为它简单地选择最大的q值.
## Procedure summary
$v_{k}(s)\to q_{k}(s,a)\to \text{greedy policy }\pi_{k+1}(a|s)\to v_{k+1}=\max_{a}q_{k}(s,a)$.

# Policy iteration algorithm
给定随机初始策略$\pi_{0}$.
Step 1: Policy evaluation(PE)
计算$\pi_{k}$的状态值。
$$
v_{\pi_{k}}=r_{\pi_{k}}+\gamma P_{\pi_{k}}v_{\pi_{k}}
$$
Step 2: policy improvement(PI)
$$
\pi_{k+1}=\arg \max_{\pi}(r_{\pi}+\gamma P_{\pi}v_{\pi_{k}})
$$
The maximization is componentwise.
# Truncated policy iteration algorithm
是上述两个算法的推广。
对比两个算法：

|           | Policy iteration algorithm                                   | Value iteration algorithm                                  | Comments                                                  |
| --------- | ------------------------------------------------------------ | ---------------------------------------------------------- | --------------------------------------------------------- |
| 1)Policy: | $\pi_{0}$                                                    | N/A                                                        |                                                           |
| 2)Value:  | $v_{\pi_{0}}=r_{\pi_{0}}+\gamma P_{\pi_{0}}v_{\pi_{0}}$      | $v_{0}:=v_{\pi_{0}}$                                       |                                                           |
| 3)Policy: | $\pi_{1}=\arg \max_{\pi}(r_{\pi}+\gamma P_{\pi}v_{\pi_{0}})$ | $\pi_{1}=\arg \max_{\pi}(r_{\pi}+\gamma P_{\pi}v_{0})$     | 两个策略一样                                                    |
| 4)Value:  | $v_{\pi_{1}}=r_{\pi_{1}}+\gamma P_{\pi_{0}}v_{\pi_{1}}$      | $v_{\pi_{1}}=r_{\pi_{1}}+\gamma P_{\pi_{0}}v_{0}$          | $v_{\pi_{1}}\ge v_{1}$ since $v_{\pi_{1}}\ge v_{\pi_{0}}$ |
| 5)Policy: | $\pi_{2}=\arg \max_{\pi}(r_{\pi}+\gamma P_{\pi}v_{\pi_{1}})$ | $\pi_{2}^{'}=\arg \max_{\pi}(r_{\pi}+\gamma P_{\pi}v_{1})$ |                                                           |
| ...       | ...                                                          | ...                                                        |                                                           |
 第4步变得不一样：
 - 策略迭代会使用迭代算法
 - 值迭代只是一步迭代

Truncated policy iteration algorithm就是在

