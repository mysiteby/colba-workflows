# Async External Job with Wait-for-Callback

Trigger an external async system via webhook, pause the workflow with wait_for_callback until the external job calls back, then notify the initiator.

## Sample Launch Payload

```json
{
  "external_job_type": "erp_ledger_export",
  "period": "2026-11"
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Async External Job with Wait-for-Callback", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"external_job_type": "erp_ledger_export", "period": "2026-11"}'
```
