# 【Nvidia】机器人领域Sim2Real Gap 的研究以及IsaacSim-Lab 的性能的讨论
> ref: [bilibili](https://www.bilibili.com/video/BV1X5MwzFEVj/?buvid=Y749797AFE59ADC94AC9B71CD5947855A95E&from_spmid=tm.recommend.0.0&is_story_h5=false&mid=MXW8BMi%2BIDrEWizJVi%2Boag%3D%3D&plat_id=114&share_from=ugc&share_medium=iphone&share_plat=ios&share_session_id=E14E4784-54D6-478B-948A-1F8FC8E32A56&share_source=WEIXIN&share_tag=s_i&timestamp=1749889136&unique_k=07IxJ6p&up_id=1320140761&vd_source=55ed9b6e76751bb0c93d46da418ac6fa)

解决sim2real差异的方法：
1. 构建更好的物理引擎，比如newton
2. 训练delta量的策略
3. 训练一个neural actuator模型
在isaaclab中，采用第3种方法
- 基础的torque依然通过pd控制计算
- delta torque通过神经网络预测
- 输出的扭矩=基础torque+delta torque
但是他的结果并不讨喜，关节平均误差只提高了10%，收效甚微。
