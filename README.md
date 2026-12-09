<p align="center">
  <img src="assets/header.svg" alt="Robotics, simulation, data and web application portfolio" width="100%" />
</p>

# Hi, I'm stella星

**机器人软件与工程验证｜数据分析与应用开发**<br />
Robotics · Simulation & verification · Data-informed tasks · Web applications

你好，我是 **stella星**。我的项目以机器人软件和仿真验证为主，也涉及公开数据分析、跨领域任务设计和交互式网页应用。我喜欢把一个想法整理成明确的目标、可运行的程序和可以检查的交付结果。

在机器人方向，我使用 ROS 2、Nav2、MoveIt 2 和 Gazebo，实践室内动态避障、未知初始位姿下的导航、定位与 LiDAR 故障恢复，以及 Panda 机械臂抓取放置。我关注感知、坐标变换、规划、控制和状态验证如何真正连接起来，也开发了面向团队集成的纯 Python 二维导航与移动操作系统。

在机器人之外，我尝试把世界银行公开经济指标、情景分析与物流需求规则结合，设计带安全约束的仿真任务；也制作了 **Moonveil（月影塔罗）** 网页应用，实践手机端交互、中文内容组织和 Render 部署。无论是机器人还是网页，我都重视运行环境、使用说明和交付材料，让项目便于理解、使用和复查。

*I build ROS 2 robotics simulations and reproducible engineering tests, and explore data-informed task design and interactive web applications.*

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

## 我的实践方向

- **机器人系统集成：** 移动机器人导航、机械臂操作，以及感知、TF、规划和控制接口的连接。
- **可靠性与工程验证：** 故障注入、安全停车、恢复策略、接触监测、独立状态回读和可复现测试。
- **数据与任务建模：** 整理公开数据、定义指标与情景，把数据转化为需求映射、约束和验收规则。
- **交互应用与交付：** 网页交互、内容组织、部署配置，以及代码、文档、录像和结构化结果的整理。

## 项目与仓库

| 项目 | 主要内容 | 查看 |
| :--- | :--- | :--- |
| **室内动态避障仿真** | ROS 2 Jazzy + Nav2 + Gazebo；10组场景测试、接触传感器验证和可复现运行脚本 | [源码与说明](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation) · [结果报告](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/FINAL_REPORT_2026-10-28.md) |
| **Panda 书本抓取放置** | 视觉观测、MoveIt 2 规划、原生物理附着、轨迹执行与独立放置验证 | [源码与运行证据](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7) |
| **定位异常与安全恢复** | 定位健康监测、安全停车、故障注入、恢复导航与可复现仿真测试 | [源码与结果](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04) |
| **LiDAR 中断安全恢复** | 移动机器人传感器故障、安全恢复任务材料、参考结果与操作录像 | [项目材料](https://github.com/ok0178639-tech/ros2-nav2-lidar-safety-recovery-9) |
| **未知初始位姿导航** | 自动定位、基于观测的地图评估、Nav2 导航，以及接触监测与独立观测审计 | 私有项目存档，尚未公开 |
| **二维导航恢复与移动操作系统** | stella星开发的纯 Python 二维仿真：A* / Dijkstra、目标识别、搬运放置、故障恢复与自动评测，可供团队集成 | [源码交付包与说明](https://github.com/ok0178639-tech/robot-evo-member-b) |
| **公开经济数据与人道物流任务设计** | 基于世界银行公开指标，组织6国、4项指标、2000—2023年数据；定义情景、需求映射与机器人安全约束。当前公开内容为任务材料与规范 | [数据与任务规范](https://github.com/ok0178639-tech/world-bank-ros2-humanitarian-logistics) |
| **Moonveil · 月影塔罗** | 手机端抽牌、翻牌与中文解读；包含应用交付包、Render 部署配置与使用说明 | [应用与部署](https://github.com/ok0178639-tech/moonveil-tarot) |

本主页的介绍、项目图片和展示资源保存在 [个人主页仓库](https://github.com/ok0178639-tech/ok0178639-tech)。

## 可以查看的结果

- **10/10 导航成功：** 动态避障项目的冻结仿真批次中，10组正式用例均返回成功，机器人与移动障碍物的接触记录均为0。[逐例数据](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/results/final_batch_20261028-104143/summary.json)
- **4/4 定位恢复场景通过：** 覆盖正常导航、错误初始位姿、LiDAR 短暂中断和机器人位移；公开批次均完成导航，且未记录到定位不可信期间的运动样本。[结果与测试条件](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04/blob/main/docs/RESULTS.md)
- **Panda 操作保留两轮运行证据：** 抓取、搬运、释放后独立回读，以及干净构建和独立场景复跑，均保留原始记录与本地检查结果。[检查汇总](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7/blob/main/submission/PACKAGED_VERIFICATION.json)
- **验证监测链路确实能发现碰撞：** 单独构造接触正对照，记录到2,099条接触样本，系统正确判定该用例失败。[原始结果](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/results/contact_sensor_positive_control/99_contact_sensor_positive_control_20261027-202613/result.json)
- **保留工程证据：** 项目包含构建与运行脚本、配置、机器可读结果，以及 Gazebo / RViz 可视化记录，方便复查和复现。

上述机器人结果来自指定场景下的仿真实验与本地验证；动态避障批次采用已知初始位姿与 Gazebo 里程计定位。测试条件和结果解释见各项目文档。

## 常用工具

| 方向 | 工具与技术 |
| :--- | :--- |
| 机器人框架 | ROS 2 Jazzy · Nav2 · MoveIt 2 · ros2_control · TF2 |
| 仿真与可视化 | Gazebo Harmonic · RViz2 · TurtleBot3 · Panda |
| 开发与自动化 | Python · C++ · Bash · PowerShell · Git · colcon |
| 环境与数据 | Ubuntu 24.04 · WSL2 · URDF / SDF / Xacro · YAML · JSON / CSV |
| 数据与应用实践 | 公开指标整理 · 情景与需求映射 · 网页交互 · Render 部署 |

## 交流方向

欢迎围绕 **机器人软件开发、导航与操作、仿真测试、数据应用和网页产品** 交流，也愿意讨论相关项目合作与岗位机会。

可以通过公开项目的 Issues 联系我。
