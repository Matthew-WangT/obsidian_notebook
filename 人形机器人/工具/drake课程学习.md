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
- 单摆的自然频率？
	- 是$\sqrt{ \frac{g}{l} }$，单位是$\frac{1}{s}$
	- 