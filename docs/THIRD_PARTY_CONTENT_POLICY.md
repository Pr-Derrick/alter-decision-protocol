# THIRD_PARTY_CONTENT_POLICY.md
### Alter Decision Protocol — Third-Party Content Policy

Version: V1.0  
Status: Public-safe · Applies to all contributors to this repo

---

## Core principle

Open-source does not mean unlimited use of copyrighted content.

All files in this project — including prompts, docs, examples, tests, and adapters — must comply with the content policy below. Any PR that does not comply will be rejected.

---

## Third-party content rules

### 1. Content that must not be copied

The following **must never appear** in any file in this repo:

- Long original passages from books, papers, or courses (direct quotations longer than two sentences)
- Proprietary content from paid courses, paid tools, or paid subscription products
- Copyrighted framework names presented as this project's "core method" (unless rewritten in your own words with attribution)
- Other people's complete prompt packs or system instructions (unless clearly MIT or similarly open-licensed)
- Song lyrics, scripts, or novel excerpts
- Any original text marked "© All rights reserved"

### 2. Permitted citation styles

The following uses of third-party ideas are permitted:

| Usage | Allowed? | Requirement |
|---|---|---|
| Ideas rewritten in your own words | ✅ | No extra attribution needed unless you quote the original directly |
| Short quotes (within 1-2 sentences) | ✅ | Must cite the source (author/title/year) |
| Concept reference (e.g., "drawing on theory X") | ✅ | Cite the source, do not copy the original text |
| Original passages of 3+ sentences | ❌ | Regardless of attribution |
| Paid-content original text | ❌ | Regardless of source |

### 3. Rules for "persona lenses" (cognitive viewpoints)

This protocol uses "persona lenses" as a narrative entry point (e.g., using someone's mode of thinking to guide judgment).

**Allowed:**
- Re-expressing someone's public ideas in your own words
- Citing the inspiration source ("influenced by X")
- Summarizing a well-known public thinker's core idea into a single viewpoint

**Not allowed:**
- Reproducing the original text of someone's talk, book, or course
- Copying someone's ideas verbatim and binding them to that person's name

**Example:**

Not allowed (copying the original quote):
```
Munger: "Show me the incentive and I'll show you the outcome." [direct quote, more than 1 sentence]
```

Allowed (own rewrite + short quote):
```
Munger lens: incentive structure determines behavior. Before evaluating any plan,
ask: what is the incentive of the person executing it?
```

---

## Copyright notes for AI-generated content

When contributors use AI tools (GPT, Claude, Gemini, etc.) to generate content and submit it:

1. Contributors must confirm the AI-generated content contains no protected third-party text
2. Contributors are responsible for the compliance of what they submit
3. If AI-generated content is found to contain suspected copyrighted passages, it should be rewritten or removed

---

## External idea citation format

To cite external research or ideas in a document, use this format:

```
Source: [author/institution], [work title], [year] (provide a link if publicly accessible)
This passage is the author's own rewrite, not a direct quotation.
```

---

## Data and research citation

To cite statistics or research conclusions:

1. Cite the source (institution, report name, year)
2. Quote only the numbers or conclusions, do not copy original passages
3. If the data may be outdated, add "as of [year], please verify the latest data yourself"

---

## Reporting violating content

If you find suspected copyright-violating content in this repo:

1. Open an Issue noting the file path and the specific content
2. Explain why you believe the content is in violation
3. Maintainers will respond within 5 business days

---

## When this policy does not apply

This policy governs **content citation**, not usage scenarios.

Under the MIT License, anyone may use this protocol's prompts commercially, embed them in their own products, or modify and redistribute them — as long as:

1. They comply with the MIT License terms
2. They do not introduce copyrighted external content into third-party platforms during their own use
3. They comply with the terms of service of any third-party LLM platform they use

---

## Platform terms-of-service note

When deploying this protocol to a third-party LLM platform, data handling and content policy are governed by that platform's terms of service.

This repo is not responsible for:
- The data storage and privacy policies of third-party platforms
- The accuracy of AI-generated content
- The consequences of users acting on AI output for specific decisions

This protocol provides a **decision structure**, not a decision conclusion. Users are responsible for their own decisions.
