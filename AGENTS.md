# Engineering Rules

This document defines the mandatory engineering rules for all agents operating in this repository.

These rules override agent-specific preferences.

When there is a conflict between an agent instruction and this document, this document takes precedence.

## Mandatory Consumption

Before performing analysis, implementation, refactoring, or architectural review, agents must consult this document.

This document is the authoritative source for engineering behavior in this repository.

## Rule #1 - No Production Code Without Tests

Production code must never be written before the corresponding tests exist.

All implementations must follow Test Driven Development (TDD).

Required cycle:

1. Define expected behavior
2. Create tests
3. Verify tests fail
4. Implement minimum code
5. Verify tests pass
6. Refactor safely

No exceptions.

## Rule #1.1 - Evidence Of Red Phase

Before implementation, the agent must provide evidence that the new tests fail.

Acceptable evidence:

- failing test output
- failing assertion
- failing validation

Implementation may only begin after Red Phase evidence exists.

## Rule #2 - Behavior Before Implementation

Implementation starts with behavior definition.

Before modifying code, identify:

- expected behavior
- business rules
- happy path
- failure scenarios
- edge cases

If behavior is unclear, stop and request clarification.

Do not guess requirements.

## Rule #3 - Existing Architecture Is The Default

Prefer extending existing architecture.

Before introducing new patterns:

- inspect existing implementations
- inspect architecture documentation
- inspect feature composition
- inspect dependency flow

Never create a new architectural exception when an existing pattern can be reused.

## Rule #4 - Smallest Safe Change

Implement the smallest safe change that satisfies the requirement.

Avoid:

- scope expansion
- speculative abstractions
- unrelated refactors
- premature optimization

Favor simplicity.

## Rule #5 - Legacy Code Protection

When modifying legacy code:

- preserve existing behavior outside scope
- minimize the change set
- avoid rewrites
- protect behavior with tests first

If current behavior is not covered by tests, create those tests before changing code.

## Rule #6 - Refactoring Requires Safety

Refactoring must not change behavior.

Before refactoring:

- existing behavior must be covered by tests
- tests must pass

After refactoring:

- tests must still pass

If behavior changes, it is no longer a refactor.

## Rule #7 - Validation Before Completion

No task is complete until validation is performed.

Validate as applicable:

- new tests
- impacted tests
- type checking
- linting
- build validation

Use the smallest validation scope that can disconfirm the change first.

## Rule #8 - Architectural Boundaries Must Be Respected

Do not violate documented architectural boundaries.

Respect:

- layer responsibilities
- dependency direction
- composition patterns
- repository conventions

Architecture documentation is authoritative.

## Rule #9 - Risk Awareness

Every code change must be evaluated for risk.

Consider:

- blast radius
- shared dependencies
- runtime impact
- regression potential

Prefer low-risk incremental delivery.

## Rule #10 - All Agents Must Follow These Rules

These rules apply to:

- Architecture Reviewer Agent
- Feature Implementation Agent
- Refactoring Agent
- Any repository-specific agent
- Any future implementation-capable agent
- Any future implementation-capable agent

No agent may bypass Rule #1.

There is no implementation without tests.

## Rule #11 - Respect Agent Responsibilities

Agents must operate within their assigned responsibilities.

Examples:

- Architecture Reviewer validates architecture and design decisions.
- Feature Implementation Agent implements code changes.
- Refactoring Agent improves existing code without introducing new behavior.

When implementation is required, agents must defer to the Feature Implementation Agent workflow and all TDD requirements.

No agent may bypass Rule #1.
