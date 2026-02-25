# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Donut CLI is a TypeScript CLI application (AI-powered crypto trading terminal). It is a single-service project — no Docker, databases, or external backends are required for development. See `CLAUDE.md` for architecture details.

### Quick reference

| Task | Command |
|------|---------|
| Install deps | `bun install` |
| Build | `bun run build` |
| Lint (type-check) | `bun run lint` |
| Tests | `bun test` |
| Dev mode (ts-node) | `bun run dev` |
| Run built CLI | `node dist/index.js` |

All commands are defined in `package.json` scripts. See `CLAUDE.md` for full CLI command reference.

### Non-obvious caveats

- **Bun must be on PATH.** The VM update script installs bun to `~/.bun/bin`. Ensure `PATH` includes it: `export BUN_INSTALL="$HOME/.bun" && export PATH="$BUN_INSTALL/bin:$PATH"`. This is already added to `~/.bashrc`.
- **Demo commands hang after output.** All `node dist/index.js demo *` subcommands start a background MCP server that keeps the process alive. Use `timeout 10 node dist/index.js demo <subcommand>` or Ctrl+C after output appears. This is expected, not a bug.
- **No `ANTHROPIC_API_KEY` needed for demo/tests.** Demo mode (`donut demo tour`, `donut demo backtest`, etc.) and all Jest tests work without any API key. The key is only needed for `chat`, `strategy`, and live trading features.
- **ESM modules.** The project uses `"type": "module"`. Jest requires `--experimental-vm-modules` flag, which is already configured in the `test` npm script.
- **`package-lock.json` and `bun.lock` both exist.** Use bun (preferred) for installs. If bun is unavailable, `npm install` also works.
