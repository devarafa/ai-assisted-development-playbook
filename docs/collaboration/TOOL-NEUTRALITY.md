# Tool-Neutrality and Portability

This playbook defines practices, not vendor-specific commands.

## Portable concepts

- Project-level instructions.
- Repository discovery.
- Read-only planning.
- Task specifications.
- Specialist skills.
- Tool permissions.
- Verification and reporting.
- Human approval boundaries.

## Tool adapters

Different AI products use different filenames, configuration formats, skill locations, and permission models. Keep the core project documentation portable, then add small tool-specific adapters when needed.

## Avoid lock-in

Do not make the project methodology depend on one model, provider, IDE, agent runtime, or cloud platform. Tool-specific examples should be labeled as examples and kept separate from normative framework guidance.

## Verify current behavior

Before relying on a tool feature, consult its current official documentation. Record relevant tool/version constraints in the project adapter, not in the general framework.
