# 概念
- State
- Action
- State transition, state transition probability $p(s'|s,a)$
- Reward, reward probability $p(r|s,a)$
- Trajectory, episode, return,discounted return
	- terminal states:
	    - 没有terminal states的任务是continuing task
	    - 有terminal states的任务是episodic tasks
	- 可以将二者统一，由两种方法：
	    1. 把目标状态视为特殊的absorbing state.进入之后
	    2. 视为一般的状态
- Markov decision process
