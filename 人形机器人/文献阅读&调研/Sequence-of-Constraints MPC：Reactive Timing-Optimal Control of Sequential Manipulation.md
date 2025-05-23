---
tags:
  - "#MPC"
  - "#manipulate"
doc_type: 
aliases: 
finished: false
creation: 2025-05-13 10:04
---
# 效果
- push with stick
![](https://www.youtube.com/watch?v=K2nx6fk__Rg)
- Pick-and-Place with the experimeter interfering
![](https://www.youtube.com/watch?v=XsrvFeRJIhs)
# 摘要
提出了一种MPC方法，该方法专门用于稳健地执行单个约束序列，这对应于TAMP计划的一个离散决策序列。我们将整体控制问题分解为三个子问题（求解顺序航路点、它们的时序以及一个短推后边界路径），每个子问题都是一个非线性程序，在每个MPC周期中在线求解。

# 问题描述
## Sequence-of-Constraints Optimal Control
系统配置空间为$X\in\mathbb{R}^{n}$，包括机器人的自由度以及操作自由度，如相对抓取、推和放置姿态。
系统状态：$x=(x,\dot{x})$
约束序列OCP问题通过一个元组指定：
$$
(\hat{\phi}_{1:K},\bar{\phi}_{1:K})
$$
该元组是一个K路径点约束函数$\hat{\phi}_k:X\to \mathbb{R}^{\hat{d}^k}$的序列，以及K运行约束函数$\bar{\phi}_k:X\times \mathbb{R}^n\to \mathbb{R}^{\bar{d}^k}$。每个约束函数$\phi$可能有不同的输出维度（约束数量），并假设是光滑可微分的。目标是找到一个轨迹$\xi$及其时间$t_{1:K},t\in R_{+}$，以最小化:
$$
\begin{array}{\ll}
\min_{\xi,t_{1};\bar{\kappa}}\;t_{K}+\alpha\int_{0}^{t_{K}}c(\xi(t),\dot{\xi}(t),\ddot{\xi}(t))\;\;dt \\
s.t. \xi(0)=x,\dot{\xi}(0)=\dot{x},\dot{\xi}(t_{K})=0, \\
\forall_{k}:0<t_{k}<t_{k+1}, \\
\forall_{k}:\hat{\phi}_{k}(\xi(t_{k}))\le0, \\
\forall_{t\in [t_{k-1},t_{k}]}:\bar{\phi}_{k}(\xi(t))\leq 0.
\end{array}
$$
在这个符号表示中，约束函数$\phi$定义了系统配置$x$和速度$\dot{x}$上的不等式，但目的是包含等式约束。例如，运行约束可以施加动力学和避碰约束，而航点约束可以施加在动态模式之间的转换约束，例如在我们的实验中，用于启动稳定抓取或推的约束。关于TAMP形式化，航点约束对应于模式切换的约束，而运行约束编码了模式的动力学，这些动力学由骨架（逻辑决策序列）施加。最后，$c(\xi(t),\dot{\xi}(t),\ddot{\xi}(t))\;\;dt$表示与$\alpha \in \mathbb{R}$成比例的控制成本：在论文中，简单地惩罚机器人自由度$q\in X$中的平方加速度$\mid\mid\ddot{q}\mid\mid^2$，但还会添加一个小的姿态正则化$\mid\mid q-q_{\text{home}}\mid\mid^2$，该正则化倾向于机器人姿态接近默认位置，并防止系统在长时间的操纵序列中通过零空间漂移。
## 问题分解
完整的Sequence-of-Constraints Optimal Control问题计算代价过高。
三个决策变量：
1. the timing:$t_{1:K}$
2. 路径点：$x_{1:K}=\xi(t_{1}),\dots,\xi(t_{k})$
3. the short receding horizon path $\xi:[0,H]\to X$, in fine time discretization.
对于每个变量，假设其他变量固定，定义一个子问题。每个周期仅对三个子问题迭代一次，但当在后续的 MPC 周期中最优解变得稳定时，我们得到一个联合且一致的解。然而，这个联合解仍然是完整问题的近似解，因为航点仅粗略地表示完整路径。
### The waypoints problem
$$
\operatorname*{min}_{x_{1},\kappa}\;\sum_{k=1}^{K}\tilde{c}(x_{k-1},x_{k})
$$
$$
s.t. \forall_{k}:\hat{\phi}_{k}(x_{k})\leq 0,\bar{\phi}_{k}(x_{k-1,k})\leq 0
$$
其中$\tilde{c}$包含了waypoint之间的控制成本。

### The timing problem under a cubic spline model
$$
\operatorname*{min}_{t_{1};\kappa\,;\,\xi}t_{K}+\alpha\int_{0}^{t_{K}}\ddot{\xi}(t)^{2}\;dt
$$
$$
\begin{array}{\ll}
s.t. \;\xi(0)=x,\dot{\xi}(0)=\dot{x},\dot{\xi}(t_{K})=0, \\
\forall_{k}: \xi(t_{k})=x_{k},\; 0<t_{k}<t_{k+1},
\end{array}
$$
最小化总时间$t_{K}$，但简化控制成本为平滑度$\ddot{\xi}(t)^{2}$，并将非线性约束替换为假设用于解决非线性约束的航点约束。
控制成本为平方加速度，给定特定时间步长的边界条件，求解两个相邻waypoint之间的最优路径事实上是一个三次多项式。所以上述问题最优解为一个分段三次样条函数。
### The short receding horizon problem
设$\xi^*$是基于先前waypoint解的时序解得到的立方样条。这个$\xi^*$包含了约束的ful-horizon信息。MPC问题表述为追踪这个路径：
$$
\begin{array}{ll}
\min_{\xi}\; \int_{0}^H \, \alpha \ddot{\xi}(t)^{2}+\left\|\xi(t)-\xi^{*}(t)\right\|^{2}\!d t \\
s.t. \xi(0)=x,\dot{\xi}(0)=\dot{x}, \\
\forall_{t\in [0,H]}:\bar{\phi}_{k(t)}(\xi(t))\leq 0
\end{array}
$$
## Sequence-of-Constraints MPC
![[attachments/secMPC_cycle.png]]