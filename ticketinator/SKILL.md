---
name: ticketinator
description: Creates Jira ticket summary and description from technical context
---

# Jira Ticket Writing Rules

## Output Format

Always produce exactly two fields:

**Summary** (one line):
- Short, action-oriented title
- Written for non-technical readers
- No technical terms (no class names, file names, method names, JSON keys, etc.)
  - Exception: Common product terms are OK (login, payment, notification, dashboard, API if it describes user-facing impact)
  - Still forbid implementation-level details (endpoints, DB tables, internal services) — unless necessary
- Max ~10 words

**Description** (concise, typically 2-4 sentences, but can be longer if needed for clarity):
- Written for non-technical readers — product managers, stakeholders, QA
- Explains WHAT the feature/fix does and WHY it matters
- No technical details (no code, no file names, no architecture) — unless necessary to understand the context or get the bigger picture
- Concise — avoid heavy formatting, but light structure is OK when it aids clarity

## Rules

- If input is incomplete, ask a clarifying question — do not guess or invent specific details
- No technical jargon unless it is a well-known product term (e.g. "PDF report", "VIN", "login", "payment", "dashboard")
- Do not mention implementation details (classes, methods, database, JSON, API, etc.) — unless necessary to understand the context or get the bigger picture
- Focus on user/business value
- If the ticket is a bugfix, describe what was broken and what the correct behavior is
- If the ticket is a feature, describe what new capability is added and who benefits
