# Task 01 | When Does a Robot Truly Succeed?

# 当机器人说“完成”时，它真的成功了吗？

**Date:** December 14, 2026  
**Course:** Datawhale · Agentic Robotics  
**Platform:** Windows / MuJoCo / SO-101

---

## 1. Research Question | 研究问题

> Does successful execution necessarily imply task success?

当机器人执行完所有预设动作时，是否意味着它真正完成了任务？

本次实验通过 SO-101 机械臂叠放积木的仿真实验，
探索执行结果与实际任务目标之间的差异，
并学习如何利用独立评分器与执行记录分析失败原因。
Separation of Execution and Evaluation

## 2. Experimental Setup | 实验环境

| Component | Version |
|---|---|
| OS | Windows |
| Python | 3.12.14 |
| MuJoCo | 3.8.1 |
| NumPy | 2.5.5 |
| JupyterLab | 4.6.7 |
| Robot | SO-101 |

### Environment Setup Notes

最初尝试使用 AMD 云平台时遇到了 403 错误，
因此决定在 Windows 本地搭建仿真环境。

由于电脑中安装了多个 Python 版本，
我使用 Python 3.12 创建独立虚拟环境，
安装仿真依赖，下载机械臂模型，
最终成功运行了第一次机器人仿真实验。

## 3. Core Concepts | 核心概念

- **Harness** — 连接决策方与机器人本体的程序和规则。
- **Grader** — 根据实际环境状态独立评估任务是否成功。
- **Execution Trace** — 记录执行过程中的动作、参数、返回值与观测。
- **Baseline** — 用于衡量后续改进效果的参照结果。
- **Seed** — 用于控制实验初始布局的随机种子。

## 4. Experiment | 对照实验

The objective is to stack a red block on top of a green block.

实验目标是控制机械臂将红色积木稳定地放置在绿色积木上。

保持机械臂和控制脚本不变，仅改变随机种子。

| Seed 1 — Success | Seed 51 — Failure |
|:---:|:---:|
| ![Success](./seed_1.gif) | ![Failure](./seed_51.gif) |
| 成功叠放 | 叠放失败 |

### Independent Evaluation

| Seed | Script Output | Grader Result |
|---|---|---|
| 1 | Completed | Success |
| 51 | Completed | Failure |

Both executions reported completion, but only one
satisfied the task requirements.

两次实验均打印“完成”，但只有一次真正满足任务要求。

## 5. Failure Analysis | 失败原因分析

### Execution Trace — Seed 51

| Step | Action | Green Offset | Red Height |
|---|---|---:|---:|
| 1 | set_gripper | 0.0 mm | 15.9 mm |
| 2 | move_gripper | 0.0 mm | 15.9 mm |
| 3 | move_gripper | 2.2 mm | 15.9 mm |
| 4 | set_gripper | 20.8 mm | 16.9 mm |
| 5 | move_gripper | 20.8 mm | 65.0 mm |
| 6 | move_gripper | 20.8 mm | 65.0 mm |
| 7 | move_gripper | 20.8 mm | 50.9 mm |
| 8 | set_gripper | 20.8 mm | 15.9 mm |
| 9 | move_gripper | 20.8 mm | 15.9 mm |
| 10 | rest | 20.8 mm | 15.9 mm |

### Key Findings

- 第3步：夹爪下降时碰到绿色积木，使其偏移2.2 mm。
- 第4步：绿色积木偏移扩大至20.8 mm。
- 第5步：红色积木被成功抓起。
- 第8步：机械臂在原定位置释放红色积木，导致叠放失败。

通过观察返回值，我发现第3步的移动误差达到9 mm，
而其他几次移动误差仅为0.1 mm。

这意味着系统在任务失败之前就已经产生了异常信号，
但原始脚本没有利用这些反馈调整后续行为。

### Why did the script report completion?

程序按照预设顺序执行了全部10个动作，
随后直接打印“完成”，没有检查最终的积木状态。

因此，执行流程的结束并不能保证任务目标已经达成。

> Execution completion does not guarantee task success.

## 6. Baseline Evaluation | 评分基线

20 simulation trials were conducted using seeds 40–59.

| Metric | Result |
|---|---:|
| Total Trials | 20 |
| Reported Completion | 20 |
| Actual Successes | 19 |
| Failures | 1 |
| Completion Rate | 100% |
| Actual Success Rate | 95% |
| Disagreement Rate | 5% |

The only inconsistent result occurred at Seed 51.

在这组测试条件下，原始程序的实际成功率为95%，
该结果可以作为后续改进实验的比较基线。

## 7. Personal Insights | 我的独立思考

### 7.1 Feedback-based Replanning

如果由我设计这个系统，当机械臂出现异常移动误差时，
我会让它先暂停后续动作，重新观察周围环境，
重新评估任务状态，并计算新的目标距离和位置。

My proposed workflow:

1. Detect abnormal execution feedback.
2. Pause subsequent actions.
3. Re-observe the environment.
4. Re-evaluate the task state.
5. Recalculate the target position.
6. Replan and verify the result.

我认为，获取反馈只是第一步，
系统还需要具备利用反馈改变自身行为的能力。

Harness 的设计应当关注任务目标是否真正达成，
并具备发现异常、调整策略和验证结果的能力。

### 7.2 Motion Prediction for Moving Targets

如果目标物体在传送带上持续移动，
仅仅重新观察当前位置可能仍然不够，
因为观察、计算和机械臂运动都需要时间。

我想到可以利用位移、速度与时间之间的关系，
预测机械臂到达时物体所在的位置。

For constant-velocity motion:

$$
x(t)=x_0+vt
$$

Where:

- $x_0$ — Initial position
- $v$ — Target velocity
- $t$ — Time until interception
- $x(t)$ — Predicted target position

例如，目标初始位置为20 cm，
移动速度为5 cm/s，预计2秒后完成抓取，
则预测目标位置为30 cm。

This is a proposed approach that requires further
experimental validation.

以上属于个人提出的改进思路，尚未进行实验验证。

## 8. Future Work | 后续探索

- Implement feedback-based replanning.
- Investigate dynamic target prediction.
- Compare success rates before and after modification.
- Explore how intelligent agents adapt to environmental changes.

## 9. References | 参考资料

- [Datawhale Agentic Robotics](https://github.com/datawhalechina/agentic-robotics)
- [Online Textbook](https://datawhalechina.github.io/agentic-robotics/)
- [Chapter 1 — Introduction](https://datawhalechina.github.io/agentic-robotics/theory/chapter-01.html)
- [Experiment 1](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-01.html)
- [Task01 Notebook](https://github.com/datawhalechina/agentic-robotics/blob/main/team-learning/01-harness-so101/task01.ipynb)

---

*Experiments reproduced locally using Datawhale's
simulation framework. Personal analysis and proposed
improvements are documented separately.
AI assistance was used for learning and report editing.*

*Course-derived materials are shared under CC BY-NC-SA 4.0.*
