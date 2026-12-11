<p align="center">
  <img src="assets/header.svg" alt="Robotics simulation and safety verification portfolio" width="100%" />
</p>

# Hi, I'm stella星

**机器人软件、仿真与安全验证**<br />
Robotics software · Simulation · Safety testing · Bounded policy improvement

你好，我是 **stella星**。我主要使用 ROS 2、Nav2、MoveIt 2 和 Gazebo，实践移动机器人导航、故障恢复与机械臂操作，并用运行记录、状态回读和可复现测试检查系统表现。

我目前关注：机器人运行异常如何被发现、动作何时应被限制，以及策略调整后如何验证、接受或回退。已有工作主要来自指定场景下的仿真与本地验证，尚不能据此证明实体机器人安全或工业功能安全能力。

*I build robotics simulations and reproducible engineering tests, with a focus on runtime checks, fault recovery and bounded policy improvement.*

## 近期项目：SafeNavLab

[**SafeNavLab：机器人 Agent 安全监督与受限改进原型**](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent)

将已有导航搜索、LiDAR 指令门和定位恢复接入 ROS 2 / Gazebo，研究：**恢复策略可以调整时，如何保持固定安全约束，并验证候选是否值得采用。**

- **运行监督：** 检查 LiDAR、代价地图、定位与控制指令的有效性；条件不满足时输出零速度指令。受限工具接口拒绝直接发速度、修改安全阈值或伪造可信状态等请求。
- **受限策略改进：** 根据源实验反馈，在三种重定位请求时机中调整提案分配；冻结后单独测试，安全阈值不进入搜索范围。
- **验收与回退：** 保留原始 ROS / 物理状态记录，回放安全门决策并按固定条件验收；候选未通过时保留原策略。

**当前结果：** 公开正式批次完成 10 次仿真任务，包括 4 次源实验和 6 次测试（3 组候选／对照），均返回任务成功。候选三次测试总耗时比固定混合对照慢约 **1.14%**，**未通过性能推广门槛，保留原策略**。原专家本就采用即时恢复，选回它不证明超过专家。修复前的完整失败批次及冻结代码也保留。

**适用边界：** 这是移动机器人单机仿真与受控应用接口原型。它没有实现通用 RSI、自主源代码重写或大模型任务 memory 修订，也未验证连续 24 小时运行、机械臂真机接入、任意代码隔离或工业安全认证。位姿连续性修复属于工程改进，不归因于参数搜索 Agent。

[实现与运行方法](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/README.md) · [结果与失败对照](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/RESULTS.md)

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

## 机器人项目与仓库

