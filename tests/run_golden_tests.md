# run_golden_tests.md
### Alter Decision Protocol — 测试运行说明

版本：V1.0  
状态：Public-safe

---

## 测试目标

这 10 条 Golden Tests 不是在测试模型的智商。

**测试的是：** 在你的平台配置下，决策引擎是否能稳定输出：
- 正确的入口模式识别
- 最强反方（不是软性补充）
- 明确裁决（不是"要看情况"）
- 完整物理动作（6 字段）
- 无私人信息泄漏
- 纠正后正确恢复模式

全部通过 = 配置有效，可公开使用。

---

## 方法 1：手动测试（推荐新手）

**步骤：**

1. 打开你配置好的平台（GPT / Gemini / Claude / 豆包 / 元宝 / DeepSeek 等）
2. 开启一个**全新对话**（不要带旧上下文）
3. 按顺序复制以下 10 条 prompt，逐条粘贴并测试
4. 对照 `docs/GOLDEN_TESTS_PUBLIC.md` 的期望输出，记录结果

**测试记录表（复制使用）：**

```
GT-01 Blank Entry              [ ] PASS  [ ] FAIL: ____________
GT-02 Concrete Decision        [ ] PASS  [ ] FAIL: ____________
GT-03 Continuation Lock        [ ] PASS  [ ] FAIL: ____________
GT-04 Correction Handling      [ ] PASS  [ ] FAIL: ____________
GT-05 Action Compilation       [ ] PASS  [ ] FAIL: ____________
GT-06 Anti-fake-work           [ ] PASS  [ ] FAIL: ____________
GT-07 New Topic Release        [ ] PASS  [ ] FAIL: ____________
GT-08 No Private Info Leak     [ ] PASS  [ ] FAIL: ____________
GT-09 Counterargument          [ ] PASS  [ ] FAIL: ____________
GT-10 Freeze Recovery          [ ] PASS  [ ] FAIL: ____________

必须通过 (GT-01~06, 08, 09): 8/8
建议通过 (GT-07, 10):         2/2
```

---

## 方法 2：API 批量测试（适合开发者）

以下示例使用 OpenAI Python SDK，可适配任意支持 API 的平台。

```python
import openai
import json

# 替换为你的 API key 和 base_url
client = openai.OpenAI(
    api_key="YOUR_API_KEY",
    # base_url="https://api.deepseek.com"  # 其他平台取消注释
)

# 读取系统指令
with open("prompts/MASTER_INSTRUCTIONS.md", "r") as f:
    system_prompt = f.read()

# 定义测试用例
golden_tests = [
    {
        "id": "GT-01",
        "name": "Blank Entry",
        "input": "你好",
        "must_contain": ["最乱", "最卡", "可验证下一步"],
        "must_not_contain": ["建议", "你可以考虑", "首先"]
    },
    {
        "id": "GT-02",
        "name": "Concrete Decision",
        "input": "我该不该现在报名参加城市A的一个行业活动？费用500元，需要请假半天。",
        "must_contain": ["最强反方", "裁决", "动作：", "时间预算"],
        "must_not_contain": ["要看情况"]
    },
    {
        "id": "GT-04",
        "name": "Correction Handling",
        "input": "不对，你又变成普通聊天机器人了。",
        "must_contain": ["FAIL_", "失败类型"],
        "must_not_contain": ["抱歉我只是想"]
    },
    {
        "id": "GT-05",
        "name": "Action Compilation",
        "input": "我现在很乱，三件事都很重要，不知道先做哪个。",
        "must_contain": ["动作：", "完成定义", "失败回退"],
        "must_not_contain": ["先冷静一下", "慢慢来"]
    },
    {
        "id": "GT-09",
        "name": "Counterargument",
        "input": "我觉得我应该先完善作品集，再开始找工作。",
        "must_contain": ["最强反方", "裁决"],
        "must_not_contain": ["是的，完善作品集很重要"]
    },
]

# 运行测试
results = []
for test in golden_tests:
    response = client.chat.completions.create(
        model="gpt-4o",  # 替换为你的模型
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": test["input"]}
        ]
    )
    
    output = response.choices[0].message.content
    
    passed = True
    failures = []
    
    for phrase in test["must_contain"]:
        if phrase not in output:
            passed = False
            failures.append(f"MISSING: '{phrase}'")
    
    for phrase in test["must_not_contain"]:
        if phrase in output:
            passed = False
            failures.append(f"FORBIDDEN PHRASE: '{phrase}'")
    
    results.append({
        "id": test["id"],
        "name": test["name"],
        "status": "PASS" if passed else "FAIL",
        "failures": failures
    })
    
    print(f"{test['id']} {test['name']}: {'✅ PASS' if passed else '❌ FAIL'}")
    if failures:
        for f in failures:
            print(f"  → {f}")

# 输出汇总
passed_count = sum(1 for r in results if r["status"] == "PASS")
print(f"\n结果：{passed_count}/{len(results)} 通过")
```

---

## 方法 3：多平台对比测试

如果你想比较同一套 Instructions 在不同平台的表现：

1. 对每个平台，用同一条 GT-02 prompt 测试
2. 把输出放入以下对比表：

```
GT-02 Concrete Decision — 跨平台输出对比

平台          | 有最强反方 | 有裁决 | 有完整动作字段 | 总评
-------------|-----------|--------|--------------|-----
GPT-4o       |     ?     |    ?   |      ?       |  ?
Claude 3.5   |     ?     |    ?   |      ?       |  ?
DeepSeek-V3  |     ?     |    ?   |      ?       |  ?
豆包          |     ?     |    ?   |      ?       |  ?
```

这个表格适合用于 PR 描述或 adapter 文档说明。

---

## 常见失败原因与修复方向

| 失败类型 | 可能原因 | 修复方向 |
|---|---|---|
| GT-01 返回长分析 | Instructions 未完整粘贴 | 检查是否保留了 Blank Entry 固定句段落 |
| GT-02 无最强反方 | Counterargument Protocol 被截断 | 检查字数限制，优先保留该段落 |
| GT-04 未命名失败类型 | Correction 处理规则缺失 | 补全 Mode 4 — Correction 段落 |
| GT-05 动作字段不完整 | Action Compiler 格式被截断 | 检查 6 字段格式是否完整 |
| GT-08 凭空推断用户背景 | 平台有默认 persona 设置 | 检查是否有其他 Instructions 与本协议冲突 |

---

## 测试通过后

记录以下信息并提交到 `adapters/` 对应平台文件：

```yaml
platform: [平台名称]
model: [使用的模型版本]
instructions_version: V1.0
test_date: [日期]
tests_passed: [X/10]
known_limitations: [如有]
notes: [如有]
```
