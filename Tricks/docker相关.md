# docker中显示gui？
要在容器中运行GUI程序并在主机中显示，您需要将X11套接字映射到容器中。这可以通过在运行容器时使用“-v”标志来完成。例如，您可以使用以下命令将X11套接字映射到容器中：
```bash
xhost +
docker run --privileged -it -e DISPLAY=$DISPLAY 
-v /tmp/.X11-unix:/tmp/.X11-unix
-v :/home/EstimationUser/estimation_ws/src/Cerberus
--name kalman_ros_work <image_name>

```
然后，您需要安装一个X11服务器，例如VNC服务器，以便从主机上连接到容器。
在~/.bashrc文件末尾加入：
```shell
export DISPLAY=:0
```
[[linux&ROS#关于DISPALY变量]]
# wsl里的docker挂掉了？
在wsl里面执行：
```bash
sudo service docker start
```
# 如何启动wsl时自动启动docker服务以及目标容器
## 第一种方法
在`.bashrc`中加入以下脚本：
```bash
# launch docker
if ! pgrep -x "dockerd" > /dev/null; then
    echo "Docker服务未启动，正在启动..."
    sudo service docker start
    echo "延时0.1s，等待docker服务启动..."
    sleep 0.1
fi

# 如果容器container_name的状态为Exitd的话，则启动容器，container_name需要替换
if docker ps -a --filter "name=container_name" --format '{{.Status}}' |grep -q "Exited" > /dev/null; then
    echo "容器container_name未启动，正在启动..."
    docker start container_name
fi
```
## 第二种方法-配置开机启动docker
- Enable
```bash
sudo systemctl enable docker.service  
sudo systemctl enable containerd.service
```
- Disable
```
sudo systemctl disable docker.service
sudo systemctl disable containerd.service
```
# 配置docker非root权限  
```zsh
sudo groupadd docker  
sudo usermod -aG docker $USER
```

# WSL2中连接 USB 设备
- 通过以管理员模式打开 PowerShell 并输入以下命令，列出所有连接到 Windows 的 USB 设备：
```powershell
usbipd wsl list
```
- 选择要附加到 WSL 的设备总线 ID，然后运行此命令。 WSL 会提示你输入密码以运行 sudo 命令。
```powershell
usbipd wsl attach --busid <busid>
```
- 在wsl2中添加权限
```zsh
sudo chmod 777 /dev/ttyUSB0
```
- 即可访问
[参考]([连接 USB 设备 | Microsoft Learn](https://learn.microsoft.com/zh-cn/windows/wsl/connect-usb))
# 在docker中挂载usb
- 用户可用于访问USB设备的标志
```bash
docker run -t -i --device=/dev/ttyUSB0 ubuntu bash
```
- 也可以使用以下命令将其挂载到容器中【特权模式】
```zsh
docker run -t -i --privileged -v /dev/bus/usb:/dev/bus/usb ubuntu bash
```

# 典型

``` shell
#!/bin/bash
xhost +

SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
PARENT_DIR="$(dirname "$SCRIPT_DIR")"
mkdir -p "$PARENT_DIR/.ccache"

CONTAINER_NAME="kuavo_container"
IMAGE_NAME="kuavo_mpc_wbc_img:0.3"

if [[ $(docker ps -q -f ancestor=${IMAGE_NAME}) ]]; then
    echo "Container based on image '${IMAGE_NAME}' is already running."
    echo "Exec into container '$CONTAINER_NAME' ..."
    docker exec -it $CONTAINER_NAME zsh
else
    docker run -it --net host \
        --name $CONTAINER_NAME \
        --privileged \
        -v /dev:/dev \
        -v "$PARENT_DIR/.ccache:/root/.ccache" \
        -v "${HOME}/kuavo_ws:/root/kuavo_ws" \
        -v "${HOME}/.config/lejuconfig:/root/.config/lejuconfig" \
        -v "${HOME}/.ssh:/root/.ssh" \
        -v "${HOME}/.zsh_history:/root/.zsh_history" \
        --group-add=dialout \
        --ulimit rtprio=99 \
        --cap-add=sys_nice \
        -e DISPLAY=$DISPLAY \
        --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
        ${IMAGE_NAME} \
        zsh
fi
```

```shell
docker run -it --net host \
        --name kuavo_dev \
        --privileged \
        -v /dev:/dev \
        -v "${HOME}/.oh-my-zsh:/root/.oh-my-zsh" \
        -v "${HOME}/.zshrc:/root/.zshrc" \
        -v "${HOME}/.ssh:/root/.ssh" \
        -v "${HOME}/.zsh_history:/root/.zsh_history" \
        --group-add=dialout \
        --ulimit rtprio=99 \
        --cap-add=sys_nice \
        -e DISPLAY=$DISPLAY \
        --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
        fishros2/ros:noetic-desktop-full  \
        /bin/bash 
```

# 配置代理
## docker本身的代理
1. 创建一个新的配置文件 `/etc/systemd/system/docker.service.d/http-proxy.conf`：
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo touch /etc/systemd/system/docker.service.d/http-proxy.conf`
```
    
2. 编辑 `http-proxy.conf` 文件，添加以下内容来设置 HTTP 和 HTTPS 代理：
```bash 
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7890/"
Environment="HTTPS_PROXY=http://127.0.0.1:7890/"
Environment="NO_PROXY=localhost,127.0.0.1,.example.com"
```
请将 `http://127.0.0.1:7890` 为代理服务器地址 。    
3. 应用配置更改并重启 Docker 服务：
```bash
sudo systemctl daemon-reload sudo systemctl restart docker
```
## build时默认不会使用梯子，需要配置使用梯子以提速：
```bash
export DOCKER_BUILD_ARG_HTTP_PROXY="http://127.0.0.1:7890"
export DOCKER_BUILD_ARG_HTTPS_PROXY="http://127.0.0.1:7890"

alias docker-build='docker build --build-arg HTTP_PROXY=$DOCKER_BUILD_ARG_HTTP_PROXY --build-arg HTTPS_PROXY=$
```
# 在 Dockerfile 中跳过交互式提示：
- Dockerfile
```Dockerfile
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y tzdata
RUN ln -fs /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

# GPU
ref: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#with-apt-ubuntu-debian
