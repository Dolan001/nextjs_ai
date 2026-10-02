---
name: verify-nextjs-delivery
description: Independently verify changed Next.js slices or frontend delivery against requirements and the approved design baseline.
---

# Verify Next.js delivery

Inspect the diff and run format, lint, types, affected units, production build, browser
journeys, accessibility, responsive, and localized visual checks. Verify server/client
boundaries and runtime API validation. Capture evidence; do not edit source or accept
missing states.
Start the verified backend and disposable PostgreSQL environment, seed the declared deterministic
dataset, and exercise the generated client through real HTTP. Require authenticated success,
negative, authorization, persistence round-trip, error mapping, and cleanup. Record current backend
evidence and OpenAPI hashes in `.ai/evidence/client-integration/frontend.json`. Fixtures cannot pass
this integration check.
Independently validate feature/route names against the PRD/fallback policy, responsibility-based
filenames, compositional pages, cohesive server/client ownership, and the 250-line split limit.

Reuse a passing shared full-matrix report only when its revision and workspace inputs
still match, then run focused changed-slice checks. Do not rerun the entire browser and
integration matrix per feature. For design fidelity, act independently from the
resolver and write the final `verification.json`; never let resolver comparison
evidence self-approve a repair.

Apply `../implement-nextjs-vertical-slice/references/production-delivery.md` independently
and compare output with approved HTML/screenshots at deterministic viewports.
