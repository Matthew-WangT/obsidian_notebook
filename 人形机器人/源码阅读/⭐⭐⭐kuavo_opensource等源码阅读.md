# 0.🤖概述
opensource主要是一堆初始化和四（五）个线程相关的处理，核心的是规划、控制、状态估计三个模块（另外两个是MPC和键盘控制的）。
在`PBCWALK3`中，这几个线程函数都可以override（在opensource库中为非virtual函数，应该不能重载？）。
# 1.🏗框架
## 代码框架
- CMakeLists.txt
- docs：存img
- lcm：lcm通信的数据结构
- lib：关于优化、数学库以及驱动的动态库、静态库
- models：urdf model（大概是solidworks导出的）
- readme.md
- ros_package：存放`pbcwalk2`的ros接口实现
- src：
	- biped_ankle：脚踝的控制器和状态估计器
	- biped_v2：
		- config：配置项，应该是关于关节角度的偏置项、pid参数、预定义的几种手部pose
		- controller.h：包括PID控制器和 #WBC控制器
		- drake_walk_velik.h：机器人的状态机+键盘控制逻辑
		- hardware_plant.h：硬件的state-input限制，定义HardwarePlant类
		- Trajectory.h：预定义轨迹
	- common：actuatorsInterface、读取csv、有限状态机、kalman滤波、lcm、传感器数据、状态估计等
	- opensource：开源的部分，也是`仿真的可执行文件的源码`（实际上只开放了键盘控制部分的cpp）
- tools：lcm、urdf相关
## 🎼Control Diagram
![[control_structure.png]]
lambda：足端力

## 机械结构
### 足端关节
![足端关节|400](l_foot_joint.png)
### 手臂并联结构（v3.3）
- Note: 原tf树为先pitch后roll，1月3日已修改tf树顺序为先roll后pitch
- `l_hand_pitch`的joint的轴从“-1 0 0”改为“0 1 0”
![[arm_joint.png]]
- Note：pitch和roll不在一个点。
### 机身q、v、a的顺序
#### 下肢控制urdf（左半身）
![[下肢控制urdf.jpg]]
#### 可视化urdf（左半身）
![可视化urdf|](可视化urdf-左半.jpg)
新增夹爪后：
- 
Tips:关于urdf的处理，请参见
# 2.⛏Dig in!
## WholeBodyController(in controller.h) #WBC控制器
- WholeBodyController
- calArmsTau(state_est, state_des, tau)**//TODO: 为什么都不是常量引用？**
- UpdateTau(state_des, state_est, tau)
- UpdateMat(qv, contact_des)
- Tau(qdd, lambda)
- V(x_com, u_com, r_des, rd_des, rdd_des)
- CreateQP(qv, r, rd, q_des, v_des, vd_des, r_des, rd_des, rdd_des, qdd, lambda, beta, u_com, mprog)
- IsTracking(qv, qv_des, threshold)
## 🐱HighlyDynamicRobot.cc（kuavo）
- 解析gflag传入的参数
- 构建和初始化系统图
- 实例化硬件模块、状态估计模块、规划、控制模块
- 初始化机器人状态
	- 根据初始化时脚的pos初始化躯干位置
	- 初始化各个关节的角度
	- 根据FLAGS_traj进行处理：...
	- 获取g_plant的`qv`(joint空间)->转换到motor空间的`qv`->设置g_plant_with_arm的`qv`
	- 给g_plant、g_plant_with_arm一个零输入（**Why?**）
	- 如果是仿真模式，设置sim_sensors_ptr的context
	- 打印两个plant的质量
	- 初始化FSM
- 初始化各个模块
	- 如果是实机
		- 硬件初始化
	- 否则
		- 读取传感器数据：涉及并连杆motor数据读取，规定了电机顺序
	- 如果是playback模式：估计线程初始化
	- 轨迹初始化
