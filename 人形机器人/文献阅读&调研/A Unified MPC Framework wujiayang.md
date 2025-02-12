# A Unified MPC Framework for Whole-Body Dynamic Locomotion and Manipulation

## [Zetero Link]( zotero://open-pdf/library/items/RM6G7VKD)

## 1.Abstract&Info

### 1.1 Abstract

In this paper, we propose a whole-body planning framework that uniﬁes dynamic locomotion and manipulation tasks by formulating a single multi-contact optimal control problem. We model the hybrid nature of a generic multi-limbed mobile manipulator as a switched system, and introduce a set of constraints that can encode any pre-deﬁned gait sequence or manipulation schedule in the formulation. Since the system is designed to actively manipulate its environment, the equations of motion are composed by augmenting the robot’s centroidal dynamics with the manipulated-object dynamics. This allows us to describe any high-level task in the same cost/constraint function. The resulting planning framework could be solved on the robot’s onboard computer in real-time within a model predictive control scheme. This is demonstrated in a set of real hardware experiments done in free-motion, such as base or end-effector pose tracking, and while pushing/pulling a heavy resistive door. Robustness against model mismatches and external disturbances is also veriﬁed during these test cases.

### 1.2 Info

Authors: Jean-Pierre Sleiman, Farbod Farshidian, Maria Vittoria Minniti, Marco Hutter

DOI: 10.1109/LRA.2021.3068908

Publication: IEEE Robotics and Automation Letters

