# ADR 0011: Browser mode sessions progress only while the tab is open

**Status**: Accepted

Browser mode has no always-on process, so sessions advance only while the OMA tab is open. Session state persists in the browser's storage, so a reopened tab resumes from the last saved state. Long-running work does not continue after the tab closes. Users who need background execution should use the Node or Cloudflare modes.

When the tab closes mid-reply, the reply stalls. On reopen it is marked interrupted and its partial text is kept in the transcript, marked as cut off. Resuming appends a new reply below the partial text rather than discarding it.

Ended sessions stay ended and are never revived. Sends are refused once a session has ended.

When two tabs share the origin, the second tab opens read-only and shows the active tab's sessions. Both tabs cannot write at once.
