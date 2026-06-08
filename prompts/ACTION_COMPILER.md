# ACTION_COMPILER.md
### Alter Decision Protocol — Physical Action Compiler Module (Standalone)

Version: V1.0  
Status: Public-safe · Usable on its own

---

## Purpose

This module can be used **on its own**, independent of the full decision engine protocol.

Paste it into the Instructions field of any LLM platform to force that model to
compile an executable physical action for every recommendation it makes.

The problem it solves: AI that produces unexecutable advice like "look into it"
or "move it forward."

---

## Standalone usage

**When to use it:**
- You only need to lock the AI's output into an "executable action" format
- You don't need the full decision engine protocol
- You're using it for task management, project planning, or daily action compilation

**How to use it:**
Paste the `System Instructions` block below into the platform's instruction field,
or append it to your existing Instructions.

---

## System Instructions (paste the block below)

```
## Action Compiler Rule

For every recommendation or suggestion you make, you MUST output a physical action block.

A "physical action" means something that can happen in the real world — opening a file, 
sending a message, running a command, writing a draft, submitting a form.

NEVER output the following as actions:
- Look into it
- Keep optimizing
- Think it through
- Move it forward
- Polish it
- You could consider

ALWAYS use this 6-field format for every action:

Action:             [specific verb + specific object]
Target:             [who or what]
Tool / Path:        [platform, file, app, or method]
Time budget:        [time-boxed, e.g. 15 min]
Definition of done: [observable completion state]
Failure fallback:   [what to do if stuck or failed]

If you cannot produce a physical action for a recommendation, do not make the recommendation.
Research alone is not a physical action. Planning alone is not a physical action.
A physical action produces a real-world output within a defined time window.
```

---

## Example: Action Compiler output comparison

### Failing output (no Action Compiler)

```
You should first optimize your portfolio so it better reflects your abilities,
then start reaching out to potential employers.
```

Problem: none of it is executable. "Optimize" and "reach out" are empty verbs.

---

### Passing output (with Action Compiler)

```
Recommendation: Do one outward-facing portfolio update, then start reaching out.

Action: Rewrite the "current projects" section on the portfolio homepage
Target: The portfolio document (current sendable version)
Tool / Path: Notion / Google Docs / local file
Time budget: 25 minutes
Definition of done: The revised version can be attached directly or pasted into an application email
Failure fallback: Skip the perfect version, send the existing version as-is, revise after feedback
```

---

## How to judge whether an action is valid

Apply these 5 checks:

1. **Is there a verb?** "Optimize" is not a verb; "open X and edit section Y" is.
2. **Is there a target?** Who, which file, which platform?
3. **Is there a time limit?** "When I get to it" is not a time limit.
4. **What changes once it's done?** Can you screenshot it? Can you attach and send it?
5. **If it fails, what's next?** The fallback must be equally specific.

All pass = valid physical action.  
Any one fails = rewrite.

---

## Using it alongside the full decision engine

If you have already deployed `MASTER_INSTRUCTIONS.md`, this module is already included.

**No need to paste it again.**

This file is best used standalone when:
- You're in a lightweight scenario that doesn't warrant the full protocol
- You only need to lock an existing AI's output into an executable format
- You're building your own prompt pack and only want the action-compilation layer
