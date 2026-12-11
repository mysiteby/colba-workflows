# Colba Workflows (Cookbooks)

Production-ready, schema-validated JSON workflow templates for **Colba** (`https://colba.pl`) — JSON-first business process automation, Polish KSeF e-invoicing, human-in-the-loop Telegram & web approvals, and BYOK AI orchestration.

- **Remote MCP Server**: `https://app.colba.pl/api/v1/mcp`
- **Workflow JSON Schema**: https://colba.pl/workflow-schema.json
- **LLM Entrypoint**: https://colba.pl/llms.txt
- **Official MCP Server**: https://github.com/mysiteby/colba-mcp

---

## Cookbooks

| Cookbook | Use Case | Key Nodes |
| :--- | :--- | :--- |
| [`ksef-invoice-submission`](cookbooks/ksef-invoice-submission/) | Polish KSeF FA(3) e-invoicing + human review + UPO notification | `collect_input`, `approval_request`, `action` (`submit_ksef_invoice`), `notification` |
| [`purchase-order-approval`](cookbooks/purchase-order-approval/) | Multi-stage PO approval with line-item formulas & ERP webhook | `collect_input`, `condition`, `approval_request`, `action`, `outbound_webhook` |
| [`vendor-onboarding`](cookbooks/vendor-onboarding/) | Counterparty intake, compliance check & vendor creation | `collect_input`, `approval_request`, `action`, `notification` |
| [`bill-approval`](cookbooks/bill-approval/) | Incoming vendor bill PDF, threshold routing & accounting posting | `collect_input`, `condition`, `approval_request`, `action` |
| [`expense-reimbursement`](cookbooks/expense-reimbursement/) | Employee expense claim with line items & manager sign-off | `collect_input`, `approval_request`, `action`, `notification` |
| [`time-off-approval`](cookbooks/time-off-approval/) | Leave request with `workdays()` calculation & manager approval | `collect_input`, `approval_request`, `notification` |
| [`contract-approval`](cookbooks/contract-approval/) | Legal & finance contract review with loopback revision | `collect_input`, `approval_request` (loopback), `notification` |
| [`ai-document-triage`](cookbooks/ai-document-triage/) | BYOK LLM extraction/classification + human-in-the-loop check | `collect_input`, `llm_request`, `approval_request`, `outbound_webhook` |
| [`telegram-content-approval`](cookbooks/telegram-content-approval/) | AI-assisted draft + Telegram/web editorial approval + webhook | `collect_input`, `llm_request`, `approval_request`, `outbound_webhook` |
| [`webhook-callback-sync`](cookbooks/webhook-callback-sync/) | Async external integration with `wait_for_callback` pause | `collect_input`, `outbound_webhook`, `wait_for_callback`, `notification` |

---

## Quickstart with Coding Agents

1. Connect Colba MCP (`https://app.colba.pl/api/v1/mcp`) using [`colba-mcp`](https://github.com/mysiteby/colba-mcp).
2. Install [`SKILL.md`](SKILL.md) or [`AGENTS.md`](AGENTS.md) in your agent workspace.
3. Validate any template with `validate_pipeline_schema` and deploy it with `create_pipeline`.
