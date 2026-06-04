# Agent Team Assembly Guide

Use this guide to run DEA with dynamic, task-fit teams instead of fixed engineering-only rosters.

## Why Dynamic Assembly

Some requests are not pure coding tasks. They mix:

- research and evidence gathering
- strategy and decision framing
- implementation and validation
- report or content packaging

`/dea:team-assemble` builds a roster that matches this shape before execution starts.

## Command Entry Points

- `/dea:team-assemble "<task>"`
- `$team-assemble "<task>"`

These entry points create a team charter with role lanes, model profile, and handoff protocol.

## Activation

DEA assumes Gemini CLI preview features are enabled so preview-backed aliases can resolve to the newest available preview model when Gemini CLI supports it.
If the extension is loaded, `team-assemble` is available through:

- `/dea:team-assemble`
- `$team-assemble`

## Stage Model

DEA lifecycle with dynamic assembly:

1. `team-assemble` (new stage 0)
2. `team-plan`
3. `team-prd`
4. `team-exec`
5. `team-verify`
6. `team-fix`

Repeat `team-exec -> team-verify -> team-fix` until criteria pass or blockers are explicit.

## Role Taxonomy

Team assembly separates two role families:

- Domain specialists:
  - `dea-researcher`
  - `dea-architect`
  - `dea-consultant`
  - `dea-executor`
- Format specialists:
  - `dea-editor`
  - `dea-reviewer`
  - `dea-verifier`
  - `dea-debugger`

Orchestration lane:

- `dea-director` coordinates handoffs and resolves conflicts.

## Model Allocation Policy

Default role-to-model policy:

- judgment and acceptance gates: `pro`
- implementation-heavy execution: `flash`
- broad low-risk exploration: `flash-lite`

With Gemini CLI preview features enabled, `pro` can resolve to the latest preview-capable Pro route without DEA hard-pinning an aging concrete model name.

## Approval Gate

`team-assemble` proposes first, then asks:

`Proceed with this team? (yes/no)`

Execution starts only when explicit approval is present (for example: `yes`, `approve`, `go`, `run`).

## Example Team Patterns

### 1) Competitor Analysis + Executive Brief

Suggested roster:

- `dea-director`
- `dea-researcher` x3 (parallel lanes)
- `dea-consultant`
- `dea-editor`
- `dea-reviewer` (quality gate)

### 2) Feature Delivery with Validation Discipline

Suggested roster:

- `dea-director`
- `dea-planner`
- `dea-product`
- `dea-executor`
- `dea-reviewer`
- `dea-verifier`
- `dea-debugger`

### 3) Research-to-Implementation Bridge

Suggested roster:

- `dea-director`
- `dea-researcher` x2
- `dea-architect`
- `dea-executor`
- `dea-verifier`
- `dea-editor`

## State Files

When filesystem tools are available, DEA can persist:

- `.dea/state/team-assembly.md`
- `.dea/state/workflow.md`

Use these to resume sessions without rebuilding the full decision context.

## Recommended Sequence

```text
/dea:doctor team
/dea:intent "<task>"
/dea:team-assemble "<task>"
# approve roster
/dea:team "<same task>"
/dea:loop "Continue unresolved verify backlog"
```

## Failure Handling

If the team stalls:

1. Re-run `/dea:team-assemble` with tighter constraints.
2. Reduce lane count and simplify role overlap.
3. Force verification-first loop via `/dea:team-verify`.
4. Use `/dea:consensus` when strategy lanes disagree.

