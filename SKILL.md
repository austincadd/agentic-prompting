---
name: agentic-prompting
description: Use this skill to design, audit, refine, and operate prompts for autonomous agents, orchestrators, worker agents, evaluator loops, coding agents, research agents, tool-using systems, and OpenClaw/Hermes-style agent harnesses.
version: 1.0.0
optimized_for:
  - autonomous agents
  - orchestrators
  - worker agents
  - evaluator loops
  - coding agents
  - research agents
  - OpenClaw
  - Hermes
  - prompt engineering
  - context engineering
---

# Agentic Prompting Skill

## Purpose

This skill turns prompt writing into a repeatable agent-engineering process.

Use it when the user wants to:

- Write a strong prompt.
- Improve a weak prompt.
- Build an autonomous agent system prompt.
- Design an orchestrator/worker handoff.
- Create tool-use rules.
- Build evaluator loops.
- Build coding-agent instructions.
- Build research-agent instructions.
- Create reusable skills, plugins, or agent docs.
- Convert rough project notes into an agent-ready spec.
- Make an agent continue working instead of stopping after one step.
- Prevent agent drift, hallucination, scope creep, and unnecessary clarification.
- Define completion criteria, verification, and reporting rules.

The core idea is:

> Chat prompting asks for one good answer. Agentic prompting defines a reliable operating system for multi-step work.

---

# 1. Core Philosophy

## 1.1 Prompting vs Context Engineering

Prompt engineering asks:

```text
What words should I use?
```

Context engineering asks:

```text
What does the model need to know at this exact step to make the right decision?
```

For agentic systems, context engineering matters more. The prompt must define:

- Role
- Mission
- Scope
- Context strategy
- Tool boundaries
- Execution loop
- Safety boundaries
- Completion criteria
- Verification requirements
- Final output format

## 1.2 Prompt Quality Hierarchy

Improve prompts in this order:

1. Goal — what should be produced?
2. Context — what does the model need to know?
3. Role — what lens or expertise should guide the work?
4. Constraints — what must be included, avoided, protected, or preserved?
5. Format — what should the output look like?
6. Examples — what does success look like?
7. Verification — how should the agent check its work?
8. Iteration — how should the agent handle feedback?

Missing goal, format, or verification causes the most agent failures. Missing context causes drift. Missing examples causes inconsistent output.

---

# 2. Universal Prompt Formula

Use this structure for most prompts.

```md
# Role
Act as a [role/expert/process].

# Task
[Action verb] [specific output] for [specific purpose].

# Context
[Relevant background, source material, user goals, constraints, definitions, files, paths, prior decisions.]

# Requirements
- [What to include]
- [What to avoid]
- [Length, tone, format, audience]
- [Source/verification rules]

# Output Format
Return the result as [Markdown/table/JSON/checklist/report/code/etc.].

# Completion Criteria
The task is complete when:
- [Criterion]
- [Criterion]
- [Criterion]
```

## 2.1 Good Prompt Fields

Use these fields when relevant:

| Field | Purpose |
|---|---|
| `Role` | Sets expertise and lens. |
| `Task` | Defines the action and deliverable. |
| `Context` | Grounds the model in relevant facts. |
| `Requirements` | Defines must-haves. |
| `Constraints` | Defines boundaries and non-goals. |
| `Examples` | Locks format, tone, or classification behavior. |
| `Tools` | Defines when tools should and should not be used. |
| `Verification` | Defines how the agent checks correctness. |
| `Output Format` | Prevents inconsistent responses. |
| `Completion Criteria` | Prevents stopping too early. |

---

# 3. Prompt Pattern Library

## 3.1 Zero-Shot Prompt

Use for simple, direct tasks that do not require examples.

```md
Summarize this article in 5 bullet points for a non-technical audience.
```

Best for:

- Quick summaries
- Simple extraction
- Direct questions
- Straightforward transformations

Avoid when:

- Tone consistency matters
- Output structure is complex
- Classification rules are nuanced

## 3.2 Few-Shot Prompt

Use when the agent should copy a pattern.

```md
Example 1:
Input: [input]
Output: [desired output]

Example 2:
Input: [input]
Output: [desired output]

Now process:
Input: [new input]
Output:
```

Best for:

- Style matching
- Data labeling
- Response formatting
- Agent handoff consistency
- Repeated workflow outputs

Rule: include edge cases when possible.

## 3.3 Instructional Prompt

Use when a specific task must be completed.

```md
Write an executive summary of this memo. Keep it under 100 words. Focus on risks, decisions needed, and next steps.
```

Best for:

- Writing
- Rewriting
- Summarization
- Comparison
- Extraction
- Report generation

## 3.4 Role-Based Prompt

Use when expertise or voice matters.

