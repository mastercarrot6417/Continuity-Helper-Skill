# Project Continuity Helper Skill

`project-continuity-helper` is a reusable Codex skill for continuing any project from previous context, uploaded files, handoff notes, screenshots, source-code zip files, deployment errors, or partially completed work.

It is designed for situations where a project has many moving parts and the next chat needs to quickly understand what is happening without reading the entire old conversation.

## What This Skill Helps With

- Continue a project from a context handoff file
- Understand uploaded source-code zip files
- Inspect project structure before giving code advice
- Debug errors step by step
- Separate local setup from deployed/production setup
- Prepare GitHub `README.md` files
- Create clean project handoff markdown files
- Keep secrets out of shared files
- Summarize current project status for a new chat

## When To Use It

Use this skill when you want Codex to help with:

- "Read this project and understand what I am doing."
- "Continue from this handoff file."
- "Help me compress this chat into a markdown file."
- "I changed to a new chat, continue from here."
- "Read this zip file and tell me what is broken."
- "Help me prepare README/deployment notes."
- "Help me debug this project setup."

## Skill Folder Structure

```text
project-continuity-helper/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── handoff-template.md
    └── project-workflows.md
```

## Files Included

| File | Purpose |
|---|---|
| `SKILL.md` | Main skill instructions and trigger description |
| `agents/openai.yaml` | Display name, short description, and default prompt |
| `references/handoff-template.md` | Template for compressing project context into markdown |
| `references/project-workflows.md` | Workflow for onboarding, debugging, deployment, and README preparation |

## Main Workflow

The skill guides Codex to:

1. Read any handoff file, README, assignment brief, screenshot, error message, or uploaded archive.
2. Inspect the project files before giving code-specific advice.
3. Identify the project stack, important folders, entry points, config files, and deployment files.
4. Separate facts from assumptions.
5. Continue from the user's newest issue.
6. Create or update a handoff markdown file when needed.
7. Avoid exposing secrets such as passwords, tokens, API keys, and `.env` values.

## Example Prompts

```text
Use $project-continuity-helper to read this project zip and explain what I am currently doing.
```

```text
Use $project-continuity-helper to create a markdown handoff file so I can continue in another chat.
```

```text
Use $project-continuity-helper to debug this deployment error and tell me which files or settings to check.
```

```text
Use $project-continuity-helper to prepare a GitHub README for this project.
```

## Handoff Markdown Support

The skill includes a reusable handoff template with sections such as:

- Project name
- Current goal
- Tech stack
- Important links and paths
- Current status
- Current problems
- Fixes already tried
- Next steps
- Setup notes
- Security notes
- Prompt for the new chat

This makes it easier to move from one chat to another without losing project continuity.

## Security Rules

Do not include real secrets in handoff files, README files, or GitHub commits.

Do not paste or commit:

```text
.env
API keys
database passwords
OAuth client secrets
tokens
private keys
```

Use placeholders instead:

```env
DB_PASSWORD=your_database_password
API_KEY=your_api_key
CLIENT_SECRET=your_client_secret
```

## Recommended Use

For best results, provide at least one of these:

- Project zip file
- `README.md`
- Context handoff markdown
- Error message or screenshot
- Folder/file structure
- Current goal and what is not working

Then ask Codex to use `project-continuity-helper` to continue from there.

## Status

This skill has been validated and packaged as:

```text
project-continuity-helper-skill.zip
```

