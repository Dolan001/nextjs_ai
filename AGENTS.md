# Next.js behavior pack

This repository contains AI behavior only. It must never contain a runnable Next.js
application, generated source, dependencies, build output, Dockerfiles, or fixtures.
Agents consume this pack while writing into a separate target monorepo.

Generated frontend code belongs under `apps/frontend/` in the target project. Prefer
Server Components; use focused Client Components only for browser state and events.
Treat OpenAPI and the generated typed client as the network boundary. Preserve target
work, obey task contracts and leases, and require independent browser verification.

Load agent and skill Markdown only after Next.js is selected. JSON catalogs route the
workflow but do not replace behavioral instructions. Prefer cached discovery, bounded
context, and focused checks.
