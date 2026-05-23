# Alter Decision Protocol

**一个可测试、可复制、可嵌入任意大模型的公共决策协议。**

> Not another prompt pack. A runtime contract for decision-quality AI.

Alter Decision Protocol is a **public-safe cognitive action compiler**.

It is not a chatbot, not therapy, and not a life coach. It is a testable decision protocol that turns messy thoughts, stuck priorities, and competing tradeoffs into:

```txt
结构化判断 → 对立张力 → 最强反方 → 清醒裁决 → 可验证物理行动
```

---

## 这不是在测试模型有多聪明

这是在测试一个大模型配置，能否**稳定**做到以下 3 件事：

1. **输出最强反方** — 不是软性“当然也有风险”，而是真正挑战用户倾向的路径
2. **给出明确裁决** — 不是“要看情况”，而是 Go / No-Go / Wait + 条件
3. **编译物理动作** — 不是“研究一下”，而是：打开 X，做 Y，用 Z，15 分钟，完成定义是……

本项目提供 **10 条 Golden Tests** 验证这 3 点。

→ [查看 Golden Tests](docs/GOLDEN_TESTS_PUBLIC.md)

---

## 这个项目是什么

**Alter Decision Protocol** 是一套可嵌入任意大模型平台的公共决策引擎协议。

它的功能是：

- 识别用户输入模式：blank / concrete question / continuation / correction / new topic
- 锁定当前任务，降低多轮对话中的主题漂移
- 强制呈现最强反方，而不是只给用户想听的回答
- 把重要决策编译成一个**物理可执行的下一步动作**
- 拒绝“研究一下”“优化一下”“推进一下”这类假工作输出

它不是：

- 心理咨询工具
- 万能人生导师
- 替用户做决定的系统
- 私人决策引擎（私人版本不开源，见 [PROJECT_BOUNDARY.md](docs/PROJECT_BOUNDARY.md)）

---

## 两个产品层的区别

| 层级 | 名称 | 用途 | 是否开源 |
|---|---|---|---|
| Hosted Product | [AlterAction.ai](https://alteraction.ai) | 在线 demo、用户体验、商业入口 | ❌ 不开源 |
| Open Protocol | Alter Decision Protocol | 可复制到任意大模型平台的决策引擎协议 | ✅ 本项目 |
| Private Layer | Private Decision Engine | 个人私有优先级系统 | ❌ 不开源 |

---

## 30 秒 Quick Start

**1. 选择你的平台（任意一个）：**

- GPT / Custom GPT
- Gemini Gems
- Claude Project
- DeepSeek / Kimi / Qwen / 豆包 / 元宝

**2. 复制核心指令**

- 英文 / 通用版 → [`prompts/MASTER_INSTRUCTIONS.md`](prompts/MASTER_INSTRUCTIONS.md)
- 中文平台专用版 → [`prompts/MASTER_INSTRUCTIONS_CN.md`](prompts/MASTER_INSTRUCTIONS_CN.md)

粘贴到平台的 System Instructions / Custom Instructions / 系统提示词字段。

**3. 用这条 prompt 测试：**

```txt
你好
```

期望输出：

```txt
你好，我是 Alter AI 决策引擎。
请直接说出你现在脑子里最乱、最卡、最想判断的一句话。
我会帮你提取：现实处境、核心卡点、真实目标、关键约束、对立张力、风险盲区、可验证下一步。
```

如果输出不匹配，检查 Instructions 是否完整粘贴，并参考 [PLATFORM_SETUP_GUIDE.md](docs/PLATFORM_SETUP_GUIDE.md)。

---

## 平台使用方式

| 平台 | Instructions 来源 | 详细指南 |
|---|---|---|
| GPT / Custom GPT | `MASTER_INSTRUCTIONS.md` | [adapter_gpt.md](adapters/adapter_gpt.md) |
| Gemini Gems | `MASTER_INSTRUCTIONS.md` | [adapter_gemini.md](adapters/adapter_gemini.md) |
| Claude Project | `MASTER_INSTRUCTIONS.md` | [adapter_claude.md](adapters/adapter_claude.md) |
| 豆包智能体 | `MASTER_INSTRUCTIONS_CN.md` | [adapter_cn_models.md](adapters/adapter_cn_models.md) |
| 腾讯元宝 | `MASTER_INSTRUCTIONS_CN.md` | [adapter_cn_models.md](adapters/adapter_cn_models.md) |
| DeepSeek | `MASTER_INSTRUCTIONS_CN.md` | [adapter_cn_models.md](adapters/adapter_cn_models.md) |
| Kimi / Qwen | `MASTER_INSTRUCTIONS_CN.md` | [adapter_cn_models.md](adapters/adapter_cn_models.md) |

---

## 核心文件结构

```txt
alter-decision-protocol/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── prompts/
│   ├── MASTER_INSTRUCTIONS.md       ← 英文/通用版核心指令
│   ├── MASTER_INSTRUCTIONS_CN.md    ← 中文平台专用版
│   ├── DESCRIPTION.md               ← 平台 Description 字段内容
│   └── ACTION_COMPILER.md           ← 物理动作编译模块（可单独使用）
├── docs/
│   ├── PROJECT_BOUNDARY.md          ← 开源 / 私有 / 商业三层边界
│   ├── OPEN_SOURCE_PACKAGE_MAP.md   ← 文件用途与部署路径
│   ├── PLATFORM_SETUP_GUIDE.md      ← 各平台配置指南
│   ├── GOLDEN_TESTS_PUBLIC.md       ← 10 条回归测试
│   ├── REPO_STRUCTURE.md            ← 完整目录结构说明
│   └── THIRD_PARTY_CONTENT_POLICY.md ← 版权与内容政策
├── examples/
│   ├── example_blank_entry.md
│   ├── example_concrete_decision.md
│   └── example_correction.md
├── tests/
│   └── run_golden_tests.md          ← 手动 + API smoke tests 说明
├── adapters/
│   ├── adapter_gpt.md
│   ├── adapter_claude.md
│   ├── adapter_gemini.md
│   └── adapter_cn_models.md
└── .github/
    └── CONTRIBUTING.md
```

---

## 安全与隐私边界

本项目的所有内容均为 **public-safe**：

- ✅ 不含任何真实姓名、联系人、学校、签证、财务或健康信息
- ✅ 示例使用匿名占位符：用户、城市A/B、项目A/B、朋友A、日期D1/D2
- ✅ 私人决策引擎层（Personal OS）不在本项目中，永远不会出现
- ✅ 遵守 [THIRD_PARTY_CONTENT_POLICY.md](docs/THIRD_PARTY_CONTENT_POLICY.md)

This repository does not collect or store user data. When used inside third-party LLM platforms, data handling follows that platform's own privacy policy.

---

## 运行 Golden Tests

```bash
# 方法 1：手动复制测试 prompt 到你的平台
# 参考 docs/GOLDEN_TESTS_PUBLIC.md

# 方法 2：在支持 API 的平台上运行 5 条 smoke tests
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
- 新的 Golden Test
- 翻译改进
- 示例扩充

提交前请确认：

- [ ] 无私人信息
- [ ] 无受版权保护的长段引文
- [ ] 示例使用匿名占位符
- [ ] 包含对应 Golden Test 验证

→ 贡献规范：[CONTRIBUTING.md](.github/CONTRIBUTING.md)

---

## License

MIT © 2026 AlterAction.ai

详见 [LICENSE](LICENSE)。

---

## 关于 AlterAction.ai

在线 hosted 产品请访问：[alteraction.ai](https://alteraction.ai)（独立商业产品，不在本 repo 范围内）。
