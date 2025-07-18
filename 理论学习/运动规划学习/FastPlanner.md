# 安装
```zsh
apt install ros-melodic-cv-bridge
```
# 基本概念
## 贝塞尔曲线
### 一次贝塞尔曲线
定义：给2定点，线性贝塞尔曲线只是一条两点之间的直线。
### 二次贝塞尔曲线
假设$P_0{P_1}$上的点为A，${P_1}P_2$上的点为B，AB上的点为C（也即C为曲线上的点）。则根据一次贝塞尔曲线公式有：
$$
\begin{array}{l c r}{{A=(1-t)P_{0}+t P_{1}}}\\ {{B=(1-t)P_{1}+t P_{2}}}\\ {{C=(1-t)A+t B}}\end{array}
$$
将上式中的A、B带入C中，即可得到二次贝塞尔曲线的公式：
$$
B(t)=(1-t)^{2}P_{0}+2t(1-t)P_{1}+t^{2}P_{2},t\in[0,1]
$$
### 三次贝塞尔曲线公式
$$
B(t)=(1-t)^{3}P_{0}+3t(1-t)^{2}P_{1}+3t^{2}(1-t)P_{2}+t^{3}P_{3},t\in[0,1]
$$
###  n次贝塞尔曲线
$$
P_{0}^n=(1-t)P_{0}^{n-1}+tP_{1}^{n-1}
$$
### Python实现
```python
from matplotlib import pyplot
import numpy as np
points = [
    [0,0],
    [1,0],
    [1, 1],
    [2,1]
]
points = np.array(points)

# 通过递归构造贝塞尔曲线
def calNextPoints(points, rate): # 如果给定了具体的n， 那么可以直接得到计算方程
    if len(points) == 1:
        return points
    left = points[0]
    ans = []
    for i in range(1, len(points)): # 根据比例计算当前的点的坐标，一层层的推进
        right = points[i]
        disX = right[0] - left[0]
        disY = right[1] - left[1]

        nowX = left[0] + disX * rate
        nowY = left[1] + disY * rate
        ans.append([nowX, nowY])
        # 更新left
        left = right
    return calNextPoints(ans, rate)
X= []
Y = []
for r in range(1, 100):
    r = r / 100
    a = calNextPoints(points, rate=r)
    # print(a)
    x = a[0][0]
    y = a[0][1]
    X.append(x)
    Y.append(y)

print(points[:,1])
pyplot.scatter(points[:,0], points[:,1], c='blue')
pyplot.plot(X, Y)
pyplot.show()
```
## Ｂ-Spline
### 背景
> 样条（Spline）是早期的工人和技术员（特别是造船业），用来画光滑形状的工具，它是一根柔软但有弹性的长条物，有些像尺子。
> 样条在数学上的意义是**分段连续多项式**：整条曲线用一个完整的表达式，但内在量是一段一段的，比如一堆的3次曲线拼过去，两条之间满足2次连续。

