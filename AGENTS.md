# Codea

El asistente de programación de Alia: extensión de VS Code (`packages/vscode`, paquete
`alia-codea`, publicada como `oxy.alia-codea`) y CLI de terminal (`packages/cli`,
`@alia-codea/cli`). Monorepo de bun workspaces; la webview de la extensión es el workspace
`packages/vscode/webview-ui`. Habla con Alia por la API de Gemies (`/v1/chat/completions`) mediante
`@gemies/server` publicado en npm, con inicio de sesión de Oxy. `codea connect` (agentes externos)
no inicia sesión en nada: lo autoriza el código de emparejamiento y luego la credencial propia del
agente ([Gemies ADR 0038](https://github.com/OxyHQ/Gemies/blob/main/docs/adr/0038-external-agents-connect-with-their-own-credential.md)). Después instala el
daemon como servicio de usuario (systemd `--user`, LaunchAgent, tarea programada de Windows) para que el
agente siga conectado sin nadie: `external/service.ts`.

## Comandos

| Command | Does |
|---|---|
| `bun run lint` | Read-only style and lint checks. |
| `bun run format` | Writes formatting. |
| `bun run typecheck` | Type checks. |
| `bun run test` | Tests. |
| `bun run check` | What CI runs: lint, typecheck and test together, never modifying files. |

```bash
bun install
bun run lint:fix         # Biome con --write
bun run build
bun run package:vscode   # genera el VSIX (no publica)
```

Los tests son vitest por paquete; nunca `bun test` a pelo.

## Reglas

- **No cambies ids de publicación ni versiones por tu cuenta.** Extensión `oxy.alia-codea`
  (nombre `alia-codea`, `private: true`: se publica en el Marketplace a mano) y npm
  `@alia-codea/cli`. Un bump de versión mergeado a `main` publica el CLI vía
  `release-packages.yml` (OIDC, workflow compartido de Oxy) cuando CI pasó en ese commit —
  `~/Oxy/docs/npm-releases.md`.
- `@gemies/server` es una dependencia npm con versión fijada, no un workspace: súbela
  cuando la API de Gemies cambie el contrato del stream.
- Lo first-party nunca pide permisos a las personas: esta app actúa por una persona con
  `actingFor` sobre lo que declara el registro first-party de oxy (oxy ADR 0066); permisos,
  scopes y consentimiento son solo para terceros.
- Biome formatea y lintea (`~/Oxy/docs/lint-and-format.md`). `bun.lock` va en el mismo commit
  que el `package.json` que lo cambia.
- La documentación propia de cada paquete vive en su carpeta (`README.md`, `FEATURES.md`,
  `CHANGELOG.md`).
