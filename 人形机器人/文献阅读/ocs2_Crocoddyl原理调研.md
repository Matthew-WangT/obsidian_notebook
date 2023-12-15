
# [paper 1] Inverse-Dynamics MPC via Nullspace Resolution


Indeed, state-of-the-art solvers for sparse linear algebra are not as efficient as factorizing through Riccati recursions 


* MPC and feedback policy
Our previous work [5] also demonstrated that the joint-effort feedback policy computed by the MPC significantly enhanced the tracking of angular momentum, joint efforts, and swing-foot motions. 

* MPC and nullspace efficiency


### 根据驱动器带宽设计控制器增益？？
Alternatively, we can employ the robot’s rigid-body dynamics to model the bandwidth of the full-body system. Despite that, this model neglects the actuation bandwidth. This assumption seems to hold for a wide range of legged robots as we can build feedback controllers even for robots with serial elastic actuators such as ANYmal [5]. Note that the actuation bandwidth is lower in robots with elastic elements.

computes control policies, maps them to the joint-effort space, and sends them to a feedback-policy controller


### pipeline
1. 地形识别； a local terrain elevation map，fuse proprioceptive information (IMU and leg odometry) with LiDAR localization at 400 Hz

2. 落足区域选取，落足点规划；整数规划得到落足点序列，10Hz；QP得到摆动腿轨迹，50Hz

3. 逆动力学MPC+feedback policy；MPC时域1s，MPC点间隔10ms；The feedback-policy 要从MPC policy转换到关节空间？

4. 关节层控制器(控制增益)设计；MPC设计加速度和接触力的反馈增益，再通过动力学转化到关节力矩的反馈增益

5. 通过[5]的MPC设计反馈增益
As reported in our previous work [5], classical whole-body controllers (e.g. [71], [11]) do not track angular momentum accurately. This is related to the nonholonomic nature of the kinetic momenta [1], as Brockett’s theorem [72] suggests that these systems cannot be stabilized with continuous timeinvariant feedback control laws (i.e., a whole-body controller).

Our previous work [5] also demonstrated that the joint-effort feedback policy computed by the MPC significantly enhanced the tracking of angular momentum, joint efforts, and swing-foot motions.


# [paper 2] Agile Maneuvers in Legged Robots: a Predictive Control Approach
However, instead of hand-tuning a set of sub-optimal policies that aim to track an optimal trajectory, we could compute both optimal wholebody motions and their local policies if we plan motions using the full-body dynamics (and DDP)

However, as briefly justified below, we can potentially enable those promises by 1) employing the full-body dynamics of the robot, by 2) following the optimal policy, and by 3) improving the globalization of algorithms for numerical optimal control. 


### Riccati-based state-feedback control
* 通过使用本文控制器，可以在优化层考虑关节扭矩限制、带宽(如何考虑带宽)，进行机器人控制，增强控制性能
It also affects significantly the robot’s stability and its capabilities during the execution of agile maneuvers, and indeed, the ANYmal robot can only execute multiple jumps continuously when it follows the optimal policy computed by our MPC (i.e., via our Riccati-based statefeedback controller). 


### box-FDDP算法算反向传播的时候，顺便算了增益矩阵 K 
Since our optimal control solver (cf. Section III-C) computes the state-feedback gain matrix K as a byproduct of its backward pass, we can build a state-feedback controller that strictly follows the optimal policy π 2 Rnu.

1. 为什么这里是 “its backward pass” ，需要理解 backward pass

2. **驱动器带宽 bandwidth 是如何引入的？**

3. Box-FDDP pipeline：
* 用一些方法求了哈密顿算子 Hamiltonian Q 的近似，考虑dynamics infeasibility  
In similar fashion to the FDDP algorithm [46], Box-FDDP builds a local approximation of the Hamiltonian Q while considering the dynamics infeasibility as:

* 用哈密顿算子的近似再求解一个优化问题，计算得到前馈控制k、反馈增益K，

* 计算反馈增益K需要“控制海塞矩阵”，由求解优化的时候得到，求解方法为投影牛顿法 Projected-Newton QP algorithm



# [paper 3] Crocoddyl: An Efficient and Versatile Framework for Multi-Contact Optimal Control

### 近似计算哈密顿算子的原理
？？
### 如何引入控制器带宽
？？

