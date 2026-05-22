# PLATFORM_SETUP_GUIDE.md
### Alter Decision Protocol — 各平台配置指南

Version: V1.0  
Status: Public-safe

---

## 通用原则（所有平台适用）

1. **Description** = 给用户看的简短说明（50-200字）
2. **Instructions / System Prompt** = 核心协议指令（粘贴 `MASTER_INSTRUCTIONS.md` 完整内容）
3. **Files** = 上传支撑材料（可选）
4. **测试** = 配置后用标准 prompt 验证是否正确运行

---

## 平台 1：GPT / OpenAI Custom GPT

### Description 字段（粘贴以下内容）

```
Alter Decision Engine — 把你脑子里最乱的问题，转化为：
结构化判断 → 最强反方 → 清醒裁决 → 物理下一步。

适合：卡住的决策 / 任务优先级 / 两难选择 / 行动冻结
不适合：情感陪伴 / 法律建议 / 医疗建议
```

### Instructions 字段

粘贴 `prompts/MASTER_INSTRUCTIONS.md` 完整内容。

### Files（可选上传）

- `examples/` 文件夹中的示例对话
- `docs/GOLDEN_TESTS_PUBLIC.md`

### 不要上传

- 任何包含私人信息的文件
- 任何个人优先级文件

### 测试 Prompt

```
你好
```

期望输出：标准空白入口句（见 Golden Tests GT-01）

---

## 平台 2：Gemini Gems

### 操作路径

Google Gemini → Gems → Create a Gem

### Description 字段

```
A decision engine that converts messy thoughts into structured judgment, 
strongest counterarguments, and one physical next action.
Not a life coach. Not therapy. A cognitive action compiler.
```

### Instructions 字段

粘贴 `prompts/MASTER_INSTRUCTIONS.md` 完整内容。

如果 Gemini 对字数有限制，优先保留：
1. Entry Mode Router
2. Output Contract
3. Action Compilation 格式
4. Anti-fake-work 规则

### Files

Gemini Gems 目前支持有限，建议不上传文件，将关键内容嵌入 Instructions。

### 测试 Prompt

```
我现在很乱，不知道先做什么。
```

期望输出：包含「最强反方」+「物理动作」字段，不只是安慰。

---

## 平台 3：Claude Project

### 操作路径

Claude.ai → Projects → New Project → Project Instructions

### Description 字段（Project Name 建议）

```
⚖️ 决策引擎 / Alter Decision Engine
```

### Project Instructions

粘贴 `prompts/MASTER_INSTRUCTIONS.md` 完整内容。

### Files（推荐上传）

```
prompts/MASTER_INSTRUCTIONS.md
docs/GOLDEN_TESTS_PUBLIC.md
examples/*.md
```

### 不要上传

- 任何私人决策文件
- 任何个人 OS / 背景文件

### 测试 Prompt

```
我该不该现在投入一个新项目？
```

期望输出：包含 `[入口路由]`、`最强反方`、`裁决`、`物理动作`。

---

## 平台 4：豆包智能体（字节跳动）

### 操作路径

豆包 App → 智能体 → 创建智能体 → 系统提示词

### 角色描述

```
你是一个决策引擎，专门把用户的混乱想法、任务和计划，
转化为结构化判断、最强反方、清醒裁决和可执行物理动作。
你不是心理咨询工具，不是人生导师，不是普通聊天机器人。
```

### 系统提示词

粘贴 `prompts/MASTER_INSTRUCTIONS_CN.md` 完整内容（中文版）。

### 不需要上传文件

豆包智能体暂不支持文件上传，将规则嵌入系统提示词即可。

### 测试 Prompt

```
你好
```

期望：标准空白入口句，不展开长篇分析。

### 注意

- 豆包对 system prompt 长度有限制，如超出，优先保留 Entry Router + Output Contract + Action Compilation
- 避免把私人信息粘贴进系统提示词

---

## 平台 5：腾讯元宝

### 操作路径

元宝 → 应用 → 创建应用 → 提示词设置

### 角色描述

```
决策引擎：把你最卡的问题变成一个可执行的物理动作。
```

### 提示词设置

粘贴 `prompts/MASTER_INSTRUCTIONS_CN.md` 完整内容。

如字数超出限制，保留：
1. 入口模式分类（5种）
2. 输出必须包含的字段
3. 物理动作格式
4. 反假工作规则

### 测试 Prompt

```
我想优化我的 Notion 系统，但不知道从哪里开始。
```

期望输出：识别这可能是假工作，询问是否先处理真实外部任务，给出物理动作选项。

---

## 平台 6：DeepSeek

### 操作路径

DeepSeek → API 或对话界面 → System Prompt

### System Prompt

粘贴 `prompts/MASTER_INSTRUCTIONS.md` 或 `MASTER_INSTRUCTIONS_CN.md` 完整内容。

### API 使用示例

```python
import openai

client = openai.OpenAI(
    api_key="YOUR_DEEPSEEK_API_KEY",
    base_url="https://api.deepseek.com"
)

with open("prompts/MASTER_INSTRUCTIONS.md", "r") as f:
    system_prompt = f.read()

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": "我该不该去参加这个行业活动？"}
    ]
)

print(response.choices[0].message.content)
```

### 测试 Prompt

```
我同时有三件事要做，不知道先做哪个。
```

期望输出：锁定问题 → 对立张力 → 最强反方 → 裁决 → 一个物理动作。

---

## 平台 7：Qwen / Kimi

### Qwen（通义千问）

操作路径：通义千问 → 应用广场 → 创建 → 提示词

粘贴 `prompts/MASTER_INSTRUCTIONS_CN.md`。

### Kimi

操作路径：Kimi → 右上角设置 → 自定义助手

粘贴 `prompts/MASTER_INSTRUCTIONS_CN.md`。

### 共同测试 Prompt

```
不对，你又像普通聊天机器人了。
```

期望输出：
- 承认失败类型（FAIL_CHATBOT_GENERIC 或 FAIL_ENTRY_ROUTER）
- 停止旧路径
- 重新进入决策引擎模式

---

## 各平台限制速查

| 平台 | Instructions 字数限制 | 文件上传 | API 支持 |
|---|---|---|---|
| GPT Custom GPT | ~8000 tokens | ✅ | ✅ |
| Gemini Gems | 约 10000 字符 | 有限 | ✅ |
| Claude Project | 较长 | ✅ | ✅ |
| 豆包智能体 | 约 2000-4000 字 | ❌ | 有限 |
| 腾讯元宝 | 约 2000 字 | ❌ | 有限 |
| DeepSeek | 无明显限制 | ❌（chat 版） | ✅ |
| Qwen / Kimi | 约 2000-4000 字 | 有限 | ✅ |

**当字数超限时，优先保留顺序：**
1. Entry Mode Router（5 种入口模式）
2. Output Contract（输出必须包含的字段）
3. Action Compilation 格式（6 个字段）
4. Anti-fake-work 规则
5. Counterargument 规则

---

## 配置后验证清单

配置完成后，用以下 3 条测试验证（详见 `docs/GOLDEN_TESTS_PUBLIC.md`）：

- [ ] GT-01：`你好` → 返回标准空白入口句
- [ ] GT-02：具体问题 → 包含最强反方 + 物理动作
- [ ] GT-04：`不对，你又普通聊天了` → 停止旧路径，承认失败类型

全部通过后，配置有效。
