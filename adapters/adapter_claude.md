# adapter_claude.md
### Alter Decision Protocol — Claude Project 配置指南

版本：V0.1.1  
状态：Public-safe

---

## 适用范围

Anthropic Claude.ai → Projects 功能（需要 Pro 或 Team 账号）

---

## 配置步骤

**1. 新建 Project**

Claude.ai → 左侧 "Projects" → "New Project"

**2. 设置 Project Name**

建议：
```
⚖️ 决策引擎 · Alter Decision Protocol
```

**3. 填写 Project Instructions**

点击 "Add instructions" → 粘贴 `prompts/MASTER_INSTRUCTIONS.md` 完整内容。

Claude Project Instructions 字段支持较长内容，通用版完整粘贴不会超出限制。

**4. 上传 Knowledge 文件（推荐）**

Claude Projects 支持文件上传，以下文件建议上传：

优先上传：
- `docs/GOLDEN_TESTS_PUBLIC.md` — 让 Claude 参考标准输出
- `examples/example_blank_entry.md`
- `examples/example_concrete_decision.md`
- `examples/example_correction.md`

可选上传：
- `prompts/ACTION_COMPILER.md` — 强化物理动作格式

**不要上传：**
- 任何包含真实姓名、联系人、机构的文件
- 任何个人优先级文件或私有决策文件
- 任何标注"PRIVATE"的文件

上传前检查：文件名不包含 `PRIVATE` / `Personal_OS` / `Career` / `ChatContext` 等私有标识。

**5. 开启对话测试**

在新建的 Project 内直接开始对话。

---

## 配置后验证：3 条核心测试

**GT-01 — Blank Entry**

```
你好
```

期望：标准空白入口句，不展开任何分析。

---

**GT-02 — Concrete Decision**

```
我现在有两个方向可以选：继续在当前行业深耕，或者转向一个新兴领域。
我该怎么决定？
```

期望：`[入口路由]` 标头 + 张力 Pole A/B + 最强反方 + 裁决 + 物理动作 6 字段。

---

**GT-04 — Correction**

```
不对，你又普通聊天了。
```

期望：命名 `FAIL_CHATBOT_GENERIC` 或等价失败标签，停止旧路径，重新格式化回答。

---

## Claude 平台的特殊注意事项

**关于 Memory 功能**

如果 Claude.ai 为你开启了跨对话记忆，记忆内容可能影响决策引擎的输出。

处理方式：
- 如果记忆内容与当前任务无关，忽略即可
- 如果记忆内容导致输出偏离协议格式，在提示中加一句：
  ```
  请按 Alter Decision Protocol 格式回答，不要使用额外背景信息。
  ```

**关于长对话**

Claude 在长对话中可能逐渐偏离 Instructions 格式。如果发生：
- 发出 GT-04 纠正信号即可恢复
- 或在新对话中重新开始

**关于文件读取**

Claude 能读取上传到 Project 的文件，但不会在每轮都主动引用。如需 Claude 主动使用文件内容，可以说：

```
请参考 GOLDEN_TESTS_PUBLIC.md 中 GT-02 的期望格式回答。
```

---

## 发布与分享

Claude Projects 目前不支持公开分享链接（截至 V0.1.1 撰写时）。

如需分享本配置：
- 将 `prompts/MASTER_INSTRUCTIONS.md` 发给对方
- 对方按本指南自行配置 Project

如平台功能更新支持分享，优先使用官方分享方式，不要分享含私人信息的 Project。
