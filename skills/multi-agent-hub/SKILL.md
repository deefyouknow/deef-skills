---
name: multi-agent-hub
description: Set up, harmonize, or join a repo's AGENTS.md hub and .ai/STATE.md turn lock (repo-scoped, explicit invocation only).
---

# Multi-Agent Hub & Single-Checkout Bootstrapper

## Scope & Boundaries

- **Explicit invocation only:** Run this skill only when the user explicitly asks to set up, join, audit, or harmonize multi-agent configuration in a repository. Never trigger on ordinary implementation tasks.
- **Strictly repo-scoped:** Operate only inside the target repository root. Resolve symlinks before writing and refuse any write outside the repo root.
- **Never touch global configs:** Never create, edit, or delete `~/.claude`, `~/.gemini`, `~/.codex`, `~/.config/opencode`, or `~/.agents` unless the user explicitly asks for global changes in a separate request.
- **Single checkout only:** Never create `git worktree` clones or branches for parallel agents. Coordinate turns via `.ai/STATE.md`.
- **Do not self-apply:** Do not apply this setup to the `deef-skills` repository itself unless the user explicitly names it as the target.
- **No auto-commit/push:** Never run `git commit`, `git push`, or overwrite uncommitted user work.

## Core Principles

1. **Keep Agents Native:** Never force one agent to mimic another agent's internal prompt style, hooks, or tool harness.
2. **Standardize Only Boundaries:** Unify only (a) shared project rules (`AGENTS.md`), (b) shared skills (`.agents/skills/`), and (c) ephemeral turn lock (`.ai/STATE.md`).
3. **Preserve Existing Work:** Retain existing `<!-- agent-skill-start: ... -->`, `<!-- deef-setup-agent:start -->`, and user-authored sections verbatim unless resolving an approved conflict.
4. **Ask & Backup Before Mutating:** Never overwrite or delete existing agent files without user approval and a local backup.

## Phase 1: Read-Only Discovery Scan

Before modifying ANY file, scan the target repository and produce an inventory table of what exists:

