# CMAKE_BINARY_DIR 
以及：
`PROJECT_BINARY_DIR` 
`<projectname>_BINARY_DIR`
这三个变量指代的内容是一致的，如果是 in source 编译，指的就是工程顶层目录，如果是 out-of-source 编译,指的是工程编译发生的目录。PROJECT_BINARY_DIR 跟其他指令稍有区别,现在,你可以理解为他们是一致的。
# CMAKE_SOURCE_DIR
以及：
`PROJECT_SOURCE_DIR`
`<projectname>_SOURCE_DIR`
这三个变量指代的内容是一致的,不论采用何种编译方式,都是工程顶层目录。
也就是在 in source 编译时,他跟 CMAKE_BINARY_DIR 等变量一致。
PROJECT_SOURCE_DIR 跟其他指令稍有区别,现在,你可以理解为他们是一致的。
# CMAKE_CURRENT_SOURCE_DIR
指的是当前处理的 CMakeLists.txt 所在的路径。

# CMAKE_BUILD_WITH_INSTALL_RPATH
catkin 工具链提供了一种机制,可以在编译时自动设置正确的 rpath(运行时库搜索路径),从而避免硬编码的绝对路径。只需在 CMakeLists.txt 中添加:
```cmake
set(CMAKE_BUILD_WITH_INSTALL_RPATH TRUE)
```
也可以在catkin build的时候：
```bash
catkin build --cmake-args -DCMAKE_BUILD_WITH_INSTALL_RPATH=TRUE
```