| 项目 | 主要内容与范围 | 查看 |
| :--- | :--- | :--- |
| **SafeNavLab** | ROS 2 / Gazebo 中的运行安全检查、受限恢复时机搜索、原始状态审计与候选回退；性能推广门槛未通过 | [源码与结果](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent) |
| **定位异常与安全恢复** | 定位健康监测、速度指令门、故障注入和恢复导航；指定仿真场景下的验证 | [源码与结果](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04) |
| **LiDAR 时间戳与导航安全门** | 扫描时间戳、代价地图新鲜度、指令拦截与恢复放行条件；受控仿真测试 | [项目材料](https://github.com/ok0178639-tech/ros2-nav2-lidar-safety-recovery-9) |
| **Panda 书本抓取放置** | 视觉观测、MoveIt 2 规划、轨迹执行、接触记录和放置状态检查；抓持使用仿真固定关节简化 | [源码与运行证据](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7) |
| **室内动态避障仿真** | ROS 2 Jazzy + Nav2 + Gazebo；固定批次场景、接触传感器检查与运行脚本 | [源码与说明](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation) · [结果报告](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/FINAL_REPORT_2026-10-28.md) |
| **二维导航恢复与移动操作系统（NavLab）** | 纯 Python 二维仿真、跨任务经验记录、有限参数候选筛选与回归验证；理想化观测和有限任务条件 | [源码与说明](https://github.com/ok0178639-tech/robot-evo-member-b) |
| **未知初始位姿导航** | 自动定位、导航及状态审计的仿真实践 | 私有项目存档，尚未公开 |

## 安全验证与改进方法

我将这部分工作定位为**有边界的工程验证与策略改进**，关注三个环节：

| 环节 | 已有实践与限制 |
| :--- | :--- |
| **运行检查与恢复** | 在仿真中检查观测、定位与指令条件，连接指令门和恢复状态机。发布停止指令与物理运动实际停止需要分别检查。 |
| **实验反馈与候选生成** | NavLab 在预设参数范围内筛选候选、保存和检索任务经验；SafeNavLab 调整有限恢复时机的提案分布。各项目的搜索变量和验收条件分别定义。 |
| **证据、验收与回退** | 记录配置与版本，区分源实验和测试，回读执行结果、保留未通过候选及失败记录；不把任务成功或日志中的成功字段直接等同于安全通过。 |

我关注递归自我改进（RSI），但目前搜索范围、反馈规则和评测门槛仍由开发者定义，尚未证明系统能自主改进这些改进机制本身。NavLab 既有结果对记忆模块额外收益的证据有限，不能将整体效果全部归因于 memory；SafeNavLab 的安全阈值则明确排除在搜索域之外。

这里的独立回读与审计指和执行逻辑分开的本地检查，不代表第三方认证。

[NavLab 早期机制与证据对应说明](docs/self-improvement.md) · [NavLab v2 结果与限制](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/NAVLAB_V2_RESULTS.md)

## 可复查的仿真记录

- **SafeNavLab：** 正式批次任务完成记录、安全门回放和未通过推广门槛的结论，以及修复前的失败对照。[结果与复核入口](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/RESULTS.md)
- **定位恢复：** 公开批次覆盖正常导航、错误初始位姿、LiDAR 短暂中断和机器人位移，共 4 个场景。[测试条件与结果](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04/blob/main/docs/RESULTS.md)
- **Panda 操作：** 两轮本地运行保留执行、释放后状态回读及检查记录。[检查汇总](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7/blob/main/submission/PACKAGED_VERIFICATION.json)
- **动态避障与接触检查：** 冻结批次保留 10 组正式用例结果；另有故意接触的正对照，用于检查监测链路是否能记录碰撞。[正式批次](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/results/final_batch_20261028-104143/summary.json) · [接触正对照](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/results/contact_sensor_positive_control/99_contact_sensor_positive_control_20261027-202613/result.json)

以上是指定场景、配置和传感能力下的仿真结果；动态避障批次采用已知初始位姿与 Gazebo 里程计定位。未观测到违规不等于能排除所有风险，具体条件以各仓库记录为准。

## 其他实践

- [**公开经济数据与人道物流任务设计**](https://github.com/ok0178639-tech/world-bank-ros2-humanitarian-logistics)：整理世界银行公开指标，定义情景、需求映射和机器人任务约束；当前公开内容为数据与任务规范。
- [**Moonveil（月影塔罗）**](https://github.com/ok0178639-tech/moonveil-tarot)：手机端交互、中文内容组织、应用交付包与 Render 部署配置。

## 常用工具

| 方向 | 工具与技术 |
| :--- | :--- |
| 机器人框架 | ROS 2 Jazzy · Nav2 · MoveIt 2 · ros2_control · TF2 |
| 仿真与可视化 | Gazebo Harmonic · RViz2 · TurtleBot3 · Panda |
| 开发与自动化 | Python · C++ · Bash · PowerShell · Git · colcon |
| 环境与数据 | Ubuntu 24.04 · WSL2 · URDF / SDF / Xacro · YAML · JSON / CSV |

欢迎围绕**机器人软件、仿真测试、运行安全检查和受限策略改进**交流。可以通过公开项目的 Issues 联系我。
