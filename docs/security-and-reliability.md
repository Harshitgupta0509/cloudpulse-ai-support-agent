# Security & Reliability

An honest list of what is implemented, and what is not.

## Implemented

| Control | Detail |
|---|---|
| Header validation | Requests without a valid `X-Api-Key` get `401` before the agent or any tool runs. An empty `question` gets `400`. Implemented in a Code node (`Validate request`). |
| Secrets out of Git | Exports contain no credentials. The API key in the Code node is a placeholder (`REPLACE_WITH_YOUR_API_KEY`). Sheet, Slack and Drive IDs are placeholders. `.gitignore` blocks `.env`, key files and video files. |
| Missing fields | `email` / `userEmail` default to `not-provided`; `sessionId` defaults to `anonymous-session`. The agent asks for an email only when a ticket must be logged. |
| Duplicate tickets | Before logging, the agent checks the session history and reads the Sheet for the customer. A repeat issue gets a reference to the existing ticket. |
| Error handling | The agent node has an error output wired to a fallback reply. Blank model output is replaced with a safe message. The prompt defines what to say when search, the Sheet or Slack fails, and forbids Slack if the Sheet write failed. Execution timeout: 150 s. |
| Grounding | Answers must come from retrieved chunks and cite `DOC-001`, `DOC-002` or `DOC-003`. Missing knowledge triggers escalation. |

## Known limits

- The key check is a simple string comparison in a Code node. n8n's native Header Auth credential is a stronger option because it keeps the key out of the workflow JSON.
- A key placed in browser JavaScript is visible to anyone who opens the page. It deters casual callers only. A server-side proxy would fix this.
- Webhook CORS allows any origin (`*`).
- No rate limiting, so a public URL can consume model credits.
- Duplicate detection depends on the model judging "same issue".
- Simple Memory is not durable across n8n restarts.
- The error fallback branch and the tool-failure prompt rules were reviewed but not triggered by a real failure in testing.
- Test and production data are not separated by default. Use a separate test sheet and Slack channel.

## Not claimed

No SOC 2, ISO 27001, GDPR/DPDP compliance, penetration testing, audit logging or data-at-rest controls are claimed. This is a portfolio project.
