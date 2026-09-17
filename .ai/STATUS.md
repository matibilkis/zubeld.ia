# Estado compartido — init-orch

- Actualización: 2026-09-17, `init-orch` actualizado para full access de Claude y Codex.
- Estado del producto: operativo. En repos nuevos crea el contexto; en repos existentes preserva instrucciones y eleva/actualiza permisos de forma idempotente.
- Contexto: `/home/mbilkis/.local/share/init-orch/README.md`; memoria: `/home/mbilkis/.claude/projects/-home-mbilkis--local-share-init-orch/memory/MEMORY.md`.
- Decisión confirmada: ambos agentes comparten instrucciones, fuentes de memoria y estado; un único editor por entrega.
- Responsable de edición: libre. Último editor: Codex, sesión iniciada desde `/home/mbilkis/scripts`; no se detectó otra sesión activa sobre este proyecto.
- Última entrega: `init-orch` fusiona `.claude/settings*.json` con `bypassPermissions`, elimina `deny`, fusiona `.codex/config.toml` con `danger-full-access`/`never`, registra el repo mediante `init-codex --mode full-access` y conserva instrucciones existentes. El launcher instalado y `scripts/init-orch-safe` delegan a esta implementación única.
- Verificación: sintaxis Python/Bash; `git diff --check`; repos temporales nuevo y preexistente; doble ejecución idempotente; preservación de `CLAUDE.md`, `AGENTS.md`, `prompt-dict.md` y campos ajenos; `claude doctor` aceptó `bypassPermissions` sin errores de configuración.
- Referencia estable: entrega del 2026-09-17; `init-orch` SHA-256 `a0d1274a75f256c5105e267a703190dc49741020b9cbfd486c203c9290b9fb3f`.
- Próximo paso: usar `init-orch` en cada repositorio que deba quedar deliberadamente con acceso total.
