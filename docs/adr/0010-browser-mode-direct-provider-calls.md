# ADR 0010: Browser mode calls model providers directly with a user-held key

**Status**: Accepted

In browser mode, the page calls model providers directly using an API key the user supplies and stores locally in the origin's persistent storage. There is no server-side proxy, because browser mode has no server. This exposes the key to any script running on the OMA origin, so the trade-off is accepted for a single-user local tool. Browser mode must not be presented as a way to hold shared or production credentials.
