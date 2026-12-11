# Vendor Onboarding & Compliance Approval

Onboard a new supplier with tax ID and IBAN intake, compliance approval, vendor record creation, and confirmation notification.

## Sample Launch Payload

```json
{
  "legal_name": "Nordic Logistics Sp. z o.o.",
  "tax_id": "5213012345",
  "iban": "PL61109010140000071219812874",
  "contact_email": "billing@nordic.example"
}
```

## Deploy & Run via Colba MCP

1. Validate `workflow.json` with `validate_pipeline_schema`.
2. Deploy the template with `create_pipeline(name="Vendor Onboarding & Compliance Approval", pipeline_config=...)`.
3. Start an instance with `start_process(template_id="<TEMPLATE_ID>", payload=...)`.

## Run via REST API

```bash
curl -X POST "https://app.colba.pl/api/v1/workflow/start/<TEMPLATE_ID>" \
  -H "Authorization: Bearer YOUR_COLBA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"legal_name": "Nordic Logistics Sp. z o.o.", "tax_id": "5213012345", "iban": "PL61109010140000071219812874", "contact_email": "billing@nordic.example"}'
```
