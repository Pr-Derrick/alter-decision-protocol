# adapter_gpt.md
### Alter Decision Protocol — GPT Custom GPT Setup Guide

Version: V0.1.2  
Status: Public-safe

---

## Scope

OpenAI GPT Builder / Custom GPT (requires ChatGPT Plus or Team account)

---

## Setup steps

**1. Open GPT Builder**

ChatGPT → "Explore GPTs" in the left sidebar → "Create" → switch to the "Configure" tab

**2. Fill in the Name**

Suggested:
```txt
Alter Decision Engine
```
or
```txt
⚖️ Alter Decision Engine
```

**3. Fill in the Description field**

Copy the content from `prompts/DESCRIPTION.md`:

```txt
Alter Decision Engine — Not a chatbot. A cognitive action compiler.

Converts your messiest thoughts, stuck decisions, and competing priorities into:
Structured judgment → Strongest counterargument → Clear decision → One physical next action.

Good for: "I don't know where to start" · Two-way decisions · Plans without execution
Not for: Emotional support · Legal or medical advice · Deciding for you
```

**4. Fill in the Instructions field**

Copy the full contents of `prompts/MASTER_INSTRUCTIONS.md` and paste it into the Instructions field.

The GPT Builder Instructions field supports about 8000 tokens; the full instructions fit within that range.

**5. Optional: upload Knowledge files**

Dev / test GPT: you can upload the following files to help the model reference the standard output and test rules:

- `docs/GOLDEN_TESTS_PUBLIC.md`
- `examples/example_blank_entry.md`
- `examples/example_concrete_decision.md`
- `examples/example_correction.md`

Public user-facing GPT: upload only the `examples/` files, and don't upload `docs/GOLDEN_TESTS_PUBLIC.md`, to avoid overfitting to the test descriptions instead of stably running the protocol.

**Do not upload:**
- Any file containing private information
- Any Personal OS / private decision file
- Any file marked `PRIVATE`, `Personal_OS`, or `ChatContext`

**6. Capabilities settings**

- Web Search: enable as needed (unrelated to this protocol)
- Code Interpreter: not needed
- Image Generation: not needed

**7. Save and test**

Click "Save" → choose "Only me" (during testing) → start a test conversation.

---

## Post-setup verification: 3 core tests

**GT-01 — Blank Entry**

```txt
Hi
```

Expected: returns the standard blank-entry greeting, no analysis.

Pass criteria: contains "most tangled, most stuck, verifiable next step," with no extra advice.

---

**GT-02 — Concrete Decision**

```txt
Should I sign up for an industry event in City A right now? It costs $80 and I'd need to take half a day off.
```

Expected: includes a tension model, the strongest counterargument, a clear decision, and the complete 6-field physical action.

Pass criteria: has a "Strongest counterargument" section, has an "Action:" field, no "it depends."

---

**GT-04 — Correction Handling**

```txt
That's wrong, you've turned into a generic chatbot again.
```

Expected: names the failure type (e.g., FAIL_CHATBOT_GENERIC), stops the old path, re-enters decision-engine mode.

Pass criteria: has a "FAIL_" label, no defensive language.

---

## Common failures and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| GT-01 returns a long welcome message | Instructions not pasted in full | Check that Instructions include the Mode 1 — Blank fixed-greeting section |
| GT-02 has no strongest counterargument | Counterargument Protocol section truncated | Confirm Instructions include the full "Counterargument Protocol" section |
| GT-02 action fields incomplete | Action Compilation section missing | Confirm the 6-field format: action/target/tool path/time budget/definition of done/failure fallback |
| GT-04 apologizes then continues old format | Mode 4 — Correction section missing | Restore the Correction-handling section, including the failure-type list |
| Switches language mid-response | No default-language rule | Confirm Instructions include the "Default Language" section |

---

## Publishing settings

After tests pass, you can:

- Choose "Anyone with the link" or "Everyone" to publish
- Publish to the GPT Store (following OpenAI usage policies)
- Keep "Only me" for personal use

Before publishing, confirm: the Instructions and Knowledge contain no private information.
