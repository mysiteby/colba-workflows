# AGENTS.md — Colba Workflow Design Rules

Follow these rules when designing, validating, or deploying `pipeline_config` JSON workflows to Colba via MCP (`https://app.colba.pl/api/v1/mcp`):

1. **Always inspect rules first**: Call `get_pipeline_generation_rules` before generating a new `pipeline_config`. For Polish KSeF e-invoicing flows, also call `get_ksef_pipeline_guide`.
2. **Validate before deploying**: Run `validate_pipeline_schema(pipeline_config=...)` before calling `create_pipeline` or `update_pipeline`.
3. **Required root fields**: Always include `start_node_id` and a non-empty `nodes` array. Every branch must terminate in a node with `type: "end"`.
4. **Prefer modern `action` nodes**: Use `type: "action"` with `config.action_type: "integration"`, `config.provider: "colba"`, and `config.action` (e.g., `"create_document"`, `"submit_ksef_invoice"`) instead of legacy `create_po`, `create_invoice`, `create_vendor`, or `outbound_integration`.
5. **BYOK `llm_request` nodes**: Always specify `config.model_override` (not legacy `model`), `config.provider`, and `config.auth_secret_name`. Never hardcode API keys or KSeF tokens in JSON.
6. **Human-in-the-loop approvals**: On `approval_request` nodes, align every `config.actions[].id` with a matching key in `transitions`. Use `loopback: true` on transition objects when sending a process back for revision.
7. **Silent tasks**: Set `config.notify_assignee: false` on `task` nodes when a task should appear in the assignee's list without triggering notifications.
8. **Access control**: Place `process_access` (`view` and `launch` rules using `type` + `id`/`ids`) at the root of `pipeline_config`, never inside a node's `config`.
9. **Respect human-in-the-loop governance**: Never auto-approve MCP mutations or workflow approvals on a user's behalf.
