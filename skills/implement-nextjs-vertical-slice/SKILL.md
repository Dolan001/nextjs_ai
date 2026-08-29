---
name: implement-nextjs-vertical-slice
description: Implement one requirement-linked Next.js route-to-interaction slice from approved HTML and a typed API contract.
---

# Implement Next.js slice

Match semantic approved HTML and local patterns. Keep data fetching server-side where
appropriate; isolate client interaction. Validate API data at runtime and cover
loading, empty, error, validation, authorization, keyboard, and responsive behavior.
Run focused format, lint, types, unit/component tests, and affected build/browser
checks; stop for independent verification.

Map requirement IDs to familiar feature, route, component, hook, and action names before writing.
Prefer explicit PRD vocabulary and justify any conventional fallback. Keep `page.tsx` compositional
and split feature behavior by responsibility before any source file exceeds 250 lines.

Read `references/production-delivery.md` for server/client ownership, cache and error
behavior, security, accessibility, performance, and browser verification rules.
