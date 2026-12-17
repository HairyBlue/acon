# Process Automation, Webhooks & Structured AI Workflows

## Use this when
Mapping manual tasks into n8n/Make/Zapier/OpenBot workflows or custom scripts, building webhook integrations, or designing structured-output AI pipeline nodes.

## Process
1. **Process-to-Automation Spec (`Trigger -> Filter -> Transform -> Action -> Fallback`):**
   - Define exact trigger event/schedule, required auth/scopes, field-by-field payload mapping, human approval gates for risky side effects (sends, posts, spend, deletes), and dead-letter/alert notification on failure. Keep solutions minimal (YAGNI: prefer a single clean webhook/script over 15 brittle nodes).
2. **Resilient Webhook & Workflow Engineering:**
   - Verify raw-body **HMAC signatures** with constant-time comparison and timestamp replay windows; enforce **idempotency keys** so retries never duplicate emails, database rows, or charges; add bounded exponential backoff and rate-limit pagination guards.
3. **Structured AI Node Hardening:**
   - Lock AI steps to strict JSON schemas with explicit enum/null rules and deterministic validation before downstream actions run.
   - Treat scraped pages, emails, forms, and DB text as **untrusted data** wrapped in clear delimiter tags so embedded prompt injections cannot trigger tools, leak secrets, or bypass approval gates.

## Guardrails
- Never activate live external sends, destructive syncs, or paid API loops without explicit user approval and a dry-run/sample verification first.
