# Software Development Lifecycle

The lifecycle describes the work that may be needed to move from an idea to a maintained product. It is iterative and should be scaled to the project's size, uncertainty, and risk.

## 1. Idea intake

Capture the initial idea in plain language. Do not prematurely turn every thought into a feature or choose a technology.

**Outputs:** idea note, initial questions.

## 2. Product discovery

Understand the problem, target users, current alternatives, user needs, value, and assumptions. Validate high-impact assumptions where practical.

**Outputs:** product brief, user/problem hypotheses, risks.

## 3. MVP and scope

Identify the smallest useful version and explicitly state what is not included. Prioritize by user value, risk, and dependencies.

**Outputs:** MVP scope, non-goals, milestone outcome.

## 4. Requirements

Describe observable behavior, user journeys, business rules, failure states, data needs, constraints, and acceptance criteria. Include non-functional requirements that matter.

**Outputs:** requirements, user flows, acceptance criteria, open questions.

## 5. Design and user experience

Define information architecture, user flows, visual direction, screen behavior, component states, responsive behavior, and accessibility needs. Use wireframes, mockups, or prototypes when they reduce uncertainty.

**Outputs:** design specification and relevant artifacts.

## 6. Technical feasibility and architecture

Choose an appropriate architecture and stack based on requirements, constraints, team capability, cost, security, and maintainability. Record material trade-offs.

**Outputs:** architecture overview, data/API decisions, architecture decision records.

## 7. Specification review

Review the next milestone for contradictions, missing blockers, scope creep, untestable requirements, and unaddressed risks.

**Readiness outcome:** Ready / Ready with accepted assumptions / Not ready.

## 8. Repository onboarding

Inspect the actual repository before changing it. Understand the current code, structure, conventions, available commands, tests, configuration, and Git state.

**Outputs:** repository findings, confirmed commands, identified blockers.

## 9. Implementation planning

Break the milestone into small tasks with dependencies, scope, acceptance criteria, and verification. Use a detailed plan only when complexity justifies it.

**Outputs:** task plan and implementation sequence.

## 10. Incremental implementation

Implement one coherent feature or task at a time. Keep changes focused and preserve unrelated work.

**Outputs:** code changes, tests, updated docs.

## 11. Quality assurance

Verify requirements with suitable automated and manual checks. Include integration, responsive, accessibility, performance, and security checks where relevant.

**Outputs:** test evidence, review findings, known issues.

## 12. Release preparation

Confirm release scope, version, acceptance status, production configuration, secrets, migrations, backups, rollback, and approvals.

**Outputs:** release candidate and readiness record.

## 13. Deployment

Deploy to the intended environment using documented procedures. Obtain explicit approval for production or externally consequential actions.

**Outputs:** deployment record and production version.

## 14. Post-deployment verification

Run smoke tests against real production flows and inspect authorized health signals, logs, and integrations.

**Outputs:** verification evidence, incidents, follow-up tasks.

## 15. Maintenance and learning

Collect feedback, monitor reliability and cost, patch defects, update dependencies, and refine the product and the framework.

**Outputs:** maintenance backlog and lessons learned.

## The feature-level loop

A project can move through the lifecycle at different speeds. For each feature, use:

**Clarify → Specify → Plan → Implement → Test → Review → Update**

Do not wait for every future feature to be fully specified before delivering the first useful milestone.
