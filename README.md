# CloudPulse AI Support & Escalation Agent

An n8n workflow that answers customer questions from a SaaS knowledge base (RAG) and
escalates to a human by logging a ticket in Google Sheets and alerting Slack.

> **Note:** CloudPulse is a fictional company built for a portfolio project.
> The knowledge-base documents are fictional.

## Overview

| | |
|---|---|
| **Problem** | Answer support questions accurately and hand off what the bot should not decide. |
| **Flow** | Website → Webhook → AI agent → answer **or** ticket (Sheet + Slack) → reply to website |
| **Stack** | n8n, OpenAI chat model, Google Gemini embeddings, Pinecone, Google Sheets, Slack, Vercel (demo page) |
| **Knowledge base** | `DOC-001` Billing & Refunds, `DOC-002` Troubleshooting, `DOC-003` SLA & Escalation |
| **Deliverables** | Two exportable n8n workflows in `workflows/` |

## Architecture

```mermaid
flowchart LR
  subgraph Ingestion [Workflow 01 - Ingestion]
    D[Google Drive folder] --> P[PDF loader + text splitter] --> E[Gemini embeddings] --> V[(Pinecone: support-docs)]
  end
  subgraph Support [Workflow 02 - Support webhook]
    W[POST /webhook/cloudpulse-support] --> A{X-Api-Key and question valid?}
    A -- no --> R[401 / 400 response]
    A -- yes --> G[AI agent]
    G <--> V
    G -->|escalate| S[Google Sheets: Tickets]
    S --> L[Slack: #support-escalations]
    G --> O[JSON reply to website]
    G -. error .-> F[Fallback reply]
  end
```

1. **Ingestion:** a Drive trigger picks up new PDFs, splits them into chunks (800 characters, 150 overlap), embeds them with Gemini and stores them in Pinecone.
2. **Support:** the webhook validates the request. The agent searches the docs, then answers with a document-ID citation or escalates.
3. **Escalation:** the agent classifies priority (`P1`–`P3`), checks for an existing ticket, logs to the sheet, and only then notifies Slack.

## Demo Video

[![Watch the demo](docs/images/demo-thumbnail.png)](PASTE-YOUR-VIDEO-LINK-HERE)

The walkthrough covers the workflow canvas, the webhook call, a cited RAG answer, and an escalation creating a sheet row and a Slack alert.

## Security & Reliability Measures

| Measure | What it does | Limits |
|---|---|---|
| `X-Api-Key` validation | A missing or wrong key returns 401 before any AI or tool runs. An empty question returns 400. | A header check in a Code node. A key shipped in browser code can be read by anyone, so it only deters casual callers. |
| No secrets in Git | Credentials live in n8n. The repo contains placeholders and `.env.example` only. | You must set your own key after importing. |
| Missing-field defaults | A missing `userEmail` / `sessionId` becomes `not-provided` / `anonymous-session`. Email is requested only when a ticket needs one. | |
| Duplicate-ticket guard | Checks the sheet and session history before logging a new ticket. | Matching relies on the model's judgment of "same issue". |
| Error handling | An agent failure returns a safe fallback. Blank answers are replaced. Tool-failure rules are in the prompt. | The fallback branch was reviewed but not triggered in testing. |
| Grounding | Answers must cite `DOC-00X`. Unknown questions are escalated. | LLM output can still be wrong. |

**Not implemented:** rate limiting, audit logging, compliance certifications (SOC 2, GDPR). Use a separate test sheet and Slack channel when testing, so test tickets stay out of production data.

## Sample Webhook & Escalation Tests

Set your values first:

```bash
export N8N_BASE="https://<YOUR-N8N-HOST>"
export API_KEY="<your-key>"
```

| Test | Command | Expected |
|---|---|---|
| Answered question | `curl -X POST "$N8N_BASE/webhook/cloudpulse-support" -H "Content-Type: application/json" -H "x-api-key: $API_KEY" -d @samples/requests/ask-question.json` | `200`, answer with a `DOC-` citation, `"escalated": false` |
| Escalation | same, with `-d @samples/requests/escalation.json` | `200`, "logged a ticket", `"escalated": true`, one new Sheet row, one Slack message |
| Duplicate | send the escalation again with a new `sessionId` | `200`, "already logged a ticket", no new row, no new alert |
| Minimal payload | same, with `-d @samples/requests/minimal-payload.json` | `200`, answer, no field errors |
| Missing key | omit the `x-api-key` header | `401` |
| Empty question | `{"question": " "}` with a valid key | `400` |

Reply shape: `{"answer": "...", "escalated": false, "degraded": false}`. More examples are in [`samples/curl-examples.md`](samples/curl-examples.md).

## How to Import & Run

1. In n8n, open **Workflows → ⋯ → Import from file**. Import both files in `workflows/`.
2. Create these credentials in n8n and select them on each node (the exports contain no credentials): Google Drive OAuth2, Pinecone API, Google Gemini (PaLM) API, OpenAI API, Google Sheets OAuth2, Slack OAuth2.
3. Create a Pinecone index named `support-docs`. Its dimension must match your embedding model's output.
4. Create a Google Sheet `CloudPulse_Support_Tickets` with a `Tickets` tab and these columns: `Timestamp`, `User_Email_or_Session`, `Issue_Category`, `Priority`, `Summary`. Paste its ID into the three Sheets/Slack placeholders (`YOUR_GOOGLE_SHEET_ID`).
5. Create a Slack channel `#support-escalations` and replace `YOUR_SLACK_CHANNEL_ID` in the Slack node.
6. In workflow 01, set `YOUR_DRIVE_FOLDER_ID` to your Drive folder, publish it, then upload the three PDFs from `docs/knowledge-base/`. The Drive trigger polls, so uploads show under **Executions**, not in a manual test.
7. In workflow 02, open the **Validate request** node and replace `REPLACE_WITH_YOUR_API_KEY` with a long random key.
8. Publish workflow 02. The production URL is `https://<YOUR-N8N-HOST>/webhook/cloudpulse-support`.
9. Run the tests above. For the demo page, put your URL and key into `web/index.html` locally. Don't commit them.

## Repository Layout

| Path | Contents |
|---|---|
| `workflows/` | Exported n8n JSON (sanitized) |
| `docs/` | Architecture, security notes, test plan, knowledge base, screenshots |
| `samples/` | Sanitized request and response payloads |
| `web/` | Demo page (key left blank) |

## Author

Harshit Gupta · [GitHub](https://github.com/Harshitgupta0509)
