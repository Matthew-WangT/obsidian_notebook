# 内容：
- 连续的ODEs->离散时间仿真
- 更多地关注稳定性
# 动机：
- 通常，对于$x(t)$，无法求解$\dot{x}=f(x)$。
- 出于便于计算的角度，需要使用离散值来表示$x(t)$。
- 离散时间模型能够描述一些连续ODEs无法描述的效果
# 离散时间动力学
- “Explicit” Form：
$$x_{k+1}=f_d(x_k,u_k)$$
- 最简单的离散化：
$$x_{k+1}=x_k+hf(x_k,u_k)$$
其中h是离散时间。
- 单摆仿真
在仿真中，bloms up了，why？
- in continuous time：
$$Re\left[ eig(\frac{\partial f}{\partial x}) \right]<0\to Stable$$
- 对于离散时间动力学而言，动力学映射为：
$$X_N=f_d(f_d(f_d(...f_d(x_0))))$$
- Linearize apply chain rule:
$$\frac{\partial x_n}{\partial x_0}=\frac{\partial f_d}{\partial x}\frac{\partial f_d}{\partial x}\frac{\partial f_d}{\partial x}...\frac{\partial f_d}{\partial x}|_{x_0}=A_d$$
- Let's apply this to pendulum + forward Euler:
$$x_{k+1}=x_k+hf(x_0)$$$$Ad=\frac{\partial (x_k+hf(x_0))}{\partial x_k}=I+h\left[ \begin{array}{ll} 
0&1\\
-\frac{g}{lcos(\theta)}&0
\end{array} \right]$$
$$eig(Ad|_{\theta=0})=1\pm 0.313i\to unstable$$
- Plot |eig(Ad)| vs. h
	- only (marginally) stable in limit h->0.边界稳定
- Take away Message:
	- Be careful when discretizing ODEs;
	- Sanity check based on e.g. energy behavior; (conservation and/or dissipation);
	- Don't use forward Euler integration.
- A better explicit intigrator
	- 4阶龙格库塔方法（industry standard）
	- Intuition:
		- Euler fits a line segment over each time step
		- RK4 fits a cubic polynomial->much better accuracy!
	- 伪代码：
		- $k_1=f(x_k)$
		- $k_2=f(x_k+1/2hk_1)$
		- $k_3=f(x_k+1/2hk_2)$
		- $k_4=f(x_k+hk_3)$
		- $x_{k+1}=x_k+\frac{h}{6}(k_1+2k_2+2k_3+k_4)$
- Euler vs. RK4
Euler:
![[Pasted image 20230128122548.png]]
RK4:
![[Pasted image 20230128122530.png]]
  - Take Away Messages
	  - accuracy win=>额外的计算成本
	  - Even sophisticated integrator have issues =>always sanity check
# Implicit Form：
$$f_d(x_{k+1},x_k,u_k)=0$$
- simplest example:
	- $x_{k+1}=x_k+hf(x_{k+1})$
- How do we simulate?
	- write as:
	- $f_d(x_{k+1},x_k,u_k)=x_k+hf(x_k+1)-x_{k+1}=0$
	- Solve root-finding problem in $x_{k+1}$
	-  单摆仿真
		- Opposite energy behavior from forward Euler.
		- Discretization adds artificial damping
		-  While unphysical, this effect allows simulators to fake big steps and is sometimes convenient.
		- Very common in low-fi simulators in graphics/robotics.
- Take Aways Messages:
	- Implicit methods are often "more stable" than explicit counferpork
	- For forward simulation，solving implicit equation can be more expensive.
	- In many "direct" fras opt methods they are not any more expensive to use!
# Discretizing Controls:
- So far we'are focus on discretizing $x(t)$
- we also have $u(t)$
- simplest option:
	- $u(t)=u_k, t_k\le t<t_{k+1}$=>“zero-order hold”
- (Possibly) Better Opyion:
	- $u(t)=u_k+(\frac{u_{k+1}-u_k}{h})(t-t_k)$=>“First-order hold”
	- Can approximate $u(t)$ with fewer knot points
	- Not much extern work over zero-order hold.
	- Super common (e.g. classic DIRCOL)
- Other Options:
	- we can keep playing this game with higher-order polynomials
	- In many control applications $u(t)$ is not smooth (e.g. bang-bang).Therefore high-order polynomials are not good approximations.
	- Zero-oredr and first-order hold are most common 
- 重要问题：反馈线性化（(partial) feedback linearization）的缺点？
	- 反馈线性化的核心思想是指使用系统模型和控制输入来抵消动力学
	- 1. 欠驱动时不能用。
	- 2. 由于系统模型不够精确，那么将会导致稳健性问题。
	- 3.引起性能问题。如Asimo，使用了反馈线性化技术，抵消机器人的自然动力学，在能量上非常低效。