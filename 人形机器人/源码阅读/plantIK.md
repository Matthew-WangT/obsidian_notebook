# CMIK
# CoMVIK（优化解）
在joint的`q`固定的情况下，添加质心空间动量决策变量

# AnalyticalIK（迭代解）
## AnalyticalFK：
FK的结果直接通过plant获取
## solve
流程：
- 设置qv初值
- 使用[[some API in drake#CalcCenterOfMassTranslationalVelocityInWorld]]方法计算质心偏置项
- 
- 换用更好的求解方法：[[矩阵分解#对比]]
- 基于 #QP 方法求解，证明见