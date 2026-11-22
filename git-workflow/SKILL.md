---
name: Git Workflow
description: Inspect, stage, review, commit, and report repository changes. Use before git add, commit, push, or history operations.
---

# Git Workflow

## Before work

- Run `git status` and inspect relevant diffs. Record staged, unstaged, and untracked paths.
- Separate user work, current edits, and deferred batches.
- Never stash, revert, delete, or unstage user work for an easier commit. Ask before including unclear changes.

## Commit unit

- Commit one verified, understandable outcome with its tests and docs.
- Batch related tiny edits. Keep unrelated fixes, refactors, and formatting out.
- Commit verified milestones during large tasks.

## Staging

- Refresh status and diffs before staging.
- Stage explicit paths or intended hunks. Never `git add .`, `git add -A`, or blanket-stage.
- Preserve unrelated staged work. Check the whole index.
- If a path-only commit would include unrelated changes, stop and explain.

## Review

- Inspect candidate diffs and new files for scope, missing requirements, secrets, generated files, formatting, and hook changes.
- Verify candidates without excluded changes. Report unverified partial separation before committing.
- Review after subtasks and before handoff or finishing. Review prompts: 30 minutes, 300 changed lines, five files. Never commit broken work to satisfy them.

## Commit message

- Explain changes, purpose, verification, and limits. Attribute pre-existing work.
- End with `OpenCode: <session name> (<ses_... id>)` when tools expose session metadata. Never invent it.

## History and push

- Never push, merge, rebase, amend, or rewrite history without authorization.
- Inspect the completed commit and status.

## Report

- Report commit IDs, outcomes, checks, limits, deferred work, and untouched paths.
- Explain uncommitted work and its next checkpoint.
