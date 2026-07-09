# Handoff Markdown Template

Use this structure when the user wants to compress a context window or continue in another chat.

```markdown
# Project Context Handoff

## 1. Project Name

<!-- Short project name -->

## 2. Current Goal

<!-- What the user is trying to finish now -->

## 3. Tech Stack / Tools

- <!-- Language/framework/tool -->
- <!-- Database/platform/deployment -->

## 4. Important Links And Paths

Local:

```text
<!-- local URL or local path -->
```

Production/demo:

```text
<!-- deployed URL if any -->
```

Important files:

```text
<!-- file paths -->
```

## 5. Current Status

<!-- What is already working, partially working, or completed -->

## 6. Current Problems

1. <!-- Error/problem -->
2. <!-- Error/problem -->
3. <!-- Error/problem -->

## 7. Fixes Already Tried

- <!-- What was changed/tested -->
- <!-- What happened after testing -->

## 8. Next Steps

1. <!-- First thing the next chat should check -->
2. <!-- Second thing -->
3. <!-- Third thing -->

## 9. Setup Notes

<!-- Installation, env vars, database, deployment, commands -->

## 10. Security Notes

Do not include real secrets in this file.

Do not paste or commit:

```text
.env
API keys
database passwords
OAuth client secrets
tokens
private keys
```

Use placeholders:

```env
DB_PASSWORD=your_database_password
API_KEY=your_api_key
CLIENT_SECRET=your_client_secret
```

## 11. Prompt For New Chat

```text
Continue from this project context. First read this handoff, then inspect the project files if available, then help me continue from the current issue.
```
```

## Handoff Quality Checklist

- Include the current goal in one sentence.
- Include exact error messages if available.
- Include exact URLs and callback paths if relevant.
- Include file paths, not vague descriptions.
- Separate local settings from production settings.
- Keep secrets out.
- End with a clear prompt for the new chat.

