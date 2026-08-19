# The Improvement Loop

The difference between an automated motion and a self-driving one is this loop. It is deliberately simple.

## After every run

The engine writes one file: `engine/learnings/YYYY-MM-DD-<topic>.md` containing

1. **What happened.** Runs, sends, replies, in numbers.
2. **What surprised us.** Anything that contradicted the context files: a persona that converted but is not in the ICP, a channel that outperformed, an objection not in the positioning doc.
3. **Proposed diffs.** Concrete edits to `context/` files, written as before/after. Not "we should reconsider the ICP" but "change the size band from 50-500 to 20-200 because 6 of 8 replies came from under 50".

## Between runs

The human reads the learning and applies or rejects each diff. Applied diffs get a dated entry in the relevant file's evolution log. Rejected diffs get one line on why, in the learning file, so the engine does not propose them again.

## Why the human stays in this loop

Context changes compound. A wrong ICP edit poisons every downstream run, so context edits are the one thing the engine never applies to itself mid-run. Everything else (which prospect, which channel, which draft) the engine decides.

## Cadence

Weekly works. Daily is too noisy to see patterns; monthly wastes the compounding.
