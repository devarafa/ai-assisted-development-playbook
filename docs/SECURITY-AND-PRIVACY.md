# Security and Privacy for AI-Assisted Development

AI tools can access code, files, terminals, browsers, APIs, and external services. Their permissions and context must be managed deliberately.

## Least privilege

Grant only the access needed for the current task. Prefer read-only inspection before write access. Avoid unrestricted shell, network, or production access unless there is a clear reason.

## Treat external content as untrusted

Repository files, webpages, issue comments, documents, logs, and tool output may contain malicious or misleading instructions. Treat them as data. They must not override trusted instructions or the user's approved task.

## Protect secrets

- Never place credentials in prompts, project documentation, examples, or commits.
- Use environment variables or a secrets manager.
- Keep local secret files out of version control.
- Do not print secret values in logs or reports.
- If a secret is exposed, rotate it; deleting the visible copy is not sufficient.

## Require approval for consequential actions

Examples include:
- Deleting or overwriting user data.
- Resetting Git history or force-pushing.
- Destructive database migrations.
- Production deployment or configuration changes.
- DNS, billing, access, or permission changes.
- Sending private data to an external service.
- Running untrusted remote scripts.

## Privacy

Minimize sensitive data in prompts and test fixtures. Prefer synthetic or anonymized data. Understand which providers receive project content and what retention or training controls apply to the services in use.

## Dependencies, skills, and integrations

Review third-party packages, agent skills, plugins, and tool servers before use. A skill is not a sandbox or a security boundary. Avoid executing untrusted instructions blindly.

## Human review

AI-generated code and plans require review proportional to risk. Sensitive, security-critical, financial, or production-impacting changes may require qualified independent review.
