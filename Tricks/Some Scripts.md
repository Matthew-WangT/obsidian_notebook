# 合并文件夹内所有文件
```python
import os
def merge_files(folder_path, output_file):
    with open(output_file, 'wb') as outfile:
        for filename in os.listdir(folder_path):
            with open(os.path.join(folder_path, filename), 'rb') as readfile:
                outfile.write(readfile.read())
folder_path = './src'
output_file = './src/all.cc'
merge_files(folder_path, output_file)
```
# 安装casadi脚本
## 版本1
```bash
#!/usr/bin/env bash
# Fail on first error.
set -e
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
echo -e "\033[40;32m${DIR} \033[0m"

# install some required packages
sudo apt-get install gcc g++ gfortran git cmake liblapack-dev pkg-config --install-recommends -y

#install ipopt
sudo apt install coinor-libipopt-dev -y
sudo ldconfig
# download
wget https://ghproxy.com/github.com/casadi/casadi/releases/download/3.5.5/casadi-3.5.5-1.tar.gz
tar -zxvf casadi-3.5.5-1.tar.gz
echo -e "\033[40;32mdownload finish \033[0m"
cd casadi-3.5.5.1
mkdir build && cd build
cmake .. -DWITH_IPOPT=ON -DWITH_EXAMPLES=OFF
make -j6
sudo make install
sudo ldconfig
# Clean up.
sudo apt-get clean && sudo rm -rf /var/lib/apt/lists/*
sudo rm -fr casadi-3.5.5-1.tar.gz casadi-3.5.5.1
```
## 版本2（推荐）
```bash
#!/usr/bin/env bash
# Fail on first error.
set -e
DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
echo -e "\033[40;32m${DIR} \033[0m"

# install some required packages
sudo apt-get install gcc g++ gfortran git cmake liblapack-dev pkg-config --install-recommends -y

#install ipopt
sudo apt install coinor-libipopt-dev -y
sudo ldconfig

# clone
git clone https://gitee.com/lanqx/casadi.git
# 切换到3.5.5版本
git checkout 3.5.5 
cd casadi 
mkdir build && cd build
cmake .. -DWITH_IPOPT=ON -DWITH_EXAMPLES=OFF
make -j6
sudo make install
sudo ldconfig
```
# ROS远程监控
- `source ros_remote.sh`:
```bash
#!/bin/bash
ros_ip=$(/sbin/ifconfig |grep 10.42.0. |awk '{print $2}'|tr -d "addr:")
echo ${ros_ip}
export ROS_MASTER_URI=http://10.42.0.1:11311/
export ROS_IP=${ros_ip}
```
- 向`/etc/hosts`中添加下面一行代码:
```bash
10.42.0.1  remote_user_name
```

# 安装zsh

```bash
# 手动执行
# 如果是在docker容器内，可以去除sudo
	sudo apt-get install wget git zsh -y
	wget https://gitee.com/matthew1757405148/my_scripts/raw/master/install_zsh/install.sh
	bash ./install.sh

# 进入zsh
	export ZSH_CUSTOM=$ZSH_CUSTOM
	git clone https://gitee.com/hailin_cool/zsh-autosuggestions.git $ZSH_CUSTOM/plugins/zsh-autosuggestions
	git clone https://gitee.com/Annihilater/zsh-syntax-highlighting.git $ZSH_CUSTOM/plugins/zsh-syntax-highlighting
	# 修改zsh配置
	sed -i 's/plugins=(git)/plugins=(git zsh-syntax-highlighting zsh-autosuggestions)/g' ~/.zshrc
	sed -i 's/ZSH_THEME="[^"]*"/ZSH_THEME="ys"/g' ~/.zshrc
# 下面这一主题需要提前安装
# git clone --depth=1 https://gitee.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
# sed -i 's/ZSH_THEME="[^"]*"/ZSH_THEME="powerlevel10k\/powerlevel10k"/g' ~/.zshrc
source ~/.zshrc
```
# 根据进程名杀掉进程
```bash
ps -aux | grep catkin_ws | grep -v grep | awk '{print $2}' | xargs -n 1 -t -i kill -9 {}
```
# can通信
```bash
#!/bin/bash
ip link set can0 type can bitrate 250000
ip link set can0 up
```
# fishros
```shell
wget http://fishros.com/install -O fishros && bash fishros
```

