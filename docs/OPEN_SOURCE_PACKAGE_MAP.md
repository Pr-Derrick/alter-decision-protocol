# OPEN_SOURCE_PACKAGE_MAP.md
### Alter Decision Protocol — Core File Package Map

Version: V1.0  
Status: Public-safe

---

## Overview

The core of this protocol is made up of **4 files**. Every other file is an extension or adapter of these 4 core files.

| # | File | Purpose | Required |
|---|---|---|---|
| 1 | `prompts/MASTER_INSTRUCTIONS.md` | Core System Instructions | ✅ Required |
| 2 | `prompts/DESCRIPTION.md` | Platform Description field copy | ✅ Required |
| 3 | `docs/GOLDEN_TESTS_PUBLIC.md` | Verifies the protocol runs correctly | ✅ Required |
| 4 | `docs/PLATFORM_SETUP_GUIDE.md` | Per-platform paste instructions | ✅ Recommended |

---

## Core file details

---

### File 1: `prompts/MASTER_INSTRUCTIONS.md`

**Purpose:**  
This is the core of the entire protocol. Once pasted into the System Instructions field of any LLM platform, that platform runs in decision-engine mode.

**Contents:**
- Entry Mode Router (5 entry modes)
- Runtime State Contract (active_topic, session_facts, etc.)
- Output Contract (fields the output must include)
- Action Compilation format
- Anti-fake-work rules
- Counterargument Protocol
- Output length control

**Recommended filename:**
```
MASTER_INSTRUCTIONS.md
```

**Where to copy it:**
- GPT Custom Instructions → Instructions field
- Gemini Gems → System Instructions
- Claude Project → Project Instructions
- Other LLM platforms → System Prompt

**Note:**
- Do not upload the private version
- Do not put any personal information in the Instructions

---

### File 2: `prompts/DESCRIPTION.md`

**Purpose:**  
The short description shown to users on the platform. It tells users what this AI does and does not do.

**Contents:**
- One-line positioning
- Core capability points (3-5)
- What it does not do
- Who it's for

**Recommended filename:**
```
DESCRIPTION.md
```

**Where to copy it:**
- GPT → Description field (~200 chars)
- Gemini Gems → Description
- Claude Project → Project Description
- Other LLM platforms → role/character description

**Note:**
- The Description field usually has a length limit; keep it concise
- Do not describe it as an "AI life coach" or similar

---

### File 3: `docs/GOLDEN_TESTS_PUBLIC.md`

**Purpose:**  
10 standardized tests that verify your platform configuration runs the decision-engine protocol correctly.

**Contents:**
- 10 anonymous test prompts
- The expected output for each test
- Pass criteria (PASS / FAIL logic)
- Common failure-type labels

**Recommended filename:**
```
GOLDEN_TESTS_PUBLIC.md
```

**How to use it:**
- Manually copy each prompt into your platform
- Compare against the expected output
- Record PASS / FAIL

**Note:**
- All tests are anonymous and public-safe
- Do not submit private test prompts to the public repo

---

### File 4: `docs/PLATFORM_SETUP_GUIDE.md`

**Purpose:**  
Per-platform paste instructions describing the specific setup steps for each platform.

**Contents:**
- Step-by-step setup for several platforms
- For each platform: Description / Instructions / Files / what not to upload / test prompt

**Recommended filename:**
```
PLATFORM_SETUP_GUIDE.md
```

---

## Extension files (optional)

| File | Purpose |
|---|---|
| `prompts/ACTION_COMPILER.md` | Extracts the Action Compilation module for standalone use |
| `examples/example_blank_entry.md` | Blank-entry example dialogue |
| `examples/example_concrete_decision.md` | Concrete Question example dialogue |
| `examples/example_correction.md` | Correction-handling example dialogue |
| `adapters/adapter_gpt.md` | GPT-specific adapter notes |
| `adapters/adapter_local_models.md` | Additional / local LLM platform adapter notes |

---

## Deployment path summary

```
Local / GitHub Repo
       ↓
prompts/MASTER_INSTRUCTIONS.md
       ↓ copy & paste
┌──────────────────────────────────────┐
│  GPT · Gemini · Claude               │
│  Other / local LLM platforms         │
└──────────────────────────────────────┘
       ↓ test & verify
docs/GOLDEN_TESTS_PUBLIC.md (10 tests)
       ↓ once passing
launch / share / commercial deployment
```

---

## Maintenance rules

When updating files, follow these principles:

1. Changes to the core files (1-4) require a synced version bump
2. New platform adapters go in the `adapters/` folder and do not modify the core files
3. New tests go in the `tests/` folder
4. Personal private extensions are **never committed** to this repo
