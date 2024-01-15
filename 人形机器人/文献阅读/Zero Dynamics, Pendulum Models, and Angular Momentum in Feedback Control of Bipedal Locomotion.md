# Intro
## contributions：
- 降阶倒立摆模型
- 关于接触点的角动量是描述双足机器人的一个**关键变量**
- 关于接触点的CoM的水平位置+角动量优于典型的LIP模型=>这种提升的原因是CoM的角动量的处理方式
## tips
- 关于零动态（the zero dynamics）
	- 在机器人学中，`the zero dynamics`是指一个非线性系统的内部动态，它不受输入或输出的影响。换句话说，它是系统在输出为零时的行为。这个概念可以用来分析和控制机器人的稳定性和性能。

# Part 2（全混合模型+质心动力学）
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
使用角动量的优势：
- 

