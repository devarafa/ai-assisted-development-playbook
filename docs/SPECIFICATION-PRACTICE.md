# Specification Practice

A specification is a shared description of intended behavior and constraints. Its purpose is to reduce consequential ambiguity, not to predict every implementation detail.

## A useful specification includes

- Goal and user value.
- Scope and explicit non-goals.
- User roles and main journeys.
- Observable functional behavior.
- Important edge and failure cases.
- Relevant non-functional requirements.
- Data and privacy considerations.
- Constraints and dependencies.
- Testable acceptance criteria.
- Assumptions and open questions.

## Write observable requirements

Weak: "The dashboard should be fast and modern."

Stronger: "The dashboard displays the user's current projects within the initial page view. On the supported mobile viewport, project titles wrap within their cards without horizontal page overflow."

Avoid subjective words unless they are translated into testable behavior or a clear design reference.

## Use acceptance criteria

Given a known starting state, when a user performs an action, then the system should produce an observable result.

Example:

- Given a user has no saved items,
- When the user opens the saved-items page,
- Then the page displays an empty state with a clear action to add the first item.

## Track uncertainty

Classify information as:
- Confirmed.
- Assumption.
- Recommendation.
- Open question.
- Decision.

Identify which unknowns block the next milestone and which can safely wait.

## Readiness check

A milestone is ready when:
- Its intended outcome is clear.
- Scope and non-goals are understood.
- Acceptance criteria are testable.
- Important dependencies are known.
- Material design/architecture decisions are made or assigned.
- Verification is defined.
- Blocking questions are resolved or explicitly accepted.

## Iterate

Specifications can change as the team learns. Record meaningful changes, update affected tests and plans, and communicate changes to the people and agents doing the work.
