# curl examples

Run these from the repository root in Git Bash, macOS or Linux. Load your values first:

```bash
export N8N_BASE="https://<YOUR-N8N-HOST>"
export API_KEY="<your-key>"
```

Use a **separate test sheet and Slack channel** when running the escalation examples.

## 1. Answered question (expects 200, cited answer)
```bash
curl -s -X POST "$N8N_BASE/webhook/cloudpulse-support" \
  -H "Content-Type: application/json" -H "x-api-key: $API_KEY" \
  -d @samples/requests/ask-question.json
```

## 2. Escalation (expects 200, escalated true, one sheet row, one Slack alert)
```bash
curl -s -X POST "$N8N_BASE/webhook/cloudpulse-support" \
  -H "Content-Type: application/json" -H "x-api-key: $API_KEY" \
  -d @samples/requests/escalation.json
```

## 3. Duplicate (run #2 again with another sessionId; expects no new row or alert)
```bash
curl -s -X POST "$N8N_BASE/webhook/cloudpulse-support" \
  -H "Content-Type: application/json" -H "x-api-key: $API_KEY" \
  -d '{"question":"Following up, I was double charged this month.","email":"test-customer@example.com","sessionId":"demo-session-003"}'
```

## 4. Minimal payload (expects 200, no field errors)
```bash
curl -s -X POST "$N8N_BASE/webhook/cloudpulse-support" \
  -H "Content-Type: application/json" -H "x-api-key: $API_KEY" \
  -d @samples/requests/minimal-payload.json
```

## 5. Missing key (expects 401)
```bash
curl -s -i -X POST "$N8N_BASE/webhook/cloudpulse-support" \
  -H "Content-Type: application/json" -d @samples/requests/ask-question.json
```

## 6. Empty question (expects 400)
```bash
curl -s -i -X POST "$N8N_BASE/webhook/cloudpulse-support" \
  -H "Content-Type: application/json" -H "x-api-key: $API_KEY" -d '{"question":" "}'
```
