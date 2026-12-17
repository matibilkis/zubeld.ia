# Estado compartido — init-orch

- Actualización: 2026-10-24, `init-orch` extendido para incluir Gemini CLI (full access: yolo mode + TRUST_FOLDER).
- Estado del producto: operativo. En repos nuevos crea el contexto; en repos existentes preserva instrucciones y eleva/actualiza permisos de forma idempotente.
- Contexto: `/home/mbilkis/.local/share/init-orch/README.md`; memoria: `/home/mbilkis/.claude/projects/-home-mbilkis--local-share-init-orch/memory/MEMORY.md`.
- Decisión confirmada: ambos agentes comparten instrucciones, fuentes de memoria y estado; un único editor por entrega.
- Responsable de edición: libre. Último editor: Codex, sesión iniciada desde `/home/mbilkis/scripts`; no se detectó otra sesión activa sobre este proyecto.
- Última entrega: `init-orch` fusiona `.claude/settings*.json` con `bypassPermissions`, elimina `deny`, fusiona `.codex/config.toml` con `danger-full-access`/`never`, crea `.gemini/settings.json` con `defaultApprovalMode: yolo`, agrega el repo a `~/.gemini/trustedFolders.json` como `TRUST_FOLDER`, registra el repo mediante `init-codex --mode full-access` y conserva instrucciones existentes. En repos nuevos también crea `GEMINI.md`. El launcher instalado y `scripts/init-orch-safe` delegan a esta implementación única.
- Verificación 2026-10-24: sintaxis Python OK; smoke test en `/home/mbilkis/scripts`; `.gemini/settings.json` escrito con `yolo`; entrada `TRUST_FOLDER` en `trustedFolders.json` confirmada.
- Próximo paso: usar `init-orch` en cada repositorio que deba quedar deliberadamente con acceso total.

- 2026-10-24 · Codex desde home toma exclusivamente auditoría/reparación de configuración Codex en repos registrados full-access; sin cambios en producto ni otras sesiones.

- Cierre Codex 2026-10-24: inicializador vigente ya genera danger-full-access/never; reparadas configuraciones locales faltantes de curriculums y qutsur por pedido actual, y allowlist de sinc-cultura alineada con su config full-access. acopio-planta ya no existe en la ruta registrada; no se recreó. TOML verificado. Respaldo en ~/backups/codex-repo-permissions-20261024. Sesión actual en home sigue workspace-write; configuración no sustituye overrides de sesiones abiertas. Edición liberada.

- Codex retoma edición puntual de grant_codex_full_access: smoke detectó acumulación de líneas vacías en ejecuciones repetidas; se corrige y reverifica idempotencia.

- Verificación final de permisos: smoke de grant_codex_full_access confirma upgrade a never/danger-full-access, preservación de model y tablas ajenas, e idempotencia exacta tras corregir separadores vacíos acumulados. Cambios actuales de Gemini preservados. Edición de init-orch liberada.

- 2026-12-04 · Claude: `init-orch` ya no otorga full-access incondicionalmente. Gatea con `IS_SANDBOX` (env var real que pone `sbx`): dentro de un sandbox sbx, igual que antes; en el host pelado, no toca permisos (solo scaffolding de CLAUDE.md/GEMINI.md/gitignore), salvo `--force` explícito. Motivación: alinear con el flujo nuevo de Matías (`claude-sbx` wrapper, sandbox por defecto vía terminal/agent-deck) — antes, cualquier invocación directa del binario `claude` (fuera del wrapper) en un repo bootstrapeado quedaba con bypassPermissions en el host real. Sintaxis verificada con `py_compile`; falta smoke test real (correr `init-orch` dentro de un sbx y confirmar que sigue dando full-access, y afuera confirmar que no lo da). Edición liberada.

- 2026-12-04 · Claude: `git_root()` ahora corre `git init` automáticamente si la carpeta no es un repo Git, en vez de abortar con "run this from inside a Git repository". Así `init-orch` queda como el único punto de bootstrap (ya no hace falta `git init` manual antes). Sintaxis verificada; falta smoke test en una carpeta nueva sin `.git`.
