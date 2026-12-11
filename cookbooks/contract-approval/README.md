# Contract Review with Loopback Revision

Submit a contract draft for legal review with a loopback revision path back to the intake form before final sign-off.

## Sample Launch Payload

```json
{
  "counterparty": "DataCore GmbH",
  "contract_value": 45000,
  "summary": "Annual SaaS enterprise agreement"
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Contract Review with Loopback Revision", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"counterparty": "DataCore GmbH", "contract_value": 45000, "summary": "Annual SaaS enterprise agreement"}'
```
