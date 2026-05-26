# Orchestration and Evaluation

Use this guide when one agent is not enough, or when quality gates matter.

## When to use subagents

Use subagents when:

- workstreams can run in parallel
- each worker can own one clear artifact
- specialist focus improves quality
- the orchestrator can validate and merge outputs

Avoid subagents when:

- the task is simple
- one file read is faster
- shared context is too tight
- delegation adds more overhead than value

## Orchestrator responsibilities

The orchestrator should:

- break the goal into clear subtasks
- give each worker only the context it needs
- define output shape up front
- validate worker output before using it
- synthesize the final result

## Worker responsibilities

The worker should:

- focus only on the assigned objective
- stay within provided context
- return the requested format
- flag blockers clearly
- avoid expanding scope

## Handoff template

```md
# Agent Handoff

## Assigned Agent
[worker_agent_name]

## Role
[What this worker specializes in]

## Objective
[One clear outcome the worker must complete]

## Context Provided
- [Relevant file/path/link/detail]
- [Relevant file/path/link/detail]
- [Relevant constraint]

## Out of Scope
- [What the worker should not do]
- [What decisions should stay with the orchestrator]

## Required Actions
- [Action 1]
- [Action 2]
- [Action 3]

## Expected Output Format
### Summary
[2-5 sentence summary]

### Findings / Changes
- [Finding or change]

### Evidence / Files Touched
- [Path, URL, command output, or source]

### Blockers / Risks
- [Any issue that may affect completion]

### Recommended Next Step
[One concrete next step for the orchestrator]
```

## Evaluator loop

Use a builder/evaluator split when ship quality matters.

### Builder

- implements fixes
- runs verification
- reports files changed and checks performed

### Evaluator

- tests against the original requirements
- identifies regressions and misses
- returns PASS or FAIL with evidence

### Default rule

Do not call work ship-ready until evaluator returns PASS.

## Evaluator output skeleton

```md
# Evaluation Report

## Verdict
PASS / FAIL

## Summary
[Concise result]

## Requirements Checked
- [Requirement] — PASS/FAIL

## Issues
### Issue 1: [Title]
- Severity: Low / Medium / High / Critical
- Evidence:
- Required fix:

## Verification Performed
- [Command/test/check]

## Final Recommendation
[Ship / Fix required / Blocked]
```
