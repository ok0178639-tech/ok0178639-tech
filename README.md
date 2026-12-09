<p align="center">
  <img src="assets/header.svg" alt="Robotics software, simulation and verification" width="100%" />
</p>

# Hi, I'm @ok0178639-tech

**机器人软件 · 移动导航 · 仿真与验证**  
Robotics software · Autonomous navigation · Simulation & verification

我围绕 ROS 2 构建机器人项目，关注从感知、规划到控制执行的完整流程。最近的实践包括移动机器人动态避障、传感器故障下的安全恢复，以及 Panda 机械臂抓取放置。

我重视工程结果能被复现和检查：除了演示，也保留测试用例、运行日志、原始状态和自动化验证脚本。

## 项目画面

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation">
        <img src="https://raw.githubusercontent.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/eb3af013b22cc21af09bc254da6c1cb553762e3f/evidence/gui/gazebo_dynamic_scene.png" alt="Gazebo 中的室内走廊、机器人与动态障碍仿真场景" width="100%" />
      </a>
      <br /><strong>Gazebo · 室内动态避障场景</strong><br />机器人、走廊与障碍物的仿真环境。
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation">
        <img src="https://raw.githubusercontent.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/eb3af013b22cc21af09bc254da6c1cb553762e3f/evidence/gui/rviz_navigation_lidar_path.png" alt="RViz 中的导航地图、激光观测、代价地图与规划路径" width="100%" />
      </a>
      <br /><strong>RViz · 导航与激光观测</strong><br />查看地图、代价地图和机器人规划路径。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7">
        <img src="assets/panda-start.png" alt="Panda 机械臂与书架、红色目标书本的初始仿真场景" width="100%" />
      </a>
      <br /><strong>Panda · 抓取前场景</strong><br />机械臂、书架与红色目标书本。
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7">
        <img src="assets/panda-placement.png" alt="Panda 抓取放置项目实际运行录像中的放置后场景" width="100%" />
      </a>
      <br /><strong>Panda · 放置后场景</strong><br />来自实际 Gazebo 运行录像的末尾画面。
    </td>
  </tr>
</table>

图片均来自项目实际运行界面。点击图片可进入对应仓库；完整结果与验证记录见项目文档。

## 我在做什么

- **移动机器人导航：** 基于 Nav2、TurtleBot3 和 Gazebo 搭建室内场景，处理动态障碍、路径规划与导航状态。
- **故障检测与恢复：** 围绕 LiDAR 数据中断、定位异常、安全停车与恢复导航设计仿真测试。
- **机械臂操作：** 使用 MoveIt 2、ros2_control 和 Panda，连接视觉观测、坐标变换、轨迹执行与物理放置验证。
- **工程验证：** 采集接触事件、动作返回值和仿真状态，通过 Python、Bash 和结构化数据检查结果。

## 代表项目

| 项目 | 主要内容 | 查看 |
| :--- | :--- | :--- |
| **室内动态避障仿真** | ROS 2 Jazzy + Nav2 + Gazebo；10组场景测试、接触传感器验证和可复现运行脚本 | [源码与说明](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation) · [结果报告](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/FINAL_REPORT_2026-10-28.md) |
| **Panda 书本抓取放置** | 视觉观测、MoveIt 2 规划、原生物理附着、轨迹执行与独立放置验证 | [源码与运行证据](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7) |
| **定位异常与安全恢复** | 定位健康监测、安全停车、故障注入、恢复导航与可复现仿真测试 | [源码与结果](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04) |
| **LiDAR 中断安全恢复** | 移动机器人传感器故障、安全恢复任务材料、参考结果与操作录像 | [项目材料](https://github.com/ok0178639-tech/ros2-nav2-lidar-safety-recovery-9) |
| **移动机器人团队项目** | 导航与安全恢复仿真基础模块；仓库保留成员 B 的交付材料 | [团队交付](https://github.com/ok0178639-tech/robot-evo-member-b) |

**近期实践：Panda 书本抓取放置。** 使用 ROS 2 Jazzy、MoveIt 2 和 Gazebo，打通检测、抓取、移动、释放和独立状态回读；保留干净构建与独立场景复跑记录。源码、提交材料与评测依赖现已公开，可从上表进入查看。

## 可以查看的结果

- **10/10 导航成功：** 动态避障项目的冻结仿真批次中，10组正式用例均返回成功，机器人与移动障碍物的接触记录均为0。[逐例数据](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/results/final_batch_20261028-104143/summary.json)
- **验证监测链路确实能发现碰撞：** 单独构造接触正对照，记录到2,099条接触样本，系统正确判定该用例失败。[原始结果](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/results/contact_sensor_positive_control/99_contact_sensor_positive_control_20261027-202613/result.json)
- **保留工程证据：** 项目包含构建与运行脚本、配置、机器可读结果，以及 Gazebo / RViz 可视化记录，方便复查和复现。

以上为指定场景下的仿真实验结果；动态避障批次采用已知初始位姿与 Gazebo 里程计定位。测试条件和结果解释见项目文档。

## 常用工具

| 方向 | 工具与技术 |
| :--- | :--- |
| 机器人框架 | ROS 2 Jazzy · Nav2 · MoveIt 2 · ros2_control · TF2 |
| 仿真与可视化 | Gazebo Harmonic · RViz2 · TurtleBot3 · Panda |
| 开发与自动化 | Python · C++ · Bash · PowerShell · Git · colcon |
| 环境与数据 | Ubuntu 24.04 · WSL2 · URDF / SDF / Xacro · YAML · JSON / CSV |

## 交流方向

欢迎围绕 **ROS 2 开发、移动机器人导航、机器人仿真、故障恢复和自动化验证** 交流，也愿意讨论相关项目合作与岗位机会。

可以通过公开项目的 Issues 联系我。
