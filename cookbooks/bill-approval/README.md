# Vendor Bill Approval & Accounting Posting

Upload a vendor bill PDF, verify net/VAT/gross amounts, route through finance approval, and post the accounting document.

## Sample Launch Payload

```json
{
  "vendor_name": "OfficeSupply S.A.",
  "bill_number": "FS/2026/881",
  "currency": "PLN",
  "total_amount": 3450
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Vendor Bill Approval & Accounting Posting", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"vendor_name": "OfficeSupply S.A.", "bill_number": "FS/2026/881", "currency": "PLN", "total_amount": 3450}'
```
