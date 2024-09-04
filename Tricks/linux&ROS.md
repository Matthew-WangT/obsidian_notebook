# gazebo下载模型

```bash
cd ~/.gazebo/
mkdir models
cd ~/.gazebo/models/
wget http://file.ncnynl.com/ros/gazebo_models.txt
wget -i gazebo_models.txt
ls model.tar.g* | xargs -n1 tar xzvf
```

# rosdep

```
rosdep install --from-path src --ignore-src -r -y
```

# python加速

```bash
pip3 install xxx -i https://pypi.tuna.tsinghua.edu.cn/simple
```

# github加速

在git clone的地址前加上：

```
https://ghproxy.com/
```

即可。
# 绑定静态ip

[ubuntu绑定设置静态IP地址方法和其避坑记录_KaierQiu的博客-CSDN博客](https://blog.csdn.net/sinat_34833447/article/details/109839426#:~:text=ubuntu%E7%BB%91%E5%AE%9A%E8%AE%BE%E7%BD%AE%E9%9D%99%E6%80%81IP%E5%9C%B0%E5%9D%80%E6%96%B9%E6%B3%95%E5%92%8C%E5%85%B6%E9%81%BF%E5%9D%91%E8%AE%B0%E5%BD%95%201%201.%E5%85%88%E5%88%87%E6%8D%A2%E5%88%B0%E7%AE%A1%E7%90%86%E5%91%98%E6%A8%A1%E5%BC%8F%202%202.%E6%9F%A5%E7%9C%8B%E7%BD%91%E5%8D%A1%E5%90%8D%E7%A7%B0%E5%92%8CIP%E5%9C%B0%E5%9D%80%203,3.%E6%B7%BB%E5%8A%A0%E9%85%8D%E7%BD%AE%E4%BF%A1%E6%81%AF%204%204.%E8%AE%BE%E7%BD%AEDNS%205%205.%E9%87%8D%E5%90%AF%E7%BD%91%E5%8D%A1%206%206.%E5%85%B3%E9%97%AD%E3%80%81%E6%89%93%E5%BC%80%E7%BD%91%E5%8D%A1)

# linux梯子

参见这篇[文章](https://www.sky350.com/1210.html)
[Debian / Ubuntu - v2rayA](https://v2raya.org/docs/prologue/installation/debian/)
# Stress命令

# FileZilla
在ubuntu上安装
```shell
sudo apt install vsftpd
```
# apt查找某个软件存在哪些版本
```bash
apt-cache policy <package-name>
```
# 串口硬件绑定
可以通过以下命令 查看 板子上的硬件端口的内核设备名
```bash
udevadm info --attribute-walk --name=/dev/ttyUSB0
```
自动化设置脚本：
```bash
#!/bin/bash
read -p "请输入想要绑定的串口号(数字):" dev

read -p "请输入自定义的串口名(如gripper_serial):" rule_name
echo "你选择的串口为: /dev/ttyUSB$dev"
echo "自定义的串口名为: $rule_name"
serial=$(udevadm info --attribute-walk --name=/dev/ttyUSB$dev|grep ATTRS{serial} | cut -d= -f3 | sed 's/"//g'|head -n 1)
# 如果属性不为空，创建一个udev规则文件
if [ -n "$serial" ]; then
echo '正在为序列号为'$serial'的设备生成udev规则...'
echo 'KERNEL=="ttyUSB*", ATTRS{serial}=="$serial", MODE:="0777", SYMLINK+="$serial"' > /etc/udev/rules.d/$serial.rules
fi
# 重新加载udev规则
udevadm control --reload-rules
echo '生成成功! 请重启计算机或者插拔设备以使规则生效。'
```
# ip扫描
## op1
安装
```bash
sudo apt-get install arp-scan
```
扫描
```bash
sudo arp-scan -I enp2s0 --localnet
```
其中`enp2s0`为网卡名，可以通过`ifconfig`来获得。
## op2
安装namp后，扫描：
```bash
nmap 192.168.3.0-255
```
# ubuntu系统资源监控
```bash
sudo apt-get install indicator-sysmonitor
```

## visualize
```bash
sudo add-apt-repository ppa:indicator-multiload/stable-daily
sudo apt-get update && sudo apt-get install indicator-multiload
```
# change default shell
```bash
chsh --shell /bin/zsh root
```

# 关于DISPALY变量
`DISPLAY`环境变量的格式通常为`host:display.screen`，其中：
- `host`指的是运行X服务器（图形显示服务）的主机名或IP地址。如果为空，表示X服务器运行在本地机器上。
- `display`是X服务器的编号，通常从0开始。在大多数情况下，一个物理显示器对应一个X服务器。
- `screen`是指定在物理显示器上的特定屏幕，大多数情况下这个值为0，因为大多数X服务器只有一个屏幕。

# 连接wifi
```bash
sudo nmcli dev wifi connect "motion_capture_asus_5G" password "motion_capture"
```

# 忘记wifi

```bash

```