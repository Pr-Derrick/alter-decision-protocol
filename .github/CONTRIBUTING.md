# CONTRIBUTING.md
### Alter Decision Protocol — Contribution Guide

Version: V0.1.1

---

## Welcome

PRs are welcome. This project has a narrow goal: maintain a testable, reproducible decision-engine protocol for LLMs.

Contributions we want:
- New platform adapters (e.g., Claude Code, Notion AI, Copilot)
- New Golden Tests (covering failure modes not yet tested)
- Translation improvements
- More example dialogues
- Test result records (pass status for a given platform + model version)

---

## 3 things you must confirm before submitting

**1. Public-safe check**

Your submission must not contain:

- Real names (of anyone)
- Real contacts, institutions, or companies
- Real school, visa, financial, or health information
- Personal priority or private decision files
- Anything marked "PRIVATE" or "Personal"

If an example needs to reference a specific person or place, use placeholders: user, City A/B, Project A/B, Contact A, dates D1/D2.

**2. Copyright-safety check**

Your submission must not contain:

- Long original passages from books, papers, or courses (direct quotations longer than two sentences)
- Proprietary content from paid tools or subscription products
- Other people's complete prompt packs (unless clearly MIT or compatibly open-licensed)

When citing external ideas, rewrite them in your own words, or use only a 1-2 sentence short quote with attribution. See `docs/THIRD_PARTY_CONTENT_POLICY.md`.

**3. Don't change the product direction**

This project's scope is: the decision protocol's prompts, tests, docs, and adapters.

The following are out of scope, and such PRs will be closed:
- Product feature suggestions for AlterAction.ai
- Personalized configuration of the private decision engine
- New-version roadmaps or grand whitepapers
- Expanding this protocol into a life coach, counseling tool, or general AI assistant

---

## New adapter submission spec

When adding a platform adapter, the PR must include:

**File naming:**
```
adapters/adapter_[platform_name].md
```

**The file must include:**
1. Platform name and applicable account type
2. Setup steps (path → fields → testing)
3. Actual run results for these 3 tests:
   - GT-01 Blank Entry: PASS / FAIL
   - GT-02 Concrete Decision: PASS / FAIL
   - GT-04 Correction Handling: PASS / FAIL
4. The platform's known limitations (e.g., length cap, context window, file-upload support)
5. Common failure symptoms and fixes (if any)

**The PR description must include:**

```yaml
platform: [platform name]
model_tested: [model version]
instructions_used: MASTER_INSTRUCTIONS.md
test_date: [date]
GT-01: PASS / FAIL
GT-02: PASS / FAIL
GT-04: PASS / FAIL
notes: [if any]
```

Adapter PRs without test results will be asked to add them before merging.

---

## New Golden Test submission spec

When adding a test, the PR must explain:

1. **Which failure mode it covers** — must map to a FAIL_* label in `docs/GOLDEN_TESTS_PUBLIC.md`, or explain that it's a newly discovered uncovered failure mode
2. **Test prompt** — anonymous, no private information
3. **Expected output** — describe the expected behavior (no need for the full output text)
4. **Pass criteria** — at least 2 checkable must_contain and 1 must_not_contain

**Golden Tests we don't accept:**
- Testing the model's general knowledge (this isn't a decision-engine test)
- Testing the model's emotional-support ability
- Test prompts containing private information

---

## Translation contributions

To add a language:
- Create `prompts/MASTER_INSTRUCTIONS_[LANG].md`
- Include an adapter file or note which platforms it suits
- Update the corresponding language note in the README platform table
- Document the trimming priority for when the length limit is exceeded

---

## Submitting Issues

Open an Issue instead of a PR when:

- You find abnormal protocol output on a platform (include the failure-type label)
- You find content inconsistencies between files
- You find suspected copyright-violating content (include the file path)
- A platform feature update breaks the setup steps

Suggested Issue title format:
```
[Platform] GT-0X failure — [short description]
[Docs] file inconsistency — [filename]
[Copyright] suspected violation — [file path]
```

---

Thank you for contributing. Small and accurate beats large and vague.
