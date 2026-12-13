# Token Saver

![Token Saver by Osaka Research — Save 99% of tokens and context](site/og-banner.jpg)

**Local input + output token saver for 11 coding agents, by [Osaka Research](https://github.com/Osaka-Research).**
- **Input tokens & context (up to 99.4% saved):** Sandboxed execution, SQLite FTS5 indexing, and BM25 retrieval keep bulky tool outputs out of your context window.
- **Output tokens (~70% saved):** Built-in `/ctx-terse` skill (Caveman mode, adapted from [`juliusbrussee/caveman`](https://github.com/juliusbrussee/caveman)) eliminates filler while keeping code, paths, numbers, and errors verbatim.

[![Website](https://img.shields.io/badge/Pages-osaka--research.github.io%2Ftoken--vault-1D4ED8)](https://osaka-research.github.io/token-saver/) [![License: ELv2](https://img.shields.io/badge/License-ELv2-0F172A.svg)](LICENSE) [![Node](https://img.shields.io/badge/Node-%3E%3D24.15.0-334155.svg)](package.json)

**[Live Docs & Interactive Simulator → osaka-research.github.io/token-saver](https://osaka-research.github.io/token-saver/)**

> **Derivative Notice (ELv2):** Token Saver is a modified derivative work by Osaka Research based on [`mksglu/context-mode`](https://github.com/mksglu/context-mode) (Copyright 2026 Mert Koseoglu), distributed under the [Elastic License 2.0 (ELv2)](LICENSE). See [NOTICE.md](NOTICE.md) for details.

---

## Why Token Saver

Coding agents read large files, run test suites, fetch web pages, and dump megabytes of raw JSON or terminal output straight into their context window. Token Saver intercepts that bloat locally:

- **Runs strictly on your machine.** Hooks, sandboxes, and SQLite FTS5 indexes execute as local processes next to your coding agent.
- **Zero telemetry.** All indexes and session state stay in `~/.token-saver` (`TOKEN_SAVER_DATA_DIR` to override) — one `context.db` per project.
- **Works offline after install.** Sandboxed execution, file indexing, and BM25 search run entirely on local SQLite (`node:sqlite`) and your local runtimes.
- **Code Mode.** Instead of dumping raw payloads into the LLM, the agent runs a short script in the sandbox (`ctx_execute`) and prints only the exact answer.
- **99% smaller replies.** Across 36 benchmark workloads with ≥10 KB of raw output, median context size drops by **99.4%** (e.g., a 281 KB debugging session compressed to 3.2 KB; a 443 KB compaction transcript resumed in 2 KB).

---

## Install

Requires **Node 24.15.0 or newer**. On Windows, install Git for Windows so shell sandboxes run in Git Bash.

### One Command for All 11 Agents (npm)
```sh
npx osaka-token-saver setup
```
Automatically detects every installed coding agent on your machine, sets up hooks, MCP server, and `/ctx-terse` skills, and verifies each one.

Or install directly per agent:

### Claude Code
```sh
claude plugin marketplace add Osaka-Research/token-saver
claude plugin install token-saver@token-saver
```

### Codex
```sh
codex plugin marketplace add Osaka-Research/token-saver
codex plugin add token-saver@token-saver
```

### Gemini CLI
```sh
gemini extensions install https://github.com/Osaka-Research/token-saver
```

### Qwen Code
```sh
qwen extensions install https://github.com/Osaka-Research/token-saver:token-saver
```

### ZCode
```sh
zcode plugins marketplace add Osaka-Research/token-saver
zcode plugins install token-saver@token-saver
```

### Copilot CLI / VS Code / Kiro / OpenCode / Pi / OMP
Build or install locally from source, then run the setup wizard for your agent:
```sh
git clone https://github.com/Osaka-Research/token-saver.git
cd token-saver
npm install
npm run build:release
node release-out/cli.mjs setup --agents copilot-cli   # or vscode, kiro, opencode, pi, omp
```

Verify your installation at any time inside your agent with `/ctx-doctor`, or inspect savings with `/ctx-stats`.

---

## How It Works

1. **Intercept** — Agent hooks (`PreToolUse` / `PostToolUse` or in-process plugin hooks) catch oversized reads, shell dumps, and MCP tool payloads before they flood the context window.
2. **Sandbox** — `ctx_execute` and `ctx_batch` run code or shell pipelines in an isolated local subprocess so only concise stdout reaches the model.
3. **Index** — Large outputs, files, and fetched pages are chunked and indexed into a per-project SQLite FTS5 database (`~/.token-saver/projects/<key>/context.db`) with BM25 ranking and Porter stemming.
4. **Retrieve & Resume** — The agent queries exact snippets via `ctx_search` and restores structured session state after compaction via `ctx_resume`.

---

## MCP Tools

| Tool | Purpose |
|---|---|
| `ctx_execute` | Run code/shell in an isolated local sandbox; index oversized stdout and return a concise preview. |
| `ctx_batch` | Run multiple commands and search queries in a single round-trip. |
| `ctx_index` | Index markdown, code, logs, or fetched web pages into the project SQLite FTS5 vault. |
| `ctx_search` | Query indexed outputs, files, or session timeline with BM25 ranking and pagination. |
| `ctx_resume` | Retrieve the compact structured session state block after context compaction. |
| `ctx_stats` | Report exact byte and token savings per tool and per agent. |
| `ctx_doctor` | Run 12 diagnostic checks (Node, SQLite, hooks, MCP, project DB, shell) with actionable fixes. |
| `ctx_upgrade` | Update Token Saver and refresh host config entries safely. |
| `ctx_purge` | Delete stored rows by `session`, `source`, or `project` scope. |

---

## Building from Source

```sh
npm install
npm run typecheck
npm run build:release
```

`npm run build:release` produces a self-contained zero-dependency bundle in `release-out/` with `SHA256SUMS` and manifests for all 11 supported agents.

---

## License & Attribution

Token Saver is licensed under the **Elastic License 2.0 (ELv2)**.
Original software: Copyright 2026 Mert Koseoglu ([`mksglu/context-mode`](https://github.com/mksglu/context-mode)).
Modifications and rebranding: [Osaka Research](https://github.com/Osaka-Research). See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
