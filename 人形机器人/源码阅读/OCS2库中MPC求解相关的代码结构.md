# 1. MPC求解

## 1.1 MPC类
MPC有一个抽象类，所有类型的MPC都是其派生类，并重载`calculateController`方法，该方法调用求解器的run函数，并判断是否使用冷启动。当使用Ros时，在mpc_ros_interface类中的关于观测的回调函数中调用`calculateController`方法。
![[mpc_base.png]]

## 1.2 Solver类
不同的MPC都有与类型相对应的求解器类，并共同派生于
![[mpc_solver.png]]
# 参数设置
- OptimalControlProblem设置完成，开始计算后，（源码版本）无法直接修改控制参数。引入Reference Manager 和Solver Synchronized Modules，保证迭代的完整性，并且实时更新。 
- 访问最优控制参数（成本、约束、动力学等），应按照以下方法： 
1. 建立一个同步模块的共享指针； 
2. 共享参数（成本、约束、动力学等）实例地址； 
3. 采用SolverBase::setReferenceManager或SolverBase::addSynchronizedModule,或SolverBase::setSynchronizedModules将其设置成求解器。 
MPC中，每个同步模块应该只有一个实例。 
## A）参考管理器接口Reference Manager Interface 
参考管理接口采用ReferenceManager基类，修饰类decorator class有： 
ReferenceManagerRos：扩展到ROS通信； LoopshapingReferenceManager：扩展到环形最优问题。 ReferenceManagerInterface为目标轨迹和切换系统的模式序列建立了一个通用接口，COS2求解器在迭代之前调用preSolverRun()。 避免preSolverRun()函数进行复杂操作。尽量在不同线程中处理参数并保存在缓冲区内存BufferedValue，通过地址交换实现数据参数更新。 
## B）求解器同步模块Solver Synchronized Modules
求解器同步模块适用于通用应用程序，只有两个纯虚函数preSolverRun（迭代前使用）和postSolverRun（迭代后使用）。preSolverRun()函数可以访问最新更新的ReferenceManagerInterface。postSolverRun()可以访问MPC的结果。
避免preSolverRun()和postSolverRun()函数进行复杂操作。尽量在不同线程中处理参数并保存在缓冲区内存BufferedValue，通过地址交换实现数据参数更新。
