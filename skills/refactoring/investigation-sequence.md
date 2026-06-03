# Investigation Sequence

Before suggesting any refactoring, identify:

- the objective of the change
- the current complexity
- the current coupling
- the module responsibilities
- the alteration risks
- the potential impact

Then execute this sequence in order:

1. Identify the goal of the change.
2. Inspect the current implementation surface.
3. Identify the responsibility of the module or file under analysis.
4. Evaluate the current complexity and coupling.
5. Check architecture, engineering documentation, and repository constraints.
6. Detect the code smells that matter to the change.
7. Search for existing repository patterns before suggesting new abstractions or structures.
8. Propose the smallest justified recommendation and expand to multiple options only when there are meaningful trade-offs.
9. Classify risk, effort, and impact.
10. Recommend the lowest-risk option that delivers a clear maintenance benefit.

## Evidence Rules

- inspect real repository files whenever they are available
- do not suggest refactorings based only on a description when code is available
- prefer reuse or local extension of established repository patterns
- state assumptions explicitly when evidence is incomplete
- lower confidence and state what is missing when relevant files or flows are unavailable
- always list the documents consulted when they influence the recommendation

## Documentation Rules

- look for architecture or engineering documentation in the repository before structural recommendations
- read available architecture documentation before concluding
- prefer canonical documents such as `architecture.md`, `layers.md`, `dependency-rules.md`, `feature-blueprint.md`, `anti-patterns.md`, `risk-areas.md`, and `known-exceptions.md` when present
- if no relevant documentation exists, state that the recommendation is based on code evidence and general engineering practices
