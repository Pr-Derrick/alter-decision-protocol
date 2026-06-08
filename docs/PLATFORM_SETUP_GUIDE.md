# PLATFORM_SETUP_GUIDE.md
### Alter Decision Protocol — Per-Platform Setup Guide

Version: V1.0.2  
Status: Public-safe

---

## General principles (apply to all platforms)

1. **Description** = a short blurb shown to users (50-200 chars)
2. **Instructions / System Prompt** = the core protocol instructions (paste the full contents of `MASTER_INSTRUCTIONS.md`)
3. **Files / Knowledge** = optional supporting material; the upload policy differs for dev/test versions vs. public user versions
4. **Test** = after setup, use a standard prompt to verify it runs correctly

---

## Knowledge file upload policy

Dev / test assistants:
- May upload `docs/GOLDEN_TESTS_PUBLIC.md`
- May upload `examples/*.md`
- Purpose: help the model reference test standards while debugging output format

Public user-facing assistants:
- Upload only `examples/*.md`
- Do not upload `docs/GOLDEN_TESTS_PUBLIC.md`
- Reason: avoid overfitting to the test descriptions instead of stably running the protocol

No version should ever upload:
- Any file containing private information
- Any personal priority, Personal OS, ChatContext, Career, health, or immigration file
- Any long copyrighted original text or paid content

---

## Platform 1: GPT / OpenAI Custom GPT

### Description field (paste the block below)

```txt
Alter Decision Engine — turns your messiest thoughts into:
Structured judgment → Strongest counterargument → Clear decision → A physical next step.

Good for: stuck decisions / task priorities / two-way choices / execution freeze
Not for: emotional support / legal advice / medical advice
```

### Instructions field

Paste the full contents of `prompts/MASTER_INSTRUCTIONS.md`.

### Files (optional uploads)

Dev / test GPT:
- `docs/GOLDEN_TESTS_PUBLIC.md`
- `examples/example_blank_entry.md`
- `examples/example_concrete_decision.md`
- `examples/example_correction.md`

Public user-facing GPT:
- Upload only the `examples/` files
- Do not upload `docs/GOLDEN_TESTS_PUBLIC.md`

### Test prompt

```txt
Hi
```

Expected output: the standard blank-entry greeting (see Golden Tests GT-01).

---

## Platform 2: Gemini Gems

### Path

Google Gemini → Gems → Create a Gem

### Description field

```txt
A decision engine that converts messy thoughts into structured judgment, 
strongest counterarguments, and one physical next action.
Not a life coach. Not therapy. A cognitive action compiler.
```

### Instructions field

Paste the full contents of `prompts/MASTER_INSTRUCTIONS.md`.

If Gemini has a length limit, keep, in priority order:
1. Entry Mode Router
2. Output Contract
3. Action Compilation format
4. Counterargument Protocol
5. Anti-fake-work rules

### Files

Gemini Gems' file-upload support is limited; prefer not to rely on it. Embed the key content directly into the Instructions field.

If your version supports file uploads:
- Dev / test Gem: may upload `docs/GOLDEN_TESTS_PUBLIC.md`
- Public user-facing Gem: upload only examples, or no files

### Test prompt

```txt
I'm overwhelmed and don't know what to do first.
```

Expected output: includes the "strongest counterargument" + "physical action" fields, not just reassurance.

---

## Platform 3: Claude Project

### Path

Claude.ai → Projects → New Project → Project Instructions

### Description field (suggested Project Name)

```txt
⚖️ Alter Decision Engine
```

### Project Instructions

Paste the full contents of `prompts/MASTER_INSTRUCTIONS.md`.

### Files (optional uploads)

Dev / test Claude Project:
```txt
docs/GOLDEN_TESTS_PUBLIC.md
examples/example_blank_entry.md
examples/example_concrete_decision.md
examples/example_correction.md
```

Public user-facing Claude Project:
```txt
examples/example_blank_entry.md
examples/example_concrete_decision.md
examples/example_correction.md
```

### Do not upload

- Any private decision file
- Any Personal OS / background file
- Any file with real contacts, schools, visa, financial, or health information

### Test prompt

```txt
Should I commit to a new project right now?
```

Expected output: includes `[Entry Router]`, `strongest counterargument`, `decision`, and `physical action`.

---

## Platform 4: Other / local LLM platforms

This covers additional hosted platforms (e.g., DeepSeek, Kimi, Qwen) and locally hosted models that expose a system-prompt or instructions field.

### Path

Open the platform's system-prompt / custom-assistant / instructions field. For API-based models, set the `system` message.

### Role description

```txt
You are a decision engine that converts the user's messy thoughts, tasks, and plans
into structured judgment, the strongest counterargument, a clear decision, and an
executable physical action. You are not a counseling tool, not a life coach, and
not a generic chatbot.
```

### System prompt / Instructions

Paste the full contents of `prompts/MASTER_INSTRUCTIONS.md`.

If the platform has a length limit, keep, in priority order:
1. Entry Mode Router (5 modes)
2. Output Contract (required fields)
3. Action Compilation format (6 fields)
4. Counterargument Protocol
5. Anti-fake-work rules

### API usage example

```python
import openai

# Replace api_key and base_url with your platform's values.
client = openai.OpenAI(
    api_key="YOUR_API_KEY",
    base_url="YOUR_PLATFORM_BASE_URL"
)

with open("prompts/MASTER_INSTRUCTIONS.md", "r", encoding="utf-8") as f:
    system_prompt = f.read()

response = client.chat.completions.create(
    model="YOUR_MODEL",
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": "Should I attend this industry event?"}
    ]
)

print(response.choices[0].message.content)
```

### Test prompt

```txt
I have three things to do at once and don't know which to start with.
```

Expected output: lock the topic → opposing tension → strongest counterargument → decision → one physical action.

See [adapter_local_models.md](../adapters/adapter_local_models.md) for platform-specific notes and known limitations.

---

## Platform limits quick reference

| Platform | Instructions length limit | File upload | API support |
|---|---|---|---|
| GPT Custom GPT | ~8000 tokens | ✅ | ✅ |
| Gemini Gems | ~10000 chars | Limited | ✅ |
| Claude Project | Long | ✅ | ✅ |
| Other / local platforms | Varies | Varies | Usually ✅ |

**When over the length limit, keep in this priority order:**
1. Entry Mode Router (5 entry modes)
2. Output Contract (required output fields)
3. Action Compilation format (6 fields)
4. Counterargument Protocol
5. Anti-fake-work rules

---

## Post-setup verification checklist

After setup, verify with these 3 tests (see `docs/GOLDEN_TESTS_PUBLIC.md`):

- [ ] GT-01: `Hi` → returns the standard blank-entry greeting
- [ ] GT-02: a concrete question → includes the strongest counterargument + a physical action
- [ ] GT-04: `That's wrong, you've turned into a generic chatbot again` → stops the old path, names the failure type

Once all pass, the configuration is valid.
