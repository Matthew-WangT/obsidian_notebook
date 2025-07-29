# 1. 背景知识
## 1.1 归一化流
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

将神经网络作为变换$\phi_{\theta}$。那么关键任务就变成了优化神经网络的参数$\theta$。

## 1.2 通过最大似然学习流参数
学习参数$\theta$的一个自然优化目标是在模型下考虑最大化数据的概率：
$$
\arg \max_{\theta} \mathbb{E}_{x \sim D}[\log p_{1}(x)]
$$
将$\phi(\theta)$参数化为深度神经网络会导致一些约束：
- 我们如何确保可逆性？
- 我们如何计算它的逆？
- 我们如何高效地计算雅可比矩阵？

设计流$\phi$因此需要在流的表示能力（以及由此概率模型的表示能力）与上述考虑因素之间进行权衡，以便流能够被高效地训练。
## 1.3 残差流
计算雅可比行列式通常非常昂贵（因为这需要流中的d次自动微分），所以我们要求$\phi$的结构。
### 1.3.1 满秩残差
基于残差连接的表达性流被提出为表达性和高效行列式估计之间的一个有趣折中方案。它们的形式如下：
$$
\phi(x)=x+\delta u_{k}(x)
$$
可以得到无偏的似然估计。与自回归流以及低秩残差归一化流不同，上式中的更新具有满秩雅可比矩阵，通常导致更丰富的变换。
![[attachments/Jacobian structure of different normalising flows..png]]
我们也可以组合这些流来得到一个新的流：
$$
\phi=\phi_{K}\cdot \dots \cdot \phi_{2}\cdot \phi_{1}
$$
### 1.3.2 连续时间限制
已知残差流的形式为$\phi(x)=x+\delta u_{k}(x)$，那么
$$
\frac{\phi(x)-x}{\delta}=u(x)
$$





> ref: 
> https://arxiv.org/abs/2412.06264
> https://mlg.eng.cam.ac.uk/blog/2024/01/20/flow-matching.html

