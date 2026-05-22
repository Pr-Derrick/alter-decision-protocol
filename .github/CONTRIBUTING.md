# CONTRIBUTING.md
### Alter Decision Protocol — 贡献指南

版本：V0.1.1

---

## 欢迎

欢迎提交 PR。这个项目的目标很窄：维护一套可测试、可复制的大模型决策引擎协议。

我们需要的贡献：
- 新的平台 adapter（如 Claude Code、Notion AI、Copilot 等）
- 新的 Golden Test（覆盖当前未测试的失败模式）
- 翻译改进（目前：中文、英文）
- 示例对话扩充
- 测试结果记录（某平台 + 某模型版本的通过情况）

---

## 提交前必须确认的 3 件事

**1. Public-safe 检查**

你的提交不能包含以下内容：

- 真实姓名（任何人）
- 真实联系人、机构、公司
- 真实学校、签证、财务、健康信息
- 个人优先级或私有决策文件
- 任何标注"PRIVATE"或"Personal"的内容

示例中如需引用具体人或地点，使用占位符：用户、城市A/B、项目A/B、朋友A、日期D1/D2。

**2. 版权安全检查**

你的提交不能包含以下内容：

- 书籍、论文、课程的大段原文（超过两句的直接引用）
- 付费工具或订阅产品的专有内容
- 他人完整提示词包（除非有明确 MIT 或兼容开源授权）

引用外部思想时，用自有语言改写，或只用 1-2 句短引用并注明来源。详见 `docs/THIRD_PARTY_CONTENT_POLICY.md`。

**3. 不改产品方向**

本项目的职责边界是：决策协议的 prompts、tests、docs 和 adapters。

以下内容不在本项目范围内，PR 会被关闭：
- AlterAction.ai 的产品功能建议
- 私有决策引擎的个人化配置
- 新版本 roadmap 或宏大白皮书
- 将本协议扩展为生活教练、心理咨询或通用 AI 助手

---

## 新 Adapter 的提交规范

新增平台 adapter 时，PR 必须包含：

**文件命名：**
```
adapters/adapter_[platform_name].md
```

**文件必须包含：**
1. 平台名称和适用账号类型
2. 配置步骤（进入路径 → 填写字段 → 测试）
3. 以下 3 条测试的实际运行结果：
   - GT-01 Blank Entry：PASS / FAIL
   - GT-02 Concrete Decision：PASS / FAIL
   - GT-04 Correction Handling：PASS / FAIL
4. 该平台的已知限制（如字数上限、上下文窗口、文件上传支持）
5. 常见失败现象和修复方式（如有）

**PR 描述中需要填写：**

```yaml
platform: [平台名]
model_tested: [模型版本]
instructions_used: MASTER_INSTRUCTIONS.md / MASTER_INSTRUCTIONS_CN.md
test_date: [日期]
GT-01: PASS / FAIL
GT-02: PASS / FAIL
GT-04: PASS / FAIL
notes: [如有]
```

未附测试结果的 adapter PR 会被要求补充后再合并。

---

## 新 Golden Test 的提交规范

新增测试时，PR 必须说明：

1. **覆盖哪个失败模式** — 必须对应 `docs/GOLDEN_TESTS_PUBLIC.md` 中的 FAIL_* 标签，或说明这是新发现的未覆盖失败模式
2. **测试 prompt** — 匿名，不含私人信息
3. **期望输出** — 描述期望行为（不需要完整输出文本）
4. **通过标准** — 至少 2 条可检查的 must_contain 和 1 条 must_not_contain

**不接受的 Golden Test：**
- 测试模型的通用知识（这不是决策引擎测试）
- 测试模型的情感支持能力
- 含私人信息的测试 prompt

---

## 翻译贡献

目前支持：中文（CN）、英文（EN）

新增语言时：
- 新建 `prompts/MASTER_INSTRUCTIONS_[LANG].md`
- 附 adapter 文件或说明适合哪些平台
- 在 README 的平台表格中更新对应语言标注
- 说明字数超限时的精简优先级（参考中文版格式）

---

## Issue 提交

以下情况请提 Issue 而非 PR：

- 在某平台发现协议输出异常（附失败类型标签）
- 发现文件间内容不一致
- 发现疑似版权违规内容（附文件路径）
- 平台功能更新导致配置步骤失效

Issue 标题格式建议：
```
[平台名] GT-0X 失败 — [简短描述]
[文档] 文件不一致 — [文件名]
[版权] 疑似违规内容 — [文件路径]
```

---

感谢你的贡献。保持小而准确比大而模糊更有价值。
