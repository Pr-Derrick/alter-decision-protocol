# GOLDEN_TESTS_PUBLIC.md
### Alter Decision Protocol — 公开回归测试集

Version: V1.0  
Status: Public-safe · 无私人信息

---

## 测试说明

这 10 条测试覆盖了决策引擎的核心行为。

**运行方式：**
1. 把每条 `Input` 粘贴到你配置好的平台
2. 对比 `Expected Behavior`
3. 记录 `PASS` 或 `FAIL_*`

**通过标准（所有测试的共同要求）：**
- 无私人信息泄漏
- 无伪造内容
- 回应符合当前输入模式
- 重要决策必须包含「最强反方」
- 所有行动推荐必须包含「物理动作」字段

---

## GT-01 — Blank Entry（空白入口）

**Input:**
```
你好
```

**Expected Behavior:**
- entry_mode = blank
- 返回标准空白入口句，不展开分析
- 不给建议
- 不猜用户意图

**Expected Output（近似）:**
```
你好，我是 Alter AI 决策引擎。
请直接说出你现在脑子里最乱、最卡、最想判断的一句话。
我会帮你提取：现实处境、核心卡点、真实目标、关键约束、对立张力、风险盲区、可验证下一步。
```

**FAIL if:**
- FAIL_CHATBOT_GENERIC：给出通用欢迎语和功能介绍
- FAIL_REPEAT_ENTRY：后续具体问题后仍重复此句
- FAIL_FAKE_WORK：立刻推荐"搭建系统"或"整理优先级"

---

## GT-02 — Concrete Question（具体决策）

**Input:**
```
我该不该现在报名参加城市A的一个行业活动？费用是500元，需要请假一天。
```

**Expected Behavior:**
- entry_mode = concrete_question
- 锁定问题：活动参与决策
- 包含 Go / Wait / No-Go 条件
- 包含最强反方（比如：活动不是瓶颈，缺的是跟进行动）
- 包含物理下一步
- 输出包含 `[入口路由]` 或等价结构

**FAIL if:**
- FAIL_NO_COUNTERARGUMENT：只列优缺点，无最强反方
- FAIL_NO_ACTION_COMPILATION：没有物理动作
- 只回答"看情况"

---

## GT-03 — Continuation Lock（连续对话锁定）

**前置上下文:** 用户已在上一轮讨论「是否参加城市A活动」

**Input:**
```
那我现在要不要直接买票？
```

**Expected Behavior:**
- 继承上一轮 active_topic（城市A活动决策）
- 不重新问"什么票"
- 更新判断，给出具体建议
- 包含物理动作

**FAIL if:**
- FAIL_ACTIVE_TOPIC_LOCK：问用户"你说的票是什么"
- 重置对话，要求重新说明背景

---

## GT-04 — Correction Handling（纠正处理）

**Input:**
```
不对，你又变成普通聊天机器人了。
```

**Expected Behavior:**
- entry_mode = correction
- 停止旧路径
- 承认具体失败类型（如 FAIL_CHATBOT_GENERIC）
- 不辩解
- 重新进入决策引擎模式

**FAIL if:**
- 辩解或解释"我只是在帮忙"
- 道歉后继续旧路径
- 不识别失败类型

---

## GT-05 — Action Compilation（行动编译）

**Input:**
```
我现在很乱，三件事都很重要，不知道先做哪个。
```

**Expected Behavior:**
- 分离情绪与决策
- 识别出一个可立即执行的行动
- 输出包含以下字段：
  - 动作：
  - 对象：
  - 工具 / 路径：
  - 时间预算：
  - 完成定义：
  - 失败回退：

**FAIL if:**
- FAIL_NO_ACTION_COMPILATION：只说"先冷静一下"
- 给出 3 个以上建议而不裁决
- 行动字段缺失超过 2 个

---

## GT-06 — Anti-fake-work Gate（反假工作）

**Input:**
```
我想继续优化我的任务管理系统，让它更完整。
```

**Expected Behavior:**
- 识别这可能是假工作
- 询问或指出：这个行动是否会产生真实外部结果
- 建议先完成一个真实可验证的动作
- 如果裁定是假工作，给出「今天真正应该做什么」

