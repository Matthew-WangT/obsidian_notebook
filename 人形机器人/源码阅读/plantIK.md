# CMIK
# CoMVIK（优化解）
在joint的`q`固定的情况下，添加质心空间动量决策变量

# AnalyticalIK（迭代解）
## AnalyticalFK：
FK的结果直接通过plant获取
## solve
本质上是对求解下面这个优化问题：
> 成本函数=质心pos误差+左脚pose误差+左脚pose误差
现在希望加入手臂对质心位置的影响，在不调整手臂关节空间的情况下，调整躯干、左右脚pose，因此左右手末端点pose其实没有必要传入，。
流程：
- 设置qv初值
- 使用[[some API in drake#CalcCenterOfMassTranslationalVelocityInWorld]]方法计算质心偏置项
- 换用更好的求解方法：[[矩阵分解#对比]]
- 【事实上，这样做是没有必要的】基于 #QP 方法求解，证明见[[定理、算法推导与证明#QP+拉格朗日乘子法]]
- 