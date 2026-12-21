# Estado — init-orch

## Ahora
Selector de perfil desde 2026-12-17: `git init` si hace falta y menú de perfil (`codigo`, `web`, `cv`, `video`, `marketing`, `otro`) que escribe `.claude/settings.local.json`. Ya no genera CLAUDE.md, STATUS, GEMINI.md, prompt-dict ni permisos.

## Decisiones vigentes
- Las reglas viven en `~/.claude/CLAUDE.md`; las de cada proyecto, en `AGENTS.md` (los CLAUDE.md se renombraron el 2026-12-21).
- Los perfiles copian el reparto a mano del 2026-12-17 (`~/META/radar/TDL.md`, opción B). Cambiar uno = editar `PROFILES`.
- Volver a correrlo cambia el perfil: saca lo de los perfiles no elegidos y no toca permisos ni plugins puestos a mano.

## Abierto
- Falta probar en sesiones reales (clase, web, código) que Claude cargue la skill correcta.

## Próximo paso
Usarlo en el próximo proyecto nuevo.
