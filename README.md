# AI Agent Skills for OpenCode

A curated collection of practical skills for OpenCode AI agents that enforce best development practices, improve code quality, and maintain project consistency.

 🎯 Purpose
 
These skills help AI agents:
- Follow structured workflows instead of rushing to code
- Maintain simplicity and avoid over-engineering
- Respect existing codebase patterns
- Consult before making assumptions
- Deliver production-ready solutions

  
 📦 Available Skills

 
### `piece-of-cake`

Enforces planning-first workflow with specification files for features and bugfixes.

**Key Principles:**

- ✅ Planning before coding
- ✅ Simplicity over complexity
- ✅ Consultation when unsure
- ✅ No over-engineering
- ✅ Following existing patterns

### `code-review`

Reviews the current Git branch and uncommitted changes for merge safety.

**Key Principles:**

- ✅ Reviews branch changes and uncommitted work
- ✅ Prioritizes merge safety
- ✅ Reports findings by severity
- ✅ Skips style-only feedback
- ✅ Remains read-only during review

### `jira-catapult`

Creates Jira tickets from technical context using the ticketinator skill and the configured Jira ticket creation script.

**Key Principles:**

- ✅ Uses ticketinator for ticket content
- ✅ Determines the appropriate issue type
- ✅ Asks when the issue type is unclear
- ✅ Executes the configured ticket creation script
- ✅ Prints the resulting ticket URL

### `pr-description`

Writes a concise, copy-ready pull request description based on the current branch's changes.

**Key Principles:**

- ✅ Uses only supported facts
- ✅ Covers only the current PR's changes
- ✅ Explains the summary, need, and changes
- ✅ Returns copy-ready Markdown
- ✅ Avoids inventing behavior or validation

### `pr-title`

Suggests 10 concise pull request titles based on the current branch's changes.

**Key Principles:**

- ✅ Generates exactly 10 distinct titles
- ✅ Uses clear, imperative wording
- ✅ Bases titles on the current changes
- ✅ Marks the strongest title as recommended
- ✅ Avoids unsupported or invented details

### `simple-tdd`

Performs incremental test-driven development through small red-green-refactor cycles.

**Key Principles:**

- ✅ Implements one requirement at a time
- ✅ Follows red-green-refactor cycles
- ✅ Writes only enough test code to fail
- ✅ Keeps previous tests as regression coverage
- ✅ Runs focused tests before broader validation

### `ticketinator`

Creates Jira ticket summaries and descriptions from technical context.

**Key Principles:**

- ✅ Produces a short, action-oriented summary
- ✅ Writes for non-technical readers
- ✅ Explains what changed and why it matters
- ✅ Avoids implementation jargon
- ✅ Asks for clarification instead of guessing
