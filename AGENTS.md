# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

Donut CLI is an AI-powered crypto trading terminal (Node.js/TypeScript CLI). It uses the Claude Agent SDK for multi-agent orchestration. See `CLAUDE.md` for architecture details and `README.md` for usage.

### Runtime

- **Node.js 22+** and **Bun** are the runtime/package manager. Bun is installed at `~/.bun/bin/bun`.
- Source `~/.bashrc` if `bun` is not on PATH (it adds `~/.bun/bin` to PATH).

### Key commands

All commands are documented in `CLAUDE.md` and `package.json` scripts. Quick reference:

| Task | Command |
|------|---------|
| Install deps | `bun install` |
| Lint (type check) | `bun run lint` |
| Test | `bun test` |
| Build | `bun run build` |
| Dev mode | `bun run dev` |
| Demo (no API key) | `node dist/index.js demo tour` |
| AI chat (needs key) | `node dist/index.js chat` |

### Gotchas

- **Demo commands stay running**: `demo strategies`, `demo trades`, `demo runs`, `demo backtest` display output then start an MCP server that keeps the process alive. Use `timeout` or send SIGTERM after output is collected.
- **ESM project**: The project uses `"type": "module"` in `package.json`. Jest requires `--experimental-vm-modules` (already configured in the `test` script).
- **ANTHROPIC_API_KEY**: Required for AI features (`chat`, `strategy build`, etc.) but not for demo mode or tests. If not set, the CLI gracefully degrades.
- **All backends are optional**: No Docker, PostgreSQL, or external services are required for basic dev work (lint, test, build, demo).
- **`.env` file**: Copy from `.env.example`. Only `ANTHROPIC_API_KEY` is needed for full AI features.
