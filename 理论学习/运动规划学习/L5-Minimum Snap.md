前端+后端
# 简介
## 光滑轨迹生成
### 边界条件：
起点、终点
### 中间条件
waypoint positions
### 光滑准则
评价轨迹的光滑性
# Minimum Snap Optimization
## 微分平坦
一个四旋翼的状态和输入可以写成四个精心选择的平面输出及其导数的代数函数
## Minimum-snap
### 平滑1维轨迹
- 为什么要选择多项式？
> 因为多项式是天然光滑的
- 明确最小化空间中的某些导数
	- 明确地最小化微分平坦输出空间中的某些导数最小抖动：
		- 最小化角速度，有利于视觉跟踪最小捕捉;
		- 最小化微分推力，节省能量
### Minimum Snap Trajectory Generation
- 一般地，
	- 最小化jerk：->5次多项式
	- 最小化snap：->7次多项式
- 用最小度多项式来保证k段轨迹的光滑性
	- 最小化jerk：
		- 约束数：$3+3+(k-1)=k+5$
		- 未知数：$\underbrace{ (N+1) }_{ 每段轨迹提供的变量数 }k$，其中$N$为多项式阶数
		- then：$(N+1)k=k+5\to N=\frac{5}{k}$
		- 但是一般都取k为1
- 不同的时间线
	- 使用相对时间的数值稳定性更高
## Closed-form Solution to Minimum Snap
### 决策变量映射
- 直接优化多项式轨迹存在数值不稳定性（多项式系数没有实际物理意义）
- 最好是通过改变变量来优化分段端点导数
- 通过$M_{j}p_{j}=d_{j}$，其中$M_j$将多项式系数映射为了倒数
$$
\begin{align}
J&=P^TQP,\,M_{j}p_{j}=d_{j} \\
J&=D^TM^{-T}QM^{-1}D
\end{align}

$$
- 使用选择矩阵$C$来分离自由变量$d_{P}$和约束变量$d_{F}$
$$
C^T \left[\begin{array}{l}
d_{F}\\ 
d_{P}
\end{array}\right]=\left[\begin{array}{l}
d_{1} \\
\dots \\
d_{M}
\end{array}\right]
$$
- 那么，可以得到
$$
J=\left[\begin{array}{l}
d_{F}\\ 
d_{P}
\end{array}\right]^TCM^{-T}QM^{-1}C^T\left[\begin{array}{l}
d_{F}\\ 
d_{P}
\end{array}\right]
=\left[\begin{array}{l}
d_{F}\\ 
d_{P}
\end{array}\right]^T
\left[\begin{array}{ll}
R_{FF} & R_{FP}\\ 
R_{PF} & R_{PP}
\end{array}\right]
\left[\begin{array}{l}
d_{F}\\ 
d_{P}
\end{array}\right]
$$
- 转换为无约束二次优化问题，并且可以求得闭式解
$$
\begin{align*}
J=d_{F}^TR_{FF}d_{F}+d_{F}^TR_{FP}d_{P}+d_{P}^TR_{PF}d_{F}+d_{P}^TR_{PP}d_{P}
\end{align*}
$$
$$
d_{p}^{*}=-R_{PP}^{-1}R_{FP}^Td_{F}
$$
