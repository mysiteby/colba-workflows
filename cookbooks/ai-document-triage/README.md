# BYOK AI Document Triage & Human Verification

Extract and classify incoming document text using a BYOK LLM node (model_override + auth_secret_name), verify with a human approver, and dispatch to webhook.

## Sample Launch Payload

```json
{
  "document_title": "Supplier SLA Addendum",
  "raw_text": "Payment terms net 30 days. Penalty 0.1% per day."
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="BYOK AI Document Triage & Human Verification", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"document_title": "Supplier SLA Addendum", "raw_text": "Payment terms net 30 days. Penalty 0.1% per day."}'
```
