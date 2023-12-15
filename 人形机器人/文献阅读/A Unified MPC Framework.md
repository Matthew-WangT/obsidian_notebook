## 系统建模
* formulating a single multi-contact optimal control problem. augmenting the robot’s centroidal dynamics with the manipulated-object dynamics.
* We model the hybrid nature of a generic multi-limbed mobile manipulator as a **switched system**, the switched nature of our dynamic locomotion/manipulation setup is captured in the constraints rather than in the system dynamics.

1. 质心动力学模型与牛顿-欧拉方程的联系
* In fact, with the proper transformation applied to (2a), one could equivalently retrieve the Newton-Euler equations applied at the robot’s center of mass (CoM), or the centroidal dynamics [27]
* 把CMM矩阵分为floatingbase部分和关节部分，从而实现把躯干角速度用质心角动量表示，

2. 为了处理操作问题，考虑操作物体的动力学，把操作物体的状态变量与操作物体系统的动力学，考虑到系统状态方程当中

3. 关机扭矩约束不考虑加速度、速度，只考虑接触力、重力

4. switched system需要预定义接触点时间序列

## 求解器
基于增广拉格朗日法/乘子法的SLQ-MPC，来处理不等式约束
we propose a novel inequality-constrained SLQ-MPC algorithm based on an augmented-Lagrangian formulation [29].


## WBC与MPC
1. WBC不跟踪优化的足底力，而是跟踪躯干轨迹
It is worth noting that we do not aim to directly track the optimal ground reaction forces; instead, we capture their influence by tracking the reference motion they induce on the base.

2. MPC输出结果输入到WBC的流程
* It is also important to highlight the conversions needed to couple the MPC output solutions with the WBC tracking tasks.
* WBC需要得到关节位置、速度、加速度，末端点位置、速度、加速度；位置、速度项直接读取MPC结果得到，加速度项转换得到
* MPC输出的关节轨迹差分，得到关节加速度
* 足端的末端点加速度由雅可比微分公式得到，$\ddot{r}_{c_{i}}=J_{c_i}\ddot{q}_{j}+\dot{J}_{c_{i}}\dot{q}_j$
* 躯干加速度由质心动力学微分公式得到，$\ddot{q}_b=A_b^{-1}(\dot{h}_{com}-\dot{A}\dot{q}-\dot{A}_j\ddot{q}_j)$
* 躯干加速度不是直接由base微分得到，原因可能是MPC解得的躯干速度不光滑，微分结果有噪声？

## 优化问题的代码形式
#### drake中的优化问题：
1. 主要包括 优化问题、优化变量、约束、代价函数 四个要素，其中约束和代价函数都可以由同样的评估器(evaluator)构建，drake中约束与代价函数可以相互转化
2. drake中优化问题的代码构建
* prog = MathematicalProgram()
* x = prog.NewContinuousVariables( dim )
* constraints = prog.AddConstraint( xxx )
* cost = prog.AddCost( xxx )
* xxx 为各类形式的评估器，可以由 矩阵、符号表达式、非线性函数 构建

#### ocs2中的优化问题：以代码示例 ocs2_legged_robot、论文 A_Unified_MPC_XXX 为例
1. 主要包括 代价函数、软约束、约束、拉格朗日算符、动态方程、参考轨迹，动态方程定义了**系统流图 xdot=f(x,u)**，可以由多种方式构建，如 矩阵、SystemDynamicsBase类。复杂的状态方程一般由SystemDynamicsBase类构建，如LeggedRobotDynamicsAD。

2. ocs2中优化问题的代码构建
problemPtr_.reset(new OptimalControlProblem)
  problemPtr_->dynamicsPtr = std::move(dynamicsPtr);
  problemPtr_->costPtr->add("baseTrackingCost", getBaseTrackingCost(taskFile, centroidalModelInfo_, false));
      problemPtr_->inequalityConstraintPtr->add(footName + "_frictionCone", getFrictionConeConstraint(i, frictionCoefficient));

3. ocs2_legged_robot中dynamics的代码构建
* 继承SystemDynamicsBase构建一个类，提供 computeFlowMap() 与 linearApproximation() 函数
* computeFlowMap() 用于根据系统流图 xdot=f(x,u) 和 数据x、u 计算得到 数据xdot
* linearApproximation() 用于得到非线性函数 f(x,u) 的一阶近似 f(x,u) = dfdx dx + dfdu du + f
* **非线性函数 f(x,u) 的一阶近似** 的存储方式为，使用结构体 VectorFunctionLinearApproximation 存储函数系数数据 dfdx、dfdu、f，其中 dfdx、dfdu 为雅可比矩阵或drake中AutoDiff变量的梯度Gradient
* dynamicsPtr.reset(new LeggedRobotDynamicsAD(*pinocchioInterfacePtr_, centroidalModelInfo_, modelName, modelSettings_));

3. LeggedRobotDynamicsAD 的代码构建
* LeggedRobotDynamicsAD 实质为 PinocchioCentroidalDynamicsAD，定义了 Centroidal Dynamics 想要的 x、u 与系统流图
* PinocchioCentroidalDynamicsAD 的 systemFlowMapCppAdInterfacePtr_ 定义了系统流图
* systemFlowMapCppAdInterfacePtr_.reset(new CppAdInterface(systemFlowMapFunc, info.stateDim + info.inputDim, modelName + "_systemFlowMap", modelFolder));
* systemFlowMapFunc 的 getValueCppAd() 函数定义了系统流图

4. getValueCppAd() 定义系统流图的过程
* getNormalizedCentroidalMomentumRate() 完成了 [1] 式 (3) 的计算
* getPinocchioJointVelocity() 完成了 [1] 式 (5)、(6) 的计算
 [1] 中式 (3) 出现变量 $r_{com,c_i}$，但 PinocchioCentroidalDynamicsAD 中并未包含该状态变量，因为 getNormalizedCentroidalMomentumRate 中的 getPositionComToContactPointInWorldFrame() 函数完成了 $r_{com,c_i}=f(q,i)$ 的映射，因此 $r_{com,c_i}$不是优化问题的状态变量

5. model, data, taskfile
* Pinocchio model -> plant
* Pinocchio data -> plant_context
* taskfile：统一定义了优化问题的维数、求解形式、选用模型等

---
[1] A Unified MPC Framework for Whole-Body Dynamic Locomotion and Manipulation](https://ieeexplore.ieee.org/ielaam/7083369/9399748/9387121-aam.pdf)

