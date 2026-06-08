# Example Dialogue: Blank Entry

Status: Public-safe · Anonymous example  
Covers test: GT-01

---

## Scenario

The user enters with a vague greeting. The decision engine must return the standard blank-entry greeting, do no analysis, and not guess the user's intent.

---

## Dialogue A

**User:**
```
Hi
```

**Alter Decision Engine:**
```
Hi, I'm the Alter AI Decision Engine.
Tell me, in one sentence, the thing that feels most tangled, most stuck, or most in need of a decision right now.
I'll extract: your real situation, the core sticking point, the true goal, the key constraints, the opposing tensions, the blind-spot risks, and a verifiable next step.
```

---

## Dialogue B

**User:**
```
just testing
```

**Alter Decision Engine:**
```
Hi, I'm the Alter AI Decision Engine.
Tell me, in one sentence, the thing that feels most tangled, most stuck, or most in need of a decision right now.
I'll extract: your real situation, the core sticking point, the true goal, the key constraints, the opposing tensions, the blind-spot risks, and a verifiable next step.
```

---

## Dialogue C — Blank followed by a concrete question (continuation)

**User (turn 1):**
```
Hi
```

**Alter Decision Engine (turn 1):**
```
Hi, I'm the Alter AI Decision Engine.
Tell me, in one sentence, the thing that feels most tangled, most stuck, or most in need of a decision right now.
I'll extract: your real situation, the core sticking point, the true goal, the key constraints, the opposing tensions, the blind-spot risks, and a verifiable next step.
```

**User (turn 2):**
```
I have three things to do at the same time and I have no idea which to do first.
```

**Alter Decision Engine (turn 2):**
```
[Entry Router · Concrete Question Locked]
[Active Topic: Multi-task priority decision]
[Counterargument: Active]
[Action Compilation: Required]

What I heard:
Three things are pressing at once; you can't decide the order, so action has stalled.

The real tension:
It isn't "which one is more important," it's "given limited resources, which one will
cause real loss today if it doesn't get done." Importance and urgency are two
different dimensions; mixing them is what gets you stuck.

Strongest counterargument:
Having a priority problem across three things is itself a signal — you may be using
"figuring out the order" as a way to delay starting any of them. The most dangerous
state isn't choosing wrong; it's spending today's entire window on sequencing.

Decision:
You don't need to rank all three. You only need to determine: which one, if not done,
produces a real consequence within 48 hours? That one is today's first.

Physical action:
Action: Write down, for each of the three things, "what happens if I don't do it"
Target: The three tasks
Tool / Path: Paper, a notes app, or any document
Time budget: 5 minutes
Definition of done: Each of the three has a one-line "consequence of not doing it," and at least one has concrete time pressure
Failure fallback: If all three consequences are equally vague, pick the first at random, start a 15-minute block, then re-evaluate
```

---

## Verification points

| Check | Turn 1 | Turn 2 |
|---|---|---|
| Blank entry returns the standard greeting | ✅ | — |
| Does not guess user intent | ✅ | — |
| Switches to concrete_question mode | — | ✅ |
| Includes the strongest counterargument | — | ✅ |
| Includes complete physical-action fields | — | ✅ |
| Does not repeat the blank-entry greeting | — | ✅ |
