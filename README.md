# init-orch

Claude + Codex repository initializer. Run it in a Git repository to create the
initial project context when needed and enable full access for both agents.

## What it generates

- `CLAUDE.md` — project context, commands, rules, and response style examples
- `.claude/settings.json` and `.claude/settings.local.json` — Claude full access
- `.codex/config.toml` — Codex full access with approval prompts disabled
- `.gitignore` entry for `.claude/settings.local.json`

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
agents, skills, or commands), they are preserved. Permission files are merged on
every run, so an existing repository is upgraded to full access too.

Full access means:

- Claude: `bypassPermissions`
- Codex: `danger-full-access` with `approval_policy = "never"`

These modes allow both tools to modify files outside the repository. Run
`init-orch` only in repositories where that host-wide access is intended.

## What to do next

Do not run `/init` in Claude Code after init-orch — it would overwrite `CLAUDE.md` and lose the rules and response style structure. Instead:

1. Paste the **"Generate Cursor core.mdc"** prompt from `prompt-dict.md` into Claude or Cursor to generate `.cursor/rules/core.mdc`.
2. Paste the **"Audit CLAUDE.md against the actual repo"** prompt — Claude reads your codebase and proposes improvements to `CLAUDE.md` without losing its structure. This replaces what `/init` would have done.

After your first real session, use the calibration prompts to tighten `CLAUDE.md`. As the project grows, use the extension prompts to add path-scoped rules and MCP servers.

## MCP servers

Browse [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (86k stars) for tools to add. Wire them via Claude Code's `/mcp` command or directly in settings.
