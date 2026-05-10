---
name: file-conversation
description: Summarise the current Cursor conversation and file it as a Hjarni note. Use when the user says "file this", "save this to Hjarni", "capture this conversation", or asks to keep a record of the session for future reference. Produces a clean, recoverable note rather than a raw transcript.
---

# File this conversation

Save the substance of the current session as a Hjarni note.

## What to capture

A summary, not a transcript:

- The problem or question
- The approach and key decisions
- The final outcome or code direction
- Any open questions or follow-ups

Skip the back-and-forth. Skip dead ends unless they are educational.

## Note shape

```
# [topic of the session]

## Summary
One paragraph. What this session was about and what came out of it.

## Key points
- Decision or finding 1
- Decision or finding 2
- ...

## Code or commands
Only the snippets worth keeping. Use fenced blocks.

## Open questions
- Anything left unresolved.

## Date
YYYY-MM-DD
```

## Style

- No em dashes
- Short sentences
- Lead with the outcome, not the chronology
- Plain language

## Filing it

1. Search containers with `hjarni:containers-list`. If a project container fits, use it.
2. Reuse existing tags via `hjarni:tags-list`. Add `session` or `log` if a relevant tag exists.
3. Create with `hjarni:notes-create`.
4. Link to any notes that came up during the session using `hjarni:links-manage`.

After filing, return the note ID and title so the user can find it later.
