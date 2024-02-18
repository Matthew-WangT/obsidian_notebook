# Intro
## contributions：
- 降阶倒立摆模型
- 关于接触点的角动量是描述双足机器人的一个**关键变量**
- 关于接触点的CoM的水平位置+角动量优于典型的LIP模型=>这种提升的原因是CoM的角动量的处理方式
# 全混合模型+质心动力学
角动量变换公式（叉乘的二维版本）
$$
L=L_{c}+m \left[ \begin{array}{\ll}
x_{c} \\
z_{c}
\end{array}
\right]\times
\left[ \begin{array}{\ll}
\dot{x}_{c} \\
\dot{z}_{c}
\end{array}
\right]
$$
单支撑模型：
$$
\begin{array}{lc}
\dot{x}_{c}=\frac{L}{mz_{c}}+\frac{\dot{z}_{c}}{z_{c}}x_{c}-\frac{L_{c}}{mz_{c}} \\
\dot{L}=mgx_{c}+u_{a}
\end{array}
$$
# 质心动力学近似模型
ALIP：
认为CoM的高度恒定，也即：$z_{c}=H$，$\dot{z}_{c}=0$，$\ddot{z}_{c}=0$，那么将单支撑模型变换为：
$$
\begin{array}{\ll}
\dot{x}_{c}=\frac{L}{mH}-\frac{L_{c}}{mH} \\
\dot{L}=mgx_{c}+u_{a}
\end{array}
$$
省略掉上式中的$L_{c}$项，那么有
$$
\begin{array}{\ll}
\dot{x}_{c}=\frac{L}{mH} \\
\dot{L}=mgx_{c}+u_{a}
\end{array}
$$
使用角动量的优势：
- 提供了对当前步态更全面的表示
- L对身体电机扭矩输入的变化不敏感
# 角动量滤波
Prediction：
$$
\begin{array}{ll}
L^y(k)=AL^y(k-1)+Bu(k)+\delta
\end{array}
$$
Correction：
$$
L^y_{obs}(k)=CL^y(k)+\epsilon
$$
其中，$A=B=C=1$，$u(k)=(mgx_{c}(k)+u_{a}(k))\Delta T$。
The update formula：
$$
L^y(k)=(I-K(k)C)(AL^y(k-1)+Bu(k))+K(k)L^y_{obs}(k)
$$
# tips
- 相对度（By NB）
	- relative degree（相对度）是控制理论中的一个重要概念，它描述了系统输入和输出之间的相关性。相对度越高，表示系统的输出对输入的变化越不敏感，需要更多的积分器来实现反馈线性化。
- 力矩就等于角动量的时变率
- 关于零动态（the zero dynamics）
	- 在机器人学中，`the zero dynamics`是指一个非线性系统的内部动态，它不受输入或输出的影响。换句话说，它是系统在输出为零时的行为。这个概念可以用来分析和控制机器人的稳定性和性能。