Bezier曲线有以下几个不足点，所以导致出现了B-spline算法：
-   一旦确定特征多边形，就确定了曲线的阶次
-   Bezier曲线拼接复杂（需要满足几何连续性，参数连续性等）
-   Bezier曲线不能作局部修改（只能整体修改）
-   样条阶数和控制点个数成正比，随着控制点的增加，计算量会快速增加。所以随着Bezier曲线的阶数增加，对于**曲线形状的控制将变得困难**。
B-spline算法是整条曲线用一段一段的曲线连接而成，采用分段连续多段式生成。
### B样条相比贝塞尔曲线升级了什么？
B样条（B-Spline）是对贝塞尔曲线的一般化，它的诞生是为了解决Bezier在应用过程中暴露出的一系列缺陷。
为了实现对曲线更好的控制力，B-Spline对控制点和阶数做了解耦，两者再无直接关系，并且引入了[节点向量](https://link.zhihu.com/?target=https%3A//ever-xyz.feishu.cn/docs/doccnpFiGSw3QTXL6zsmxouES9e%23T7f5ye)（Knots）。相比于贝塞尔曲线只有控制点一个自由度，B-spline拥有的自由度多达三个。
### 节点向量
B-Spline需要定义曲线的节点向量U，它可以对应到Bezier曲线的参数u。
只是Bezier曲线的参数u是∈[0,1] 的实数。而B-Spline对它进行了扩展，把$[U_{min}, U_{max}]$区间划分成多个非减的实数段。
$$
U=\left\{u_{0},u_{1},\dots,u_{m} \right\}
$$
节点向量$U$的取值也要遵循基本法。
$$
m=n+p+1
$$
- 均匀性(uniformity)
如果U每段的距离（span）是相等，那么这个B-Spline就被称为均匀B样条 ：
$$
u_{1}-u_{0}=u_{2}-u_{1}=\dots=u_{n}-u_{n-1}
$$
### 定义
B-spline曲线定义为：
$$
P(u)=\sum_{i=0}^{n}B_{i,k}(u)P_{i}, u\in[u_{k-1},u_{n+1}]
$$
### De Boor-Cox递推公式 
$$
B_{i,1}(u)=\left\{\begin{array}{c l}{{1}}&{{u_{i}<u<u_{i+1}}}\\ {{0}}&{{O l h e r w i s e}}\end{array}\right.
$$
$$
B_{i,k}(u)\!=\!\frac{u-u_{i}}{u_{i+k-1}-u_{i}}B_{i,k-1}(u)\!+\!\frac{u_{i+k}-u}{u_{i+k}-u_{i+1}}B_{i+1,k-1}(u)
$$
该递推公式（ #DeBoor算法 ）表明：若确定第i个k阶B样条$B_{i,k}(u)$，需要用到$u_{i},u_{i+1},\dots,u_{i+k}$共k+1个节点，称区间$[u_{i},u_{i+k}]$为$B_{i,k}(u)$的支承区间。

### refers
[曲线杂谈（三）：青出于蓝的B-Spline和NURBS - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/500426271)
[8.5.2 B样条曲线定义（1）_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1Dt411f7Qj?p=22&spm_id_from=pageDriver&vd_source=55ed9b6e76751bb0c93d46da418ac6fa)

# FastPlanner规划框架
`FastPlanner`由三部分组成，分别包括混合A\*算法、Bspline轨迹生成和自动时间分配调整。规划流程的主要管理由plannning_fsm函数完成，负责调用规划算法，安全检查等。
## 混合A\*算法
混合A\*算法位于path\_searching文件夹，用于实现全局规划 ，主要调用函数为 "search()"，在已知地图的前提下，给定起点和终点状态(位置和速度)实现混合A\*搜索；如果搜索成功，返回一系列path_nodes\_节点。
## Bspline轨迹生成
### bspline_opt
Bspline轨迹位于bspline_opt文件夹，用于轨迹生成。将混合A\*的输出轨迹点转化为Bspline的控制点，再调用optimize函数完成优化。
- [[编程tricks#reserve和resize的区别？]]
- 分为两种优化方法：
	- 常规模式：参见[[L6-基于软约束和硬约束的轨迹优化#Case study -- Fast Planner#Problem formulation]]
	- 引导模式：
>其中，GUIDE_PHASE和`SMOOTYHNESS + WAYPOINTS`两种成本函数是二次的
### non_uniform_bspline
- 定义了非均匀B样条
- [[编程tricks#EIGEN_MAKE_ALIGNED_OPERATOR_NEW宏]]
- #DeBoor算法
	- 可用于生成B样条曲线
具体的推导可以参考[[FastPlanner代码核心公式推导]]
## 自动时间分配调整
自动时间分配位于位于bspline_opt文件夹，用于对样条轨迹进行时间分配优化（reallocateTime），保证整个轨迹的动力学安全。
## 其他
另外，系统中还包含一条安全检查线程（safetyCallback），按照固定频率对输入目标点、生成的轨迹进行安全性检查，保证系统随着地图更新也能一直安全。
- **Refer**：[使用FastPlanner进行轨迹优化 · amov-lab/Prometheus Wiki · GitHub](https://github.com/amov-lab/Prometheus/wiki/%E4%BD%BF%E7%94%A8FastPlanner%E8%BF%9B%E8%A1%8C%E8%BD%A8%E8%BF%B9%E4%BC%98%E5%8C%96)
## rqt_graph
![[pic/fastplanner_rqt_graph.png]]

