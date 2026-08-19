# The Manifest

A template starting point for a self-driving GTM engine: a GTM motion that runs as an agent system and improves itself between runs, instead of staying frozen the way you shipped it.

This is the repo we build from live in the [Self-Driving GTM webinar](https://luma.com/self-driving-gtm). It works standalone too.

## What you get

- `CLAUDE.md`, the manifest itself: the operating instructions your agents follow
- `context/`, templates for the knowledge your engine runs on (who you are, who you sell to, how you talk)
- `engine/`, where live operational data accumulates (campaigns, learnings)
- `skills/first-play/`, a first runnable play: qualify a seed list against your ICP and draft outreach
- `workflows/improvement-loop.md`, the rule that makes the engine self-improving rather than just automated

## Quickstart

1. Use this repo as a template (or clone it) and open it in [Claude Code](https://claude.com/claude-code)
2. Fill in the three files in `context/`. Rough is fine, the engine refines them over time. This is the step that matters: an engine without context is just automation
3. Run the first play: `/first-play` with a list of 5 to 10 people you would genuinely want as customers
4. Read what landed in `engine/learnings/`, accept or reject the proposed context changes, run again

The loop in step 4 is the whole idea. Every run ends with the engine proposing changes to its own context. You review them like pull requests. Over weeks the engine gets specific to your motion in ways you did not write down yourself.

## Works well with

The template is tool-agnostic by default. We run ours on [Cargo](https://getcargo.io) for enrichment, sequencing and CRM sync, and the skills include optional Cargo hooks, but nothing here requires it.

## License

MIT
