# 前言
## 背景
Fastplanner是一套非常优秀的无人机实时运动规划控制功能包，论文和代码实现都相当优雅。高飞老师也对这一代码做过讲解，不过在核心代码实现层面，我认为新人看的话还是存在少许疑惑的，我希望这一篇博客对有需要的朋友有所帮助。
## FastPlanner代码框架
代码框架如下：
[[FastPlanner⭐⭐#FastPlanner规划框架]]
本质上是前端+后端的组合，属于论文核心的代码是Bspline轨迹优化与生成部分，其实就是non_uniform_bspline.cpp和bspline_opt.cpp两个文件，下面将详细推导上述两个文件（类）。
# 核心代码解析
## non_uniform_bspline

## bspline_opt
该类中最核心的部分就是求解下述问题，分为可行性项、安全项以及平滑项：
$$
f_{total}=\lambda_{1}f_{s}+\lambda_{2}f_{c}+\lambda_{3}(f_{v}+f_{a})
$$
### 可行性（Feasibility）项的成本和梯度
#### 速度可行性
论文中速度可行性的成本函数如下：
$$
f_{v}=\sum_{\mu\in\{x,y,z\}}\sum_{i=p_{b}}^{N-p_{b}}F_{v}(V_{i\mu})
$$
$$
F_{v}(v_{\mu})=\begin{cases}
(v_{\mu}^2-v_{max}^2)^2,\ v_{\mu}^2>v_{max}^2 && \\
0,\ v_{\mu}^2 \le v_{max}^2
\end{cases}
$$
其中，$v_{\mu}$的计算方式如下：
$$
v_{\mu}=\frac{Q_{i+1}-Q_{i}}{\Delta t}
$$
其中$Q_{i}$是B样条上第$i$个控制点。因此当$v_{\mu}^2>v_{max}^2$时，$f_{v}$关于$Q$的梯度为:
$$
\frac{\partial F_{v}}{\partial Q_{i+1}}=\frac{4}{\Delta t^2}\left[ (\frac{Q_{i+1}-Q_{i}}{\Delta t})^2-v_{max}^2\right](Q_{i+1}-Q_{i})
$$
同理，有
$$
\frac{\partial F_{v}}{\partial Q_{i}}=\frac{4}{\Delta t^2}\left[ (\frac{Q_{i+1}-Q_{i}}{\Delta t})^2-v_{max}^2\right](Q_{i}-Q_{i+1})=-\frac{\partial F_{v}}{\partial Q_{i}}
$$
因此：
$$
\frac{\partial F_{v}}{\partial Q}=\left[\frac{\partial F_{v}}{\partial Q_{i}}, \frac{\partial 
F_{v}}{\partial Q_{i+1}}\right]^T=\left[-\frac{\partial F_{v}}{\partial Q_{i+1}}, \frac{\partial F_{v}}{\partial Q_{i+1}}\right]^T
$$
#### 加速度可行性
论文中加速度可行性的成本函数如下：
$$
f_{a}=\sum_{\mu\in\{x,y,z\}}\sum_{i=p_{b}-2}^{N-p_{b}}F_{a}(A_{i\mu})
$$
$$
F_{a}(v_{\mu})=\begin{cases}
(a_{\mu}^2-a_{max}^2)^2,\ a_{\mu}^2>a_{max}^2 && \\
0,\ a_{\mu}^2 \le a_{max}^2
\end{cases}
$$
其中，$a_{\mu}$的计算方式如下：
$$
a_{\mu}=v_{(i+1)\mu}-v_{i\mu}=\frac{Q_{i+2}-Q_{i+1}}{\Delta t}-\frac{Q_{i+1}-Q_{i}}{\Delta t}
$$
跟速度可行性的梯度计算方式类似：
$$
\frac{\partial F_{a}}{\partial Q_{i+2}}=\frac{4}{\Delta t^4}\left[ (\frac{Q_{i+2}-2Q_{i+1}+Q_{i}}{\Delta t^2})^2-a_{max}^2\right](Q_{i+2}-2Q_{i+1}+Q_{i})
$$
同理，可以计算求得：
$$
\frac{\partial F_{a}}{\partial Q_{i+1}}=-2\frac{\partial F_{a}}{\partial Q_{i+2}}
$$
$$
\frac{\partial F_{a}}{\partial Q_{i}}=\frac{\partial F_{a}}{\partial Q_{i+2}}
$$
因此：
$$
\frac{\partial F_{a}}{\partial Q}=\left[\frac{\partial F_{a}}{\partial Q_{i}}, \frac{\partial 
F_{a}}{\partial Q_{i+1}}, \frac{\partial 
F_{a}}{\partial Q_{i+2}}\right]^T=\left[\frac{\partial F_{a}}{\partial Q_{i+2}}, -2\frac{\partial 
F_{a}}{\partial Q_{i+2}}, \frac{\partial 
F_{a}}{\partial Q_{i+2}}\right]^T
$$
### 计算安全项的成本和梯度
论文中给出的安全项成本函数如下：
$$
f_{c}=\sum_{i=p_{b}}^{N-p_{b}}F_{c}\left( d(Q_{i}) \right)
$$
$$
F_{c}\left( d(Q_{i}) \right)=\begin{cases} (d(Q_{i})-d_{thr})^2&& ,\ d(Q_{i})\le d_{thr}\\
0,\ d(Q_{i})>d_{thr}
\end{cases}
$$
其中，$d(Q_{i})$为$Q_{i}$控制点在欧式符号距离场中的值，因此，当$d(Q_{i})\le d_{thr}$时，有：
$$
\frac{\partial F_{c}}{\partial Q_{i}}=2(d(Q_{i})-d_{thr})\nabla d(Q_{i})
$$
其中，$\nabla d(Q_{i})$为$Q_{i}$控制点在欧式符号距离场中的梯度，通过外部包计算求解得到。
### 计算平滑项的成本和梯度
平滑项借鉴了TEB的弹性带成本函数，论文中给出的平滑项成本函数如下：
$$
f_{s}=\sum_{i=p_{b}-1}^{N-p_{b}+1}\left\| \underbrace{\left(\bf Q_{i+1}-\bf Q_{i}\right)}_{F_{i+1,i}}+ \underbrace{\left(\bf Q_{i-1}-\bf Q_{i}\right)}_{F_{i-1,i}} \right\|^{2}
$$
不难看出，该公式本质上是计算两根“弹簧”的合力，但是令人困惑的是在代码中$f_{s}$的实现是这样的：
$$
f_{s}=(Q_{i+3}-3Q_{i+2}+3Q_{i+1}-Q_{i})^2
$$
推导如下：
当B样条相邻控制点的“合力”差值较小时，则样条曲线较为平滑，因此代码里实际上的$f_{s}$为：
$$
f_{s}=\sum_{i=p_{b}-1}^{N-p_{b}+1}\left\| F_{i+2}-F_{i+1} \right\|^{2}
$$
其中，$F_{i}=F_{{i+1},i}+F_{{i-1},i}$为$Q_{i}$点的“合力”。
![[pic/平滑项成本推导.jpg]]
$$
\begin{array}{rl}
(F_{i+2}-F_{i+1})^2=&\left[(F_{{i+3},{i+2}}+F_{{i+1},{i+2}})-(F_{{i+2},{i+1}}+F_{{i},{i+1}})\right]^2  \\
=& \left[(Q_{i+3}-Q_{i+2})+(Q_{i+1}-Q_{i+2})-(Q_{i+2}-Q_{i+1})-(Q_{i}-Q_{i+1})\right]^2\\
=&(Q_{i+3}-3Q_{i+2}+3Q_{i+1}-Q_{i})^2
\end{array}
$$

