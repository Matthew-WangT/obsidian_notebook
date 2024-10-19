#  WBC实现
  WBC only considers the current moment. The WBC optimization task is expressed in the following form according to qpOASES:  
$$

\begin{split}

\min_{x} & \frac{1}{2} x^{T} H x+x^{T} g(w_{0}) \\

\text { s.t. } & lbA(w_{0}) \leq A x \leq ubA(w_{0}), \\

& lb(w_{0}) \leq x \leq ub(w_{0}),

\end{split}

$$
Where $x$ is the optimization variable, with a dimension of 42 in this framework, defined as follows:
$$
\begin{equation} x= [\mathbf{a}_{b}^T, \mathbf{a}_j^T, \mathbf{f}_c^T, \mathbf{T}_j^T]^T\end{equation}

$$  
where $\mathbf{a}_{b}^T \in \mathbb{R}^6$ is the base acceleration, $\mathbf{a}_j^T \in \mathbb{R}^{12}$ is the joint acceleration, $\mathbf{f}_c^T \in \mathbb{R}^{12}$ is the contact force and $\mathbf{T}_j^T \in \mathbb{R}^{12}$ is the joint torque.

In weighted WBC, a portion of the tasks serves as weighted costs, providing the optimization problem's $H$ and $g(w_0)$. Another portion of the tasks serves as constraints, providing $A$, $lbA$, $ubA$, $lb$, and $ub$. The definition of the tasks is shown in the following table.  

| Type       | Task                                                                       |
| ---------- | -------------------------------------------------------------------------- |
| cost       | Base XY linear acceleration task                                           |
| cost       | Base Z position task (using PD controller to estimate the acceleration)    |
| cost       | Base Angular task (using PD controller to estimate the acceleration)       |
| cost       | Swing leg position task (using PD controller to estimate the acceleration) |
| cost       | Contact force task                                                         |
| constraint | Floating base EOM task                                                     |
| constraint | Torque limit task                                                          |
| constraint | Friction cone task                                                         |
 
Every task is defined as a quadruple $\left(A, b, D, f\right)$ where
$$

\begin{split}

Ax -b = w\\

Dx - f \leq v\\

w \rightarrow 0, v \rightarrow 0

\end{split}

$$
To formulate the QP problem from task definitions, we use the following formula:
For cost task, we have $H=A^TA$ and $g=-A^Tb$.
 
For equality constrained task, we have $A_{qp} = A,lbA=b, ubA=b$
  
For non-equality constrained task, we have $A_{qp} = D,lbA=-\infty, ubA=f$
  
The stacking of tasks is defined as the concatenation of the matrices $A$, $b$, $D$, and $f$. Once multiple tasks are stacked, the parameters of the QP problem are obtained using the aforementioned formula. The qpOASES solver is then used to solve the problem.

# 质心Task改进
## 方案
改进有两种方案：
1. 补齐质心（加速度）task缺失的高阶项($\dot{J}\dot{q}$)
2. 用质心动量task来替代质心加速度task
由于暂时没有直接找到pinocchio中质心雅可比时间导数计算的可信方法，因此我暂时采用方案2，后续可以考虑直接计算质心雅可比（还在调研中）。
## 理论推导：
质心动量的公式如下：
$$
h_{G}=A_{G}(q)\dot{q}
$$
对等式两边进行求导，可得：
$$
\dot{h}_{G}=A_{G}(q)\ddot{q}+\dot{A}_{G}(q,\dot{q})\dot{q}
$$
也即：
$$
A_{G}(q)\ddot{q}=\dot{h}_{G} - \dot{A}_{G}(q,\dot{q})\dot{q}
$$
其中$\ddot{q}$是优化变量，整理成$\left(A, b, D, f\right)$ 形式，有：
$$
\begin{array}{l}
A=&A_{G}(q) \\
b=&\dot{h}_{G}^{*}+k_{p}(h_{G}^{*}-h_{G})- \dot{A}_{G}(q,\dot{q})\dot{q} \\
D=&0 \\
f=&0
\end{array}
$$
其中，$\dot{h}_{G}^{*}$根据mpc给出的input来计算（本质上是机器人受到的合外力/力矩），$h_{G}^{*}$为mpc计算得到的质心动量，其余量为测量量，质心动量矩阵（CMM）的时间导数$\dot{A}_{G}(q,\dot{q})$据当前的测量的配置和速度向量计算，在pinocchio中基于dccrba计算。

> Note：需要注意h的归一化问题

## 验证
- 编写完毕后，仅靠该项机器人会跌倒，但将centroidalModelType换为全质心动力学后,仅靠质心动力学task即可维持机器人正常站立，初步验证了该方法的正确性。
- 分支：matthew/dev/wbc-add-CM-task

# 质心相关Task
