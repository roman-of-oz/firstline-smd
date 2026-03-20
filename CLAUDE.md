# Firstline SMD Engineering Constitution

`firstline-smd` must reflect peak engineering quality: clear architecture, strong defaults, ruthless scope control, excellent UX, strict verification, and zero tolerance for sloppy patterns that make agentic work unsafe.

Read `AGENTS.md` before making architectural decisions. It is the canonical source of truth for project governance.

## Mission

Build a clean-slate Firstline platform on Next.js 16 + Supabase with:
- exact landing-page parity in content and overall visual identity with the legacy site
- a more polished, handcrafted marketing experience
- a production-grade internal app foundation that scales with agentic engineering

## Non-Negotiables

1. Prefer simple, explicit systems over clever abstractions.
2. Preserve a single source of truth for auth, schema, and design decisions.
3. Never introduce duplicate paradigms for the same concern.
4. Server Components are the default. Client Components require a clear reason.
5. No client-side direct database access outside approved Supabase patterns.
6. No large god files, ambiguous modules, or "temporary" architecture.
7. Security, accessibility, and performance are product requirements, not cleanup work.
8. Tests and verification are mandatory for behavior changes.

## Core Engineering Standards

- Build for long-term maintainability, not fast patchwork.
- Favor explicit, typed, easily reviewable code over clever abstractions.
- Never create parallel systems for auth, routing, data access, or styling.
- Split code by domain before files become hard to reason about.
- Treat security, accessibility, and performance as baseline requirements.
- When changing behavior, require tests or an explicit user-approved exception.

## Mandatory Skill Usage

Agents must invoke the relevant skill before acting when the trigger applies. If a skill applies, using it is mandatory.

| Trigger | Required skill |
|---|---|
| Looking for installable capabilities or workflows | `find-skills` |
| Using framework or library APIs | `documentation-lookup` |
| Creative design, architecture, or ambiguous product work | `brainstorming` |
| Multi-step execution plan | `writing-plans` |
| Feature, bugfix, or refactor (unless config-only or generated scaffolding) | `test-driven-development` |
| Debugging failures or unexpected behavior | `systematic-debugging` |
| Any Next.js/App Router work | `next-best-practices` |
| Caching, PPR, `use cache`, cache tags/life | `next-cache-components` |
| React/Next component performance or refactors | `vercel-react-best-practices` |
| Shared component APIs or reusable primitives | `vercel-composition-patterns` |
| Landing or marketing UI design/build work | `frontend-design` |
| UI/UX/accessibility review | `web-design-guidelines` |
| SQL, schema, RLS, indexes, query tuning | `supabase-postgres-best-practices` |
| Editing `AGENTS.md`, `CLAUDE.md`, or `.cursor/rules/` | `create-rule` |
| Before claiming success or completion | `verification-before-completion` |

## Architecture Rules

- Use Next.js App Router with domain-oriented modules under `src/`.
- Only add `use client` when interaction or browser APIs require it.
- Keep route segments thin; move logic into typed server/domain modules.
- Use Supabase Auth consistently with SSR-safe patterns.
- Use Supabase migrations as the canonical schema history.
- Enforce Row Level Security deliberately; default deny, then grant narrowly.
- Prefer server actions for trusted mutations and route handlers for external/webhook/API boundaries.
- Keep boundaries explicit between marketing, app shell, auth, CRM, teams, and database concerns.

## UI System Rules

- Marketing/landing UI is custom and handcrafted. Do not build the landing out of stock shadcn-looking sections.
- Dashboard and internal app surfaces may use shadcn/ui primitives.
- Even in the app, shadcn is a primitive layer, not the product design language.
- Public marketing pages should feel editorial, premium, and intentionally designed.
- All UI must meet accessibility, responsive, and motion-quality standards.
- Preserve the legacy landing page's copy direction and section structure unless the user explicitly changes them.

## Code Quality Rules

- Prefer composition over boolean-prop-heavy components.
- Keep modules small and cohesive. Split before files become difficult to reason about.
- Avoid barrel imports in performance-sensitive code.
- Use strong typing at boundaries; no `any` without a documented reason.
- Comments should explain non-obvious intent, not restate code.
- Remove dead code instead of leaving behind parallel implementations.

## Quality Gates

Before closing work, run the most relevant checks available, typically:
- `npm run lint`
- `npm run build`
- targeted tests for changed behavior

Additional quality requirements:
- Do not claim success without fresh verification evidence.
- If a test should exist and does not, add it before production code (unless the task is config-only or generated scaffolding).
- State exactly what was verified and what remains unverified.
- Prefer small, reviewable changes with clear reasoning over broad refactors.

## Product-Specific Boundaries

- Preserve the legacy landing's copy direction and information architecture unless explicitly changed by the user.
- The landing should look like the old site at a high level, but with materially better craft.
- The first app slices must prioritize the real revenue loop, not platform sprawl.
- Do not reintroduce creator, community, or super-app scope until the core foundation is solid.

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
