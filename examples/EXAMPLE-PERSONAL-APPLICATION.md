# Example: Small Personal Application

This example illustrates how a modest project might use the playbook. It is not a required architecture.

## Brief

A private, mobile-first personal dashboard for organizing a few areas, notes, and reference links.

## MVP

Included:
- Responsive application shell.
- A small number of defined sections.
- Local persistence.
- Export/import backup.
- Basic empty and error states.

Not initially included:
- Multi-user accounts.
- Social features.
- Complex collaboration.
- Backend synchronization without a clear need.

## Example requirements

- FR-001: A user can create, edit, and delete an item.
- FR-002: Changes persist after reload.
- FR-003: A user can export a documented backup format.
- FR-004: An invalid backup is rejected without corrupting current data.
- NFR-001: Primary flows work on supported mobile and desktop viewports.

## Design considerations

Mobile-first hierarchy, restrained visual noise, touch-friendly controls, text wrapping inside cards, intentional nested scrolling, and designed empty/loading/error/confirmation states.

## Architecture questions

Is local-only storage sufficient? Is offline behavior required? Is a PWA useful? What is the backup format? What happens if browser storage is cleared?

## First milestone

Build the app shell → one representative section → persistence → backup/restore → mobile/desktop verification → decide what can be generalized.
