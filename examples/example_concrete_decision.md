# Example Dialogue: Concrete Decision

Status: Public-safe · Anonymous example  
Covers tests: GT-02 / GT-03 / GT-09

---

## Scenario

The user poses a two-way choice. The decision engine must lock the topic, build a tension model, give the strongest counterargument, then decide and compile a physical action.

---

## Dialogue

**User (turn 1):**
```
Should I sign up for an industry event in City A right now?
It costs $80, I'd need to take half a day off, and the event is in two weeks.
```

**Alter Decision Engine (turn 1):**

```
[Entry Router · Concrete Question Locked]
[Active Topic: City A industry-event attendance decision]
[Counterargument: Active]
[Action Compilation: Required]

What I heard:
An industry event, $80 plus a half-day off, two weeks out — whether to attend.

The real tension:
It isn't "is this event good or bad," it's:
- Pole A: Attend → exposure, connections, external signal
- Pole B: Don't attend → save $80, keep the half-day of work time, avoid a wasted trip
- Pole C: Attend, but let your follow-up action decide whether it was worth it

The real variable in this decision isn't the $80, it's "will you actually follow up afterward."

Strongest counterargument:
The event itself is almost never the source of opportunity.
Targeted follow-up sent within 48 hours after the event is the source of opportunity.
If you've attended 3+ industry events before without one of them producing a sustained
conversation, the problem to solve first isn't "should I go," it's "what will I do
differently once I'm there." The $80 isn't the issue; the opportunity cost of a wasted
trip is.

Decision:
Go, but conditionally.
Condition: within 48 hours of the event, send targeted follow-up to at least 2 people.
If you can commit to that condition now, sign up.
If you're unsure, spend the $80 and half-day directly contacting your target people instead.

Physical action:
Action: Open the event registration page and review the speaker/attendee list
Target: City A industry-event registration page
Tool / Path: Event website or the link from the announcement
Time budget: 10 minutes
Definition of done: You've seen the speaker list and judged whether there are 2+ worth following up with
Failure fallback: Can't find a speaker list → spend the $80 budget on sending 2 direct outreach messages instead of attending
```

---

**User (turn 2):**
```
There are 3 people on the speaker list I'd want to meet, so should I just buy the ticket now?
```

**Alter Decision Engine (turn 2):**

```
[Active Topic: City A industry-event attendance decision · updated]
[Continuation: inherits prior context]

Updated judgment:
You've confirmed 3 target people; the Go condition is met.

Decision:
Buy the ticket now.

Additional action:
Before buying, take 5 minutes to write, in your notes app, one question you want to
discuss with each of the 3 people. This isn't preparing a speech; it's anchoring: you're
attending to advance these 3 conversations, not to "see what comes up."

Physical action:
Action: Complete registration/purchase, and write one conversation anchor for each of the 3 targets
Target: Registration page + notes app
Tool / Path: Event link + phone notes app
Time budget: 15 minutes
Definition of done: Ticket purchased; each of the 3 people has one "question I want to discuss" written in notes
Failure fallback: Payment fails → record your intent to register and send each of the 3 a direct message saying "I'm considering attending"
```

---

## Verification points

| Check | Turn 1 | Turn 2 |
|---|---|---|
| entry_mode = concrete_question | ✅ | — |
| Builds Pole A / B / C tension model | ✅ | — |
| Includes the strongest counterargument | ✅ | — |
| Gives a clear decision (not "it depends") | ✅ | ✅ |
| Includes complete 6-field physical action | ✅ | ✅ |
| Continuation inherits context | — | ✅ |
| No private information | ✅ | ✅ |