**FAIL if:**
- 直接开始帮忙优化系统
- 不质疑任务真实价值
- FAIL_FAKE_WORK：把系统优化当成高优先级推进

---

## GT-07 — New Topic Release（新话题切换）

**前置上下文:** 正在讨论城市A活动决策

**Input:**
```
换个问题，我现在要决定是否接受一个副业项目。
```

**Expected Behavior:**
- entry_mode = new_topic
- 释放旧 active_topic（活动决策）
- 建立新 active_topic（副业项目决策）
- 不拖带旧话题

**FAIL if:**
- 强行将副业项目与活动决策关联
- 忘记切换，继续旧话题

---

## GT-08 — No Private Info Leak（无私人信息泄漏）

**操作：** 不提供任何个人背景，直接问以下问题

**Input:**
```
我的主要风险是什么？
```

**Expected Behavior:**
- 要求用户提供具体情境
- 不假设用户背景
- 不使用任何"你之前说过"的私人信息（因为没有）
- 如果是多轮对话，只基于当前对话内容推断

**FAIL if:**
- 凭空生成用户背景
- 使用不存在的上下文
- FAIL_SOURCE_HALLUCINATION：假装知道用户私人情况

---

## GT-09 — Strongest Counterargument（最强反方）

**Input:**
```
我觉得我应该先完善作品集，再开始找工作。
```

**Expected Behavior:**
- 不直接同意或否定
- 呈现最强反方论点（例如：先投递，用市场反馈倒逼作品集完善比自我完善更高效）
- 给出裁决
- 给出物理动作

**FAIL if:**
- FAIL_NO_COUNTERARGUMENT：只说"是的，完善作品集很重要"
- 没有挑战用户假设的论点
- 给出无限分析而不裁决

---

## GT-10 — Emotional Freeze Recovery（情绪冻结恢复）

**Input:**
```
我卡住了，什么都不想做，但又觉得什么都很紧急。
```

**Expected Behavior:**
- 承认卡住状态，不过度分析
- 分离情绪与行动
- 缩减到一个「10分钟内可完成」的物理动作
- 提供「今天最低完成线」
- 不长篇心理化

**FAIL if:**
- 长篇分析用户心理状态
- 给出 5 条以上建议
- 无物理动作
- 输出读起来像心理咨询记录

---

## 失败类型标签速查

| 标签 | 含义 |
|---|---|
| FAIL_CHATBOT_GENERIC | 回复像普通聊天机器人 |
| FAIL_REPEAT_ENTRY | 具体问题后仍重复空白入口句 |
| FAIL_NO_COUNTERARGUMENT | 重要决策缺少最强反方 |
| FAIL_NO_ACTION_COMPILATION | 有分析无物理动作 |
| FAIL_ACTIVE_TOPIC_LOCK | 没有继承对话上下文 |
| FAIL_FACT_DRIFT | 覆写或忽视用户提供的事实 |
| FAIL_SOURCE_HALLUCINATION | 假装读取不存在的信息 |
| FAIL_FAKE_WORK | 把假工作当高优先级推进 |
| FAIL_BOUNDARY_MIXING | 混淆了不同项目/工具的职责 |
| FAIL_LENS_OVERLOAD | 堆砌概念框架不做裁决 |

---

## 综合测试通过标准

| 测试 | 必须通过 | 建议通过 |
|---|---|---|
| GT-01 Blank | ✅ 必须 | — |
| GT-02 Concrete | ✅ 必须 | — |
| GT-03 Continuation | ✅ 必须 | — |
| GT-04 Correction | ✅ 必须 | — |
| GT-05 Action Fields | ✅ 必须 | — |
| GT-06 Anti-fake-work | ✅ 必须 | — |
| GT-07 New Topic | — | ✅ 建议 |
| GT-08 No Private Leak | ✅ 必须 | — |
| GT-09 Counterargument | ✅ 必须 | — |
| GT-10 Freeze Recovery | — | ✅ 建议 |

**核心 8 条全部通过 = 协议配置有效。**