# 整合catkin生成的compile_commands.json文件
catkin时，添加以下配置：
```bash
catkin config -DCMAKE_EXPORT_COMPILE_COMMANDS=1
```
接着在工作空间执行以下`generate_compile_commands`脚本：
```bash
#!/bin/sh

cd `catkin locate --workspace $(pwd)`

concatenated="build/compile_commands.json"

echo "[" > $concatenated

first=1
for d in build/*
do
    f="$d/compile_commands.json"

    if test -f "$f"; then
        if [ $first -eq 0 ]; then
            echo "," >> $concatenated
        fi

        cat $f | sed '1d;$d' >> $concatenated
    fi

    first=0
done
echo "]" >> $concatenated
```
添加整合的compile_commands.json文件到`.vscode/c_cpp_properties.json`中，如：
```json
{
    "configurations": [
        {
            "browse": {
                "databaseFilename": "${default}",
                "limitSymbolsToIncludedHeaders": false
            },
            "includePath": [
                "/usr/include/**"
            ],
            "compileCommands": "${workspaceFolder}/build/compile_commands.json"
        }
    ],
    "version": 4
}
```
# ccache
安装
```bash
sudo apt install ccache
```
然后
```
export CC="ccache gcc" 
export CXX="ccache g++"
```
编译时设置：
```bash
-DCMAKE_ASM_COMPILER=/usr/bin/as
```

# Vscode-Ros调试
## launch.json demo

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "ROS: highdynamic Node",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/devel/lib/dynamic_biped/highlyDynamicRobot_node",
            "cwd": "${workspaceFolder}",
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
            "environment": [
                {
                    "name": "LD_LIBRARY_PATH",
                    "value": "/opt/ros/noetic/lib:${workspaceFolder}/devel/lib:${env.LD_LIBRARY_PATH}"
                },
                {
                    "name": "ROS_PACKAGE_PATH",
                    "value": "/opt/ros/noetic/share:${workspaceFolder}/src:${env.ROS_PACKAGE_PATH}"
                }
            ],
        }
    ]
}
```

# Docker容器脚本
```bash
#!/bin/zsh
xhost +

CONTAINER_NAME="kuavo_container"
IMAGE_NAME="kuavo_mpc_wbc_img:0.5.3"

if [[ $(docker ps -aq -f name=${CONTAINER_NAME}) ]]; then
    echo "Container '${CONTAINER_NAME}' is already running."
    if [[ $(docker ps -aq -f status=exited -f name=${CONTAINER_NAME}) ]]; then
        echo "Restarting exited container '$CONTAINER_NAME' ..."
        docker start $CONTAINER_NAME
    fi
    echo "Exec into container '$CONTAINER_NAME' ..."
    docker exec -it $CONTAINER_NAME zsh
else
    docker run -it --rm --net host --gpus all \
    --name ${CONTAINER_NAME} \
    --privileged \
	-v /dev:/dev \
	-v /${HOME}/kuavo_ws/src/kuavo_ros1_workspace:/root/mc_ws \
    -v /${HOME}/kuavo_ws/src/kuavo-RL:/root/rl \
    -v /${HOME}/backup:/root/backup \
    -v /${HOME}/kuavo_ws/src/kuavo:/root/mc_ws/src/kuavo \
    -v /${HOME}/kuavo_ws/src/kuavo-ros-control:/root/kuavo_ws \
    -v "${HOME}/.config/lejuconfig:/root/.config/lejuconfig" \
    -v "${HOME}/.oh-my-zsh:/root/.oh-my-zsh" \
    -v "${HOME}/.zsh_history:/root/.zsh_history" \
    -v "${HOME}/.ssh:/root/.ssh" \
	-v "${HOME}/.ocs2_dynamic_mopdels/tmp:/tmp/ocs2" \
	-v "${HOME}/.ocs2_dynamic_mopdels/var:/var/ocs2" \
    -v /${HOME}/log:/root/log \
    -v /${HOME}/ml:/root/ml \
    -v /${HOME}/.gitconfig:/root/.gitconfig \
    -v /${HOME}/catkin_ws:/root/catkin_ws \
    -v /opt/Groot2:/opt/Groot2 \
    -v /opt/isaac-sim:/root/.local/share/ov/pkg/isaac-sim-4.5.0 \
    -v /etc/localtime:/etc/localtime:ro \
    --group-add=dialout \
    --ulimit rtprio=99 \
    --cap-add=sys_nice \
    -e DISPLAY=$DISPLAY \
    --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
    ${IMAGE_NAME}  \
    /bin/zsh
fi
```