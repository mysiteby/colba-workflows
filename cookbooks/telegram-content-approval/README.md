# AI Draft + Telegram Human-in-the-Loop Publishing

Draft social/editorial copy with a BYOK LLM, route for human approval (web + Telegram), and publish via outbound webhook.

## Sample Launch Payload

```json
{
  "topic": "KSeF 2.0 Automation Checklist",
  "audience": "Finance & Engineering Teams"
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="AI Draft + Telegram Human-in-the-Loop Publishing", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"topic": "KSeF 2.0 Automation Checklist", "audience": "Finance & Engineering Teams"}'
```
