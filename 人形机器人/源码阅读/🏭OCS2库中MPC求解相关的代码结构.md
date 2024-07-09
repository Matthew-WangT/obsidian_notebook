# 1. MPC求解

## 1.1 MPC类
MPC有一个抽象类，所有类型的MPC都是其派生类，并重载`calculateController`方法，该方法调用求解器（是MPC类的成员）的run函数，并判断是否使用冷启动。当使用Ros时，在mpc_ros_interface类中关于观测的回调函数中调用`calculateController`方法。
![[mpc_base.png]]

## 1.2 Solver类
不同的MPC都有与类型相对应的求解器类，并共同派生于SolverBase抽象类。每计算一次MPC前，都调用Run方法，其中`preRun`和`runImpl`为虚函数，`runImpl`需要在派生类里重写，但是`preRun`不必【DDP重写了该方法，这是不必要的】。`preRun`调用了下文参考管理器中的相关方法，用于在调用求解器前重新设置参考、步态等。
![[mpc_solver.png]]
## 1.3 mpc-mrt类
下图给出了在一次完整的mpc调用中，mpc、mrt和interface类的关系。
![[mpc节点.png]]
# 2. 参数设置
- OptimalControlProblem设置完成，开始计算后，（源码版本）无法直接修改控制参数。引入Reference Manager 和Solver Synchronized Modules，保证迭代的完整性，并且实时更新。 
- 访问最优控制参数（成本、约束、动力学等），应按照以下方法： 
1. 建立一个同步模块的共享指针； 
2. 共享参数（成本、约束、动力学等）实例地址； 
3. 采用SolverBase::setReferenceManager或SolverBase::addSynchronizedModule,或SolverBase::setSynchronizedModules设置或添加。 
MPC中，每个同步模块应该只有一个实例。 
## 2.1 参考管理器接口Reference Manager Interface 
参考管理接口采用ReferenceManagerInterface基类，修饰类decorator class有： 
`ReferenceManagerRos`：扩展到ROS通信； LoopshapingReferenceManager：扩展到环形最优问题。 ReferenceManagerInterface为目标轨迹和切换系统的模式序列建立了一个通用接口，COS2求解器在迭代之前调用preSolverRun()。 避免preSolverRun()函数进行复杂操作。尽量在不同线程中处理参数并保存在缓冲区内存BufferedValue，通过地址交换实现数据参数更新。 
![[ReferenceManager继承关系.png]]
## 2.2 ⏱求解器同步模块Solver Synchronized Modules
求解器同步模块适用于通用应用程序，只有两个纯虚函数preSolverRun（迭代前使用）和postSolverRun（迭代后使用）。preSolverRun()函数可以访问最新更新的ReferenceManagerInterface。postSolverRun()可以访问MPC的结果。
避免preSolverRun()和postSolverRun()函数进行复杂操作。尽量在不同线程中处理参数并保存在缓冲区内存BufferedValue，通过地址交换实现数据参数更新。
当前MPC仅包含一个`GaitReciever`这一继承自求解器同步模块的子类，用于接收足端步态序列，并在`preSolverRun`方法中做简单的逻辑处理。
二者都会通过调用参考管理器接口SwitchedModelReferenceManager对目标位置、步态以及足端轨迹进行设置或调整，下图是参考管理器的一些关键成员变量和成员函数。
![][reference类图.jpg]

## 2.3 二者关系
下图给出了ReferenceManager和求解器同步模块在MPC求解中的依赖或调用关系。

![[MPC求解调用关系.png]]

# 4. 关于新增手臂接口
## 4.1 目标
实现规划层对手臂的控制，用于抓取。
## 4.2 要求
- 能接收VR手套软件包数据并控制（关节指令）
- 能接收上层规划层控制指令（末端指令）
- 应该能对控制精度、控制维度进行调整
- 灵巧手抓取接口？
## 4.3 任务分析
- 

| 项目  | 描述  | 备注  |
| --- | --- | --- |
| 目标  |     |     |
