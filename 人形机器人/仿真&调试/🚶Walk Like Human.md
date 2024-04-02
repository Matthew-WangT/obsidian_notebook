# Pipeline
1. add 8 points,  test stand phase
2. add toe contact, test
3. add torso, test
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
	- For legged-robot, order the vector as binary code. So the code of humanoid below is error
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
	- 计算所有接触点雅各比$^bJ^{c_i}$
	- 加载$R$矩阵，$R=[R_{f}, R_{j}]$
	- $R^{'}_{j}={^bJ^{c_i}}^T\ R_{j}\ ^bJ^{c_i}$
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
	- [ ] 修改contactNames6DoF为3DoF
		- [x] setupOptimalConrolProblem
		- [ ] initializeInputCostWeight
		- [ ] loadModelSettings
- [ ] test stand phase
