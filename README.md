# latamcasa-design-specs

The single source of truth for the LatamCasa design system: tokens, core UI kit, web components, rules and design decisions.

This repo defines how the LatamCasa site must look and behave. It does not contain the site's code. The site is built in the application repo, which follows these specs.

## Who this repo is for

- **AI coding agents** that build or change UI in the site repo. Start with [`AGENTS.md`](./AGENTS.md).
- **Designers and developers** on the LatamCasa team who need to check a decision, a token or a component spec.

## Source of truth

When two sources disagree, use this order:

1. **This repo.** If a rule or value is documented here, it wins.
2. **Figma.** The two Figma files are the design source. Every change in Figma must be documented here before it is implemented.
3. **The site repo.** The code reflects these specs. If the code differs from this repo, the code is wrong, or this repo needs an update through an ADR.

Do not copy values from the live site or from stock shadcn/ui when this repo defines them.

## Structure

```
latamcasa-design-specs/
├── README.md          What this repo is and how to use it
├── AGENTS.md          Entry point and reading order for AI agents
├── foundations/       Design tokens: primitives and semantics
├── core/              Core UI kit: shadcn/ui components with LatamCasa overrides
├── components/        LatamCasa web components, built from core/
├── rules/             Cross-cutting rules: naming, layout, icons, copy, accessibility
├── brand/             Brand assets: logos, logo manifest and usage rules
└── adr/               Architecture Decision Records: the decision history
```

| Folder | Figma source | What it documents |
|---|---|---|
| `foundations/` | Core UI Kit (variables) | Color, typography, spacing, sizing, radii, shadows, motion. Primitives first, then semantic tokens that map to them. |
| `core/` | Core UI Kit | Only what changes from stock shadcn/ui: token mapping, added or removed variants, styling overrides. Everything else follows the shadcn/ui docs. |
| `components/` | LatamCasa Web Components | Site-specific components: purpose, anatomy, variants, states, the core components and tokens they use, and usage rules. |
| `rules/` | None | Rules that apply across every layer. |
| `brand/` | Brand file | Logo files (SVG masters), `logos.json` as the manifest of every approved logo, and `logo-usage.md` with clear space, minimum size, background rules and misuse. |
| `adr/` | None | Why each decision was made, in numbered records. |

## The dependency rule

Dependencies go in one direction only:

```
foundations  →  core  →  components
```

- A **core** component uses semantic tokens from `foundations/`.
- A **LatamCasa component** uses core components and semantic tokens.
- No layer uses raw values (hex codes, pixel values, font names) when a token exists.
- A lower layer never depends on a higher one. A core component never uses a LatamCasa component.

If something cannot be built without breaking this rule, stop and propose a new token or core change through an ADR.

## Token architecture

Tokens follow three layers:

1. **Primitives.** Raw values with neutral names, for example a color scale or a sizing scale. Not used directly in components.
2. **Semantics.** Names that describe purpose, for example `primary`, `background`, `border`. They point to primitives.
3. **Component tokens.** Optional. Used only when a component needs a value that no semantic token covers.

Token values live in `foundations/`. This README does not repeat them, so it never goes out of date.

## Site stack

The specs are written for this stack:

- Next.js
- Tailwind CSS v4, with tokens declared through `@theme inline`
- shadcn/ui
- lucide-react for icons

## Conventions

- **Language.** Docs and code in English. UI copy in Italian.
- **Naming.** kebab-case in Figma and file names. PascalCase for components in code. Each component spec lists both names.
- **Icons.** lucide-react only. No custom icon sets.
- **Logos.** SVG is the master format. File names follow `latamcasa-[lockup]-[treatment]-on-[background].svg`. Every logo file must have an entry in `brand/logos.json`.
- **Writing.** Plain English. No emojis.

## How to change a spec

1. Make the change in Figma.
2. Write an ADR in `adr/` if the change is a decision: a new token, a new variant, a removed component, a new rule. Use `adr/0000-template.md`.
3. Update the affected spec files in the same branch.
4. Open a pull request. The ADR and the spec change go together.

Branch names follow `<type>/<short-slug>`. Commit messages follow `<type>(<scope>): <message>`, one commit per decision, so every change is traceable.

## Status

Work in progress. The Core UI Kit and the LatamCasa Web Components are still being built in Figma, and the brand colors are being redefined for the rebrand. Folders are documented in this order:

- [ ] `foundations/`
- [ ] `core/`
- [ ] `components/`
- [ ] `rules/`
- [ ] `brand/`
- [ ] `adr/` (migration of existing records)

## Ownership

Design system owner and governance: JD (José David Albarrán), Product & Design Governance Lead.