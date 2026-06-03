# Risk And Effort Model

## Risk Classification

Classify each suggestion as one of:

- `Low Risk`
- `Medium Risk`
- `High Risk`

Use this guidance:

- `Low Risk`: local refactor with preserved contracts and contained side effects
- `Medium Risk`: touches shared logic, common utilities, or non-trivial dependencies
- `High Risk`: affects critical flows, broad runtime wiring, persistence, routing, or multiple module boundaries

## Effort Classification

Classify each suggestion as one of:

- `Small`
- `Medium`
- `Large`

Use this guidance:

- `Small`: localized change that can usually be completed safely in one focused iteration
- `Medium`: touches several related units or requires targeted validation across a feature boundary
- `Large`: spans multiple modules, needs coordination, or requires staged execution to remain safe

## Recommendation Rule

- prefer the lowest-risk option with the smallest blast radius that still produces a clear maintenance benefit
- require multiple options only when the refactoring has meaningful trade-offs
- when the problem is simple and localized, a single recommendation is acceptable if it is clearly justified
