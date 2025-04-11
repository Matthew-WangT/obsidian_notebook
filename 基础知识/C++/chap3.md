 # 类型
- 类型是一个编译期概念，可执行文件不存在此概念
- C++是强类型语言
- 引入类型防止误用
- 类型描述为了：
	- 存储所需的尺寸
	- 存储空间
	- 对其信息（alignof）
	- 可以执行的操作

```c++
#include <iostream>
int operator "" _dd(long double x){
	return (int)x*2;
}
int main(){
	float x = 3.3_dd;
}
```
## 复合类型
### 指针
- 指针：一种间接类型
	-  指针的问题：
		- 可以为空
		- 地址信息可能非法
		- 解决方案：引用
### 引用
- int& ref = val;
- 是对象的别名，不能绑定字面值
- 构造时绑定对象，在其生命周期内不能绑定其他对象，赋值操作会改变对象内容
- 不存在空引用，但可能存在非法引用——总的来说比指针安全
- 属于编译期间概念，在底层还是通过指针实现
### 指针的引用
- 指针是对象，因此可以定义引用
- int* p=&val;int* & ref=p;
- 类型信息从右向左解析
```c++    
const int* ptr3 = &x;  //指针指向的值只读
int* const ptr3 = &x;  //指针只读
```
- tips:
	- int&&->右值引用
### 常量引用
- 主要用于函数形参
- 可以绑定字面值
常量表达式（c++11）
	- constexpr
## 类型别名
为类型引入别名
使用using引入类型别名更好
- using MyCharArr = char[4];
类型别名与指针、引用的关系
## 类型自动推导
- auto：最常见的形式
- const auto：
- auto&: 推导出引用类型，避免类型退化
- decltype(exp)：返回exp的类型（对左值加引用）
- decltype(val) ：返回val的类型
- decltype(auto)：从C++14开始支持，简化decltype使用
- concept auto：从c++20开始支持，表示一系列类型
```c++
auto x = 6.5;//会导致类型退化
//类型退化例子
int x1 = 3;
int& ref = x1;
auto ref2 = ref;
cout<<std::is_same_v<ref, ref2><<endl;
//auto&: 推导出引用类型，避免类型退化（左值加引用）

```
# 域与对象的生命周期
- 全局域
- 块域
- 类域、名字空间域

# 