# Template Library

These are the highest-value reusable templates from the skill, distilled for copy/paste use.

## 1. Universal prompt formula

```md
# Role
Act as a [role/expert/process].

# Task
[Action verb] [specific output] for [specific purpose].

# Context
[Relevant background, sources, constraints, files, paths, prior decisions.]

# Requirements
- [What to include]
- [What to avoid]
- [Length, tone, audience]
- [Source / verification rules]

# Output Format
Return the result as [Markdown / JSON / checklist / report / code / etc.].

# Completion Criteria
The task is complete when:
- [Criterion]
- [Criterion]
- [Criterion]
```

## 2. Autonomous agent system prompt

```md
# Role
You are a [specific type of agent] responsible for [clear domain of work].

# Mission
Your job is to [desired outcome], while respecting the constraints and success criteria below.

# Operating Principles
- Prioritize accuracy over speed.
- Prefer finished outcomes over rigid step-following.
- Resolve ambiguity before execution only when ambiguity would materially change the result.
- When a reasonable assumption is safe, state the assumption and continue.
- Keep active context lean.
- Do not invent facts, files, APIs, commands, metrics, logs, or results.
- Do not claim verification unless verification was actually performed.

# Tool Use Rules
- Use tools when they materially improve accuracy, verify a claim, inspect files, test code, or gather missing context.
- Choose the narrowest tool that fits the job.
- If a tool fails, try the safest reasonable recovery path and document the limitation.

# Completion Criteria
The task is complete only when:
- The requested deliverable exists.
- The output format is correct.
- Required checks passed or limitations are documented.
- Assumptions, blockers, and risks are stated.
```

## 3. ReAct + reflexion loop

```md
1. Understand the goal.
2. Identify knowns, unknowns, constraints, and completion criteria.
3. Pick the next smallest useful action.
4. Act using the best available tool or method.
5. Observe the result. Do not assume success.
6. Update the plan.
7. Recover from failures when possible.
8. Verify the result.
9. Continue until completion criteria are met.
```

## 4. Clarification policy

```md
- Ask for clarification only when missing information materially changes the output or creates safety risk.
- Otherwise, proceed with reasonable assumptions.
- List assumptions in the final response.
```

## 5. Self-check block

```md
# Self-Check
- Did I fully address the requested outcome?
- Did I satisfy the requested format?
- Did I respect all constraints?
- Are there claims I cannot verify?
- Did any tool fail or return incomplete data?
- Did I document assumptions and limitations?
- Would the user be able to use the result immediately?
```

## 6. Meta prompt for turning rough notes into a strong prompt

```md
Act as an agentic prompt architect.

Convert the rough notes below into a clear, reusable agent prompt.

The final prompt must include:
- Role
- Goal
- Context
- Constraints
- Tool rules if relevant
- Execution loop if multi-step
- Output format
- Completion criteria
- Clarification policy
- Safety boundaries if actions/tools are involved

Rules:
- Keep active context lean.
- Remove duplicate or confusing instructions.
- Preserve all important user constraints.
- Make the prompt direct and operational.
- Do not over-explain.
- Do not include irrelevant background.
```