- 初始化仿真器（设置了目标实时率）并启动4个线程
	- 规划线程：
	- 状态估计线程：**（下发指令+读取状态+状态估计）**
		- 从`robot_state_storge`中读取目标值和控制输入值（扭矩）
		- 仿真：
			- 调用simStep
				- joint空间变换到motor空间（ #并连杆变换 ），再**下发扭矩指令**给g_plant_with_arm的输入
				- 仿真器仿真一个step
			- 基于sim_sensors_ptr获取传感器信息
			- 调用状态估计器
		- 实机上：
			- 调用hw_ptr的Update方法：
				- joint空间变换到motor空间
				- 根据不同的控制模式（位置、速度、扭矩）解析cmd，再**下发控制指令**
			- 基于hw_ptr获取传感器信息
			- 调用状态估计器
	- 控制线程：
		- 初始化：调用`robot_state_storge`的update_actuation方法更新扭矩
		- 调用FSM的onCalTau函数，本质是调用WBC的UpdateTau方法，**获得扭矩**
		- 调用`robot_state_storge`的update_actuation方法更新计算得到的扭矩
### ⁉Q&A
- actuation_带有下划线，分别别作为了局部变量以及形参，却不是成员变量
- initialFSM()中new了一个静态指针，但是没有在析构函数中delete，存在内存泄露风险
## main.cc（in PBC）
- doMain -> doMainAsync：
	- some prepare/check/set
	- adds two multibody plant systems to the builder: "g_plant" and "g_plant_with_arm". 
	- adds visual and collision geometries for the ground to the "g_plant_with_arm" system. 
	- sets the discrete contact solver for the "g_plant_with_arm" system. 
	- adds `ball constraints` to the "g_plant_with_arm" system. 
		- 目的是构建并连杆的约束
	- finalizes the "g_plant" and "g_plant_with_arm" systems. 
	- retrieves the number of actuated dofs, positions, and velocities for both systems and stores them in variables. 
	- builds the diagram using the builder. 
	- 初始化状态量
	- 初始化位置控制的硬件Plant
	- 初始化simulator
	- 如果是真实机器人，则将进行imu初始化
	- 实例化状态估计（指针）
	- 实例化轨迹（指针）
	- 初始化Q、R矩阵，PID
		- $Q=diag(200,100,40,30,10,40)\in\mathbb{R}^{6\times 6}$，对应的$x=[q_{x}, \dot{q_{x}}, \ddot{q}_{x}, q_{y},\dot{q_{y}}, \ddot{q}_{y}]^T$。
		- $R=I_{3\times 3}$
		- PID参数（PD）在真实和仿真环境里不一样
	- 实例化 #WBC控制器 （指针）
	- 初始化FSM
	- 启动MPC线程
	- 启动规划线程
	- 启动状态估计线程
	- 启动控制线程
	- 启动键盘控制线程
### ⁉Q&A
- 为什么要维护带arm和不带arm的两个plant？
	- 不带arm的plant用于运动控制
	- 带arm的plant用于可视化
- total_mass_计算之后并没有使用，为什么要计算呢？
	- 用户查看之后，将两个urdf的mass差值加到`不带arm的urdf`的躯干mass上
## 📑规划线程
- 初始化目标状态$x_{d}$和估计状态$x_{e}$以及 FSM
- 进入循环（线程）：
	- 读取当前的FSM
	- 读取状态估计
	- FSM调用 #onPlan方法
	- FSM检查状态机是否需要修改【调用的是虚函数】
	- 读取目标状态$x_{d}$
	- if (FLAGS_cal_time)：
		- lcm发布耗时信息
