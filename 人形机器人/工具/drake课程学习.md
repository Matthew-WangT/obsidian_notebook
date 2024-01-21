准备记录一些零碎的笔记。
# Lec2 非线性动力学
通过拉格朗日动力学公式，可以得到🎊单摆的动力学为
$$
ml^2\ddot{\theta}+b\dot{\theta}+mgl\sin(\theta)=u
$$
当$b\sqrt{ \frac{g}{l} }\gg ml^2$时（加上），系统为重阻尼（heavily damped regine），此时忽略掉加速度项，有：
$$
b\dot{\theta}=u-mgl\sin(\theta)
$$
通过这个公式，可以很容易画出系统的相图。
- 单摆的自然（固有）频率？
	- 自然频率（natural frequency）是指一个物体在没有外力作用时自由振动的频率
	- 单摆的自然频率是指一个物体在没有外力作用时自由振动的频率，它只取决于单摆的长度和重力加速度：$\sqrt{ \frac{g}{l} }$，单位是$\frac{1}{s}$
类似地，我们也能画出完整的系统相图：
![|500](单摆系统相图.png)
> 在圈内部分属于李雅普诺夫稳定
# Lec3 
## 反馈取消（feedback cancellation）
对于单摆系统
$$
ml^2\ddot{\theta}+b\dot{\theta}+mgl\sin(\theta)=u
$$
如果令$u=2mgl\sin(\theta)$，那么就相当于将重力“反向”了，最终单摆将稳定到上方
但是一般执行器存在扭矩限制，因此上述控制器如果用于实际控制中，会卡在某个位置
## Intro to optimal control

# Lec5
> LQR的局限是只能用线性化模型
> DP有维度诅咒

