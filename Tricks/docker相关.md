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
