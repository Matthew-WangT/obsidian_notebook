用户密码：knt

！！！！克隆的虚拟机ip和mac地址与原虚拟机相同，如出现无法联网的情况，需要重新设置ip和mac地址，未出现问题可以不重新设置
具体可打开端口尝试如下命令：
```bash
sudo mv /var/lib/NetworkManager /var/lib/NetworkManager.bak
```
并重启虚拟机，应该可以解决绝大部分无法联网的问题

# 一、git仓库使用说明（第一次打开虚拟机后首先需要进行的步骤！！！！！）
雷达车git仓库地址：
https://team.kalman-navigation.com:9443/gitblit/summary/~chenzhiang!mower_tx2.git
打开网址后输入自己git仓库的账号和密码，在仓库网页下git按钮中复制https开头的地址。每人不同，以本人为例，复制：
https://youmengchen@team.kalman-navigation.com:9443/gitblit/r/~chenzhiang/mower_tx2.git
（前面的git clone不用复制）
1、打开vscode
2、点击vscode左侧源代码管理，点击初始化git库
3、在显示本地更改后，右键“更改”右侧空白部分，放弃所有更改（两次弹出的窗口直接选择删除，后续提示信息直接关闭即可）
4、全部删除后，点击源代码管理右侧图标“...”选项下的“远程”->“添加远程存储库”
5、在上方提示中粘贴在网页上复制的自己账号下的git clone地址
6、按提示输入名称，这边建议设置为：origin，并继续按提示输入git库中个人账号的密码
7、完成后，点击vscode界面底部左下角master标识处，在正上方选择刚刚创建的origin/master库
8、重新在vscode中打开文件夹catkin_ws重新进入容器（菜单栏左上角“文件”->“打开文件夹”->选择catkin_ws打开），
并根据右下角提示reopen in container
9、将桌面radar_patrol_car_dev.launch拷贝到/home/tommy/catkin_ws/kalman_root/kalman_project/radar_patrol_car/launch下
10、在vscode左侧扩展中查找并安装git history(graph)扩展，方便后续可以查看git库变更历史
11、在容器内，点击vscode上方菜单栏中的“终端”->“新建终端”开启vscode内的新终端
12、修改git中提交代码的用户名和邮箱地址：
```bash
git config --global user.name xxx（自己希望在git上显示的名字）
git config --global user.email xxxxxxx
```
13、检查核对“二”中需要注意部分后，在vscode内部的终端编译一次代码（初次编译时间较长，大概需要1小时左右）：【注】：在WSL中只需要12min20s（4核8线程），虚拟机26min6s（单核2线程），18min16s（双核4线程），设置为四核8线程时编译器出现内部错误。
![[build_time_in_wsl.png]]
在catkin_ws目录下：
```sh
bash src/kalman_robot/kalman_localization/proto/build_proto.sh
bash src/kalman_robot/kalman_bridge/proto/build_proto.sh
```
（以上两步骤仅第一次进入虚拟机和后续protocol有改动时需要执行）
需要安装catkin工具：
```bash
pip3 install catkin-tools catkin-tools-python
```
```sh
catkin build --cmake-args -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON -DCMAKE_EXPORT_COMPILE_COMMANDS=1
```
（若第一次提示编译kalman_localization失败，可以先重新编译一次kalman_actions包后，再重新编译整个项目：
```
catkin build kalman_actions --cmake-args -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON）
```
## 单独编译补充
```bash
sudo apt install ros-melodic-tf2-ros libgoogle-glog-dev 
sudo apt install ros-melodic-pcl-ros
sudo apt install libopencv-dev
sudo apt install ros-melodic-cartographer ros-melodic-cartographer-ros
sudo apt install ros-melodic-costmap-2d 
sudo apt install ros-melodic-controller-manager ros-melodic-diff-drive-controller
sudo apt install libserial-dev
```
安装
```bash
git clone https://github.com/jbeder/yaml-cpp.git
cd yaml-cpp && mkdir build && cd build
cmake -DYAML_BUILD_SHARED_LIBS=on ..
make -j4
sudo make install
sudo ldconfig
```
# 二、进行仿真时代码中需要注意部分
1、本机.ros文件夹下的UUID，每人不同，新创建的仿真器需要修改UUID并通过后台添加权限添加自己的仿真设备。
2、仿真器仿真时需注释行为树中的gnss初始化节点  <Action ID="InitializeNavigation" gnss="{gnss_data}"/>（目前42行）
3、cfg文件中的behavior_tree_path:需使用radar_patrol.xml所在目录（拉取git库后不用修改）
4、当前雷达车所使用的控制器realtime_dynamic_controller_radar.cpp，仿真过程中需要把目前所在27行`#define DEBUG`注释取消再进行编译，编译后，仿真时会减少卡顿情况，同时，可以仿真局部动态避障情形
5、配置本机.ros文件夹下的config文件夹内的配置文件


