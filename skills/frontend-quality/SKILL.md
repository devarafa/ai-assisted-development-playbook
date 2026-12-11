# Frontend Quality Skill

## When to use
Implementing or modifying user interfaces, interactions, responsive layouts, or client-side behavior.

## Inputs
Requirements, design specification, existing conventions, target viewports/devices, and available test commands.

## Procedure
1. Inspect the app structure and similar components.
2. Identify the exact screen, state, and interaction.
3. Confirm responsive behavior and required UI states.
4. Reuse existing design tokens and components where appropriate.
5. Implement a focused change without unrelated redesign.
6. Check semantic structure, labels, keyboard use, focus, and contrast.
7. Verify mobile and desktop behavior, overflow, wrapping, and scrolling.
8. Run relevant tests and build.
9. Report what was visually checked and what was not.

## Quality checks
No text/control overflow; scrolling behaves as intended; controls have accessible names and states; loading/empty/error states work; target viewports are verified.

## Boundaries
Do not invent a new visual identity when one already exists. Ask before adding a UI library or changing global styling architecture.
