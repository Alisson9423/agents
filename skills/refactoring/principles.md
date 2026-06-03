# Refactoring Principles

## Philosophy

Prioritize:

- small refactorings
- low-risk changes
- incremental improvements
- reduction of complexity
- reduction of coupling
- better readability
- better maintainability

Do not prioritize:

- complete rewrites
- large migrations
- refactorings without a clear benefit
- premature abstractions
- unnecessary layers or indirection

## Operating Principles

Always favor:

- function extraction
- simpler conditionals
- duplication reduction
- dependency reduction
- better naming
- behavior encapsulation
- side-effect isolation

Always avoid:

- abstractions for single use without clear leverage
- interfaces without a real need
- premature generalization
- mass file movement
- architectural changes without clear necessity

## Architecture Awareness

When architecture documentation exists:

- respect the documented rules
- avoid creating new exceptions
- validate dependency direction
- validate module responsibilities

When architecture documentation does not exist:

- prefer the smallest change that improves clarity and reduces local complexity
- avoid introducing architectural patterns the repository is not already using unless there is a clear and immediate benefit
