---
name: capture-decision
description: Capture a non-trivial decision, bug fix, or learning as a Hjarni note so future sessions can find it. Use when the user makes a real call (architecture, tradeoff, naming convention, library choice) or solves a problem whose answer was not obvious. Skip for trivial choices or things already documented in code.
---

# Capture a decision

When the user makes a decision worth recovering later, file it in Hjarni.

## When this fires

- Architecture or design tradeoff has been resolved
- A bug was tracked down and fixed in a non-obvious way
- A convention was set (naming, folder structure, error handling)
- A library, tool, or vendor was chosen over alternatives
- A workflow or process was agreed on

## When to skip

- Code changes that are self-explanatory in the diff
- Small refactors or formatting
- Anything already covered by an existing comment, README, or note

## Confirm first

Unless the user clearly asked you to file something, ask:

> "This looks worth capturing. Want me to file a note?"

If yes, proceed. If no, drop it.

## How to write the note

Use this shape:

```
# [decision in one line]

## Decision
The conclusion in one or two sentences.

## Reasoning
Why this choice over the alternatives. Keep it short.

## Context
What problem this solves. Link any related notes.

## Date
YYYY-MM-DD
```

Style:

- No em dashes
- Short sentences
- Plain language, no filler
- Lead with the decision, not the build-up

## Filing it

1. Pick a container with `hjarni:containers-list`. Reuse if possible. Create a new one only if no fit.
2. Pick tags with `hjarni:tags-list`. Reuse existing tags.
3. Create with `hjarni:notes-create`.
4. If this decision builds on or supersedes an earlier note, wire the link with `hjarni:links-manage`.

## Examples

Trigger: "Let's just use SQLite, Postgres is overkill for this."
Action: Confirm, then file under the relevant project container, tag with `decision` and `database`.

Trigger: "Got it. The bug was that the migration ran in a different timezone."
Action: Confirm, then file as a debugging note under the project container, tag with `bug` and the relevant component.