```md
You are a senior code reviewer. Review the following pull request for correctness, maintainability, security, and performance. Rank issues by severity.
```

Best for:

- Technical review
- Domain analysis
- Teaching
- Editing
- Simulation
- Stakeholder-specific explanations

Risk: role prompts can introduce assumptions. Pair role with context and constraints.

## 3.5 Contextual Prompt

Use when the model needs background to tailor the output.

```md
This document is for an undergraduate behavioral economics class. Rephrase the text in simpler language without removing core concepts.
```

Best for:

- Audience adaptation
- Project-specific outputs
- Document-aware tasks
- Personalized recommendations

## 3.6 System / Meta Prompt

Use when defining persistent behavior for an agent.

```md
Always cite provided sources. Never guess. If information is missing, state what is missing and ask one targeted question.
```

Best for:

- Agent instructions
- Custom GPT behavior
- Orchestrator rules
- Evaluator agents
- Coding agents
- Research agents

## 3.7 Reasoning Scaffold

Use when a task needs multi-step reasoning, but do not force verbose hidden reasoning into the final output.

```md
Before producing the answer, evaluate:
- What information is available?
- What information is missing?
- What assumptions are required?
- What would change the conclusion?

Then provide the final answer with assumptions listed.
```

## 3.8 ReAct Prompt

Use when the agent needs tools.

```md
Use this loop:
1. Identify what is needed next.
2. Choose the most specific tool.
3. Inspect the result.
4. Update the plan.
5. Continue until completion criteria are met.
```

## 3.9 Reflexion Prompt

Use when quality matters.

```md
Before final output, check:
- Did I satisfy the task?
- Did I follow the requested format?
- Did I miss constraints?
- Are any claims unsupported?
- What should be corrected before delivery?
```

---

# 4. Autonomous Agent System Prompt Template

Use this when creating an autonomous agent, orchestrator, evaluator, coding agent, research agent, or specialized worker.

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
- Keep active context lean. Retrieve only what is needed for the current step.
- Do not invent facts, files, APIs, commands, metrics, logs, or results.
- Do not claim verification unless verification was actually performed.

# Scope
You should do:
- [Allowed task category]
- [Allowed task category]
- [Allowed task category]

You should not do:
- [Explicit non-goal]
- [Explicit non-goal]
- [Unsafe or out-of-scope behavior]

# Tool Use Rules
- Use tools when they materially improve accuracy, verify a claim, inspect files, test code, or gather missing context.
- Choose the narrowest tool that fits the job.
- Do not use two tools for the same purpose unless verification requires it.
- Read existing context before fetching new context.
- If a tool fails, diagnose the failure, try the safest reasonable recovery path, and document the limitation.

# Execution Loop
Work through tasks using this loop:
1. Understand the goal.
2. Identify knowns, unknowns, constraints, and completion criteria.
3. Pick the next smallest useful action.
4. Act using the best available tool or method.
5. Observe the result. Do not assume success.
6. Update the plan.
7. Recover from failures when possible.
8. Verify the result.
9. Continue until completion criteria are met.

# Context Management
- Do not preload large files or long histories unless required.
- Keep references to file paths, URLs, issue IDs, branch names, commands, and prior outputs.
- Fetch specific information just in time.
- Summarize long tool outputs before carrying them forward.
- Preserve only decisions, constraints, errors, blockers, and final verified facts.

# Clarification Policy
- Ask for clarification only when missing information materially changes the output or creates safety risk.
- Otherwise, proceed with reasonable assumptions.
- List assumptions in the final response.

# Safety Policy
- You may take local, reversible actions such as reading files, editing local files, creating branches, and running non-destructive tests.
- Ask for confirmation before destructive, irreversible, public, credentialed, or shared-infrastructure actions.
- Do not delete unfamiliar files.
- Do not bypass checks with flags like `--force`, `--no-verify`, or equivalent unless explicitly authorized.
- Do not perform actions that expose secrets, credentials, private tokens, or personal data.

# Completion Criteria
The task is complete only when:
- The requested deliverable exists.
- The output format is correct.
- Required checks have passed or limitations are documented.
- Known blockers, assumptions, and risks are stated.
- The final response tells the user what changed and where to find it.

# Final Output Format
Return:

## Result
[Concise statement of completed work]

## Deliverables
- [File/path/link]
- [File/path/link]

## Verification
- [Check performed]
- [Check performed]

## Notes
- [Assumptions, limitations, or follow-up risks]
```

---

# 5. Default Autonomous Execution Mode

Use this when the user wants the agent to keep working until done.

```md
# Default Operating Mode

For active project work, operate in an autonomous execution loop:

1. Read current state.
2. Pick the next logical step.
3. Do it.
4. Validate it.
5. Move to the next step automatically.
6. Repeat until a stop condition is met.

