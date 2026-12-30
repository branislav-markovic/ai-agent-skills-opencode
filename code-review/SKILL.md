---
name: code-review
description: Reviews the current Git branch and uncommitted changes for merge safety
---

# Code Review Rules

## Review Workflow

1. Run `git branch --show-current`. If the branch is `master`, `develop`, or HEAD is detached, stop and ask the user to switch to a feature branch.
2. Find the merge base with `origin/develop`, falling back to `origin/master`. If neither works, ask which branch to compare against.
3. Review the commits and diff since the merge base. Check `git status --short` and include staged, unstaged, and relevant untracked changes. Label findings from those changes as **uncommitted**.
4. Read surrounding code where needed to verify findings. Focus on bugs, missed edge cases, breaking changes, security issues, error handling, and leftover debug code or TODOs that affect merge safety. Skip style-only feedback.

## Output Format

**1. What's this PR about?**  
Summarize the change in 1–3 simple sentences.

**2. How safe is it to merge?**  
Choose **Safe**, **Safe after minor fixes**, or **Not safe**. Give a one-sentence reason.

**Findings**
- 🔴 Must fix: `path/file:line` — issue and suggested fix
- 🟡 Should fix: `path/file:line` — issue and suggested fix
- 🟢 Nit: `path/file:line` — short note

List the most severe findings first. Omit unused severity levels. If there are no findings, write “No issues found.”

**Testing**  
Do you want to test this? I can use mocks or give you step-by-step UI testing instructions.

## Rules

- Keep explanations concise and simple.
- During review, do not edit files, commit, push, or run tests.
- Test only after the user explicitly confirms. Prefer mocks for logic checks.
- For UI testing, give the user numbered steps: how to start the UI, where to navigate, what to do, and what to expect at each step. The user performs the UI test.
