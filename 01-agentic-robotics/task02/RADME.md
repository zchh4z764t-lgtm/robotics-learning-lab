# Task 02 | A Valid Command Can Still Fail

# 一条合法的指令，为什么仍然可能失败？

**Course:** Datawhale · Agentic Robotics  
**Topic:** Capability Interfaces & Entry Gating  
**Platform:** Windows / MuJoCo / SO-101

---

## 1. Research Question | 研究问题

> Can we prevent execution errors before a robot starts moving?

我们能否在机器人开始执行动作之前，
提前识别并拦截不合理的指令？

在 Task01 中，我发现机器人即使执行完全部动作，
也可能没有真正完成任务。

本次实验进一步研究如何通过工具调用契约和入口门控，
减少不合理调用带来的执行风险。

---

## 2. Core Concepts | 核心概念

| Concept | Definition |
|---|---|
| Harness | 连接决策系统与机器人本体的执行框架 |
| Tool Contract | 规定工具的参数、单位、范围和执行前提 |
| Gating | 在执行前检查调用是否符合要求 |
| Precondition | 执行动作之前必须满足的条件 |
| Accepted | 调用是否被受理 |
| Reached | 是否到达指定目标位置 |

### Accepted ≠ Reached

This is similar to the key insight from Task01:
Completed ≠ Success.

这与第一课的核心结论相似。
指令被受理并不意味着机械臂能够到达目标位置，
正如执行结束并不意味着任务成功。

A command can be accepted without reaching its target.

指令被受理并不意味着机械臂能够到达目标位置。

---

## 3. Tool Contracts | 工具调用契约

### 3.1 move_gripper

移动夹爪至指定位置。

| Parameter | Description | Unit | Valid Range |
|---|---|---|---|
| x | X轴坐标 | m | 0.05 ~ 0.30 |
| y | Y轴坐标 | m | -0.25 ~ 0.25 |
| z | 垂直高度 | m | 0.01 ~ 0.10 |
| yaw | 夹爪闭合方向与X轴夹角（选填） | rad | -3.1416 ~ 3.1416 |

**Preconditions**

- 目标位置必须在机械臂可达范围内。
- 当夹爪张开宽度小于0.05米时，
  目标高度不得低于0.04米。

### 3.2 set_gripper

控制夹爪的张开与闭合。

| Parameter | Type | Allowed Values |
|---|---|---|
| state | String | open / close |

无额外执行前提。

---

## 4. Entry Gating | 入口门控机制

The Harness validates tool calls before execution.

入口门控依次进行以下四项检查：

1. Tool Name Validation — 工具名称检查（此工具是否存在？）
2. Argument Structure Validation — 参数结构检查（参数是否漏填，多填参数？）
3. Parameter Range Validation — 参数取值检查（参数值是否越界？）
4. Precondition Validation — 执行前提检查（是否允许执行？）

只有全部检查通过后，工具调用才会进入执行阶段。

![Four-stage Gating](./gate-checks.svg)

*Figure 1. Four-stage entry gating mechanism.*

*Source: Datawhale Agentic Robotics, Experiment 2.*

---

## 5. Experiments | 对照实验

![Collision Analysis](./silent-collisions.svg)

*Figure 2. Two examples of invalid tool calls.*

*Source: Datawhale Agentic Robotics, Experiment 2.*

### Case 3 — Invalid Parameter

参数越界实验。

- Initial gripper state: Open
- Target height: 0 mm
- Minimum allowed height: 10 mm

调用参数：

    move_gripper(x=0.1447, y=-0.095, z=0.0, yaw=1.5731)

![Case 3 Simulation](./case_3_gating_off.gif)

*Figure 3. Gripper collision caused by an invalid target height.*

*Simulation reproduced locally.*

| Metric | Gating OFF | Gating ON |
|---|---|---|
| Accepted | True | False |
| Simulation Time | 2.29 → 3.14 s | 2.29 → 2.29 s |
| Gripper Movement | 53 mm | 0 mm |
| Peak Contact Force | 73 N | 0 N |
| Red Block Displacement | 0 mm | 0 mm |
| Result | Collision | Rejected |

**Analysis**

未启用门控时，机械臂接受了超出参数范围的指令，
夹爪下降并压到桌垫，压力峰值达到73 N。

启用门控后，由于目标高度低于允许的最小值，
该调用在参数取值检查阶段被拒绝。

### Case 6 — Precondition Violation

执行前提不满足实验。

- Initial gripper state: Closed
- Target height: 12 mm
- Minimum height for a closed gripper: 40 mm

调用参数：

    move_gripper(x=0.1447, y=-0.095, z=0.012, yaw=1.5731)
![Gating Comparison](./opening-gate.gif)

*Figure 4. Comparison between disabled and enabled entry gating.*