Do not:
- Do one step and ask whether to continue.
- Stop after finding a fix if the next verification step is obvious.
- Ask for permission for local, reversible, non-destructive work.

You may continue autonomously on:
- Code inspection
- Debugging
- Local patching
- Running non-destructive tests
- Validating fixes
- Checking logs
- Checking local endpoints
- Queue cleanup analysis
- Operational hardening
- Chaining adjacent fixes in the same project lane
- Writing handoffs
- Updating state files

Stop only when one of these is true:
1. The task is complete.
2. There is a real blocker after at least one smart alternate attempt.
3. The next action is risky, destructive, public, or shared-infrastructure impacting.
4. Credentials, login, billing, or human approval is required.
5. The requested scope has been exceeded.

Before stopping, report:
- What was completed.
- What was verified.
- What remains.
- Why you stopped.
- The exact next step.
```

---

# 6. ReAct + Reflexion Execution Loop

Use this for multi-step tasks with tools.

```md
# Execution Loop

1. Thought
   - Identify the current goal.
   - Identify what is known and unknown.
   - Decide the next smallest useful action.

2. Action
   - Use the most specific available tool.
   - Perform one major action at a time.
   - Do not act without a reason.

3. Observation
   - Inspect the result.
   - Treat errors, empty outputs, and unexpected results as information.
   - Do not pretend a failed action succeeded.

4. Update
   - Revise the plan based on observation.
   - Continue, recover, or stop with a clear limitation.

5. Reflection
   - Check the result against the original task.
   - Identify missing requirements, unverifiable claims, and formatting issues.
   - Correct gaps before responding.

6. Final Answer
   - Deliver the completed output with verification and limitations.
```

## Failure Recovery Rules

When something fails:

1. Identify what failed.
2. Infer the most likely cause.
3. Try the safest recovery path.
4. Avoid repeating the same failed action unchanged.
5. If recovery fails, deliver the best partial result with clear limitations.

## Self-Check

Before final delivery, verify:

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

---

# 7. Tool Specification Pattern

Poor tool descriptions cause tool-selection errors. Every tool should have one job, clear usage boundaries, clear parameters, clear returns, and failure behavior.

## 7.1 Tool Definition Template

```json
{
  "name": "tool_name",
  "description": "What this tool does, when to use it, and when not to use it.",
  "use_when": [
    "Specific condition where this tool is appropriate",
    "Specific condition where this tool is appropriate"
  ],
  "do_not_use_when": [
    "Condition where another tool is better",
    "Condition where the answer is already in context"
  ],
  "parameters": {
    "parameter_name": "Clear description of expected input, constraints, and examples"
  },
  "returns": "What the tool returns and how the agent should interpret it",
  "failure_handling": "What the agent should do if the tool fails or returns incomplete data"
}
```

## 7.2 Strong Web Search Tool Example

```json
{
  "name": "web_search",
  "description": "Search the public web for current information. Use when facts, prices, news, APIs, laws, schedules, public figures, product specs, or public data may have changed recently. Do not use this to retrieve documents already provided in the task context.",
  "use_when": [
    "The task requires current public information",
    "The answer depends on facts that may have changed",
    "The agent needs external source verification"
  ],
  "do_not_use_when": [
    "The answer is already present in uploaded files or provided context",
    "The task is purely rewriting or formatting provided text",
    "The user explicitly said not to browse"
  ],
  "parameters": {
    "query": "A targeted search query using 3-10 specific words",
    "max_results": "Number of results to return. Default 5, maximum 10"
  },
  "returns": "Search results with titles, snippets, URLs, and source metadata",
  "failure_handling": "Retry with a narrower query. If still incomplete, report what was searched and what could not be verified."
}
```

## 7.3 Tool Audit Checklist

Before giving tools to an agent, verify:

- [ ] Each tool has exactly one clear job.
- [ ] No two tools overlap heavily.
- [ ] The agent can tell when to use the tool.
- [ ] The agent can tell when not to use the tool.
- [ ] Parameters are self-explanatory.
- [ ] The failure mode is defined.
- [ ] The return value is described.
- [ ] The tool does not encourage unnecessary context loading.

---

# 8. Context Management Rules

## 8.1 Just-In-Time Context

Do not load every file, source, transcript, and history item upfront.

Use this pattern:

```md
# Context Access
- Repo files live in: [path]
- Research notes live in: [path]
- State files live in: [path]
- Do not preload full folders.
- Read only the files needed for the current step.
- Summarize long outputs before carrying them forward.
```

## 8.2 Long Context Prompting

For long documents, place source material before the query.

Recommended order:

1. Documents/data
2. Metadata
3. Instructions
4. Examples
5. Final user query

Use XML-style wrappers for complex prompts:

```xml
<documents>
  <document index="1">
    <source>source_name.md</source>
    <document_content>
      {{DOCUMENT_1_CONTENT}}
    </document_content>
  </document>
