# Pipeline
- [x] 1. add 8 points,  test stand phase
- [ ] 2. add toe contact, test
- [ ] 3. add torso, test
# Step 1 - find out the struct
## 关于mode
- `ModelSetting`:  config contact frames(3 or 6 Dof)
- use `modeNumber2StanceLeg` function trans mode to `contactflag`,used in
	- humanoid Controller
	- humanoid Visualizer
	- state estimate
	- #SwingTrajectoryPlanner: modeSequence->contactflagsStocks
	- SwitchedModelReferenceManager
	- WbcBase:  count contact number, and build tasks
		- formulateNoContactMotionTask
		- formulateFrictionConeTask
		- formulateSwingLegTask
- `stanceLeg2ModeNumber`:formulateFrictionConeTask
	- For legged-robot, order the vector as binary code. _So the code of humanoid below is error_->is right in fact!  Because the order is \[l_toe, r_toe, l_heel, r_heel\]
```cpp
inline size_t stanceLeg2ModeNumber(const contact_flag_t& stanceLegs) {
return static_cast<size_t>(stanceLegs[0]) + 2 * static_cast<size_t>(stanceLegs[3]);
}
```
## 函数
### SwingTrajectoryPlanner
- modeSequence->contactflagsStocks->start and end time idx of per leg->generate feetHeightTrajectories:
	- scaling to 0-1.0
	- build node（time+pos_z+vel_z）
	- midHeight=maxHeight+scaling\*swingHeight
	- fly: liftOff+touchDown(CubicSpline::Node)+midHeight->feetHeightTrajectories
	- stance: liftOff+touchDown(CubicSpline::Node)+liftOffHeight->feetHeightTrajectories
