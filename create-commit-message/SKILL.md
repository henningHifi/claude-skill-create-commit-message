---
name: create-commit-message
description: Generate a short commit message from recent git changes. Use when the user wants a ready-to-paste commit message without formatting.
allowed-tools: Bash
model: sonnet
---
Run `git diff --staged` and `git diff` (unstaged) and `git status` to understand what changed. If nothing is staged, ask the user what to do next because of no staged changes.

Write a commit subject line followed by a short body with the most important highlights.
Use plain english language.

Rules for the subject line:
- No conventional commit prefixes (no feat:, fix:, chore: etc.)
- If useful or important, start with the area or component, followed by the key change — or write a direct sentence if no clear area applies
- Examples: "Fixes missing attribute check in...", "Updates Docblock and removes unused methods from...", "Signup: creates new view template", "Payments: fixes webhook parameters for new API version"
- Keep it under 72 characters
- Describe the *what*, not the mechanics ("add X" not "modify file Y")
- If multiple important changes exist, include more than one highlight in the subject if it helps understanding — e.g. "Newsletter: Signup implemented with Brand API and DOI flow"

Rules for the body:
- Separate from subject with one blank line
- 2–5 bullet points maximum, each starting with `-`
- No indentation for easy copying
- Only highlight non-obvious changes, key decisions, or things worth knowing at a glance
- Skip trivial or self-evident changes
- No markdown formatting beyond the `-` bullets

Output only the raw commit message — no code block, no quotes, no explanation.
