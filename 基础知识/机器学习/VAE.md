#VAE 
# 自编码器 Auto Encoder
传统的自编码器（Autoencoder, AE）通过一个编码器（Encoder）将输入数据压缩成一个低维的潜在向量（latent vector），再由一个解码器（Decoder）尝试从这个向量中重构原始数据。然而，AE的潜在空间是离散且不连续的，直接在潜在空间中采样并解码，往往无法生成有意义的新数据。
![[attachments/Pasted image 20250820151044.png]]

# 变分方法 Variational Methods
## 预备知识
### 随机变量、概率分布和期望
- 大写 $X$ 表示一个随机变量。
- 大写 $P(X)$ 表示该变量的概率分布。
- 小写 $x∼P(X)$ 表示通过某种生成过程从概率分布 $P(X)$ 中**采样**（ ∼ ）得到的值 $x$。
- 小写 $p(X)$ 是 $X$ 分布的密度函数。它是一个定义在测度空间 $X$ 上的标量函数。
- $p(X=x)$ （简写为 $p(x)$ ）表示在特定值 $x$ 处评估的密度函数。
### 贝叶斯定理：
$$
p(Z|X)=\frac{p(X|Z)p(Z)}{p(X)}
$$
- $p(Z|X)$ 是后验概率："给定图像，这个是猫的概率是多少？"如果我们能够从 $z∼P(Z|X)$ 中采样，我们可以使用它来制作一个猫分类器，告诉我们给定的图像是否是猫。
- $p(X|Z)$ 是似然性："给定 $Z$ 的值，这个计算在某个类别（{"是猫" / "不是猫"}）下图像 $X$ 的可能性。"如果我们能够从 $x∼P(X|Z)$ 中采样，那么我们生成猫的图像和非猫的图像就像生成随机数一样容易。
- $p(Z)$ 是先验概率。这捕获了我们关于 $Z$ 的任何先验信息——例如，如果我们认为所有存在的图像中有 $1/3$ 是猫，那么 $p(Z=1)=\frac{1}{3}$ 和 $p(Z=0)=\frac{2}{3}$ 。
##  问题构建
我们关注的关键问题是后验推理，即计算隐藏变量 Z 上的函数。后验推理的一些典型例子：
- 根据这段监控录像 $X$ ，嫌疑人是否出现在其中？
- 根据这个推特信息 $X$ ，作者是否抑郁？
- 根据历史股价 $X_{1:t−1}$ ， $X_t$ 会是什么？

我们通常假设已知如何计算似然函数 $P(X|Z)$ 和先验 $P(Z)$ 上的函数。

问题在于，对于像上述这样复杂的任务，我们通常不知道如何从 $P(Z|X)$ 中采样或计算 $p(X|Z)$ 。或者，我们可能知道 $p(Z|X)$ 的形式，但相应的计算非常复杂，以至于我们无法在合理的时间内评估它。我们可以尝试使用基于采样的方法，如 MCMC，但这些方法的收敛速度很慢。
## 均值场近似的后变分下界
变分推理背后的思想是：让我们在易于处理的参数化分布 $Q_{\phi}(Z|X)$ （如高斯分布）上进行推理，我们知道如何对它进行后验推理，但调整参数 $\phi$ ，使得 $Q_{\phi}$ 尽可能接近 $P$ 。
这通过下图进行了直观说明：蓝色曲线是真实后验分布，绿色分布是通过优化拟合蓝色密度的变分近似（高斯）。
![[attachments/Pasted image 20250822145548.png]]
分布的"接近"意味着什么？均值场变分贝叶斯（最常见的一种）使用反向 #KL散度 作为两个分布之间的距离度量。
$$
KL(Q_{\phi}(Z|X)\mid\mid P(Z|X))=\sum_{z\in Z}q_{\phi}(z|x)\log \frac{q_{\phi}(z|x)}{p(z|x)}
$$
通过将条件概率公式$p(z|x)=\frac{p(x,z)}{p(x)}$带入上式，我们可以得到：
$$
KL(Q\mid\mid P)=\log p(x)+\sum_{z}q_{\phi}(z|x)\log \frac{q_{\phi}(z|x)}{p(z,x)} \tag{1}
$$
因为 logp(x) 相对于 ϕ 是固定的，所以
$$
\arg_{\phi} \min KL(Q\mid\mid P)= \arg_{\phi} \min \sum_{z}q_{\phi}(z|x)\log \frac{q_{\phi}(z|x)}{p(z,x)}
$$
我们定义
$$
\mathcal{L}=-\sum_{z}q_{\phi}(z|x)\log \frac{q_{\phi}(z|x)}{p(z,x)}
$$
那么：
$$
\arg_{\phi} \min KL(Q\mid\mid P) = \arg_{\phi} \max \mathcal{L}=\mathbb{E}_{Q}\left[ \log p(x|z)+\log \frac{p(z)}{q_{\phi}(z|x)} \right]
$$
在文献中， $\mathcal{L}$ 被称为变分下界，如果我们能够计算 $p(x|z),p(z),q(z|x)$，它是计算上可行的。我们可以进一步重新排列项，得到一个直观的公式：
$$
\mathcal{L}=\mathbb{E}_{Q}[\log p(x|z)]-KL(Q(Z|X)\mid\mid P(Z))
$$
如果采样 $z∼Q(Z|X)$ 是一个将观测值 $x$ 转换为潜在码 $z$ 的"编码"过程，那么采样 $x∼Q(X|Z)$ 就是一个从 $z$ 重建观测值的"解码"过程。

因此， $\mathcal{L}$ 是预期"解码"似然（我们的变分分布如何将 $Z$ 的样本解码回 $X$ 的样本）之和，加上变分近似与 $Z$ 上的先验之间的 KL 散度。如果我们假设 $Q(Z|X)$ 是条件高斯分布，那么通常选择先验 $Z$ 为均值为 0、标准差为 1 的对角高斯分布。

为什么 $\mathcal{L}$ 被称为变分下界？将 $\mathcal{L}$ 代入公式(1)
$$
\begin{array}{cc}
 KL(Q\mid\mid P)=\log p(x) - \mathcal{L} \\
\log p(x)=\mathcal{L}+KL(Q\mid\mid P)
\end{array}
$$
该公式的通俗含义是， $p(x)$ ，即真实分布下数据点 $x$ 的对数似然，是 $\mathcal{L}$ 加上一个误差项 $KL(Q||P)$ ，该误差项捕捉了在 $X$ 特定值下 $Q(Z|X=x)$ 和 $P(Z|X=x)$ 之间的距离。

因为$KL(Q||P)≥0$， $logp(x)$ 必然大于 $\mathcal{L}$ 。因此 $\mathcal{L}$ 是 $logp(x)$ 的下界。 $\mathcal{L}$ 也被称为证据下界（ #ELBO ）：

请注意， $\mathcal{L}$ 本身包含近似后验分布与先验分布之间的 KL 散度项，因此 $logp(x)$ 中总共有两个 KL 项。
## 正向 KL 与反向 KL
参见：[[KL散度#正向 KL 与反向 KL]]
# VAE

# Ref 
- VAE: https://mfaulk.github.io/2024/09/08/vae.html
- AE: https://mfaulk.github.io/2024/07/26/pytorch-ae.html
- 变分方法: https://blog.evjang.com/2016/08/variational-bayes.html
