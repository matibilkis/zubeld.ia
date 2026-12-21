# init-orch

Prepara un proyecto para Claude Code: `git init` si hace falta y el perfil de plugins del tipo de proyecto.
Desde 2026-12-17 no genera CLAUDE.md, STATUS ni permisos: las reglas viven en `~/.claude/CLAUDE.md`
y Claude crea `.ai/STATUS.md` cuando hay algo que guardar.

```bash
cd mi-proyecto
init-orch                    # menú con el perfil actual marcado; Enter lo conserva
init-orch --perfil codigo,marketing   # sin menú
```

Perfiles (`PROFILES` en `init-orch`): `codigo` (agent-skills, ponytail), `web` (impeccable + sus 3 hooks),
`cv` (career-ops), `video` (hyperframes), `marketing` (marketing-skills), `otro` (solo lo global).
Se escriben en `.claude/settings.local.json`. Volver a correrlo cambia el perfil: saca lo de los perfiles
no elegidos y no toca permisos ni plugins puestos a mano. Rige desde la próxima sesión.

Las instrucciones del proyecto van en `AGENTS.md` (Claude Code lo lee nativo desde 2026-12-21); init-orch no crea `CLAUDE.md`.
