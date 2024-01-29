# CalcCenterOfMassTranslationalVelocityInWorld
- 源码看上去已比较清晰：
```cpp
// Form frame_B's spatial velocity in the world frame W, expressed in W.
const SpatialVelocity<T>& V_WBo_W =
	body_B.EvalSpatialVelocityInWorld(context);
// Form v_WBcm_W, Bcm's translational velocity in frame W, expressed in W.
const Vector3<T> p_BoBcm_B = CalcCenterOfMassInBodyFrame(context);
const math::RotationMatrix<T> R_WB =
	frame_B.CalcRotationMatrixInWorld(context);
const Vector3<T> p_BoBcm_W = R_WB * p_BoBcm_B;
const Vector3<T> v_WBcm_W = V_WBo_W.Shift(p_BoBcm_W).translational();
return v_WBcm_W;
```
# set_discrete_contact_solver
```cpp
plant.set_discrete_contact_solver(drake::multibody::DiscreteContactSolver::kSap);
```
- set_discrete_contact_solver可以指定用于计算接触力的离散接触求解器。
- drake::multibody::DiscreteContactSolver是一个枚举类型，它有两个选项：kSap和kTamsi。
	- **kSap**是一种基于球形近似的接触求解器，它可以处理大量的接触点和高刚度的情况。
	- **kTamsi**是一种基于半隐式欧拉法的接触求解器，它可以处理正则化的摩擦模型。
# Parser
```cpp
drake::multibody::Parser parser(&plant, &scene_graph);
```
- 用drake::multibody::Parser类来创建一个解析器对象，它可以将不同格式的模型文件解析为MultibodyPlant和SceneGraph对象。
	- MultibodyPlant是一个表示多刚体系统的类
	- SceneGraph是一个表示几何场景的类。
- parser的构造函数需要两个参数：一个MultibodyPlant的指针和一个SceneGraph的指针。
- 解析器可以将模型文件中的刚体、关节、传动、几何形状等元素添加到这两个对象中。drake支持多种模型文件格式，包括URDF、SDFormat、MJCF和Drake Model Directives。解析器可以根据文件的后缀名自动识别文件格式。
# CalcBiasCenterOfMassTranslationalAcceleration
CalcBiasCenterOfMassTranslationalAcceleration是drake中的一个函数，用于计算质心的平移加速度的偏置项
质心的平移加速度是指质心相对于惯性坐标系的加速度，它由两部分组成：质心的速度雅可比矩阵乘以关节加速度，以及质心的速度雅可比矩阵的时间导数乘以关节速度。

# CalcBiasSpatialAcceleration
CalcBiasSpatialAcceleration是drake中的一个方法，用于计算一个点的空间加速度的偏置项。
空间加速度是指一个点相对于惯性坐标系的加速度，它由两部分组成：一个点的速度雅可比矩阵乘以关节加速度，以及一个点的速度雅可比矩阵的时间导数乘以关节速度
# CalcJacobianSpatialVelocity
CalcJacobianSpatialVelocity是drake中的一个方法，用于计算一个点相对于给定坐标系的空间速度的雅可比矩阵。
空间速度是指一个点在一个坐标系中的旋转速度和平移速度的组合，它可以用一个六维向量表示。空间速度的雅可比矩阵是指空间速度对于关节位置或速度的导数，它可以用一个6×n的矩阵表示，其中n是关节的数量
# MapVelocityToQDot
