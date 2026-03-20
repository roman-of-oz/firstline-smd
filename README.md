# Firstline SMD

Clean-slate rebuild of Firstline on Next.js 16 + Supabase.

## Principles

- Marketing pages preserve the legacy landing page's copy direction and section structure, but are rebuilt with more polished handcrafted UI.
- The landing is custom UI, not shadcn-driven.
- The dashboard can use shadcn/ui primitives.
- Architecture, testing, and skill usage are enforced through `AGENTS.md` and `.cursor/rules/`.

## Installed Project Skills

- `next-best-practices`
- `next-cache-components`
- `vercel-react-best-practices`
- `vercel-composition-patterns`
- `web-design-guidelines`
- `frontend-design`
- `supabase-postgres-best-practices`
- `deploy-to-vercel`
- `find-skills`

## Commands

```bash
npm run dev
npm run lint
npm run typecheck
npm run build
```

## Next Steps

1. Establish Supabase auth, schema, and migrations.
2. Rebuild the public landing with parity to the legacy site.
3. Add the first real internal app slice on top of a clean dashboard shell.
