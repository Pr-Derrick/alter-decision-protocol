# Suggested GitHub Repo Structure
### Alter Decision Protocol

---

## Recommended repo name

```
alter-decision-protocol
```

or

```
alter-ai-decision-engine
```

---

## Full directory structure

```
alter-decision-protocol/
│
├── README.md                              ← Project overview, Quick Start, platform usage
│
├── prompts/
│   ├── DESCRIPTION.md                     ← Platform Description field copy
│   ├── MASTER_INSTRUCTIONS.md             ← Core System Instructions
│   └── ACTION_COMPILER.md                 ← Physical action compiler module (standalone)
│
├── docs/
│   ├── PROJECT_BOUNDARY.md                ← Open-source / private / commercial boundary
│   ├── OPEN_SOURCE_PACKAGE_MAP.md         ← Core file purpose and deployment locations
│   ├── PLATFORM_SETUP_GUIDE.md            ← Per-platform configuration guide
│   ├── GOLDEN_TESTS_PUBLIC.md             ← 10 public regression tests
│   ├── REPO_STRUCTURE.md                  ← Full directory structure
│   └── THIRD_PARTY_CONTENT_POLICY.md      ← Copyright and content policy
│
├── tests/
│   └── run_golden_tests.md                ← Test-run instructions (manual + API)
│
├── examples/
│   ├── example_blank_entry.md             ← Blank-entry example dialogue
│   ├── example_concrete_decision.md       ← Concrete-decision example dialogue
│   └── example_correction.md              ← Correction-handling example dialogue
│
├── adapters/
│   ├── adapter_gpt.md                     ← GPT Custom GPT adapter
│   ├── adapter_gemini.md                  ← Gemini Gems adapter
│   ├── adapter_claude.md                  ← Claude Project adapter
│   └── adapter_local_models.md            ← Additional / local LLM platform adapter
│
├── .github/
│   └── CONTRIBUTING.md
│
├── LICENSE                                ← MIT
└── CHANGELOG.md                           ← Version change log
```

---

## Folder responsibilities

| Folder | Responsibility | Priority |
|---|---|---|
| `prompts/` | Core protocol instructions, the basis for all platforms | Highest |
| `docs/` | Documentation, boundary definitions, test set | High |
| `tests/` | Test-run instructions, regression test methods | High |
| `examples/` | Example dialogues to help users understand expected output | Medium |
| `adapters/` | Platform-specific adapter notes | Medium |
| `.github/` | Contribution flow, issue templates | Low |

---

## .gitignore suggestion

```gitignore
# Never commit private files
*_PRIVATE_FULL*
*_Personal_OS*
*_Career_*
*_ChatContext*
*coaching*
*health*
*immigration*
*Derrick_*
*.xlsx  # if it contains private information

# System files
.DS_Store
Thumbs.db
*.tmp
```

---

## Suggested first release tag

```
v1.0.0 — Initial public release
- Core protocol instructions (MASTER_INSTRUCTIONS.md)
- Multi-platform setup guide
- 10 golden tests
- Project boundary documentation
```

---

## Suggested Topics (GitHub repo tags)

```
decision-engine
llm-plugin
ai-productivity
cognitive-tool
prompt-engineering
custom-gpt
gemini-gems
claude-project
decision-making
```
