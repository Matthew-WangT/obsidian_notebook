# 激活函数
#激活函数
# 1. ReLU
最受欢迎的激活函数是**修正线性单元**（Rectified linear unit，_ReLU_）， 因为它实现简单，同时在各种预测任务中表现良好。
- 函数:
$$
ReLU(x)=max(0,x).
$$
- 曲线：
![[attachments/Pasted image 20250613142332.png]]
### 1.1 ELU
公式：
$$
f(x) =
\begin{cases}
x & \text{if } x > 0 \\
\alpha(\exp(x) - 1) & \text{if } x \leq 0
\end{cases}
$$
导数：
$$
f'(x) =
\begin{cases}
1 & \text{if } x > 0 \\
\alpha \exp(x) & \text{if } x \leq 0
\end{cases}
$$
- 曲线
![[attachments/elu_function_analysis.png]]
## 2. sigmoid
它将范围（-inf, inf）中的任意输入压缩到区间（0, 1）中的某个值.
- 函数
$$
\text{sigmoid}(x)=\frac{1}{1+e^{-x}}
$$
- 曲线
![[attachments/Pasted image 20250613142559.png]]
- 导数
$$
f(x)'=f(x)(1-f(x))
$$
- 导数曲线
![[attachments/Pasted image 20250613142702.png]]
## 3. tanh
与sigmoid函数类似， tanh(双曲正切)函数也能将其输入压缩转换到区间(-1, 1)上.
当输入在0附近时，tanh函数接近线性变换。 函数的形状类似于sigmoid函数， 不同的是tanh函数关于坐标系原点中心对称.
- 函数
$$
\text{tanh}(x)=\frac{1-e^{-2x}}{1+e^{-2x}}
$$
- 曲线
![[attachments/Pasted image 20250613143049.png]]
- 导数
$$
f(x)'=1-f(x)^2
$$
- 导数曲线
![[attachments/Pasted image 20250613143056.png]]

ref: https://zh.d2l.ai/chapter_multilayer-perceptrons/mlp.html#subsec-activation-functions
