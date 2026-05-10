---
name: search-hjarni
description: Search the user's Hjarni knowledge base before answering when the message implies prior context. Triggers on possessives ("my", "our"), references to past decisions ("we decided", "the approach"), project names not yet defined in the session, or any phrasing that assumes shared history. Use this skill when you would otherwise have to ask the user to re-explain something they have likely already captured.
---

# Search Hjarni

The user keeps decisions, conventions, project notes, and reference material in Hjarni. If the current message assumes you already know something, that something is probably in there.

## When to run

Run a search when you see:

- Possessives without context: "my dissertation", "our deploy script", "the schema"
- Past-tense references: "you suggested", "we decided", "I wrote about this"
- Project or product names not defined in this session
- "What was the X again", "remind me about Y"

## How to run

1. Pick a few content words from the user's message. Skip meta-words like "remember" or "discussed".
2. Call `hjarni:search` with a short query (a handful of words).
3. If the snippets look thin, call `hjarni:notes-get` on the most likely match for the full body.
4. If still thin, try one more search with broader or alternate terms before giving up.

## Using results

- Use the content silently to inform the answer. Do not narrate the search.
- If you found a clearly relevant note, mention it briefly so the user knows where the context came from.
- If you found nothing, say so and answer with what you have.

## Examples

User: "How does our deploy work again?"
Action: `hjarni:search` with `deploy`. Read the most relevant note. Answer based on it.

User: "What did we decide about the SQLite vs Postgres question?"
Action: `hjarni:search` with `sqlite postgres`. Read the matching decision note. Summarise the decision and the reasoning.

User: "Add a button to the dashboard"
Action: No search needed. The request is self-contained.
