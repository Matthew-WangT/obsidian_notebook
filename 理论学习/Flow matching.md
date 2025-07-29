# 背景知识
## 归一化流
设 $f: \mathbb{R}^d \rightarrow \mathbb{R}^d$ 是一个连续可微的函数，它将 $\mathbb{R}^d$ 中的元素进行转换，并且具有连续可微的反函数 $f^{-1}$。$q_0(x)$ 是 $\mathbb{R}^d$ 上的一个密度函数，而 $p_1(\cdot)$ 是由以下采样过程诱导的密度：

$$
x \sim q_0
$$
$$
y = \phi(x)
$$
这对应于通过映射 $f$ 转换 $g_0$ 的样本。使用 #变量变换规则(change-of-variable rule)，我们可以计算 $P_1$ 的密度为：

$$
\begin{array}{ll}
p_1(y) &= q_0(\phi^{-1}(y)) \left| \det\left[ \frac{\partial \phi^{-1}}{\partial y}(y) \right] \right|  \\
&= \frac{q_0(x)}{\left| \det\left[ \frac{\partial \phi}{\partial x}(x) \right] \right|} \quad with \, x = \phi^{-1}(y) 
\end{array}
$$
其中 $\det$ 表示雅可比行列式(determinant)。









> ref: 
> https://arxiv.org/abs/2412.06264
> https://mlg.eng.cam.ac.uk/blog/2024/01/20/flow-matching.html

