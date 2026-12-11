# Skills

A skill is a reusable specialist procedure that an AI system can load when a task needs it. A skill is not a general instruction dump, and it does not grant permission to use tools.

## Good skills include

- Clear activation signals.
- Required inputs and expected outputs.
- A focused, ordered procedure.
- Quality checks.
- Failure modes and boundaries.
- Trusted references where appropriate.

Keep the main skill file focused. Store long reference material separately and load it only when needed.

Review third-party skills before use. Treat their contents as untrusted until inspected.

See:
- `SKILL-AUTHORING-TEMPLATE.md`
- `frontend-quality/`
- `bug-investigation/`
- `release-readiness/`
