---
tags:
  - "#KL散度"
doc_type: 
aliases: 
finished: false
creation: 2025-06-05 15:15
---
# KL散度
## 信息量
$p(x)$表示事件$x$发生的概率，那么信息量为：
$$
-\log p(x)
$$
可以理解为一件事情发生之后的惊喜程度[^1]. 在信息论领域，发生概率越小的事件信息量越高，文本处理领域有很多例子。
## 信息熵
信息熵描述在整个事件空间会产生的平均信息量:
$$
H_{p}(X)=\sum_{x}p(x)\log\left( \frac{1}{p(x)} \right)
$$
## 交叉熵
针对同一个随机变量空间有两个分布，分别记作$p_{o}$和$p_{s}$；
- $p_{s}(x)$是我们主观认为$x$会发生的概率，下标s代表subjective；
- $p_{o}(x)$是客观上$x$会发生的概率，下标o代表 objective。
这种情况下，客观上这个随机事件$X$会给我们造成惊喜的期望应该是：
$$
H_{p_{o},p_{s}}(X)=\int p_{o}(x)\log\left( \frac{1}{p_{s}(x)} \right) \, dx 
$$
我们带着某个主观认知去接触某个客观随机现象的时候，会产生的平均惊喜度。
## 相对熵（ KL散度 ）
可以用应该用以**当前“世界观”产生的惊喜期望**和完全正确认识事件时产生的惊喜期望的差值来衡量主观认识和客观之间差异。
$$
\begin{array}{ll}
D_{KL}(p_{o}|p_{s})&=H_{p_{o},p_{s}}(X)-H_{p_{o}}(X) \\
&=\int p_{o}(x)\log\left( \frac{1}{p_{s}(x)} \right) \, dx -\int p_{o}(x)\log\left( \frac{1}{p_{o}(x)} \right) \, dx  \\
&=\int p_{o}(x)\log\left( \frac{p_{o}(x)}{p_{s}(x)} \right) \, dx 
\end{array}
$$
也可以写成这样的形式：
$$
KL(q,p)=\sum_{x}q(x)\log \frac{q(x)}{p(x)}=E_{X \sim q}\left[ \log \frac{q(x)}{p(x)} \right]
$$
# 近似KL散度

将$KL(q,p)$近似为[^2]:
- $\frac{1}{2}(\log p(x)-\log q(x))^2=\frac{1}{2}\left( \log \frac{p(x)}{q(x)} \right)^2=\frac{1}{2}(\log r)^2$, where $r=\frac{p(x)}{q(x)}$.
- $(r-1)-\log r$.
# 正向 KL 与反向 KL


[^1]: 一篇文章讲清楚交叉熵和KL散度 - 康斯坦丁的文章 - 知乎
https://zhuanlan.zhihu.com/p/573385147

[^2]: http://joschu.net/blog/kl-approx.html
