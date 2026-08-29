---
name: create-nextjs-monorepo-frontend
description: Create the Next.js frontend structure in a new target monorepo from approved design and architecture contracts.
---

# Create Next.js frontend

Generate only declared structure paths. Resolve supported versions, enable strict
TypeScript, establish App Router layouts, error/loading boundaries, styling, runtime
API validation, testing, environment validation, and health/build checks. Keep server
components by default and add client boundaries only for interaction requirements.
First emit the PRD-to-feature/route map. Use explicit product nouns or justified familiar
capability names, then scaffold responsibility-named components, hooks, actions, adapters, and tests.

Read `../../rules/project-structure.md` and
`../implement-nextjs-vertical-slice/references/production-delivery.md` before choosing
rendering, caching, authentication, data, accessibility, or test boundaries.
