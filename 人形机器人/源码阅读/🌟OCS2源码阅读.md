# Centroidal Model包
提供腿式机器人的质心动力学。
## CentroidalModelPinocchioMapping.cpp

### getPinocchioJointVelocity
功能：Computes the vector of generalized velocities (vPinocchio) used by pinocchio functions from the robot state and input variables.计算$f(x,u)\to \dot{q}$，其中$\dot{q}=[\dot{q}_{b}, \dot{q}_{j}]^T$。
流程：
- 调用pinochio的接口获取Ag（Centroidal Momentum Matrix）[[some API in pinocchio#Matrix6x Ag]]：$A$.[[⛳动力学#质心动力学]]
- 从动量矩阵中拆分出浮动基部分：
$$
A_{b}=A[:,:6]=\left[\begin{array}{cl}
A_{b11}&A_{b12} \\
A_{b21} & A_{b22}
\end{array}\right]
$$
- 求解$A_{b}$的逆。这里推测用到了分块矩阵的求逆，并且假设$A_{b21}=0$（`But why?`）.参考[[分块矩阵#分块矩阵求逆]]
$$
\begin{array}{c}
A_{b}^{-1}=\left[\begin{array}{cl}
\frac{1}{m}I_{3}&-\frac{1}{m}A_{b12} A_{b22}^{-1}\\
0_{3} & A_{b22}^{-1}
\end{array}\right] \\
m=A_{b}[0,0]
\end{array}
$$
- $\dot{q}_{j}$
- $\dot{q}_{b}=A_{b}^{-1}(h_{com}-A_{j}\dot{q}_{j})$
对应代码：
```cpp
template <typename SCALAR>
auto CentroidalModelPinocchioMappingTpl<SCALAR>::getPinocchioJointVelocity(const vector_t& state, const vector_t& input) const -> vector_t {
  const auto& model = pinocchioInterfacePtr_->getModel();
  const auto& data = pinocchioInterfacePtr_->getData();
  const auto& info = centroidalModelInfo_;
  assert(info.stateDim == state.rows());
  assert(info.inputDim == input.rows());

  const auto& A = getCentroidalMomentumMatrix(*pinocchioInterfacePtr_);
  const Eigen::Matrix<SCALAR, 6, 6> Ab = A.template leftCols<6>();
  const auto Ab_inv = computeFloatingBaseCentroidalMomentumMatrixInverse(Ab);

  const auto jointVelocities = centroidal_model::getJointVelocities(input, info).head(info.actuatedDofNum);

  Eigen::Matrix<SCALAR, 6, 1> momentum = info.robotMass * centroidal_model::getNormalizedMomentum(state, info);
  if (info.centroidalModelType == CentroidalModelType::FullCentroidalDynamics) {
    momentum.noalias() -= A.rightCols(info.actuatedDofNum) * jointVelocities;
  }

  vector_t vPinocchio(info.generalizedCoordinatesNum);
  vPinocchio.template head<6>().noalias() = Ab_inv * momentum;
  vPinocchio.tail(info.actuatedDofNum) = jointVelocities;

  return vPinocchio;
}
```
对应公式：
[[🐕‍🦺【论文阅读】A Unified MPC Framework for Whole-Body Dynamic Locomotion and Manipulation#系统建模]]

### getOcs2Jacobian
功能：Maps pinocchio jacobians dfdq, dfdv to OCS2 jacobians dfdx, dfdu.$f(x,Jq,Jv)\to\left( \frac{df}{dx}, \frac{{df}}{du} \right)$
流程：详细过程参见推导手记
- 计算$\frac{{\partial \dot{q}_{j}}}{\partial u}$.[[😼矩阵求导#向量对向量求导]]
- ...
- 将dHdq映射到机器人质心坐标系下。[[some API in pinocchio#translateForceSet]]
- ...
## CentroidalModelRbdConversions.cpp
### computeBaseKinematicsFromCentroidalModel
描述：Computes the floating-base generalized positions, velocities, and accelerations.
参考：[[🐕‍🦺【论文阅读】A Unified MPC Framework for Whole-Body Dynamic Locomotion and Manipulation#WBC]]
- 计算$A_{b},A_{j}$
- 计算$\dot{A}\gets$[[some API in pinocchio#dccrba]]
- $\dot{h}_{ori}\gets$m\*`getNormalizedCentroidalMomentumRate`
- $\dot{h}=\dot{h}_{ori}-\dot{A}\dot{q}-A_{j}\ddot{q}$.
- $\ddot{q}_{b}=A_{b}^{-1}\dot{h}$.
- 计算旋转部分（`后3维`，这个顺序与 #rbdState 相反）：$\dot{\omega}_{IB}=T\ddot{\Phi}_{IB}^{zyx}+\dot{T}\dot{\Phi}_{IB}^{zyx}$.  ([Sleiman 等, 2021, p. 6](zotero://select/library/items/THYHA6QX)) ([pdf](zotero://open-pdf/library/items/T5TSRHTL?page=6&annotation=AEFHJXMG))
特别地，$T$的计算为： ([Li 和 Nguyen, 2021, p. 4](zotero://select/library/items/VWWMF5CK)) ([pdf](zotero://open-pdf/library/items/4VSBJFS9?page=4&annotation=F4YV5WA9)) 
$$
T = \left[\begin{array}{ccc}
0&-\sin(z)&\cos(y)\cos(z) \\
0 & \cos(z) & \cos(y)\sin(z) \\
1&0&-\sin(y)
\end{array}\right]
$$
那么，可以得到$\dot{T}$：
$$
\dot{T} = \left[\begin{array}{ccc}
0&-\cos(z)\dot{z} &-\sin(y)\dot{y}\cos(z)+\cos(y)[-\sin(z)\dot{z}] \\
0 & -\sin(z)\dot{z} & -\sin(y)\dot{y}\sin(z)+\cos(y)\cos(z)\dot{z} \\
0 & 0 &-\cos(y)\dot{y}
\end{array}\right]
$$
#### getNormalizedCentroidalMomentumRate (in ModelHelperFunctions.cpp)
完成了以下计算：
$$
\dot{h}_{com}=
\left[
\begin{array}{cl} 
\sum_{i=1}^{n_c}f_{c_i}+mg\\
\sum_{i=1}^{n_c}r_{com,c_i}\times f_{c_i}+\tau_{c_i} 
\end{array}
\right]
$$
#### 关于 #rbdState 
顺序定义如下：

| 维度                 | 描述                          |
| ------------------ | --------------------------- |
| 0:3                | base旋转$\omega_{IB}$         |
| 3:3                | base位置$q_{b}$               |
| 6:$n_{a}$          | 关节角$q_{j}$                  |
| 6+$n_{a}$:3        | base旋转速度$\dot{\omega}_{IB}$ |
| 9+$n_{a}$:3        | base速度$\dot{q}_{b}$         |
| 12+$n_{a}$:$n_{a}$ | 关节角速度$q_{j}$                |
### computeRbdTorqueFromCentroidalModelPD
描述：Computes the rigid body dynamics model torque from the ocs2 centroidal model input and adds PD feedback.
在加速度层做前馈+PD反馈控制->RNEA算法计算扭矩

## PinocchioCentroidalDynamics.cpp
### getLinearApproximation
描述：计算线性模型`dynamics`：
```cpp
struct VectorFunctionLinearApproximation {
  /** Derivative w.r.t state */
  matrix_t dfdx;
  /** Derivative w.r.t input */
  matrix_t dfdu;
  /** Constant term */
  vector_t f;
  }
```
流程：
- 计算`dynamics.f`<-${f}(x,u)$，也即$\dot{x}$
- 计算归一化后的质心动量率的梯度：
	- 
## PinocchioCentroidalDynamicsAD.cpp

# 接口
# 约束
## StateInputSoftConstraint
对状态输入约束项实施成本惩罚
$$
 h_i(x, u) \quad \forall i \in [1,..,M]
$$
$$
penalty(t, x, u) = \sum_{i=1}^{M} p(t, h_i(x, u))
$$
- 标量罚函数$p()$及其导数由用户提供。该类使用链式法则来计算约束罚函数的二阶近似。如果没有提供约束的二阶近似，它使用高斯-牛顿近似技术，该技术仅依赖一阶近似。
- 一般来说，惩罚函数可以是时间的函数。
- 工具箱提供了一些常用的罚函数，如松弛障碍(Relaxed-Barrier)和铰链损失(Squared-Hinge)罚函数。
### RelaxedBarrierPenalty(RBF)
 * Implements the relaxed barrier function for a single inequality constraint $h \geq 0$
 $$
 p(h)=\left\lbrace
                \begin{array}{ll}
                  -\mu \ln(h) & if \quad  h > \delta, \\
                  -\mu \ln(\delta) + \mu \frac{1}{2} \left( \left( \frac{h-2\delta}{\delta} \right)^2 - 1 \right) & otherwise,
                \end{array}
              \right.
$$
 - where $\mu \geq 0$, and$\delta \geq 0$ are user defined parameters.
### QuadraticPenalty
* Implements the penalty for a single equality constraint $h = 0$. This leads to the following:

$$
L_{A} = \frac{\mu}{2} h^2.
$$
- where $\mu$ is the scale.

### DoubleSidedPenalty
Implements the double sided inequality $l \leq h \leq u$ with a given penalty function $p()$.
$$
p_{box}(h) = p(h - l) + p(u - h)
$$
### SmoothAbsolutePenalty
Implements the smooth-absolute function for a single equality constraint $h = 0$
$$
p(h) = \mu \sqrt{h^2 + \delta^2}.
$$
* where $\mu > 0$, and $\delta > 0$ are scale and relaxation parameters respectively. Note that

* $\delta$ defines the error bound between the absolute function and its approximation:
$$
| x - \sqrt{(h^2 + \delta^2)} | \leq \delta, \quad \forall x \in R
$$
### SquaredHingePenalty
* Implements the squared-hinge function for a single inequality constraint $h \geq 0$
$$
p(h)=\left\lbrace

 \begin{array}{ll}

 \frac{\mu}{2} (h - \delta)^2 & if \quad h < \delta, \\

 0 & otherwise,

 \end{array}

 \right.
$$

* where $\mu > 0$, and$\delta \in R$ are user defined parameters.

# 关于Gait
## Gait.h
定义了Gait这一结构体
```cpp
struct Gait {
  /** time for one gait cycle*/
  scalar_t duration;
  /** points in (0.0, 1.0) along the gait cycle where the contact mode changes, size N-1 */
  std::vector<scalar_t> eventPhases;
  /** sequence of contact modes, size: N */
  std::vector<size_t> modeSequence;
};
```
## GaitSchedule.h


### insertModeSequenceTemplate
> Used to insert a new user defined logic in the given time period.



## ModeSchedule
> Defines a sequence of N modes, separated by N-1 event times

```cpp
ModeSchedule(std::vector<scalar_t> eventTimesInput, std::vector<size_t> modeSequenceInput);
```
## ModeSequenceTemplate.h
> ModeSequenceTemplate describes a periodic sequence of modes. It is defined by switching times (size N+1), where the first time is 0, and the last time denotes the period of the cycle modeSequence (size N), indicating the mode between the switching times.

### toGait
把modeSequenceTemplate转换为Gait，时间归一化为\[0,1) +时间周期,modeSequence直接赋值


# Ocs2Core

# Reference
SwitchedModelReferenceManager类中，SwitchedModelReferenceManager类的父类关系为：
`SwitchedModelReferenceManager>ReferenceManager>ReferenceManagerInterface`
RosReferenceManager类的父类关系为： `RosReferenceManager>ReferenceManagerDecorator>ReferenceManagerInterface`
