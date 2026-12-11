# Release and Maintenance

## Release preparation

Before release:
- Confirm the release scope and version.
- Review acceptance criteria and known issues.
- Run relevant automated checks and production build.
- Review dependencies and security risks as appropriate.
- Verify configuration without exposing secret values.
- Consider migrations, backups, and data compatibility.
- Prepare rollback or mitigation steps.
- Obtain required approvals.

See the [release checklist](quality/RELEASE-CHECKLIST.md).

## Deployment

Use documented procedures for the actual hosting environment. Confirm the target environment before executing deployment. Do not invent commands or assume that preview and production are equivalent.

## Post-deployment

Verify critical user journeys against the deployed environment. Check service health, logs, integrations, and error rates where authorized.

## Maintenance

Plan for:
- Dependency and platform updates.
- Backups and recovery tests.
- Access and permission reviews.
- Domain and certificate renewal.
- Monitoring and incident response.
- User feedback and bug triage.
- Documentation review.

## Learning loop

Use production evidence and user feedback to update priorities, requirements, tests, and architecture decisions. Feed lessons back into the development process without adding controls that do not solve a real problem.
