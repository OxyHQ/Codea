# Codea

El asistente de programación Codea (la extensión de VS Code `oxy.alia-codea` y el CLI
`@alia-codea/cli`) se retiró el 2027-01-01 y su código se quitó de este repositorio. Codea Studio,
el editor, no forma parte de ese retiro. El último commit que aún contiene el asistente es
`99fb804`; revertir el commit de retiro lo restaura.

Este repositorio solo conserva la licencia, el historial y las herramientas de desarrollo (hook de
pre-push y configuración de Biome). No hay paquetes que compilar, probar ni publicar.

## Comandos

| Command | Does |
|---|---|
| `bun run lint` | Read-only style and lint checks. |
| `bun run format` | Writes formatting. |
| `bun run test` | Tests (the pre-push hook fixtures). |
| `bun run check` | What CI runs: lint and test together, never modifying files. |

```bash
bun install
bun run lint:fix         # Biome con --write
```

Los tests no son `bun test` a pelo: `bun run test`.

## Reglas

- **No añadas paquetes ni workflows de publicación** sin una decisión explícita: el retiro no
  deja nada que publicar, y `@alia-codea/cli` y `oxy.alia-codea` no se republican.
- Biome formatea y lintea (`~/Oxy/docs/lint-and-format.md`). `bun.lock` va en el mismo commit
  que el `package.json` que lo cambia.
