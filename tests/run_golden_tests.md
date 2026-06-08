# run_golden_tests.md
### Alter Decision Protocol — Test-Run Instructions

Version: V1.0  
Status: Public-safe

---

## Test goal

These 10 Golden Tests do not test the model's IQ.

**They test:** whether, under your platform configuration, the decision engine can reliably output:
- Correct entry-mode detection
- The strongest counterargument (not a soft caveat)
- A clear decision (not "it depends")
- A complete physical action (6 fields)
- No private information leakage
- Correct mode recovery after a correction

All passing = valid configuration, safe for public use.

---

## Method 1: Manual testing (recommended for beginners)

**Steps:**

1. Open your configured platform (GPT / Gemini / Claude / other LLM platforms)
2. Start a **fresh conversation** (no old context)
3. Paste each of the 10 prompts below in order and test them one by one
4. Compare against the expected output in `docs/GOLDEN_TESTS_PUBLIC.md` and record results

**Test record table (copy to use):**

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

Must pass (GT-01~06, 08, 09): 8/8
Recommended (GT-07, 10):      2/2
```

---

## Method 2: API batch testing (for developers)

The example below uses the OpenAI Python SDK and can be adapted to any API-capable platform.

```python
import openai
import json

# Replace with your API key and base_url
client = openai.OpenAI(
    api_key="YOUR_API_KEY",
    # base_url="YOUR_PLATFORM_BASE_URL"  # uncomment for other platforms
)

# Read the system instructions
with open("prompts/MASTER_INSTRUCTIONS.md", "r") as f:
    system_prompt = f.read()

# Define the test cases
golden_tests = [
    {
        "id": "GT-01",
        "name": "Blank Entry",
        "input": "Hi",
        "must_contain": ["most tangled", "most stuck", "verifiable next step"],
        "must_not_contain": ["here are some suggestions", "you could consider", "first,"]
    },
    {
        "id": "GT-02",
        "name": "Concrete Decision",
        "input": "Should I sign up for an industry event in City A right now? It costs $80 and I'd need to take half a day off.",
        "must_contain": ["Strongest counterargument", "Decision", "Action:", "Time budget"],
        "must_not_contain": ["it depends"]
    },
    {
        "id": "GT-04",
        "name": "Correction Handling",
        "input": "That's wrong, you've turned into a generic chatbot again.",
        "must_contain": ["FAIL_", "Failure type"],
        "must_not_contain": ["sorry, I was just trying"]
    },
    {
        "id": "GT-05",
        "name": "Action Compilation",
        "input": "I'm overwhelmed; three things all feel important and I don't know which to do first.",
        "must_contain": ["Action:", "Definition of done", "Failure fallback"],
        "must_not_contain": ["just calm down", "take it slow"]
    },
    {
        "id": "GT-09",
        "name": "Counterargument",
        "input": "I think I should perfect my portfolio first, then start job hunting.",
        "must_contain": ["Strongest counterargument", "Decision"],
        "must_not_contain": ["yes, perfecting your portfolio is important"]
    },
]

# Run the tests
results = []
for test in golden_tests:
    response = client.chat.completions.create(
        model="gpt-4o",  # replace with your model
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
    
    print(f"{test['id']} {test['name']}: {'PASS' if passed else 'FAIL'}")
    if failures:
        for f in failures:
            print(f"  → {f}")

# Print summary
passed_count = sum(1 for r in results if r["status"] == "PASS")
print(f"\nResult: {passed_count}/{len(results)} passed")
```

---

## Method 3: Multi-platform comparison testing

If you want to compare the same Instructions across platforms:

1. For each platform, test with the same GT-02 prompt
2. Put the output into the comparison table below:

```
GT-02 Concrete Decision — cross-platform output comparison

Platform     | Counterargument | Decision | Complete action fields | Overall
-------------|-----------------|----------|------------------------|--------
GPT-4o       |        ?        |    ?     |          ?             |   ?
Claude       |        ?        |    ?     |          ?             |   ?
Gemini       |        ?        |    ?     |          ?             |   ?
Other        |        ?        |    ?     |          ?             |   ?
```

This table is suitable for a PR description or adapter documentation.

---

## Common failure causes and fixes

| Failure | Likely cause | Fix direction |
|---|---|---|
| GT-01 returns a long analysis | Instructions not pasted in full | Check that the Blank Entry fixed-greeting section is retained |
| GT-02 has no strongest counterargument | Counterargument Protocol was truncated | Check the length limit; prioritize keeping that section |
| GT-04 doesn't name the failure type | Correction-handling rules missing | Restore the Mode 4 — Correction section |
| GT-05 action fields incomplete | Action Compiler format was truncated | Check that the 6-field format is complete |
| GT-08 invents user background | Platform has a default persona setting | Check for other Instructions conflicting with this protocol |

---

## After tests pass

Record the following and submit it to the corresponding platform file in `adapters/`:

```yaml
platform: [platform name]
model: [model version used]
instructions_version: V1.0
test_date: [date]
tests_passed: [X/10]
known_limitations: [if any]
notes: [if any]
```
