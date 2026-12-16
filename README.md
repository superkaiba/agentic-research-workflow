# agentic-research-workflow

A **file-based, multi-agent task workflow for driving projects with Claude
Code**. It gives you:

- A **task state machine** (`scripts/task.py` + `agentic_workflow.task_workflow`)
  where every task is a folder under `tasks/<status>/<N>/`, every mutation is a
  single git commit, and the single writer holds a file lock. No database, no
  server, no API token.
- An **adversarial planning loop** (`/adversarial-planner`: planner → critic →
  revise → approve).
- A roster of **specialist agents** (planner, critic, implementer,
  code-reviewer, reconciler, consistency-checker, retrospective,
  workflow-improver) with fresh, isolated contexts.
- An optional **Codex (OpenAI) ensemble** for adversarial review steps, with a
  reconciler as tie-breaker.
- Machine-checkable **gates, halt-criteria, and markers**
  (`.claude/workflow.yaml`) plus linters that keep the docs and the config in
  sync (`scripts/workflow_lint.py`, `scripts/verify_task_body.py`).

It was extracted and genericized from a real ML-research project's workflow.
The **generic core** is the top level; a complete, opinionated **example
instantiation** lives under `examples/research-ml/`.

## Why this exists

Running real work through Claude Code at scale needs more than a chat window:
you want durable task state you can resume, a plan that survived an adversarial
critic before you spent compute on it, code that an independent reviewer
checked, and gates that stop the agent from asking you the same question twice
or barreling past a decision that is actually yours. This repo is that
scaffolding, as plain files and small Python scripts you can read in an
afternoon.

## Layout

```
.claude/
  agents/            # generic specialist agents (planner, critic, reviewer, ...)
  skills/            # generic skills (adversarial-planner, cleanup, refactor, ...)
  rules/             # agents-vs-skills, workflow-fix-on-bug
  workflow.yaml      # statuses, gates, halt-criteria, markers, ensemble config
src/agentic_workflow/
  task_workflow.py   # the task state machine (stdlib + pyyaml)
  workflow.py        # pydantic schema + loader for workflow.yaml
scripts/
  task.py            # the CLI / single writer for task state
  workflow_lint.py   # schema + cross-reference + AskUserQuestion-gate linter
  verify_task_body.py# write-up / deliverable-body verifier
  codex_task.py      # dispatch a Codex (OpenAI) twin reviewer
  gh_project.py      # optional GitHub Projects mirror
  spawn_session.py   # optional: spawn parallel Claude Code sessions (Happy)
  poll_pipeline.py   # orchestrator polling helpers
  worktree_audit.py  # reap stale auto-generated worktrees
  audit_clean_results_body_discipline.py
tasks/               # task state lives here (starts empty)
tests/               # workflow test suite (211 tests)
examples/
  research-ml/       # the full ML-research instantiation (reference only)
CLAUDE.md            # the operating manual the agents read
```

## Quick start

```bash
# 1. install (uv recommended; deps are just pydantic + pyyaml, + pytest/ruff for dev)
uv sync --extra dev          # or: pip install -e ".[dev]"

# 2. the engine requires a git repo on `main` with a tasks/ dir and a git identity
git config user.name "You" && git config user.email "you@example.com"

# 3. create and drive a task
uv run python scripts/task.py new --kind experiment --title "First task" --goal "Prove the engine works"
uv run python scripts/task.py list-by-status
uv run python scripts/task.py post-marker 1 progress --note "did a thing"
uv run python scripts/task.py set-status 1 planning
uv run python scripts/task.py view 1

# 4. lint the workflow config and run the tests
uv run python scripts/workflow_lint.py
uv run pytest
```

Each `task.py` write makes one git commit, so your task history IS your git
history.

### Using it inside Claude Code

Open Claude Code in the repo. The agents in `.claude/agents/` and the skills in
`.claude/skills/` are available immediately. `CLAUDE.md` is the operating manual
the model reads on every session. Typical flow for a new piece of work:

1. Create a task: `task.py new --kind experiment --title "..." --goal "..."`.
2. Plan it adversarially: `/adversarial-planner` (or build your own `/issue`-style
   orchestrator from the example).
3. Approve the plan, implement with the `implementer` agent, review with
   `code-reviewer` (optionally + the Codex twin), and advance the status.

## The Codex ensemble is optional

The `codex-*` agents and `scripts/codex_task.py` add a second, independent
(OpenAI Codex) reviewer to the `critic` and `code-reviewer` steps, with the
`reconciler` agent breaking ties. They require the Codex plugin. If you don't
want them, delete the `codex-*` agents and ignore the ensemble references — the
Claude agents run fine on their own.

## `examples/research-ml/`

The source project was an ML-research codebase. Its end-to-end orchestrator
(`/issue`), PM session skill (`/pm`), and PM persona (`research-pm`) are
preserved under `examples/research-ml/` **as reference, not as part of the
generic core**. They are deeply shaped by that domain — GPU-pod provisioning,
training/eval pipelines, Hugging Face / Weights & Biases artifact uploads, and a
strict "clean-result" experiment write-up spec — and they reference helper
scripts (`pod.py`, `verify_uploads.py`, ...) that ship only in the source
project. Read them to see how the generic pieces compose into a full pipeline,
and copy/adapt what fits your domain. They are not linted or tested here.

## What was genericized / removed

- The Python package was renamed `explore_persona_space` → `agentic_workflow`.
- Project name, dashboard URL, GitHub/Hugging Face namespaces, and personal
  identifiers were replaced with placeholders (`your-project`, `your-org`,
  `your-hf-namespace`, `your-dashboard.example.com`, `your-username`).
- The ML-experiment orchestrator, GPU-pod management, eval/upload helpers, and
  the legacy body-migration feature were removed from the core (the orchestrator
  is preserved under `examples/research-ml/`).
- Agent and skill prose still contains some ML-flavored *illustrative examples*
  (e.g. "persona", "LoRA", "eval suite"). These are illustrations, not couplings
  — adapt them to your domain as you go. There are no secrets, tokens, or host
  IPs anywhere in the repo.

## Status

Engine + scripts + generic agents are functional and tested: `211 passed`,
`workflow_lint` green on schema / `--check-references` / `--check-asks`. The
generic-core agent/skill prose is genericized at the structural and identifier
level; deeper per-file prose polish (replacing the remaining ML examples) is a
good follow-up.
