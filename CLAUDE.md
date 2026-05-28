# CLAUDE.md

This repository is a **file-based, multi-agent task workflow for driving
projects with Claude Code**. It gives you a task state machine, an
adversarial plan → implement → review pipeline, a roster of specialist
agents, and the orchestration skills that tie them together. Drop it into a
project (or use it as a starting point), point the agents at your codebase,
and run work through `/issue <N>`-style orchestration.

It was extracted and genericized from a real ML-research project's workflow.
The generic core lives at the top level; a complete, opinionated instantiation
(an ML-experiment orchestrator with GPU-pod lifecycle, eval pipelines, and a
clean-result write-up discipline) lives under `examples/research-ml/` as a
reference you can copy from.

## Critical Rules

- **`tasks/` is canonical workflow state.** A task is the folder at
  `tasks/<status>/<N>/`. Read and mutate status, markers, plan revisions, and
  body only through `scripts/task.py` (CLI + importable module from
  `agentic_workflow.task_workflow`). Status is the parent folder name
  (`proposed`, `planning`, `running`, ...). GitHub issues / project boards, if
  you wire them up, are a read-mostly mirror — never the control plane.
- **Ask before assuming.** If a task has multiple valid interpretations, ask.
  Don't guess requirements, data formats, or success criteria.
- **Collaborate, don't transact.** Push back when something looks off; surface
  improvements; don't default to "okay, let me code this" when you see a
  better path. Naming a redirect before executing costs less than executing the
  wrong thing.
- **Fail fast — never hide failures.** No `try/except: pass`. No value
  placeholders. No dummy data on error. No silent defaults. No `--force` /
  `--no-verify` to paper over crashes. The crash IS the signal — diagnose root
  causes; don't disable features or hardcode values to make a run go green.
- **List assumptions before implementing.** State factual claims about APIs,
  data formats, and interfaces — mark confidence, verify anything below high.
- **Search before building.** Check existing code, then packages, before
  writing something new.

## Task Workflow API

All task state is read and written through `scripts/task.py` (CLI + importable
module). Every mutation holds a `flock` on `~/.task-workflow/lock` and makes
one git commit. No HTTP, no API token, no database.

```
tasks/
  REGISTRY.json                 # id -> current folder path + tiny summary
  <status>/<id>/
    body.md                     # YAML frontmatter + markdown body
    events.jsonl                # append-only progress markers
    comments.jsonl              # review comments + replies
    plans/v{N}.md               # plan revisions; plan.md symlinks the latest
    artifacts/                  # figures, html, drafts
    original-body.md            # snapshot before a clean-result promotion
```

Status is the parent folder name. Status changes are an atomic `git mv` plus a
`status-changed` event. The status enum is defined in
`.claude/workflow.yaml § statuses` (e.g. `proposed planning plan_pending
approved running verifying interpreting reviewing awaiting_promotion completed
blocked archived`).

The path resolver (`agentic_workflow.task_workflow.repo_root`) resolves the
repo via `git rev-parse` from the module's own directory (NOT `cwd`),
branch-guards to `main`, and requires a `tasks/` directory to exist. This is
deliberate: it prevents a stale worktree from writing task state onto the wrong
branch. So `task.py` requires the repo to be a git checkout on `main` with a
`tasks/` directory and a configured git identity.

Common operations:

```bash
uv run python scripts/task.py view <N> [--json]
uv run python scripts/task.py latest-marker <N>               # "where do I resume"
uv run python scripts/task.py new --kind <k> --title "..." [--goal "..."] [--parent K]
uv run python scripts/task.py set-status <N> <status>
uv run python scripts/task.py post-marker <N> <marker> --note '...'
uv run python scripts/task.py set-body <N> --file body.md --snapshot
uv run python scripts/task.py set-title <N> "..."
uv run python scripts/task.py set-goal <N> "..." --by user
uv run python scripts/task.py set-clean-result <N>            # flips has_clean_result=true
uv run python scripts/task.py add-tag <N> <tag>
uv run python scripts/task.py list-by-status [--status <s>] [--json]
uv run python scripts/task.py find <N>                        # absolute path
uv run python scripts/task.py promote <N> useful|not-useful   # awaiting_promotion -> completed
uv run python scripts/task.py audit                           # registry vs filesystem
```

**Never construct `tasks/...` paths relative to `cwd` or `__file__`.** Use
`scripts/task.py find <N>` for a task folder, `scripts/task.py tasks-dir` for
the root, or `from agentic_workflow.task_workflow import tasks_dir,
registry_path, repo_root` in Python. The canonical resolver branch-guards to
`main` and refuses loudly on a detached / non-`main` HEAD. Enforced by
`tests/test_no_direct_task_path_construction.py`.

## Agents vs Skills

See `.claude/rules/agents-vs-skills.md`. Summary:

- **Agent** = a role with a fresh context. Use for independence (adversarial
  review), persona encapsulation, or long-running background work. Spawned via
  the `Agent` tool. Lives in `.claude/agents/*.md`.
- **Skill** = a playbook loaded into the current context. A reusable workflow
  or convention. Invoked via the `Skill` tool or `/<name>`. Lives in
  `.claude/skills/<name>/SKILL.md`.
- A thing is one or the other, never both. A skill with "Mode A (auto) / Mode B
  (manual)" is probably misfiled — Mode A belongs in the caller.

### Agents in the generic core (`.claude/agents/`)

