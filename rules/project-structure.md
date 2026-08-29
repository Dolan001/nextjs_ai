# Generated Next.js structure

The agent generates this structure under target `apps/frontend/`. Routes and features
come from reconciled requirements; names below are structural placeholders.

```text
apps/frontend/
├── package.json
├── package-lock.json
├── tsconfig.json
├── next.config.ts
├── eslint.config.mjs
├── playwright.config.ts
├── vitest.config.ts
├── .env.example
├── .gitignore
├── .dockerignore
├── Dockerfile
├── README.md
├── public/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── loading.tsx
│   ├── error.tsx
│   ├── not-found.tsx
│   └── <route>/
│       ├── page.tsx
│       ├── loading.tsx
│       └── error.tsx
├── features/
│   └── <feature>/
│       ├── components/
│       ├── hooks/
│       ├── schemas.ts
│       ├── types.ts
│       └── tests/
├── components/
│   ├── ui/
│   └── shared/
├── services/
│   ├── api-client.ts
│   └── errors.ts
├── lib/
│   ├── env.ts
│   └── utilities.ts
├── styles/
├── tests/
│   ├── setup.ts
│   └── e2e/
└── scripts/
    └── validate_project.mjs
```

Ownership:

- `app`: routing, layouts, metadata, server data coordination, and route boundaries.
- `features`: cohesive product capabilities, including focused Client Components and
  feature tests.
- `components/ui`: reusable presentation primitives without business behavior.
- `services`: typed network boundaries and standard client errors.
- `lib`: framework-neutral utilities and validated environment access.
- shared API types/client are generated under target `packages/` when the monorepo
  contract requires cross-app reuse.
- Realtime features activate one client-only typed `lib/realtime` service plus unit/browser tests.
  It owns lifecycle, backoff, cursor resync, gap detection, deduplication, bounded queues, and
  degraded state without constructing sockets during server rendering.

Naming and growth rules:

- Create a feature/route map from PRD journeys, screens, entities, and API resources. Preserve clear
  PRD product terms; for unnamed capabilities use familiar names such as `authentications`,
  `accounts`, `notifications`, `articles`, `tasks`, `webhooks`, or `chat`.
- Do not invent `identity`, `work`, `operations`, `data-management`, `management`, or
  `collaboration` features unless the PRD intentionally uses that term.
- Use kebab-case feature and URL segments. Name components, hooks, server actions, and adapters by
  resource/use case. A route `page.tsx` composes a screen and owns route concerns; it must not become
  the feature implementation.
- Split feature components, hooks, schemas, API adapters, state, and tests by responsibility. Keep
  feature source files at most 250 lines while preserving server/client boundaries, cache behavior,
  accessibility, and focused tests.

Generation order:

1. Inspect the installed/current Next.js documentation and resolve supported Node,
   Next.js, React, and TypeScript versions.
2. Create strict configuration, environment validation, root route boundaries,
   security headers, dependency lock, and test foundations.
3. Convert approved HTML/design evidence into semantic route/feature boundaries.
4. Produce the PRD-to-feature/route map, then generate only requirement-backed features.
5. Connect the generated typed API client and runtime-validate responses.
6. Add unit, live integration, accessibility, responsive, and visual tests.
7. Add target-owned Docker and CI after the production build passes.