# [paper 4] An Efficient Optimal Planning and Control Framework For Quadrupedal Locomotion
* 动态规划方法更适合同步计算反馈控制器
These feedback planners are mostly based on the Dynamic Programming (DP) framework rather than the widely used Trajectory Optimization (TO) approaches.






# [lib 1] Crocoddyl
### ddp.hpp 对微分动态规划算法的解释:
* 正向传播根据当前policy执行一轮，得到控制轨迹和状态轨迹
Then, the forward-pass rollouts this new policy by integrating the system dynamics along a tuple of optimized control commands

* 反向传播从轨迹终点反向传播误差信号，计算出policy的更新量
The backward-pass updates locally the quadratic approximation of the problem and computes descent direction. 

### fddp.hpp 解释fddp
bool SolverFDDP::solve()
？？

### 根据调用关系，BoxDDP，FDDP，BoxFDDP是基于DDP的改进
SolverBoxFDDP -> SolverFDDP -> SolverDDP
SolverBoxDDP -> SolverDDP


### 函数理解：
computeGains()
forwardPass()


### 教程理解 Multi-Contact dynamics for biped walking (Talos legs)




# [lib 2] OCS2
### 确认 OCS2 的控制器的含义：
* LinearController implements a time and state dependent controller of the

* StateBasedLinearController
基于接触相位变化调整调用线性控制器LinearController？

### 了解 DDP_HelperFunctions.h 各个函数内容
* void incrementController(scalar_t stepLength, const LinearController& unoptimizedController, LinearController& controller);

### MRT Model Reference Tracking 模块的作用
* 线性插值控制器，根据插值得到状态和输入轨迹
MRT only outputs the optimized state-input pair for the inquiry time based on a linear interpolation of the optimized state-input trajectory

* 状态反馈控制器，根据时间、测量状态得到前馈量和反馈量
the state-based technique evaluates the optimal input using the feedback policy for the given time and state

* ocs2中也有获取控制器gain的部分，也计算了反馈增益？什么论文提到的？legged_control库没用到？
ILQR、SLQ两种方法求解GaussNewtonDDP
ILQR、SLQ继承GaussNewtonDDP，重载实现calculateControllerWorker()
MPC_MRT_Interface::getLinearFeedbackGain(scalar_t time)获取控制器计算反馈量

### GaussNewtonDDP代码理解
void GaussNewtonDDP::runImpl(scalar_t initTime, const vector_t& initState, scalar_t finalTime)



# 需了解概念：
* primal and dual solutions：原问题与对偶问题
* Jacobian and Hessian：Hessian矩阵描述了标量函数的二阶导数信息，而Jacobian矩阵描述了向量值函数的一阶导数信息
* Hamiltonian： 哈密顿算符描述了系统的总能量函数，它通常是系统的动能和势能之和。在经典力学中，哈密顿量 H 对于描述系统的运动、动力学行为和守恒量等非常重要。
* control Hamiltonian function： 控制哈密顿函数，动能、势能、控制量的影响之和， $H(x, \dot{x}, u) = \frac{1}{2} m \dot{x}^2 + V(x) + u \cdot f(x)$
* HJB方程： 在微分动态规划中，哈密顿函数起着关键的作用。通常，微分动态规划使用哈密顿-雅可比-贝尔曼（HJB）方程，这是一个偏微分方程，描述了最优控制问题的解。HJB方程涉及状态空间中每个点的值函数，这个值函数满足最优性原理，即在最优情况下，从任何状态出发采取最优动作后的期望收益。   哈密顿函数在微分动态规划的推导和解决过程中起着重要作用。通过定义哈密顿函数，可以将 HJB 方程转化为一个求解问题，使得最优控制问题可以通过迭代方法逐步求解。DDP使用哈密顿函数和对其进行近似的方式，以改进和优化控制策略。
* Riccati recursion： 黎卡提方程（Riccati equation）在动态规划中扮演重要角色，特别是在哈密顿-雅可比-贝尔曼（HJB）方程的求解过程中。HJB方程描述了最优控制问题的解，并且往往是非线性的偏微分方程，难以直接求解。黎卡提迭代是一种用于近似求解这类方程的方法。在最优控制问题中，HJB方程通常是非线性的，并且包含了价值函数的偏微分方程。黎卡提迭代方法可以通过将非线性的 HJB 方程转化为一系列的黎卡提方程（一种特殊形式的微分方程）来近似求解。






