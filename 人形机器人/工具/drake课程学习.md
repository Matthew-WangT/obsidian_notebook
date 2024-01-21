准备记录一些零碎的笔记。
# Lec2 非线性动力学
通过拉格朗日动力学公式，可以得到🎊单摆的动力学为
$$
ml^2\ddot{\theta}+b\dot{\theta}+mgl\sin(\theta)=u
$$
当$b\sqrt{ \frac{g}{l} }\gg ml^2$时（加上），系统为重阻尼（heavily damped regine），此时忽略掉加速度项，有：
$$
b\dot{\theta}=u-mgl\sin(\theta)
$$
通过这个公式，可以很容易画出系统的相图。
- 单摆的自然（固有）频率？
	- 自然频率（natural frequency）是指一个物体在没有外力作用时自由振动的频率
	- 单摆的自然频率是指一个物体在没有外力作用时自由振动的频率，它只取决于单摆的长度和重力加速度：$\sqrt{ \frac{g}{l} }$，单位是$\frac{1}{s}$
类似地，我们也能画出完整的系统相图：
![|500](单摆系统相图.png)
> 在圈内部分属于李雅普诺夫稳定
# Lec3 
## 反馈取消（feedback cancellation）
对于单摆系统
$$
ml^2\ddot{\theta}+b\dot{\theta}+mgl\sin(\theta)=u
$$
如果令$u=2mgl\sin(\theta)$，那么就相当于将重力“反向”了，最终单摆将稳定到上方
但是一般执行器存在扭矩限制，因此上述控制器如果用于实际控制中，会卡在某个位置
## Intro to optimal control

# Lec5
> LQR的局限是只能用线性化模型
> DP有维度诅咒
## LQR for nonlinear systems
$$
\dot{x}=f(x,u)\to \dot{x}=Ax+Bu
$$
linearize about some nominal $(x_{0},u_{0})$
 $$
\dot{x}\approx f(x_{0},u_{0})+\frac{\partial f}{\partial x}(x-x_{0})+\frac{\partial f}{\partial u}(u-u_{0})
$$
change variables
$$
\begin{array}{\ll}
\bar{x}=x-x_{0},\bar{u}=u-u_{0} \\
\dot{\bar{x}}=\dot{x}-\dot{x}_{0}
\end{array}
$$
假設$f(x_{0},u_{0})=0$，那么$\dot{x}_{0}=0$
单摆线性化的例子：
$$
ml^2\ddot{\theta}+b\dot{\theta}+mgl\sin(\theta)=\tau
$$
关于最上方点进行线性化->
$$
x_{0}=\left[ \begin{array}{cl}
\pi \\
0
\end{array}\right],u_{0}=0
$$
那么有
$$
\frac{\partial f}{\partial x}=\left[
\begin{array}{\ll}
0&1 \\
-\frac{g}{l}\cos \theta &-\frac{b}{ml^2}
\end{array}
\right],
\frac{\partial f}{\partial u}=\left[
\begin{array}{\ll}
0 \\
\frac{1}{ml^2}
\end{array}
\right]
$$
设$m=l=1,b=0,g=10$，有
$$
\dot{\bar{x}}=A \bar{x}+B \bar{u}
$$
then
$$
A=\left[
\begin{array}{\ll}
0&1 \\
10&0
\end{array}
\right],
B=\left[
\begin{array}{\ll}
0 \\
1
\end{array}
\right]
$$
$Av=\lambda v$
## LQR Appreciation
令$\bar{u}-K\bar{x}$,那么我们获得了$A,B,Q,R$之后就能确定$K$的值
$$
\begin{array}
{\ll} \\
\dot{x}=Ax+Bu.u=-Kx \\
\dot{x}=(A-BK)x
\end{array}
$$
LQR for pendulum
 $$
A=\left[\begin{array}{cc}
0&1 \\
10&0
\end{array}\right],
B=\left[\begin{array}{\ll}
0 \\
1
\end{array}\right],
Q=\left[\begin{array}{cc}
10&0 \\
0&1
\end{array}\right],
R=\left[\begin{array}{\ll}
r
\end{array}\right],
K=\left[\begin{array}{\ll}
k_{1},k_{2}
\end{array}\right]
$$
Linearizing the manipulator eqs
$$
A=\left[\begin{array}{cc} 
0 & I \\
\dots& \dots
\end{array}\right]
$$
# Lec6
 