### 关于 #onPlan方法
这是一个定义在FSMState基类里面的虚函数，具体实现在几个派生类里面，包括：
- FSMStateError
- FSMStateJump
- FSMStateSquat
- FSMStateStand
- FSMStateWalk
几个子类的唯二的区别：
1. 构造函数里m_current_phase不一样
2. #onPlan方法 里面`traj_ptr_`成员调用的方法不一致
所以核心就是`traj_ptr_`成员所调用的方法，这里以UpdateSquat方法为例，其流程如下：
- 如果目标状态的sub_phrase是`squat_quick`（做快速上下蹲动作）的话
	- planSquatQuick(state_des_, state_est)//TODO: 第二个参数并没有用到
		- $x_{d}$的质心空间动量设为0
		- $T=1.5,\ A=0.02, w=\frac{2\pi}{T}$
		- $\ddot{r}_{cmdz}=Aw^2\sin\left( \frac{3\pi}{2}+w \cdot phase\_time \right)$![z轴|200|200](mc_rdd.png)
		- $r_{cmdz}=com_{z}-A\left(1+\sin\left( \frac{3\pi}{2}+w \cdot phase\_time \right)\right)$![z轴|200|200](mc_r.png)
		- 质心线加速度：$\ddot{r}=[0,0,\ddot{r}_{cmdz}]^{T}$
		- 质心线速度：$$\dot{r}=\left[\begin{array}{\cl}
10(0-r_{0}) \\
10(0-r_{1}) \\
\dot{r}_{2}+\ddot{r}_{2}\cdot dt+10(r_{cmdz}-r_{2})
\end{array} \right]$$
		- $lfvel\_{ref}=10(lf\_contact\_des-lf_{xyz})$
		- $rfvel\_{ref}=10(rf\_contact\_des-rf_{xyz})$
		- $lfrotvel\_ref=10(0_{3\times 1}-lf_{rpy})$
		- $rfrotvel\_ref=10(0_{3\times 1}-rf_{rpy})$
		- 将躯干的目标姿态从四元数转换为RPY，且令$yaw=0$
		- 令双足接触状态walk_contact为Double_contact
		- 令质心位置$r=r+rd\cdot dt$
		- $phase\_time = phase\_time + dt$
		- 当执行完一个周期以后，将目标步态切换为P_stand
	- do_cm_anlyIK(state_des_)
		- $x_{d}=[torsoR,r,lf,rf]^{T}\in \mathbb{R}^{18\times1}$
			- 其中$torsoR\in\mathbb{R}^{3\times1}$是躯干的角度，$r$是质心位置，$lf$是左脚的姿态和位置向量(rpy,xyz)，$rf$是右脚的姿态和位置向量(rpy,xyz)，
		- 类似的，初始化$\dot{x}_{d},\ddot{x}_{d}$
		- 初始化$pose\_anlyIK=[x_{d}, \dot{x}_{d},\ddot{x}_{d}]^T$，并求解IK
		- 质心空间动量$cm=[0,0,0,m\dot{r}]$
		- 初始化$anly\_qv$
		- 计算机器人系统在世界坐标系中关于质心点的空间动量L\_WScm\_W
		- 计算err_pitch，如果较大，则以此为依据增加torsoRd的值
		- 如果sub_phase == jump_touch_down：
			- 速度map到$\dot{q}$
			- $q\gets \dot{q}$
		- 对$v$求导求得$\dot{v}$
		- 对$\dot{v}$限值
- 否则：
	- planSquat(state_des_, state_est)
	- doIK(state_des_)
- 规划手臂
	- P_walk状态：
		- 令$q_{d}$为walk_arm_pose
		- 如果sub_phase == walking
			- Do Nothing
		- 否则：
			- 根据关节差值来更新state_des的$q$和$\dot{q}$
	- P_stand状态：
		- 令$q_{d}=q_{cur}$
	- 其他状态：
		- $q_{d}={0}$
- 计算Tau【这块代码看不明白，应该需要获得电机order才清楚，所以这块代码存在优化空间，例如使用一个映射表来简化代码提高代码可读性】
	- 如果不是双足支撑
		- getTorqueFromPBC：
	- 设置电机控制模式
	- if是左脚触地：
		- PD控制器求解$\tau$？**P、D值直接写死？**
	- elif是右脚触地：
		- PD？
	- else：
		- 将tau_max赋值为max_current？分别代表什么