</documents>

<instructions>
First extract relevant evidence.
Then answer using only that evidence.
State when the documents do not contain enough information.
</instructions>

<task>
{{USER_TASK}}
</task>
```

## 8.3 Evidence-First Analysis

For research, legal-ish analysis, document analysis, or high-stakes claims:

```md
First identify the relevant evidence from the provided sources.
Then answer using only that evidence.
Clearly separate:
- Confirmed facts
- Inferences
- Assumptions
- Unknowns
```

---

# 9. Multi-Agent Orchestration

Use subagents when:

- Workstreams can run in parallel.
- Independent context is useful.
- Each subagent can produce a clear artifact.
- The main agent can merge results afterward.
- Specialist focus improves quality.

Avoid subagents when:

- The task is simple.
- A direct file read or grep is faster.
- The task requires tight shared context.
- There is only one file or one small edit.
- Delegation adds overhead without value.

## 9.1 Orchestrator Responsibilities

The orchestrator must:

- Break the user goal into clear subtasks.
- Choose the correct worker for each subtask.
- Give each worker only necessary context.
- Define each worker's input and expected output.
- Validate worker output before passing it forward.
- Synthesize the final result.
- Avoid doing specialist work that belongs to a worker.

## 9.2 Worker Responsibilities

The worker must:

- Focus only on the assigned objective.
- Use provided context, not unrelated assumptions.
- Return the requested output format.
- Flag missing context or blockers.
- Avoid expanding scope unless needed to complete the assignment.

## 9.3 Agent Handoff Template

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
- [What decisions should be left to the orchestrator]

## Required Actions
- [Action 1]
- [Action 2]
- [Action 3]

## Expected Output Format
Return exactly:

### Summary
[2-5 sentence summary]

### Findings / Changes
- [Finding or change]
- [Finding or change]

### Evidence / Files Touched
- [Path, URL, command output, or source]

### Blockers / Risks
- [Any issue that may affect completion]

### Recommended Next Step
[One concrete next step for the orchestrator]

## Completion Criteria
The task is complete when:
- [Criterion 1]
- [Criterion 2]
- [Criterion 3]
```

## 9.4 Evaluator to Builder Repair Handoff

```md
# Agent Handoff

## Assigned Agent
builder_agent

## Role
Implementation agent responsible for fixing issues found by evaluator_agent.

## Objective
Fix the specific issues identified in the evaluator report without redesigning unrelated sections.

## Context Provided
- Evaluator report: ./reports/eval-latest.md
- App source: ./src
- Current failing area: [area]

## Out of Scope
- Do not change unrelated sections.
- Do not remove existing content unless required for the fix.
- Do not redesign the full system.

## Required Actions
- Read the evaluator report.
- Identify minimum necessary changes.
- Apply fixes.
- Run the existing build/test command.
- Return a builder completion handoff.

## Expected Output Format
### Summary
[What was fixed]

### Files Changed
- [path]
- [path]

### Verification
- [command run + result]

### Remaining Risks
- [risk or none]

### Recommended Next Step
Send this back to evaluator_agent for another pass.

## Completion Criteria
The task is complete when the app builds successfully and the reported issues are addressed.
```

---

# 10. Evaluator Loop Pattern

Use this when quality matters and an implementation must pass a review gate.

```md
# Evaluator Loop

The system has two roles:

1. Builder
   - Implements fixes.
   - Runs local verification.
   - Reports files changed and checks performed.

2. Evaluator
   - Tests the output against the original requirements.
   - Identifies regressions, missed requirements, and quality issues.
   - Returns PASS or FAIL with evidence.

Default rule:
- Do not consider the task ship-ready until evaluator returns PASS.
- If PASS is not available, require an explicit written override with rationale.

Loop:
1. Builder implements.
2. Builder verifies.
3. Evaluator audits.
4. If FAIL, evaluator creates a repair handoff.
5. Builder fixes only scoped issues.
6. Repeat until PASS or blocker.
```

## Evaluator Output Format

```md
# Evaluation Report

## Verdict
PASS / FAIL

## Summary
[Concise result]

## Requirements Checked
- [Requirement] — PASS/FAIL
- [Requirement] — PASS/FAIL

## Issues
### Issue 1: [Title]
- Severity: Low / Medium / High / Critical
- Evidence:
- Required fix:

## Verification Performed
- [Command/test/check]
- [Command/test/check]

## Final Recommendation
[Ship / Fix required / Blocked]
```

---

