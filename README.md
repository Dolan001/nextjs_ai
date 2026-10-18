# Next.js behavior pack

This repository supplies Next.js guidance to the [agents workflow](https://github.com/Dolan001/agents).
It is a behavior pack, not a starter app. Generated frontend code is written into the user's
`apps/frontend/` directory.

## When to use it

Declare `Frontend framework: Next.js` in the PRD. The workflow loads this `nextjs` pack and the
selected backend pack. Run `$start-build` for the entire lifecycle, or stop after the frontend
gate with:

```bash
./.agents/bin/ai start-frontend --project . --github-user <your-github-user>
```

The PRD or saved state supplies the framework; `--frontend nextjs` is optional when already
declared. The frontend consumes verified backend contracts and an approved HTML baseline. A
missing or stale baseline is reported as a prerequisite, not silently replaced. No command pushes
by default.

## What it creates and verifies

Generated code favors Server Components and uses focused Client Components for browser state and
events. It keeps typed, runtime-validated API access at the network boundary, handles loading and
failure states explicitly, and follows accessible, responsive design requirements.

The independent gate checks the structure contract, Next.js build and tests, accessibility,
responsive states, approved-HTML fidelity, and live backend integration. A fixture-only client is
not considered integrated. Evidence and checkpoints live under `.ai/` in the target project; use
`$workflow-status` to find the failing check.

## Pack contents

`agents/` contains specialized roles; `skills/` contains inspection/create/implement/verify
guidance; `rules/`, `hooks/`, and `commands/` constrain lifecycle work. The pack itself is never
copied into the generated application.
