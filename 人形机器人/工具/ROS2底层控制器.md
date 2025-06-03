# 要求：
1. 接收ros2话题，控制底层电机，电子器件，读取底层传感器数据，并发布为话题。
2. 存在硬件抽象层，能根据不同的参数配置，控制不同型号不同厂家的机器人，能根据配置自动选择不同的硬件通讯协议。
3. 应存在debug模式，自检模式，从单个硬件，整个硬件组成部分到完整机器人不同层级的测试。
4. 应记录计算单元的硬件物理信息，包括cpu频率，温度，硬件占用
5. 尽可能复用现有ros2方案，如ros2-control[^1]
6. 支持配置控制模式：
7. 增加延时测试：放在硬件抽象层，做校验，比如IMU

## 其余考虑事项：
1. 实时内核（应做检测）
2. arm架构（cpu耗电，成本）：必须要考虑，**方便集成定制外围**.
3. CI/CD设计：静态分析->code review->编译->单元测试->压力测试（how？）
4. 硬件在环：各个电机单独接入做长时间的硬件测试；
5. 共享内存机制：操作系统来完成的共享内存。
6. 录ros包（包含ros话题）隔核：分布式录制、实时传、视频录制与机器人时间戳对齐
7. 时间同步：linux之间、EC能保证几十个设备保持ns以内的延时（`Distributed Clock`）
8. 群控：分布式通信方式、如何协调各个机器人之间不要发生控制
	1. 机器人的单步耗时是理论上稳定的
	2. 群体的观测：外部对各个机器人的观测

## 讨论项
1. 机器人启动非常慢，为什么？
	1. EC需要初始化很长时间，跟EC库有关（～30s）
2. `SDO`：单独发的，`PDO`：500us；至少保证能通过命令改
3. 电机编号：根据安装位置来“自动配置”
4. 配置文件：yaml>json>xml.
5. 推荐统一使用CAN.
6. 关节模组电压：避免存在很多电机的电压等级
7. 驱动形式：选择合适的驱动形式，比如头部不需要高动态

## 工作安排
### 嵌入式

### 机械结构设计（重要不紧急）
- 结构设计：
	- 候选人待筛选：
- 工业设计：出概念图，然后完善细节，如何跟机械工程师协作
	- 候选人：博伟表弟，暑假有时间（6月底）；
### 算法（重要且紧急）
- 妙老板机器人：RL走路，开源。其他人看
- 部署代码：
	- 博伟分享ZJ人形的Ros1部署代码
	- 正涛开始编写Ros2_control，mujoco+ros2control节点，先搭框架，部分实现可以由博伟、龙博完成
	- 李淳考虑CI/CD事宜
# 设计思路
## 整体框架
```mermaid
graph TD
    A[ROS2 Interface Layer] --> B[Control Layer]
    B --> C[Hardware Abstraction Layer]
    C --> D[Protocol Drivers]
    D --> E[Physical Hardware]
    
    subgraph HAL[Hardware Abstraction Layer]
        C --> C1[Device Interfaces]
        C --> C2[Hardware Profiles]
        C --> C3[Protocol Adapters]
    end
    
    subgraph Monitoring
        M[System Monitor Node] --> C
        M --> O[OS Metrics]
    end
    
    subgraph Debugging
        DB[Debug/Test Node]
    end
```
## 详细设计

### 1. ROS2接口层 (ROS2 Interface Layer)

- ​**控制器管理器**​：集成`ros2_control`框架的`controller_manager`
- ​**控制接口**​：
    - `Command Interfaces`：位置、速度、扭矩、电流控制
    - `State Interfaces`：位置、速度、扭矩反馈、温度读数
- ​**话题与服务**​：
    - 订阅控制命令 (`/joint_trajectory`, `/cmd_vel`等)
    - 发布传感器数据 (`/joint_states`, `/sensor_data`等)
    - 提供动态重配置服务 (`/controller_manager/load_controller`等)

### 2. 控制层 (Control Layer)
- ​**控制器插件**​：
    - `JointTrajectoryController`：轨迹跟踪
    - `VelocityController`：速度控制
    - `EffortController`：力矩控制
- ​**模式管理**​：
    - 位置/速度/力混合控制
    - 安全状态机：正常运行、暂停、急停
- ​**外部控制接口**​：通过`hardware_interface::SystemInterface`连接硬件抽象层

