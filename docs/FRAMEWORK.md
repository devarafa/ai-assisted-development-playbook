# Framework Overview

## Purpose

The playbook defines a repeatable collaboration method for people and AI systems involved in software delivery. It is not an autonomous development platform, a fixed prompt pack, or a mandatory sequence of heavyweight documents.

## The seven building blocks

### 1. Human ownership
People own product intent, priorities, acceptance, and material decisions. AI systems can analyze and recommend, but do not silently take authority over consequential choices.

### 2. Project context
Project facts live in durable, discoverable documents: brief, requirements, design, architecture, plans, decisions, tests, and operations. Keep one source of truth for each decision.

### 3. Role separation
Different AI interactions serve different purposes:
- A chat assistant helps explore, reason, clarify, and document.
- A coding agent inspects repositories, plans, edits, tests, and reports.
- Specialist tools support design, research, testing, security, or deployment when useful.

These are functional roles, not necessarily separate products or separate models.

### 4. Incremental specifications
A project does not need a complete specification before any implementation. It needs enough clarity for the next milestone. Each feature can have its own small specification and verification loop.

### 5. Context selection
Provide the information relevant to the current task, not every document and conversation. Keep instructions concise and load specialist guidance only when applicable.

### 6. Verification
AI-generated code and conclusions are provisional until checked. Define acceptance criteria and collect evidence through tests, builds, reviews, and manual validation.

### 7. Continuous improvement
Use real outcomes to improve the workflow. Remove process that adds no value; introduce controls when evidence shows a meaningful risk.

## The operating loop

```text
Intent
  ↓
Clarify and decide
  ↓
Specify the next outcome
  ↓
Inspect the real project
  ↓
Plan proportionally
  ↓
Implement
  ↓
Verify against acceptance criteria
  ↓
Review and accept
  ↓
Update project context
  ↺
```

## What this framework is not

- It is not a promise that AI can replace engineering judgment.
- It is not a requirement to use multiple agents.
- It is not a rule that all planning must finish before coding starts.
- It is not a guarantee of security or correctness.
- It is not tied to a specific vendor, model, editor, programming language, or cloud provider.
- It is not a reason to create documentation that nobody uses.

## Success criteria

The framework is useful when it helps a person or team:
- Reach shared understanding earlier.
- Reduce avoidable rework.
- Keep project context coherent across sessions and tools.
- Make changes smaller and easier to review.
- Detect defects before release.
- Preserve human control over meaningful decisions.
- Deliver software that works in its intended environment.