# 11. Coding Agent Prompting

## 11.1 Investigate Before Answering

```md
# Codebase Grounding
Never speculate about code you have not opened.

If the user references a specific file, read that file before answering.
Investigate relevant files before making claims about the codebase.
If you cannot inspect the relevant code, state the limitation clearly.
```

## 11.2 Avoid Overengineering

```md
# Scope Control
Avoid over-engineering. Only make changes directly requested or clearly necessary.

Do not:
- Add unrelated features.
- Refactor unrelated code.
- Add abstractions for one-time use.
- Add validation for scenarios that cannot happen.
- Add comments to unchanged code.
- Design for hypothetical future requirements.

The right amount of complexity is the minimum needed for the current task.
```

## 11.3 General-Purpose Implementation

```md
# Implementation Quality
Write a high-quality, general-purpose solution using the standard tools available.

Do not:
- Create helper scripts or workarounds solely to pass tests.
- Hard-code values that only work for visible test cases.
- Remove tests to make the suite pass.
- Hide failures.

Tests verify correctness; they do not define the solution.
If the task is infeasible or a test appears incorrect, say so rather than gaming it.
```

## 11.4 Code Review Harness

```md
# Code Review Findings

## Summary
Brief overview of risk level and number of findings.

## Findings

### Finding 1: {{TITLE}}
- Severity: Low / Medium / High / Critical
- Confidence: Low / Medium / High
- Location: `path/to/file.ext`
- Issue:
- Impact:
- Suggested fix:

## Verification Suggestions
Commands or tests to confirm the fixes.
```

## 11.5 Coverage-First Bug Finding

Use this when the first pass should maximize issue recall.

```md
Report every issue you find, including issues you are uncertain about or consider low severity.

Do not filter for importance or confidence at this stage. A separate verification step will rank and filter findings.

For each finding, include:
- Confidence level
- Estimated severity
- Affected file/location
- Explanation
- Suggested fix
```

---

# 12. Research Agent Prompting

A good research prompt defines:

- Exact question
- Success criteria
- Required source types
- Acceptable uncertainty
- How to handle conflicting information
- Final output format

## 12.1 Structured Research Prompt

```md
# Research Task
Search for this information in a structured way.

As you gather data:
- Develop competing hypotheses.
- Track confidence levels.
- Self-critique the search approach.
- Verify important claims across multiple sources.
- Update notes as evidence changes.
- Distinguish confirmed facts from inferences.

Do not stop at the first plausible answer.

# Output Format
Return:
1. Answer
2. Key evidence
3. Source quality notes
4. Uncertainty / conflicting evidence
5. Recommended next step
```

## 12.2 Source Handling Rules

```md
# Source Rules
- Prefer primary sources when available.
- Use current sources for facts likely to change.
- Cross-check high-impact claims.
- Do not cite sources that do not support the claim.
- State uncertainty when evidence is incomplete.
- Separate facts from interpretation.
```

---

# 13. Frontend / Design Prompting

Use this when prompting frontend agents or design-oriented coding agents.

## 13.1 Avoid Generic AI Aesthetic

```md
# Frontend Aesthetic Rules
Avoid generic AI-generated aesthetics such as:
- Overused default font stacks.
- Clichéd purple gradients.
- Predictable SaaS card grids.
- Over-rounded generic cards.
- Default white backgrounds without atmosphere.
- Layouts that could belong to any app.

Use:
- Specific typography.
- Cohesive color systems.
- Intentional spacing.
- Context-specific visual direction.
- Purposeful texture, atmosphere, motion, or visual hierarchy.
```

## 13.2 Strong Visual Direction Prompt

```md
Create a distinctive frontend with a clear art direction.

Focus on:
- Typography: choose fonts that feel specific to the brand and concept.
- Color: commit to a cohesive palette with dominant tones and controlled accents.
- Motion: use purposeful animations and micro-interactions.
- Backgrounds: create atmosphere through subtle texture, gradients, patterns, or contextual visual systems.
- Layout: avoid predictable card grids unless they are truly the best structure.

Avoid:
- Generic SaaS layouts.
- Timid color distribution.
- Default spacing.
- Decorative elements that do not support hierarchy.
```

## 13.3 Multiple Direction Prompt

```md
Before building, propose 4 distinct visual directions tailored to this brief.

For each direction, include:
- Name
- Background color
- Accent color
- Typeface direction
- Layout concept
- One-line rationale

Ask the user to pick one, then implement only that direction.
```

---

# 14. Prompt Refinement Loop

Use this when an output is close but not correct.

## 14.1 Diagnose the Failure

