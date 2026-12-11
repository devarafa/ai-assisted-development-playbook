# Adoption Levels

Adopt the smallest process that adequately manages the project's uncertainty and risk.

## Lightweight

Suitable for prototypes, personal tools, small websites, and reversible changes.

Use:
- A concise project brief.
- A short requirements list with acceptance criteria.
- A basic design direction for user-facing work.
- A brief architecture note.
- A small task list.
- Basic tests and manual verification.
- Minimal agent instructions.

Avoid:
- Large governance documents.
- Formal approval gates for trivial edits.
- Multiple agents without a clear benefit.
- Detailed architecture for a disposable prototype.

## Standard

Suitable for projects with several features, integrations, multiple contributors, or ongoing users.

Use:
- Project brief and MVP scope.
- Functional and relevant non-functional requirements.
- User flows and design specification.
- Architecture and decision records.
- Milestone plans and task breakdown.
- Automated and manual QA strategy.
- Security and privacy review.
- Release and maintenance documentation.
- Persistent repository-specific AI instructions.

## High-rigor

Suitable for sensitive data, payments, critical services, regulated environments, or high-impact workflows.

Add as appropriate:
- Threat modeling and privacy impact assessment.
- Explicit data classification, retention, and deletion rules.
- Strong access control and auditability.
- Formal architecture and security review.
- CI quality and security gates.
- Backup and recovery testing.
- Monitoring, incident response, and rollback procedures.
- Independent human review for critical changes.
- Documented release approvals.

## Reassess as the project changes

A prototype may become a public service. A low-risk feature may begin handling sensitive data. Increase rigor when risk increases, and simplify when controls no longer provide value.

The levels are guidance, not certifications or compliance claims.
