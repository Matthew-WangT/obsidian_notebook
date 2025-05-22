---
tags:
  - "#MPC"
  - "#manipulate"
doc_type: 
aliases: 
finished: false
creation: 2025-05-13 10:04
---
# 摘要
提出了一种MPC方法，该方法专门用于稳健地执行单个约束序列，这对应于TAMP计划的一个离散决策序列。我们将整体控制问题分解为三个子问题（求解顺序航路点、它们的时序以及一个短推后边界路径），每个子问题都是一个非线性程序，在每个MPC周期中在线求解。

# 问题描述
系统配置空间为$X\in\mathbb{R}^{n}$，包括机器人的自由度以及操作自由度，如相对抓取、推和放置姿态。
系统状态：$x=(x,\dot{x})$
约束序列OCP问题通过一个元组指定：
$$
(\hat{\phi}_{1:K},\bar{\phi}_{1:K})
$$
该元组是一个K路径点约束函数$\hat{\phi}_k:X\to \mathbb{R}^{\hat{d}^k}$的序列，以及 K 运行约束函数$\bar{\phi}_k:X\times \mathbb{R}^n\to \mathbb{R}^{\bar{d}^k}$。每个约束函数$\phi$可能有不同的输出维度（约束数量），并假设是光滑可微分的。目标是找到一个轨迹$\xi$及其时间$t_{1:K},t\in R_{+}$，以最小化:
$$
\operatorname*{min}_{\xi,t_{1};\bar{\kappa}}\;t_{K}+\alpha\int_{0}^{t_{K}}c(\xi(t),\dot{\xi}(t),\ddot{\xi}(t))\;\;d t
$$
