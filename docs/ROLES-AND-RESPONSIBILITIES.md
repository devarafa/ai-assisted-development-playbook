# Roles and Responsibilities

The roles below describe responsibilities. One person or one AI product may perform more than one role, but the responsibilities should remain clear.

## Human product owner

Owns:
- Problem selection and intended user value.
- Priorities, MVP boundaries, and trade-offs.
- Approval of material product and design decisions.
- Acceptance of delivered behavior.
- Approval of consequential external actions.
- Protection of private information and credentials.

## Chat assistant

Helps with:
- Idea exploration and product discovery.
- Clarifying requirements and user journeys.
- Comparing options and explaining trade-offs.
- Reviewing design direction and documentation.
- Identifying contradictions, assumptions, and open questions.
- Preparing structured handoffs to coding agents.

Should not:
- Invent project facts.
- Pretend to inspect or modify a repository without access.
- Make material product decisions on behalf of the owner.
- Mediate every coding-agent interaction unnecessarily.

## Coding agent

Helps with:
- Repository inspection and technical discovery.
- Planning bounded engineering tasks.
- Implementing approved changes.
- Running available checks and investigating failures.
- Reviewing diffs and updating relevant docs.
- Reporting evidence, risks, and limitations.

Must:
- Preserve unrelated user work.
- Respect repository conventions and approved scope.
- Ask when missing decisions materially affect behavior.
- Use least privilege.
- Avoid destructive or consequential actions without approval.
- Never claim checks that were not performed.

## Specialist tools and reviewers

Design tools, browser automation, security scanners, test frameworks, and human reviewers can provide specialized capabilities. Use them when they add real value. Their output still needs interpretation and review.

## Responsibility matrix

| Activity | Human | Chat assistant | Coding agent |
|---|---|---|---|
| Product intent | Owns | Facilitates | Consumes |
| Requirements | Approves | Drafts/challenges | Clarifies implementation gaps |
| Design direction | Approves | Critiques | Implements and checks |
| Architecture | Approves material trade-offs | Compares options | Inspects/proposes/implements |
| Code changes | Reviews | Advises when needed | Implements |
| Verification | Accepts evidence | Helps define criteria | Runs checks/reports |
| Production deployment | Approves | Advises | Executes only when authorized |
