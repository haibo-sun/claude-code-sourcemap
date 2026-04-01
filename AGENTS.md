# AGENTS.md

## Cursor Cloud specific instructions

This is a reconstructed CLI tool (`@anthropic-ai/claude-code` v2.1.88). It is a **single-process Node.js CLI** — no databases, Docker, or backend services are required.

### Prerequisites

- **Node.js >= 18** (pre-installed)
- **Bun** (installed at `~/.bun/bin/bun`; ensure `~/.bun/bin` is on `PATH`)

### Build & Run

All commands run from `/workspace/restored-src`:

```bash
bun run build.ts          # Builds dist/cli.js (~21 MB single ESM file)
node dist/cli.js --version  # Verify: "2.1.88 (Claude Code)"
node dist/cli.js --help     # Full CLI help
```

Non-interactive mode (requires a valid `ANTHROPIC_API_KEY`):
```bash
ANTHROPIC_API_KEY=<key> node dist/cli.js -p 'hello'
```

Interactive mode requires a real TTY terminal. Use `CLAUDE_CODE_FORCE_INTERACTIVE=1` to force interactive mode in non-TTY environments (e.g., IDE terminals).

### Dependency quirk: internal Anthropic SDKs

After `npm install`, three internal SDKs must be copied from the `node_modules_sourcemap/` backup into `node_modules/`:
```
bedrock-sdk, vertex-sdk, foundry-sdk
```
The update script handles this automatically. If you run `npm install` manually, you must re-copy them.

### Lint / Type-checking

- No ESLint config exists in this project.
- `npx tsc --noEmit` runs TypeScript type-checking but produces expected errors due to stub files and missing generated types. This is normal for the reconstructed codebase.
- The **build itself** (`bun run build.ts`) is the primary correctness check — Bun bundler resolves all imports and produces a working bundle.

### Tests

No automated test suite exists in this repository.

### Key caveats

- The `--legacy-peer-deps` flag is required for `npm install` due to React canary version peer dependency conflicts.
- The build uses four custom Bun plugins (bun-bundle-shim, react-compiler-runtime, native-stubs, text-loader) defined in `build.ts`.
- About 25 source files are stubbed out (Anthropic-internal features); these stubs are functional no-ops.
- Redacted secrets (e.g., `ANTHROPIC_API_KEY` set as a "Redacted Secret") are masked to placeholder values at runtime. The CLI validates API key format and will reject placeholders. To test actual API calls, ensure the key is provided as a plain (non-redacted) secret or set directly in the shell.
- The `agents` subcommand (`node dist/cli.js agents`) is useful for verifying the CLI loads correctly without needing a valid API key.
