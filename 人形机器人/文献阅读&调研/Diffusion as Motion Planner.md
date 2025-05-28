---
tags:
  - "#Diffusion"
  - "#Planner"
doc_type: 
aliases: 
finished: false
creation: 2025-05-27 14:11
---

# main idea
使用

# paper
## Motion Planning Diffusion: Learning and Planning of Robot Motions with Diffusion Models
ref: https://arxiv.org/abs/2308.01557
### Abstract
提出了一种基于扩散模型的机器人运动规划方法，旨在通过学习轨迹分布的先验信息来加速运动规划优化。该方法利用扩散模型的逆去噪过程，直接从条件于任务目标的后验轨迹分布中采样，从而生成符合任务需求的运动轨迹。

**主要贡献：**

1. **学习运动轨迹的先验分布：** 通过训练扩散模型，学习机器人运动轨迹的先验分布，捕捉高维度的运动模式。
2. **条件采样生成轨迹：** 在给定任务目标的条件下，利用扩散模型的逆去噪过程，直接从后验轨迹分布中采样，生成符合任务需求的运动轨迹。
3. **提高泛化能力：** 通过在未见障碍物的环境中进行测试，验证了该方法在不同环境下的泛化能力

轨迹数据集生成：https://arxiv.org/abs/1707.07383
## PRESTO: Fast Motion Planning Using Diffusion Models Based on Key-Configuration Environment Representation
refer: https://kiwi-sherbet.github.io/PRESTO/
### Abstract
引入了一个学习导向的运动规划框架，该框架使用扩散模型生成种子轨迹以进行轨迹优化。给定一个工作区，我们的方法通过由一组稀疏的任务相关关键配置组成的环境表示来近似配置空间（C-space）障碍，然后将其用作扩散模型的条件输入。扩散模型集成了正则化项，这些项鼓励在训练期间实现平滑、无碰撞的轨迹，而轨迹优化则优化了生成的种子轨迹，以纠正任何碰撞的片段。实验结果表明，通过我们的 C 空间基础扩散模型学习的高质量轨迹先验能够在狭窄通道环境中高效生成无碰撞轨迹，优于以前基于学习和规划的基线。

![[attachments/PRESTO.png]]

使用先前数据中的关键配置来近似这些C-space，并根据此表示生成轨迹。使用运动规划损失训练的条件扩散模型提供了初始解决方案，随后通过轨迹优化对其进行了改进。
![[attachments/presto_pipeline.png]]

## Potential Based Diffusion Motion Planning
ref: https://arxiv.org/abs/2407.06169
### Abstract
在高维空间中进行有效的运动规划是机器人学中一个长期存在的悬而未决的问题。一类传统的运动规划算法对应于基于电位的运动规划。基于电势的运动规划的一个优点是可组合性 -- 通过添加相应的电势，可以很容易地组合不同的运动约束。然而，从势能构造运动路径需要解决跨配置空间势能景观的全局优化，这通常容易出现局部最小值。我们提出了一种学习基于潜力的运动规划的新方法，其中我们训练神经网络来捕获和学习运动规划轨迹上易于优化的潜力。我们说明了这种方法的有效性，其性能明显优于经典和最近学习的运动规划方法，并避免了局部最小值的问题。我们进一步说明了它固有的可组合性，使我们能够推广到多种不同的运动约束。
