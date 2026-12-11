# Human-to-Agent Handoff Protocol

A handoff should point the agent to durable project context rather than reproduce the entire project history.

## Required information

1. Project and current milestone.
2. Intended outcome.
3. Relevant source-of-truth document paths.
4. Scope and non-goals.
5. Acceptance criteria.
6. Technical/design constraints.
7. Assumptions and open questions.
8. Verification requirements.
9. Approval boundaries.

## Agent response before implementation

For non-trivial tasks, the agent should summarize:
- Its understanding of the goal.
- Relevant files and components.
- Proposed implementation steps.
- Dependencies and risks.
- Acceptance criteria and tests.
- Questions that require a human decision.

The human owner approves or corrects the plan before consequential edits.

## Avoid handoff overload

Do not paste every prompt, skill, and project document into one message. Give the agent access to the relevant files and name the paths it should read.
