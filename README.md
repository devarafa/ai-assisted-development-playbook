# AI-Assisted Development Playbook

**A practical, tool-agnostic framework for building software with AI — from idea to production.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

AI can make software implementation faster. It does not automatically make the product clearer, the architecture sound, or the result correct.

This playbook provides a structured way for people and AI systems to collaborate across the full software development lifecycle. It combines product discovery, requirements, UX and design, technical planning, coding agents, verification, release, deployment, and maintenance.

It is designed to be adaptable: use a lightweight workflow for a small personal project and a more rigorous workflow for complex or high-risk systems.

## Why this exists

AI-assisted development often starts with a prompt and quickly moves into code. That can work for small experiments, but larger projects need more:

- A shared understanding of the problem and intended outcome.
- Clear requirements, boundaries, and acceptance criteria.
- Project context that survives across tools and sessions.
- A sensible division of responsibilities between people, chat assistants, and coding agents.
- Incremental implementation with meaningful checkpoints.
- Evidence that the software works, not just an agent saying it is done.
- Security, privacy, and human approval around consequential actions.

This playbook turns those needs into a reusable workflow without tying the process to a specific AI provider, editor, model, framework, or programming language.

## Who this is for

- Developers using AI coding assistants or autonomous coding agents.
- Students and independent builders learning to ship real projects.
- Small teams adopting AI-assisted engineering practices.
- Technical leads who want consistent collaboration and review practices.
- Anyone who wants to move beyond ad hoc prompting toward a repeatable development process.

No specific tool or tech stack is required.

## Start here

1. Read the [Getting Started guide](docs/GETTING-STARTED.md).
2. Understand the [framework overview](docs/FRAMEWORK.md) and [lifecycle](docs/LIFECYCLE.md).
3. Choose an [adoption level](docs/ADOPTION.md) that fits your project.
4. Copy the [project documentation templates](templates/project/) into your project.
5. Configure your preferred AI tools using the [collaboration guides](docs/collaboration/).
6. Use the [prompt library](prompts/) and [skills guidance](skills/).
7. Follow the [quality and safety practices](docs/quality/).

## The core model

The playbook separates six things that are often mixed together:

| Layer | Purpose |
|---|---|
| Framework | The reusable method, principles, and lifecycle |
| Project context | Facts, requirements, decisions, and plans for one project |
| AI instructions | Persistent role and behavior guidance for AI tools |
| Prompts | Short task-specific requests that activate a workflow |
| Skills | Reusable specialist procedures loaded when relevant |
| Tools and integrations | Actual capabilities and permissions available to an AI system |

A prompt is not a project specification. A skill is not a permission boundary. More context is not always better context.

## The development lifecycle

**Discover → Define → Design → Architect → Plan → Build → Verify → Release → Deploy → Learn**

These stages are not a rigid waterfall. Work iteratively. Define enough to safely start the next milestone, then refine the specification as the team learns.

## Design principles

- **Human authority:** people own product intent and material decisions.
- **Tool neutrality:** the method works across AI assistants, coding agents, IDEs, and stacks.
- **Proportional process:** use the least ceremony that adequately manages risk.
- **Specification before consequential implementation:** clarify intent and acceptance criteria before substantial changes.
- **Incremental delivery:** prefer small, reviewable changes over giant unverified batches.
- **Evidence over claims:** verify behavior with appropriate checks.
- **Security by default:** least privilege, protected secrets, and approval for consequential actions.
- **Continuous learning:** improve the method from real project experience.

## Repository map

- `docs/` — framework, lifecycle, adoption, roles, context engineering, quality, and governance.
- `templates/` — reusable project documentation and AI instruction templates.
- `prompts/` — task-oriented prompt starters.
- `skills/` — reusable specialist workflow examples and authoring guidance.
- `examples/` — illustrative project and task examples.
- `.github/` — issue and pull request templates.
- `CONTRIBUTING.md` — how to participate.
- `CODE_OF_CONDUCT.md` — community expectations.
- `SECURITY.md` — vulnerability reporting guidance.
- `LICENSE` — project license.

## Project status

This is the **1.0.0 initial public baseline** of a practical, evolving playbook. It is a documented methodology and template collection, not a software product or a claim that one workflow fits every team. Feedback and evidence from real use are welcome.

## Contributing

Contributions are welcome: corrections, clearer explanations, additional examples, improved templates, translations, and evidence-backed workflow improvements.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For substantial changes, open an issue or discussion first so the direction can be agreed before significant work begins.

## License

This project is released under the [MIT License](LICENSE).
