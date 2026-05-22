# OPEN_SOURCE_PACKAGE_MAP.md
### Alter Decision Protocol — 核心文件包说明

Version: V1.0  
Status: Public-safe

---

## 总览

本协议的核心由 **4 个文件** 构成。所有其他文件都是这 4 个核心文件的扩展或适配。

| # | 文件 | 用途 | 必须 |
|---|---|---|---|
| 1 | `prompts/MASTER_INSTRUCTIONS.md` | 核心 System Instructions | ✅ 必须 |
| 2 | `prompts/DESCRIPTION.md` | 平台 Description 字段 | ✅ 必须 |
| 3 | `docs/GOLDEN_TESTS_PUBLIC.md` | 验证协议是否正确运行 | ✅ 必须 |
| 4 | `docs/PLATFORM_SETUP_GUIDE.md` | 分平台粘贴操作指南 | ✅ 推荐 |

---

## 核心文件详细说明

---

### 文件 1：`prompts/MASTER_INSTRUCTIONS.md`

**用途：**  
这是整个协议的核心。粘贴到任意大模型平台的 System Instructions 字段后，该平台将按照决策引擎模式运行。

**包含内容：**
- Entry Mode Router（5 种入口模式）
- Runtime State Contract（active_topic、session_facts 等）
- Output Contract（输出必须包含的字段）
- Action Compilation 格式
- Anti-fake-work 规则
- Counterargument Protocol
- 输出长度控制

**推荐文件名：**
```
MASTER_INSTRUCTIONS.md
MASTER_INSTRUCTIONS_CN.md  ← 中文平台专用版
```

**复制到哪些平台：**
- GPT Custom Instructions → Instructions 字段
- Gemini Gems → System Instructions
- Claude Project → Project Instructions
- 豆包智能体 → 系统提示词
- 腾讯元宝 → 提示词设置
- DeepSeek / Kimi / Qwen → System Prompt

**注意：**
- 不要上传私人版本
- 不要在 Instructions 里写任何个人信息

---

### 文件 2：`prompts/DESCRIPTION.md`

**用途：**  
平台展示给用户的简短描述。让用户了解这个 AI 做什么、不做什么。

**包含内容：**
- 一句话定位
- 核心功能点（3-5 条）
- 不做什么
- 适合什么用户

**推荐文件名：**
```
DESCRIPTION.md
DESCRIPTION_CN.md  ← 中文版
```

**复制到哪些平台：**
- GPT → Description 字段（约 200 字）
- Gemini Gems → 描述
- Claude Project → Project Description
- 豆包/元宝/Kimi → 角色描述

**注意：**
- Description 字段通常有字数限制，保持精简
- 不写"AI 人生导师"之类的描述

---

### 文件 3：`docs/GOLDEN_TESTS_PUBLIC.md`

**用途：**  
10 条标准化测试，验证你的平台配置是否正确运行决策引擎协议。

**包含内容：**
- 10 条匿名测试 prompt
- 每条测试的期望输出
- 通过标准（PASS / FAIL 判断逻辑）
- 常见失败类型标签

**推荐文件名：**
```
GOLDEN_TESTS_PUBLIC.md
```

**使用方式：**
- 手动复制每条 prompt 到你的平台
- 对比期望输出
- 记录 PASS / FAIL

**注意：**
- 测试全部为匿名 public-safe
- 不要用私有测试 prompt 提交到公开 repo

---

### 文件 4：`docs/PLATFORM_SETUP_GUIDE.md`

**用途：**  
分平台的粘贴操作指南，说明每个平台的具体设置步骤。

**包含内容：**
- 7 个平台的 step-by-step 操作
- 每个平台：Description / Instructions / Files / 不要上传什么 / 测试 prompt

**推荐文件名：**
```
PLATFORM_SETUP_GUIDE.md
```

---

## 扩展文件（非必须）

| 文件 | 用途 |
|---|---|
| `prompts/ACTION_COMPILER.md` | 只提取 Action Compilation 模块，单独使用 |
| `examples/example_blank_entry.md` | Blank 入口示例对话 |
| `examples/example_concrete_decision.md` | Concrete Question 示例对话 |
| `examples/example_correction.md` | Correction 处理示例对话 |
| `adapters/adapter_gpt.md` | GPT 专用适配说明 |
| `adapters/adapter_cn_models.md` | 中文模型专用适配说明 |

---

## 部署路径汇总

```
本地 / GitHub Repo
       ↓
prompts/MASTER_INSTRUCTIONS.md
       ↓ 复制粘贴
┌──────────────────────────────────────┐
│  GPT · Gemini · Claude               │
│  豆包 · 元宝 · DeepSeek · Kimi · Qwen │
└──────────────────────────────────────┘
       ↓ 测试验证
docs/GOLDEN_TESTS_PUBLIC.md（10条测试）
       ↓ 通过后
上线 / 分享 / 商业部署
```

---

## 维护规则

更新文件时，遵循以下原则：

1. 核心文件（1-4）改动需要同步更新版本号
2. 新平台适配写进 `adapters/` 文件夹，不修改核心文件
3. 新测试写进 `tests/` 文件夹
4. 个人私有扩展**永远不提交**至本 repo
