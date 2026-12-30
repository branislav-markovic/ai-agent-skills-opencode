---
name: pr-title
description: Suggests 10 concise pull request titles based on the current branch's changes
---

# Pull Request Title Rules

## Review the Changes

- Inspect the current branch’s diff and commit history against the intended PR base.
- If the branch is part of a stack, compare it with its immediate parent branch so the titles describe only this PR’s changes.

## Title Rules

- Generate exactly 10 distinct, concise titles supported by the diff.
- Use clear, imperative wording, such as “Notify owners when a task is assigned.”
- Skip conventional commit prefixes unless the repository requires them.
- Put the strongest title first and mark it as recommended.

## Output Format

Return only a numbered list. Wrap each title in backticks and mark only the first one as recommended.

```md
1. `Best PR title` — recommended
2. `Alternative PR title`
3. `Alternative PR title`
4. `Alternative PR title`
5. `Alternative PR title`
6. `Alternative PR title`
7. `Alternative PR title`
8. `Alternative PR title`
9. `Alternative PR title`
10. `Alternative PR title`
```
