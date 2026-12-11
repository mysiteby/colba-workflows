# Employee Expense Reimbursement

Collect employee expense line items and receipts, calculate total reimbursement, obtain manager approval, and notify payroll.

## Sample Launch Payload

```json
{
  "purpose": "Warsaw Client Summit",
  "currency": "PLN",
  "items": [
    {
      "description": "Train ticket",
      "amount": 280
    },
    {
      "description": "Hotel 1 night",
      "amount": 540
    }
  ]
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Employee Expense Reimbursement", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"purpose": "Warsaw Client Summit", "currency": "PLN", "items": [{"description": "Train ticket", "amount": 280}, {"description": "Hotel 1 night", "amount": 540}]}'
```
