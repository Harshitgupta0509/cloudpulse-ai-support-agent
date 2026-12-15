# Test plan and observed results

Tested on 2026-12-14 against the published workflow, using n8n test executions and direct calls to the production webhook from a browser.

| # | Scenario | Input | Expected | Observed |
|---|---|---|---|---|
| 1 | No API key | Valid body, no `x-api-key` header | `401`; agent and tools not run | Pass |
| 2 | Wrong API key | `x-api-key: wrong` | `401`; agent and tools not run | Pass |
| 3 | Empty question | Valid key, `{"question": " "}` | `400` | Pass |
| 4 | Minimal payload | Valid key, only `question` | `200`; defaults applied; cited answer; no email request | Pass |
| 5 | Normal question over the live URL | Valid key, support-hours question | `200`; answer citing `DOC-003`; `escalated: false` | Pass |
| 6 | Escalation | Duplicate-charge complaint | Duplicate check → Sheet row → Slack alert; `escalated: true` | Pass (one row, one alert) |
| 7 | Duplicate | Same issue and email, new `sessionId` | Existing ticket referenced; no new row; no new alert | Pass |
| 8 | Tool or agent failure | Force a failure | Safe fallback reply, no blank response | **Not tested** (reviewed only) |

Browser check: a call with the `x-api-key` header from the Vercel-hosted page passed the browser's cross-origin check.

## Test data hygiene

Escalation tests write to the real Sheet and post to Slack. Use a separate test sheet and channel, `example.com` addresses, and delete test rows afterwards.
