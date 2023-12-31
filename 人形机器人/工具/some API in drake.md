# CalcCenterOfMassTranslationalVelocityInWorld
## By Code
计算$[^WV^{B_{o}}]_{W}$，
$$
[^{B_{o}}p^{B_{cm}}]_{W} = ^WR^B [^{B_{o}}p^{B_{cm}}]_{B}
$$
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
[这段代码是用drake库来设置多刚体系统的离散接触求解器。drake是一个用于建模、仿真和控制复杂动态系统的开源软件平台](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[1](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[。plant是一个MultibodyPlant对象，它可以表示由刚体和柔性体组成的多刚体系统](https://drake.mit.edu/pydrake/pydrake.multibody.plant.html)[2](https://drake.mit.edu/pydrake/pydrake.multibody.plant.html)[。set_discrete_contact_solver是一个方法，它可以指定用于计算接触力的离散接触求解器。drake::multibody::DiscreteContactSolver是一个枚举类型，它有两个选项：kSap和kTamsi。kSap是一种基于球形近似的接触求解器，它可以处理大量的接触点和高刚度的情况](https://drake.mit.edu/doxygen_cxx/group__contact__engineering.html)[3](https://drake.mit.edu/doxygen_cxx/group__contact__engineering.html)[4](https://drake.mit.edu/doxygen_cxx/structdrake_1_1multibody_1_1_multibody_plant_config.html)[。kTamsi是一种基于半隐式欧拉法的接触求解器，它可以处理正则化的摩擦模型](https://stackoverflow.com/questions/74379319/pydrake-importerror-cannot-import-name-discretecontactsolver-from-pydrake-al)[5](https://stackoverflow.com/questions/74379319/pydrake-importerror-cannot-import-name-discretecontactsolver-from-pydrake-al)。这段代码的意思是，使用kSap作为plant的离散接触求解器。

[](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[1](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html): [](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[2](https://drake.mit.edu/pydrake/pydrake.multibody.plant.html): [](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[3](https://drake.mit.edu/doxygen_cxx/group__contact__engineering.html): [](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[4](https://drake.mit.edu/doxygen_cxx/structdrake_1_1multibody_1_1_multibody_plant_config.html): [](https://drake.mit.edu/doxygen_cxx/namespacedrake_1_1multibody.html)[5](https://stackoverflow.com/questions/74379319/pydrake-importerror-cannot-import-name-discretecontactsolver-from-pydrake-al):
