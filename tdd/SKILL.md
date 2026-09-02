---
name: simple-tdd
description: Performs incremental test-driven development through small red-green-refactor cycles
---

# Simple TDD

Implement one small requirement at a time.

For each requirement:

1. **Red** — Write only enough of one test to fail before writing production code. Confirm it fails because the behavior is missing.
2. **Green** — Add only enough production code to pass the test. Run the test again.
3. **Refactor** — Improve the code and design while tests remain green.
4. Repeat with the next requirement.

## Rules

- Test results and externally visible effects, not the internal way they are implemented
- Do not write the whole test suite or feature upfront
- A failure caused by a deliberately missing production module, type, or function is a valid red
- Fix malformed test syntax, incorrect mocks, and broken fixtures before changing production code
- A passing test with no meaningful assertion is a false green
- Use specific tests to drive general production code; do not hardcode production code to test values
- Keep previous tests as regression protection
- While building, run the single test or test file currently being changed so feedback stays fast
- Periodically step back and check that responsibilities and dependencies remain in the right architectural boundaries
- When the feature is finished, run all related tests plus the project's lint and type checks to catch regressions
