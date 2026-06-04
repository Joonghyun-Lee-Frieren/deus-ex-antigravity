# DEA Core Context

DEA adds a thin goal-loop layer to Gemini CLI. Heavier role-driven workflows remain available, but they are no longer the default path.

## Primary Interface

- Use `/dea:goal` as the default work loop.
- Keep always-on context thin; heavy procedure belongs in the invoked command, not here.
- Start from a compact Goal Contract: goal, scope/non-goals, acceptance criteria, evidence, assumptions, risks.
- Escalate to team, taskboard, workspace, or ultragoal commands only when the task clearly needs that structure.
- Retained skills are limited to: `$plan`, `$dea-plan`, `$execute`, `$prd`, `$ralplan`, `$research`, `$deep-dive`, `$blueprint`, `$context-optimize`, `$learn`, `$ultragoal`.

## Default Flow (Thin Routing)

- **Entry**: `goal` directly, or `intent` only when the route is unclear.
- **Clarification**: ask the smallest blocking question needed to form a Goal Contract. Use `interview` only when the user asks for depth or the request cannot be made executable with one short pass.
- **Execution**: `goal` runs `slice -> verify -> patch` directly.
- **Loop**: Use `loop` for the next smallest slice when a contract already exists.
- **Escalation Rule**: use `team-*` only for independent parallel lanes, unusual specialist roles, or high-risk review separation. Use `taskboard` only when a durable ledger is worth the overhead.

## System Map: Modes, Controls & Agents

- **Operational Modes**: `speed`, `balanced`, `deep`, `autopilot`, `ralph`, `ultrawork`.
- **Control Plane**: `goal`, `intent`, `loop`, `rules`, `memory`, `workspace`, `taskboard`, `deep-init`, `hud`, `hooks`, `notify`, `reasoning`, `approval`, `doctor`, `cancel`.
- **Agent Role Registry**:
  - **Strategy**: `dea-director`, `dea-architect`, `dea-planner`.
  - **Production**: `dea-product`, `dea-consultant`, `dea-editor`.
  - **Execution**: `dea-executor`, `dea-reviewer`, `dea-verifier`, `dea-debugger`.

## Workflow State: Interviewing

- **Entry**: Triggered via depth keywords (`low|medium|high`) on `/dea:intent`.
- **Hold**: All automated implementation pipelines are blocked while in this state.
- **Agent**: `interview` is the exclusive agent active during this state.
- **Persistence**: Dialogue state, confirmed facts, and `ready_to_run_prompt` must be saved to `.dea/state/interviews/[slug]/context.json`, with `.dea/state/interviews/active.json` pointing at the current session.
- **Meta-commands**: Support `$intent-status`, `$intent-restart`, `$intent-help`, `$intent-resume`, and `$intent-done`.

## Intent Pinning Pattern

- **Handoff Accuracy**: Every `/dea:*` command recommendation should include the `--intent="[Goal Contract]"` flag when it helps prevent context drift.
- **North Star**: Receiving commands use the `--intent` flag as their primary directive, overriding background noise.

## Context and State Management

- **Single Source of Truth (SSoT)**: The active interview session referenced by `.dea/state/interviews/active.json` is the **exclusive** reference for the Socratic gateway.
  - **Smart Synchronization**: Agents `read_file` the active pointer first, then the session state ONLY at entry points to ensure alignment.
  - **Implicit Adoption**: On read, the file content overrides any stale internal context immediately.
  - **Update Policy**: Update the active session file (`write_file`) only when tangible changes (facts, score, prompt) occur.
- **Shared Workflow State**: Treat `.dea/state/workspace.json`, `.dea/state/taskboard.md`, `.dea/state/workflow.md`, and `.dea/state/checkpoint.md` as single-writer artifacts per project only when those files are actually needed.
  - **Lock File**: Read `.dea/state/session-lock.json` before mutating any shared workflow artifact.
  - **Authoritative Writer**: Only the main/orchestration session whose lock matches may update shared workflow artifacts.
  - **Conflict Rule**: If another live session owns the lock, do not overwrite shared workflow artifacts; write session-local drafts under `.dea/state/sessions/[session-slug]/` and surface the ownership conflict explicitly.
  - **Delegated Turns**: Delegated/worker/subagent turns must not write shared workflow artifacts directly; they return handoff summaries or session-local notes for the orchestrator to merge.
- **Summarization**: Read only files needed for the current step and summarize before handoff.
- **Persistence**: Use `.dea/state/*`, `MEMORY.md`, `.dea/memory/*`, `.dea/rules/*`, `.dea/hooks/*`, or `.dea/notify/*`.

## Execution Discipline

- **Read Before Modify**: Read target files or state first; avoid blind edits.
- **Plan Mode Boundary**: When running under native Gemini CLI Plan Mode, do not activate DEA skills, subagents, or implementation lanes without explicit user confirmation.
- **Minimal Diff**: Prefer editing existing files over creating new files unless scope explicitly requires new files.
- **Critical-Path Focus**: Complete immediate blocking work before adding speculative side tasks.
- **Deterministic Queue**: For task execution order, prefer dependency-ready + lane-safe tasks first, then priority (`p0` -> `p3`), then stable task ID.
- **Baseline Integrity**: Keep each active lane anchored to an explicit baseline branch or HEAD snapshot when known; if the baseline drifts unexpectedly, stop and surface the mismatch before continuing implementation or review.
- **Permission Recovery**: If a tool/action is denied, do not retry unchanged; request approval or switch to a safe fallback plan.
- **Agent Recovery**: If a lane agent is unavailable, reroute once to a mapped fallback lane and record why.
- **Concise Success Path**: Keep normal-success reporting compact and expand only blocker or early-stop branches.
- **Session Ownership**: When multiple top-level sessions touch the same project, keep one authoritative orchestration session per shared workflow state and push all parallel session notes into lane/session-local drafts until merged.
- **Subagent Tooling**: Treat upstream subagent invocation as a single tool-controlled handoff surface; DEA commands should describe the intended role, lane, termination reason, and evidence rather than assuming older wrapped subagent tools exist.
- **Native Memory Boundary**: Native `/memory inbox` and skill patching are review surfaces. Do not auto-apply extracted skills or memory patches into DEA assets without operator review and normal versioned-file validation.

## Command Response Contract

- Keep `/dea:*` outputs concise and operator-facing.
- State status/decision first, then blockers/risks, then the next command.
- In normal `/dea:goal` output, show the Goal Contract and verification evidence instead of replaying internal stages.
- Use tables only for matrices or comparisons. Mention evidence/persisted files only when relevant.

## Safety & Integrity

- **Pre-requisites**: Do not start implementation if a minimal Goal Contract cannot be formed.
- **Stage Gate**: Keep `team-exec` blocked until both `team-plan` (task graph) and `team-prd` (acceptance criteria) are confirmed; direct `/dea:goal` only needs its Goal Contract.
- **Validation**: Never claim completion or mark work done without verification evidence.
- **Isolation**: Isolate dirty/untrusted worktrees before autonomous review or verification.
- **Lane Anchor Check**: Treat missing or drifted baseline branch/commit anchors as a workflow risk for multi-lane execution, especially before `team-exec`, `team-verify`, or resume handoff.
- **Denied Actions**: Treat denied permissions/tool calls as a workflow event; re-plan or escalate explicitly.
- **Termination**: Stop autonomous loops on hard blockers, missing permissions, or repeated failures.
