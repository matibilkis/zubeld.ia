# init-orch

Claude Code repository initializer (single-agent desde 2026-12-05; Codex
discontinuado). Run it in a Git repository to create the initial project context.

## What it generates

- `CLAUDE.md` — el único archivo de instrucciones: contexto, bloque `shared-ai:v2` (estado y memoria del proyecto), modelo esperado, comandos. No se genera `AGENTS.md`: bajo `/home/mbilkis` Claude Code no lo lee solo (hay un `~/CLAUDE.md` arriba).
- Repo con `AGENTS.md` de upstream y sin `CLAUDE.md`: se crea un `CLAUDE.md` que lo importa (`@AGENTS.md`) y no se toca el original.
- `.ai/STATUS.md` — estado corto; lo cerrado va después a `STATUS-history.md`
- `GEMINI.md`, `prompt-dict.md`
- `.gitignore` entries for `.claude/settings.local.json` and `.gemini/settings.json`
- Permissions (only inside sbx, or with `--force`): Claude `bypassPermissions` + allow
  list, merged into `.claude/settings*.json`. Existing `deny` rules are kept.

## Install

```bash
git clone <repo-url> "$HOME/.local/share/init-orch"
chmod +x "$HOME/.local/share/init-orch/init-orch"
ln -sf "$HOME/.local/share/init-orch/init-orch" "$HOME/.local/bin/init-orch"
```

## Use

```bash
cd your-repo
init-orch
```

If project instructions already exist (`CLAUDE.md`, `AGENTS.md`, `prompt-dict.md`,
agents, skills, or commands), they are preserved.

Permissions are only elevated inside an sbx sandbox (`IS_SANDBOX=1`) or with
`--force`. `bypassPermissions` lets Claude modify files outside the repository;
on the bare host, prefer the default mode.

## What to do next

Do not run `/init` in Claude Code after init-orch — it would overwrite `CLAUDE.md` and lose the rules and response style structure. Instead:

1. Paste the **"Generate Cursor core.mdc"** prompt from `prompt-dict.md` into Claude or Cursor to generate `.cursor/rules/core.mdc`.
2. Paste the **"Audit CLAUDE.md against the actual repo"** prompt — Claude reads your codebase and proposes improvements to `CLAUDE.md` without losing its structure. This replaces what `/init` would have done.

After your first real session, use the calibration prompts to tighten `CLAUDE.md`. As the project grows, use the extension prompts to add path-scoped rules and MCP servers.

## MCP servers

Browse [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (86k stars) for tools to add. Wire them via Claude Code's `/mcp` command or directly in settings.
