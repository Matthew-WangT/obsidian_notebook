# 🧐要求
`MPC` and `MRT` interfaces are working in `tandem` and you need both to deploy MPC on your robot.
refer：[ROS版本和非ROS版本的区别](https://leggedrobotics.github.io/ocs2/getting-started.html#ros-and-non-ros-versions)

# 🏗代码框架
ROS话题通信框架如下：
![[ocs2_ros_rqt.png]]
其中的节点有：
- `biped_robot_dummy`：腿式机器人的`MRT节点`[[OCS2学习#^1c62ab]]，用于在MPC计算间隔过程中实施最优化输出：
- `biped_robot_ddp_mpc`：接收`/biped_robot_mpc_mode_schedule`话题（控制模式），观测量（包括time、state、input、mode）、目标值（轨迹形式），发布`mpc policy`
- `biped_robot_gait_command`：发布运动模式
mpc涉及的话题：
输入：
- `/biped_robot_mpc_mode_schedule`：控制模式
- `/biped_robot_mpc_target`：目标追踪轨迹
输出：
-  `/biped_robot_mpc_policy`：话题类型为`ocs2_msgs/mpc_flattened_controller`

```cpp
# Flattened controller: A serialized controller
# define controllerType Enum values
uint8 CONTROLLER_UNKNOWN=0 # safety mechanism: message initalization to zero
uint8 CONTROLLER_FEEDFORWARD=1
uint8 CONTROLLER_LINEAR=2
uint8                   controllerType         # what type of controller is this
mpc_observation         initObservation        # plan initial observation
mpc_target_trajectories planTargetTrajectories # target trajectory in cost function
mpc_state[]             stateTrajectory        # optimized state trajectory from planner
mpc_input[]             inputTrajectory        # optimized input trajectory from planner
float64[]               timeTrajectory         # time trajectory for stateTrajectory and inputTrajectory
uint16[]                postEventIndices       # array of indices indicating the index of post-event time in the trajectories
mode_schedule           modeSchedule           # optimal/predefined MPC mode sequence and event times
controller_data[]       data                   # the actual payload from flatten method: one vector of data per time step
mpc_performance_indices performanceIndices     # solver performance indices
```

- 需要确定：
	- contact flag
	- 步态：足式机器人使用切换系统reference
## 目标追踪轨迹
OCS2中状态顺序：

| idx | content         | init_value |
| --- | --------------- | ---------- |
| 0   | `vcom_x`        |            |
| 1   | vcom_y          |            |
| 2   | vcom_z          |            |
| 3   | L_x / robotMass |            |
| 4   | L_y / robotMass |            |
| 5   | L_z / robotMass |            |
| 6   | `p_base_x`      |            |
| 7   | p_base_y        |            |
| 8   | p_base_z        |            |
| 9   | theta_base_z    |            |
| 10  | theta_base_y    |            |
| 11  | theta_base_x    |            |
| 12  | `l_leg_roll`    | -0.0177    |
| 13  | l_leg_yaw       | 0          |
| 14  | l_leg_pitch     | -0.61      |
| 15  | l_knee          |            |
| 16  | l_foot_pitch    |            |
| 17  | l_foot_roll     |            |
| 18  | `r_leg_roll`    |            |
| 19  | r_leg_yaw       |            |
| 20  | r_leg_pitch     |            |
| 21  | r_knee          |            |
| 22  | r_foot_pitch    |            |
| 23  | r_foot_roll     |            |
# ⛏kuavo规划框架分析
kuavo中使用`FSM`管理各个接触相的转换，在`Trajectory`类中，planWalk函数负责对行走的规划：
## 🚶PlanWalk：
- qv<-$x_{est}$
- 安全检验
- 全局-局部坐标系转换
- 走前规划：
- 行走规划：

### 更新量：
- torsoR
- torsoRd
- torsoRdd
- lf
- rf
- lfv
- rfv
- tau_ratio：都是1
- walk_contact
- phase_time

```cpp
const Eigen::Quaternion<scalar_t> q_world_base = getQuaternionFromEulerAnglesZyx(vector3_t(basePose.tail<3>()));
baseToWorldTransform.transform.rotation = getOrientationMsg(q_world_base);
baseToWorldTransform.transform.translation = getVectorMsg(basePose.head<3>());
```

# 改urdf
1. 去除`_joint`
2. continious改为revolute

# state
- init:
0.00000  0.00000  0.00000  0.00000  0.00000  0.00000 -0.01695  0.00018  0.78441  0.00000  0.10473  0.00000  0.01561 -0.00164 -0.64207  0.88718 -0.34983 -0.01570 -0.01507  0.00158 -0.64204  0.88714 -0.34981  0.01515

# 0319-TODO：
- [ ] 使用MRT
- [ ] 使用插值
- [ ] 可视化放到planwalk里
- [ ] 更新mpc使用单独线程跑
- [ ] 简化mpc_data
- [ ] 外部控制指令输入
- [x] 补充完整v【缺质心角速度】