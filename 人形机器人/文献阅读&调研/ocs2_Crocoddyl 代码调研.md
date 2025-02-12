# 优化问题的代码形式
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
* [1] 中式 (3) 出现变量 $r_{com,c_i}$，但 PinocchioCentroidalDynamicsAD 中并未包含该状态变量，因为 getNormalizedCentroidalMomentumRate 中的 getPositionComToContactPointInWorldFrame() 函数完成了 $r_{com,c_i}=f(q,i)$ 的映射，因此 $r_{com,c_i}$不是优化问题的状态变量

5. model, data, taskfile
* Pinocchio model -> plant
* Pinocchio data -> plant_context
* taskfile：统一定义了优化问题的维数、求解形式、选用模型等


# MPC_MRT_interface 调用DDP的过程
LeggedRobotDdpMpcNode.cpp -> GaussNewtonDDP_MPC.h -> (SLQ.h/iLQR.h) -> GaussNewtonDDP.h

LeggedRobotDdpMpcNode main函数中，
* 新建 LeggedRobotInterface 类，完成动力学建模、优化任务设置加载
* 新建 GaussNewtonDDP_MPC 类，完成优化问题建立、求解设置
* 新建 MPC_ROS_Interface 类，输出MPC结果到ros

LeggedRobotDummyNode main函数中，
* 新建 MRT_ROS_Interface 类，从ros接收MPC结果
* 新建 MRT_ROS_Dummy_Loop 类，根据MPC结果进行运动控制与仿真