- 如果不是`squat_quick`，需进行安全检查
- lcm发布目标状态$x_{d}$
### 行走规划
[[状态估计调试寄录#厘清MPC的输入输出]]
- `Trajectory::planWalk(RobotState_t &state_des, RobotState_t &state_est)`：这里`state_est`写为常量更好
- 行走之前的初始化
- 计算旋转圈数
- 躯干姿态`torsoRot_ik`、切换脚时,新悬空脚的yaw角->`lip_to_w_rot`
- 想质心动量变换到`L_t_smoothed`，但是这块是否忽略了太多项？
```cpp
L_t_smoothed[0] = -p_t_st[2] * comv[1] * total_mass_ + cm[0];
L_t_smoothed[1] = p_t_st[2] * comv[0] * total_mass_ + cm[1];
```
- 
## 🚄控制线程
- 初始化
- 主循环：
	- `current_fsm_ptr_`调用onCalTau方法（本质上是调用了wbc的 #UpdateTau方法 ）
	- 将计算得到的$\tau$复制给手臂的`actuation_`
	- lcm发布
### WBC构造函数
- 设置Q、R矩阵：
	- 构造$Q=diag(2000,100,40,30,10,40)\in\mathbb{R}^{6\times 6}$，对应的$x=[q_{x}, q_{y}, ?,\dot{q_{x}}, \dot{q_{y}}, ?]^T$。
	- $R=I_{3\times 3}$
- 调用drake的方法构造LQR，获得矩阵S和K
### 关于wbc的 #onCalTau方法 
- 单独计算手的力矩, only for sim
- 如果是实机，将手臂力矩设为0
- 如果是双足支撑状态：
	- 初始化qv和qv_des
	- 调用UpdateMat
	- 如果处于追踪状态:
		- 如果追踪失败（追踪误差过大），退出追踪状态，并记录追踪失败时的q
	- 否则：
		- 处理失败的情况，并return
	- 实例化drake的求解器prog
	- 创建决策变量：
		- qdd、lambda、beta、u_com **//TODO: 分别指代什么？**
	- 调用 #CreateQP方法 创建QP问题
	- 求解QP
	- 提取求解的变量
	- lcm发布wbc求解的细节
- 否则：
	- 将state_des_.tau赋值给tau_sol_
- `tau << tau_sol_, tau_arm;`
- lcm pub扭矩
### 🐕‍🦺关于 #CreateQP方法 
> Ref：“Optimization Based Full Body Control for the Arlas Robot”

主要就是根据上述论文，构建一个统一的QP问题来实现“WBC”，对于不同的任务
、约束$Ax=b$，可以写成$\frac{1}{2}\mid\mid Ax-b \mid\mid^2$，令$Q=A^TA,\ g=-A^Tb$，可将其变为QP形式为$\frac{1}{2}x^TQx+g^Tx$，分配不同的权重（参考论文中的公式(2)）:
$$
A=\left[
\begin{array}{cl}
w_{0}A_{0} \\
w_{1}A_{1} \\
\dots \\
w_{n}A_{n}
\end{array}
\right],
b=\left[
\begin{array}{cl}
w_{0}b_{0} \\
w_{1}b_{1} \\
\dots \\
w_{n}b_{n}
\end{array}
\right]
$$
在代码中，将以下几个约束构建为QP问题：
1. 足端加速度：$\ddot{x}=J(q)\ddot{q}+\dot{J}(q, \dot{q})\dot{q}$
- 给定$\ddot{x}_{d}$：**【30，10等固定的？】**
$$\ddot{x}_{d}=\left[ \begin{array}{cl}
^b\ddot{r} \\
^{lf}\ddot{q} \\
^{rf}\ddot{q} 
\end{array} \right]=
\left[ \begin{array}{cl}
30(^b{r}_{d}-^b{r})+10(^b\dot{r}_{d}-^b\dot{r})+^b\ddot{r}_{d} \\
10(^{lf}q_{d}-^{lf}q)+^{lf}\ddot{q}_{d} \\
10(^{rf}q_{d}-^{rf}q)+^{rf}\ddot{q}_{d} 
\end{array} \right]
$$
- 通过drake相关函数计算：Jd_qd$\gets \dot{J}(q, \dot{q})\dot{q}$以及$J\_{ep}\gets J(q)$
- 因此$Q_{\ddot{x}}=J^TJw_{\ddot{x}}$，$b_{\ddot{x}}=-J^T(\ddot{x}_{d}-Jd\_{qd})w_{\ddot{x}}$
2. 质心加速度：类似1。
3. beta相关：待补充
4. `phi_T_f_`相关：待补充
5. `phi_T_a_`相关：待补充
6. 摩擦锥约束：待补充
7. 根据是否为腾空项，限制beta值
## ⏱状态估计线程 
- 状态为$x=[q,\dot{q}]^T$和带arm的$x_{with\_arm}=[q_{with\_arm},\dot{q}_{with\_arm}]^T$
- 初始化sensor_data_joint, sensor_data_motor **【二者有何区别？】**
- 读取传感器信息， #StateEstimation类 初始化
- 进入循环（线程）：
	- 线程锁处理
	- 存放实际下发的$\tau$到 state_des_.tau中
	- 如果FLAGS_real：
		- g_plant_with_arm设置actuation_input_port为$\tau$
		- // 直接显示规划的姿态-【默认不开启】
		- 仿真器调用AdvanceTo方法将仿真时间推进到指定的时间点（实际上只是进行了一步forward）
		- 从g_plant_with_arm中获取状态信息
		- if FLAGS_rm_est：
			- 调用 #updateStateWithSimQV方法
		- else：
			- 从状态里读取motor状态->关节状态
			- 状态估计器更新（卡尔曼滤波等，涉及 #Update方法 ）
	- 否则：
		- hw_ptr分别调用Update、readSensor、motor2joint方法
		- 状态估计器更新（卡尔曼滤波等，涉及 #Update方法 ）
- 更新状态估计值
- 如果FLAGS_cal_time：
	- 使用lcm发布状态估计线程的耗时
### #StateEstimation类
#### #UpdatePhase
处理了`相位更新`的逻辑。**【但是为什么只处理了P_jump的逻辑？】**（处理了的，只是非jump的时候默认**估计相**直接follow**目标相**）
#### #UpdateQV
> 先将IMU中的数据进行从imu device到base frame的变换。再融合关节角度和IMU角度数据，结合接触点绝对位置，获得机器人浮动基状态估计。

流程：
- body姿态四元数赋值：初始化时，存在求逆过程，相当于初始化时强制姿态$yaw=0$，与世界坐标系的yaw对齐
- 将IMU传感器量赋值给sensori_data_，并且将传感器量转换到世界坐标系下
- lcm发布传感器量
- 状态估计赋值：
$$
_{e}^W\dot{v}_{k}=\left[\begin{array}{\cl}
\frac{_{s}^{W}w-_{e}^{W}\dot{v}_{k-1}}{dt} \\
[_{s}^Wa_{0},0,_{s}^Wa_{2}]^T \\
\ddot{q}_{j}\in \mathbb{R}^{n_{a}}
\end{array}\right]\in \mathbb{R}^{6+n_{a}}
$$
$$
_{e}^Wq^b=\left[
\begin{array}{cl}
_{s}^WQ^b \\
[base\_in\_w] \in\mathbb{R}^3 \\
q_{j}\in \mathbb{R}^{n_{a}}
\end{array}
\right]\in\mathbb{R}^{7+n_{a}}
$$
$$
_{e}^Wv^b=\left[
\begin{array}{cl}
_{s}^Ww^b \\
[base\_in\_w差分]\in\mathbb{R}^3 \\
\dot{q}_{j}\in \mathbb{R}^{n_{a}}
\end{array}
\right]\in\mathbb{R}^{7+n_{a}}
$$

- 更新arm的$q,v,\dot{v}$
- 初始化$qv=[_{e}^Wq^b,\ _{e}^Wv^b]^T$
- 如果**估计相**处于腾空到触地的状态：【假设左脚触地】
	- 速度积分获得位置
	- $plant.qv \gets qv$
	- 获取$^Wp^{lf}$，并赋值给`state_est.walk_touch.contact`（令其为$^WC$）**【还计算了$^Wp^{rf}$，但是没有用？】**
	- `anchor_pos`$\gets ^Wp^{lf}$ **【假设左脚触地？这是不是一个强假设？】**
- 在处于准备跳跃相的前1.0s内，将**估计**的足端接触点`contact`的高度值从`anchor_pos[2]`逐步减小为0
- $plant.qv \gets qv$
- 如果**目标相**是双足触地：
	- 如果**估计相**是飞行相
		- 直接对qv积分
	- 如果**估计相**不是飞行相：
		- 分别获取左右脚在世界坐标系下的`位姿`变换：
		- 分别获取躯干在左右脚坐标系下的`位姿`变换
		- 根据**估计相**的接触脚是左脚还是右脚获取$^Wp^b$，$^Wp^b=^WR^{if}\ ^{if}p^b+^WC,\ i=\{l,r\}$
		- 基于$^Wp^b$更新qv
- 否则：
	- 如果接触足发生变化：
		- 根据当前**估计**的接触足计算$^Wp^b=^WR^{if}\ ^{if}p^b+^WC,\ i=\{l,r\}$
		- 根据**目标**接触足的接触点位置（强制设置接触点的高度为0）:$^WC=[^Wp^{if}_{x},^Wp^{if}_{y},0]^T,\ i=\{l,r\}$
		- 将目标接触相赋值给估计的接触相：$_{e}P\gets _{d}P$
	- 否则（没有变化）：【此时处于单足触地的过程中】
		- 如果**目标**是右接触：$^Wp^b=^{W}R^{rl}\cdot ^{rf}p^{b}+^WC$**【目标是右接触为什么不根据左脚来更新？if语句内是否应该改为估计的接触足？】**【A：因为这里的接触足是plan给定的，而前面的跳跃部分则是估计给的】
		- 如果目标是左接触：同理
	- 基于$^Wp^b$更新qv
- 发布`state/est/base_in_foot`：在世界坐标系下的躯体到左右脚点的位置向量：$[^{b}p^{if}]_{W},\ i=\{l,r\}$
#### #UpdateStateWithQV
> 将估计状态的qv给plant，然后从plant获取其余运动学、动力学状态变量
- $qv\gets[_{e}q,_{e}v]^T$
- plant $\gets qv$
- state $\gets$ plant
#### #Update
> 状态估计 通过预期值和传感器值，根据上一次状态估计值输出当前状态估计值
- 根据关节电流进行足端接触力估计
- 臀部Roll电机滤波【TODO：后面有用到吗】
- 更新相位 #UpdatePhase
- 获取浮动基状态估计 #UpdateQV
- 打印突变更新
- 如果是从腾空到触地的一帧，filter->setBaseState_(qv);
- 获取**解耦状态**`decoup_states`
- 调用 #UpdateStateWithQV  ，根据state_est_中qpos和qvel，借助drake utilities进行动力学计算，计算state_est_中其余部分
- 在腾空态直接使用 imu-acc作为质心加速度的估计
- 根据足端接触状态计算`p_st`
- 调用滤波器的 #comFiltering 方法，对质心的位置速度$q_{com}=[p,v]^T$进行滤波，某次测试z轴位置和速度滤波结果如下图所示，主要是速度差异相对较大（达到了0.08m/s）：
- ![|350](bias_between_x_and_filtered_pz.png)![|250](bias_between_x_and_filtered_vz.png)
- lcm发布
### KalmanEstimate类
> 基于论文“Decoupled State Estimation for Humanoid Using Full-Body Dynamics”[[状态估计#DecoupledEstimator]]

- Q&A：
	- 成员函数getBaseF和getBaseF2内容一致，只是在四元数是用Vec4d还是Quaterniond来表示的区别，可以简化：一是统一输入，二是进行函数重载，在内部调用另一个函数。
### ⁉Q&A
- 为什么要用两种plant？："g_plant" and "g_plant_with_arm"
	- arm是为了可视化
- 状态估计的类的数据成员的命名似乎不规范或者与其他代码风格不一致（下划线）
- `uint32_t n_ep = end_frames_name.size();`中n_ep代表什么?
	- 躯干+左右足的数量（3）
- kV和kQdot的区别是什么？
- 大部分代码似乎都没有使用常量引用，既不安全，也不便于理解？
## 🧠MPC线程
调用`Update_fp`函数，进行数据交换，涉及：
[[状态估计调试寄录#厘清MPC的输入输出]]

# 3. 其余模块
[[🤖plantIK]]