# GitHub Repo 建议结构
### Alter Decision Protocol

---

## 推荐 Repo 名称

```
alter-decision-protocol
```

或

```
alter-ai-decision-engine
```

---

## 完整目录结构

```
alter-decision-protocol/
│
├── README.md                              ← 项目说明、Quick Start、平台使用方式
│
├── prompts/
│   ├── DESCRIPTION.md                     ← 平台 Description 字段（中/英双版）
│   ├── MASTER_INSTRUCTIONS.md             ← 核心 System Instructions（英文/通用版）
│   ├── MASTER_INSTRUCTIONS_CN.md          ← 中文平台专用版（豆包/元宝/Kimi/Qwen）
│   └── ACTION_COMPILER.md                 ← 物理动作编译模块（单独可用）
│
├── docs/
│   ├── PROJECT_BOUNDARY.md                ← 开源 / 私有 / 商业产品 边界说明
│   ├── OPEN_SOURCE_PACKAGE_MAP.md         ← 核心文件用途与部署位置
│   ├── PLATFORM_SETUP_GUIDE.md            ← 各平台配置指南（7个平台）
│   └── GOLDEN_TESTS_PUBLIC.md             ← 10 条公开回归测试
│
├── tests/
│   └── run_golden_tests.md                ← 测试运行说明（手动 + API）
│
├── examples/
│   ├── example_blank_entry.md             ← Blank 入口示例对话
│   ├── example_concrete_decision.md       ← 具体决策示例对话
│   ├── example_correction.md             ← Correction 处理示例对话
│   └── example_action_compilation.md     ← 行动编译示例
│
├── adapters/
│   ├── adapter_gpt.md                     ← GPT Custom GPT 专用适配
│   ├── adapter_gemini.md                  ← Gemini Gems 专用适配
│   ├── adapter_claude.md                  ← Claude Project 专用适配
│   └── adapter_cn_models.md               ← 豆包/元宝/DeepSeek/Kimi/Qwen 适配
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── new_platform_adapter.md
│   └── CONTRIBUTING.md
│
├── LICENSE                                ← MIT
└── CHANGELOG.md                           ← 版本变更记录
```

---

## 各文件夹职责说明

| 文件夹 | 职责 | 优先级 |
|---|---|---|
| `prompts/` | 核心协议指令，所有平台的基础 | 最高 |
| `docs/` | 说明文档，边界定义，测试集 | 高 |
| `tests/` | 测试运行说明，回归测试方法 | 高 |
| `examples/` | 示例对话，帮助用户理解期望输出 | 中 |
| `adapters/` | 各平台特定适配说明 | 中 |
| `.github/` | 贡献流程，Issue 模板 | 低 |

---

## .gitignore 建议

```gitignore
# 永远不要提交私人文件
*_PRIVATE_FULL*
*_Personal_OS*
*_Career_*
*_ChatContext*
*coaching*
*health*
*immigration*
*Derrick_*
*.xlsx  # 如果有包含私人信息的 Excel

# 系统文件
.DS_Store
Thumbs.db
*.tmp
```

---

## 第一个 Release Tag 建议

```
v1.0.0 — Initial public release
- Core protocol instructions (MASTER_INSTRUCTIONS.md)
- 7-platform setup guide
- 10 golden tests
- Project boundary documentation
```

---

## 推荐 Topics（GitHub repo tags）

```
decision-engine
llm-plugin
ai-productivity
cognitive-tool
prompt-engineering
custom-gpt
gemini-gems
claude-project
chinese-ai
decision-making
```
