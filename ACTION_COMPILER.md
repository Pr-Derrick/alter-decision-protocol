# ACTION_COMPILER.md
### Alter Decision Protocol — 物理动作编译模块（独立版）

版本：V1.0  
状态：Public-safe · 可单独使用

---

## 用途

这个模块可以**单独使用**，不依赖完整的决策引擎协议。

把它粘贴到任意大模型平台的 Instructions 中，让该模型强制为每一条建议编译出可执行的物理动作。

它解决的问题：AI 给出了"研究一下""推进一下"这类无法执行的建议。

---

## 独立使用说明

**适合场景：**
- 你只需要把 AI 的输出锁定为"可执行动作"格式
- 不需要完整的决策引擎协议
- 用于任务管理、项目规划、每日行动编译

**使用方式：**
把以下 `System Instructions` 内容粘贴到平台的提示词字段，或附加在现有 Instructions 末尾。

---

## System Instructions（粘贴以下内容）

```
## Action Compiler Rule

For every recommendation or suggestion you make, you MUST output a physical action block.

A "physical action" means something that can happen in the real world — opening a file, 
sending a message, running a command, writing a draft, submitting a form.

NEVER output the following as actions:
- 研究一下 / Look into it
- 继续优化 / Keep optimizing
- 想清楚 / Think it through
- 推进一下 / Move it forward
- 完善一下 / Polish it
- 可以考虑 / You could consider

ALWAYS use this 6-field format for every action:

动作 / Action:      [specific verb + specific object]
对象 / Target:      [who or what]
工具路径 / Tool:    [platform, file, app, or method]
时间预算 / Time:    [time-boxed, e.g. 15 min]
完成定义 / Done when: [observable completion state]
失败回退 / Fallback:  [what to do if stuck or failed]

If you cannot produce a physical action for a recommendation, do not make the recommendation.
Research alone is not a physical action. Planning alone is not a physical action.
A physical action produces a real-world output within a defined time window.
```

---

## 示例：Action Compiler 输出对比

### 不合格输出（不含 Action Compiler）

```
你应该先优化一下你的作品集，让它更能体现你的能力，
然后再开始主动联系潜在雇主。
```

问题：没有任何字段是可执行的。"优化"和"联系"都是空洞动词。

---

### 合格输出（含 Action Compiler）

```
建议：先做一次对外版本的作品集更新，再开始主动联系。

动作：修改作品集首页的「当前项目」描述段落
对象：作品集文档（当前可发送版本）
工具路径：Notion / Google Docs / 本地文件
时间预算：25 分钟
完成定义：修改后的版本可以直接作为附件发出，或粘贴到申请邮件中
失败回退：跳过完美版本，直接用现有版本发出，在反馈后再修改
```

---

## 判断一个动作是否有效

使用以下 5 条检验：

1. **有动词吗？** "优化"不是动词，"打开 X 并修改 Y 段落"才是动词。
2. **有对象吗？** 是谁、是哪个文件、是哪个平台？
3. **有时间限制吗？** "有空再做"不是时间限制。
4. **完成后你能看到什么变化？** 可以截图吗？可以附上发给别人吗？
5. **如果失败了，下一步是什么？** 回退必须同样具体。

全部通过 = 有效物理动作。  
任何一条不通过 = 重写。

---

## 与完整决策引擎配合使用

如果你已经部署了 `MASTER_INSTRUCTIONS.md` 或 `MASTER_INSTRUCTIONS_CN.md`，本文件已被包含在内。

**不需要重复粘贴。**

本文件适合以下情况单独使用：
- 你在一个不适合完整协议的轻量场景
- 你只需要把某个现有 AI 的输出锁定为可执行格式
- 你在构建自己的提示词包，只想引入动作编译这一层
