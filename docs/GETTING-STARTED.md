# Getting Started

This guide helps you adopt the playbook in an existing or new software project.

## 1. Choose an adoption level

Do not copy every file into every repository. Start with the [adoption guide](ADOPTION.md) and select lightweight, standard, or high-rigor adoption.

## 2. Create a project documentation area

A common structure is:

```text
your-project/
├── AGENTS.md                  # Or the equivalent supported by your AI tool
├── README.md
├── docs/
│   ├── PROJECT-BRIEF.md
│   ├── REQUIREMENTS.md
│   ├── DESIGN-AND-UX.md
│   ├── TECH-AND-ARCHITECTURE.md
│   ├── PLAN-AND-TASKS.md
│   ├── ACCEPTANCE-AND-TESTING.md
│   ├── DECISIONS.md
│   └── RELEASE-AND-OPERATIONS.md
└── src/
```

Copy only the relevant files from [`templates/project/`](../templates/project/). A small project may combine several documents.

## 3. Start with the problem, not the technology

Write a short project brief. Identify the problem, target users, value, core use cases, constraints, assumptions, and first milestone.

Do not select a stack just because it is familiar or popular. Choose technology after understanding the product and constraints.

## 4. Define the next useful milestone

Specify the smallest meaningful outcome. Write observable acceptance criteria and identify important edge cases. Record unresolved questions. Unknowns that do not block the next milestone can remain open.

## 5. Establish AI collaboration rules

Use the [chat assistant guide](collaboration/CHAT-ASSISTANT.md) for discovery and documentation. Use the [coding agent guide](collaboration/CODING-AGENT.md) for repository work. Adapt the [project agent instructions template](../templates/ai/PROJECT-AGENTS-TEMPLATE.md) to the actual repository and tool.

## 6. Inspect before changing

Ask the coding agent to inspect the repository in read-only mode first. It should identify the stack, structure, conventions, available commands, tests, existing changes, and relevant documentation before proposing a plan.

## 7. Build in small loops

For each meaningful task:

1. Read the relevant specification.
2. Confirm scope and acceptance criteria.
3. Inspect affected code.
4. Plan when the task is non-trivial.
5. Implement a focused change.
6. Run appropriate checks.
7. Review the diff and actual behavior.
8. Update documentation.
9. Commit a stable checkpoint when appropriate.

## 8. Release deliberately

Use the [release checklist](quality/RELEASE-CHECKLIST.md). A successful deployment command is not proof that the production experience works. Verify critical flows after deployment.

## First-session prompt

```text
I want to start using this playbook for my project.

First, inspect the project documentation and repository structure without editing files.
Help me identify:
- What is already known and confirmed.
- What is missing or contradictory.
- The current project stage and next useful milestone.
- Which playbook templates are relevant.
- Any risks or decisions that block progress.

Do not invent project facts. Separate confirmed information, assumptions,
recommendations, and open questions. Do not modify files until I approve a plan.
```

## Keep the process useful

If a template creates more work than value, simplify it. If a repeated failure reveals a missing control, add one. The playbook should improve delivery, not become a project of its own.
