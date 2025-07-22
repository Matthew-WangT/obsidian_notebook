# some tips
## props 对象
gym.get_actor_rigid_body_properties会返回gymapi.RigidBodyProperties 的列表
### props 对象的完整属性列表：
1. mass - 质量（float）
	- 在代码中通过 props[i].mass 访问和修改
2. com - 质心位置（gymapi.Vec3）
	- 在代码中通过 props[0].com += gymapi.Vec3(...) 修改
	- 表示刚体的质心相对于刚体坐标系的位置
3. inertia - 惯性张量（gymapi.Mat33）
	- 从 dr_utils.py 中可以看到通过 inertia.x.x、inertia.y.y、inertia.z.z 访问
	- 表示刚体的惯性张量，是一个 3x3 矩阵
	- 包含主惯性矩和惯性积
### 手部负载直接修改 props 对象是否可行？
结论：不推荐
1. 当前框架下负载的随机化只会在环境创建时执行一次，属于环境的固有参数，重置环境时并不修改 props 对象
2. 动态修改 props 对象容易导致速度突变，引起仿真不稳定