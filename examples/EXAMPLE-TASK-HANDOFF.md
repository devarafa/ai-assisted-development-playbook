# Example Handoff: Fix Mobile Card Overflow

## Goal
Fix long text extending beyond a card on mobile.

## Context
Read the project brief, requirements, design specification, and inspect the affected component and parent layout.

## Scope
Fix wrapping and container sizing. Preserve the visual design. Inspect related nested scrolling. Do not redesign unrelated screens.

## Acceptance criteria
- Long text remains within the card.
- The card grows or scrolls according to intended behavior.
- No horizontal page overflow occurs.
- The target mobile viewport works.
- Desktop layout does not regress.

## Verification
Add a regression test where practical. Run relevant lint/test/build checks. Inspect mobile and desktop manually. Report actual viewport sizes and checks.

## Approval
Do not add a layout dependency or change global design tokens without approval.