PDF: [Sleiman 等 - 2021 - A Unified MPC Framework for Whole-Body Dynamic Loc.pdf](file://E:\zotero_file\storage\RM6G7VKD\Sleiman%20等%20-%202021%20-%20A%20Unified%20MPC%20Framework%20for%20Whole-Body%20Dynamic%20Loc.pdf)

Zotero: [Sleiman 等 - 2021 - A Unified MPC Framework for Whole-Body Dynamic Loc.pdf](zotero://select/library/items/RM6G7VKD)

Data: 2021-07-01

## 2. Annotation

- 现在大多数控制器将整个控制问题分为两个模块，planner module 和 tracking module
- 其中利用MPC来进行轨迹生成，包括CoM traj, contact locations and forces，limb motion trajectories，利用WBC来进行质心和足端轨迹（位置和足端力）的tracker
- 一般的 planner 基于简化模型，也有一些基于全动力学模型，这二者在物理准确性和计算复杂性上进行权衡

总的控制系统框图:

![sleimanUnifiedMPCFramework2021--20230804-2|800](https://ultramarine-image.oss-cn-beijing.aliyuncs.com/img/sleimanUnifiedMPCFramework2021--20230804-2.png)

### main contribution

- 分析了locomotion和manipulation的任务对偶性来统一多点接触控制最优控制问题，用了一套约束来描述定义的gait sequence
- 提出一个包含操作物体动力学，机器人中心动力学和全身运动学的扩充模型，使得可以对机器人和物体任务进行统一编码，尊存相同的代价和约束函数
- 这套最优控制框架能够解决很大一部分free motion任务和操作任务，最关键的是能够实时运行 in real time

### Whole Body Planner Problem Describe

- 核心算法是利用 SLQ (sequential linear quadratic) ，是连续时间的 iLQR 方法

### System Dynamic

采用的 WBC 方程还是浮动基的动力学方程，拆分成 unactuated 和 actuated 的关节，通过对公式的变化可以利用牛顿 -欧拉方法导出机器人质心和 centroidal dynamics

$$
\dot{\boldsymbol{h}}_{com}=\begin{bmatrix}\sum_{i=1}^{n_c}\boldsymbol{f}_{c_i}+m\boldsymbol{g}\\\sum_{i=1}^{n_c}\boldsymbol{r}_{com,c_i}\times\boldsymbol{f}_{c_i}+\boldsymbol{\tau}_{c_i}\end{bmatrix}
$$

其中 $h_{com}~=~(p_{com},\boldsymbol{l}_{com})~\in~\mathbb{R}^6$ 是质心动量，对线动量求导对应的就是力，对角动量求导得到的是质心所受到的合外力矩。对于质心动力学公式，还能继续推导

$$
\boldsymbol{h}_{com}=\underbrace{[\boldsymbol{A}_b(\boldsymbol{q})\quad\boldsymbol{A}_j(\boldsymbol{q})]}_{\boldsymbol{A}(\boldsymbol{q})}\begin{bmatrix}\dot{\boldsymbol{q}}_b\\\dot{\boldsymbol{q}}_j\end{bmatrix}
$$

其中 b 代表浮动基，有 6 个自由度，j 代表关节，有 $n_{a}$ 个自由度。A 所代表的矩阵为质量惯性矩阵，与浮动基动力学公式中的质量惯性矩阵一致

定义系统的状态

$$
x_r=(\boldsymbol{h}_{com},\:\boldsymbol{q}_b,\:\boldsymbol{q}_j)\in\mathbb{R}^{12+n_a}
$$

定义系统控制输入

$$
\boldsymbol{u}=(\boldsymbol{f}_{c_1},\mathrm{~}...,\mathrm{~}f_{c_{n_c}},\mathrm{~}\boldsymbol{v}_j)\in\mathbb{R}^{3\boldsymbol{n}_c+\boldsymbol{n}_a}
$$

其中有

$$
\dot{\boldsymbol{q}}_j=\boldsymbol{v}_j
$$

#### 本体系统状态方程整理

非线性函数，需要用自动微分求解导数，应用 CppAD 库，需要看一下自动微分的原理和代码中是如何实现的

见

#### 机器人实际状态与输入数量

对于 anymal+机械臂，共有 16 个驱动关节（3 x 4 + 4），共有 5个接触点，28 个状态变量（h 6 + q_b 6 + qj 16），31 个输入变量 ()

![sleimanUnifiedMPCFramework2021--20230804|400](https://ultramarine-image.oss-cn-beijing.aliyuncs.com/img/sleimanUnifiedMPCFramework2021--20230804.png)

当涉及到要取的物体的状态的时候，也同样可以用 $x_{o} = (q_{o}, v_{o})$ 来描述该物体的状态，然后把物体的状态矩阵加到 $x_{r}$ 的增广上，对于物体的动态状态定义为，利用的公式也是浮动基动力学公式

$$
\dot{\boldsymbol{x}}_o=\begin{bmatrix}v_o\\M_o^{-1}\left(-\boldsymbol{J}_{c_o}^T\boldsymbol{f}_{c_5}-\boldsymbol{b}_o\right)\end{bmatrix}
$$

物体的状态也被连续的反馈给 MPC solver。最终的物体状态为 

$$
x = (x_{r}, x_{o})
$$

### 约束处理

System Dynamic 约束

对于足底的等式约束和对于操作手末端与物体末端接触的约束

$$
\left\{\begin{array}{ll}\boldsymbol{v}_{c_i}=\boldsymbol{0}&\quad\mathrm{if~}c_i\in\mathcal{C}_j\:\wedge\:c_i\in\mathcal{F}\\\boldsymbol{v}_{c_i}\cdot\hat{\boldsymbol{n}}=v^*(t)&\quad\mathrm{if~}c_i\in\bar{\mathcal{C}_j}\:\wedge\:c_i\in\mathcal{F}\\\boldsymbol{v}_{c_i}-\boldsymbol{J}_{c_o}\boldsymbol{v}_o=0&\quad\mathrm{if~}c_i\in\mathcal{C}_j\:\wedge\:c_i\in\mathcal{A}\\\boldsymbol{f}_{c_i}=\boldsymbol{0}&\quad\mathrm{if~}c_i\in\bar{\mathcal{C}_j},\end{array}\right.
$$

对于不等式约束，论文提出了一种新的不等式约束 SLQ-MPC 算法基于增广拉格朗日方程，主要想法是将不等式约束问题通过构造增广拉格朗日方程转化为没有约束的优化问题

$$
(\boldsymbol{x}_{k+1}^*,\:\boldsymbol{u}_{k+1}^*)=\underset{\boldsymbol{x}_k,\boldsymbol{u}_k}{\operatorname*{\mathrm{argmin~}}}\mathcal{L}_A(\boldsymbol{h}(\boldsymbol{x}_k,\boldsymbol{u}_k),\boldsymbol{\lambda}_k)
$$

构造拉格朗日对偶问题，转化为 KKT 点。然后再加入一些系统的固有约束，关节速度约束，关节力矩约束和摩擦锥约束

### WBC

WBC 中并非直接追踪最优的触地力，而是跟踪轨迹

WBC 与 MPC 的融合的过程如下

从 MPC 求解结果可以获得的东西为 $x^{*}$ 和 $u^{*}$，通过转化可以变为质心的动量，浮动基的姿态和关节的角度，关节速度，足底接触力（WBC 没用该变量），操作手的接触力（有用），关节加速度通过有限差分得到

具体的转化过程如图所示

![sleimanUnifiedMPCFramework2021--20230804-3|500](https://ultramarine-image.oss-cn-beijing.aliyuncs.com/img/sleimanUnifiedMPCFramework2021--20230804-3.png)

然后通过 QP 优化的方式得到 $\tau$，目的是利用松弛变量解决约束（等式与不等式）不匹配的问题，可以求解出满足各个约束的最优解

### Others

MPC Time horizon T = 1 s, 频率能达到 70 Hz，WBC 的频率在 400 Hz，PD control 的频率在 2.5 kHz 左右

构建的代价函数

$$
\begin{aligned}
L(\boldsymbol{x},\boldsymbol{u},t)&=\alpha_1\cdot\left(||\boldsymbol{r}_{IE}-\boldsymbol{r}_{IE}^{ref}||_{\boldsymbol{Q}_{ee_p}}^2+||\boldsymbol{\zeta}_{IE}||_{\boldsymbol{Q}_{ee_o}}^2\right)
\\
&+\alpha_2\cdot||\boldsymbol{x}_r-\boldsymbol{x}_r^{ref}||_{\boldsymbol{Q}_r}^2+\alpha_3\cdot||\boldsymbol{x}_o-\boldsymbol{x}_o^{ref}||_{\boldsymbol{Q}_o}^2
\\
&+||\boldsymbol{u}-\boldsymbol{u}^{ref}||_{\boldsymbol{R}}^2
\end{aligned}
$$

## 不理解的地方

- 为什么 MPC 中要把 v 放到 input 里，这种想法产生的原因是什么
	- 解释：减少状态维数与可以不对加速度进行建模，相当于在建模过程中替代了加速度项，通过优化得到速度
- 公式 14 的求导过程
	- 求导过程：

		$$
		\begin{aligned} h &= A \cdot q \\ \Rightarrow \dot{h} &= A \cdot \ddot{q} + \dot{A} \cdot \dot{q} \\ \Rightarrow \ddot{q_{b}} &= A_{b}^{-1} ( \dot{h}_{com} - \dot{A}\dot{q} - A_{j}\ddot{q}_{j})\end{aligned}
		$$
	
- 公式 3 的 $\tau$ 是接触的还是身体的
	- 解释：是环境的接触点外力对于物体的外力扭矩
- 在给定期望状态的时候，也需要把所有的 q 都给定吗，MPC 的时候 horizon 只有 1 s，那么就需要给定 1 s 后的期望状态？ 包含质心的动量和所有的 q，也就是 q 和所有的 $\dot{q}$。是否通过定义接触点的序列和 base_link 的位置逆解得出所有的 q
	- 解释：通过代码可以知道定义了一个足端的接触点时间序列，通过足端的接触点序列来定义一个 nominal state，然后定义质心的轨迹，通过定义接触点和 base_link 的轨迹的方式来定义 ref 轨迹

## TODO

- 整理 MPC 状态转移方程，$x$ 与 $u$ 的 dynamic 公式
- CMM  质心惯性矩阵，与浮动基的方程不同，
- 看 SLQ 与 ILQR 的求解过程
- 看 legged_control 的代码





