# 代码框架
ROS话题通信框架如下：
![[ocs2_ros_rqt.png]]
其中的节点：
- `biped_robot_dummy`：腿式机器人的`MRT节点`[[OCS2学习#^1c62ab]]，用于在MPC计算间隔过程中实施最优化输出：
- `biped_robot_ddp_mpc`：接收`/biped_robot_mpc_mode_schedule`话题模式，观测量（包括state、input、mode）、目标值（）
- ``