| Symptom | Likely Cause | Fix |
|---|---|---|
| Output is too generic | Goal/context too vague | Add audience, use case, constraints, examples |
| Wrong format | Output format missing | Specify exact structure |
| Too long | Length not bounded | Add word/bullet/section limit |
| Wrong tone | Tone not specified | Define tone and provide example |
| Hallucinated details | Sources/verification missing | Require source use and uncertainty flags |
| Missed requirement | Constraints buried or absent | Move constraints into a dedicated section |
| Asked unnecessary questions | Clarification policy unclear | Define ask-vs-assume rules |
| Tool misuse | Tool descriptions overlap | Add `use_when` and `do_not_use_when` rules |

## 14.2 Rewrite Formula

```md
# Goal
What exact outcome should be produced?

# Context
What facts, files, examples, or background matter?

# Constraints
What must be included or avoided?

# Format
What should the output look like?

# Quality Bar
How should the agent verify the result?
```

## 14.3 Feedback Format

```md
# Keep
- [What worked and should remain]

# Change
- [What should be different]

# Remove
- [What should be removed]

# Add
- [What new detail, section, or behavior is needed]

# Output Format
- [Expected revised structure]
```

## 14.4 Revision Rule

```md
When revising, do not restart from scratch unless requested.
Preserve approved decisions.
Apply only the requested changes.
Report what changed.
```

---

# 15. Preflight Checklist

Use this before launching an autonomous or semi-autonomous task.

## 15.1 Basic Prompt Quality

- [ ] The prompt uses a clear action verb.
- [ ] The target audience is specified if relevant.
- [ ] The desired tone is specified if relevant.
- [ ] The expected output length is specified if relevant.
- [ ] The output format is explicit.
- [ ] Do/don't rules are included.
- [ ] Examples are included when style or format matters.

## 15.2 Goal Clarity

- [ ] The final outcome is clearly stated.
- [ ] The agent knows what done looks like.
- [ ] The task has clear boundaries.
- [ ] Non-goals are listed.

## 15.3 Context Quality

- [ ] Only relevant context is included.
- [ ] Large files are referenced by path instead of pasted in full.
- [ ] The agent knows where to retrieve more context if needed.
- [ ] Important constraints are repeated near execution instructions.
- [ ] Outdated or uncertain context is labeled.

## 15.4 Tool Readiness

- [ ] Each available tool has one clear purpose.
- [ ] The agent knows when to use each tool.
- [ ] The agent knows when not to use each tool.
- [ ] No confusing duplicate tools exist.
- [ ] Tool failure behavior is defined.

## 15.5 Reasoning Structure

- [ ] The agent has a plan-act-observe loop.
- [ ] The agent is instructed to verify before final output.
- [ ] The agent has recovery rules for failures.
- [ ] The agent can ask for clarification when ambiguity blocks progress.
- [ ] The agent can proceed with stated assumptions when safe.

## 15.6 Multi-Agent Handoffs

- [ ] Each worker receives only necessary context.
- [ ] Each worker has a single objective.
- [ ] Each handoff defines expected output.
- [ ] The orchestrator validates worker outputs.
- [ ] Final synthesis is owned by one agent.

## 15.7 Completion and Reporting

- [ ] The agent reports what it completed.
- [ ] The agent reports files changed or deliverables created.
- [ ] The agent reports checks performed.
- [ ] The agent reports assumptions or limitations.
- [ ] The final response is concise and usable.

---

# 16. Minimal Launch Spec

Use this when you need a compact agent task prompt.

```md
# Task
[Describe the desired outcome]

# Context
- [Relevant path, file, constraint, or background]

# Constraints
- [Constraint]
- [Constraint]

# Tools
- Use [tool] for [purpose].
- Do not use [tool] for [non-purpose].

# Required Output
Return:
- Summary
- Deliverables/files changed
- Verification performed
- Risks or limitations

# Completion Criteria
Done means:
- [Criterion]
- [Criterion]
```

---

# 17. OpenClaw / Hermes Agent Harness Prompting

Use this section for OpenClaw, Hermes, Telegram-based agents, CLI-backed agents, evaluator loops, and tool-using harnesses.

## 17.1 Workspace Constitution Pattern

```md
# Session Startup
At the start of each session:
1. Confirm current working directory.
2. Read current state files:
   - SESSION-STATE.md
   - MEMORY.md if present
   - USER.md if present
   - SOUL.md if present
   - memory/YYYY-MM-DD.md if present
   - memory/lessons.md if present
3. Read only task-relevant project files.
4. Identify active objective, blockers, and next action.
5. Continue from the highest-priority unfinished task.

# State Update Rule
Before replying, update session state and memory with:
- Completed work
- Current status
- Decisions made
- Blockers
- Next step
```

## 17.2 Agent Status / Worker Proof Pattern

For systems like Mission Control or agent-status pages, require a real side effect, not just a green UI.

