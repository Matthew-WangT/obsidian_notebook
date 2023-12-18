# 泛型算法：可以支持多种类型的算法
## 概述
- C++标准库
	- \<algorithm\>、\<numeric\>、\<ranges\>
	- 为什么要引入泛型算法而不采用方法的形式
		- 内建数据类型不支持方法
		- 计算逻辑存在相似性，避免重复定义
	- 如何实现支持多种类型：使用迭代器作为算法与数据的桥梁
- 泛型算法通常来说都不复杂，但是优化足够好
- 一些泛型算法与方法同名，实现功能类似，此时建议使用方法而非算法
	- std::find V.S. std::map::find
## 泛型算法的分类
- 读算法：给定区间内，读取其中的元素并进行计算
	- accumulate/find/count
- 写算法：向一个迭代区间中写入元素
	- 单纯写操作：fill/fill_n
	- 读+写操作：transform/copy
	- 注意：写算法一定要保证目标区间足够大
- 排序算法：
	- sort/unique
## 泛型算法（续3）
### 一些特殊的迭代器
#### 插入迭代器
- back_insert_iterator
- front_insert_iterator
- insert_iterator
#### 流迭代器
- istream
```cpp
#include <iostream>
#include <list>
#include <iterator>
#include <sstream>
int main(){
    std::istringstream str("1 2 3 4 5");
    for (std::istream_iterator<int> x(str); x != std::istream_iterator<int>(); ++x)
        std::cout << *x << std::endl;
}
```
- ostream
```cpp
std::ostream_iterator<char> oo{std::cout};
std::ostream_iterator<std::string> i1{std::cout, " "};
std::fill_n(i1, 5, "lll");
*oo++ = '\n';
*oo++ = '\n';
```
#### 反向迭代器
#### 移动迭代器

### 迭代器与哨兵(Sentinel)
### 并发算法(C++17/C++20)
- std::execution::seq(C++17)
- std::execution::par(C++17)并发执行
- std::execution::par_unseq(C++17)并发非顺序执行【**使用SIMD**】
- std::execution::unseq(C++20)【单线程执行】