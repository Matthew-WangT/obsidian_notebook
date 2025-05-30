# 动机
Proximal Policy Optimization （PPO） 的理念是，我们希望通过限制在每个训练 epoch 对策略所做的更改来提高策略的训练稳定性： **我们希望避免策略更新过大。**
原因有二：
- 我们凭经验知道，训练期间较小的政策更新**更有可能收敛到最佳解决方案。**
- 策略更新中太大的一步可能会导致 “悬崖” （获得错误的策略） **并需要很长时间，甚至无法恢复。**
**因此，对于 PPO，我们会保守地更新策略** 。为此，我们需要使用当前和前任保单之间的比率计算来衡量当前保单与前一个保单相比发生了多少变化。我们将这个比率剪辑在一个范围内$[1−ϵ,1+ϵ]$，这意味着我们**消除了当前政策与旧政策相去太远的动机（因此是 proximal policy term）。**

# Clipped Surrogate 目标函数简介
Reinforce中优化目标是：
![[attachments/policyObjectFunction.png]]
这个想法是，通过在这个函数上采取梯度上升步骤（相当于对这个函数的负数进行梯度下降），我们将**推动我们的代理采取导致更高奖励的行动，并避免有害的行动。**

## Clipped Surrogate
使用Clipped Surrogate函数将策略更新限制在一个小范围内：
$$
L^{CLIP}(\theta)=\hat{\mathbb{E}}_{t}[min(r_{t}(\theta)\hat{A}_{t}, clip(r_{t}(\theta),1-\epsilon,1+\epsilon))\hat{A}_t]
$$
其中：
$$
r_{t}(\theta)=\frac{\pi_{\theta}(a_{t}|s_{t})}{\pi_{\theta_{old}}(a_t|s_{t})}
$$

改动：
- 红旗搬箱子分支合入3处修改
- 学习RL
- 