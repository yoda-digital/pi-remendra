# AGENTS.md

## Remendra v2

The default entry exports `src/v2/extension.ts`; the package loads `dist/index.js`. Public identifiers: `/remendra`, `remendra-memory`, `PI_REMENDRA_*`, `~/.pi/agent/pi-remendra/v2/`. Uses Pi 1.10 hooks, the native model registry, and a SQLite worker. Defaults in `src/v2/config.ts`; contracts in `src/v2/types.ts`. Node 22+.

`dist/` is committed because Pi installs Git packages without devDependencies. Rebuild and commit after source changes.

## Commands

```bash
pnpm build          # tsup → dist/
pnpm typecheck      # tsc --noEmit
pnpm lint           # eslint
pnpm test           # vitest
pnpm test:smoke     # real Pi SDK smoke
pnpm benchmark:v2   # per-claim latency
pnpm check          # typecheck + lint + fmt:check
```

- CI order: build → typecheck → lint → test → test:smoke → format:check
- pre-commit: lint-staged + typecheck. pre-push: typecheck + test (skipped for docs-only).
- pnpm only (`packageManager: pnpm@11.2.2`). TypeScript pinned to 6.0.3 for @typescript-eslint v8 compat.

## Testing

- Source imports use `.js` extensions; vitest's alias strips them.
- `tests/` is NOT in tsconfig.json.
- Tests are pure unit tests with fake agent loops. No LLM or network calls.
- v2 suite: 152 tests across 11 files in `tests/v2/`.
- Diagnostics go through `log()` (src/v2/log.ts) to `remendra.log`; never `console.*` (Pi does not capture it, so it draws over the TUI).

## Workflow

- `main` is the installable release branch. Every source change includes a rebuilt `dist/`.
- Conventional commits (`feat:`, `fix:`, `chore:`).

## Debugging

- Runtime clone for testing: `~/.pi/agent/git/github.com/yoda-digital/pi-remendra/` — sync changes, `/reload`.
- `PI_REMENDRA_PASSIVE=true` disables ingestion and injection entirely.

## Session record — Pi 1.10 upgrade + v2.3.1 release (2026-12-18)

- Upgraded to Pi 1.10: all four pi dev deps pinned to 1.10.0, peer deps stay `*`. The only API difference the extension touches: `BeforeAgentStartEvent` is now a union (`BeforeAgentStartUserEvent.prompt` | `BeforeAgentStartCustomEvent.message`). Handled in `src/v2/extension.ts` `before_agent_start`: user side takes `event.prompt`, otherwise `messageText(event.message.content)`. Everything else (all registered hooks, `registerTool`/`prepareArguments`, `registerCommand` arity, `appendEntry(customType, data)`, `ExtensionCommandContext`, `SessionEntry`/`AgentMessage` shapes, pi-ai `toolCall`/`text`/`thinking` blocks, `modelRegistry.complete` options) is byte-compatible 1.1 → 1.10 — verified against the 1.10.0 typings by a clean tsc, the 188-test unit suite, both SDK smoke modes, and live `pi -p` runs.
- Live E2E recipe used for validation (works beside an uninstalled extension): `PI_REMENDRI_HOME` is NOT a thing — correct: `PI_REMENDRA_HOME=/tmp/<dir>/memory pi -p --extension ./dist/index.js '<prompt>'`; the store lands at `$PI_REMENDRA_HOME/memory.sqlite`. Proven loop: `/remendra remember` persists a claim → next session's packet injects it into the system context (a fresh `pi -p` session quoted it back verbatim) → the `recall` tool round-trips to the worker.
- v2.3.1 is the current release = `main` tip `353cb9e`; backfilled the previously missing tags `v2.1.0`/`v2.2.0`/`v2.3.0` (each verified against its commit's `package.json` version). Tags are the pin mechanism for `pi install <git-url>`.
- The public npm registry is still at 2.0.1 — releases since 2.1.0 are git-only by established practice, not by accident. If the user asks to resume npm, publish the whole backlog (2.1.0 → 2.3.1) to leave a sane registry.
- Gotcha: `dist/` sits in `.gitignore` while all six dist files are tracked — `git add dist/...` requires `-f`. The ignore line contradicts the "dist is committed" contract above; fixing it is a one-line decision for the user.
- This machine's pi does not have the extension installed (no `~/.pi/agent/git/github.com/yoda-digital/pi-remendra` clone). To make daily sessions use it: `pi install git@github.com:yoda-digital/pi-remendra.git` or the local path.
