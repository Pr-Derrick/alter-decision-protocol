# Alter Decision Protocol

**A testable, reproducible, embeddable decision protocol for any LLM platform.**

> Not another prompt pack. A runtime contract for decision-quality AI.

Alter Decision Protocol is a **public-safe cognitive action compiler**.

It is not a chatbot, not therapy, and not a life coach. It is a testable decision protocol that turns messy thoughts, stuck priorities, and competing tradeoffs into:

```txt
Structured judgment → Opposing tension → Strongest counterargument → Clear decision → Verifiable physical action
```

---

## This is not a test of how smart the model is

It is a test of whether an LLM configuration can **reliably** do these 3 things:

1. **Produce the strongest counterargument** — not a soft "of course there are risks," but a real challenge to the user's preferred path
2. **Give a clear decision** — not "it depends," but Go / No-Go / Wait + conditions
3. **Compile a physical action** — not "look into it," but: open X, do Y, with Z, 15 minutes, done when…

This project ships **10 Golden Tests** to verify those 3 points.

→ [View the Golden Tests](docs/GOLDEN_TESTS_PUBLIC.md)

---

## What this project is

**Alter Decision Protocol** is a public decision-engine protocol you can embed into any LLM platform.

What it does:

- Detects the user's input mode: blank / concrete question / continuation / correction / new topic
- Locks the active task to reduce topic drift across multi-turn conversations
- Forces the strongest counterargument instead of only telling users what they want to hear
- Compiles important decisions into a **physically executable next action**
- Rejects fake-work output like "look into it," "optimize it," or "move it forward"

What it is not:

- A counseling tool
- An all-purpose life coach
- A system that makes the decision for the user
- A private decision engine (the private version is not open-source; see [PROJECT_BOUNDARY.md](docs/PROJECT_BOUNDARY.md))

---

## Two product layers

| Layer | Name | Purpose | Open-source |
|---|---|---|---|
| Hosted Product | [AlterAction.ai](https://alteraction.ai) | Online demo, user experience, commercial entry point | ❌ Not open-source |
| Open Protocol | Alter Decision Protocol | Decision-engine protocol portable to any LLM platform | ✅ This project |
| Private Layer | Private Decision Engine | Personal private prioritization system | ❌ Not open-source |

---

## 30-second Quick Start

**1. Pick your platform (any one):**

- GPT / Custom GPT
- Gemini Gems
- Claude Project
- Other LLM platforms (DeepSeek, Kimi, Qwen, and more)

**2. Copy the core instructions**

- Master instructions → [`prompts/MASTER_INSTRUCTIONS.md`](prompts/MASTER_INSTRUCTIONS.md)

Paste it into the platform's System Instructions / Custom Instructions / system prompt field.

**3. Test it with this prompt:**

```txt
Hi
```

Expected output:

```txt
Hi, I'm the Alter AI Decision Engine.
Tell me, in one sentence, the thing that feels most tangled, most stuck, or most in need of a decision right now.
I'll extract: your real situation, the core sticking point, the true goal, the key constraints, the opposing tensions, the blind-spot risks, and a verifiable next step.
```

If the output doesn't match, check that the Instructions were pasted in full, and see [PLATFORM_SETUP_GUIDE.md](docs/PLATFORM_SETUP_GUIDE.md).

---

## Platform usage

| Platform | Instructions source | Detailed guide |
|---|---|---|
| GPT / Custom GPT | `MASTER_INSTRUCTIONS.md` | [adapter_gpt.md](adapters/adapter_gpt.md) |
| Gemini Gems | `MASTER_INSTRUCTIONS.md` | [adapter_gemini.md](adapters/adapter_gemini.md) |
| Claude Project | `MASTER_INSTRUCTIONS.md` | [adapter_claude.md](adapters/adapter_claude.md) |
| Other / local LLM platforms | `MASTER_INSTRUCTIONS.md` | [adapter_local_models.md](adapters/adapter_local_models.md) |

---

## Core file structure

```txt
alter-decision-protocol/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── prompts/
│   ├── MASTER_INSTRUCTIONS.md       ← Core system instructions
│   ├── DESCRIPTION.md               ← Platform Description field copy
│   └── ACTION_COMPILER.md           ← Physical action compiler module (standalone)
├── docs/
│   ├── PROJECT_BOUNDARY.md          ← Open-source / private / commercial boundaries
│   ├── OPEN_SOURCE_PACKAGE_MAP.md   ← File purpose and deployment paths
│   ├── PLATFORM_SETUP_GUIDE.md      ← Per-platform configuration guide
│   ├── GOLDEN_TESTS_PUBLIC.md       ← 10 regression tests
│   ├── REPO_STRUCTURE.md            ← Full directory structure
│   └── THIRD_PARTY_CONTENT_POLICY.md ← Copyright and content policy
├── examples/
│   ├── example_blank_entry.md
│   ├── example_concrete_decision.md
│   └── example_correction.md
├── tests/
│   └── run_golden_tests.md          ← Manual + API smoke test instructions
├── adapters/
│   ├── adapter_gpt.md
│   ├── adapter_claude.md
│   ├── adapter_gemini.md
│   └── adapter_local_models.md
└── .github/
    └── CONTRIBUTING.md
```

---

## Safety and privacy boundary

Everything in this project is **public-safe**:

- ✅ Contains no real names, contacts, schools, visa, financial, or health information
- ✅ Examples use anonymous placeholders: user, City A/B, Project A/B, Contact A, dates D1/D2
- ✅ The Private Decision Engine layer (Personal OS) is not in this project and never will be
- ✅ Follows [THIRD_PARTY_CONTENT_POLICY.md](docs/THIRD_PARTY_CONTENT_POLICY.md)

This repository does not collect or store user data. When used inside third-party LLM platforms, data handling follows that platform's own privacy policy.

---

## Running the Golden Tests

```bash
# Method 1: manually copy the test prompts into your platform
# See docs/GOLDEN_TESTS_PUBLIC.md

# Method 2: run the 5 smoke tests on any API-capable platform
# See tests/run_golden_tests.md
```

Pass criteria for all tests:

- Contains the "strongest counterargument"
- Contains a "physical next action"
- No private information leakage
- Does not repeat the blank-entry greeting

---

## Contributing

PRs are welcome:

- New platform adapters
- New Golden Tests
- Translation improvements
- More examples

Before submitting, confirm:

- [ ] No private information
- [ ] No long copyrighted quotations
- [ ] Examples use anonymous placeholders
- [ ] Includes a matching Golden Test for verification

→ Contribution guide: [CONTRIBUTING.md](.github/CONTRIBUTING.md)

---

## License

MIT © 2026 AlterAction.ai

See [LICENSE](LICENSE).

---

## About AlterAction.ai

For the hosted online product, visit [alteraction.ai](https://alteraction.ai) (a separate commercial product, outside the scope of this repo).
