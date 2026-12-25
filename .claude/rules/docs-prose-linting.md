---
paths:
  - "docs/**/*.md"
  - "docs/**/*.mdx"
  - "**/README.md"
---

# Contributing Docs Prose Linting

Upon creating or editing a Markdown file under `docs/` or a `README.md` file, execute the
`bitwarden-writing-tools:linting-ai-prose` skill on the document before completing the task.

- Run it only on files changed in the session. Do not run it on unchanged files.
- Apply its edits, then run `npx prettier --write <file>` and `npx cspell lint <file>`.
- If the skill isn't available, say so and tell the user to install
  `bitwarden-writing-tools@bitwarden-marketplace`. Do not attempt to fall back to another prose
  linter or invent your own linting routine.
