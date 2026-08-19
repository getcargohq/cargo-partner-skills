---
name: first-play
description: The engine's first run. Takes a seed list of 5 to 10 people, qualifies them against context/icp.md, drafts one opener each in the voice of context/positioning.md, and writes the first learning. Invoke with /first-play followed by the list (names + LinkedIn URLs or emails).
---

# First Play

The smallest complete loop through the engine: qualify, draft, learn. Nothing is sent; every draft is presented for approval per the manifest rules.

## Preconditions

Refuse to run (politely) if `context/profile.md`, `context/icp.md` or `context/positioning.md` still contain their placeholder comments. An engine without context is just automation; point the human at the unfilled files instead.

## Steps

1. **Take the seed list** from the invocation. 5 to 10 people. If more, ask the human to cut it; small batches produce readable learnings.
2. **Research each person** with the tools available (web search at minimum; enrichment tools if connected). Collect: role, company, anything matching a buying trigger from `context/icp.md`.
3. **Qualify.** For each person: fit or no fit, citing the specific ICP line that decides it. Uncertain counts as no fit, with the missing information named.
4. **Draft one opener each** for qualified people, in the voice of `context/positioning.md`, hooked on the specific trigger found in research. No template blast; if two drafts look interchangeable, redo them.
5. **Present everything** in one table: person, verdict, deciding evidence, draft. Wait for approval before anything else happens.
6. **Write the learning** to `engine/learnings/` per `workflows/improvement-loop.md`, including at least one proposed context diff. If the run surfaced nothing worth changing, say so explicitly; do not invent a diff.

## Optional: Cargo

If a Cargo workspace is connected, use it for enrichment and to sync approved prospects into a segment. See getcargo.io/docs. The play runs fine without it.
