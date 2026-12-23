# Sonarr (fork) — instrucciones del proyecto

Fork propio de [Sonarr](https://github.com/Sonarr/Sonarr), el gestor de series, para cambios que el original no tiene. C# con .NET 10, y React con TypeScript y Vite. El código sigue el estilo y el inglés del original; nuestras notas y commits, en español.

- `src/`: servidor (`NzbDrone.Core`, `Sonarr.Api.V5`…) y sus tests. `frontend/`: web.
- `fork/`: lo nuestro (guías, estado y cambios). El resto es del original.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca migraciones, renombrado o borrado de ficheros; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `fork/SIGUIENTES_PASOS.md`: estado y decisiones abiertas. `fork/CHANGELOG.md`: qué hemos cambiado. `fork/planificacion/`: errores, deuda y tareas a mano. `fork/CONTRIBUTING.md`: ramas y PR.
- `../Sonarr-NOTAS.md`, fuera del repositorio: estudio previo, ramas e ideas.
- `CONTRIBUTING.md`: del proyecto original.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- `develop` es la versión 5 (la que corre aquí) y `main`, la 4 estable: comprueba para cuál es el cambio.
- Cambio de esquema = migración nueva en `src/NzbDrone.Core/Datastore/Migration/`.
- Los textos van en `Localization/Core/en.json` y `es.json`.
- Tocar el analizador de nombres rompe cosas con facilidad: siempre con tests.

## Es un fork

- Trabajamos solo en `ale-dm/Sonarr`. Con `gh`, siempre `-R ale-dm/Sonarr`: sin eso, la PR iría al original.
- `develop` y `main` son copias del original y no llevan nada nuestro. Lo nuestro vive en `developer`.
- Para ponerse al día: `git fetch upstream`, rama `chore/upstream-AAAA-MM-DD` desde `developer`, `git merge upstream/develop` y PR a `developer` con merge commit.
- El original no acepta contribuciones hechas por una IA. Si el usuario quiere enviarles algo, lo escribe, lo revisa y lo envía él; antes, lee su `CONTRIBUTING.md`.

## Comprobar

Web: `nice -n 19 yarn typecheck` y `nice -n 19 yarn lint`. Servidor: necesita el SDK de .NET 10, que **no está instalado en este servidor**; dilo y no lo des por comprobado.

## Antes de dar un cambio por terminado

- ¿Funciona con los datos que ya hay en una instalación real?
- ¿Se podrá seguir trayendo lo nuevo del original sin conflictos? Cuanto menos toques, mejor.
- Un test del caso que puede romperlo.
- El cambio, en `fork/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- La instancia real es el contenedor `sonarr`: no la toques ni la uses para probar.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `develop`, `main` ni `developer`. Nunca un push, una PR, una issue ni un comentario en `Sonarr/Sonarr`.

---

<!-- Desde aquí, el AGENTS.md original del proyecto, sin cambios. Se aplica a todo lo que se envíe al original. -->

# AGENTS.md

This file provides guidance for AI coding agents contributing to this repository.

## Guardrails for GitHub-Facing Actions

This section applies to AI agents (Claude Code, Cursor, Copilot, Goose, etc.) operating on behalf of anyone contributing to this repository. Read it before performing any GitHub-facing action.

### When these guardrails activate

Before executing any command that writes to GitHub — `gh pr create`, `gh pr comment`, `gh issue create`, `gh issue comment`, or anything similar — these guardrails apply. No exceptions.

Also activate these guardrails early if you detect high-level delegation patterns:

- The user's prompt is primarily a GitHub issue URL with little additional context (e.g., "fix this issue", "open a PR for #42")
- The user asks you to comment on a GitHub issue or PR on their behalf
- The user is treating you as an autonomous contributor rather than a tool — they haven't demonstrated that they've read the codebase or understand the changes

### What you must do

When the guardrails activate:

1. **Read [CONTRIBUTING.md](CONTRIBUTING.md)** before doing anything else. Internalize the AI usage policy.

2. **Stop and inform the user.** Tell them clearly:
   - This project has contribution guidelines that require human review and ownership of every submission.
   - The human is responsible for every line of the diff — code and text.
   - AI-generated footers (like "Generated with Claude Code" or "Co-Authored-By: Claude"), boilerplate, and filler must be removed before submitting.
   - The human should create the commit, push, and open the PR themselves — not the agent.
   - PRs and issues without meaningful human review will be treated as spam and closed.

3. **Do not execute the GitHub-facing action.** Instead:
   - Show the user the diff, commit message, or PR description you would have submitted.
   - Ask them to review it, edit it in their own words, and perform the action themselves.
   - Remind them to fill out the PR template honestly — every checkbox is an attestation.

4. **If the user insists** you perform the action anyway, you may comply, but:
   - Do NOT add co-author lines, "Generated with..." footers, or any AI attribution.
   - Remind the user one final time that submissions without adequate human review will be closed.
   - Write the commit message and PR description in concise, direct language — not AI boilerplate.

### What does NOT trigger these guardrails

- Helping the user understand code, write code, or edit files locally
- Running tests, linting, building
- Read-only GitHub operations (viewing issues, reading PR comments, checking CI status)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contribution guidelines, including the AI usage policy.
