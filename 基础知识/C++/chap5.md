# 表达式基础
- 表达式由1到多个操作数组成，可以求值并（通常）返回求值结果
	- 最基本的表达式：变量、常量
	- 通常来说，表达式会包含操作符（运算符）
	- 操作符的特性
		- 接收几个操作数：一元、二元、三元
		- 操作数的类型——类型转换
		- 操作数是左值还是右值
		- 结果的类型
		- 结果是左值还是右值
		- 优先级和结合性（cpp-reference），可以通过小括号来改变运算顺序、
		- 操作符的重载——不改变操作数的个数、优先级与结合性
	- 操作数求值顺序的不确定性

## 左值右值：
- 重点记住这张图
```mermaid
flowchart TD
表达式 --> 泛左值
表达式 --> 右值
泛左值 --> 左值
泛左值 --> 亡值
右值 --> 亡值
右值 --> 纯右值
```
- 传统的划分：
	- 来源于C语言：左值可能被放在等号左边；右值只能放在右边
	- 在C++中，左值不一定能放在等号左边（imutable value）；右值也可能放在等号左边
```cpp
const int x = 3;
x;//x是左值
x = 4;//但是不能放在左边
```
- 左右值转换
	- 左值转换为右值
	- 临时具体化=>转换为了将亡值（左值）
- 再论decltype
	- 纯右值：
```cpp
struct Str{
	int x;
};  
int main()
{ 
	// Str()是纯右值，作为初始化的接收者
    Str() = Str(); // 是的，可以编译通过·_·||
    Str().x;//临时具体化，将亡值
}
``` 
- 所有的划分都是针对**表达式**的，不是针对对象或函数
	- glvalue：泛左值。标识一个对象、**位域**（指向一块内存）或函数。
	- prvalue：纯右值。用于初始化对象或作为操作数。
	- xvalue：（将）亡值。标识其资源可以被重新使用。
```c++
void fun(std::vector<int> &&par){  }  
int main(){  
    std::vector<int> x;  
    fun(std::move(x));//可以将x转换为一个将亡值
    //...
    //后续不会再对x进行处理
}
```
## 类型转换
- 一些操作符要求其操作数具有特定的类型，或者具有相同的类型，此时可能产生类型转换
- 隐式类型转换
	- 自动发生
	- 实际上是一个（优先长度的）转型序列
- 显式类型转换：**少用**
	- 显式引入的转换
	- static_cast
		- 将基类转换为派生类，快但不安全
	- const_cast
	- dynamic_cast：在运行期执行
		- 将基类转换为派生类，慢但安全
	- reinterpret_cast：重新解释
	- C形式的类型转换
		- 不建议在C++中使用
```cpp
//转换
void fun(void* par, int t){  
    if(1==t)  
    {  
        int* ptr = static_cast<int*>(par);  
    }else if(2==t)  
    {  
        double* ptr = static_cast<double*>(par);  
    }  
}
//const_cast
const int* ptr;  
static_cast<int*>(ptr);//错误X
const_cast<int*>(ptr);//正确√
//const_cast的作用
int x=3;
const int& ref = x;
int& ref2 = const_cast<int&>(ref);
ref2=4;
```
# 表达式详述
## 算术操作符
- 三个优先级
	- +，-（一元）
	- \*, /, %
	- +, -（二元）
- 均为左结合
- 通常来说，操作数与结果均为算数类型的的右值；但加减法与一元+ 可接收指针
- 一元+操作符会产生integral promotion
- 整数相除会产生整数，向0取整
- 求余只能接收整数类型操作数，结果符号与第一个操作数相同
- 满足(m / n) * n + m % n == m
```cpp
//一元+ 操作符会产生integral promotion
short x = 3;
auto y = +x;//=>int y = +static_cast<int>(x);
```
# C++17对表达式的求值顺序限定
