---
name: colba-workflow-builder
description: Design, validate, and deploy JSON-first business workflows, KSeF e-invoicing pipelines, BYOK LLM steps, and human-in-the-loop Telegram/web approvals in Colba via MCP.
---

# Colba Workflow Builder Skill

Use this skill when the user wants to design, modify, validate, or deploy a Colba business process (`pipeline_config` JSON) or start/approve workflow instances via Colba MCP (`https://app.colba.pl/api/v1/mcp`).

## Workflow Lifecycle

1. **Discover context**:
   - Call `list_pipelines` to see existing templates.
   - Call `get_organization_context`, `list_members`, `list_workgroups`, and `list_vendors` when routing approvals or tasks to real organization entities.
2. **Load authoritative rules**:
   - Call `get_pipeline_generation_rules` for the complete `pipeline_config` specification.
   - Call `get_ksef_pipeline_guide` if the workflow submits Polish KSeF FA(3) e-invoices (`submit_ksef_invoice`).
3. **Build valid JSON**:
   - Follow https://colba.pl/workflow-schema.json and the examples in `cookbooks/`.
   - Use `collect_input` (or `form_start` for public embeds) for entry forms and `formula` expressions (`sum(line_items.row_total)`, `workdays(from, to)`).
   - Use `condition` for deterministic branching, `approval_request` for human sign-off, `llm_request` (with `model_override`, `provider`, `auth_secret_name`) for BYOK AI steps, `action` (`action_type: "integration"`) for Colba/KSeF actions, `outbound_webhook` for HTTP calls, and `end` for all terminal branches.
4. **Validate & deploy**:
   - Run `validate_pipeline_schema(pipeline_config=...)` and fix any reported errors.
   - Call `create_pipeline` (or `update_pipeline` / `preview_pipeline_changes`).
   - If the action requires human MCP confirmation, surface the pending approval to the user and wait for their approval.
5. **Run & monitor**:
   - Validate launch payloads with `validate_process_input` before calling `start_process`.
   - Inspect state with `get_process_details` and pending approvals with `list_pending_requests` / `get_request_details`.
