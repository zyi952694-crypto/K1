---
sidebar_position: 4
slug: /k1/robot-dev/planning
---

# 5.4 路径规划

Nav2 根据机器人的当前位姿和导航目标规划路径，并控制小车沿路径行驶。按手头的设备和任务选择一个例子即可。框架源码见 [Navigation2](https://github.com/ros-navigation/navigation2)。

| 想做什么 | 在哪里运行 | 如何指定目标 |
| --- | --- | --- |
| [5.4.1 Nav2 定点导航](5.4.1-Nav2定点导航.md) | K1 开发板运行 Nav2，PC 运行 RViz；可选 Gazebo 仿真小车或实车 | 在 RViz 地图上选一个目的地 |
| [5.4.2 Isaac Sim 仿真导航](5.4.2-Isaac-Sim仿真导航.md) | GPU 服务器运行 Isaac Sim，容器运行 Isaac ROS 和 Nav2 | 在仿真地图上完成定位，再在 RViz 中选目的地 |
| [5.4.3 动态目标跟随](5.4.3-动态目标跟随.md) | 实车开发板运行相机、视觉节点和 Nav2，PC 运行 RViz | 相机检测人的位置，跟随节点持续更新目标 |
