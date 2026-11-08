# ADR 0009: Shim Durable Objects in browser mode instead of rewriting SessionDO

**Status**: Accepted

Browser mode reuses the existing `SessionDO` and `RuntimeRoom` logic by providing browser-side shims for the Durable Object surface (storage, alarms, and WebSocket-like channels), rather than rewriting that logic against a new interface. This keeps browser mode aligned with the Cloudflare code path, so changes to session behavior apply to both modes without duplicate maintenance. The cost is that the shims must track Durable Object semantics closely, and some behaviors, such as hibernation, cannot be reproduced exactly in a tab.
