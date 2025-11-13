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

# adb安装apk

```bash
sudo usermod -aG plugdev $USER
```

### 1. 检查用户组

确保你的用户在 `plugdev` 组中。你可以使用以下命令检查：
```bash
groups
```
如果你没有看到 `plugdev`，可以通过以下命令将用户添加到 `plugdev` 组：
```bash
sudo usermod -aG plugdev $USER
```
然后重新登录以使更改生效。

### 2. 检查 udev 规则

确保你的系统中有正确的 udev 规则来允许 `adb` 访问设备。你可以通过以下步骤检查和创建这些规则：
#### 2.1 创建或编辑 udev 规则文件

创建一个新的 udev 规则文件，或者编辑现有的规则文件：
```bash
sudo nano /etc/udev/rules.d/51-android.rules
```
#### 2.2 添加规则
在文件中添加以下内容（根据你的设备供应商 ID 进行调整）：
```bash
SUBSYSTEM=="usb", ATTR{idVendor}=="xxxx", MODE="0666", GROUP="plugdev"
```
其中 `xxxx` 是你的设备供应商 ID。你可以通过以下命令找到设备的供应商 ID：
```bash
lsusb
```
你会看到类似以下的输出：
```bash
Bus 001 Device 002: ID 18d1:4ee7 Google Inc.
```
在这个例子中，`18d1` 是供应商 ID。
#### 2.3 重新加载 udev 规则
保存文件并退出编辑器，然后重新加载 udev 规则：
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```
### 3. 重启 adb 服务
有时，重启 `adb` 服务可以解决问题：

```bash
adb kill-server
adb start-server
```
### 4. 重新连接设备

断开并重新连接你的 Android 设备，然后再次尝试使用 `adb` 命令：
```bash
adb devices
```

# 使用clangd替换c/c++插件
- 背景：微软对c/c++插件的拓展许可收紧，导致cursor中的c/c++插件不可用，代码无法跳转。
1. apt安装`clangd`.
```bash
sudo apt install clangd
```
2. vscode/cursor中卸载c/c++插件，然后安装`clangd`插件.
3. 执行仓库主目录下的`generate_compile_commands.sh`脚本. 参考：[[Some Scripts#整合catkin生成的compile_commands.json文件]]
4. `setting.json`中新增:
```json
"clangd.arguments": [
	"--compile-commands-dir=${workspaceFolder}/build"
]
```
5. 重启cursor/vscode，尝试跳转，短暂等待一会即可.
6. 理论上每次编译后都需要执行`generate_compile_commands.sh`脚本.


# openvino
1. ref: https://docs.openvino.ai/2023.3/openvino_docs_install_guides_installing_openvino_from_archive_linux.html
2. 
```bash
export OpenVINO_DIR=/opt/intel/openvino_2023.3.0/runtime/cmake
```

# Fcitx
- ubuntu22.04上，fcitx5对中文的支持比较好。
```bash
sudo apt install fcitx5 fcitx5-chinese-addons fcitx5-pinyin
```
- 在chrome上无法使用中文输入法？
```bash
Exec=env GTK_IM_MODULE=fcitx QT_IM_MODULE=fcitx XMODIFIERS=@im=fcitx /usr/bin/google-chrome-stable

```

# 隔核
ref: https://www.lejuhub.com/highlydynamic/kuavo-ros-control/-/merge_requests/994/diffs#note_1222560

# ros2 zsh命令行自动补全
```bash
eval "$(register-python-argcomplete3 ros2)"
```
# 安装miniforge
```bash
wget https://mirrors.tuna.tsinghua.edu.cn/github-release/conda-forge/miniforge/LatestRelease/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
```
# ros2 bag 修复
```bash
#!/bin/bash
 
# ros2 录制的 bag 如果损坏，通过这个脚本 以损坏的 db3 文件作为参数， 可以修复。
 
 
set -e
 
# 检查是否提供了输入文件路径
if [ "$#" -ne 1 ]; then
    echo "Usage: $0 input_file_path"
    exit 1
fi
 
INPUT_FILE="$1"
 
# 检查输入文件是否存在
if [ ! -f "$INPUT_FILE" ]; then
    echo "Error: Input file does not exist."
    exit 1
fi
 
# 获取输入文件的目录和文件名
INPUT_DIR=$(dirname "$INPUT_FILE")
INPUT_BASENAME=$(basename "$INPUT_FILE")
 
 
# 创建输出文件名
OUTPUT_FILE="$INPUT_DIR/fixed_$INPUT_BASENAME"
 
# 处理SQL转储并替换 ROLLBACK 为 COMMIT
sqlite3 "$INPUT_FILE" .dump | sed 's/ROLLBACK/COMMIT/g' > dump.sql
 
# 输入文件改名备份，避免影响修复
FILE_NEW_NAME="$INPUT_DIR/${INPUT_BASENAME}.bak"
mv "$INPUT_FILE" "$FILE_NEW_NAME"
echo "backup file: $FILE_NEW_NAME"
 
# 将修改后的 SQL 导入新的数据库文件
sqlite3 "$OUTPUT_FILE" < dump.sql
 
# 删除中间文件
rm dump.sql
 
echo "Processed file saved as: $OUTPUT_FILE"
 
ros2 bag reindex  $INPUT_DIR
```

# 安装输入法
ibus-rime + 雾凇输入法
```bash
sudo apt install ruby -y
git clone --depth=1 https://github.com/Mark24Code/rime-auto-deploy.git --branch latest
cd rime-auto-deploy && ./installer.rb
```
在菜单中选择`ibus-rime`这一选项，然后选择自动模式。
参考: https://github.com/Mark24Code/rime-auto-deploy
