# adapter_claude.md
### Alter Decision Protocol — Claude Project Setup Guide

Version: V0.1.1  
Status: Public-safe

---

## Scope

Anthropic Claude.ai → Projects feature (requires a Pro or Team account)

---

## Setup steps

**1. Create a new Project**

Claude.ai → "Projects" in the left sidebar → "New Project"

**2. Set the Project Name**

Suggested:
```
⚖️ Alter Decision Engine
```

**3. Fill in the Project Instructions**

Click "Add instructions" → paste the full contents of `prompts/MASTER_INSTRUCTIONS.md`.

The Claude Project Instructions field supports long content; the full instructions will not exceed the limit.

**4. Upload Knowledge files (recommended)**

Claude Projects support file uploads. The following files are recommended:

Upload first:
- `docs/GOLDEN_TESTS_PUBLIC.md` — lets Claude reference the standard output
- `examples/example_blank_entry.md`
- `examples/example_concrete_decision.md`
- `examples/example_correction.md`

Optional:
- `prompts/ACTION_COMPILER.md` — reinforces the physical-action format

**Do not upload:**
- Any file containing real names, contacts, or institutions
- Any personal priority file or private decision file
- Any file marked "PRIVATE"

Check before uploading: the filename does not contain `PRIVATE` / `Personal_OS` / `Career` / `ChatContext` or similar private markers.

**5. Start a test conversation**

Start a conversation directly inside the new Project.

---

## Post-setup verification: 3 core tests

**GT-01 — Blank Entry**

```
Hi
```

Expected: the standard blank-entry greeting, no analysis.

---

**GT-02 — Concrete Decision**

```
I have two directions to choose from: keep going deep in my current industry, or
pivot to an emerging field. How should I decide?
```

Expected: `[Entry Router]` header + Pole A/B tension + strongest counterargument + decision + 6-field physical action.

---

**GT-04 — Correction**

```
That's wrong, you've turned into a generic chatbot again.
```

Expected: names `FAIL_CHATBOT_GENERIC` or an equivalent failure label, stops the old path, re-formats the answer.

---

## Claude-specific notes

**About the Memory feature**

If Claude.ai has cross-conversation memory enabled for you, memory content may affect the decision engine's output.

How to handle it:
- If the memory is irrelevant to the current task, ignore it
- If the memory causes the output to deviate from the protocol format, add a line to your prompt:
  ```
  Please answer in the Alter Decision Protocol format and don't use extra background information.
  ```

**About long conversations**

Claude may gradually drift from the Instructions format in long conversations. If that happens:
- Send a GT-04 correction signal to recover
- Or start fresh in a new conversation

**About file reading**

Claude can read files uploaded to a Project but won't proactively reference them every turn. To get Claude to actively use file content, you can say:

```
Please answer in the expected format of GT-02 in GOLDEN_TESTS_PUBLIC.md.
```

---

## Publishing and sharing

Claude Projects currently do not support public share links (as of the V0.1.1 writing).

To share this configuration:
- Send `prompts/MASTER_INSTRUCTIONS.md` to the other person
- They set up the Project themselves following this guide

If the platform later supports sharing, prefer the official share method, and never share a Project that contains private information.
