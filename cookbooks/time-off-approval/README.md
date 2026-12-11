# Time Off & Leave Approval

Submit a leave request with automatic workdays() calculation, route to the employee's manager, and send confirmation.

## Sample Launch Payload

```json
{
  "absence_from": "2026-12-21",
  "absence_to": "2026-12-24",
  "leave_type": "Vacation",
  "reason": "Winter holidays"
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Time Off & Leave Approval", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"absence_from": "2026-12-21", "absence_to": "2026-12-24", "leave_type": "Vacation", "reason": "Winter holidays"}'
```
