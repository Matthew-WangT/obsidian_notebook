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
