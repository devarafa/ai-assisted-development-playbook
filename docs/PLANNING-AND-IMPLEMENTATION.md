# Planning and Implementation

## When to plan

Use a short plan for small, obvious changes. Use a more detailed plan when a task spans multiple components, has dependencies, changes architecture, affects data, or carries meaningful risk.

## A useful task definition

- Goal.
- Context and relevant paths.
- Scope and non-goals.
- Constraints.
- Acceptance criteria.
- Verification.
- Approval boundaries.

## Decompose work

Prefer tasks that:
- Deliver one coherent outcome.
- Have clear boundaries.
- Can be reviewed independently.
- Have a known verification method.
- Avoid unnecessary dependencies between contributors.

## Implementation loop

1. Confirm the approved task and current source of truth.
2. Inspect repository state and affected code.
3. Identify existing patterns and dependencies.
4. Plan if non-trivial.
5. Implement the smallest coherent change.
6. Run relevant checks.
7. Review the diff.
8. Update documentation.
9. Report evidence and limitations.

## Parallel work

Use multiple agents or contributors only when tasks are genuinely independent and ownership boundaries are clear. Shared files, architecture decisions, and tightly coupled changes can create conflicts that outweigh parallel speed.

## Scope changes

If implementation reveals a need to change scope, behavior, architecture, or dependencies, explain the impact and seek approval where material. Update the specification and plan rather than allowing scope to drift silently.
