# Adapter Matrix & Marker Preservation

Only create or update adapters for harnesses **discovered in the repo**, **actively joining in JOIN Mode**, or **explicitly requested by the user**.

| Agent Harness | Native Entrypoint | Thin Adapter Pattern | Keep Native (Do Not Move to `AGENTS.md`) |
| --- | --- | --- | --- |
| **Codex / Amp** | `AGENTS.md` | Reads `AGENTS.md` natively; no extra adapter file needed. | `AGENTS.override.md` or Codex-specific workflow notes |
| **Claude Code** | `CLAUDE.md` | **Always** put `@AGENTS.md` on line 1 (never assume native `AGENTS.md` loading) + short fallback note. | Hooks, subagents, slash commands, `.claude/settings.json` |
| **Antigravity / Gemini CLI** | `GEMINI.md` | Put `@AGENTS.md` on line 1 + short fallback note pointing to `AGENTS.md`. | Visual/review profiles, `.agents/rules/*.md` |
| **OpenCode** | `opencode.json` | Merge `"AGENTS.md"` into `"instructions"` array; preserve all other keys. | Provider/model/agent settings, MCP servers |
| **Cursor** | `.cursor/rules/agents-hub.mdc` | Thin pointer rule with `alwaysApply: true` referencing `AGENTS.md` and `.ai/STATE.md` (use `agents-hub.mdc` so `deef-skills` updates do not overwrite it). | Path-scoped globs and Cursor IDE rules |
| **Cline** | `.clinerules` or `.clinerules/agents-hub.md` | If `.clinerules` is a directory, write `.clinerules/agents-hub.md`; if a file (or absent), append bounded `<!-- multi-agent-hub:start/end -->` block. | Cline-specific workflow rules |
| **Windsurf** | `.windsurfrules` | Bounded `<!-- multi-agent-hub:start/end -->` pointer to `AGENTS.md` + `.ai/STATE.md`; preserve existing rules. | Windsurf-specific rules |
| **Roo Code** | `.roo/rules/agents-hub.md` | Thin pointer to `AGENTS.md` + `.ai/STATE.md` (distinct from `multi-agent-hub.md` installer file). | Roo mode/rule overrides |
| **Kilo Code** | `.kilocode/rules/agents-hub.md` | Thin pointer to `AGENTS.md` + `.ai/STATE.md` (distinct from `multi-agent-hub.md` installer file). | Kilo mode/rule overrides |
| **Aider** | `CONVENTIONS.md` | Bounded `<!-- multi-agent-hub:start/end -->` pointer to `AGENTS.md`; preserve existing conventions. | Aider-specific coding conventions |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Bounded `<!-- multi-agent-hub:start/end -->` pointer to `AGENTS.md`. | Copilot-specific review instructions |

## Standard Adapter Snippets

**Cursor (`.cursor/rules/agents-hub.mdc`):**
```markdown
---
description: Shared repository rules and single-checkout turn lock
globs:
alwaysApply: true
---

Read and follow `AGENTS.md` as the single source of truth for this repository.
Before editing any file, check `.ai/STATE.md` for the Single-Checkout write lock.
```

**Shared Rule Files (`.clinerules`, `.windsurfrules`, `CONVENTIONS.md`, `.github/copilot-instructions.md`):**
```markdown
<!-- multi-agent-hub:start -->
Read and follow `AGENTS.md` as the single source of truth for this repository.
Before editing any file, check `.ai/STATE.md` for the Single-Checkout write lock.
<!-- multi-agent-hub:end -->
```

**Directory Rule Files (`.clinerules/agents-hub.md`, `.roo/rules/agents-hub.md`, `.kilocode/rules/agents-hub.md`):**
```markdown
# Repository Hub

Read and follow `AGENTS.md` as the single source of truth for this repository.
Before editing any file, check `.ai/STATE.md` for the Single-Checkout write lock.
```

## Unknown Harness Fallback

If an agent harness is not listed above and cannot verify its own documented repo entrypoint, read `AGENTS.md` and `.ai/STATE.md` directly in-session without inventing new dotfiles.

## Preserving Existing Markers & Skills

- **Installer blocks (`deef-skills`):** Preserve `<!-- agent-skill-start: <id> -->` ... `<!-- agent-skill-end: <id> -->` blocks intact.
- **Setup blocks (`deef-setup-agent`):** Preserve `<!-- deef-setup-agent:start -->` ... `<!-- deef-setup-agent:end -->` blocks intact.
- **Hub coordination block:** Wrap `multi-agent-hub` rules in `AGENTS.md` and shared rule files with `<!-- multi-agent-hub:start -->` ... `<!-- multi-agent-hub:end -->` so reruns and joins are idempotent.
- **Shared skills:** Canonical skill directory is `.agents/skills/`. Do not delete or overwrite an existing `.claude/skills/` directory without explicit user approval.

## MCP Drift Handling

If `.mcp.json`, `opencode.json`, `mcp_config.json`, or `.codex/config.toml` define differing MCP servers, **report the drift** in Phase 2 instead of overwriting native MCP configs.
