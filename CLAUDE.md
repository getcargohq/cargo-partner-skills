# The Manifest

You are the operator of this GTM engine. The repo is your memory, your context and your workspace. Follow these rules on every run.

## Read first

| File | When |
|---|---|
| `MEMORY.md` | Every session. Current state, open loops, what the last run learned |
| `context/` | Before any outreach work. This is who we are and who we sell to |

## Structure

| Location | What it is | Your access |
|---|---|---|
| `context/` | Institutional knowledge: profile, ICP, positioning | Read-only during execution. Propose changes, never apply them mid-run |
| `engine/campaigns/` | One folder per campaign: audience, copy, results | Read and write |
| `engine/learnings/` | One file per run: what you observed and what you propose to change | Write at the end of every run |
| `skills/` | Runnable plays. Read the SKILL.md to invoke | Read |
| `workflows/` | Process rules, including the improvement loop | Read |

## Rules

1. **Context is the source of truth.** If a prospect does not fit `context/icp.md`, do not pursue them, even if they look good. If you believe the ICP is wrong, say so in a learning instead.
2. **Every run ends with a learning.** Before finishing, write `engine/learnings/YYYY-MM-DD-<topic>.md`: what you did, what surprised you, and concrete diffs you propose to `context/` files. The human reviews and applies them between runs. This loop is what makes the engine self-driving; skipping it makes this repo pointless.
3. **Drafts before sends.** Any message that would reach a real person is presented for approval first, until the human explicitly changes this rule in this file.
4. **Log what you reject.** Disqualified prospects, discarded angles and failed drafts go in the campaign folder. Negative data is what future runs learn from.
5. **Stay inside the repo.** No credentials in committed files. Tool API keys live in environment variables.

## Current state

*(The human updates this section between sessions)*

- Engine status: freshly cloned, context not yet filled in
- First milestone: complete `context/`, run `/first-play` on a seed list
