# 语句基础
## 语句的常见类别
- 表达式语句：表达式后加分号，对表达式求值后丢弃，可能产生副作用
- 空语句：仅仅包含一个分号的语句，可能与循环一起工作
- 复合语句（语句体）：由大括号组成，无需在结尾加分号，形成独立的域（语句域）
## 顺序语句与非顺序语句
### 顺序语句
- 从语义上按照先后顺序执行
- 实际的执行顺序可能产生变化（编译器优化、硬件乱序执行）
- 与硬件流水线紧密结合，执行效率较高
### 非顺序语句
- 在执行过程中引入跳转，从而产生复杂的变化
- 分支预测错误可能导致执行性能降低
### 最基本的顺序语句：GOTO
- 通过标签指定跳转到的位置
```cpp
int main(){
int x1=0;  
    if(x1) goto label;  
    x = x+1;  
    label:  
    return 0;  
}
```
- 具有若干限制
	- 不能跨函数跳转
	- 向前跳转时不能越过对象初始化语句
- 向后跳转可能导致对象销毁与重新初始化
### GOTO本质上对盈利汇编语言中的跳转指令
- 缺乏结构性的含义
- 容易造成逻辑混乱
- 除特殊情况外，应避免使用
## 分支语句
### if语句
if ... else ...:->作为一个语句
```cpp
int x = 3;
if(int y=3*x;y>4)//合法
{
...
}
```
### switch语句
在case里新建变量需要加大括号
```cpp
switch(std::cin>>x;x){
default:
	...
	break;
case 3:
case 4:
	...;//case 3和4都会执行这块代码
	break;
}
```
- \[\[fallthrough\]\]属性
- 与if的优劣
	- 分支描述能力较弱
	- 在一些情况下引入更好的优化
## 循环语句


# lxshw
T01:

$$
T_{0}^1=
\begin{bmatrix} \cos(\theta_0)& (-\sin(\theta_0))& 0& 0\\ 0& 0& 1& 340\\ (-\sin(\theta_0))& (-\cos(\theta_0))& 0& 0\\ 0& 0& 0& 1\\\end{bmatrix}

$$

T12:

$$
T_{1}^2=
 \begin{bmatrix} \cos(\theta_1)& (-\sin(\theta_1))& 0& 0\\ 0& 0& -1& 0\\ \sin(\theta_1)& \cos(\theta_1)& 0& 0\\ 0& 0& 0& 1\\\end{bmatrix}

$$

T23:

$$
T_{2}^3=
 \begin{bmatrix} \cos(\theta_2)& (-\sin(\theta_2))& 0& 0\\ 0& 0& -1& -400\\ \sin(\theta_2)& \cos(\theta_2)& 0& 0\\ 0& 0& 0& 1\\\end{bmatrix}

$$

T34:

$$
T_{3}^4=
 \begin{bmatrix} \cos(\theta_3)& (-\sin(\theta_3))& 0& 0\\ 0& 0& 1& 0\\ (-\sin(\theta_3))& (-\cos(\theta_3))& 0& 0\\ 0& 0& 0& 1\\\end{bmatrix}

$$

T45:

$$
T_{4}^5=
 \begin{bmatrix} \cos(\theta_4)& (-\sin(\theta_4))& 0& 0\\ 0& 0& 1& 400\\ (-\sin(\theta_4))& (-\cos(\theta_4))& 0& 0\\ 0& 0& 0& 1\\\end{bmatrix}

$$

T56:

$$
T_{5}^6=
 \begin{bmatrix} \cos(\theta_5)& (-\sin(\theta_5))& 0& 0\\ 0& 0& -1& 0\\ \sin(\theta_5)& \cos(\theta_5)& 0& 0\\ 0& 0& 0& 1\\\end{bmatrix}

$$

T67:

$$
T_{6}^7=
 \begin{bmatrix} \cos(\theta_6)& (-\sin(\theta_6))& 0& 0\\ \sin(\theta_6)& \cos(\theta_6)& 0& 0\\ 0& 0& 1& 126\\ 0& 0& 0& 1\\\end{bmatrix}

$$
