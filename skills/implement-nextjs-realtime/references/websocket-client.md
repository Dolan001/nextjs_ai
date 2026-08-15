# Next.js WebSocket client

- Never construct sockets during server rendering. Use one authenticated client provider with clean
  hydration, route-transition, logout, and tab lifecycle behavior.
- Validate frames as versioned discriminated unions before state changes. Ignore unknown versions
  safely and report protocol errors without exposing payloads.
- Use secure cookies or short-lived single-use HTTPS-issued tickets, never reusable URL tokens.
- Reconnect with capped exponential backoff and jitter. Track cursor/sequence, detect gaps, perform
  cursor-based HTTP resync, deduplicate event IDs, and reconcile optimistic command IDs.
- Bound queues; expose live/degraded/offline/resync states and acknowledge sends only after server ack.
- Make message announcements accessible and presence/typing ephemeral. Clean timers and listeners.
- Test SSR/hydration, navigation, reconnect, auth expiry, duplicate/out-of-order events, missed-event
  resync, multiple tabs, malformed frames, offline send, slow server, and REST fallback.
