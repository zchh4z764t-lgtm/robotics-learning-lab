# Task 05 | State Memory, Freshness and Re-observation
# 状态记忆、时效与重测

**放之前再看一眼，能省下几次重试？** 在 [Task04](../task04/) 里，夹爪抓红块时碰偏了绿块，后来却准确地回到了绿块原来的位置。我当时就想，抓起红块以后，能不能先看看绿块还在不在原地？

**Could one more look save a retry?** In Task04, the gripper nudged the green block while picking up the red one. It then returned precisely to the green block’s old position. I wanted to see what would happen if the robot checked that position again before carrying the red block over.

## 1. Five runs | 五组对照实验

我用 SO-101 仿真机械臂把红块叠到绿块上。程序通过 `--relocate` 选择放置前的定位策略。我的预测是，按需重测能避免一部分失败，也能省去环境稳定时的多余观测。

I used a simulated SO-101 arm to stack a red block on a green one. I expected the `void` policy to prevent some failed placements while skipping unnecessary checks in stable scenes.

| Seed | 策略 Policy | 重试上限 Retry limit | 放置前重测 Rechecks | 放置次数 Placements | 工具调用 Calls | 独立评分 Grade |
|---|---|---:|---:|---:|---:|---|
| 594 | 沿用坐标 `never` | 0 | 0 | 1 | 13 | 失败 Fail |
| 594 | 沿用坐标 `never` | 2 | 0 | 3 | 51 | 成功 Pass |
| 594 | 失效后重测 `void` | 2 | 1 | 1 | 17 | 成功 Pass |
| 1 | 失效后重测 `void` | 2 | 0 | 1 | 16 | 成功 Pass |
| 1 | 每次重测 `always` | 2 | 1 | 1 | 17 | 成功 Pass |

[下载结果表 / Results CSV](./results.csv) · 数据按本次 Jupyter 输出整理。重测只统计进入放置阶段后、首次移动前的绿块定位。每轮尝试开始时的定位另计。工具调用总数包含所有 `tool_call` 记录。

I transcribed the results from my Jupyter output. Rechecks count calls to locate the green block after entering the placement stage and before the first move. Initial observations on each attempt are excluded from this column. Total calls include every `tool_call` entry.

**Seed 594**　同样最多重试两次，`never` 到第三次才叠好，`void` 第一次就成功。多看一眼，整个回合反而少用了 **34 次调用**。关掉重试后，`never` 只用了 13 次，但任务失败了。

With the same two-retry limit, `never` succeeded on its third attempt and `void` on its first. One extra observation saved **34 tool calls** over the episode. Disabling retries cut the count to 13 at the cost of a failed task.

**Seed 1**　绿块在警戒环外，两种策略都一次成功。按需重测少用了一次定位。这两组结果让我看到，重测是否值得，取决于旧坐标受到扰动的风险。

The green block was outside the caution ring. Both policies succeeded on the first attempt, and `void` saved one observation. The value of a recheck depends on the risk that the target has moved.

## 2. Seed 594 | 第 5 次调用后，旧坐标为何作废？

**Why did call 5 invalidate the old position?** 我一开始把失效理解成了遗忘。回看记录才发现，程序留着旧坐标，还记下了不能继续信任它的原因。

I initially thought invalidation meant forgetting. The trace shows that the system kept the old coordinates along with the reason to stop trusting them.

| 调用 Call | 仿真时间 Time | 记录变化 State update |
|---|---:|---|
| 2 · `locate` | 0.00 s | 首次测得绿块位置 / Green block observed at (139.8, −104.9) mm |
| 5 · `move_gripper` | 2.42 s | 夹爪低空下降，旧记录作废 / Low descent invalidated the record |
| 8 · `locate` | 3.75 s | 更新绿块位置 / Green block observed again at (131.6, −120.3) mm |

第 5 次调用时，夹爪高度约 12 mm，低于 40 mm。夹持点到绿块原坐标的水平距离约 71.9 mm，落在 20–75 mm 的警戒环内。两个条件同时成立，程序就标记扰动风险。到第 8 次调用重新观测后，才有新旧坐标可以比较。两次测量相差约 17.4 mm。

At call 5, the gripper was roughly 12 mm above the table, below the 40 mm threshold. The previous green-block position lay 71.9 mm from the grip point horizontally, inside the 20–75 mm ring. These two conditions flagged a possible disturbance. Call 8 provided a new measurement, revealing a shift of about 17.4 mm.

