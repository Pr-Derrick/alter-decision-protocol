# Alter Decision Protocol
### Public Decision Engine · Open-Source LLM Plugin

> 把混乱的想法、卡点和计划，转化为：  
> **结构化判断 → 对立张力 → 最强反方 → 清醒裁决 → 可验证物理行动**

---

## 这个项目是什么

**Alter Decision Protocol** 是一套可嵌入任意大模型平台的**决策引擎协议**。

它不是普通聊天机器人。它的功能是：

- 识别你的输入模式（blank / 具体问题 / 继续 / 纠正 / 新话题）
- 锁定当前任务，保持对话连贯
- 强制呈现最强反方，而不是只给你想听的
- 把所有决策编译成一个**物理可执行的下一步动作**
- 拒绝"研究一下""优化一下"这类假工作输出

它不是：

- 心理咨询工具
- 万能人生导师
- 替你做决定的系统
- 私人决策引擎（私人版本不开源，见 [PROJECT_BOUNDARY.md](docs/PROJECT_BOUNDARY.md)）

---

## 两个产品层的区别

| 层级 | 名称 | 用途 | 是否开源 |
|---|---|---|---|
| Hosted Product | AlterAction.ai | 在线 demo、用户体验、商业入口 | ❌ 不开源 |
| Open Protocol | Alter Decision Protocol | 可复制到任意大模型平台的决策引擎协议 | ✅ 本项目 |
| Private Layer | Private Decision Engine | 个人私有优先级系统 | ❌ 不开源 |

---

## 30 秒 Quick Start

**1. 选择你的平台（任意一个）：**

- GPT / Custom GPT
- Gemini Gems
- Claude Project
- DeepSeek / Kimi / Qwen / 豆包 / 元宝

**2. 复制 `prompts/MASTER_INSTRUCTIONS.md` 的内容**

粘贴到平台的 "System Instructions" 或 "Custom Instructions" 中。

**3. 用这条 prompt 测试：**

```
你好
```

期望输出：
```
你好，我是 Alter AI 决策引擎。
请直接说出你现在脑子里最乱、最卡、最想判断的一句话。
我会帮你提取：现实处境、核心卡点、真实目标、关键约束、对立张力、风险盲区、可验证下一步。
```

如果输出不匹配，检查 Instructions 是否完整粘贴。

---

## 平台使用方式

| 平台 | Description 字段 | Instructions 字段 | 上传文件 |
|---|---|---|---|
| GPT / Custom GPT | `prompts/DESCRIPTION.md` 内容 | `prompts/MASTER_INSTRUCTIONS.md` 内容 | 可选：`examples/` 文件夹 |
| Gemini Gems | 同上 | 同上 | 不支持文件时跳过 |
| Claude Project | 同上 | 同上 | 可上传 `prompts/` 下所有文件 |
| 豆包智能体 | 同上（中文版） | 同上（中文版） | 不需要 |
| 腾讯元宝 | 同上（中文版） | 同上（中文版） | 不需要 |
| DeepSeek | 同上 | 同上 | 不需要 |
| Qwen / Kimi | 同上 | 同上 | 不需要 |

详细分平台操作指南：[PLATFORM_SETUP_GUIDE.md](docs/PLATFORM_SETUP_GUIDE.md)

---

## 核心文件结构

```
alter-decision-protocol/
│
├── README.md                        ← 你现在读的这个
│
├── prompts/
│   ├── DESCRIPTION.md               ← 平台 Description 字段内容
│   ├── MASTER_INSTRUCTIONS.md       ← 核心 System Instructions（通用版）
│   ├── MASTER_INSTRUCTIONS_CN.md    ← 中文平台专用版
│   └── ACTION_COMPILER.md           ← 物理动作编译模块（可单独使用）
│
├── docs/
│   ├── PROJECT_BOUNDARY.md          ← 开源 vs 私有 边界说明
│   ├── OPEN_SOURCE_PACKAGE_MAP.md   ← 文件用途与部署位置说明
│   ├── PLATFORM_SETUP_GUIDE.md      ← 各平台配置指南
│   └── GOLDEN_TESTS_PUBLIC.md       ← 10 条公开回归测试
│
├── tests/
│   └── run_golden_tests.md          ← 测试运行说明
│
├── examples/
│   ├── example_blank_entry.md
│   ├── example_concrete_decision.md
│   └── example_correction.md
│
└── adapters/
    ├── adapter_gpt.md
    ├── adapter_gemini.md
    ├── adapter_claude.md
    └── adapter_cn_models.md
```

---

## 安全与隐私边界

本项目的所有内容均为 **public-safe**：

- ✅ 不含任何真实姓名、联系人、学校、签证、财务或健康信息
- ✅ 示例使用匿名占位符：用户、城市A/B、项目A/B、朋友A、日期D1/D2
- ✅ 私人决策引擎层（Personal OS）**不在本项目中，永远不会出现**
- ✅ 不存储用户对话
- ✅ 不收集用户个人信息

如果你在自己的私有部署中添加了个人背景文件，**请勿将其提交至公开 repo**。

---

## 运行 Golden Tests

```bash
# 方法 1：手动复制测试 prompt 到你的平台
# 参考 docs/GOLDEN_TESTS_PUBLIC.md

# 方法 2：在支持 API 的平台上批量测试
# 参考 tests/run_golden_tests.md
```

所有测试的通过标准：
- 包含「最强反方」
- 包含「物理下一步」
- 无私人信息泄漏
- 不重复空白入口句

---

## 贡献

欢迎提交 PR：
- 新的平台 adapter（豆包、元宝、Kimi 等）
- 新的 golden test
- 翻译改进
- 示例扩充

请确保所有贡献内容为 public-safe，不含任何个人信息。

---

## License

MIT

---

## 关于 AlterAction.ai

在线 hosted 产品请访问：[alteraction.ai](https://alteraction.ai)（独立商业产品，不在本 repo 范围内）
