# 节点运行情况


![[rqt_graph.png]] 
# launch文件
机器人运行将调用radar_patrol_car_dev.launch文件，内容如下：
```xml
<launch>
	调用配置文件，主要是车的相关几何参数，行为树的路径（相对于$HOME路径）
    <rosparam command="load" file="$(find radar_patrol_car)/cfg/radar_patrol.yaml"/>
    <param name="robot_description" textfile="$(find radar_patrol_car)/urdf/radar_patrol.xml" />
    <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />
    定义了行为树，从rosparam和一些配置文件里获取机器人配置信息，设置控制频率为40hz。规划部分也是在这里。
    <node pkg="kalman_executor" type="task_executor" name="task_executor" output="screen"/>
    在这里，初始化了A*以及混合A*路径规划，还有FollowPath、FollowPath、InitializeNavigation，控制频率默认为100hz。控制部分在这块。
    <node pkg="kalman_actions" type="task_actions" name="task_actions" output="screen"/>
    读取uuid文件，运行多个线程（udp、tcp、mqtt）频率为10hz。
    <node pkg="kalman_bridge" name="bridge_node" type="bridge_node" output="screen"/>
    接收cmd_vel话题，并据此更新机器人的tf，属于仿真。
    <node pkg="kalman_control" name="mmse" type="mmse" output="screen"/>
    <node pkg="rviz" type="rviz" name="rviz" args="-d $(find kalman_common)/rviz/follow_path.rviz"/>
</launch>
```
# 规划部分
task_executor里的follow_path_node节点调用
## create_full_coverage_path_node.cpp
- path_map：包含初始位姿（init_pose_）、base_point_、多边形地图角点(pathes_)、自动旋转、最大速度、工作模式等信息。
- 行为树中定义了如果有历史规划过的地图，那么就使用历史规划的地图，而非每次都重新进行规划
## 覆盖规划-Coverage_planner.cpp
### nearestCluster函数
将地图上的可通行区域分割成不同的线段，并将线段分组，使得同一组内的线段之间的距离小于min_distance。

# 控制部分
## realtime_dynamic_controller_radar.cpp：当前雷达车所使用的控制器
### 问题记录
```
411：geometry_msgs::PointStamped pub_control_point; //这个命名不好->control_point_stamped
494：hybrid_path_.start_pos指的什么
499：cartesianToFrenet怎么转换的？
514：trajectory_nodes_.size() > 0 && trajectory_nodes_.size() < 2。为什么不直接判断==1？
922：pathes.size() != 1这里为什么要判断是否为1，。
pursuit点的取值有点超前，导致路径追踪比较差。
1113：调试的时候发现不会进入这块代码
1346：target_point计算的推导
1541：控制点的作用是什么？和base_link不一致吗
```
### 函数分析
#### speedPlanning函数：
1. 限制目标速度的最小值
2. 使用Ceres定义求解优化问题（二者权重一致）：
	1. 对整个时间段内的时间成本进行积分
	2. 对整个时间段内的加速度等进行积分
$$
\begin{align}
r_{0}&=\omega_{acc}\frac{(v_x^{'}-hv_z^{'})-(v_x-hv_z)}{t_{1}} \\
r_{1}&= \omega_{acc}\frac{(v_{x}'+hv_{z}') - (v_{x}+hv_{z})}{t_{1}}  \\
r_{2}&=\omega_{dis} \left( \frac{((v_{x}'-hv_{z}')+(v_{x}-hv_{z}))t_{1}}{2}-h_{\text{left}} \right) \\
r_{3}&=\omega_{dis} \left( \frac{((v_{x}'+hv_{z}')+(v_{x}+hv_{z}))t_{1}}{2} -h_{\text{right}}\right)
\end{align}
$$
其中，$h=\frac{\text{轮距}}{2}$， $h_{\text{left}}=\nabla_{dis}-h \nabla_{\theta}$， $h_{\text{right}}=\nabla_{dis}+h \nabla_{\theta}$，其中$\nabla_{dis}$为前后两节点的笛卡尔距离，$\nabla_{\theta}$为前后两节点的角度差。在计算中，如果$r_{0}$和$r_{1}$的值太小，则令$r_{i} \gets (\frac{r_{i} - \text{lowest}}{0.1})^{2}$。因此，$r_{0}$和$r_{1}$分别代表左右轮子的加速度项。
> $r_{0}$和$r_{1}$呢？
3. 求解优化问题，求解器类型使用 #DENSE_QR
4. 将求解的结果赋值给path
![[spdplan_vs_mpc.png]]
不得不说，这规划速度太慢了，远慢于mpc的规划。
#### getPursuitPoint函数
存在两个，一般默认使用easy_control方式，即不使用control_point。
1. 获取目标距离
   ```cpp
double target_distance = pursuit_distance + positionOfLine(x, y, a, b); 
   ```
$$
\text{positionOfLine}(x,y,a,b)=\frac{\vec{ap}\cdot \vec{ab}}{|ab|}=\frac{|ap| |ab|\cos(\theta)}{|ab|}=|ap|\cos(\theta)
$$
所以计算的是投影。
2. 发送控制雷达app的开关给雷达app部分。
#### getAngularVelocity函数
1. 把追踪点转换到车辆坐标系
2. 速度限制
3. 根据距离，设置机器人的速度
> 1524：为什么追踪点在机器人坐标系下的x坐标$x<0$的时候，要把速度都设为最大呢？最大程度倒车？

## 避障（位于plan函数内）

