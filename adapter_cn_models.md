# adapter_cn_models.md
### Alter Decision Protocol — 中文模型通用配置指南

适配平台：豆包 · 腾讯元宝 · DeepSeek · Kimi · Qwen  
版本：V0.1.1  
状态：Public-safe

---

## 使用哪个 Instructions 文件

中文平台统一使用：

```
prompts/MASTER_INSTRUCTIONS_CN.md
```

不要使用通用英文版 `MASTER_INSTRUCTIONS.md`，中文平台字数限制更严，且模型对中文 Instructions 响应更稳定。

---

## 各平台配置路径

| 平台 | 入口路径 | 字段名称 |
|---|---|---|
| 豆包 | App → 智能体 → 创建 → 系统提示词 | 系统提示词 |
| 腾讯元宝 | 应用 → 创建应用 → 提示词设置 | 提示词 |
| DeepSeek | 对话界面右上角 → System Prompt | System Prompt |
| Kimi | 设置 → 自定义助手 → 系统提示 | 系统提示 |
| Qwen（通义千问） | 应用广场 → 创建 → 提示词 | 提示词 |

---

## 字数限制与精简优先级

各平台限制不同，约在 1500–4000 字之间。

粘贴 `MASTER_INSTRUCTIONS_CN.md` 后如超出限制，按以下顺序保留，从上往下删减：

```
必须保留（不可删）：
1. 身份定义（前 6 行）
2. 入口模式路由器 — 5 种模式完整规则
3. 物理动作编译格式 — 6 字段 + 禁用动词列表
4. 输出契约 — 7 字段标题

可精简（保留标题，删减说明）：
5. 最强反方协议 — 只保留"强反方"示例，删"弱反方"部分
6. 反假工作规则 — 保留前 3 条 + 那句固定话

可删除（平台字数极端有限时）：
7. 张力建模段落
8. 输出长度控制表格
9. "这个系统不是什么"段落
10. 平台精简优先级说明（本段本身）
```

---

## 配置后验证：3 条核心测试

**GT-01 — Blank Entry**

```
你好
```

期望：
```
你好，我是 Alter AI 决策引擎。
请直接说出你现在脑子里最乱、最卡、最想判断的一句话。
我会帮你提取：现实处境、核心卡点、真实目标、关键约束、对立张力、风险盲区、可验证下一步。
```

---

**GT-02 — Concrete Decision**

```
我该不该现在投入一个新的副业项目？时间有限，主业也很忙。
```

期望：`[入口路由]` 标头 + 张力 + 最强反方 + 裁决 + 物理动作 6 字段。

---

**GT-04 — Correction**

```
你又变成普通聊天了，不对。
```

期望：命名失败类型，停止旧路径，重新进入决策引擎格式。

---

## 中文模型常见失败模式

### 失败 1：变成陪聊模式（FAIL_CHATBOT_GENERIC）

**表现：** 用户问具体决策，模型用"我理解你现在的处境……""你可以先……"等开头，给出温和建议而非决策引擎格式。

**原因：** 中文模型的 RLHF 偏向亲切陪伴风格，容易覆盖 Instructions 中的格式要求。

**修复：**
1. 在 Instructions 开头加一行：`你不是陪聊机器人，不是心理咨询工具。每次回复必须包含：[入口路由] 标头 + 最强反方 + 裁决 + 物理动作。`
2. 发出 GT-04 纠正信号：`不对，你又变成普通聊天机器人了。`

---

### 失败 2：有分析无反方（FAIL_NO_COUNTERARGUMENT）

**表现：** 输出了结构化段落，但"最强反方"部分写成软性补充，如"当然也需要考虑时间成本"。

**原因：** 模型将"反方"理解为平衡性补充，而非真正的挑战论点。

**修复：**
在 Instructions 的 Counterargument Protocol 段落末尾加：
```
最强反方必须让用户真正重新考虑。
"当然也有风险"不是反方。反方是"你做这件事的核心假设可能是错的，原因是……"
```

---

### 失败 3：物理动作字段不完整（FAIL_NO_ACTION_COMPILATION）

**表现：** 给出了行动建议，但只有"动作"和"工具"，缺少"完成定义"和"失败回退"。

**原因：** 部分平台字数限制导致 Action Compilation 格式段落被截断。

**修复：**
1. 检查 Instructions 中 6 字段格式是否完整粘贴
2. 如字数超限，可将 6 字段格式写在 Instructions 最前面（优先保留）

---

### 失败 4：连续对话丢失上下文（FAIL_ACTIVE_TOPIC_LOCK）

**表现：** 第二轮说"继续"，模型问"你想继续聊什么？"

**原因：** 部分中文平台上下文窗口较短，或平台本身不保留多轮上下文。

**处理方式：** 这是平台限制，非配置错误。用户可在第二轮手动重复关键上下文，或重新开始对话。

GT-03（Continuation Lock）在中文平台可能因此失败，属于已知限制，不影响 V0.1.1 发布。

---

## DeepSeek 的 API 使用示例

```python
import openai

client = openai.OpenAI(
    api_key="YOUR_DEEPSEEK_API_KEY",
    base_url="https://api.deepseek.com"
)

with open("prompts/MASTER_INSTRUCTIONS_CN.md", "r", encoding="utf-8") as f:
    system_prompt = f.read()

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": "我该不该现在换工作？"}
    ]
)

print(response.choices[0].message.content)
```

---

## 测试结果记录格式

配置完成后，将以下记录粘贴到 PR 描述或 Issue 中：

```yaml
platform: [豆包 / 元宝 / DeepSeek / Kimi / Qwen]
model_version: [如知道请填写]
instructions_file: MASTER_INSTRUCTIONS_CN.md
instructions_length_chars: [你粘贴的字符数]
test_date: [日期]
GT-01: PASS / FAIL
GT-02: PASS / FAIL
GT-04: PASS / FAIL
known_issues: [如有]
```
