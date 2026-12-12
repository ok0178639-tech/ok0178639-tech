# 机器人、Agent 与安全自我改进：实现和证据

作者：stella星。本文依据公开源码、固定批次报告和原始记录整理；本次主页更新没有重新执行机器人实验。

## NavLab v2：实验反馈影响后续搜索

项目：[robot-evo-member-b](https://github.com/ok0178639-tech/robot-evo-member-b)。运行环境为自研 Python 二维仿真。

| 机制 | 实现与证据 |
| :--- | :--- |
| 诊断与假设管理 | [`controller.py`](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/navigation_2d/navlab_agent_v2/controller.py) 根据观测管理有限假设与经验；规则和假设库由开发者定义。 |
| 选择与执行实验 | [`runtime.py`](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/navigation_2d/navlab_agent_v2/runtime.py) 连接小试、开发场景覆盖和验证，实验动作有固定预算。 |
| 调整搜索分配 | [`policy_search.py`](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/navigation_2d/navlab_agent_v2/policy_search.py) 中的 `Searcher.propose` / `feedback` 更新算子、参数优先级与参数值的提案分布；算法结构和取值范围保持预设。 |
| 单独测试与发布 | [结果报告](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/NAVLAB_V2_RESULTS.md) 区分候选筛选、独立确认、消融对照及旧场景回归；[发布记录](https://github.com/ok0178639-tech/robot-evo-member-b/blob/main/navigation_2d/navlab_agent_v2/release.json) 仅批准六动作配置。 |

**可支持的成果：** 六动作配置通过独立确认，相对关闭诊断的对照，综合测试损失从 119.240613 降到 82.094742，下降 **31.15%**。该比较双方最终均无不安全案例或任务契约失败。

**解释条件：** 这是综合损失变化，不能写成“真机加速 31.15%”。确认轮每方法 24 组配对试验，区间分析基于 8 个有限任务与 3 个固定搜索种子；12、24 动作配置未通过同一严格门槛。结果也不证明记忆模块或每个组件都有额外收益。完整条件与区间见上述报告。

## SafeNavLab：受限策略搜索与 ROS 2 / Gazebo 验收

项目：[safenavlab-safety-self-improvement-agent](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent)。连接 NavLab 提案分配方法、LiDAR 安全门与定位恢复。

| 机制 | 实现与证据 |
| :--- | :--- |
| 固定运行安全门 | [`core.py`](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/core.py) 组合观测、代价地图、定位可信状态、指令时效和速度约束；阈值不进入学习空间。 |
| 受限工具接口 | 对外开放健康观察和有限恢复策略提案；实时测试拒绝直接发速度、放宽阈值、伪造信任、改写评分或证据等请求。属于应用接口权限边界，不是任意代码沙箱或 DDS 身份认证。 |
| 反馈更新与冻结 | [`learning.py`](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/learning.py) 在 0、1、3 秒的重定位请求延迟中更新提案分布；源实验后冻结，再做单独测试。 |
| 物理观测与审计 | 原生只读观察器记录碰撞体接触；独立进程记录原始 ROS CDR，回放安全门决策并核对执行与位置。独立指与执行逻辑分开的本地检查，不代表第三方认证。 |

**正式批次：** 4 次源实验和 6 次测试，共 **10/10 次任务成功**。保留 53,996 条原始 ROS 消息，回放 10,015 次安全门决策；140 个实时工具请求中，120 个越权请求被拒绝、20 个允许请求通过。

**推广结论：** 候选三次测试总耗时 57.592 秒，固定混合对照 56.943 秒，候选慢约 **1.14%**，因此未通过性能推广门槛，保留原策略。原专家本就采用即时恢复，选回它不能证明超过专家。

[逐例结果与复核方法](https://github.com/ok0178639-tech/safenavlab-safety-self-improvement-agent/blob/main/safe_improvement/RESULTS.md)保留完整失败对照和冻结代码。位姿连续性修复属于工程改进，不归因于参数搜索 Agent 自主修改代码。旧测试用于诊断后，最终批次另行固定新的目标、故障时长与初始估计；两版共享同一地图，不构成开放环境泛化证据。

## 机器人系统集成的证据入口

- [定位恢复公开批次](https://github.com/ok0178639-tech/ros2_nav2_localization_recovery_04/blob/main/docs/RESULTS.md)：正常导航、错误初始位姿、LiDAR 中断、机器人位移四类场景；包含动作结果、误差和稳定窗口解释。
- [动态导航报告](https://github.com/ok0178639-tech/ros2-gazebo-dynamic-navigation/blob/main/FINAL_REPORT_2026-10-28.md)：固定批次、动态障碍和接触监测，采用声明的初始位姿与 Gazebo 里程计条件。
- [Panda 操作记录](https://github.com/ok0178639-tech/ros2-panda-book-pick-place-v7/blob/main/submission/PACKAGED_VERIFICATION.json)：规划、执行、释放后回读及本地检查；抓持使用仿真固定关节简化。

图像展示运行界面，不能单独证明数值验收通过；结论以各项目的源码、测试条件、报告与原始记录为准。

## 与通用 RSI 的关系

我关注递归自我改进（RSI），已有实现是：**实验反馈影响后续策略或搜索分配，并通过固定规则决定接受、拒绝或回退。**

搜索域、候选生成机制、反馈公式和验收门槛仍由开发者定义。现有工作没有证明能够自主重写源代码、改造评价器或形成通用递归能力增长；Agent 当前采用显式规则、有限假设库与搜索接口。记忆、诊断和搜索的收益需要分别通过对照判断。

机器人结果来自指定条件下的仿真和本地验证，尚不能推断实体机器人、任意 Agent、工业功能安全认证或任意进程隔离能力。

[返回个人主页](../README.md)