事实上，这里有3个关于update函数的重载，计算了每条腿stance->fly->stance的3次样条曲线的node序列。
接触点对cost的影响：
- initializeInputCostWeight：
	- forwardKinematics
	- Updates the position of each frame contained in the model.
	- 计算所有接触点雅各比$^bJ^{c_i}\in \mathbb{R}^{24*n_{a}}$.
	- 加载$R$矩阵，$R=[R_{f}, R_{j}]\in\mathbb{R}^{n_{i} \times n_{i}}$. 其中，$n_{i}=3*n_{3dof}+6*n_{6dof}+n_{j}$, in `createCentroidalModelInfo` function.因此，对于4点接触而言$R_{f} \in \mathbb{R}^{12\times 12}$.
	- $R^{'}_{j}={^bJ^{c_i}}^T\ R_{j}\ ^bJ^{c_i}$->将eef（接触点）的速度（任务空间）映射为关节速度：**因此$R_{j}$的维度12->24**，对应的物理量为各个接触点的xyz速度.
### setupOptimalControlProblem(Humanoid)
- 初始化PinocchioInterface
- 初始化质心模型info
- 实例化飞行腿规划器：用于构造mode schedule manager
- 初始化mode schedule manager
- 初始化Optimal control problem
	- 构建动力学模型
	- 添加成本项：状态和输入（Q&R）
	- 添加EEF约束项
		- 摩擦锥：可选择硬约束还是软约束（RBF）
		- 等式约束：
			- 零力约束
			- 零速度约束
			- NormalVelocityConstraint
			- 滚转角约束（需要给其中一个接触点添加约束）
		- 软约束：
			- Self-collision avoidance constraint
	- 预计算
- 设置Rollout
- 初始化

> Note: 在bipednterface里，等式约束为：零力约束+`零力矩约束`+`零空间速度约束`+NormalVelocityConstraint.没有考虑摩擦锥约束以及滚转角约束。
## QA
不明白这里三次多项式系数是如何推导的：
```cpp
CubicSpline::CubicSpline(Node start, Node end) {
  assert(start.time < end.time);
  t0_ = start.time;
  t1_ = end.time;
  dt_ = end.time - start.time;

  scalar_t dp = end.position - start.position;
  scalar_t dv = end.velocity - start.velocity;

  dc0_ = 0.0;
  dc1_ = start.velocity;
  dc2_ = -(3.0 * start.velocity + dv);
  dc3_ = (2.0 * start.velocity + dv);

  c0_ = dc0_ * dt_ + start.position;
  c1_ = dc1_ * dt_;
  c2_ = dc2_ * dt_ + 3.0 * dp;
  c3_ = dc3_ * dt_ - 2.0 * dp;
}
```

# Step2-Implement
## 0402
- [ ] add 8 points
	- [x] 修改contactNames6DoF为3DoF
		- [x] setupOptimalConrolProblem
		- [x] initializeInputCostWeight
		- [x] loadModelSettings
		- [x] 修改配置文件中R矩阵维度
		- [x] 改mode相关
			- [x] modeNumber2StanceLeg
			- [x] stanceLeg2ModeNumber
		- [ ] Dummynode
			- [ ] publisher轨迹
	- [ ] swingTrajectory
		- [ ] 初始化numFeet为8
- [ ] test stand phase
## 0407
- Humanoid的mpc用的是SQP方法


- [ ] Dummynode
	- [ ] publisher轨迹

- input的dim：
	- ec4539f15996d647aca1573def5ce68e734101af：24

| commit                                   | inputDim             |
| ---------------------------------------- | -------------------- |
| ec4539f15996d647aca1573def5ce68e734101af | 24                   |
| 213cdd7d70e04152808345b5d68f8c4f9da27c6a | 24                   |
| 21e82f589319908fc3fac3f92fbcacbd7ea37b18 | 36(cheat controller) |
| dev/mpc-8cp                              | 36                   |
|                                          |                      |
# 0408
- 目标：实现8点接触mpc-dummyloop正常运行
- 现状：已实现8点接触的mpc-dummyloop，但是报错
- 手段：先实现4点接触的mpc-dummyloop，在该基础上实现8点接触
## 排查4点接触mpc-dummyloop错误：
之前写的8点接触有问题，于是在humanoid这个库的基础上先尝试实现4点接触的dummyloop。运行后显示段错误，发现是wbc在`0c8e368a0f3b55d72847efea1b4786fb440450ff`这个commit之后改为了8点接触的wbc，使用同一个inteface的话input的维度对不上，于是回退版本，但运行mpc后（经王飙提醒在task.info里打开若干debug的flag）显示rank不对，将mpc从ddp换为sqp后，mpc不再报错【暂时没有细究原因】，但是dummynode报段错误，dummynode替换为huamnoid_controller后可以正常运行，说明仅仅是dummynode有误。去除可视化部分，dummy_node正常。经排查，是传入的PinocchioEndEffectorKinematics在初始化时错误传入了6dof的接触点名，修改后一切正常。
## 在4点基础上做8点接触
查出是在下面这块代码报错：
```cpp
eeNormalVelConConfigs_[i] = eeNormalVelConConfig(i);
```
追溯：eeNormalVelConConfig`->`swingTrajectoryPlanner::getZvelocityConstraint`->`feetHeightTrajectories_\[leg\]\[index\].velocity(time)当leg=4时报错，推测`eetHeightTrajectories_`的大小为4，访问越界导致段错误。
最后发现是在`HumanoidInterface`里swingTrajectoryPlanner初始化时，`numFeet_`被（手动）设置为了4。修改后8点mpc-dummyloop一切正常。

# 0409-步态设计
[[👣步态分析]]

# 0411-wbc-mpc联调
- 修复站立wbc成本项
- 修复mpc中初值问题
- 发现mpc的$Q_{base\_\theta\_y}$改小之后机器人会往后仰

# 0412-查bug
- mpc本身预测的就会振荡，周期在1.5-1.6s左右

# 0418-侧滑
经分析发现是足端存在侧滑的力，而mujoco的摩擦系数太小，因此需要修改mujoco模型：
```xml
<option impratio="30" />
```
该属性确定椭圆摩擦锥的摩擦与法向约束阻抗之比。 solimp 的设置确定所有接触尺寸的单个阻抗值，然后由该属性进行调制。设置大于 1 会导致摩擦力比法向力“更硬”，具有防止滑动的一般效果，而不增加实际摩擦系数。对于金字塔摩擦锥，情况更为复杂，因为金字塔近似在每个基向量内混合了法向维度和摩擦维度；但该属性的整体效果在性质上是相似的。

friction: real(3), “1 0.005 0.0001”

Contact friction parameters for dynamically generated contact pairs. The first number is the **sliding friction**, acting along both axes of the tangent plane. The second number is the torsional friction, acting around the contact normal. The third number is the rolling friction, acting around both axes of the tangent plane. The friction parameters for the contact pair are combined depending on the solmix and priority attributes, as explained in [Contact parameters](https://mujoco.readthedocs.io/en/latest/modeling.html#ccontact).

# 0420-实物测试准备
- [ ] 实物上测试ocs2：ocs2直接接入原kuavo，待补充
- [ ] 实物上测试ocs2+新wbc：接入kuavo，kuavo控制硬件，业已完备
- [ ] 带双足支撑相的步态：优化控制效果

# 0423-进展
- 合并可以正常跑mujoco的分支和正常跑drake仿真的分支
- huamnoid_interface_drake包接入:
	- 踝关节解算程序
	- PID参数
	- 预定义的手臂关节角,整理为KuavoSetting类
# 0425-进展
- 调试出一套较为稳定的walk/trot/jump参数，经测试，接触力追踪项不可或缺，否则运动效果较差
- 经测试，centroidalModelType参数改为0（即全质心动力学）后跳跃效果有显著提高，但行走时效果较差，稳定性降低
- 上述稳定性问题可能与质心task的错误有关，目前通院方面也在着手修改，主要在于不太清楚在pinocchio中如何计算质心雅可比的时间导数
- 测试mpc线程设置与求解频率的关系，以期找到最合适的设置
- ![[mpc计算频率.png]]
- 完善huamnoid_interface_drake包，可以基于此类获得全部参数
# 0426-进展
- [x] 质心动量task[[🏂WBC#质心Task改进]]

# 0427-进展

```bash
sudo apt install ros-noetic-xacro
```

# 月小结
有了上个月的探索和积累，对ocs2更加熟悉，因此进行这个月的任务相对轻松不少。
完成的任务有：
-  mpc单腿四个接触点轨迹优化
- 改进行走轨迹优化实现脚跟着地脚尖离地
- 实现接近直腿行走的轨迹优化
- 拟人步态仿真调通
- 调试mujoco
- 调试mpc、wbc

# 完善拟人步态与步态规划
## 分析
[[👣步态分析#3. 根据行走速度设置脚后跟抬起角度]]
## 实现
基于上述分析，需要验证步态切换的方法。
### 验证
经验证，使用`insertModeSequenceTemplate`方法进行步态切换会插入一个站立（SS）的中间状态，因此不能直接使用，需要进行一定修改。