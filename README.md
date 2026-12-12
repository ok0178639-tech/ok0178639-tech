<p align="center">
  <img src="assets/header.svg" alt="Robotics, Agents and Safe Self-Improvement" width="100%" />
</p>

# 你好，我是 stella星

**机器人软件 · 实验研究 Agent · 安全自我改进研究**

我使用 **ROS 2、Nav2、MoveIt 2 和 Gazebo** 构建机器人导航与机械臂仿真，也开发根据实验反馈调整搜索策略的 Agent。我关注系统能否实际运行、改动能否被验证，以及候选失败时如何保留原策略。

*I build robotics simulations and experiment-driven agents, with reproducible evaluation and fixed safety constraints.*

[代表项目](#代表项目) · [运行画面](#运行画面) · [技术栈](#技术栈) · [实现与证据说明](docs/self-improvement.md) · [两页项目报告](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/output/pdf/SafeNavLab_Project_Report.pdf)

| 机器人 | Agent | 安全自我改进 |
| :--- | :--- | :--- |
| 导航、故障恢复、机械臂规划与执行、状态回读 | 问题诊断、假设管理、实验选择、反馈驱动的搜索分配 | 固定约束、单独测试、原始证据审计、候选验收与回退 |

## 代表项目

### 1. SafeNavLab：让策略改进接受安全约束与独立验收

将 NavLab 搜索、LiDAR 安全门和定位恢复接入 **ROS 2 / Gazebo**：检查传感器、定位和指令状态，拦截越权工具请求，并根据源实验反馈调整恢复时机的提案分布。

- **已运行：** 正式批次 **10/10 次任务成功**，包含 4 次源实验与 6 次测试；**120 个实时越权请求被拒绝**。
- **可复查：** 保留原始 ROS / 物理状态、动作结果和安全门回放，也保留修复前的完整失败批次。
- **验收结论：** 候选测试总耗时比固定混合对照慢约 **1.14%**，未通过性能推广门槛，保留原策略。

[项目与源码](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent) · [结果与失败对照](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/RESULTS.md)

### 2. NavLab v2：根据实验反馈改进搜索分配的 Agent

在自研 **Python 二维仿真**中，连接问题诊断、候选策略、实验选择和反馈更新。Agent 在预设搜索域内调整搜索算子、参数优先级与提案分布，冻结后接受单独测试。

- **已验证：** 六动作配置通过候选筛选与独立确认；确认轮相对“关闭诊断”对照，**综合测试损失降低 31.15%**。
- **结果范围：** 该数字是有限二维模型与六动作预算下的综合损失变化；12、24 动作配置未通过同一严格门槛。

[项目与运行方法](https://github.com/ok0178639-tech/robot-evo-member-b) · [对照结果与限制](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/NAVLAB_V2_RESULTS.md)

### 3. 机器人系统集成：导航、恢复与 Panda 操作

| 项目 | 已完成的工作 | 查看 |
| :--- | :--- | :--- |
| **定位异常与安全恢复** | 定位健康监测、故障注入、停止与恢复导航；公开批次覆盖 4 类场景 | [源码与实测](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04/blob/main/docs/RESULTS.md) |
| **LiDAR 导航安全门** | 时间戳回退、新鲜度与代价地图检查，异常指令拦截和恢复放行条件 | [项目材料](https://github.com/ok0178639-tech/ros2-nav2-lidar-safety-recovery-9) |
| **室内动态避障** | Nav2 / Gazebo 导航、动态障碍、接触监测与可复现运行脚本 | [源码与报告](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation) |
| **Panda 书本抓取放置** | 视觉观测、MoveIt 2 规划、轨迹执行与放置状态回读；抓持使用仿真固定关节简化 | [源码与运行证据](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7) |

## 运行画面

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

## 技术栈

**机器人：** ROS 2 Jazzy · Nav2 · MoveIt 2 · ros2_control · TF2<br />
**仿真与开发：** Gazebo Harmonic · RViz2 · Python · C++ · Bash · PowerShell · Git · colcon<br />
**环境与数据：** Ubuntu 24.04 · WSL2 · URDF / SDF / Xacro · YAML · JSON / CSV

## 研究范围与交流

我关注安全约束下的自我改进与 RSI。已有成果属于**有边界的策略与搜索分配改进**：搜索域、反馈和验收规则由开发者定义；结果来自指定条件下的仿真与本地检查。完整的实现范围、未通过结果及其与通用 RSI 的区别，见[证据说明](docs/self-improvement.md)。

欢迎围绕**机器人软件、Agent 实验与评测、仿真验证和安全自我改进**交流，可通过公开项目的 Issues 联系我。

<details>
<summary>其他作品：数据与任务设计、交互式应用</summary>

- [公开经济数据与人道物流任务设计](https://github.com/ok0178639-tech/world-bank-ros2-humanitarian-logistics)：公开指标整理、情景与需求映射、机器人任务约束；公开交付为数据与任务规范。
- [Moonveil · 月影塔罗](https://github.com/ok0178639-tech/moonveil-tarot)：手机端交互、中文内容组织与 Render 部署配置。

</details>
