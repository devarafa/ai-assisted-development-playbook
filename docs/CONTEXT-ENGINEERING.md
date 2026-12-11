# Context Engineering

Context engineering is the deliberate selection, organization, and maintenance of information supplied to an AI system.

It is not simply adding more text to a prompt.

## Context layers

1. **Global preferences:** stable communication and collaboration preferences.
2. **Tool-level instructions:** how a particular assistant or agent should behave.
3. **Project-level instructions:** repository conventions, commands, boundaries, and source-of-truth documents.
4. **Project documentation:** product, requirements, design, architecture, plans, decisions, and tests.
5. **Task prompt:** the goal, scope, constraints, acceptance criteria, and verification for the current task.
6. **Relevant specialist guidance:** skills and references needed for this task.
7. **Live evidence:** source code, diffs, logs, test output, screenshots, and observed behavior.

## Context quality

Useful context is:
- Relevant to the current task.
- Accurate and current.
- Consistent with other instructions.
- Structured and easy to navigate.
- Specific enough to guide behavior.
- Small enough to avoid burying important details.

## Progressive disclosure

Do not load every skill and document by default. Start with stable instructions and the project index. Read the relevant project documents and specialist guidance as needed.

## Sources of truth

Assign each important fact or decision a canonical location. For example:
- Product intent: project brief.
- Observable behavior: requirements.
- Visual behavior: design specification.
- Technical decisions: architecture/decision records.
- Current work: plan and task tracker.
- Verification: acceptance and testing record.
- Operational procedures: release and operations guide.

Avoid copying the same decision into multiple files. Link to the canonical source instead.

## Keeping context fresh

Update documentation when accepted decisions, scope, architecture, or behavior changes. Mark superseded decisions rather than silently deleting history. Remove stale instructions and unused files.

## Task prompt rule

A prompt should identify what the AI needs to do and where the relevant context lives. It should not repeat the entire project handbook.
