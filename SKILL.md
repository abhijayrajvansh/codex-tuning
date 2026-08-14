---
name: fable-grok-feature-development
description: Orchestrate feature development in a Codex-style multi-agent harness with Fable as the read-only planner and reviewer and Grok 4.6 as the implementation worker. Use when the user explicitly asks for the Fable planner + Grok 4.6 worker workflow, asks these models to build or fix a feature through subagents, or invokes $fable-grok-feature-development.
---

# Fable + Grok Feature Development

Coordinate the work from the parent agent. Delegate architecture, planning, and final review to Fable. Delegate all code edits and implementation verification to one Grok 4.6 worker.

## Non-negotiable role split

- Keep the parent agent as the orchestrator and user-facing owner.
- Use Fable only for repository analysis, planning, design judgment, risk identification, and review. Tell it not to edit files.
- Use Grok 4.6 as the sole implementation worker. Give it explicit ownership of the affected files or modules.
- Resume the same Grok worker for fixes instead of starting a new implementer.
- Do not silently replace Fable or Grok 4.6 with another model.
- Do not let either subagent commit, push, deploy, access production data, or use production environment files unless the user explicitly authorizes that action.

## Resolve harness agents

Before delegating, inspect the agent types and model overrides offered by the current harness.

1. Select an available Fable-backed agent profile for the planner. Prefer an exact profile whose name or description identifies Fable.
2. Select an available Grok 4.6-backed agent profile for the worker. Prefer an exact profile whose name or description identifies Grok 4.6.
3. Use the profile's `agent_type` when a custom agent profile is available.
4. Use a model override only when the current `spawn_agent` schema explicitly offers the exact requested model. When applying an override, use an eligible partial or empty context fork as required by the harness.
5. Never invent an agent type, model identifier, or stale alias.

If either exact model is unavailable, stop before implementation and report which role is missing. Include the closest available agent profile only as configuration guidance; do not use it without the user's approval.

## Workflow

### 1. Discover the project

- Inspect the active workspace, repositories, nearest `AGENTS.md` files, current branches, and modified files.
- Identify the runnable application, relevant commands, and likely implementation area from repository metadata.
- Preserve unrelated user changes and never revert work outside the task.
- If multiple repositories or worktrees may be affected, show the detected scope before delegating.
- Ask a question only when a missing decision would materially change the implementation.

### 2. Ask Fable for the plan

Spawn one Fable planner with a focused prompt containing:

- the user's request and acceptance criteria;
- the repository path and applicable `AGENTS.md` instructions;
- relevant discovered files, constraints, and existing behavior;
- a requirement to inspect the codebase directly;
- a prohibition on editing files;
- a request for an implementation-ready plan with exact files, data flow, edge cases, risks, and verification commands.

Use a task prompt shaped like this:

```text
Act as the read-only Fable planner for this feature. Inspect the repository and produce an implementation-ready plan. Do not edit files. Identify exact files and symbols, current behavior, intended behavior, edge cases, risks, and existing verification commands. Keep the plan concrete enough for one Grok 4.6 worker to execute.
```

Review the returned plan against the user's request and repository constraints. Resolve obvious conflicts before implementation. Present a short summary to the user when the plan changes scope or introduces an important tradeoff.

### 3. Send the plan to Grok 4.6

Spawn one Grok 4.6 worker. State that it is not alone in the codebase and must preserve unrelated edits. Give it:

- exclusive ownership of the named files or modules for this task;
- the user request and acceptance criteria;
- Fable's plan as advisory context;
- applicable `AGENTS.md` instructions;
- permission to inspect and edit only the requested project scope;
- a requirement to implement the complete feature without placeholders;
- a requirement to run relevant existing checks after editing;
- a prohibition on production resources, commits, pushes, and deployments unless explicitly authorized.

Use a task prompt shaped like this:

```text
Act as the Grok 4.6 implementation worker. You own the listed files/modules for this task. You are not alone in the codebase: preserve unrelated user and agent edits and do not revert them. Inspect the current code, implement the complete request using the attached Fable plan, and run the relevant existing verification commands. Do not create new tests unless the user or project instructions require them. Do not commit, push, deploy, or access production resources. Return changed files, verification output, and any remaining risks.
```

Do not edit the worker-owned files concurrently from the parent agent.

### 4. Verify in the parent

After Grok finishes:

- inspect the diff and ensure changes stay within scope;
- run the relevant type check, lint, build, or existing tests in proportion to risk;
- check that no production environment file or production database was used;
- confirm there are no placeholders, commented-out substitutes, or unrelated rewrites.

Do not claim success from the worker's report alone. Use fresh command output from the parent session.

### 5. Ask Fable to review

Resume the original Fable planner with the implemented diff and verification output. Ask it to review only against the user request, its plan, repository conventions, and concrete regressions. It must not edit files.

If Fable finds a real defect, resume the same Grok 4.6 worker with the exact finding and expected correction. Re-run parent verification, then ask Fable to re-review. Limit the loop to concrete actionable issues; do not churn on subjective preferences that were not part of the request.

### 6. Finish the repository workflow

- Follow the active project or user instructions for type checking, staging, committing, and pushing.
- When staging is required, add each intended file explicitly.
- Never include unrelated modified files in a commit.
- Never push or deploy unless the user request or applicable instructions authorize it.

Report the outcome with the implemented behavior, changed files, checks run, review result, and any remaining limitation. If blocked, name the exact missing model, tool, decision, or repository condition.

## Guardrails

- Keep planning and implementation sequential because the worker depends on Fable's plan.
- Use parallel subagents only for genuinely independent read-only investigations.
- Treat the repository and command output as authoritative when a plan conflicts with the code.
- Prefer the smallest change that fully satisfies the request.
- Avoid speculative refactors, dependency upgrades, and new infrastructure unless required by the feature.
- Never expose secrets or print environment-file contents.
