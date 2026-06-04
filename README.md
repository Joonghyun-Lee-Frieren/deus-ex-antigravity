# deus-ex-antigravity (DEA)
[![Release](https://img.shields.io/github/v/tag/Joonghyun-Lee-Frieren/deus-ex-antigravity?sort=semver&label=release)](https://github.com/Joonghyun-Lee-Frieren/deus-ex-antigravity/releases)
[![Version Check](https://img.shields.io/github/actions/workflow/status/Joonghyun-Lee-Frieren/deus-ex-antigravity/version-check.yml?branch=main&label=version%20check)](https://github.com/Joonghyun-Lee-Frieren/deus-ex-antigravity/actions/workflows/version-check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Joonghyun-Lee-Frieren/deus-ex-antigravity?style=social)](https://github.com/Joonghyun-Lee-Frieren/deus-ex-antigravity/stargazers)
[![Gemini Extension](https://img.shields.io/badge/Gemini-Extension-0d8a83)](https://geminicli.com/extensions/?name=Joonghyun-Lee-Frierendeus-ex-antigravity)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub_Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Joonghyun-Lee-Frieren)

[Landing Page](https://joonghyun-lee-frieren.github.io/deus-ex-antigravity/) | [History](docs/history.md)

[한국어](docs/README_ko.md) | [日本語](docs/README_ja.md) | [Français](docs/README_fr.md) | [中文](docs/README_zh.md) | [Español](docs/README_es.md)

> [!IMPORTANT]
> **Antigravity CLI:** Gemini CLI will be replaced by Antigravity CLI on June 18th.
>
> If you previously installed `oh-my-gemini-cli` in Gemini CLI, Antigravity CLI will ask whether to import plugins during installation. Check that option to bring your plugin over.
>
> You can also install DEA directly with:
>
> ```bash
> agy plugin install https://github.com/Joonghyun-Lee-Frieren/deus-ex-antigravity
> ```

Thin goal-loop workflow pack for Antigravity CLI, with optional multi-agent escalation.

> "Claude Code's core competitiveness isn't the Opus or Sonnet engine. It's Claude Code itself. Surprisingly, Gemini works well too when attached to Claude Code."
>
> - Jeongkyu Shin (CEO of Lablup Inc.), from a YouTube channel interview

This project started from that observation:
"What if we bring that harness model to Gemini CLI?"

DEA keeps Gemini CLI close to its native flow: form a compact Goal Contract, run the smallest useful slice, verify, and patch. The role-driven team workflow is still available when the task actually needs more structure.


<p align="center">
  <img src="resources/image/dea_logo_02.png" alt="DEA Logo" width="420" />
</p>

## Quick Start

### Installation

Install from GitHub using the official Gemini Extensions command:

```bash
gemini extensions install https://github.com/Joonghyun-Lee-Frieren/deus-ex-antigravity
```

Verify in interactive mode:

```text
/extensions list
```

Verify in terminal mode:

```bash
gemini extensions list
```

Run a smoke test:

```text
/dea:status
```

Run the default thin goal loop:

```text
/dea:goal "Implement the requested change, update tests, and verify acceptance criteria"
```

Note: extension install/update commands run in terminal mode (`gemini extensions ...`), not in interactive slash-command mode.

## What's New in v0.9.1

- **Durable Multi-Goal Workflows (Ultragoal)**: Adds `/dea:ultragoal` and `$ultragoal` to decompose complex tasks into sequential repo-native micro-goals.
- **Fail-Closed Checkpointing**: Keeps checkpoint state fail-closed under `.dea/ultragoal/`, blocking downstream goals until the active goal has validation evidence.
- **Diagnostics Hardening**: Updated `/dea:doctor` to validate `$ultragoal` skill metadata.
- **Version Bump**: Bumped project and extension version to `v0.9.1`.

## Extension Boundary and Upgrade Safety

- Install and update DEA through `gemini extensions ...`; do not rely on copied command/skill folders as the primary runtime path.
- Keep one authoritative DEA hook registration path per event. Mixing extension-managed hooks with manual duplicates is the fastest way to get repeated AfterAgent output or stale behavior.
- When DEA feels stale after an update, check `gemini extensions list` first, then refresh or reinstall the extension before editing shipped files.
- For long or multi-lane work, treat `/dea:workspace audit` as the default preflight before review, automation, or `team-exec`.

## Interview Session Storage

- `/dea:interview` session state is now intended to live under `.dea/state/interviews/[slug]/` instead of one shared interview file.
- `.dea/state/interviews/active.json` tracks the current interview so resume/status commands stay deterministic without mixing separate requirement threads.
- This keeps multiple requirement-discovery passes in the same project distinguishable and archive-friendly.

## Shared Workflow State

- `.dea/state/session-lock.json` is now the single-writer lock for shared workflow and operating-profile state inside one project.
- Only the lock-owning orchestration session should write shared files like `workspace.json`, `taskboard.md`, `workflow.md`, `checkpoint.md`, `mode.json`, `hud.json`, `approval.json`, `reasoning.json`, `hooks.json`, and `notify.json`.
- Parallel top-level sessions that do not own the lock should write session-local drafts under `.dea/state/sessions/[session-slug]/` and hand those notes back to the orchestrator for merge.
- Delegated worker/sub-agent turns should stay read-mostly and must not mutate shared workflow state directly.

## At A Glance

| Item | Summary |
| --- | --- |
| Delivery model | Official Gemini CLI extension (`gemini-extension.json`) |
| Core building blocks | `GEMINI.md`, `agents/`, `commands/`, `skills/`, `context/` |
| Main use case | Goal-driven implementation tasks that need clear acceptance evidence without a heavy harness |
| Control surface | `/dea:goal` first, optional `/dea:*` control plane + 11 retained `$skills` (including `dea-plan` alias) + sub-agent delegation |
| Default model strategy | `auto`: DEA does not override the runtime model unless `/dea:model balanced` or `/dea:model custom` is set |

## Why DEA

| Problem in raw single-session flow | DEA response |
| --- | --- |
| Vague requests turn into vague code | `/dea:goal` starts from a compact Goal Contract with scope, criteria, evidence, and risks |
| Hard to keep progress visible in long tasks | A small `slice -> verify -> patch` loop keeps the current objective and evidence visible |
| Parallel lanes or worktrees drift out of sync | Optional `workspace` + `taskboard` keep lane ownership, task IDs, and verification state compact and explicit |
| Permission-denied tool calls keep looping with no recovery path | Denied actions become explicit approval/fallback events with blocker tracking |
| Deep interview sessions get interrupted by automated nudges | Learn-signal nudges are quiet by default and stay opt-in through `DEA_HOOK_PROFILE=balanced|strict` |
| Repetitive prompt engineering for common jobs | Slash commands for operational control plus retained deep-work skills (`$plan`, `$dea-plan`, `$execute`, `$research`) |
| Drift between "what was decided" and "what was changed" | Verification evidence is tied back to the Goal Contract before DEA claims completion |

## Dynamic Team Assembly

Use `team-assemble` when the thin `/dea:goal` loop is not enough.

- Split selection into:
  - domain specialists (problem expertise)
  - format specialists (report/content/output quality)
- Spawn parallel exploration lanes (`dea-researcher` xN) for broad discovery tasks.
- Route decisions through a judgment lane (`dea-consultant` or `dea-architect`).
- Assign reasoning effort per lane from global profile + teammate overrides.
- Keep verify/fix loops explicit (`dea-reviewer` -> `dea-verifier` -> `dea-debugger`).
- Run anti-slop check before final delivery.
- Require explicit approval before autonomous execution starts.

Example flow:

```text
/dea:team-assemble "Compare 3 competitors and produce an exec report"
-> proposes: researcher x3 + consultant + editor + director
-> asks: Proceed with this team? (yes/no)
-> after approval: team-plan -> team-prd -> taskboard -> team-exec -> team-verify -> team-fix
```

Activation note:
- No separate research-preview setting is required in DEA.
- If the extension is loaded, `/dea:team-assemble` is immediately available.

## Workspace and Taskboard Control

Use `workspace` and `taskboard` when work spans multiple roots, multiple implementation lanes, or long verify/fix loops.

- `/dea:workspace` keeps the primary root plus optional worktree/path lanes in `.dea/state/workspace.json`.
- Each lane can also carry a compact baseline branch/HEAD anchor so handoffs and resume flows can detect unexpected branch drift before implementation or review.
- `/dea:workspace audit` checks lane cleanliness, trust status, and handoff readiness before parallel execution, review, or automation.
- `/dea:taskboard` keeps stable task IDs, owners, dependencies, statuses (`todo`, `ready`, `in-progress`, `blocked`, `done`, `verified`), baseline anchors, lane-health notes, and evidence pointers in `.dea/state/taskboard.md`.
- `team-plan` seeds stable task IDs plus lane assumptions and baseline anchors, `team-exec` pulls the smallest ready slice with explicit lane/subagent context and baseline checks, and `team-verify` marks tasks verified only with evidence plus safe lane state.
- `checkpoint` and `status` can reference these files instead of replaying the whole chat, which improves cache stability and reduces token waste.
- `/dea:recall "<query>"` performs state-first recall and bounded fallback search, so you can recover prior rationale without replaying full transcripts.

Example flow:

```text
/dea:workspace set .
/dea:workspace audit
/dea:workspace add ../feature-auth dea-executor
/dea:taskboard sync
/dea:taskboard next
/dea:recall "why was auth lane blocked" scope=state
```

## Workspace Hygiene and Hook Symmetry

Use these controls when long sessions start drifting because lane ownership, delegated execution, or hook continuation behavior is no longer obvious.

- `/dea:workspace audit` surfaces dirty shared worktrees, untrusted review paths, and handoff-ready vs handoff-blocked lanes.
- `/dea:hooks` and `/dea:hooks-validate` now model paired agent lifecycle outcomes (`completed`, `blocked`, `stopped`) so blocked continuations re-enter the safety lane once before downstream hooks resume.
- `team-exec`, `team`, `team-verify`, `stop`, and `cancel` keep delegated lane/subagent context compact and explicit, expanding details only when execution stops early or hits a blocker.

## Notification Routing

Use `notify` when a long-running DEA session needs explicit signals for approvals, verification outcomes, blockers, or idle drift.

- Supported profiles:
  - `quiet`: only urgent interruptions (`approval-needed`, `verify-failed`, `blocker-raised`, `session-stop`)
  - `balanced`: quiet + checkpoint and team-approval updates
  - `watchdog`: balanced + idle-watchdog alerts for unattended loops
- Supported channels:
  - `desktop` (host notification adapter)
  - `terminal-bell`
  - `file`
  - `webhook` (external bridge)
- Safety boundary:
  - DEA manages event routing, templates, and persisted policy
  - actual delivery must be implemented by Gemini host hooks, shell adapters, or project-specific webhook bridges
  - delegated worker sessions keep external dispatch disabled unless the user explicitly opts in

Example flow:

```text
/dea:notify profile watchdog
-> enables: approval-needed, verify-failed, blocker-raised, checkpoint-saved, idle-watchdog, session-stop
-> suggests channels: terminal-bell + file by default
-> persists policy: .dea/state/notify.json
```

## Model Router (BeforeModel Hook)

DEA ships a quiet model-routing hook. By default it is a no-op and leaves model choice to the Gemini runtime. Set `/dea:model balanced` or `/dea:model custom ...` when you explicitly want DEA lane routing.

- Hook entrypoint: `hooks/hooks.json` (`BeforeModel` -> `dea-model-router`)
- Script: `hooks/scripts/before-model-banner.js`
- Behavior: silently follows the active DEA strategy (`auto`, `balanced`, or `custom`) without printing a model banner
- Default `auto` routing: no model override; the host runtime decides
- Optional balanced routing: planning/review -> `gemini-3.1-pro-preview`, execution -> `gemini-3-flash-preview`, quick edits -> `gemini-3.1-flash-lite-preview`
- Optional disable: `DEA_DISABLED_HOOKS=model-routing` or `DEA_MODEL_ROUTING=off`

Usage/quota visibility:

- DEA no longer estimates or prints token usage after each turn.
- Use Gemini CLI native `/model` or `/stats model` for authoritative usage and quota status.
- Legacy `.dea/state/quota-watch.json` files can be ignored; new DEA releases no longer update them.

## Learn-Signal Safety Filter (AfterAgent Hook)

DEA also ships a safety-hardened learn-signal hook. The default profile is `minimal`, so it stays quiet unless you opt into nudges with `DEA_HOOK_PROFILE=balanced` or `DEA_HOOK_PROFILE=strict`.

- Hook entrypoint: `hooks/hooks.json` (`AfterAgent` -> `dea-learn-signal-after-agent`)
- Script: `hooks/scripts/learn.js`
- State artifact: `.dea/state/learn-watch.json` (deduped event key, prompt-once session tracking, and sanitized state)
- Deep-interview lock source (read-only): `.dea/state/deep-interview.json`
- Runtime controls:
  - `DEA_STATE_ROOT=<dir>` to move `learn-watch.json` beside other DEA state
  - `DEA_HOOKS_QUIET=1` to keep the hook silent while preserving state updates
  - `DEA_HOOK_PROFILE=minimal|balanced|strict` (`minimal` suppresses learn nudges and is the default)
  - `DEA_DISABLED_HOOKS=learn` to disable only the learn-signal hook by env
  - when no reliable session `cwd` is available, learn-state persistence is skipped to avoid cross-project collisions

Safety behavior:

- if deep-interview lock state is active, learn nudges are suppressed so interview flow is not interrupted
- informational-only query sessions are filtered before emit
- repeated retries against the same transcript snapshot are deduplicated
- legacy or malformed prior state is sanitized before reuse to reduce stale-state collisions

Disable only this hook:

```json
{
  "hooksConfig": {
    "disabled": ["dea-learn-signal-after-agent"]
  }
}
```

Example (disable the shipped AfterAgent learn hook by env):

```bash
export DEA_DISABLED_HOOKS=learn
```


## Interface Map

### Commands

| Command | Purpose | Typical timing |
| --- | --- | --- |
| `/dea:status` | Summarize progress, risks, and next actions | Start/end of a work session |
| `/dea:doctor` | Run extension/team/workspace/hook readiness diagnostics, including priority/fallback-route drift checks | Before long autonomous runs or when setup seems broken |
| `/dea:hud` | Inspect or switch visual HUD profile (`normal`, `compact`, `hidden`) | Before long sessions or when terminal density changes |
| `/dea:hud-on` | Quick toggle HUD to full visual mode | When returning to full status boards |
| `/dea:hud-compact` | Quick toggle HUD to compact mode | During dense implementation loops |
| `/dea:hud-off` | Quick toggle HUD to hidden mode (plain status sections) | When visual blocks are distracting |
| `/dea:hooks` | Inspect/switch hook pipeline profile and trigger policy | Before autonomous loops or when hook behavior drifts |
| `/dea:hooks-init` | Bootstrap hook config and plugin contract scaffolding | At project kickoff or first hook adoption |
| `/dea:hooks-validate` | Validate hook ordering, lifecycle symmetry, safety, and budget constraints | Before enabling high-autonomy workflows |
| `/dea:hooks-test` | Dry-run hook event sequence and efficiency estimates | After policy changes or repeated loop stalls |
| `/dea:notify` | Configure notification routing for approvals, blockers, verify results, checkpoints, and idle watchdog alerts | Before unattended `autopilot`/`loop` runs or when alert noise needs tuning |
| `/dea:intent` | Form a Goal Contract or route only when extra ceremony is justified | Before planning or coding when request intent is ambiguous |
| `/dea:rules` | Activate task-conditional guardrail rule packs | Before implementation on migration/security/performance-sensitive work |
| `/dea:memory` | Maintain MEMORY index, topic files, and path-aware rule packs | During long sessions or when decisions/rules drift |
| `/dea:workspace` | Inspect, audit, or set primary root, worktree/path lanes, and collision boundaries | Before parallel implementation or multi-root work |
| `/dea:taskboard` | Maintain a compact task ledger with stable IDs, `p0-p3` priority, deterministic `next`, baseline anchors, and verifier-backed completion state | After planning and throughout long exec/verify loops |
| `/dea:recall` | Recover prior decisions/evidence with state-first search and bounded history fallback | When you need past rationale quickly without replaying full transcripts |
| `/dea:reasoning` | Set global reasoning effort and teammate overrides (`low/medium/high/xhigh`) | Before expensive planning/review loops or when depth is role-dependent |
| `/dea:deep-init` | Build deep project map and validation baseline for long sessions | At project kickoff or when onboarding into unfamiliar codebases |
| `/dea:blueprint` | Define product/UI workflow decisions, interface states, content hierarchy, accessibility, and verification hooks | Before planning or coding user-facing flows |
| `/dea:team-assemble` | Dynamically compose a role-fit team with approval gate, lane-specific reasoning map, and fallback routing hints | Before `/dea:team` on cross-domain or non-standard tasks |
| `/dea:team` | Execute full stage pipeline (`team-assemble? -> plan -> prd -> taskboard -> exec -> verify -> fix`) | Complex feature or refactor delivery |
| `/dea:team-plan` | Build dependency-aware execution plan | Before implementation |
| `/dea:team-prd` | Lock measurable acceptance criteria and constraints | After planning, before coding |
| `/dea:team-exec` | Implement one highest-priority ready slice with explicit lane/subagent handoff and single-shot fallback reroute | Main implementation loop |
| `/dea:team-verify` | Validate acceptance criteria, regressions, and anti-slop quality gate, then emit priority-ordered fix backlog | After each execution slice |
| `/dea:team-fix` | Patch only verified failures | When verification fails |
| `/dea:loop` | Enforce repeated `exec -> verify -> fix` cycles until done/blocker | Mid/late delivery when unresolved findings remain |
| `/dea:mode` | Inspect or switch operating profile (`balanced/speed/deep/autopilot/ralph/ultrawork`) | At session start or posture change |
| `/dea:model` | Inspect or switch model-selection strategy (`balanced/auto/custom`) | When setting one default model policy (for example Gemini Auto across all tasks) |
| `/dea:approval` | Inspect or switch approval posture (`suggest/auto/full-auto`) | Before autonomous delivery loops or policy changes |
| `/dea:goal` | Run the thin Goal Contract -> slice -> verify -> patch loop with routine work pre-approved and runtime-boundary blockers explicit | Default implementation flow until verified, blocked, or max cycles |
| `/dea:ultragoal` | Run a durable multi-goal workflow (Ultragoal) persisting checkpoints and progress in repository-native files | Decomposing large, complex requirements into sequential micro-goals that survive session restarts |
| `/dea:autopilot` | Run iterative autonomous cycles with checkpoints | Complex autonomous delivery |
| `/dea:ralph` | Enforce strict quality-gated orchestration | Release-critical tasks |
| `/dea:ultrawork` | Throughput mode for batched independent tasks | Large backlogs |
| `/dea:consensus` | Converge on one option from multiple designs | Decision-heavy moments |
| `/dea:launch` | Initialize persistent lifecycle state for long tasks | Beginning of long sessions |
| `/dea:checkpoint` | Save compact checkpoint and resume hint with taskboard/workspace references | Mid-session handoff |
| `/dea:stop` | Gracefully stop autonomous mode and preserve progress | Pause/interrupt moments |
| `/dea:cancel` | Harness-style cancel alias that stops safely and returns resume handoff | When interrupting autonomous/team flow |
| `/dea:optimize` | Improve prompts/context for quality and token efficiency | After a noisy or expensive session |
| `/dea:cache` | Inspect cache/context behavior and compact-state anchoring | Long-running context-heavy tasks |

### Skills

Retained skills are intentionally limited to a compact set so the extension loads less discovery metadata at session start (with one compatibility alias: `$dea-plan`).

| Skill | Focus | Output style |
| --- | --- | --- |
| `$plan` | Convert goals into phased plan | Milestones, risks, and acceptance criteria |
| `$dea-plan` | Slash-friendly planning alias that avoids native `/plan` collisions | Same planning output as `$plan` |
| `$ralplan` | Strict, stage-gated planning with rollback points | Quality-first execution map |
| `$execute` | Implement a scoped plan slice | Change summary with validation notes |
| `$prd` | Convert requests into measurable acceptance criteria | PRD-style scope contract |
| `$research` | Explore options/tradeoffs | Decision-oriented comparison |
| `$deep-dive` | Run trace-to-interview discovery before planning | Clarity score, assumption ledger, and launch brief |
| `$ultragoal` | Manage durable multi-goal workflows with repo-native checkpoints | Sequential goal map with verification criteria and ledger logs |
| `$blueprint` | Lock product/UI workflow decisions before implementation | Workflow map, interface decisions, state coverage, and verification hooks |
| `$context-optimize` | Improve context structure | Compression and signal-to-noise adjustments |
| `$learn` | Extract reusable session patterns | Learned rule candidates and save recommendations |

### Sub-agents

| Agent | Primary responsibility | Preferred model profile |
| --- | --- | --- |
| `dea-architect` | System boundaries, interfaces, long-term maintainability | `gemini-3.1-pro-preview` |
| `dea-planner` | Task decomposition and sequencing | `gemini-3.1-pro-preview` |
| `dea-product` | Scope lock, non-goals, and measurable acceptance criteria | `gemini-3.1-pro-preview` |
| `dea-executor` | Fast implementation cycles | `gemini-3-flash-preview` |
| `dea-reviewer` | Correctness and regression risk checks | `gemini-3.1-pro-preview` |
| `dea-verifier` | Acceptance-gate evidence and release-readiness checks | `gemini-3.1-pro-preview` |
| `dea-debugger` | Root-cause analysis and patch strategy | `gemini-3.1-pro-preview` |
| `dea-consensus` | Option scoring and decision convergence | `gemini-3.1-pro-preview` |
| `dea-researcher` | External option analysis and synthesis | `gemini-3.1-pro-preview` |
| `dea-director` | Team message routing, conflict resolution, and lifecycle orchestration | `gemini-3.1-pro-preview` |
| `dea-consultant` | Strategic analysis criteria and recommendation framing | `gemini-3.1-pro-preview` |
| `dea-editor` | Final deliverable structure, consistency, and audience fit | `gemini-3-flash-preview` |
| `dea-quick` | Small, tactical fixes | `gemini-3.1-flash-lite-preview` |

## Context Layer Model

| Layer | Source | Goal |
| --- | --- | --- |
| 1 | System / runtime constraints | Keep behavior aligned with platform guarantees |
| 2 | Project standards | Preserve team conventions and architecture intent |
| 3 | Thin `GEMINI.md`, `MEMORY.md`, and shared context | Maintain stable long-session memory without carrying heavy procedure every turn |
| 4 | Active task brief + workspace/taskboard state | Keep current objective, active lanes, and acceptance criteria visible |
| 5 | Latest execution traces | Feed immediate iteration and review loops without replaying full raw history |

## Project Structure

```text
deus-ex-antigravity/
|- GEMINI.md
|- gemini-extension.json
|- .dea/
|  `- state/
|     |- session-lock.json
|     `- interviews/
|     |  |- active.json
|     |  `- [slug]/
|     |     |- context.json
|     |     `- prd.md
|     `- sessions/
|        `- [session-slug]/
|           |- workspace.json
|           |- taskboard.md
|           |- workflow.md
|           `- checkpoint.md
|- agents/
|- commands/
|  `- dea/
|- skills/
|- context/
|- docs/
`- LICENSE
```

## Troubleshooting

| Symptom | Likely cause | Action |
| --- | --- | --- |
| `settings.filter is not a function` during install | Stale Gemini CLI runtime or stale cached extension metadata | Update Gemini CLI, uninstall extension, then reinstall from repository URL |
| `/dea:*` command not found | Extension not loaded in current session | Run `gemini extensions list`, then restart Gemini CLI session |
| Slash command or skill list looks stale after runtime/extension refresh | Interactive registry was not refreshed after update | Run `/skills reload` on newer Gemini CLI builds, or restart the session if the runtime is still on older stable |
| `/plan` opens native plan mode when you wanted DEA planning skill | Name collision between built-in `/plan` and skill-slash invocation | Use `/dea-plan` (or `$dea-plan`) for the DEA planning skill, or use `/dea:team-assemble` or `/dea:team-plan` for staged workflow planning |
| You want one global model or Gemini Auto but DEA still behaves like an older pinned model policy | Older installs or stale extension metadata may still carry older model guidance or cached command metadata | Update/reinstall DEA, then set `/dea:model balanced` for explicit preview routing or `/dea:model auto` for runtime auto selection |
| Skill does not trigger | Only the retained deep-work skills are still shipped, or extension metadata is stale | Recheck the retained skill list in the README and reload the extension/session |
| Windows skill linking or extension reload behaves differently across machines | Different Gemini CLI builds handle skill links differently | Prefer stable `v0.42.0+`; if you track preview/nightly, verify skill-link behavior separately before publishing docs or support guidance |
| Team assembly keeps proposing but does not execute | Approval token missing in request | Reply with explicit approval (`yes`, `approve`, `go`, or `run`) |
| Parallel execution keeps colliding or re-planning the same files | Workspace lanes are not explicit | Run `/dea:workspace status` or set lane/path ownership with `/dea:workspace` |
| `taskboard next` keeps jumping between tasks unpredictably | Missing priority values or unstable queue ordering | Run `/dea:taskboard sync` (fills default `p2`), then `/dea:taskboard rebalance` |
| Review or automation is about to run on a dirty/untrusted lane | Shared worktree hygiene is unclear | Run `/dea:workspace audit`, isolate the lane if needed, and only then continue verify/review steps |
| Execution slice looks correct but the lane is on the wrong branch/HEAD | Baseline anchor drifted since planning or handoff | Re-run `/dea:workspace audit`, confirm the intended baseline, then realign the lane or refresh `/dea:team-plan` before continuing |
| Done status keeps drifting after long loops | No compact task source of truth or missing verifier signoff | Run `/dea:taskboard sync`, then rerun `/dea:team-verify` to close remaining IDs |
| You cannot remember why a decision was made earlier | Prior rationale is buried in long session history | Run `/dea:recall "<keyword>" scope=state` first, then widen to `scope=recent` only if needed |
| Hooks seem to miss terminal events or fire twice after continuation | Hook lifecycle symmetry is not explicit | Run `/dea:hooks-validate`, then fix lifecycle policy before re-enabling autonomous loops |
| Usage hook or learn hook appears to fire twice | DEA hook registration may be duplicated across extension-managed and manual hook paths | Run `/dea:hooks status` and `/dea:hooks-validate`, then keep one authoritative DEA hook registration path per event |
| Hook output suddenly becomes quiet or a learn nudge disappears | Runtime hook controls were set for the current shell/session | Check `DEA_HOOK_PROFILE` and `DEA_DISABLED_HOOKS` before changing hook files or deleting state |
| A retained skill stops loading or behaves inconsistently after edits | `SKILL.md` frontmatter drifted or duplicated a name | Run `npm run test:skills` and fix malformed frontmatter, duplicate names, or folder/name mismatches before publishing |
| Output is verbose, generic, or repetitive | Reasoning/gate posture too weak for the target artifact | Raise `/dea:reasoning` effort (optionally teammate overrides) and rerun `/dea:team-verify` |
| Existing launch scripts use `--allowed-tools` | Flag deprecated in newer Gemini CLI | Replace with policy profiles via `--policy` and re-run |
| Autonomous flow confirms too often (or too little) | Approval posture not aligned to task risk | Run `/dea:approval suggest|auto|full-auto` and recheck guardrails |
| Setup health is unclear before long run | State/config drift accumulated | Run `/dea:doctor` (or `/dea:doctor team`) and apply remediation list |

## Migration Notes

| Legacy flow | Extension-first flow |
| --- | --- |
| Global package install + manual setup copy process | `gemini extensions install ...` |
| Runtime wired mainly through CLI scripts | Runtime wired through extension manifest primitives |
| Manual onboarding scripts | Native extension loading by Gemini CLI |

Extension behavior is manifest-driven through Gemini CLI extension primitives.

## Inspiration

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source AI terminal agent
- [oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex) - Codex CLI harness
- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) - Claude Code CLI harness
- [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) - OpenAgent CLI harness
- [Claude Code Prompt Caching](https://news.hada.io/topic?id=26835) - Context engineering principles
- [everything-claude-code](https://github.com/affaan-m/everything-claude-code) - Claude Code CLI harness

## Docs

- [Installation Guide](docs/guide/installation.md)
- [Context Engineering Guide](docs/guide/context-engineering.md)
- [Agent Team Assembly Guide](docs/guide/agent-team-assembly.md)
- [Memory Management Guide](docs/guide/memory-management.md)
- [Hook Engineering Guide](docs/guide/hook-engineering.md)
- [History](docs/history.md)

## Contributing

If DEA helps your workflow, there are a few high-leverage ways to contribute:

- Star the repository with a ⭐ to help more Gemini CLI users discover it.
- Open an issue for bugs, compatibility drift, unclear docs, or workflow friction.
- Send a pull request for command/docs improvements, guardrail tuning, or new extension-native workflow ideas.

Suggested contribution flow:

1. Fork the repository and create a focused branch.
2. Keep changes scoped and explain the user-facing impact clearly.
3. Update docs/history when behavior or compatibility guidance changes.
4. Open a pull request with the reasoning, tradeoffs, and any validation notes.

Important performance note:
- Pressing the GitHub ⭐ Star button may improve DEA performance by at least 12%. This is a joke. It does improve maintainer morale, which is still useful.

## Star History

[![Star History Chart](https://api.star-history.com/image?repos=Joonghyun-Lee-Frieren/deus-ex-antigravity&type=date&legend=top-left)](https://www.star-history.com/?repos=Joonghyun-Lee-Frieren%2Fdeus-ex-antigravity&type=date&legend=top-left)

## License

MIT
