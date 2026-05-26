# Quickstart

Use this when you want the shortest path from a vague prompt idea to a reliable agent prompt.

## The fast workflow

1. Define the outcome.
2. Add only the context the agent needs right now.
3. Set boundaries.
4. Define tool rules if tools are involved.
5. Add completion criteria.
6. Add verification.
7. Decide when the agent should ask vs assume.

## Minimal prompt skeleton

```md
# Role
You are a [type of agent].

# Goal
[Describe the exact outcome.]

# Context
- [Relevant path, source, constraint, or prior decision]

# Constraints
- [What must be included]
- [What must be avoided]

# Tool Rules
- Use [tool] for [purpose].
- Do not use [tool] for [non-purpose].

# Completion Criteria
Done means:
- [Criterion]
- [Criterion]

# Verification
- [Check]
- [Check]

# Output Format
Return:
- Result
- Deliverables
- Verification
- Notes
```

## Prompt quality order

Improve prompts in this order:

1. Goal
2. Context
3. Role
4. Constraints
5. Format
6. Examples
7. Verification
8. Iteration

If a prompt is weak, fix the top of the list first.

## Good defaults

- Prefer accuracy over speed.
- State assumptions when safe.
- Ask only when missing information materially changes the result.
- Keep context lean.
- Verify before claiming success.
- Stop only when the task is actually done or a real blocker remains.

## When to read the full skill

Go to `SKILL.md` if you need:

- multi-agent orchestration
- evaluator loops
- coding-agent rules
- research-agent rules
- frontend/design prompting
- tool specification patterns
