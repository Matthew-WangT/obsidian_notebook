# 一、核心概念
Drake包含3个核心库：
## 1.动力系统建模📐
### System（系统）
Drake 的系统建模工作方式类似于 Matlab Simulink。德雷克从称为系统的块构建复杂的系统。 系统具有可以与其他系统连接的输入/输出端口。 系统块可以是`关系图`或`叶系统`。`LeafSystem`是最小的构建块，一个关系图由多个 `Leafsystem` 或`关系图`组成。

`LeafSystem` 作为机器人系统中的基本组件，如信号、传感器、控制器、规划器等。
### Diagram（图）🥅
德雷克使用`diagram`来表示复合系统。`diagram`内部包含多个连接的子系统。 `diagram`本身是一个`系统`，可以嵌套。`root diagram`包含所有子系统和子图。
Drake 中的 main 函数通常从一个空白的`root diagram`开始。系统被添加到`root diagram`中，并通过其输入、输出端口进行连接。
### Context（上下文）
`context` 包含缓存在单独位置的系统状态和参数的数据。每个`关系图`和`系统`都有自己的`上下文`。`上下文`和`关系图`是`模拟器`进行模拟所需的唯一信息 。在`给定上下文`的情况下，在系统上调用的所有方法 都应该是完全确定性和可重复的（参考 [欠驱动机器人教科书](http://underactuated.csail.mit.edu/underactuated.html?chapter=systems)).
Drake 有一个方法 `diagram->CreateDefaultContext（）` 来创建具有所有子系统默认值的上下文。在模拟开始之前，可以独立设置上下文中的值，例如初始状态和初始时间。
上下文可以具有连续状态、离散状态和抽象变量。根据变量类型，模拟器将通过对连续导数或[使用状态空间动力学更新状态](https://drake.mit.edu/doxygen_cxx/group__discrete__systems.html).
### Simulation（模拟）🔮
德雷克是一个模拟软件。Drake `模拟器`将系统`图`及其`上下文`一起引入， 通过更新积分连续状态导数、计算离散状态更新、分配系统的各种输出等参数进行仿真。
## 2.数学程序求解🖊
Drake 结合了著名且有用的优化工具，例如 Gurobi、SNOPT、IPOPT、SCS、MOSEK。这些工具有助于解决机器人技术中的数学问题，例如运动规划和控制。
## 3.多体运动学与动力学🍏

多体是指以铰接结构连接的多个刚体。包含名为`MultibodyPlant` 的唯一`叶系统的`根`图`被视为机器人系统。 `MultibodyPlant`内部使用刚体树算法来计算机器人的运动学、动力学、雅可比等。
`MultibodyPlant` 是一个`系统`。因此，它具有可以连接到其他系统（如控制器和可视化台）的输入或输出端口。
# 二、Multibody
多体是德雷克的亮点。它代表身体树中的机器人。`MultibodyPlant` 公开了计算机器人数学的 API，包括运动学、动力学、雅可比等。
理解多体的好读物是[Drake 的 Multibody 文档](https://drake.mit.edu/doxygen_cxx/classdrake_1_1multibody_1_1_multibody_plant.html#details)。它展示了 `MultibodyPlant` 是如何构建的，以及它如何与其他 drake 组件配合使用。
## 建模
## 创建Multibody
要创建多体机器人，最好的方法是解析机器人描述文件，例如 URDF 或 SDF。Drake 可以使用解析器读取 URDF 或 SDF。`解析器`使用 [tinyxml2](https://github.com/leethomason/tinyxml2)库来解析 XML 文件。它将迭代解析每个链接、关节、传输，并生成一个多体树，其结构与 XML 文件中描述的结构相同。
创建机器人组件的另一种方法是通过 `MultibodyPlant` API。例如，我们可以创建[机构](https://drake.mit.edu/doxygen_cxx/classdrake_1_1multibody_1_1_body.html)并将身体与[关节](https://drake.mit.edu/doxygen_cxx/classdrake_1_1multibody_1_1_joint.html).这通常适用于倒立摆等简单模型。
## 注意
值得一提的是，德雷克要求模型在URDF中至少有一个`变速器`，否则它将无法为工厂创建输入扭矩端口。因此 ，如果您在 URDF 中没有任何传输标签，请 为每个驱动关节创建 `SimpleTransmission`。
还有一件事，`MultibodyPlant` 有一个独特的身体，叫做 `world_body`。默认情况下，在 Drake 中创建的每个物体都是漂浮物体，除非它与其他一些物体相连。浮体 通过浮动接头与world_body连接。因此，如果你的机器人应该连接到地面，你将创造新的关节来连接身体和世界。浮动接头将被覆盖。
## Mobilizer
Drake使用`Mobilizer`连接两个链接，它与传统的`Joint`是一个不同的概念。
## 模型实例索引
`ModelInstanceIndex` 是机器人的 ID。根`图`只能有一个 `MultibodyPlant`。因此，如果您有更多机器人，它们将作为 `ModelInstanceIndex` 分组到同一个 `MultibodyPlant` 中。MultibodyPlant 中的每个元素（如 body、关节等） 都有一个 `ModelInstanceIndex`。
`ModelInstanceIndex` 0 是世界。它只有一个正文，即 world_body，`其 BodyIndex` 为 0。
ModelInstanceIndex 1 包括由 Drake API 创建的未指定 `ModelInstanceIndex` 的正文。
对于从 SDF/URDF 加载的每个机器人，Drake 将为该机器人创建一个唯一的 `ModelInstanceIndex`。
### 运动学
导入 URDF 文件后，将创建 `MultibodyPlant`。该工厂是一个包含一大堆有用的机器人功能的类，我们用它们来进行运动规划和控制。
### 雅可比
德雷克支持计算各种雅可比。为了计算相对于某物的导数，`AutoDiff` 用于简化计算方式。
### 动力学
Drake支持计算各种动力学算法，尤其是[罗伊·费瑟斯通 2008](https://link.springer.com/book/10.1007/978-1-4899-7560-7).书中的算法
# 三、模拟
## Diagram
为了解释什么是`图表`，我们可以看看 Matlab Simulink 是如何工作的。Matlab Simulink是一个仿真工具。Simulink 的主图由互联系统组成。一个复杂的系统可以承载多个子系统。所有这些子系统都以某种方式连接起来，形成整个系统。
`图表`是德雷克的主图。 `图表`由`MultibodyPlant`、控制器和其他有用的模块等系统组成。与 Simulink 一样，`该图`决定了系统的构造方式、每个模块是什么以及它们是如何连接的。Drake 有一个`DiagramBuilder` 类来帮助将系统块粘合在一起。它将系统模块添加到`图`中，并将模块的输入和输出端口连接在一起。
_思考：在端口之间传输的信息和数据格式是什么？_
对于机器人系统，有一个特殊的系统块，表示图中的所有机器人。这个系统被称为`MultibodyPlant`。`MultibodyPlant`是一个巨大的类，包含与机器人相关的所有参数和数据。
## SceneGraph
`SceneGraph` 是可视化和冲突检查工具。
### 碰撞检查
在仿真之前，`将启动 SceneGraph` 并将其连接到 `MultibodyPlant`。
在模拟过程中，`SceneGraph` 将给出两个对象是否碰撞以及两个对象之间的距离是多少的信息，给定来自 `MultibodyPlant` 的状态输入。然后，`MultibodyPlant` 决定碰撞是软接触还是猛烈碰撞，即根据碰撞信息在物体之间产生多大的力。
#### 可视化
要可视化机器人，应将 `MultibodyPlant` 注册到 `SceneGraph`。然后，`SceneGraph` 将渲染消息发送到另一个使用 LCM 称为 `drake_visualizer` 的进程。
`drake_visualizer`将处理渲染作业。它会根据请求绘制机器人、框架和箭头。
### 模拟器
`模拟器`获取整个系统`图`并运行仿真。使用运动和环境力的机器人动力学方程，`模拟器`计算状态变化。然后，它运行数值积分以实现连续系统或离散系统的状态更新，以计算下一个系统状态，并将状态写回关系图的相应`上下文`。它会不断更新状态，直到模拟完成。
# 四、Drake中的符号
Drake 表示法是一种令人难以置信的表示变量的方式，可以写在纸上并轻松转换为代码。
作为用户，理解 Drake 中的符号对于能够理解代码非常重要。
官方描述在[这里](https://drake.mit.edu/doxygen_cxx/group__multibody__notation.html).
## Examples ([Drake: Multibody Quantities (mit.edu)](https://drake.mit.edu/doxygen_cxx/group__multibody__quantities.html))
- $^{R}Q^T_{i}$：Qi_RT。where R is the reference, T is the target, and i is the index.
- $^Aw^B$：w_AB。the angular velocity of body B (the target) in body A (the reference).
- $[^Aw^B]_{W}$：w_AB_W。vector is to be expressed numerically in the world frame W.
- $^Ap^B$：p_AB。denotes the position vector from point `Ao` (A's origin) to point `Bo` (B's origin), expressed in frame A.
- $^AV^B$：V_AB。这是spatial velocity，$^AV^B=[^Aw^B, ^Av^B]^T$.
- $B_{cm}$：Bcm。Body B's center of mass.
- $[J^{^Pp^Q}_{q}]_{E}$：Jq_p_PQ_E。Point Q's position Jacobian from point P **in** frame E wrt q (in means both measured-in and expressed-in).
- $J^{^Bv^Q}_{\dot{q}}$：Jqdot_v_BQ。Point Q's translational velocity Jacobian in frame B wrt q̇.
- $J^{^Bv^Q}_{v}$：Jv_v_BQ。Point Q's translational velocity Jacobian in frame B wrt v.
- $J^{^Bw^C}_{v}$：Jv_w_BC。Frame C's angular velocity Jacobian in frame B wrt v.
# 五、Leaf Systems
## Input and Output Ports
Leaf systems can have any number of input and output ports. There are two basic types of ports: **vector-valued** ports and **abstract-valued** ports.
### Vector-valued Ports
Vector-valued ports are the easiest to work with. 
### Abstract-valued Ports
Not all inputs and outputs are best represented as a vector. Drake's systems framework also supports passing structured types across ports, which is implemented in C++ using a technique called "type erasure". From the perspective of the systems framework, classes work with an "abstract" data type, and only the system implementation itself needs to know how to work with the structured type. 
## State Variables
Systems store their state in the `Context`, and work with state in a very similar way to input and output ports. Again, we can have vector-valued state or abstract-valued state. Abstract state can only be updated in a discrete-time fashion, but vector-valued state can be declared to be either **discrete** or **continuous**.

# 六、some notes
- set_discrete_contact_solver(drake::multibody::DiscreteContactSolver::kSap):
	在这句代码中，使用了`set_discrete_contact_solver`函数来设置离散接触求解器的类型。`drake::multibody::DiscreteContactSolver::kSap`是指定离散接触求解器类型的一种选择。`kSap`代表"Sum-of-Absolute-Pressures"方法，这是一种常用的离散接触求解方法。
- AddBallConstraint():
	[BallSocketConstraint 类型的约束是一种限制两个附件（Attachments）在同一位置的约束](https://create.roblox.com/docs/reference/engine/classes/BallSocketConstraint)[1](https://create.roblox.com/docs/reference/engine/classes/BallSocketConstraint)[。它可以让两个附件在所有轴上自由旋转，也可以设置限制条件，让两个附件只能在一个有限的锥形范围内旋转](https://create.roblox.com/docs/reference/engine/classes/BallSocketConstraint)[1](https://create.roblox.com/docs/reference/engine/classes/BallSocketConstraint)。

- 关于 #qv的顺序
> 在drake中，qv的顺序是由plant从urdf文件中读取的机械臂的模型决定的。urdf文件是一种用于描述机器人结构和属性的XML格式。urdf文件中定义了机器人的关节和连杆，以及它们之间的拓扑关系。plant根据urdf文件中的关节和连杆的顺序，按照深度优先搜索的方式，确定qv的顺序。plant中q中每个元素代表一个关节的位置，v中每个元素代表一个关节的速度。(By NB)

# 七、一些api
[[some API in drake]]
# Ref
[To get started - Drake Tutorial (guzhaoyuan.com)](https://drake.guzhaoyuan.com/to-get-started)
