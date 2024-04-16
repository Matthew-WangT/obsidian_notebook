# 求解器
OC2提供的求解器：
- SLQ: Continuous-time domain constrained DDP. 
- iLQR: Discrete-time domain constrained DDP. 
- SQP: Multiple-shooting algorithm based on HPIPM. 
- SLP: Sequential Linear Programming based on PIPG. 
- IPM: Multiple-shooting algorithm based on nonlinear interior point method.
# OCS2最优控制模块

## 1. OCS2 接口
- **MPC** Interface ： 设计MPC求解器接口
- #MRT (Model Reference Tracking) Interface：模型参考轨迹及状态接口 ^1c62ab
## 2.建立求解器 
根据最优理论的成分建立：
- 成本函数cost
- 软约束soft constraints
- 硬约束(hard) constraints
- 动力学模型dynamics
- 预计算pre-computation。 
一般情况下，成本函数+软/硬约束在三个部分定义： 
1. 离散的中间点intermediate 
2. 切换时间prejump time 
3. 末端时间final time 
最优问题结构体OptimalControlProblem：可模块添加，标志位isActive确定是否激活
### 2.1 成本函数cost 
- 对应函数文件ocs2_core/cost。 
离散的中间点intermediate成本函数具有两个成员集合： 
1. StateInputCostCollection::costPtr：时间、状态量和输入成员集合 
2. StateCostCollection::stateCostPtr：时间和状态量输入成员集合 
切换时间prejump time只有一个成员集合： 
- OptimalControlProblem::stateCostPtr: 时间和状态量输入成员集合 
末端时间final time成本函数只有一个成员集合：
- StateCostCollection::finalCostPtr: 时间和状态量输入成员集合 
成本函数项目应该继承StateCost 和StateInputCost 两个基类，且应该提供成本数值和二次逼近quadratic approximation函数。对于复杂函数（难以求解微分逼近）可使用StateCostCppAd和StateInputCostCppAd两个自动微分派生类，只需要提供成本数值。 
简单示例QuadraticStateCost 和QuadraticStateInputCost。 
最优问题的离散中间点Hession矩阵的求和矩阵必须是正定的。其次，除了PISOC求解器，所有状态的Hession矩阵的求和矩阵必须是半正定的。OCS2提供StateInputCostGaussNewtonAd类采用高斯-牛顿近似法形成正定Hessian。
### 2.2约束Constraints
- 对应函数文件ocs2_core/constraint。 
- 约束函数项目应该继承StateConstraint和StateInputConstraint[[🌟OCS2源码阅读#StateInputSoftConstraint]] 两个基类，且应该提供约束数值和其线性/二次逼近函数。对于复杂函数（难以求解微分逼近）可使用ConstraintCppAd 和StateInputConstraintCppAd两个自动微分派生类，只需要提供约束数值。 
- 简单示例LinearStateConstraint 和 LinearStateInputConstraint。 
#### A）软约束Soft Constraints 
- 软约束采用基于惩罚方法，用户自己定义惩罚函数（对应函数文件ocs2_core/soft_contraint/penalts）。约束函数项目应该继承StateSoftConstraint 和StateInputSoftConstraint 两个基类，提供约束项和惩罚函数形成一个成本函数。 
#### B）硬约束（hard）Constraints 
- 硬约束函数：状态量和输入的等式约束采用投影方法处理；状态量的等式和不等式约束采用relaxed-barrier method或augmented Lagrangian technique 
- 由于硬约束状态量和输入的等式约束采用投影方法，约束的Jaconbin矩阵必须是行满秩，否则只能采用软约束。
### 2.3 动力学Dynamics 
- 动力学项目应该继承SystemDynamicsBase，提供flow-map,jump-map和其一阶微分近似。 
- 对于正则系统，jump-map是一个等式映射，可以是状态的非线性函数。 
- 对于复杂函数（难以求解微分逼近）可使用SystemDynamicsBaseAD自动微分派生类。
### 2.4 预计算 
OCS2对缓存很友好，可以将成本、约束、系统动力学及其近似值之间共享计算，采用PreComputation。 
采用PreComputation::request在估算函数之前给予消息提示操作，设置其方法。
### 2.5参数设置 
- OptimalControlProblem设置完成，开始计算后，无法直接修改控制参数。引入Reference Manager 和Solver Synchronized Modules，保证迭代的完整性，并且实时更新。 
- 访问最优控制参数（成本、约束、动力学等），应按照以下方法： 
1. 建立一个同步模块的共享指针； 
2. 共享参数（成本、约束、动力学等）实例地址； 
3. 采用SolverBase::setReferenceManager或SolverBase::addSynchronizedModule,或SolverBase::setSynchronizedModules将其设置成求解器。 
MPC中，每个同步模块应该只有一个实例。 
#### A）参考管理接口Reference Manager Interface 
参考管理接口采用ReferenceManager基类，修饰类decorator class有： 
ReferenceManagerRos：扩展到ROS通信； LoopshapingReferenceManager：扩展到环形最优问题。 ReferenceManagerInterface为目标轨迹和切换系统的模式序列建立了一个通用接口，COS2求解器在迭代之前调用preSolverRun()。 避免preSolverRun()函数进行复杂操作。尽量在不同线程中处理参数并保存在缓冲区内存BufferedValue，通过地址交换实现数据参数更新。 
#### B）处理器通用模块Solver Synchronized Modules
处理器通用模块适用于通用应用程序，只有两个纯虚函数preSolverRun（迭代前使用）和postSolverRun（迭代后使用）。preSolverRun()函数可以访问最新更新的ReferenceManagerInterface。postSolverRun()可以访问MPC的结果。
避免preSolverRun()和postSolverRun()函数进行复杂操作。尽量在不同线程中处理参数并保存在缓冲区内存BufferedValue，通过地址交换实现数据参数更新。

## refer:
学习OCS2（一） - 尽心用心的文章 - 知乎
https://zhuanlan.zhihu.com/p/642442291
# 源码阅读
[[🌟OCS2源码阅读]]