### 3. 硬件抽象层 (Hardware Abstraction Layer)

​**核心组件**​：
```cpp
class HardwareInterface {
public:
    virtual void init(const HardwareConfig& config) = 0;
    virtual bool read(std::vector<DeviceState>& states) = 0;
    virtual bool write(const std::vector<DeviceCommand>& commands) = 0;
    virtual void shutdown() = 0;
};
```

​**功能模块**​：
1. ​**设备工厂模式**​
    - 支持多种设备类型：电机(刷式/无刷)、编码器、IMU、力传感器等
    - 配置文件驱动：
```yaml
        devices:
          motor1:
            type: maxon_ec_flat
            protocol: canopen
            node_id: 1
            mode: position
          encoder1:
            type: ams_as5048
            protocol: spi
            bus: 0
            chip_select: 0
```

2. ​**协议适配器**​
    - 统一接口：`can_bus::CanDriver`, `uart::SerialDriver`, `ethercat::EcatMaster`
    - 协议实现：
        - CANOpen (DS402)
        - Modbus-RTU
        - EtherCAT
        - SPI/I2C总线设备
    - 动态加载：通过插件架构加载特定协议库
3. ​**硬件配置文件**​
    - YAML格式的机器人硬件描述
    - 复用URDF描述的关节/传感器关系
    - 预定义机器人硬件配置模板
### 4. 调试与自检系统
- ​**分层测试框架**​：
    1. 单元测试：单个硬件设备通信
    2. 子系统测试：执行器+传感器组合
    3. 整机测试：完整功能验证
- ​**调试模式**​：
    - 原始数据直通：绕过控制器输出原始指令
    - 仿真模式：使用虚拟硬件接口
    - 诊断话题：`/diagnostics` (包含设备状态、错误代码)
- ​**自检服务**​：
```bash
ros2 service call /hardware/self_test hardware_msgs/srv/SelfTest
```
### 5. 系统监控模块
- ​**资源监控节点**​：
    - 使用`libgtop`或`/proc`文件系统采集：
        - CPU使用率、频率缩放状态
        - 内存占用
        - 各CPU核心温度
        - 磁盘I/O
    - 发布到`/system_monitor`话题
- ​**实时性监控**​：
    - 使用`rt-tests`工具包检测内核实时性
    - 报告最坏情况延迟
- ​**电源管理**​：监控电池状态，动态调整CPU频率

### 6. 实时性保障
- ​**内核配置**​：
    ```bash
    # 检查实时性
    ros2 param set /controller_manager use_rt_thread true
    ./cyclictest -t -n -p 99
    ```
    
- ​**线程管理**​：
    - 控制循环使用实时线程 (SCHED_FIFO)
    - CAN/EtherCAT使用独立高优先级线程
    - 使用ROS2 Real-Time Executor

### 7. 硬件在环(HIL)支持
- ​**仿真接口**​：
    ```cpp
    class SimulatedHardware : public HardwareInterface {
      // 实现与Gazebo或其他仿真器对接
    };
    ```
    
- ​**协议模拟**​：
    - CAN分析仪虚拟接口 (PCAN-View等)
    - Modbus模拟器
- ​**测试自动化**​：
    - ROS2 launch文件集成测试
    - CI流水线中的HIL测试流程

### 8. 跨平台支持
- ​**ARM优化**​：
    - NEON指令集加速控制算法
    - 电源感知调度策略
    - 针对Jetson/RPi优化的构建标志
- ​**二进制分发**​：
    - 使用cross-compile生成ARMv7/v8二进制
    - 容器化部署：ARM Docker镜像
## CI/CD
```mermaid
graph LR
    A[代码提交] --> B[单元测试]
    B --> C[x86编译]
    C --> D[ARM交叉编译]
    D --> E[硬件模拟测试]
    E --> F[云HIL测试]
    F --> G[生成部署包]
    G --> H[OTA更新]
```
## ros2_control
![[attachments/ros2_control_graph.png]]
![[attachments/ros2_control_vs_1.png]]
![[attachments/how_to_use_ros2_control.png]]
![[attachments/HW_err_handling.png]]
## 参考

[^1]: https://control.ros.org/master/_downloads/0b00f75da64653f9afcc75e6668c11fd/2022-10_ROSCon2022_A_practitioners_guide_to_ros2_control.pdf

[^2]: 