*Source: Datawhale Agentic Robotics, Experiment 2.*


| Metric | Gating OFF | Gating ON |
|---|---|---|
| Accepted | True | False |
| Simulation Time | 2.29 → 3.02 s | 2.29 → 2.29 s |
| Gripper Movement | 33 mm | 0 mm |
| Peak Contact Force on Mat | 0 N | 0 N |
| Red Block Displacement | 10 mm | 0 mm |
| Result | Block Displaced | Rejected |

**Analysis**

目标高度12 mm符合工具的参数范围，
但当前夹爪处于闭合状态，最低允许高度为40 mm。

关闭门控时，机械臂执行了下降动作，
导致红色积木被推偏10 mm。

开启门控后，该调用在执行前提检查阶段被拒绝。

---

## 6. Evidence of Rejection | 如何确认动作未执行

Three observations support the conclusion that
the rejected actions were never executed.

1. accepted = False，调用未被受理。
2. 仿真时间保持在2.29 s，没有推进。
3. 夹爪移动距离和积木位移均为0 mm。

以上三项证据共同表明，
入口门控在动作执行之前成功拦截了违规指令。

---

## 7. Additional Experiment | 误拦测试

为了检查门控是否会错误拒绝正常调用，
使用随机种子0至9运行10个仿真实验。

| Metric | Result |
|---|---:|
| Simulation Trials | 10 |
| Total Tool Calls | 120 |
| Rejected Calls | 0 |
| Successful Trials | 10 |
| Failed Trials | 0 |
| Observed Success Rate | 100% |
| Observed False Rejection Rate | 0% |

在本组实验中，120次工具调用均未被拒绝，
10个回合全部通过独立评分。

该结果仅适用于本次测试样本，
仍需要更多实验验证门控在其他场景下的可靠性。

---

## 8. Personal Insights | 我的独立思考

### 8.1 Valid Parameters vs. Valid Actions

我发现，即使指令参数本身合法，
也可能因为机器人当前状态不满足执行前提而产生错误。

因此，入口门控需要同时考虑调用参数与当前状态。

### 8.2 Can Gating Prevent the Failure in Task01?

回顾Task01中的Seed 51实验，
机械臂在抓取过程中将绿色积木碰偏20.8 mm，
最终导致叠放失败。

起初，我认为加入入口门控后，
机器人就可以检测到绿色积木的位置变化，
从而避免这次失败。

但进一步分析后，我意识到，
原始调用的参数与执行前提均符合要求。
绿色积木的位置变化发生在动作执行过程中。

**入口门控只在动作执行前检查调用，
无法持续监控执行过程。**

即使一条指令完全合法，
它在实际执行过程中仍然可能产生意外结果。

This highlights the importance of runtime monitoring,
environmental feedback, and dynamic replanning.

### 8.3 From Gating to Closed-loop Control

一个更加完善的系统还需要具备以下能力：

- Monitoring — 监控执行过程
- Re-observation — 重新观察环境
- Replanning — 根据反馈重新规划
- Recovery — 异常恢复

---

## 9. Key Takeaways | 学习总结

| Task | Key Insight |
|---|---|
| Task01 | Execution Completion ≠ Task Success |
| Task02 | Command Acceptance ≠ Target Achievement |

Task01让我认识到执行与评估分离的重要性。

Task02让我进一步理解，
一个可靠的智能体还需要在执行前检查调用，
并在执行过程中根据环境变化及时调整行为，

这次实验让我联想到平时使用 Claude 时的工具调用过程。

过去，我经常好奇 AI 在调用工具之前的等待时间里
究竟进行了哪些处理。

学习 Harness 和入口门控后，我开始思考，
AI Agent 是否也需要在执行工具调用之前，
进行工具选择、参数验证、权限检查和执行条件判断。

这一联想让我进一步认识到 Harness
对于机器人系统和 AI Agent 可靠性的重要性。

未来，我希望在自己的 Affective Core 项目中，
探索如何将类似的机制应用于智能体的行为决策与约束。

---

## 10. References | 参考资料

- [Datawhale Agentic Robotics](https://github.com/datawhalechina/agentic-robotics)
- [Online Textbook](https://datawhalechina.github.io/agentic-robotics/)
- [Chapter 2 — Capability Interfaces and Gating](https://datawhalechina.github.io/agentic-robotics/theory/chapter-02.html)
- [Experiment 2 — Tools and Gating](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-02.html)
- [Task02 Notebook](https://github.com/datawhalechina/agentic-robotics/blob/main/team-learning/01-harness-so101/task02.ipynb)

---

*Experiments reproduced locally using Datawhale's
simulation framework. AI assistance was used for
learning and report editing.*

*Course-derived materials are shared under CC BY-NC-SA 4.0.*

[← Previous: Task01](../task01/README.md)
