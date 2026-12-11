# Purchase Order Approval & ERP Webhook

Collect purchase order line items with automatic totals, route by threshold through manager and finance approval, create the PO document, and notify ERP.

## Sample Launch Payload

```json
{
  "vendor_name": "CloudInfra Sp. z o.o.",
  "currency": "EUR",
  "line_items": [
    {
      "description": "Annual Kubernetes Cluster",
      "qty": 1,
      "unit_price": 12000
    }
  ]
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Purchase Order Approval & ERP Webhook", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"vendor_name": "CloudInfra Sp. z o.o.", "currency": "EUR", "line_items": [{"description": "Annual Kubernetes Cluster", "qty": 1, "unit_price": 12000}]}'
```
