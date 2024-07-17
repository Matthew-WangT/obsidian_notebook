# 1. 通信流程图

![[ocs2话题.png]]
# 2. mpc的x和u
## 2.1 OCS2中状态向量顺序
也即话题`/humanoid_mpc_observation`里的state

| idx   | content         |
| ----- | --------------- |
| 0     | `vcom_x`        |
| 1     | vcom_y          |
| 2     | vcom_z          |
| 3     | L_x / robotMass |
| 4     | L_y / robotMass |
| 5     | L_z / robotMass |
| 6     | `p_base_x`      |
| 7     | p_base_y        |
| 8     | p_base_z        |
| 9     | theta_base_z    |
| 10    | theta_base_y    |
| 11    | theta_base_x    |
| 12：na | 关节角度            |

## 2.2 OCS2中控制向量顺序
也即话题`/humanoid_mpc_observation`里的input
顺序如下：

| idx   | content       |
| ----- | ------------- |
| 0:3   | ll_heel_force |
| 3:3   | ll_toe_force  |
| 6:3   | lr_heel_force |
| 9:3   | lr_toe_force  |
| 12:3  | rl_heel_force |
| 15:3  | rl_toe_force  |
| 18:3  | rr_heel_force |
| 21:3  | rr_toe_force  |
| 24:na | 关节速度          |
