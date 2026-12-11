# Quality and Verification

Verification is a core engineering activity. Code generation is not the finish line.

## Verification levels

Choose checks based on the changed behavior and risk:
- Unit tests for isolated logic.
- Component tests for UI behavior.
- Integration tests for boundaries and services.
- End-to-end tests for critical user journeys.
- Manual exploratory testing for unexpected behavior.
- Responsive and accessibility review for user interfaces.
- Performance and security checks where relevant.
- Production smoke tests after deployment.

## Evidence

A useful report states:
- Which commands or actions were actually run.
- Their actual results.
- Which environments/devices were checked.
- What could not be checked and why.
- Remaining known issues and risks.

Never accept "tests passed" if no tests were run. Never infer production correctness from a successful local build.

## Review the change

Check:
- Does the change meet the approved acceptance criteria?
- Are important edge cases handled?
- Are errors and failure states understandable?
- Is the change consistent with existing architecture?
- Are accessibility and responsive behavior preserved?
- Are tests meaningful and repeatable?
- Are there unrelated changes, secrets, debug code, or generated artifacts?
- Are project documents still accurate?

## Definition of Ready

A task is ready when its goal, scope, acceptance criteria, dependencies, relevant context, and verification approach are clear enough to proceed safely.

## Definition of Done

A task is done when acceptance criteria are met, relevant checks are run or exceptions documented, important behavior is reviewed, docs are updated, no unexplained unrelated changes remain, and the completion report states evidence and limitations.
