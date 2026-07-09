---
name: project-continuity-helper
description: Continue work on any software, school, client, or documentation project from prior context, uploaded files, handoff markdown, source-code zips, screenshots, deployment errors, or partially completed work. Use when the user asks Codex to understand what they are currently doing, compress context into a reusable markdown file, resume a project in a new chat, debug a codebase after upload, prepare GitHub/README/deployment notes, or create a project handoff that another chat can follow.
---

# Project Continuity Helper

## Purpose

Help Codex quickly understand a project, preserve continuity, and continue useful work without relying on long chat history.

Use this skill to convert messy project context into a clear working model:

- What the project is.
- What files exist.
- What the user is trying to finish.
- What has already been tried.
- What is currently broken or pending.
- What the next assistant should do first.

## Core Workflow

1. Ground the project.
   - Read any handoff markdown, README, assignment brief, screenshots, error text, or uploaded archive first.
   - If code is available, inspect the tree before giving code-specific advice.
   - Use `rg --files` first for file discovery.

2. Build a short working model.
   - Identify stack, important folders, entry points, env files, database/config files, and deployment files.
   - Separate facts from assumptions.
   - Keep secrets out of notes and examples.

3. Continue from the user's current problem.
   - If the request is debugging, find likely owner files and inspect them before proposing edits.
   - If the request is deployment/configuration, separate local settings from production settings.
   - If the request is documentation, produce copyable markdown with placeholders for secrets.

4. Preserve continuity.
   - Update or create a handoff markdown when the user asks to move to another chat.
   - Include current status, URLs, setup steps, errors, fixes tried, pending tasks, and file map.
   - Do not include real passwords, API keys, tokens, or private credentials.

## When To Read References

Read `references/handoff-template.md` when creating a context-compression or new-chat handoff markdown.

Read `references/project-workflows.md` when debugging or onboarding into a project from source code, a zip file, or scattered context.

## Practical Rules

- Do not guess file names when the project files are available; inspect them.
- Do not tell the user to reinstall or restart tools until simpler checks are done.
- Explain dashboard/configuration tasks as click paths and exact fields.
- Give beginner-friendly steps for GitHub, deployment, localhost, environment variables, database setup, and command-line tasks.
- Mention when a command cannot be run because a runtime is missing.
- If creating reusable files, store them as markdown and use placeholders for secrets.
- If the user pastes secrets, warn them briefly and recommend rotating/regenerating the exposed values.

## Output Patterns

For debugging:

```text
Problem:
Likely cause:
Files/settings to check:
Fix steps:
How to test:
```

For handoff markdown:

```text
Project:
Current goal:
Stack:
Important URLs/files:
Completed work:
Current issues:
Fixes tried:
Next steps:
Security notes:
Prompt for new chat:
```

For deployment/config:

```text
Local setting:
Production setting:
Dashboard location:
Exact value/pattern:
Redeploy/retest step:
```

