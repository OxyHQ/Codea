# Codea

> **The Codea coding assistant was retired on 2027-01-01.**
> **Codea Studio, the code editor, remains unaffected.**

Codea was Alia's coding assistant, in two surfaces: a VS Code extension (`oxy.alia-codea`) and a
terminal CLI (`@alia-codea/cli`). Both were retired together, and their source was removed from this
repository. It no longer contains, builds, tests or releases either of them.

- **Codea Studio is not part of this retirement.** The editor stays, and nothing in this
  repository was needed to build it.
- **History is preserved.** The last commit that still contains the assistant is
  [`99fb804`](https://github.com/OxyHQ/Codea/commit/99fb804c5f254258f6a144d98b03524c1b60ada0).
  Everything that was removed can be restored from it, or by reverting the retirement commit.
- **Published releases were not touched.** This change does not unpublish or deprecate anything on
  any package registry or marketplace.

## Development

This repository now only holds the shared developer tooling: the pre-push hook and the Biome
configuration.

```bash
bun install
bun run check   # what CI runs: lint and test
```

## License

MIT — see [LICENSE](LICENSE).
