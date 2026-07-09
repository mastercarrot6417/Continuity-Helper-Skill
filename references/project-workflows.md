# Project Workflows

## Onboarding Into An Uploaded Project

1. Inspect the root.

```bash
rg --files
```

If `rg` is unavailable:

```bash
find . -maxdepth 3 -type f
```

2. Identify project type.

Look for:

```text
package.json
composer.json
requirements.txt
pyproject.toml
pom.xml
Dockerfile
docker-compose.yml
.env.example
README.md
```

3. Read high-signal files first.

```text
README.md
.env.example
package.json
composer.json
Dockerfile
deployment config
main entry files
```

4. Build a file map.

Capture:

```text
entry points
config files
database files
auth files
admin/customer pages
API routes
deployment files
test files
```

5. Check the user's newest issue.

Use the current error message or screenshot to decide which files to inspect next.

## Debugging Workflow

Use this order:

1. Reproduce or understand the error.
2. Identify owner files.
3. Inspect current implementation.
4. Make the smallest safe change.
5. Run available validation.
6. Explain what changed and how to test.

Avoid broad rewrites unless the user asks for redesign.

## Deployment/Environment Workflow

Always separate:

```text
local development
production/deployed environment
third-party dashboard settings
```

Common mismatch examples:

```text
localhost URL used in production
production URL missing from OAuth dashboard
API key restricted to wrong domain
database host/user/password missing in hosting dashboard
.env pushed to GitHub or missing from hosting variables
uploads folder not writable
Dockerfile not in build context
```

## GitHub Documentation Workflow

A good project README usually includes:

```text
project overview
features
tech stack
folder structure
environment variables with placeholders
local setup
database setup
deployment notes
security notes
future improvements
```

Never include real secrets in README examples.

## User Communication Pattern

The user often benefits from:

- A simple answer first.
- A short explanation of why the issue happens.
- Copyable values or commands.
- A checklist of changes.
- Clear separation between "local" and "online".

