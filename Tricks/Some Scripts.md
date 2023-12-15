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
chmod +x install.sh
./install.sh

# 进入
export ZSH_CUSTOM=$ZSH_CUSTOM
git clone https://gitee.com/hailin_cool/zsh-autosuggestions.git $ZSH_CUSTOM/plugins/zsh-autosuggestions
git clone https://gitee.com/Annihilater/zsh-syntax-highlighting.git $ZSH_CUSTOM/plugins/zsh-syntax-highlighting
# 修改zsh配置
sed -i 's/plugins=(git)/plugins=(git zsh-syntax-highlighting zsh-autosuggestions)/g' ~/.zshrc
sed -i 's/ZSH_THEME="[^"]*"/ZSH_THEME="ys"/g' ~/.zshrc
# 下面这一主题需要提前安装
# git clone --depth=1 https://gitee.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
# sed -i 's/ZSH_THEME="robbyrussell"/ZSH_THEME="powerlevel10k\/powerlevel10k"/g' ~/.zshrc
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
wget http://fishros.com/install -O fishros && . fishros
```