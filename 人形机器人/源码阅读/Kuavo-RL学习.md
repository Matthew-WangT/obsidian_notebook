# 奖励函数设计
## 奖励函数体系概述
该项目实现了一个完整的人形机器人强化学习奖励系统，主要包含以下几个方面：
### 1. 基础运动奖励
关节位置控制
- _reward_joint_pos(): 鼓励机器人保持目标关节位置
- _reward_default_joint_pos(): 鼓励关节回到默认位置
- _reward_dof_pos(): 对关节位置偏差进行惩罚

速度跟踪
- _reward_tracking_lin_vel(): 跟踪线性速度命令
- _reward_tracking_ang_vel(): 跟踪角速度命令
- _reward_track_vel_hard(): 更严格的速度跟踪奖励
- _reward_tracking_x_lin_vel() / _reward_tracking_y_lin_vel(): 分别跟踪x、y方向速度

### 2. 步态和接触奖励
足部接触控制
- _reward_feet_air_time(): 鼓励适当的足部腾空时间
- _reward_feet_contact_forces(): 控制足部接触力在合理范围内
- _reward_foot_slip(): 减少足部滑动
- _reward_feet_clearance(): 鼓励摆动腿适当抬高

步态对称性
- _reward_half_period(): 鼓励左右腿的对称运动模式
- _reward_marking_time(): 原地踏步时的奖励

### 3. 姿态稳定性奖励
基座控制
- _reward_orientation(): 保持机器人基座水平
- _reward_base_acc(): 惩罚基座过大的加速度
- _reward_vel_mismatch_exp(): 控制速度偏差

距离控制
- _reward_feet_distance(): 控制双足之间的距离
- _reward_knee_distance(): 控制膝盖之间的距离

### 4. 动作平滑性奖励
动作连续性
- _reward_action_smoothness(): 鼓励动作的平滑性，减少突变
- _reward_dof_vel(): 惩罚关节速度过大
- _reward_torques(): 惩罚过大的关节力矩

### 5. 特殊行为奖励
速度适应
- _reward_low_speed(): 针对低速运动的特殊奖励逻辑
# QA
## VAE为什么没有用？因为有什么潜在问题吗？

## 