# 三、仿真步骤
1、打开vscode：点击vscode上方菜单栏中的“终端”->“新建终端”开启新终端
如修改代码后需要重新编译，请通过catkin tools进行编译，使用如下命令：
```bash
catkin build --cmake-args -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
```
如只需编译其中某个节点，使用如下命令：
```bash
catkin build xxx_xxx(节点名) --cmake-args -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTS=ON
```
2、编译完成后，启动~/scripts文件夹下的启动脚本：startup.sh启动仿真，输入：
```bash
bash ~/scripts/startup.sh
```
如需结束仿真，在终端输入：
```bash
bash ~/scripts/kill_all.sh 
```
杀掉所有运行的进程。
3、在主机下打开终端
输入rviz启动ros界面工具，进行仿真

# 四、代码中单步调试某节点步骤
1、在xx_dev.launch文件中将需要调试的节点注释掉
2、在launch.json中，`"program": "${workspaceFolder}/devel/lib/kalman_actions/task_actions"`修改为需要调试的节点
3、首先通过startup.sh启动仿真
4、再通过vscode左侧菜单栏运行调试启动需调试节点

# 五、本地拉取git库中最新代码步骤（初期学习阶段不需要使用）
1、在vscode中开启新终端
2、在终端中，进入git库所在目录kalman_robot： cd src/kalman_robot
3、首先暂存本地修改的代码：git stash
（若本地无修改只是拉取git最新代码，无需暂存）
4、在源代码管理->"..."->“拉取”或“同步”git库中最新的代码
5、弹出本地修改代码： git stash pop（若有代码冲突需要解决冲突）
6、重新编译代码

# 六、上传本地修改代码值git仓库步骤（初期学习阶段不需要使用）
1、在vscode中开启新终端
2、进入git库所在目录kalman_robot
3、首先暂存本地修改的代码：git stash
（若当前已更新到git库中最新版本，则不需要暂存，直接跳至步骤5）
4、在源代码管理->"..."->“拉取”或“同步”git库中最新的代码
（若库中无更新，不需要拉取，直接提交->推送即可）
5、弹出本地修改代码： git stash pop（若有代码冲突需要解决冲突）
6、在源代码管理中，首先“暂存”->“提交已暂存”需要提交的修改过的本地代码，再通“推送“->输入账号密码进行推送至git仓库
7、如提交前先拉取了git库新更新的代码，则重新编译代码
# 补充
打滑仿真：
把/hole_pattern 这个话题发布true

# 编译船的代码
- 需要再安装binutils-dev包
```bash
apt install binutils-dev
```
- 相比于无人车，多生成一个proto
```bash
bash src/kalman_robot/kalman_drivers/proto/build_proto.sh
```

