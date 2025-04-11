# 1. 函数基础
## 栈帧结构
![[function栈.png]]

![[function帧.png]]
## 拷贝过程的省略
- 返回值优化

## 
# 2. 函数详解
## 参数
- 实参到形参的拷贝求值顺序不定，C++17强制省略复制临时对象
### 函数传值、传址、传引用
### 传参过程中的类型退化
### 变长参数
- #initializer_list ：一般只用传值，实际上是包含两个指针
### 可变长度模板参数
### 使用省略号表示形式参数
## 返回类型
### 几种书写方式
- 经典方法：位于函数头的前部
- C++11：位于函数头的后部
```cpp
auto fun(int a, int b) -> int
{
return a+b;
}
//why? 因为可以一定程度上简化函数声明
auto S::fun(int a, int b) -> MyInt
{
return xxx;
}
```
- C++14：函数类型自动推导
### 函数类型
```cpp
//函数类型
using K = int(int);
K fun;
```
### 函数指针
```cpp
//demo1
int inc(int x){return ++x;}  
int dec(int x){return --x;}  
using K = int(int);  
int Twice(K* fun, int x){return 2*(*fun)(x);}  
int main(){
    K* fun = &inc;  
    cout<<(*fun)(100)<<endl;  
    cout<<Twice(&inc, 100)<<endl;  
}
```
```cpp
//demo2
std::vector<int> a{1,2,3,4,5};
std::transform(a.begin(), a.end(), a.begin(), &dec);
for(int i=0;i<5;++i)
{
	cout<<a[i]<<endl
}
```
# 3. 函数重载和函数解析

# 4. 其他