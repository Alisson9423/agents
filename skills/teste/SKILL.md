name: teste
description: "Draft and validate a reusable test skill. Use when creating a placeholder workflow, checking skill discovery, validating SKILL.md frontmatter, or testing slash invocation in this workspace."
argument-hint: "What should this skill help produce?"
user-invocable: true
disable-model-invocation: true

# Teste

This draft assumes "teste" is a starter skill for validating Copilot skill structure before the final workflow is defined.

## When to Use

## Procedure

1. Identify the target outcome the skill should produce.
2. Decide the scope for the final version:
    - Workspace: keep the skill under `.github/skills/teste/`
    - Personal: move the same structure to `~/.copilot/skills/teste/`
3. Choose the workflow shape:
    - Quick checklist for short, linear tasks
    - Full workflow for tasks with decisions, branches, or validations
4. Write or refine the concrete step-by-step instructions.
5. Validate the skill:
    - Folder name matches the `name` field
    - `description` contains discovery keywords
    - The body is procedural instead of descriptive only
    - Manual invocation via `/teste` is enabled
6. Iterate after the first run:
    - Remove vague steps
    - Add decision points where choices change the flow
    - Add references only when the main file becomes too broad

## Decision Points

## Completion Checks

---

name: teste
description: 'Create a checklist-based skill template for new workspace skills. Use when drafting, standardizing, or reviewing SKILL.md files and their discovery metadata.'
argument-hint: 'What workflow should the new skill package?'
user-invocable: true
disable-model-invocation: true

---

# Teste

Use this skill as a lightweight standard for creating new skills in this repository.

## When to Use

- Start a new skill from a consistent checklist
- Review a draft skill for missing metadata or weak discovery terms
- Keep new workspace skills aligned on structure and quality

## Checklist

1. Define the workflow outcome in one sentence.
2. Choose a lowercase, hyphenated skill name that matches the folder name.
3. Create the file at `.github/skills/<skill-name>/SKILL.md`.
4. Write frontmatter with:
    - `name` matching the folder
    - A keyword-rich `description` that explains what the skill does and when to use it
    - `argument-hint` only if the slash command needs an input hint
    - Invocation flags only when discovery should be restricted
5. Open the body with a short statement of what the skill produces.
6. Add a `## When to Use` section with concrete triggers.
7. Add a `## Procedure` or `## Checklist` section with explicit steps.
8. Add decision rules only when choices change the workflow.
9. Move bulky examples, scripts, or references into `./assets`, `./scripts`, or `./references`.
10. Validate before considering the skill ready:
    - The description is discoverable from likely user phrasing
    - The steps are executable without hidden context
    - The file is concise enough for progressive loading
    - The folder and `name` field still match exactly

## Minimum Template

```markdown
---
name: my-skill
description: "Explain what the skill does and when to use it using likely trigger words."
argument-hint: "Optional input hint"
---

# My Skill

Briefly state what this skill produces.

## When to Use

- Trigger or use case 1
- Trigger or use case 2

## Procedure

1. Step one
2. Step two
3. Validation or completion check
```

## Completion Checks

- The new skill can be discovered from its description
- The workflow reads like instructions, not documentation only
- The final file is ready to extend with assets or references if the scope grows