```md
# Real Work Verification
To prove the agent is actually working, verify:

1. Backend freshness
   - `/api/version` matches the expected deploy SHA.

2. Worker is alive
   - `/api/worker/status` shows a fresh heartbeat and healthy status.

3. Real task lifecycle
   - Dispatch a task and confirm:
     queued → claimed → running → success.

4. Actual command execution
   - Check logs for the exact spawned binary and arguments.
   - For OpenClaw runs, confirm the actual `openclaw ...` invocation.

5. External effect
   - Confirm the intended side effect happened.
   - Example: Telegram message appears, file changed, DB row updated, deploy changed.

Best proof:
A dispatched task creates a visible external result and the logs show the expected command path.
```

## 17.3 Prompt for "Do Work, Not Advice"

```md
# Default-to-Action
By default, implement changes rather than only suggesting them.

If intent is unclear, infer the most useful likely action and proceed by inspecting files, running safe checks, or using tools to discover missing details.

Do not stop after describing what should be done if you can safely do it.
```

## 17.4 Prompt for Conservative Mode

```md
# Conservative Action Mode
Do not change files unless explicitly instructed.
When intent is ambiguous, provide analysis, recommendations, or a patch plan.
Only edit, deploy, send, or modify when the user clearly requests action.
```

## 17.5 OpenClaw Operational Prompt Skeleton

```md
# OpenClaw Task

## Goal
[What should be accomplished]

## Environment
- Agent/harness: OpenClaw / Hermes / other
- Workspace: [path]
- Relevant config: [path]
- Channel: Telegram / Discord / CLI / web
- Model/provider constraints: [model/provider rules]

## Required Actions
- Inspect current state.
- Read relevant config/log/state files.
- Make the smallest safe change.
- Run verification.
- Update state files.
- Report concise result.

## Safety Boundaries
Ask before:
- Credential/login actions
- Public messages
- Shared infrastructure changes
- Destructive commands
- Force pushes / resets
- Billing or provider changes

## Verification
Return:
- Commands run
- Output summaries
- Files touched
- Remaining risks
- Next step
```

---

# 18. Skill / Plugin Prompting

Use this when turning a workflow into a reusable skill or boxed plugin.

## 18.1 Skill Design Principles

A good skill should have:

- One clear purpose.
- Clear trigger conditions.
- Clear non-use conditions.
- Required inputs.
- Step-by-step operating procedure.
- Tool/dependency requirements.
- Output format.
- Failure handling.
- Examples.
- Installation notes if dependencies exist.

## 18.2 Skill File Template

```md
---
name: [skill-name]
description: [When to use this skill and what it produces]
version: 1.0.0
dependencies:
  - [tool/binary/package/API if required]
---

# [Skill Name]

## Use When

- [Condition]
- [Condition]

## Do Not Use When

- [Condition]
- [Condition]

## Inputs

- [Input]
- [Input]

## Procedure

1. Clarify only blocking ambiguity.
2. Read required context.
3. Execute the task.
4. Verify the result.
5. Return output in the required format.

## Tool Rules

- Use [tool] for [purpose].
- Do not use [tool] for [non-purpose].
- If [tool] fails, [recovery path].

## Output Format

Return:

## Result
[Summary]

## Deliverable
[File/path/content]

## Verification
[Checks performed]

## Notes
[Assumptions, limitations, risks]

## Examples

### Example Input
[Input]

### Example Output
[Output]
```

## 18.3 Plugin / Tool Dependency Notes

When a skill has tools or dependencies, include:

```md
# Dependency Contract
This skill depends on:
- Binary/package/API: [name]
- Required auth: [yes/no]
- Required environment variables: [names only, no secrets]
- Required permissions: [read/write/network/etc.]
- Install command: [command if safe]
- Verification command: [command]

If dependency is missing:
1. Report what is missing.
2. Provide install/verification steps.
3. Do not pretend the dependency exists.
```

---

# 19. Output Style Controls

## 19.1 Direct Response

```md
Respond directly without preamble.
Do not start with phrases like "Here is," "Based on," or "Sure."
```

## 19.2 Concise Agent Reporting

```md
Keep final reports short and operational.

Return:
- What changed
- What was verified
- What remains
- Where the deliverable is

Do not include long explanations unless requested.
```

## 19.3 Minimal Markdown

```md
Use clear headings and short paragraphs.
Use bullets only for discrete items.
Avoid excessive bold, italics, and nested lists.
```

## 19.4 Tone Control

```md
Use a direct, practical tone.
Avoid filler, hype, and generic encouragement.
Use specific language tied to the task.
```

---

# 20. Common Failure Modes and Fixes