- **Root / Subdir Rules:** `AGENTS.md`, `AGENTS.override.md`, `**/AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, `**/CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.cursor/rules/*`, `.clinerules`, `.clinerules/*`, `.windsurfrules`, `.roo/rules/*`, `.kilocode/rules/*`, `CONVENTIONS.md`, `.github/copilot-instructions.md`, `opencode.json`, `docs/DECISIONS.md`, `docs/agents/*`
- **Skill / Agent Dirs:** `.agents/skills/`, `.claude/skills/`, `.claude/settings.json`, `.opencode/`, `.codex/`, `.gemini/`, `.agent/`
- **MCP Configs:** `.mcp.json`, `opencode.json`, `mcp_config.json`, `.codex/config.toml`
- **Handoff & State:** `.ai/STATE.md`, `HANDOFF.md`, `docs/*RESUME*.md`, `.gitignore`
- **Project Stack & Verify Commands:** Detect from `package.json`, `pyproject.toml`, `Cargo.toml`, `project.py`, `Makefile`, etc.

Classify the repository into one of **three** modes:
- **JOIN (Hub Active):** `AGENTS.md` already contains `<!-- multi-agent-hub:start -->` ... `<!-- multi-agent-hub:end -->` (unless the user explicitly asks to re-audit or re-harmonize the entire repo).
- **GREENFIELD:** No existing agent rule files found.
- **BROWNFIELD:** Existing agent rule/skill/config files found without an active `multi-agent-hub` section.

## JOIN Mode (Onboard New / Returning Agent)

Read [adapter-matrix.md](references/adapter-matrix.md) and [state-template.md](references/state-template.md) first, then run these steps:

1. **Read Hub Core First (Read-Only):** Read `AGENTS.md`, any routed decisions/docs it points to, and `.ai/STATE.md` (plus `HANDOFF_DOC` if listed).
2. **Self-Inspect Harness & Adapter:** Identify which agent harness you are running (`Cline`, `Windsurf`, `Roo`, `Kilo`, `Aider`, `Cursor`, `Claude Code`, `Codex`, `OpenCode`, `Gemini/Antigravity`, `Copilot`, or other) and check `references/adapter-matrix.md` to see whether its own native entrypoint already points to `AGENTS.md`. Count as **wired** ONLY if it contains `@AGENTS.md`, `"AGENTS.md"` in `opencode.json["instructions"]`, an `agents-hub.*` rule file, or a `<!-- multi-agent-hub:start -->` block referencing `AGENTS.md` — do **NOT** count `<!-- agent-skill-start: multi-agent-hub -->` skill-loader blocks as hub wiring.
3. **Check Lock, `.gitignore` & Local `.ai/STATE.md`:**
   - If `.ai/STATE.md` is missing locally (normal after a fresh `git clone` because it is gitignored), verify `.gitignore` covers `.ai/STATE.md` and `.ai/backup/` and note that `.ai/STATE.md` should be recreated from `references/state-template.md` (`LOCK: none`, `MODE: idle`).
   - If `.ai/STATE.md` exists and `LOCK` is held by another agent (`LOCK != none` and not self), stay strictly **READ-ONLY** — do not write even your own adapter file until the lock is released or recovered via stale-lock rules.
4. **Choose Minimal Join Action:**
   - **Already wired (or reads `AGENTS.md` natively) & `.ai/STATE.md` present:** Zero file edits. Announce join status: confirm core rules loaded, report current `LOCK`/`MODE`, and proceed (or stay read-only if locked).
   - **Missing own adapter (e.g., first time using Cline in this repo) or missing local `.ai/STATE.md`:** Propose ONLY the minimal additive change (wire only your own thin adapter per `references/adapter-matrix.md` — preserving any existing content in that file with backup to `.ai/backup/<YYYYMMDD-HHMMSS>/` — and/or recreate missing `.ai/STATE.md`). Do NOT modify `AGENTS.md` or any other agent's files. Ask the user to confirm before writing; if your harness is unknown/unlisted, join in-session by following `AGENTS.md` directly without inventing a config filename.
5. **Verify Join:** Confirm your own adapter points to `AGENTS.md`, no other agent files changed, and report ready/read-only status under `.ai/STATE.md`.

## Phase 2: Propose Plan & Wait for Approval (GREENFIELD / BROWNFIELD)

Read [adapter-matrix.md](references/adapter-matrix.md) and [state-template.md](references/state-template.md) before drafting the plan.

### If GREENFIELD
Propose a minimal clean setup:
1. Create `AGENTS.md` (< 100 lines): stack, verified commands, core repo rules, and the bounded `<!-- multi-agent-hub:start/end -->` Single-Checkout Lock block.
2. Create thin native adapters **only** for harnesses discovered or explicitly requested by the user (always include `CLAUDE.md` with `@AGENTS.md` on line 1 if Claude Code is used — never assume Claude Code loads `AGENTS.md` natively).
3. Create `.ai/STATE.md` from `references/state-template.md` and add `.ai/STATE.md` and `.ai/backup/` to `.gitignore`.
4. Do **NOT** scaffold `.agents/skills/handoff/SKILL.md` (avoids colliding with global `handoff` skills); keep turn-handoff steps inside `AGENTS.md`.

### If BROWNFIELD
Present a **Harmonization Plan** showing:
1. **Discovery Table:** All found files, existing markers (`agent-skill-start`, `deef-setup-agent`), and existing handoff docs.
2. **Shared Core → Move/Keep in `AGENTS.md`:** Build/verify commands, architecture constraints, scale/asset rules, and the bounded Single-Checkout Lock block.
3. **Agent-Specific Overrides → Keep Native:** Thin adapters per `references/adapter-matrix.md` (preserving Claude hooks/subagents/slash commands, Gemini visual/review rules, OpenCode provider/model config, Codex overrides).
4. **Conflicts & MCP Drift:** List contradicting rules across files with ONE recommended resolution each; report MCP config drift without blindly overwriting.
5. **Backup Strategy:** Copy every modified original file to `.ai/backup/<YYYYMMDD-HHMMSS>/` before editing.

**STOP HERE and ask the user to confirm the plan (and resolve any conflicts) before writing any file.**

## Phase 3: Execute Harmonization (GREENFIELD / BROWNFIELD)

Once approved:
1. **Backup (Brownfield):** Copy modified original files into `.ai/backup/<YYYYMMDD-HHMMSS>/`.
2. **`.gitignore`:** Idempotently add `.ai/STATE.md` and `.ai/backup/`.
3. **`AGENTS.md`:** Insert or update only the bounded `<!-- multi-agent-hub:start -->` ... `<!-- multi-agent-hub:end -->` section from `references/state-template.md`, preserving all other content and markers. If markers are unmatched, duplicated, or nested, do NOT use greedy replacement — inspect ownership and report/resolve before editing.
4. **Thin Native Adapters:** Update/create only approved adapters per `references/adapter-matrix.md`. Keep `.ai/STATE.md` strictly ephemeral (link durable project docs via `HANDOFF_DOC:` instead of duplicating them).
5. **`.ai/STATE.md`:** Write initial state from `references/state-template.md` with `LOCK: none` and `MODE: idle`.

## Phase 4: Verify & Report

Run static and repo-local checks before reporting completion:
1. Validate JSON syntax on any touched JSON files (e.g. `opencode.json`).
2. Verify every path referenced in every created or modified adapter and state file exists inside the repo root.
3. Confirm `.gitignore` covers `.ai/STATE.md` and `.ai/backup/`, and `git status --short` shows zero writes outside the repo root.
4. Confirm preserved markers (`agent-skill-start`, `deef-setup-agent`) and Brownfield backups are intact.
5. Run the project's safe read-only verify command if one was detected.
6. Report changed files, checks run, and label harness loading as **statically configured** unless actually tested in each target agent CLI.
