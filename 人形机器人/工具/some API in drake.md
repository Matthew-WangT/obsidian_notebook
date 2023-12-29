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
## (By NB)
`CalcCenterOfMassTranslationalVelocityInWorld`是Drake中的一个函数，它用于计算一个刚体系统在世界坐标系中的质心平移速度。它的数学实现是基于角动量守恒定律，即：
[CalcCenterOfMassTranslationalVelocityInWorld是Drake中的一个函数，它用于计算一个刚体系统在世界坐标系中的质心平移速度](https://www.khanacademy.org/science/physics/torque-angular-momentum/torque-tutorial/v/angular-momentum)[3](https://www.khanacademy.org/science/physics/torque-angular-momentum/torque-tutorial/v/angular-momentum)。它的数学实现是基于角动量守恒定律，即：
$$
\mathcal{L}=\sum_{i=1}^n m_{i} \mathbf{r}_{i} \times\mathbf{v}_{i} ​
$$
其中，L是系统的总角动量，$m_{i}$​是第i个刚体的质量，ri​是第i个刚体的质心位置向量，vi​是第i个刚体的质心速度向量，n是刚体的数量，×是向量叉乘。

由于系统的总角动量是一个常量，所以我们可以对上式求导，得到：
$$
\frac{d\mathcal{L}}{dt} =\sum_{i=1}^n​m_{i} \frac{d\mathbf{r_{i}}}{dt}\times \mathbf{v_{i}}​+m_{i}\mathbf{r_{i}}\times \frac{d\mathbf{v_{i}}}{​dt}
$$
由于$\frac{dr_{i}}{dt}=v_{i}​$，所以上式可以化简为：
$$
\frac{d\mathcal{L}}{dt}=\sum_{i=1}^n​m_{i}\mathbf{r_{i}}​\times \frac{d\mathbf{v_{i}}}{dt}
$$
由于dtdvi​​=ai​，其中ai​是第i个刚体的质心加速度向量，所以上式可以进一步化简为：
$$
\frac{d\mathcal{L}}{dt}=\sum_{i=1}^nm_{i}\mathbf{r_{i}}\times \mathbf{a_{i}}​
$$

由于系统受到的外力矩等于系统的角动量变化率，所以我们可以将上式写成：
$$
\mathbf{F}=\sum_{i=1}^n​m_{i}\mathbf{r_{i}}\times \mathbf{a_{i}}​
$$
其中，F是系统受到的外力矩。

如果我们定义系统的质心位置向量为R，系统的质心速度向量为V，系统的质心加速度向量为A，系统的总质量为M，则我们有：
$$
\mathbf{R}=\frac{1}{M}\sum_{i=1}^n​m_{i}\mathbf{r_{i}}​
$$
$$
\mathbf{V}=\frac{d\mathbf R}{dt}=\frac{1}{M}\sum_{i=1}^n​m_{i}\mathbf{v_{i}}​
$$
$$
\mathbf A=\frac{d\mathbf V}{dt}=\frac{1}{M}\sum_{i=1}^n​m_{i}\mathbf {a_{i}}​
$$
将这些代入外力矩的公式，我们得到：
$$
\mathbf F=\sum_{i=1}^n m_{i} \mathbf{r_{i}}\times \mathbf{a_{i}}​=\sum_{i=1}^nm_{i}​(\mathbf r_{i}​−\mathbf R)\times \mathbf a_{i}​+\sum_{i=1}^nm_{i}\mathbf R \times \mathbf a_{i}​
$$
由于$\sum_{i=1}^nm_{i}​(\mathbf r_{i}​−\mathbf R)=0$，所以上式可以化简为：
$$
\mathbf F=M \mathbf R \times \mathbf A
$$
这就是Drake的CalcCenterOfMassTranslationalVelocityInWorld函数的数学实现的核心公式。它利用了系统的质心位置、质心加速度和外力矩，来计算系统的质心速度。具体的代码实现可以参考。