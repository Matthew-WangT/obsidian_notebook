# 要求：
1. 接收ros2话题，控制底层电机，电子器件，读取底层传感器数据，并发布为话题。
2. 存在硬件抽象层，能根据不同的参数配置，控制不同型号不同厂家的机器人，能根据配置自动选择不同的硬件通讯协议。
3. 应存在debug模式，自检模式，从单个硬件，整个硬件组成部分到完整机器人不同层级的测试。
4. 应记录计算单元的硬件物理信息，包括cpu频率，温度，硬件占用
5. 尽可能复用现有ros2方案，如ros2-control[^1]
6. 支持配置控制模式

## 其余考虑事项：
1. 实时内核（应做检测）
2. arm架构（cpu耗电，成本）
3. CI设计
4. 硬件在环
5. 共享内存机制

# 设计思路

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
![[attachments/how_to_use_ros2_control.png]]
## 参考

[^1]: https://control.ros.org/master/_downloads/0b00f75da64653f9afcc75e6668c11fd/2022-10_ROSCon2022_A_practitioners_guide_to_ros2_control.pdf

[^2]: 
