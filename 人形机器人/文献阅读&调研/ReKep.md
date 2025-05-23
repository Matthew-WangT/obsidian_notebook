---
tags:
  - "#manipulate"
doc_type: 
aliases: 
finished: false
creation: 2025-02-12 17:11
---
# Paper
基本信息：
- 基本思路：具有关系关键点约束的分层优化问题；使用大型视觉模型和视觉语言模型自动指定关键点和约束；
- 频率：10Hz
- DINOv2进行关节点提取（必须结合SAM），利用GPT-4o进行视觉推理
- Dinov2的使用参考了这个[实现](https://arxiv.org/html/2402.13181?_immersive_translate_auto_translate=1),带有寄存器机制.
- 实现的点跟踪器是中的简化版本，用于实时跟踪.
- 初始化时记录每个关键点的参考特征，在整个任务中保持固定.
- 初始化后，DINOv2可以以实时频率运行（20Hz）
- Nvblox：20Hz
- 将操作任务作为带约束的优化问题，参考了这篇工作：[[Sequence-of-Constraints MPC：Reactive Timing-Optimal Control of Sequential Manipulation]]

存在的问题：
- 复杂场景：点追踪器无法持续、稳定地追踪所有所需关键点
- 复杂场景：无法生成完整的正确 ReKep 约束序列

疑问：
- DINOv2如何实现关键点生成

# Code
path_solver: 
- ik迭代次数作为成本
- 鼓励ik结果接近参考关节位置
- 评价：不太合理，过于trick


# 论文分享
> 最佳论文奖
## 目标
将机器人操作任务表示为关联机器人和环境的约束，进而来编码期望的机器人行为，并且满足以下要求：
1. 适应不同的任务
2. 无需人工标记
3. 可通过现成的求解器进行优化，以实时生成机器人动作
## 架构
![[attachments/ReKep_pipline.png]]

DINOv2首先在场景中提出关键点，这些关键点（带有数字标签）被叠加在原始 RGB 图像上。图像和指令（以及Prompt）被输入到 GPT-4o中以生成一系列 ReKep约束，这些约束以Python函数的形式指定了不同任务阶段（SubGoal）中关键点之间所需的关联。最后，通过求解优化问题，获得末端执行器的动作序列。

## 效果
能完成较为复杂的操作任务。
- bilibili:
<iframe src="https://player.bilibili.com/player.html?isOutside=true&aid=113083989166710&bvid=BV1UmpMepETy&cid=25620978670&p=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true" width="80%" height="300"></iframe>
- youtube：
![](https://www.youtube.com/watch?v=2S8YhBdLdww)
## 细节实现
### 关键点生成
- 流程：
RGB图像->DINOv2生成特征->对特征进行双线性插值以将其上采样到原始图像大小->使用SAM提取图像中的掩码->PCA将特征投影到三维空间（提高聚类效果，因为能去除与纹理相关的细节和伪影）->对每个掩码中的特征进行聚类（k-means均值聚类+余弦相似度），聚类的中心作为关键点候选点->候选点投影到世界坐标系中，过滤掉8cm内的候选点。
- 关键点叠加原始RGB图像附带数字标记->GPT-4o生成约束。
- 耗时分析：
```bash
===== 关键点提取时间统计 =====
预处理时间: 3.95 ms (0.2%)
DINOv2特征提取时间: 165.70 ms (8.6%)
特征聚类时间: 381.80 ms (19.7%)
空间过滤时间: 0.05 ms (0.0%)
点合并时间: 1377.44 ms (71.2%)
排序时间: 0.05 ms (0.0%)
投影可视化时间: 5.02 ms (0.3%)
总耗时: 1934.02 ms
==============================
```
- 关键点生成方法比较：![[attachments/keypoint_generate.png]]
- 结论：
	- SAM非常关键，其提供的物体性先验能保证生成的关键点在物体上而不是背景上.
	- DINOv2产生的特征更清晰，可以更好地区分物体的关键区域.
	- (事实上，无法保证关键点是可操作的)
#### 测试关键点生成pipeline
- RGBD相机获取图像与三维点云映射
![[attachments/rgbd_3d.png]]
- 使用SAM对RGB分割，但SAM的原始结果无法直接使用，因为不是实例分割
- 一个可行的方案是使用openCV对SAM结果进行连通性分析
![[attachments/sam+connect.png]]
- DINOv2生成特征->对特征进行双线性插值以将其上采样到原始图像大小
![[attachments/DINOv2_feature.png]]
- PCA将特征投影到三维空间，对每个掩码中的特征进行聚类（k-means均值聚类+余弦相似度），聚类的中心作为关键点候选点->候选点投影到世界坐标系中，过滤掉8cm内的候选点->关键点叠加原始RGB图像附带数字标记
![[attachments/keypoint_extract_result.png]]

### 点追踪器
初始化阶段：在所有相机中，聚合投影到三维空间的关键点附近2cm以内的所有特征，聚合特征的均值作为每个关键点的参考特征，在整个任务中都不变。
追踪阶段（20Hz）：在全部相机中获取像素级特征（及其三维世界坐标），计算所有像素特征与参考特征之间的余弦相似度。每个关键点根据相似度排序，取前100个最佳匹配，然后通过统计学方法（中位数偏差）来提出异常值，最后使用一个窗口大小为10的均值滤波器。

### 子目标优化
参考：[[Sequence-of-Constraints MPC：Reactive Timing-Optimal Control of Sequential Manipulation]]
#### 决策变量
单臂机器人的单个末端执行器姿态（位置和欧拉角）.
#### 求解算法
第一次求解使用双重退火法，之后使用基于梯度的局部优化器SLSQP.
#### 成本项
- 场景碰撞避免：使用 nvblox结合 PyTorch 封装器在一个以 20 Hz 运行的独立节点中计算场景的 ESDF。ESDF 计算聚合了所有可用相机的深度图，并排除了使用 cuRobo 的机械臂和任何被抓住的刚性物体（通过掩码跟踪器模型 Cutie进行跟踪）。然后使用 ESDF 计算碰撞体素网格，该网格被系统中的其他模块使用。在子目标求解器模块中，我们首先使用最远点采样将抓取点和抓取物体点下采样到最多 30 个点。然后我们使用 ESDF 体素网格计算碰撞成本，使用线性插值，阈值为 15 厘米。
- 可达性：IK，残差作为cost.*耗时占比40%*.
- 位姿正则化：一个小的成本项，鼓励子目标接近当前末端执行器的位姿。
- 一致性：由于求解器以高频率迭代求解问题，并且感知管道的噪声可能会传播到求解器，我们发现加入一致性成本是有用的，该成本鼓励解接近于之前的解。
## 局限
- 提示词和鲁棒性：处理跨越多个阶段且具有多个时间依赖约束的任务时，VLMs 缺乏足够的鲁棒性以获得持续的成功。
- 任务空间规划：使用任务空间规划没有考虑机器人运动学.
- 铰接物体操作：铰接物体的操作需要高级的空间推理能力，而现有视觉语言模型的能力无法满足这一需求.
- 要求任务框架不变.
- 长期任务（制作早餐）缺陷：
	- 1.现有的关键点生成和约束规范流程无法生成完整的关键点集和正确的 ReKep 约束序列.
	- 2.由于存在多个物体，我们的点追踪器无法始终追踪场景中所有所需的关键点。
	- 应对手段：转而采用*手动标注*的关键点和约束，以及在*每个阶段开始时进行关键点检测*，而不是持续追踪关键点.
## 后续相关工作
###  A Real-to-Sim-to-Real Approach to Robotic Manipulation with VLM-Generated Iterative Keypoint Rewards
![[attachments/IKER_PIPELINE.png]]
- 把规划部分换成了RL训练，但action是任务空间，最后套ik
- 每个任务训练5min
### UAD: Unsupervised Affordance Distillation for Generalization in Robotic Manipulation
> 最佳论文奖入围

![[attachments/teaser_placeholder.mp4]]

![[attachments/UAD.png]]

使用3D物体的渲染图，对DINOv2提取的特征进行多视图融合和聚类，以获得物体的细粒度语义区域，然后将其输入VLM以提出相关任务和相应区域。然后，通过在冻结的DINOv2特征上训练语言条件 #FiLM 来提炼提取出的可供性。学习到的任务条件affordance模型为各种细粒度区域提供实际场景预测，这些区域可用作操作策略的观测空间.
- 视频：https://unsup-affordance.github.io/

>关于 #FiLM ：FiLM（Feature-wise Linear Modulation）是一种用于神经网络的技术，通常用于结合视觉和语言信息。它通过在特征层面上对神经网络的激活进行线性调制，来实现条件化的特征表示。在这里，FiLM 被用于在冻结的DINOv2特征之上进行语言条件化训练。这意味着，FiLM模块会根据语言输入（例如任务描述）来调整视觉特征的表示，从而使模型能够更好地理解和处理与特定任务相关的视觉信息。这种方法有助于在多模态任务中实现更好的性能，特别是在需要结合视觉和语言信息的场景中。
## 其他
### SAM v.s MobileSAM
![[attachments/MobileSam_compare.png]]
