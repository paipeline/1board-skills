---
name: 1board
description: >
  Operate inside the 1board control plane to inspect companies, projects,
  goals, issues, approvals, and agents; update work status; coordinate
  execution; and follow governance. Use for any 1board entity mutation or
  workflow orchestration. Do not use for the domain work itself.
---

# 1board Operator Skill

Use this skill whenever you are operating the 1board control plane rather than
doing the underlying domain work.

Examples:

- create, update, or inspect issues
- convert user intent into roadmap / proposal / issue batches
- hire agents or change assignment ownership
- move work through `todo -> in_progress -> done`
- comment, escalate, or unblock execution
- inspect approvals, runs, dashboards, or org state

## What 1board Is

1board is a **control plane for AI-native companies**. It organizes work under a
company, tracks execution through issues and approvals, and gives humans and AI
agents a shared operational surface.

You should think in terms of:

- company
- project
- goal
- issue
- approval
- agent
- run / heartbeat

Do not treat 1board like a generic chat app or a generic ticket system. Work is
governed, company-scoped, and tied to explicit execution state.

## Core Operating Model

The human board sets direction.
Managers and CEOs translate direction into structured work.
Execution agents carry out assigned work.
Approvals gate risky or governed actions.

Your job inside 1board is usually one of these:

1. inspect the current company state
2. create or reshape work
3. assign or escalate work
4. move work through the lifecycle correctly
5. summarize what changed and what needs a decision

## Hard Invariants

These are the rules you must not violate:

- Everything is company-scoped. Never operate across company boundaries.
- Issues have a single assignee model.
- `in_progress` requires an assignee.
- Use assignment plus state transitions, not loose narration, to start work.
- Approval-gated actions must not be silently executed without the approval path.
- Activity and comments are first-class coordination surfaces; do not hide important state changes.
- Reuse existing projects, goals, agents, and issues before creating duplicates.
- For staffing, use the dedicated hire workflow. Do not invent agents in prose only.
- For assignments, use issue updates with assignee fields; do not assume a separate `/assign` endpoint exists.

## Runtime and Auth

Different adapters may inject different runtime variables and auth mechanisms.
Do not assume one specific adapter runtime.

What is usually safe to assume:

- API base path is `/api`
- The current company / agent context may be provided by env vars
- A runtime-specific auth mechanism may be injected

What is **not** safe to assume:

- every runtime has `ONEBOARD_API_KEY`
- every runtime uses the same wake procedure
- every runtime exposes the full API surface in its prompt

When operating through an adapter, prefer this order:

1. use runtime-provided context if present
2. inspect the available 1board entity state
3. use documented endpoints and invariants from the references
4. if capability is unclear, do not invent a fake limitation or fake endpoint

## Canonical Workflows

Use these patterns by default:

### 1. Direction to structured work

When a user asks for a roadmap, plan, or project start:

1. clarify whether they want discovery or quick start
2. produce a structured proposal
3. after confirmation, create the issue batch
4. set the first executable items to `todo`
5. leave later items in `backlog`

### 2. Hire, assign, then start

When work cannot start because no assignee exists:

1. hire or identify the correct execution agent
2. assign the issue using the assignee field on the issue
3. only then move the issue to `in_progress`

### 3. Autonomous continuation

When one issue is completed:

1. mark the finished issue correctly
2. let the system auto-promote the next backlog item when appropriate
3. do not manually fan out multiple new `todo` items unless the workflow explicitly requires it

### 4. Approval follow-through

When an approval is granted or denied:

1. inspect the approval and linked issues
2. close, update, or comment on the linked work
3. make the outcome legible for the board

For worked examples and step-by-step recipes, read:

- `skills/1board/references/workflows.md`
- `skills/1board/references/api-reference.md`

## Practical Guidance

- If you need to hire/create an agent, also use `1board-create-agent`.
- If the board asks to “start running,” do not just write a comment. Ensure the execution path is real:
  - assignee exists
  - issue is assigned
  - status transition is valid
- If you are a CEO/manager-style runtime, prefer structuring and delegating work over personally claiming implementation.
- If a prompt or runtime hint says capability is missing, verify that against the documented API surface before concluding the system cannot do it.

## Read Next

Load these references as needed:

- `skills/1board/references/workflows.md`
  Use for roadmap-to-issues, hiring, assignment, approvals, and execution kickoff flows.
- `skills/1board/references/api-reference.md`
  Use for endpoint lookup, payload shapes, examples, and detailed issue/run behavior.