| Agent | Role |
|---|---|
| `planner` | Designs a detailed plan from a task description. |
| `critic` | Adversarial review of plans; must not see the planner's reasoning. |
| `consistency-checker` | Verifies a change varies one thing vs. its parent. |
| `implementer` | Writes / modifies non-trivial code; pairs with `code-reviewer`. |
| `code-reviewer` | Adversarial review of a diff, isolated from the implementer. |
| `reconciler` | Binary tie-breaker when a reviewer and its Codex twin disagree. |
| `retrospective` | Fresh-context review of session transcripts; proposes workflow improvements. |
| `workflow-improver` | Applies a requested change to the workflow surface (background, worktree-isolated). |
| `codex-critic` | Codex (OpenAI) twin of `critic` for ensemble review. |
| `codex-code-reviewer` | Codex twin of `code-reviewer` for ensemble review. |

### Skills in the generic core (`.claude/skills/`)

| Skill | Why a skill |
|---|---|
| `adversarial-planner` | Sub-orchestrator: planner → critic → revise loop. |
| `independent-reviewer` | Shared "principles of honest analysis" + an independent review pass. |
| `cleanup` | Fast, safe behavior-preserving code cleanup (lint/format, dead code). |
| `refactor` | Deeper structural refactoring (proposes changes for approval first). |
| `codebase-debugger` | Intent-first systematic debugging. |
| `deep-clean` | Comprehensive multi-pass code-quality audit. |

## Adversarial planning

Significant new work goes through `/adversarial-planner` (planner → critic →
revise → user approval) before implementation. Only trivial changes, re-runs,
and explicit user overrides skip it. The skill spawns the `planner` agent, then
the `critic` agent (optionally paired with its Codex twin for an ensemble), then
has the planner revise against the critique. The final plan is written to
`.claude/plans/issue-<N>.{md,html}` and handed off to the implementer **by
path** (never inline the body into a subagent prompt).

## Codex ensemble review (optional)

Adversarial review steps (`critic`, `code-reviewer`) can run a Claude agent and
its Codex (OpenAI) twin in parallel. PASS + PASS advances; FAIL + FAIL bounces;
PASS vs FAIL spawns the `reconciler` (fresh context, binding binary verdict).
This requires the Codex plugin and `scripts/codex_task.py`. If you don't use
Codex, the Claude agents run on their own — drop the `codex-*` agents and the
ensemble references and nothing else breaks.

## Auto-continuation policy

Multi-step orchestration auto-continues except at explicit gates (defined in
`.claude/workflow.yaml § gates`). Typical inline gates: empty task body,
ambiguous task kind, clarifier blocking questions, plan approval, and an
irreversible-merge prompt. Outside the documented gates, never ask "should I
continue" — state the assumption (`Assumption: ...`) and proceed. If you
genuinely need user input, post a `failure` marker, set `status:blocked`, and
exit. Enforced by `scripts/workflow_lint.py --check-asks`: every
`AskUserQuestion` mention in an agent or skill file must be anchored to a
documented gate (a `<!-- gate: <key> -->` comment that resolves in
`workflow.yaml`) or marked `<!-- example: anti-pattern -->`.

## Workflow-fix-on-bug protocol

When an agent hits a bug caused by a gap in the **workflow surface itself**
(`.claude/agents/*.md`, `.claude/skills/**/SKILL.md`, `.claude/rules/*.md`,
`.claude/workflow.yaml`, `CLAUDE.md`, or the workflow-helper scripts) — NOT an
application-specific bug — it emits a `<!-- workflow-fix-candidate v1 -->` block
in its return text instead of fixing it inline. The orchestrator then spawns
`workflow-improver` in the background (worktree-isolated) to apply the fix,
while the current task continues uninterrupted. Subagents never spawn
`workflow-improver` themselves (prevents recursion). Full protocol:
`.claude/rules/workflow-fix-on-bug.md`.

## Tooling

- **Lint the workflow config + cross-references:** `uv run python
  scripts/workflow_lint.py` (schema), `--check-references`, `--check-asks`.
- **Verify a task body against the write-up spec:** `uv run python
  scripts/verify_task_body.py --issue <N>`.
- **Audit the registry vs. the filesystem:** `uv run python scripts/task.py
  audit`.
- **Reap stale auto-generated worktrees:** `uv run python
  scripts/worktree_audit.py` (dry-run by default; `--apply` acts).
- **Spawn parallel Claude Code sessions (PM + per-task):** `scripts/spawn_session.py`
  (requires the Happy daemon; optional).

Run the test suite with `uv run pytest` (or `python -m pytest`). All workflow
tests live under `tests/`.

## Code Style

- **Plan handoff:** pass the PATH to `.claude/plans/issue-<N>.md`, never the
  body. Subagents read the file.
- **Lint:** `uv run ruff check . && uv run ruff format .` (line-length 100,
  py311).
- **Packages:** `uv` (not pip/conda) is assumed in the docs; adapt to your tool.
- **Reproducibility metadata** (git commit hash, env versions, timestamps) in
  any result artifacts.

## What was intentionally left out

This is the generic core. The source project's experiment-specific machinery —
GPU-pod lifecycle (`pod.py`), eval pipelines, the clean-result write-up
discipline, artifact-upload policy, and the end-to-end `/issue` + `/pm`
orchestrators — lives under `examples/research-ml/` as a reference. Copy what
you need from there and adapt it to your domain. See `README.md` and
`examples/research-ml/README.md`.
