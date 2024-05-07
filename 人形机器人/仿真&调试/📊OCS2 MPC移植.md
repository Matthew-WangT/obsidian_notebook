# 🧐要求
`MPC` and `MRT` interfaces are working in `tandem` and you need both to deploy MPC on your robot.
refer：[ROS版本和非ROS版本的区别](https://leggedrobotics.github.io/ocs2/getting-started.html#ros-and-non-ros-versions)

# 🏗代码框架
ROS话题通信框架如下：
![[ocs2_ros_rqt.png]]
其中的节点有：
- `biped_robot_dummy`：腿式机器人的`MRT节点`[[💫OCS2学习#^1c62ab]]，用于在MPC计算间隔过程中实施最优化输出：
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
- r: 只设置了y轴，并且是跟踪原始的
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

# 0319-TODO：
- [x] 使用MRT
- [x] 使用插值
- [x] 可视化放到planwalk里
- [ ] 更新mpc使用单独线程跑
- [x] 简化mpc_data
- [ ] 外部控制指令输入
- [x] 补充完整v【缺质心角速度】
# 0320-TODO
- [x] 求解频率：mpc频率，变化之后如何使用
- [x] cost的变化：可视化出来
- [x] 静差：优先做。第一帧->wbc；持续变化
	- [x] 存在静差（1cm）
	- [x] 第一帧可以稳定
- [ ] 输入输出和具体处理流程：
	- [x] cm: kuavo旋转在前，线性在后
- [ ] 局部坐标系试试？
- [ ] 质心加速度？
# 0321-TODO
现状：
- 机器人可正常站立，在站立状态下到达指定config
- 切换行走会崩溃
完成任务：
- [x] 调用ocs2函数计算$q_{b}$，$\dot{q}_{b}$，进行数据交换
- [x] 使用ocs2提供的方法进行欧拉角与四元数的转换，并注意一定要`归一化`
- [ ] 添加质心加速度追踪：
	- 经查找，pinocchio的$\dot{J}\dot{q}$项较难确定调用的正确性，贸然使用存在风险
	- 经分析，在ocs2的框架下使用质心动量变化率作为追踪项更为方便（有确认正确的api可以调用），此外，理论上稳定性会更好
	- 公式如下：
$$
\begin{array} {c}
H= A\\
b=\dot{h}^{*}-\dot{A}\dot{q}\\
\dot{h}^{*}=k_{p}(h_{d}^{*}-h)+\dot{h}^{*}_{d}
\end{array}
$$
其中$A$为质心动量矩阵，$\dot{A}$通过`dccrba`求得，ocs2也提供了现成的求解$\dot{h}$的方法。

# 0322-TODO
现状：

任务：
- [ ] 脚的力
- [ ] 接入mujoco

# 0325-讨论
WBC需要：
1. 关节层（q,v,a）
2. 躯干（SE3）
3. 质心（q, v, a）
4. EEf（q, v, a）
工程上，给几种组合：
- 2+4
- 3+4+2ori
对于ocs2，给wbc的是：1(q, v)+2(se3)+3(质心动量)
# 0328-ros
## MRT_ROS_Interface::launchNodes
ros版本mpc的话题通信，使用了回调队列的指针。**Callback 函数**是处理消息的实际逻辑，而**回调队列的指针**用于管理这些回调函数的执行方式。
1. **回调队列的指针的优点**：    
    - **提高程序的效率和响应性**：使用回调队列的指针可以将回调函数的执行与主线程分离，从而提高程序的效率和响应性。主线程不需要等待回调函数的执行，可以继续处理其他任务。
    - **并发处理**：回调队列的指针允许多个回调函数并发执行，从而提高系统的并发性能。这对于处理大量并发请求或事件非常有用。
- Mpc：调用`MPC_ROS_Interface`
- dummy：调用`MRT_ROS_Interface`
## 关于`rolloutPolicy` 和`evaluatePolicy`函数
1. **`rolloutPolicy` 函数**：    
    - 这个函数的主要目的是执行策略的“展开”或“滚动”操作。
    - 在模型预测控制（MPC）中，策略通常是在每个时间步骤上执行的一系列控制输入。
    - `rolloutPolicy` 函数计算策略在一段时间内的效果，通常是通过模拟系统的动态行为来实现的。
    - 参数 `timeStep` 表示每个时间步骤的时间间隔。
2. **`evaluatePolicy` 函数**：    
    - 这个函数用于评估策略在当前状态下的效果，但不涉及到时间步骤的展开。
    - 它通常用于计算某个特定时间点上的策略效果。
    - 不同于 `rolloutPolicy`，它不会模拟策略在未来时间步骤上的行为。

- 总之，`rolloutPolicy` 函数用于模拟策略在一段时间内的效果，而 `evaluatePolicy` 函数用于评估策略在当前状态下的效果。
- 因此，在legged_control中使用`evaluatePolicy`函数从mpc的计算结果里取出给wbc的状态量；而在dummy node中，这两个函数用于forward simulation。

## 今日进展：
- [x] 学习MRT_ROS_Interface的使用方法，调用逻辑：
	- [x] 接收topic时，使用了回调队列的指针，可以提高程序的效率和响应性、允许多个回调函数并发执行
	- [x] ros版ocs2的Mpc调用`MPC_ROS_Interface`来对mpc进行操作，仿真节点使用`MRT_ROS_Interface`来操作MRT
	- [x] 实际解析policy时，使用 `evaluatePolicy` 函数，其用于评估策略在当前状态下的效果，`legged_control`中也使用该函数提取policy给WBC。这与假仿真里`forward_simulation`使用不同，`forward_simulation`里面 `evaluatePolicy` 函数的时间输入加了一个时间步dt，因此能仿真一个step，与`rolloutPolicy` 函数的效果一致（`rolloutPolicy` 函数用于模拟策略在一段时间内的效果）。
- [x] 修改kuavo_mpc的urdf轴方向、机器人名等，以与`humanoid-control`适配
- [x] 以上述方式将`kuavo_mpc`接入`humanoid-control`，通过`use_external_mpc`这一ros参数来决定是否使用节点类型的mpc，注意只能存在一个mpc，否则会报错
- [x] 经测试，在我的电脑上可以正常运行，保持站立，需要注意应该在cppad编译好后立刻启动mujoco仿真。（但是在云富的电脑上似乎跑不起来，原因待排查）
- [ ] 对比并确认`mpc_policy`的数据含义一致性。（维度应该是一致的）

# 子任务
[[🚶Walk Like Human]]

## docker

```bash
CATKIN_WS=$HOME/kuavo_ws
mkdir -p $CATKIN_WS/src && cd $CATKIN_WS
docker run --privileged -it -e DISPLAY=$DISPLAY \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-v /etc:/etc \
-v /dev/input:/dev/input \
--mount type=bind,source=$CATKIN_WS,target=/root/kuavo_ws \
--workdir /root/kuavo_ws \
--name kuavo_mpc_wbc \
kuavo_mpc_wbc_img:0.2 /bin/zsh
```

~/.zshrc
```bash
export LANG='en_US.UTF-8'
export LANGUAGE='en_US:en'
export LC_ALL='en_US.UTF-8'
export TERM=xterm

##### Zsh/Oh-my-Zsh Configuration
export ZSH="/root/.oh-my-zsh"

ZSH_THEME="ys"
plugins=(git zsh-syntax-highlighting zsh-autosuggestions )


source $ZSH/oh-my-zsh.sh

export ROBOT_VERSION=33
export PATH="/opt/drake/bin${PATH:+:${PATH}}"
export PYTHONPATH="/opt/drake/lib/python$(python3 -c 'import sys; print("{0}.{1}".format(*sys.version_info))')/site-packages${PYTHONPATH:+:${PYTHONPATH}}"
export LD_LIBRARY_PATH=/root/.mujoco/mujoco210/bin
export PATH=$LD_LIBRARY_PATH:$PATH
export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libGLEW.so

# ccache
export CC="ccache gcc"
export CXX="ccache g++"

# ros
source /opt/ros/noetic/setup.zsh
# kuavo_ws
source /root/kuavo_ws/devel/setup.zsh
```