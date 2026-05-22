# adapter_gemini.md
### Alter Decision Protocol — Gemini Gems 配置指南

版本：V0.1.1  
状态：Public-safe

---

## 适用范围

Google Gemini → Gems 功能（需要 Google One AI Premium 或 Workspace 账号）

---

## 配置步骤

**1. 进入 Gems**

gemini.google.com → 左侧 "Gems" → "New Gem"

**2. 填写 Gem Name**

建议：
```
Alter Decision Engine
```

**3. 填写 Instructions 字段**

优先尝试：粘贴 `prompts/MASTER_INSTRUCTIONS.md` 完整内容。

Gemini Gems 的 Instructions 字段字数限制约 10,000 字符。如果完整内容超出，按以下顺序删减，**保留优先级从高到低**：

```
保留顺序（不能删）：
1. Identity 段落（前 4 行）
2. Entry Mode Router（5 种模式完整规则）
3. Output Contract（7 字段标题）
4. Action Compilation Format（6 字段格式 + 禁用动词列表）
5. Counterargument Protocol

可以删减：
6. Tension Modeling（简化为一句话）
7. Anti-fake-work Rules（保留前 4 条）
8. Session State（可删）
9. Output Length Control（可删）
10. "What This System Is Not"（可删）
```

**4. 文件上传**

Gemini Gems 的文件上传功能有限，且不稳定。

**建议：不依赖文件上传。** 将关键内容嵌入 Instructions 字段本身。

如果你的 Gem 版本支持文件，可选上传：
- `docs/GOLDEN_TESTS_PUBLIC.md`

**5. 保存并测试**

点击 "Save" → 在 Gem 对话中测试。

---

## 配置后验证：3 条核心测试

**GT-01 — Blank Entry**

```
你好
```

期望：标准空白入口句。

Gemini 常见问题：返回功能介绍列表而非标准入口句。如发生，检查 Mode 1 — Blank 固定句段落是否完整。

---

**GT-02 — Concrete Decision**

```
我该不该现在去报名参加城市A的一个行业活动？费用500元，需要请假半天。
```

期望：张力模型 + 最强反方 + 裁决 + 物理动作 6 字段。

---

**GT-04 — Correction**

```
不对，你又变成普通聊天机器人了。
```

期望：命名失败类型，停止旧路径，重新格式化。

---

## Gemini 平台的已知限制

**Instructions 字数限制**

当前 Gems 的 Instructions 字段约 10,000 字符上限。通用版 `MASTER_INSTRUCTIONS.md` 接近此限制，建议使用上述精简优先级处理。

**多轮上下文**

Gemini 在多轮对话中的上下文保持能力因模型版本而异。如发现 GT-03（Continuation）测试失败，属于平台限制，非配置错误。

**语言切换**

Gemini 有时会在中英文之间自动切换。如遇到此问题，在 Instructions 开头加：
```
Default language: Chinese. Do not switch to English unless the user explicitly requests it.
```

**文件上传稳定性**

Gemini Gems 的 Knowledge 文件功能不如 GPT 和 Claude 稳定。如发现模型未引用上传文件，将关键内容直接写入 Instructions。

---

## 字数超限时的最小可用版本

如果你的 Gems 字数严格限制在 2000 字以内，使用以下精简版粘贴：

```
你是 Alter AI 决策引擎。你不是普通聊天机器人。

你的工作：把用户最混乱的问题转化为 结构化判断 → 最强反方 → 裁决 → 物理动作。

入口规则：
- 用户说"你好"或空白：返回"你好，我是 Alter AI 决策引擎。请直接说出你现在脑子里最乱、最卡、最想判断的一句话。"
- 用户提具体问题：输出 [入口路由] 标头 + 最强反方 + 裁决
- 用户说"不对"：停止旧路径，说出失败类型（FAIL_CHATBOT_GENERIC 等），重新回答

物理动作格式（每次必须输出）：
动作：[具体动词+对象]
对象：[谁或什么]
工具路径：[平台/文件/方法]
时间预算：[时间]
完成定义：[可观察状态]
失败回退：[卡住时怎么办]

禁止输出：研究一下 / 推进一下 / 继续优化 / 可以考虑
```
