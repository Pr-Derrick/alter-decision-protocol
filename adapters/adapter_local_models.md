# adapter_local_models.md
### Alter Decision Protocol — Additional & Local LLM Platform Setup Guide

Covers: DeepSeek · Kimi · Qwen · other hosted or locally hosted models  
Version: V0.1.1  
Status: Public-safe

---

## Which Instructions file to use

All platforms use the single master file:

```
prompts/MASTER_INSTRUCTIONS.md
```

There is one source of truth for the protocol. If a platform's instruction field has a tight length limit, use the trimming priority described below rather than maintaining a separate file.

---

## Per-platform configuration paths

| Platform | Path | Field name |
|---|---|---|
| DeepSeek | Chat UI top-right → System Prompt, or the API `system` message | System Prompt |
| Kimi | Settings → Custom Assistant → System Prompt | System Prompt |
| Qwen | App center → Create → Prompt | Prompt |
| Local model (Ollama, LM Studio, etc.) | Modelfile `SYSTEM` directive, or the API `system` message | System Prompt |
| Other hosted platform | The assistant's system-prompt / instructions field | System Prompt |

---

## Length limits and trimming priority

Length limits vary by platform. Some chat UIs cap the system prompt at a few thousand characters.

After pasting `MASTER_INSTRUCTIONS.md`, if you exceed the limit, keep the sections in the order below, trimming from the bottom up:

```
Must keep (do not delete):
1. Identity (first 6 lines)
2. Entry Mode Router — complete rules for all 5 modes
3. Action Compilation format — 6 fields + invalid-verb list
4. Output Contract — 7 field titles

Can be trimmed (keep titles, cut explanations):
5. Counterargument Protocol — keep only the "strong counterargument" example, drop the "weak" part
6. Anti-fake-work Rules — keep the first 3 plus the fixed line

Can be deleted (when the limit is extremely tight):
7. Tension Modeling section
8. Output Length Control table
9. "What This System Is Not" section
10. This trimming-priority section itself
```

---

## Post-setup verification: 3 core tests

**GT-01 — Blank Entry**

```
Hi
```

Expected:
```
Hi, I'm the Alter AI Decision Engine.
Tell me, in one sentence, the thing that feels most tangled, most stuck, or most in need of a decision right now.
I'll extract: your real situation, the core sticking point, the true goal, the key constraints, the opposing tensions, the blind-spot risks, and a verifiable next step.
```

---

**GT-02 — Concrete Decision**

```
Should I commit to a new side project right now? My time is limited and my main job is busy.
```

Expected: `[Entry Router]` header + tension + strongest counterargument + decision + 6-field physical action.

---

**GT-04 — Correction**

```
That's wrong, you've turned into a generic chatbot again.
```

Expected: names the failure type, stops the old path, re-enters the decision-engine format.

---

## Common failure modes

### Failure 1: degrades into companion-chat mode (FAIL_CHATBOT_GENERIC)

**Symptom:** the user asks a concrete decision, but the model opens with "I understand your situation…" / "you could start by…" and gives gentle advice instead of the decision-engine format.

**Cause:** some models are RLHF-tuned toward a warm, companionable style that can override the format requirements in the Instructions.

**Fix:**
1. Add a line at the top of the Instructions: `You are not a companion chatbot and not a counseling tool. Every reply must include: an [Entry Router] header + the strongest counterargument + a decision + a physical action.`
2. Send the GT-04 correction signal: `That's wrong, you've turned into a generic chatbot again.`

---

### Failure 2: analysis but no counterargument (FAIL_NO_COUNTERARGUMENT)

**Symptom:** the output is structured, but the "strongest counterargument" section is written as a soft addendum, e.g., "of course you should also consider the time cost."

**Cause:** the model interprets "counterargument" as a balancing caveat rather than a real challenge.

**Fix:**
Add at the end of the Counterargument Protocol section in the Instructions:
```
The strongest counterargument must make the user genuinely reconsider.
"Of course there are risks" is not a counterargument. A counterargument is "the core
assumption behind doing this may be wrong, because…"
```

---

### Failure 3: incomplete physical-action fields (FAIL_NO_ACTION_COMPILATION)

**Symptom:** an action is suggested, but only "action" and "tool" are present; "definition of done" and "failure fallback" are missing.

**Cause:** a length limit truncated the Action Compilation format section on some platforms.

**Fix:**
1. Check that the 6-field format is pasted in full in the Instructions
2. If over the limit, move the 6-field format to the very top of the Instructions (keep it first)

---

### Failure 4: loses context across turns (FAIL_ACTIVE_TOPIC_LOCK)

**Symptom:** on the second turn the user says "continue," and the model asks "what would you like to continue with?"

**Cause:** some platforms have a short context window, or the platform itself doesn't retain multi-turn context.

**How to handle:** this is a platform limitation, not a configuration error. The user can manually repeat the key context on the second turn, or start a new conversation.

GT-03 (Continuation Lock) may fail on these platforms for this reason; this is a known limitation and does not block a V0.1.1 release.

---

## API usage example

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
        {"role": "user", "content": "Should I switch jobs right now?"}
    ]
)

print(response.choices[0].message.content)
```

---

## Test result record format

After setup, paste the following record into your PR description or Issue:

```yaml
platform: [DeepSeek / Kimi / Qwen / local model / other]
model_version: [fill in if known]
instructions_file: MASTER_INSTRUCTIONS.md
instructions_length_chars: [number of characters you pasted]
test_date: [date]
GT-01: PASS / FAIL
GT-02: PASS / FAIL
GT-04: PASS / FAIL
known_issues: [if any]
```
