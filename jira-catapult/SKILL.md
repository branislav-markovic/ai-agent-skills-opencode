---
name: jira-catapult
description: Creates a Jira ticket from technical context — generates summary/description using ticketinator skill, determines issue type and project, then runs the jira-ticket-creator script
---

# Jira Catapult Skill

## Purpose

Automates creating Jira tickets by:
1. Using `ticketinator` skill to generate human-readable summary and description
2. Determining issue type (Bug, Story, Task, etc.) — ask user if unsure
3. Determining project key (MP or CTI) — ask user if unsure
4. Executing the ticket creation script

## Script Location

`/home/branislav/automation_scripts/jira-ticket-creator/index.js`

## Usage

```bash
node --env-file=.env /home/branislav/automation_scripts/jira-ticket-creator/index.js -s "summary" -d "description" -p "MP" -t "Story"
```

## Workflow

### Step 1: Generate Summary + Description

Use the existing `ticketinator` skill to transform technical context into:
- **Summary**: Short, action-oriented, non-technical
- **Description**: 2-4 sentences, explains WHAT and WHY

### Step 2: Determine Issue Type

Valid issue types: `Bug`, `Story`, `Task`, `Epic`, etc.

**Logic:**
- If the context clearly describes a bug/defect → use `Bug`
- If the context clearly describes a new feature → use `Story`
- **If unclear** → Ask user: "Is this a Bug, Story, Task, or something else?"

### Step 3: Determine Project Key

Valid projects: `MP`, `CTI`

**Logic:**
- If context mentions CT Inspections, inspections, reports → use `CTI`
- If context mentions anything else (default) → use `MP`
- **If unclear** → Ask user: "Which project should this go to? MP or CTI?"

### Step 4: Execute Script

Run the script with the generated values:

```bash
node --env-file=.env /home/branislav/automation_scripts/jira-ticket-creator/index.js -s "<summary>" -d "<description>" -p "<project>" -t "<issueType>"
```

Print the command being executed and the result.

## Rules

- Always use `ticketinator` skill first to generate summary + description
- Ask user for issue type if not certain
- Ask user for project key if not certain
- Do not guess — when in doubt, ask
- Print the ticket URL from the response so user can access it
- If script fails, show the error clearly
