# examples/research-ml — reference instantiation

This directory holds the **complete, opinionated ML-research instantiation**
that the generic workflow at the repo root was extracted from. It is here as a
**reference to read and copy from**, not as part of the generic core. It is
**not linted, not tested, and not wired into the top-level `.claude/`.**

## What's here

- `skills/issue/` — the end-to-end orchestrator: `clarify → adversarial-planner
  → approval → worktree + dispatch specialist → preflight → run → analyze →
  write-up → review → complete`. The single richest example of how the generic
  agents and skills compose into a full pipeline. Includes its support files
  (`markers.md`, `clarifier.md`, `failure_patterns.md`, `templates/`).
- `skills/pm/` — a "PM session" skill that boots a research-PM persona and
  spawns per-task Claude Code sessions.
- `agents/research-pm.md` — the PM persona used by the `/pm` skill.

## Why it's quarantined

These files are deeply shaped by the source domain and **reference helper
scripts and agents that do not ship in the generic core**, including:

- GPU-pod lifecycle: `scripts/pod.py`, `scripts/pod_watch.py`,
  `scripts/runpod_api.py`
- artifact upload / verification: `scripts/verify_uploads.py`
- living-docs updates: `scripts/living_docs.py`
- step/marker helpers: `scripts/post_step_completed.py`,
  `scripts/failure_classifier.py`
- experiment-specific agents: `analyzer`, `experimenter`,
  `experiment-implementer`, `upload-verifier`, `interpretation-critic`,
  `clean-result-critic`, `follow-up-proposer`, and their Codex twins

None of those are bundled here. So the orchestrator below will not run as-is —
treat it as a worked example of the *shape* of a real pipeline.

## How to adapt it

1. Decide which lifecycle steps your domain needs (most projects don't need GPU
   pods or HF/WandB uploads).
2. Copy `skills/issue/` into the top-level `.claude/skills/issue/` and strip the
   steps you don't need.
3. Re-point or remove references to the helper scripts above; bring over only
   the ones that make sense (e.g. a `failure_classifier`-style helper is
   generic; `pod.py` is not).
4. Bring over only the specialist agents your steps actually dispatch.
5. Run `scripts/workflow_lint.py` after — it will flag any dead script
   references so you don't ship a latent `CalledProcessError`.
