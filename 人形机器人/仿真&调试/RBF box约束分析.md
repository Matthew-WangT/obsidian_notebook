## 背景
### 1. 问题现象描述

dev分支的basePitchLimits这一mpc约束项限制了躯干与目标值

### 2. 复现步骤
1. 发送弯腰命令，机器人摔倒

```
rostopic pub /cmd_pose geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: -0.0
angular:
  x: 0.0
  y: 0.5
  z: 0.0"
```

2. basePitchLimits项的enable改为false,机器人能正常弯腰
3. basePitchLimits的enable保持不变，upperBound和lowerBound改为0.02后，机器人能正常弯腰，但实物上搬箱子会导致抓取时摔倒

### 3. 问题环境信息

- 分支：dev
- Commit：76f9ba2e88b1528cd6f7fbedb87334c57b653afb
- 机器人型号-编号：仿真-42

### [](#4-%E7%9B%B8%E5%85%B3%E6%97%A5%E5%BF%97%E8%AE%B0%E5%BD%95)4. 相关日志记录

无需

### [](#5-%E5%8F%AF%E8%83%BD%E7%9A%84%E5%8E%9F%E5%9B%A0%E5%88%86%E6%9E%90)5. 可能的原因分析

basePitchLimits项用了RBF惩罚项，一旦误差超过一定范围，会导致mpc的数值问题
## 分析
### 分析结论：
4. 位置项和速度项box误差的数值范围并不一致，导致二者不在一个量级
5. 位置项box数值范围很小，其数值比速度项大3个量级
6. box误差范围拓宽，会导致数值减小，因此能避免pitch位置过大导致
7. 由于速度项目标速度恒定为0，因此缩小box数值范围的效果是更倾向于避免pitch速度过大，这与位置项的box误差范围相反，后续调试需要留意这一点

### 解决手段
8. 躯干pitch角度位置项box误差范围拓宽
9. 躯干pitch角度速度项box误差范围缩窄
10. 减小mu值
11. 限制StateInputSoftBoxConstraint函数的输入范围或者输出范围，或者对输入进行归一化操作，否则不同上下限范围的约束项数值差异会较大

### 分析过程
- 根据下述代码，可以绘制出StateInputSoftBoxConstraint项的输入输出情况，以分析其数值特性
```cpp
scalar_t StateInputSoftBoxConstraint::getValue(scalar_t t, const vector_t& h, const std::vector<BoxConstraint>& boxConstraints) const {
  scalar_t f = scalar_t(0.0);
  for (const auto& boxConstraint : boxConstraints) {
    const auto i = boxConstraint.index;
    const auto& p = *boxConstraint.penaltyPtr;
    const scalar_t upperBoundDistance = boxConstraint.upperBound - h(i);
    const scalar_t lowerBoundDistance = h(i) - boxConstraint.lowerBound;

    f += p.getValue(t, lowerBoundDistance) + p.getValue(t, upperBoundDistance);
  }
  return f;
}
```
- 位置项参数：
```
  pos
  {
    mu      0.1       ; relaxed log barrier mu
    delta   1e-3      ; relaxed log barrier delta
    lowerBound      -0.01
    upperBound      0.01
  }
```
- 对应的曲线：
![[rbf_box1.png]]
- 速度项参数：
```bash
vel
  {
    mu      0.1       ; relaxed log barrier mu
    delta   1e-3      ; relaxed log barrier delta
    lowerBound      -0.2
    upperBound      0.2
  }
```
- 对应的曲线：
![[rbf_box2.png]]

其中位置项的输入为$p_{real}-p_{target}$,速度项的输入为$v_{real}-0$，因此拓宽位置项误差范围会减弱位置追踪效果，缩窄速度项误差范围会避免pitch速度过大，pitch速度过大会导致位置项输入$p_{real}-p_{target}$较大,可能引发位置项数值异常

> 附python源码：
```python
import numpy as np
import matplotlib.pyplot as plt

# 设置参数值
mu = 0.1  # 可调整的参数
delta = 1e-3  # 可调整的参数

box_min = -0.2
box_max = +0.2

# 定义分段函数 rbf(h)
def rbf(h, mu, delta):
    if h > delta:
        return -mu * np.log(h)
    else:
        return -mu * np.log(delta) + mu * 0.5 * (( (h - 2 * delta) / delta )**2 - 1)

def box_rbf(x, mu, delta):
    global box_min, box_max
    x_min = x - box_min
    x_max = box_max - x
    return rbf(x_min, mu, delta) + rbf(x_max, mu, delta)

# 生成 h 的值范围，h 的值从 0.1 到 2，避免 ln(0) 的问题
h_values = np.linspace(-0.2, 0.2, 400)

# 计算对应的 p(h) 值
p_values = np.array([box_rbf(h, mu, delta) for h in h_values])

# 绘制函数图像
plt.figure(figsize=(8, 6))
plt.plot(h_values, p_values, label=r'$p(h)$', color='b')
plt.axvline(x=delta, color='r', linestyle='--', label=r'$\delta$')
plt.title(r"Plot of rbf_box(h)", fontsize=16)
plt.xlabel(r"$h$", fontsize=14)
plt.ylabel(r"$p(h)$", fontsize=14)
plt.legend()
plt.grid(True)
plt.show()

```