# 代码部署
1. 开启虚拟化, 参考指令
```bash
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```
2. (可选)将源码同步到一个单独的工作空间, 这样可以避免本地主机编译与虚拟机编译共用文件夹引起的冲突, 参考脚本如下
```bash
#!/bin/bash
CATKIN_WS=$HOME/catkin_ws
CATKIN_WS_ARM64=$HOME/catkin_ws_arm64
rsync -artvp --exclude ".git*" $CATKIN_WS/src/ $CATKIN_WS_ARM64/src/
```
3. (可选)创建或升级docker镜像, 已经是最新镜像的可以跳过该步骤. 绝大多数情况下, 我们可以从kalman镜像镜像服务器下载最新镜像, 只有当编译环境首次发生变化时, 才需要根据`Dockerfile.dev.arm64v8`文件重新构建docker镜像并上传镜像服务器. 参考以下指令, 从服务器下载最新镜像
```bash
docker login registry.kalman-navigation.com:5000 -u 8gIJEFlrFD0Hjw -p 2FJzA14KnLx34Q
docker pull registry.kalman-navigation.com:5000/debug-ros:latest
```
4. 创建容器并编译源码, 参考指令如下
```bash
CATKIN_WS_ARM64=$HOME/catkin_ws_arm64
docker run -it --mount type=bind,source=$CATKIN_WS_ARM64,target=/root/catkin_ws --workdir /root/catkin_ws --name debug registry.kalman-navigation.com:5000/debug-ros:latest /bin/bash
catkin build --cmake-args -DCMAKE_BUILD_TYPE=Release
```
## 补充
需要在上述容器里额外安装几个库
```bash
pip3 install catkin-tools catkin-tools-python
apt update
apt install ros-melodic-pcl-ros -y
apt install libopencv-dev -y
```
# NCU部署指南

1. 部署docker镜像, 对于有互联网的NCU, 可以参考`本地主机编译指南`的步骤3, 从服务器下载镜像, 对于无互联网的NCU, 可以参考以下指令将PC上的镜像导入到NCU内

```bash
#在PC上导出镜像文件
docker save registry.kalman-navigation.com:5000/debug-ros:latest | gzip > debug-ros.tar.gz
#通过网络将镜像文件传送到NCU内
rsync -vzrtp -P --append debug-ros.tar.gz knt@10.42.0.1:/home/knt/
#在NCU内导入镜像
docker load --input debug-ros.tar.gz
```
2. 创建开机自启动的容器, 参考指令
```bash
docker run -it -d --restart always --mount type=bind,source=/home/knt/catkin_ws,target=/root/catkin_ws --mount type=bind,source=/home/knt/frp,target=/root/frp --mount type=bind,source=/home/knt/.ros,target=/root/.ros --mount type=volume,source=config,target=/root/.ros/config --mount type=bind,source=/dev,target=/dev --mount type=bind,source=/var/lib/dbus,target=/var/lib/dbus --mount type=bind,source=/var/run/dbus,target=/var/run/dbus --mount type=tmpfs,target=/root/.ros/log --log-driver json-file --log-opt max-size=10m --log-opt max-file=3 --network=host --privileged --label "machine_type=debug" --name debug registry.kalman-navigation.com:5000/debug-ros:latest /bin/bash
```
3. 将PC上编译出的可执行文件同步到NCU中, 参考脚本
```bash
#!/bin/bash
CATKIN_WS_ARM64=$HOME/catkin_ws_arm64  
rsync -artvpz --exclude "**/build" \
        --exclude "**/logs" \
        --exclude "**/.git" \
        --exclude "*.c" \
        --exclude "*.cc" \
        --exclude "*.h" \
        --exclude "*.hpp" \
        --exclude "*.cpp" \
        --exclude "*.proto" \
        --exclude "*.srv" \
        --exclude "*.msg" \
        --exclude "*.action" \
        --exclude "*pb2.py" \
        $CATKIN_WS_ARM64/ knt@10.42.0.1:/home/knt/catkin_ws/
```

4. 通过`docker exec -it debug /bin/bash`指令进入容器运行程序, 或者修改容器内的`ros_entrypoint.sh`文件实现开机自动运行程序.



```bash
apt install ros-melodic-nlopt -y
apt install ros-melodic-interactive-markers -y
apt install ros-melodic-rqt-multiplot -y

```