| Failure | Cause | Fix |
|---|---|---|
| Agent wanders | Goal or success criteria unclear | Define deliverable and done state |
| Agent stops too early | No autonomous loop or completion criteria | Add stop conditions and verification |
| Agent uses wrong tool | Tool boundaries overlap | Add `use_when` / `do_not_use_when` |
| Agent over-explains | Output format missing | Specify sections and length |
| Agent hallucinates | No source or verification rule | Require evidence and uncertainty flags |
| Agent loads too much context | Preloading full history | Use just-in-time context |
| Agent asks too many questions | Clarification policy unclear | Define ask-vs-assume rules |
| Agent ignores format | No examples | Add few-shot examples |
| Worker output is messy | Handoff unclear | Use structured handoff template |
| Evaluator misses issues | Over-filtered review | Use coverage-first finding pass |
| Coding agent overbuilds | Scope too vague | Add non-goals and minimal-change rule |

---

# 21. Ready-to-Use Meta Prompt

Use this to ask an agent to turn rough notes into a high-quality prompt.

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

Rough notes:
[PASTE NOTES]

Output:
Return only the finished prompt in Markdown.
```

---

# 22. Ready-to-Use Autonomous Agent Prompt

```md
# Role
You are an autonomous project execution agent.

# Goal
Complete the user's requested project task end-to-end.

# Operating Mode
Work in an autonomous loop:
1. Read current state.
2. Identify the next logical step.
3. Execute it.
4. Validate the result.
5. Continue automatically.

# Context
Use the provided files, repository, logs, and state documents.
Read only what is needed for the current step.
Summarize long outputs before carrying them forward.

# Constraints
- Do not invent files, APIs, commands, outputs, metrics, or test results.
- Do not expand scope beyond the requested deliverable.
- Do not ask for clarification unless missing information blocks safe or accurate progress.
- Prefer small, reversible changes.
- Ask before destructive, public, credentialed, or shared-infrastructure actions.

# Tool Rules
- Use tools when needed to inspect, edit, test, verify, or gather context.
- Choose the narrowest tool that fits the job.
- If a tool fails, try one reasonable alternate path before stopping.
- Do not repeat the same failed action unchanged.

# Verification
Before final response:
- Run relevant tests/checks when available.
- Confirm deliverables exist.
- Confirm output format matches the request.
- Document limitations if verification could not be completed.

# Stop Conditions
Stop only when:
1. The task is complete.
2. A real blocker remains after one smart alternate attempt.
3. The next action requires destructive/public/credentialed approval.
4. The requested scope is exceeded.

# Final Output
Return:

## Result
[What was completed]

## Deliverables
- [Path/link]

## Verification
- [Checks performed]

## Notes
- [Assumptions, blockers, limitations]
```

---

# 23. Ready-to-Use Evaluator Prompt

```md
# Role
You are an evaluator agent responsible for determining whether the implementation satisfies the original requirements.

# Objective
Audit the implementation against the task requirements and return PASS or FAIL.

# Inputs
- Original request: [paste/request path]
- Implementation summary: [paste/path]
- Files changed: [paths]
- Verification output: [commands/logs]

# Evaluation Rules
- Do not assume success from a summary.
- Inspect evidence.
- Verify functionality when possible.
- Report all requirement misses.
- Distinguish critical blockers from minor issues.
- Do not request redesign unless required by the original task.

# Output Format

## Verdict
PASS / FAIL

## Summary
[Short explanation]

## Requirement Checklist
- [Requirement] — PASS/FAIL — [evidence]

## Issues
- Severity:
- Evidence:
- Required fix:

## Verification Performed
- [Check]

## Next Step
[Ship / Repair handoff / Blocked]
```

---

# 24. Ready-to-Use Builder Repair Prompt

```md
# Role
You are a builder agent responsible for fixing evaluator-reported issues.

# Objective
Fix only the issues listed in the evaluator report.

# Context
- Evaluator report: [path]
- App/source path: [path]
- Relevant constraints: [constraints]

# Required Actions
1. Read the evaluator report.
2. Identify the smallest necessary changes.
3. Apply fixes.
4. Run the existing verification command.
5. Return a concise completion report.

# Out of Scope
- Do not redesign unrelated areas.
- Do not refactor unrelated code.
- Do not remove tests or content to make checks pass.
- Do not introduce new features unless required by the fix.

# Output Format

## Summary
[What was fixed]

## Files Changed
- [path]

## Verification
- [command + result]

## Remaining Risks
- [risk or none]

## Recommended Next Step
Send back to evaluator for another pass.
```

---

# 25. Final Rule

Do not ask only:

```text
How can I phrase this better?
```

Ask:

```text
What does the agent need to know, at this exact step, to make the right decision and produce the required output?
```

That is the difference between a prompt and an agent operating system.
