# FALCON: Learning Force-Adaptive Humanoid Loco-Manipulation

步态操作的两大范式：
- 下肢RL-上肢IK：具有样本效率，但它们忽略了在 EE 力扰动下上肢力补偿和全身耦合
- 整体RL：提高了表达能力，但由于动作空间较大，涵盖了粗略相关的移动和操作目标，导致探索效率低下。

**FALCON**: 引入双智能体 RL 框架，通过分解学习共享全身观察来实现训练效率和协调。两个智能体观察相同的本体感觉输入，但优化独立的条件目标函数。评论家在训练期间可以访问特权信息，包括根线性速度和末端执行器力。
## 框架
- 联合训练两个agent，上下肢分离,两个智能体观察相同的本体感受输入，但优化独立的条件目标
- Critic在训练期间可以访问特权信息，包括base的线性速度和末端执行器（EE）力，但在部署期间则不能。
![[attachments/Pasted image 20250722102656.png]]
## 课程学习
课程学习考虑3D力的扭矩限制，遵循3个原则
1. 扭矩感知力计算
	1.a 估计可以对左侧或右侧末端执行器施加的最大力
$$
\begin{array}{cc}
-\tau^{\text{lim}} \leq \tau^g + J_{EE}^T f^{ee} \leq \tau^{\text{lim}}\\

f_i^{\max} = \min_j \left( \frac{\tau_j^{\text{lim}} - \tau_j^g}{|J_{EE}^{ji}| + \epsilon} \right),\ 

f_i^{\min} = \max_j \left( \frac{-\tau_j^{\text{lim}} - \tau_j^g}{|J_{EE}^{ji}| + \epsilon} \right)
\end{array}
$$
	1.b 通过 #Dirichlet分布 对 x、y 和 z 轴之间的相对比例进行采样
2. 渐进式力量课程
	- 施加的力逐步增加
	- 低通滤波减少抖动

3. 施加力的位置随机化
	- 用于提高 EE 对接触点变化的鲁棒性

## 实验结果
FALCON 实现了最低的跟踪误差，但这个结果是显然的，显式估计一个重物质量给模型方法也能实现跟 FALCON 一样的效果
![[attachments/Pasted image 20250722102717.png]]

