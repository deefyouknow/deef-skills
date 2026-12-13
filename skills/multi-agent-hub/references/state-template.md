# Single-Checkout Lock & `.ai/STATE.md` Template

## Bounded `AGENTS.md` Section

Insert or update this block inside `AGENTS.md`:

```markdown
<!-- multi-agent-hub:start -->
## Multi-Agent Coordination (Single Checkout)
- Never create `git worktree` checkouts. All agents share this single checkout.
- Before editing ANY file, read `.ai/STATE.md`.
- **Write Lock:** Only ONE agent may write at a time. If `LOCK` is not `none` and not your agent name, stay strictly READ-ONLY (plan/review only).
- **Acquire:** Set `LOCK: <your-agent>`, `MODE: writing`, `UPDATED_AT: <ISO-8601>`, `BASE_COMMIT: <short-sha>`, and `SCOPE_PATHS` before editing.
- **Release:** Run project verify commands, update `Completed` and `Next Step` in `.ai/STATE.md`, and set `LOCK: none`, `MODE: idle`.
- **Stale Lock Recovery:** If `LOCK != none` and `UPDATED_AT` is older than 60 minutes (or the user confirms the previous agent crashed), inspect `git status --short` first and ask the user before touching another agent's uncommitted edits.
<!-- multi-agent-hub:end -->
```

## `.ai/STATE.md` Template

> `.ai/STATE.md` is a **turn-based advisory lock** (not an atomic OS mutex); run one writer agent at a time.

Keep `.ai/STATE.md` short (~15–25 lines). In Brownfield repos with `HANDOFF.md` or `docs/*RESUME*.md`, link them via `HANDOFF_DOC:` instead of duplicating project history.

```markdown
# Multi-Agent Turn State (Ephemeral)

- LOCK: none
- MODE: idle
- UPDATED_AT: <YYYY-MM-DDTHH:MM:SSZ>
- BRANCH: <current-branch>
- BASE_COMMIT: <short-sha>
- HANDOFF_DOC: <path-to-HANDOFF.md-or-none>
- SCOPE_PATHS: <comma-separated-paths-or-none>

## Completed
- (none yet)

## Next Step
- (awaiting next task)

## Blockers / Untested
- (none)
```

## `.gitignore` Entries

Ensure these lines exist idempotently in `.gitignore`:

```gitignore
# Multi-agent ephemeral lock & migration backups
.ai/STATE.md
.ai/backup/
```
