# Hello world
在程序执行后，使用以下linux命令获取程序返回值。
```linux
echo $?
```
```c++
int main(int argc, char* argv[]){

}
```
类型：描述参数的信息
# 系统IO
## iostream：
标准库提供的IO接口，用于与用户交互
```c++
#include <iostream>//从系统环境去查找
#include "head.h"//从当前文件夹查找
```
输出流：cout、cerr、clog。可以重定向到不同的文件中。
输出流区别：
	1. 输出目标
	2. 是否立即刷新缓存区
缓冲区与缓冲区刷新：std::flush,std::endl
## 命名空间
名称改编（name mangling）
1. nm命令罗列某文件中的所有外部链接
```linux
nm main.cpp.o #罗列某文件中的所有外部链接
nm main.cpp.o | c++filt -t #将名称作demangling
```
## c/c++系统IO
cout、printf
c++20格式化库：新的解决方案

# 猜数字
左值、右值
tricks：
```c++
int x = 3;
if(42==x){//这是比较好的一种书写方式，因为如果只写了一个等号会报错

}
```
结构体： 
