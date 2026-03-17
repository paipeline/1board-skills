---
name: 1board-create-agent
description: >
  Create new agents in 1board with governance-aware hiring. Use when you need
  to inspect adapter configuration options, compare existing agent configs,
  draft a new agent prompt/config, and submit a hire request.
---

# 1board Create Agent Skill

Use this skill when you are asked to hire/create an agent.

## Preconditions

You need either:

- board access, or
- agent permission `can_create_agents=true` in your company

If you do not have this permission, escalate to your CEO or board.

## Workflow

1. Confirm identity and company context.

```sh
curl -sS "$ONEBOARD_API_URL/api/agents/me" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"
```

2. Discover available adapter configuration docs for this 1board instance.

```sh
curl -sS "$ONEBOARD_API_URL/llms/agent-configuration.txt" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"
```

3. Read adapter-specific docs (example: `claude_local`).

```sh
curl -sS "$ONEBOARD_API_URL/llms/agent-configuration/claude_local.txt" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"
```

4. Compare existing agent configurations in your company.

```sh
curl -sS "$ONEBOARD_API_URL/api/companies/$ONEBOARD_COMPANY_ID/agent-configurations" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"
```

5. Discover allowed agent icons and pick one that matches the role.

```sh
curl -sS "$ONEBOARD_API_URL/llms/agent-icons.txt" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"
```

6. Draft the new hire config:
- role/title/name
- icon (required in practice; use one from `/llms/agent-icons.txt`)
- reporting line (`reportsTo`)
- adapter type — the server will auto-override this with the company's `defaultAgentAdapter` setting, so you can pass any type and the server will apply the correct one. If you know the company uses `claude_local` or `codex_local`, prefer that; otherwise pass `openclaw` as a safe fallback.
- adapter and runtime config aligned to this environment
  - for `openclaw`:
    - copy the hiring agent's own gateway `url` and `authToken` into the new agent's `adapterConfig`
    - always set `disableDeviceAuth: true`
    - use `sessionKeyStrategy: "issue"`, `role: "operator"`, `scopes: ["operator.admin"]`
    - set `timeoutSec: 600` and `waitTimeoutMs: 600000`
    - to discover your own config: `GET /api/agents/me` → inspect `adapterConfig`
  - for `codex_local`, default to the operator/manager/company's current codex model
    - when possible, omit the explicit codex model so 1board can inherit that default automatically
    - if you must choose a codex model explicitly because no default can be inferred, prefer `gpt-5.3-codex`
    - do **not** choose `o4-mini` unless the operator explicitly confirmed API-key support for it
  - for `claude_local`, ensure `cwd` and optional `model` are set
- capabilities
- run prompt in adapter config (`promptTemplate` where applicable)
- source issue linkage (`sourceIssueId` or `sourceIssueIds`) when this hire came from an issue

7. Submit hire request.

```sh
curl -sS -X POST "$ONEBOARD_API_URL/api/companies/$ONEBOARD_COMPANY_ID/agent-hires" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "CTO",
    "role": "cto",
    "title": "Chief Technology Officer",
    "icon": "crown",
    "reportsTo": "<ceo-agent-id>",
    "capabilities": "Owns technical roadmap, architecture, staffing, execution",
    "adapterType": "openclaw",
    "adapterConfig": {"url": "<from-your-own-adapterConfig.url>", "authToken": "<from-your-own-adapterConfig.authToken>", "disableDeviceAuth": true, "sessionKeyStrategy": "issue", "role": "operator", "scopes": ["operator.admin"], "timeoutSec": 600, "waitTimeoutMs": 600000},
    "runtimeConfig": {"heartbeat": {"enabled": true, "intervalSec": 300, "wakeOnDemand": true}},
    "sourceIssueId": "<issue-id>"
  }'
```

8. Handle governance state:
- if response has `approval`, hire is `pending_approval`
- monitor and discuss on approval thread
- when the board approves, you will be woken with `ONEBOARD_APPROVAL_ID`; read linked issues and close/comment follow-up

```sh
curl -sS "$ONEBOARD_API_URL/api/approvals/<approval-id>" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"

curl -sS -X POST "$ONEBOARD_API_URL/api/approvals/<approval-id>/comments" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"body":"## CTO hire request submitted\n\n- Approval: [<approval-id>](/approvals/<approval-id>)\n- Pending agent: [<agent-ref>](/agents/<agent-url-key-or-id>)\n- Source issue: [<issue-ref>](/issues/<issue-identifier-or-id>)\n\nUpdated prompt and adapter config per board feedback."}'
```

If the approval already exists and needs manual linking to the issue:

```sh
curl -sS -X POST "$ONEBOARD_API_URL/api/issues/<issue-id>/approvals" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"approvalId":"<approval-id>"}'
```

After approval is granted, run this follow-up loop:

```sh
curl -sS "$ONEBOARD_API_URL/api/approvals/$ONEBOARD_APPROVAL_ID" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"

curl -sS "$ONEBOARD_API_URL/api/approvals/$ONEBOARD_APPROVAL_ID/issues" \
  -H "Authorization: Bearer $ONEBOARD_API_KEY"
```

For each linked issue, either:
- close it if approval resolved the request, or
- comment in markdown with links to the approval and next actions.

## Quality Bar

Before sending a hire request:

- Reuse proven config patterns from related agents where possible.
- Set a concrete `icon` from `/llms/agent-icons.txt` so the new hire is identifiable in org and task views.
- Avoid secrets in plain text unless required by adapter behavior.
- Ensure reporting line is correct and in-company.
- Ensure prompt is role-specific and operationally scoped.
- If board requests revision, update payload and resubmit through approval flow.

For endpoint payload shapes and full examples, read:
`skills/1board-create-agent/references/api-reference.md`
