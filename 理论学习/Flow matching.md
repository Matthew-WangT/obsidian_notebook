# 0. 概述
流匹配的框架基于学习速度场（也称为矢量场）。每个速度场通过在称为模拟的过程中求解常微分方程 （ODE） 来定义流动$\phi_{t}$。流动是 d 维欧几里得空间 Rd 的确定性、时间连续双射变换。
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
$u$跟导数很像。$\phi_{t}$将初始条件$x_{0}$映射到时间$t$的常微分方程解：
$$
x_{t}:=\phi_{t}(x_{0})=x_{0}+\int_{0}^t \, u_{s}(x_{s})ds 
$$
### 1.3.3 连续变量变化
现在仅定义了映射$\phi_{t}(x)$；要使它成为一个有用的归一化流，我们还需要计算雅可比行列式的对数绝对值！
由$\phi_{t}$（或等效地由$u_{t}$）诱导的密度可以通过以下方程计算:
$$
\frac{\partial}{\partial_{t}}p_{t}(x_{t})=-(\nabla \cdot(u_{t}p_{t}))x_{t}
$$
关于$p_{t}$时间演化的这个陈述通常被称为传输方程。我们将$p_{t}$称为由$u_{t}$诱导的概率路径。
在 log 空间计算全导数得到：
$$
\frac{d}{dt}\log p_{t}(x_{t})=-(\nabla \cdot u_{t})x_{t}
$$
得到 log 密度
$$
\log p_{t}(x)=\log p_{0}(x_{0})-\int_{0}^t \, (\nabla \cdot u_{s})x_{s}ds 
$$
因此，对一个向量场神经网络$u_{\theta}=\mathbb{R}_{+}\times \mathbb{R}^d \to \mathbb{R}^d$进行参数化会诱导一个参数化的log密度
$$
\log p_{\theta}(x):=\log p_{1}(x)=\log p_{0}(x_{0})-\int_{0}^1 \, (\nabla \cdot u_{\theta})x_{t}dt 
$$
在实践中，要计算$\log p_{t}$，可以联合求解$x_{t}$的时间演化和它的对数密度$\log p_{t}$
$$

\frac{d}{dt} \begin{pmatrix} x_{t}\\ \log p_t(x_t) \end{pmatrix} = \begin{pmatrix} u_\theta(t, x_t) \\ -\operatorname{div} u_\theta(t, x_t) \end{pmatrix}
$$
或者仅求解$x_{t}$，然后使用求积方法来估计$\log p_{t}(x_{t})$.
### 1.3.4 训练 CNFs
与任何流类似，CNFs 可以通过最大对数似然进行训练
$$
\mathcal{L}(\theta)=\mathbb{E}_{x \sim q_{1}}[\log p_{1}(x)]
$$
其中期望值是在数据分布上计算的，$p_{1}$是参数化分布。这涉及到对样本$x_{t}$的时间演化和对数似然$\log p_{t}$的积分，这两个项都是参数化向量场$u_{\theta}(t,x)$的函数。这需要
- 训练时需要进行昂贵的数值 ODE 模拟
- 漂移的估计值需要能够随着高维数而很好地扩展
CNFs 表达能力非常强，因为它们参数化了大量流，因此也参数化了概率分布。然而，由于每次迭代都需要进行 ODE 积分，训练过程可能非常缓慢。人们可能会想，是否存在一种“无模拟”的训练方法，即不需要任何积分，来训练这些 CNFs。
# 2. 流匹配
Flow Matching 是一种训练CNF模型的无模拟方法，我们直接针对参数化向量场$u_{\theta}$建立回归目标，其形式为
$$
\mathcal{L}(\theta)=\mathbb{E}_{t\sim U[0,1]}\mathbb{E}_{x\sim p_{t}}[\mid\mid u_{\theta}(t,x)-u(t,x) \mid\mid^2]
$$
在上述公式中，$u(t,x)$是一个诱导概率路径（或桥梁）$p_{t}$的向量场，该路径将参考$p_{0}$插值到$p_{1}$，即
$$
\log p_{1}(x)=\log p_{0}-\int_{0}^1 \, (\nabla \cdot u_{t})x_{t}dt 
$$
用文字来说：我们针对所有$t\in[0,1]$, 对$u_{t}(x)$进行回归.
当然，这需要知道一个有效的$u(t,x)$，如果我们已经可以访问$u_{t}$，那么学习近似$u_{\theta}(t,x)$就没有意义了！但正如我们将在下一节中看到的，我们可以利用这种公式来构建一个有用的目标$u_{\theta}(t,x)$，而无需显式计算$u(t,x)$。
## 2.1 条件流
回顾一下，传输方程将向量场$u_{t}$与（概率路径$p_{t}$的）时间演化联系起来。
$$
\frac{\partial p_{t}(x)}{\partial t}=-\nabla \cdot(u_{t}(x)p_{t}(x))
$$
因此构建$p_{t}$和$u_{t}$是等价的。一个关键思想是表示概率路径为涉及潜在变量$z$的联合的边缘: $p_{t}(x_{t})=\int p(z)p_{t|z}(x_{t}|z) \, dz$.其中$p_{t|z}(x_{t}|z)$是一个条件概率路径，在$t=0$和$t=1$处满足某些边界条件，以便$p_{t}$成为一个在$q_{0}$和 $q_{1}$之间插值的有效路径。






> ref: 
> https://arxiv.org/abs/2412.06264
> https://mlg.eng.cam.ac.uk/blog/2024/01/20/flow-matching.html

