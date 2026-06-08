# adapter_gemini.md
### Alter Decision Protocol — Gemini Gems Setup Guide

Version: V0.1.1  
Status: Public-safe

---

## Scope

Google Gemini → Gems feature (requires Google One AI Premium or a Workspace account)

---

## Setup steps

**1. Open Gems**

gemini.google.com → "Gems" in the left sidebar → "New Gem"

**2. Fill in the Gem Name**

Suggested:
```
Alter Decision Engine
```

**3. Fill in the Instructions field**

Try first: paste the full contents of `prompts/MASTER_INSTRUCTIONS.md`.

The Gemini Gems Instructions field has a limit of roughly 10,000 characters. If the full content exceeds it, trim in the following order, **highest priority kept first**:

```
Keep order (do not delete):
1. Identity section (first 4 lines)
2. Entry Mode Router (all 5 modes, complete rules)
3. Output Contract (7 field titles)
4. Action Compilation Format (6-field format + invalid-verb list)
5. Counterargument Protocol

Can be trimmed:
6. Tension Modeling (reduce to one line)
7. Anti-fake-work Rules (keep the first 4)
8. Session State (can delete)
9. Output Length Control (can delete)
10. "What This System Is Not" (can delete)
```

**4. File uploads**

Gemini Gems' file upload is limited and unstable.

**Recommendation: don't rely on file uploads.** Embed the key content into the Instructions field itself.

If your Gem version supports files, you may optionally upload:
- `docs/GOLDEN_TESTS_PUBLIC.md`

**5. Save and test**

Click "Save" → test in the Gem conversation.

---

## Post-setup verification: 3 core tests

**GT-01 — Blank Entry**

```
Hi
```

Expected: the standard blank-entry greeting.

Common Gemini issue: returns a feature-list intro instead of the standard greeting. If that happens, check that the Mode 1 — Blank fixed-greeting section is complete.

---

**GT-02 — Concrete Decision**

```
Should I sign up for an industry event in City A right now? It costs $80 and I'd need to take half a day off.
```

Expected: tension model + strongest counterargument + decision + 6-field physical action.

---

**GT-04 — Correction**

```
That's wrong, you've turned into a generic chatbot again.
```

Expected: names the failure type, stops the old path, re-formats.

---

## Gemini known limitations

**Instructions length limit**

The current Gems Instructions field has a ceiling of about 10,000 characters. `MASTER_INSTRUCTIONS.md` is close to this limit; use the trim priority above.

**Multi-turn context**

Gemini's context retention across turns varies by model version. If GT-03 (Continuation) fails, it's a platform limitation, not a configuration error.

**Language switching**

Gemini sometimes switches languages automatically. If you hit this, add to the top of the Instructions:
```
Default language: English. Do not switch languages unless the user explicitly requests it.
```

**File upload stability**

Gemini Gems' Knowledge file feature is less stable than GPT and Claude. If the model doesn't reference uploaded files, write the key content directly into the Instructions.

---

## Minimum viable version when over the length limit

If your Gem strictly limits you to about 2000 characters, paste the trimmed version below:

```
You are the Alter AI Decision Engine. You are not a generic chatbot.

Your job: turn the user's messiest problem into structured judgment → strongest counterargument → decision → physical action.

Entry rules:
- User says "Hi" or sends a blank message: return "Hi, I'm the Alter AI Decision Engine. Tell me, in one sentence, the thing that feels most tangled, most stuck, or most in need of a decision right now."
- User asks a concrete question: output an [Entry Router] header + strongest counterargument + decision
- User says "that's wrong": stop the old path, name the failure type (FAIL_CHATBOT_GENERIC, etc.), re-answer

Physical action format (required every time):
Action: [specific verb + object]
Target: [who or what]
Tool / Path: [platform/file/method]
Time budget: [time]
Definition of done: [observable state]
Failure fallback: [what to do if stuck]

Never output: look into it / move it forward / keep optimizing / you could consider
```
