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



我要从事机器人具身智能的研发工作，需要学习大语言模型用于机器人方向的知识，包括大语言模型，强化学习、机器人运动控制、机器人操作、机器人环境感知与理解方面。因此需要帮我设计一个详细的可以用于全身操作方向的具身智能的学习内容，要包括具身智能领域的各个方面，包括各种重要算法的介绍，具身智能的市场报告以及市场上目前的最新研究领域等。并且最好能加上内容来源，可以方便学习整理。


