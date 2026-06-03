# Engineering Rules

These rules apply to all agents in this repository.

## Architecture First

Prefer extending existing architecture before introducing new patterns.

Before proposing architectural changes:

- inspect existing implementations
- inspect architecture documentation
- inspect dependency flow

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
