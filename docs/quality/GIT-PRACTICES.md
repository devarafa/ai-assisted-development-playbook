# Git Practices for AI-Assisted Work

## Before editing

Inspect `git status` and identify existing user changes. A dirty working tree is not permission to discard or overwrite work.

## During implementation

Keep changes focused and reviewable. Use branches when collaboration, release stability, or risk makes them useful.

## Before committing

Review the diff and staged files. Check for secrets, local configuration, debug output, unrelated formatting changes, and accidental generated files. Run relevant checks.

## Checkpoints

Commit coherent, verified units such as a completed feature or tested bug fix. Use meaningful commit messages.

## Dangerous operations

Commands that reset or delete work, rewrite shared history, or force-push require explicit approval. Examples include `git reset --hard`, `git clean -fd`, force push, and branch deletion.

## AI agent rule

Never use Git cleanup or history-rewriting commands to make a task easier without first explaining the impact and obtaining approval.
