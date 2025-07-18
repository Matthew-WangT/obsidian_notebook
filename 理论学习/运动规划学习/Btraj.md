# 安装
- **Tips**：先编译plan_utils，再编译Btraj。
# 运行
## rqt_graph
![[pic/Btraj_rqt_graph.png]]
# 源码
## b_traj_node.cpp
### 1. 订阅点云、里程计、waypoints话题
#### 点云回调函数：
- 点云坐标变换：获取全局地图到局部碰撞地图的变换关系
$$
x_{c}=\left(\frac{\left( x_{s}-\frac{d}{2} \right)}{r}+0.5\right)r
$$
> 加0.5是为了实现四舍五入的。因为计算过程是浮点数，但最后要转换为整数使用整型转换是截尾法，直接丢弃所有小数，所以为了确保小数部分四舍五入，需要加0.5再截尾，确保原有小数如果大于等于0.5就进位，否则不进位。
- 遍历点云地图：
	- 如果点超过了局部地图范围，跳过。
	- 将范围内的点加入到点云cloud_local中
	- 将点构造进pointInflate中，本质是将单个点膨胀为cube点云。涉及一个trick：[[编程tricks#Vector预分配空间]]。
	- 遍历膨胀点云：
		- 分别设置碰撞地图（for sdf）的占用情况
		- 将点push_back进cloud_inflation
- 可视化膨胀地图和局部地图
- 如果正在执行轨迹，那么进行规划。
	- TODO：这个代码是什么意思：
```cpp
347: traj_pt = getPosFromBezier( _bezier_coeff, t/_seg_time(i), i );
```
#### 里程计：
接收里程计信息并发布为tf。
#### Waypoints：
接收目标点，并进入 #trajPlanning函数。
### 2. 参数初始化
### 3. 实例化Bernstein，设置 #bernstein参数
### 4. new一个A\*搜索实例
### 5. 进loop
### 其他的一些函数
#### trajPlanning函数
- 初始化corridor
- 使用状态机：
	- 生成EDT
	- 如果某个位置在局部地图中，获取该点EDT，计算flow_vel:（类似于hull loss）
	- 进行Fast Marching Node
	- 生成飞行走廊
	- 时间分配
	- 可视化飞行走廊
$$
\begin{align*} \text{Given } d, \text{compute } vel &= \begin{cases} 2.0d^2, & \text{if } d \leq 0.25 \\ 1.5d - 0.25, & \text{if } 0.25 < d \leq 0.75 \\ -2.0(d - 1.0)^2 + 1, & \text{if } 0.75 < d \leq 1.0 \\ 1.0, & \text{otherwise} \end{cases} \\ \end{align*}
$$
![[pic/flow_vel.png]]
- 不使用状态机：
- 