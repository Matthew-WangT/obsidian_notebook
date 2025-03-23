- OP面临的挑战：
	- Dealing with contact (legged locomotion, manipulation, etc.)
	- Bridging the gap between model-based control and RL
	- Making RL more data efficient byincorporating prior knowledge
	- Safety guarantees for uncertain nonlinear systems
	- Dealing with other (possibly adversarial) agents
- 课程的内容：
	- Optimization-based control techniques
	- Focus on robotics applications over theory
	- Homeworks(~4)focused on algorithm implementation
	- Course project in groups of 1-5 (do something cool!)
- 安排：
	- 略
## 控制仿射系统（Control Affine System）：
$$\dot{x}=f_o(x)+B(x)u$$
大部分系统可以写成这种形式，如单摆：
$$ml^2\ddot{\theta}+mglsin(\theta)=\tau$$
将$\tau$视为控制输入，则有
$$f_o(x)=\left[\begin{array}{l}
\dot{\theta} \\
-\frac{g}{l}sin(\theta)
\end{array}\right],
B(x)=\left[\begin{array}{l}0\\\frac{1}{ml^2}\end{array}\right]$$
## Manipulator Dynamics（一种重写欧拉-拉格朗日方程的方法）:
$$M(q)\dot{v}+C(q,v)=B(q)u$$
其中$M(q)$是质量矩阵，$C(q,v)$是Dynamics Bias（科里奥利力及重力项），$B(q)$是输入雅各比。
速度运动学：
$$\dot{q}=G(q)v$$
then:
$$\dot{x}=f(x,u)=\left[ \begin{array}{l} 
G(q)v\\
-M(q)^{-1}(B(q)u-C)
\end{array} \right]$$
将单摆写成这种形式：
$$M(q)=ml^2,C(q,v)=glsin(\theta),B=I,G=I$$
所有的机械系统可以写成这种形式。
## 线性系统
$$\dot{x}=A(t)x+B(t)u$$
- 如果$A(t)=A,B(t)=B$，那么该系统为时不变系统。
- 否则称为时变系统。
- Super important in control！
- 通常可以将非线性系统线性化：
$$\dot{x}=f(x,u)->A=\frac{\partial f}{\partial u}$$
## 平衡点（equilibria）
A point where the system will ”remain at rest“：
$$\dot{x}=f(x,u)=0$$
- 第一个控制问题：能否移动平衡点？
### 平衡点稳定性（Stability of Equilibria）
$$\frac{\partial f}{\partial x}<0\to稳定,\frac{\partial f}{\partial x}>0\to不稳定$$
对于高维的情况，$\frac{\partial f}{\partial x}$是雅各比矩阵的形式，我们可以看特征值的实部。
$$Re\left[eig(\frac{\partial f}{\partial x})\right]<0\to稳定,否则不稳定$$
