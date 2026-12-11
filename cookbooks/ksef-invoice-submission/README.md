# KSeF e-Invoice Submission & UPO Notification

Collect invoice data, route high-value invoices for manager approval, submit FA(3) e-invoice to Polish KSeF, and notify accounting with UPO status.

## Sample Launch Payload

```json
{
  "buyer_name": "Acme Sp. z o.o.",
  "buyer_nip": "5252344078",
  "invoice_number": "FV/2026/12/001",
  "issue_date": "2026-12-11",
  "currency": "PLN",
  "total_net": 10000,
  "vat_amount": 2300,
  "total_gross": 12300
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="KSeF e-Invoice Submission & UPO Notification", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"buyer_name": "Acme Sp. z o.o.", "buyer_nip": "5252344078", "invoice_number": "FV/2026/12/001", "issue_date": "2026-12-11", "currency": "PLN", "total_net": 10000, "vat_amount": 2300, "total_gross": 12300}'
```
