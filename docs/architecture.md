# Architecture

## Components

| Component | Role |
|---|---|
| Google Drive folder | Holds the support PDFs (`DOC-001`, `DOC-002`, `DOC-003`). |
| Workflow 01 (ingestion) | Drive trigger → download → PDF loader → recursive text splitter (800 / 150) → Gemini embeddings → Pinecone index `support-docs`. |
| Workflow 02 (support) | Webhook → validate → AI agent with tools → JSON reply. |
| OpenAI chat model | Reasoning and answer generation for the agent. |
| Gemini embeddings | Used for both ingestion and retrieval, so vectors match. |
| Pinecone | Stores document chunks; the agent retrieves the top 5 for each question. |
| Google Sheets `CloudPulse_Support_Tickets` / `Tickets` | Ticket log (`Timestamp`, `User_Email_or_Session`, `Issue_Category`, `Priority`, `Summary`). Also read for duplicate checks. |
| Slack `#support-escalations` | Human notification after a ticket is logged. |
| Demo page (`web/index.html`) | Static page that POSTs to the webhook. Hosted on Vercel for the demo. |

## Request path (workflow 02)

1. `POST /webhook/cloudpulse-support` with `question`, `email`, `sessionId`.
2. **Validate request** (Code node): checks `X-Api-Key`, trims fields, applies defaults (`not-provided`, `anonymous-session`), builds a memory key.
3. **Request valid?**: false goes to **Reject request** (401 or 400); true goes to the agent.
4. **Agent** tools: `Search CloudPulse docs` (Pinecone), `check_existing_tickets` (Sheets read), `log_ticket_to_sheet` (Sheets append), `notify_support_team` (Slack).
5. Escalation order: duplicate check → log to Sheet → Slack. Slack never runs unless the Sheet write succeeded.
6. **Reply to website** returns `{answer, escalated, degraded}`. If the agent node itself fails, **Reply fallback** returns a safe message.

## Design choices

- **Prompt as policy:** grounding, citation, security prohibitions, P1–P3 classification and handoff triggers live in the agent's system prompt.
- **Order of side effects:** the Sheet is the source of truth; Slack is only a notification.
- **Per-session memory:** Simple Memory (window of 10) is keyed by `sessionId`; anonymous callers get a per-execution key so they do not share history.
