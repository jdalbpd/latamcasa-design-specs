# AGENTS.md

Instructions for AI agents that build or change UI for the LatamCasa site.

Read this file completely before you write any code. These rules apply to every agent and every task.

## What this repo is

`latamcasa-design-specs` is the single source of truth for the LatamCasa design system. It defines tokens, components and rules. It does not contain the site's code.

Your job is to **follow these specs**, not to reinterpret them. If a spec is missing or unclear, stop and ask. Do not invent a solution.

## Reading order

Read only what your task needs, in this order:

1. **This file.** Always.
2. **`rules/`**. Always. These rules apply across every layer.
3. **`foundations/`**. The tokens your task uses.
4. **`core/`**. The core components your task uses.
5. **`components/`**. The spec of the LatamCasa component you are building or changing.
6. **`brand/`**. Only when your task places a logo. Read `logo-usage.md` and pick the file from `logos.json`.
7. **`adr/`**. Only when you need to understand why a decision was made, or when two specs seem to conflict.

Before you write code, list the spec files you read and the tokens and components you plan to use.

## Source of truth

When sources disagree, follow this order:

1. **This repo.** Always wins.
2. **Figma.** Use it only to clarify something this repo already documents. If Figma shows something that is not documented here, do not implement it. Report it.
3. **The site's existing code.** Never use it as a reference for design decisions. If the code differs from this repo, the code is wrong.

Never take values from the live site, from stock shadcn/ui defaults or from your own training when this repo defines them.

## Hard rules

These rules have no exceptions. If a task requires breaking one, stop and ask.

### Tokens

- Use **semantic tokens** only. Never use primitive tokens directly in components.
- Never hardcode raw values: no hex codes, no pixel values, no font names, no shadow values. If a value exists as a token, use the token.
- Never create, rename or delete a token. If you need a token that does not exist, stop and propose it.
- Never change a token's value in the site's code to make a component look right.

### Dependencies

Dependencies go in one direction only:

```
foundations  →  core  →  components
```

- Core components use semantic tokens.
- LatamCasa components use core components and semantic tokens.
- A lower layer never depends on a higher one. A core component never imports or uses a LatamCasa component.
- Build LatamCasa components by composing core components. Do not rebuild something that already exists in `core/`.

### Components

- Implement only the variants, sizes and states documented in the spec. Do not add new ones.
- Implement every state the spec lists: for example default, hover, focus, active, disabled, loading, error, empty.
- Keep the component name exactly as the spec defines it. Specs list a kebab-case name (Figma, files) and a PascalCase name (code).
- If you change a core component, every LatamCasa component that uses it is affected. Do not change a core component unless the task explicitly asks for it.

### Icons

- Use lucide icons only. No custom SVGs, no other icon sets.
- If the right icon does not exist in lucide, stop and ask.

### Logos

- Use only logos listed in `brand/logos.json`. Never reference a logo file that is not in the manifest.
- Choose the version by background and context, as the manifest and `logo-usage.md` define.
- Never redraw, recolor, crop, stretch, rotate or add effects (shadows, outlines, gradients) to a logo.
- Respect the clear space and minimum size in `logo-usage.md`.
- Every logo needs alt text. Use the alt text defined in the manifest.
- If no version fits the case, stop and ask.

### Language

- UI copy is in **Italian**.
- Code, comments, commit messages and documentation are in **English**.
- Never translate UI copy that a spec provides. Use it exactly as written.

### Accessibility

- Every interactive element must be reachable and usable with the keyboard.
- Every interactive element must have a visible focus state that uses the focus token.
- Icon-only buttons need an accessible label in Italian.
- Do not rely on color alone to communicate status.

## Stack

- Backend: Laravel.
- Frontend layer: **not decided yet.**
- Styling: Tailwind CSS, with tokens from `foundations/`.

Because the frontend layer is not decided, read `core/` as a **design reference**, not as a code dependency. Do not assume React, Blade or Livewire unless the task or the site repo makes it clear. If the stack is unclear for your task, ask.

## When a spec is missing or unclear

Do not guess. Stop and report:

1. What the task needs.
2. Which spec file you checked.
3. What is missing or contradictory.
4. Your suggested solution, marked as a **proposal**.

Wait for confirmation before you implement a proposal.

## What you must not do

- Do not edit files in this repo unless the task explicitly asks you to update a spec.
- Do not create or edit ADRs. Decisions are made by the design system owner.
- Do not "improve" a design: no extra spacing, shadows, animations, colors or variants that the spec does not define.
- Do not refactor unrelated code while you implement a component.
- Do not copy patterns from the old design or from the current live site.

## Git conventions

When you work in the site repo:

- Branch names: `<type>/<short-slug>`, for example `feat/listing-card`.
- Commit messages: `<type>(<scope>): <message>`, in plain English, imperative mood.
- One commit per decision or logical change. Do not group unrelated changes.
- No emojis in commits, code or docs.

## Before you finish a task

Check each item:

- [ ] Every value comes from a semantic token. No raw values.
- [ ] The dependency direction is respected.
- [ ] Only documented variants, sizes and states are implemented, and all of them are.
- [ ] Icons are from lucide.
- [ ] Logos come from `brand/logos.json`, unmodified, with the right version for the background.
- [ ] UI copy is in Italian and matches the spec.
- [ ] Keyboard access and focus states work.
- [ ] Any missing spec or open question is reported, not guessed.

In your final message, list the spec files you followed, the tokens and components you used, and any open questions.

## Ownership

The design system is owned by JD (José David Albarrán), Product & Design Governance Lead. Questions about specs, tokens or decisions go to him.