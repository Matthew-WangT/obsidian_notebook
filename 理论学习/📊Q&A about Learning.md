# 1.Reinforcement  Learning
## RL中如何选择激活函数？
GPT：

|模块|位置|常用激活函数|原因|
|---|---|---|---|
|Actor|隐藏层|ReLU / ELU / Tanh|非线性强，能处理复杂策略|
|Actor|输出层|**Tanh**（或 Sigmoid）|将输出压缩到 [−1,1][-1, 1]，便于动作归一化|
|Critic|隐藏层|ReLU / ELU|稳定学习，不易梯度爆炸|
|Critic|输出层|无激活|输出为任意实数即可|
## 神经网络参数量的选择，是一种ART吗

## Welford's online algorithm


## HER的研究结果表明，与领域无关的reward shaping效果并不好，如何理解？

---
# 2.Deep Learning
## 几种常见的激活函数有什么特点？
### 三种常见的激活函数
[[DL#激活函数]]

### 特点

| 情况           | 推荐激活函数             | 原因              |
| ------------ | ------------------ | --------------- |
| 快速实验原型       | ReLU               | 简单有效            |
| 网络容易出现“死神经元” | ELU / Leaky ReLU   | 负区有梯度           |
| 训练不稳定或梯度消失   | ELU                | 输出近似 0 均值，有缓解作用 |
| 有归一化/BN 层    | ReLU / ELU         | 都能配合良好          |
| RNN、时间序列     | tanh               | 在 LSTM/GRU 中是标配 |
| 模型性能要求极高     | Swish / GELU / ELU | 更复杂但更稳定（可后续尝试）  |
## 什么是梯度消失？

- 这或许是一个解答：
> AlexNet将sigmoid激活函数改为更简单的ReLU激活函数。 一方面，ReLU激活函数的计算更简单，它不需要如sigmoid激活函数那般复杂的求幂运算。 另一方面，当使用不同的参数初始化方法时，ReLU激活函数使训练模型更加容易。 当sigmoid激活函数的输出非常接近于0或1时，这些区域的梯度几乎为0，因此反向传播无法继续更新一些模型参数。 相反，ReLU激活函数在正区间的梯度总是1。 因此，如果模型参数没有正确初始化，sigmoid函数可能在正区间内得到几乎为0的梯度，从而使模型无法得到有效的训练。ref: https://zh.d2l.ai/chapter_convolutional-modern/alexnet.html#id13

