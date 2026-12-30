---
name: pr-description
description: Writes a concise, copy-ready pull request description based on the current branch's changes
---

# Pull Request Description Rules

## Review the Changes

- Inspect the current branch’s diff and commit history against the intended PR base.
- If the branch is part of a stack, compare it with its immediate parent branch so the description covers only this PR’s changes.
- Use only facts supported by the diff, commit history, or context the user explicitly provided. Do not invent behavior, motivation, validation, or test results.

## Writing Rules

- **Summary:** In one or two sentences, explain what changed and what it accomplishes.
- **Why we need this:** Explain the problem or need, why this change was introduced, and how users benefit. Keep the rationale concise and grounded in the available evidence.
- **Changes:** List specific changes in short bullets that are easy to review.

## Output Format

Return only one copy-ready Markdown code block using these exact headings:

```md
## Summary

[Concise description of the purpose and outcome.]

## Why we need this

[Concise explanation of the need, why the change was introduced, and how users benefit.]

## Changes

- [Specific change]
- [Specific change]
```
