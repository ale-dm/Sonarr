# Cómo trabajamos en Sonarr (fork)

Esto es para nuestro fork, `ale-dm/Sonarr`. Para el proyecto original vale su propio [`CONTRIBUTING.md`](../CONTRIBUTING.md).

## Ramas

- **`develop`** y **`main`**: copias del original. No llevan nada nuestro.
- **`developer`**: nuestra rama de trabajo. Todo entra por PR.
- **`feature/`, `fix/`, `docs/`, `chore/`**: una rama por cada cosa, desde `developer`.

Para traer lo nuevo del original: rama `chore/upstream-AAAA-MM-DD`, `git merge upstream/develop` y PR a `developer` con merge commit.

## Commits y pull requests

- [Conventional Commits](https://www.conventionalcommits.org/es/) en español: `feat(series): descripción (#12)`.
- La PR va a `developer` de **nuestro** fork (`gh pr create -R ale-dm/Sonarr --base developer`), con squash. Di qué cambia, por qué y cómo se ha probado.
- Cambia lo mínimo del original: cuanto más se toque, más cuesta ponerse al día.
- Anota el cambio en [`CHANGELOG.md`](CHANGELOG.md).

## Pruebas

Web: `nice -n 19 yarn typecheck` y `nice -n 19 yarn lint`. Servidor: necesita el SDK de .NET 10, que **no está instalado en este servidor**; dilo y no lo des por comprobado.

## Trabajar con agentes

Las instrucciones están en [`AGENTS.md`](../AGENTS.md). Órdenes: `/tarea`, `/fallo`, `/idea` y `/probar`.
