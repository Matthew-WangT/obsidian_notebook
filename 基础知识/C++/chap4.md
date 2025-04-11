# 部分重点

```c++
//source.cpp
int array[5] = {0x1c1,0xa12,13,14,15};
//main.cpp
extern int* array;
int main() {
	cout<<array<<endl;//0xa12000001c1
	//0x1c1 -> c1 01 00 00
	//0xa12 -> 12 0a 00 00
	//int为32位，而指针为64位，解析的时候将array[5]强行转换成了int*，读取array的前64当做指针所指向的地址，那么：
	//array:00 00 0a 12 00 00 01 c1

	int a[3] = {1,2,3};
	std::begin(a);//cbegin()->常量
	std::end(a);//cend()->常量
}
```
数组长度
```c++
int a[3];
//1.
cout<<sizeof(a)/ sizeof(int)<<endl;//冗长，且容易出问题
cout<<cend(a)-cbegin(a)<<endl;//运行期决定，不推荐  
cout<<std::size(a)<<endl;//c++推荐方法
```
# Vector
- 是一个类模板
- 与cstring相比，更侧重于易用性
	- 可复制、可在运行期动态改变元素个数
- 构造和初始化
	- 聚合初始化
	- 其他的初始化方法
- 其他方法
	- 获取元素个数、判断是否为空
	- 插入、删除元素
	- vector的比较
# String
- 是标准库中类模板特化别名，用于内建字符串的代替品
- 与内建字符串相比，更侧重于易用性
	- 可复制、可在运行期动态改变字符个数
- 构造与初始化
- 其他方法
	- 尺寸相关方法
	- 比较
	- 赋值
	- 拼接
	- 索引
	- 转化为C字符串
- 