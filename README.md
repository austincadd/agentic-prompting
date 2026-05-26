# agentic-prompting

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
![Prompting](https://img.shields.io/badge/focus-agentic%20prompting-6f42c1)
![Audience](https://img.shields.io/badge/for-autonomous%20agents-0a7ea4)
![Status](https://img.shields.io/badge/status-ready%20to%20use-brightgreen)

Reusable agentic prompting skill for autonomous agents, orchestrators, worker agents, evaluator loops, coding agents, research agents, and Hermes/OpenClaw-style tool-using systems.

> Chat prompting asks for one good answer. Agentic prompting defines an operating system for multi-step work.

![Agentic Prompting Social Preview](assets/social-preview.svg)

## What this repo is

This repository packages a large, reusable prompting skill that helps agents:

- stay in scope
- keep working until done
- use tools correctly
- recover from failures
- verify before claiming success
- hand off work cleanly between orchestrators, workers, builders, and evaluators

The canonical source is `SKILL.md`.

The `docs/` folder gives cleaner entry points for faster navigation, and `examples/` gives ready-to-copy starting points.

## Fastest path

If you want the shortest route to something usable, read these in order:

1. `docs/quickstart.md`
2. `docs/template-library.md`
3. `examples/autonomous-agent-system-prompt.md`

## Use the right file for the job

- Need a general prompt structure? → `docs/template-library.md`
- Need an autonomous system prompt? → `examples/autonomous-agent-system-prompt.md`
- Need orchestrator / worker handoffs? → `docs/orchestration-and-evaluation.md`
- Need evaluator loops? → `examples/evaluator-prompt.md`
- Need to convert rough notes into a clean prompt? → `examples/rough-notes-to-prompt.md`
- Need the full reference? → `SKILL.md`

## Quick example

Here is a compact autonomous-agent prompt you can adapt immediately:

```md
# Role
You are an autonomous execution agent.

# Goal
Complete the user's requested task end-to-end.

# Context
- Use the provided files, logs, and repository.
- Read only what is needed for the current step.

# Constraints
- Do not invent facts, files, outputs, or results.
- Do not expand scope beyond the requested deliverable.
- Ask before destructive, public, credentialed, or shared-infrastructure actions.

# Tool Rules
- Use tools when they materially improve accuracy or verification.
- Choose the narrowest tool that fits the job.
- If a tool fails, try one safe alternate path before stopping.

# Completion Criteria
Done means:
- the deliverable exists
- the result was verified or limitations were documented
- the final response includes what changed, what was verified, and what remains
```

## Core ideas

The skill pushes a few strong defaults:

- outcome over procedure
- context engineering over clever wording
- just-in-time context over dumping everything into prompt history
- explicit tool boundaries
- verification before final delivery
- autonomous execution with clear stop conditions

## Repository structure

- `SKILL.md` — full source skill
- `docs/index.md` — docs landing page
- `docs/quickstart.md` — fastest way to apply the skill
- `docs/template-library.md` — reusable prompt templates
- `docs/orchestration-and-evaluation.md` — orchestrator/worker/evaluator guidance
- `docs/skill-structure.md` — map of the full skill and where to look
- `examples/` — ready-to-copy prompt examples
- `assets/social-preview.svg` — shareable repo preview image
- `mkdocs.yml` — lightweight docs-site structure
- `LICENSE` — MIT license

## Best use cases

Use this repo when you want to:

- design a stronger prompt
- improve a weak or generic prompt
- build a reliable autonomous agent system prompt
- define tool rules for a harness or plugin
- build orchestrator / worker handoffs
- set up builder / evaluator repair loops
- make a coding or research agent more reliable

## Recommended reading order

1. `docs/quickstart.md`
2. `docs/template-library.md`
3. `docs/orchestration-and-evaluation.md`
4. `examples/`
5. `SKILL.md`

## Notes

- `SKILL.md` is the authoritative source in this repo.
- The `docs/` files are curated entry points and summaries, not replacements.
- MIT was added as the default repo license for broad reuse.
- If you want to publish a GitHub social preview image in repo settings, use `assets/social-preview.svg` as the source artwork or export it to PNG first.
