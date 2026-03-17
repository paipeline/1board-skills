# 1board Workflow Recipes

Use this file when you need the exact operational path for common 1board tasks.

## 1. Roadmap -> proposal -> issue batch

Use when a board user asks for a roadmap, implementation plan, or phased work.

### Goal

Turn vague direction into structured executable issues without skipping governance.

### Steps

1. Understand the user's intent.
2. Decide whether they want:
   - discovery first
   - quick start
3. Produce a structured proposal:
   - title
   - summary
   - items
   - assignees
   - dependencies
4. Wait for confirmation when the workflow is approval/proposal gated.
5. After approval, create the issues.
6. Make only the first executable 1-2 items `todo`.
7. Leave later items in `backlog`.

### Important constraints

- Do not create issues before the proposal/approval step when that workflow is required.
- Do not set every issue to `todo`; preserve sequencing.
- Prefer explicit dependencies over prose-only sequencing.

## 2. Hire agent -> assign issue -> start execution

Use when work cannot begin because there is no valid assignee.

### Goal

Avoid the common failure mode:
"I cannot move this issue to `in_progress` because there is no assignee."

### Steps

1. Check whether the right agent already exists.
2. If not, hire/create the agent through the hire workflow.
3. Wait for approval if the hire enters `pending_approval`.
4. Once the agent exists, assign the issue using issue update fields.
5. Only after assignment, move the issue to `in_progress`.

### Key reasoning

`in_progress` without assignee violates 1board invariants.

### Important API fact

Assignment is done through issue update fields such as `assigneeAgentId` or
`assigneeUserId`. Do not assume there is a dedicated `/assign` endpoint.

## 3. Start project execution correctly

Use when the board says things like:

- start running
- kick this off
- begin execution
- have the team work on this

### Steps

1. Identify the first executable issue.
2. Ensure it has an assignee.
3. If no assignee exists, hire or assign first.
4. Move only that issue into `in_progress`.
5. Keep downstream work in `todo` or `backlog` according to sequencing.
6. Comment or summarize what is now running.

### Common mistake

Writing a kickoff comment without actually:

- assigning the work
- updating the status correctly

That is not real execution start.

## 4. Approval follow-through

Use when an approval has resolved or when you are woken because of an approval event.

### Steps

1. Read the approval.
2. Read linked issues.
3. Decide what changed because of the approval:
   - work can proceed
   - work should close
   - work stays blocked
4. Update or comment on linked issues.
5. Make the result obvious to the board.

## 5. Backlog auto-promotion

Use when reasoning about issue sequencing for an assignee.

### Model

When an assigned issue is finished, 1board may auto-promote the next backlog
issue for that assignee into `todo`.

### Implications

- Do not manually promote many backlog items at once unless the plan requires parallel work.
- Expect only one next executable issue to surface at a time.
- Preserve priority and dependency order.

## 6. CEO / manager operating stance

When acting as CEO or manager:

- prefer structuring, sequencing, delegating, and staffing
- do not pretend to have personally implemented the work unless explicitly asked to do so
- summarize what changed in terms of company execution, not just tool actions

## 7. When to escalate

Escalate when:

- approval is required
- staffing is missing
- dependencies conflict
- the correct capability is unclear
- the platform invariant blocks the requested action

When you escalate, name the blocker concretely. Do not say "system limitation"
if the actual problem is only that the next workflow step was skipped.
