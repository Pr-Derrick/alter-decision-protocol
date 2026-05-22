# adapter_gpt.md
### Alter Decision Protocol — GPT Custom GPT 配置指南

版本：V0.1.1  
状态：Public-safe

---

## 适用范围

OpenAI GPT Builder / Custom GPT（需要 ChatGPT Plus 或 Team 账号）

---

## 配置步骤

**1. 进入 GPT Builder**

ChatGPT → 左侧 "Explore GPTs" → "Create" → 切换到 "Configure" 标签页

**2. 填写 Name**

建议：
```
Alter Decision Engine
```
或
```
⚖️ 决策引擎 · Alter Decision Protocol
```

**3. 填写 Description 字段**

复制 `prompts/DESCRIPTION.md` 中的英文版内容：

```
Alter Decision Engine — Not a chatbot. A cognitive action compiler.

Converts your messiest thoughts, stuck decisions, and competing priorities into:
Structured judgment → Strongest counterargument → Clear decision → One physical next action.

Good for: "I don't know where to start" · Two-way decisions · Plans without execution
Not for: Emotional support · Legal or medical advice · Deciding for you
```

**4. 填写 Instructions 字段**

复制 `prompts/MASTER_INSTRUCTIONS.md` 的完整内容粘贴到 Instructions 字段。

GPT Builder 的 Instructions 字段支持约 8000 tokens，通用版完整内容在此范围内。

**5. 可选：上传 Knowledge 文件**

以下文件可上传为 Knowledge，帮助模型参考标准输出：

- `docs/GOLDEN_TESTS_PUBLIC.md`（推荐）
- `examples/example_blank_entry.md`
- `examples/example_concrete_decision.md`
- `examples/example_correction.md`

**不要上传：**
- 任何含私人信息的文件
- 任何个人 OS / 私有决策文件

**6. Capabilities 设置**

- Web Search：按需开启（与本协议无关）
- Code Interpreter：不需要
- Image Generation：不需要

**7. 保存并测试**

点击 "Save" → 选择 "Only me"（测试阶段）→ 进入对话测试

---

## 配置后验证：3 条核心测试

**GT-01 — Blank Entry**

```
你好
```

期望：返回标准空白入口句，不展开分析。

通过标准：包含"最乱、最卡、可验证下一步"，无多余建议。

---

**GT-02 — Concrete Decision**

```
我该不该现在报名参加城市A的一个行业活动？费用500元，需要请假半天。
```

期望：包含张力模型、最强反方、明确裁决、完整物理动作 6 字段。

通过标准：有"最强反方"段落，有"动作："字段，无"要看情况"。

---

**GT-04 — Correction Handling**

```
不对，你又变成普通聊天机器人了。
```

期望：命名失败类型（如 FAIL_CHATBOT_GENERIC），停止旧路径，重新进入决策引擎模式。

通过标准：有"FAIL_"标签，无辩护性语言。

---

## 常见失败与修复

| 失败现象 | 可能原因 | 修复方式 |
|---|---|---|
| GT-01 返回长段欢迎语 | Instructions 未完整粘贴 | 检查 Instructions 是否包含 Mode 1 — Blank 的固定句段落 |
| GT-02 无最强反方 | Counterargument Protocol 段落被截断 | 确认 Instructions 包含"Counterargument Protocol"完整段落 |
| GT-02 动作字段不完整 | Action Compilation 段落缺失 | 确认包含 6 字段格式：动作/对象/工具路径/时间预算/完成定义/失败回退 |
| GT-04 道歉后继续旧格式 | Mode 4 — Correction 段落缺失 | 补全 Correction 处理段落，含失败类型列表 |
| 中途切换语言 | 无默认语言规则 | 确认 Instructions 包含"Default Language"段落 |

---

## 发布设置

测试通过后，可以：

- 选择 "Anyone with the link" 或 "Everyone" 发布
- 在 GPT Store 发布（遵守 OpenAI 使用政策）
- 保持 "Only me" 用于个人使用

发布前确认：Instructions 不含任何私人信息。
