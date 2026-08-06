# Architecture rules

- Generate frontend source only in target `apps/frontend/`.
- Use App Router and Server Components by default.
- Restrict Client Components to browser-owned state and event handling.
- Keep backend business rules in the backend.
- Consume a generated typed client and validate untrusted responses at runtime.
- Provide explicit loading, empty, error, retry, and success behavior.