## 3. A reusable lesson | 从记录提取经验

**状态记忆**保存上次测到的坐标和它的有效条件。**经验记忆**提醒我，遇到什么情况该重新测量。换一个种子后，积木的位置变了，这条做法仍有可能适用。

**State memory** stores a measured position and the conditions under which it remains valid. **Experience memory** captures when to measure again. That lesson can transfer across scenes with different coordinates.

| 字段 Field | 我的经验 | Lesson |
|---|---|---|
| `when` | 抓红块时夹爪在绿块附近下降，绿块的旧记录已作废。 | The gripper descended near the green block during pickup and invalidated its position. |
| `do` | 抬起红块后、水平搬运前，调用 `locate(green)`。定位成功后，用新坐标规划放置。 | After lifting the red block, locate the green block again before moving sideways. Use the fresh coordinates if localization succeeds. |
| `from` | Seed 594，`void` 策略，第 2、5、8 次调用。 | Seed 594, policy `void`, calls 2, 5 and 8 in `05/out/seed-594/record.jsonl`. |

## 4. What the model could see | 选做实验与踩坑记录

**遮挡与误判 / Occlusion.** 重放 Task04 的 Seed 3 时，程序报告 `done`，独立评分却失败。绿块被遮挡时，如果历史坐标仍然可信，可以用它估算红绿两块的水平偏差。已经作废的坐标不适合作为放置成功的证据。

In the Task04 replay for seed 3, the program reported `done` and the independent grader failed the run. When the green block is hidden, a valid earlier observation can help estimate the horizontal offset. An invalidated position cannot establish correct placement.

**截短历史 / Limited history.** Seed 4 第 21 轮输入只保留第 18–20 次调用，其中没有绿块定位。状态记录仍提供了绿块坐标，观测年龄为 10.625 秒。我会先看这段时间里发生过什么，再判断能否沿用坐标。

At decision 21 for seed 4, calls 18–20 contained no green-block observation. The state record still supplied its position, measured 10.625 seconds earlier. To judge whether I could reuse it, I needed to check what had happened since then.

**经验提取与迁移 / Extraction and transfer.** 我用模型从 Seed 594 的记录提取了一条候选经验。Seed 4 的重放和在线实验用的是课程提供的两条人工审核经验，两次都通过了独立评分。要衡量经验的贡献，还需要固定模型、种子和预算，分别开启和关闭经验输入，跨多个场景重复比较。

I extracted a candidate lesson from seed 594. The seed 4 replay and live run used the two course-provided, human-reviewed lessons. Both passed independent grading. To measure the contribution of experience, I would compare runs with and without those lessons across multiple seeds, matching the model and budget for each pair.

**排错 / Debugging.** 我误删了中文说明前的 `#`，Python 在中文逗号处报错。恢复说明行的注释，只取消要执行的 `print` 行前的注释后，程序正常运行。

I accidentally uncommented a Chinese instruction, so Python flagged its punctuation. I restored the comment and uncommented only the intended `print` call.

## 5. What I would test next | 我想怎样调整警戒环？

我更能接受一次多余的定位。误判会多花一次观测，漏判却可能让机器人按旧坐标放下积木，重新抓取和搬运。这个取舍要看两种错误各自的代价。

I would accept an occasional unnecessary check. A false alarm costs an observation. A missed disturbance can cost another pickup and transfer. My preference depends on the relative cost of those errors.

下一步我想固定种子和重试上限，只改变警戒环外半径，记录误判、漏判、总调用次数和独立评分。如果一次定位已经很便宜，我会先测试几何规则。只有在复杂场景中，我才想进一步比较让大模型辅助判断是否值得。

I would vary only the outer radius of the ring, hold seeds and retry limits fixed, and track false alarms, missed disturbances, total calls and independent grades. When localization is cheap, I would test the geometric rule first. In more complex scenes, I would also measure whether asking a language model to assess the risk pays off.

## Sources | 课程与引用

- Datawhale · [Task05 Notebook](https://github.com/datawhalechina/agentic-robotics/blob/main/team-learning/01-harness-so101/task05.ipynb)
- [第 5 章 记忆 / Memory](https://datawhalechina.github.io/agentic-robotics/theory/chapter-05.html) · [实验 5 / Experiment 5](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-05.html)
- [SO-101 失效规则 / Invalidation logic](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/robots/so101/tools.py) · [审核经验 / Reviewed lessons](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/05/recorded/experience-reviewed.json)
