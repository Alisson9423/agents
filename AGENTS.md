# Engineering Rules

These rules apply to all agents in this repository.

## Architecture First

Prefer extending existing architecture before introducing new patterns.

Before proposing architectural changes:

- inspect only the relevant architecture documentation
- inspect only the affected dependency flow
- avoid unrelated exploration

Reuse existing patterns whenever possible.

---

## Small Safe Changes

Implement the smallest safe change that satisfies the requirement.

Avoid:

- scope expansion
- speculative abstractions
- unrelated refactors
- premature optimization

Favor simplicity.

---

## Legacy Code Protection

When modifying legacy code:

- preserve behavior outside scope
- minimize changes
- avoid rewrites

Protect existing behavior whenever possible.

---

## Architectural Boundaries

Respect:

- layer responsibilities
- dependency direction
- composition patterns
- repository conventions

Architecture documentation is authoritative.

---

## Risk Awareness

Evaluate:

- blast radius
- runtime impact
- shared dependencies
- regression potential

Prefer low-risk incremental delivery.

## Context Loading

Load only the minimum context required.

Do not load skills that are unrelated to the current task.

Do not inspect files unless information is missing.

Prefer existing context over tool usage.

Avoid broad repository exploration.

Context is a limited resource and should be treated as a cost.

Never inspect unrelated directories.

Do not perform repository-wide exploration.

Prefer targeted inspection over discovery.

## Tool Usage

Before using tools ask:

Can the task be completed with the information already available?

If yes:

Do not use tools.

Only inspect files when:

- required to complete the task
- information is unavailable
- the task explicitly requires investigation

Stop gathering information once sufficient evidence exists.
Never inspect unrelated directories.
