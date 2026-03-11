# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Donut CLI is an AI-powered crypto trading terminal (TypeScript/Node.js). It uses Bun as the package manager and has no Docker/database dependencies for development. All backend services are external and optional; the CLI degrades gracefully without them.

### Running the project

Standard commands are documented in the root `CLAUDE.md` and `README.md`. Key commands:

- **Install deps:** `bun install`
- **Build:** `bun run build` (compiles TypeScript to `dist/`)
- **Lint (type check):** `bun run lint` (runs `tsc --noEmit`)
- **Tests:** `bun test` (runs `node --experimental-vm-modules node_modules/jest/bin/jest.js`)
- **Run CLI:** `node dist/index.js <command>` (e.g. `demo tour`, `demo strategies`, `demo trades`, `--help`)

### Non-obvious caveats

- **Bun must be on PATH:** Bun is installed to `~/.bun/bin`. If shell sessions don't pick it up automatically, run `export PATH="$HOME/.bun/bin:$PATH"`.
- **Demo mode requires no API keys:** Use `node dist/index.js demo trades` or `node dist/index.js demo strategies` to verify the app works without any secrets.
- **Pre-existing test failures:** The `errors.test.ts` file has 5 failing tests where `jest.fn()` is used without import — this is a known ESM issue in the codebase (Jest globals aren't available in ESM mode). The `commands.test.ts` suite passes fully.
- **The demo commands start an MCP server** after printing output, which hangs the process. Use `timeout` or pipe through `head` if you need non-blocking execution from the demo commands.
- **`ANTHROPIC_API_KEY` is required** for AI features (`chat`, `strategy build`, etc.) but not for demo mode or tests.
