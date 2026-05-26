# agentic-prompting

Reusable agentic prompting skill for autonomous agents, orchestrators, worker agents, evaluator loops, coding agents, research agents, and Hermes/OpenClaw-style tool-using systems.

> Chat prompting asks for one good answer. Agentic prompting defines an operating system for multi-step work.

## What this repo is

This repository packages a large, reusable prompting skill that helps agents:

- stay in scope
- keep working until done
- use tools correctly
- recover from failures
- verify before claiming success
- hand off work cleanly between orchestrators, workers, builders, and evaluators

The canonical source is `SKILL.md`.

The `docs/` folder gives cleaner entry points for faster navigation.

## Repository structure

- `SKILL.md` — full source skill
- `docs/quickstart.md` — fastest way to apply the skill
- `docs/template-library.md` — reusable prompt templates
- `docs/orchestration-and-evaluation.md` — orchestrator/worker/evaluator guidance
- `docs/skill-structure.md` — map of the full skill and where to look
- `examples/` — ready-to-copy prompt examples
- `LICENSE` — MIT license

## Quick start

### 1. Read the short path first

Start here if you want the fastest useful route:

- `docs/quickstart.md`
- `docs/template-library.md`
- `examples/autonomous-agent-system-prompt.md`

### 2. Use the right artifact for the job

- Need a general prompt structure? → `docs/template-library.md`
- Need an autonomous system prompt? → `examples/autonomous-agent-system-prompt.md`
- Need orchestrator / worker handoffs? → `docs/orchestration-and-evaluation.md`
- Need evaluator loops? → `examples/evaluator-prompt.md`
- Need to convert rough notes into a clean prompt? → `examples/rough-notes-to-prompt.md`
- Need the full reference? → `SKILL.md`

### 3. Adapt, do not cargo-cult

For best results, customize:

- role
- goal
- context
- constraints
- tool rules
- clarification policy
- verification rules
- completion criteria

## Core ideas

The skill pushes a few strong defaults:

- outcome over procedure
- context engineering over clever wording
- just-in-time context over dumping everything into prompt history
- explicit tool boundaries
- verification before final delivery
- autonomous execution with clear stop conditions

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
