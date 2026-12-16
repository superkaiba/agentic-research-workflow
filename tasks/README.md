# tasks/

This directory IS the queue. Every task is a folder whose **parent directory
name is its status**:

```
tasks/
  REGISTRY.json          # id -> current folder path + tiny summary (managed by task.py)
  <status>/<id>/
    body.md              # YAML frontmatter + markdown body
    events.jsonl         # append-only progress markers
    comments.jsonl       # review comments + replies
    plans/v{N}.md        # plan revisions; plan.md symlinks the latest
    artifacts/           # figures, html, drafts
    original-body.md     # snapshot taken before a clean-result promotion
```

Statuses are defined in `.claude/workflow.yaml § statuses`. Never edit these
files by hand — every read/write goes through `scripts/task.py`, which holds a
`flock` and makes one git commit per mutation. `REGISTRY.json` is a denormalized
cache; if it ever drifts from the filesystem, run `task.py audit`.

This directory starts empty (just `REGISTRY.json`). Create your first task with:

```bash
uv run python scripts/task.py new --kind experiment --title "..." --goal "..."
```
