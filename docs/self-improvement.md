# 自我改进相关实现与证据

作者：stella星。

本页对应 [二维导航恢复与移动操作项目](https://github.com/ok0178639-tech/robot-evo-member-b)。下载该仓库的项目 ZIP 后，以下路径均相对于包内的 `navigation_2d/`。说明依据已有源码和存档记录，本次主页更新没有重新执行实验。

| 内容 | 实现位置 | 存档记录与边界 |
| :--- | :--- | :--- |
| 安全参数经验迁移 | `experience.py` 的 `learn` 与 `load` | 在任务成功、存在行人观测且没有碰撞时保存安全半径建议；建议受固定取值范围限制。 |
| 多类任务记忆 | `innovation.py` 的 `learn_memory` 与 `advise` | 保存地图特征、缺失扫描、恢复动作和任务结果，并转换为后续任务的有限策略建议。`results/evaluation/innovations/memory_comparison.json` 记录有无经验时的行为差异；该对照本身不证明整体能力持续增长。 |
| 候选策略搜索 | `pressure_iterations.py` | 使用预定义参数生成器，对训练场和不同种子、地图方向的留出场分别检查，记录候选是否满足安全约束及改进门槛。搜索方法和评价规则由开发者预设。 |
| 困难场景生成 | `advanced_suite.py` 及 `results/evaluation/innovations/difficulty_generation.json` | 根据历史失败和预设规则生成扰动场景。属于受约束的测试生成，不是开放式自主研究。 |
| 技能增量与回归 | `innovation.py` 的 `SkillRegistry`，`advanced_suite.py` | 开发者注册额外的状态检查技能，四个旧任务的回归记录在 `results/evaluation/innovations/skill_regression.json`。没有把手工注册表述为系统自主发明技能。 |
| 策略启用与回滚 | `advanced_suite.py` 的 `policy_gates` | `results/evaluation/innovations/policy_release.json` 保存了候选通过后启用，以及另一候选失败后保留旧策略的检查记录。 |

更完整的功能与结果索引见项目包内 `INNOVATIONS.md`。候选次数、通过数和保留数分别记录；参数搜索得到的获选配置不等于一个经过统一验证的全局策略。

## 目前可以支持的表述

项目实现了有限模型内的经验复用、自动候选策略筛选和回归检查，可以用于探索机器人策略的自我改进。这里没有以“训练了大模型”或“改写了自身源代码”作为现有成果。

## 与递归自我改进的区别

目前没有证据表明系统会自主修改候选生成、搜索或评价方法，并利用改进后的方法更有效地完成下一轮改进。因此，主页使用“经验驱动的、有边界的策略改进”，不把现有实现称为已验证的严格 RSI。

这些机制运行于自研二维仿真。定位与抓取适用范围、场景假设和物理简化应以项目说明为准，不能直接推断真实机器人或通用智能体上的效果。
