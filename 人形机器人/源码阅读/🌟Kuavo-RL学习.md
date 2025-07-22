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

## 详细的奖励函数设计

![[Kuavo机器人强化学习奖励函数总结]]
# 域随机化
### 自适应课程学习
- 地形难度自适应: 根据机器人表现自动调整地形复杂度
- 命令范围自适应: 根据跟踪性能逐步增加命令难度
### 多层次随机化
- 物理层: 质量、摩擦、关节参数
- 任务层: 运动命令、行为模式
- 环境层: 初始位置、地形类型
### 智能随机化策略
- 分桶采样: 摩擦系数使用分桶策略，避免过度随机化
- 条件随机化: 根据配置选择性启用不同的随机化项
- 平衡随机化: 在不同行为模式间保持平衡分配

# Actor-critic架构
## 1. Actor网络（策略网络）
输入维度： num_actor_obs = 1335 (15帧 × 89维)
单帧观测 (89维)：
command_input (5维): 步态相位sin/cos + 速度命令(vel_x, vel_y, ang_vel_yaw)
command_stand (1维): 站立命令
q (12维): 关节位置偏差 (相对于默认位置)
dq (12维): 关节速度
actions (12维): 上一帧动作
base_ang_vel (3维): 基座角速度
base_euler_xy (2维): 基座欧拉角(xy)
帧堆叠： 15帧历史观测堆叠成1335维输入
输出维度： num_actions = 26
26个关节的目标位置/速度
包括腿部关节(12个) + 手臂关节(14个)
## 2. Critic网络（价值网络）
输入维度： num_critic_obs = 753 (3帧 × 251维)
单帧特权观测 (251维)：
command_input (5维): 步态相位sin/cos + 速度命令
command_stand (1维): 站立命令
dof_pos (12维): 关节位置偏差
dof_vel (12维): 关节速度
actions (12维): 上一帧动作
diff (12维): 关节位置与参考位置的差异
base_lin_vel (3维): 基座线速度
base_ang_vel (3维): 基座角速度
base_euler_xyz (3维): 基座欧拉角
rand_push_force (2维): 随机推力
rand_push_torque (3维): 随机力矩
disturbance (3维): 扰动力
friction_coeffs (1维): 摩擦系数
restitution_coeffs (1维): 恢复系数
joint_friction_coeffs (10维): 关节摩擦系数
joint_armature_coeffs (10维): 关节电枢系数
Kp_factors (10维): PD控制器P增益因子
Kd_factors (10维): PD控制器D增益因子
payload (1维): 负载质量
com_displacement (3维): 质心偏移
hand_payload (2维): 手部负载质量
hand_payload_position (6维): 手部负载位置
hand_payload_density (2维): 手部负载密度
stance_mask (2维): 步态相位掩码
contact_mask (2维): 接触掩码
帧堆叠： 3帧特权观测堆叠成753维输入
输出维度： 1
状态价值函数V(s)
## 3. 网络架构
Actor网络： MLP结构 [1335 → 256 → 256 → 256 → 26]
Critic网络： MLP结构 [753 → 256 → 256 → 256 → 1]
激活函数： ELU
动作分布： 高斯分布，可学习标准差
## 4. 关键特点
观测分离： Actor使用基础观测，Critic使用特权观测（包含更多环境信息）
帧堆叠： 使用历史观测提高策略的时序感知能力
域随机化： 特权观测包含大量随机化参数，提高泛化能力
手部负载： 新增手部负载相关观测，支持负载操作任务

# 躯干负载随机化


# QA
## VAE为什么没有用？因为有什么潜在问题吗？

## 