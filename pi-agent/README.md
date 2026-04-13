# Pi-Mem: Persistent Memory for Pi-Agents

**Pi-mem** is the pi-mono extension adapter for [claude-mem](https://github.com/thedotmack/claude-mem). It gives [pi-agents](https://github.com/badlogic/pi-mono) (pi-coding-agent, OpenClaw, and any pi-mono-based runtime) persistent, compressed, cross-session memory by connecting to claude-mem's worker service.

## Why Pi-Mem Exists

Claude-mem was built as a Claude Code plugin. Its memory system — observation capture, AI-powered compression, hybrid search (SQLite FTS5 + Chroma vector embeddings) — is engine-agnostic by design. The worker runs as an HTTP service on `localhost:37777` and already supports Claude Code, Cursor, Codex, and Gemini CLI through platform-specific adapters.

Pi-mono (the framework behind OpenClaw and pi-coding-agent) has its own extension system with a different API contract. Pi-mem bridges that gap: it translates pi-mono's extension events into claude-mem worker HTTP calls, giving pi-agents the same persistent memory that Claude Code users have.

### What This Enables

- **Cross-session memory**: Pi-agents remember what they did in previous sessions — files changed, decisions made, patterns discovered
- **Cross-engine memory**: A pi-agent can recall work done in Claude Code, and vice versa. All engines write to the same database, scoped by project
- **Memory search**: Pi-agents get a `memory_recall` tool to explicitly search past work
- **Context injection**: Relevant past observations are automatically injected into the LLM context at the start of each turn

## Architecture

```
Pi-Agent (pi-coding-agent / OpenClaw / custom)
    │
    ├── pi-mem extension (this package)
    │   ├── session_start    ──→  POST /api/sessions/init
    │   ├── before_agent_start ─→ POST /api/sessions/init (with prompt)
    │   ├── context          ──→  GET  /api/context/inject
    │   ├── tool_result      ──→  POST /api/sessions/observations
    │   ├── agent_end        ──→  POST /api/sessions/summarize
    │   │                         POST /api/sessions/complete
    │   ├── session_compact  ──→  (preserve session state)
    │   └── session_shutdown ──→  (cleanup)
    │
    └── memory_recall tool   ──→  GET  /api/search
                                       │
                                       ▼
                          claude-mem worker (port 37777)
                          SQLite + FTS5 + Chroma
                          Shared across all engines
```

## How It Works

Pi-mem is a standard pi-mono extension — a single TypeScript file exporting a factory function. It subscribes to pi-mono's lifecycle events and translates them into claude-mem worker API calls:

| Pi-Mono Event | Worker API | Purpose |
|---|---|---|
| `session_start` | `POST /api/sessions/init` | Register session, set project scope |
| `before_agent_start` | `POST /api/sessions/init` | Capture user prompt for privacy filtering |
| `context` | `GET /api/context/inject` | Inject past observations into LLM context |
| `tool_result` | `POST /api/sessions/observations` | Record what tools did (fire-and-forget) |
| `agent_end` | `POST /api/sessions/summarize` + `complete` | AI-compress the session |
| `session_compact` | — | Preserve session ID across context compaction |
| `session_shutdown` | — | Clean up local state |

This mapping was derived from the OpenClaw plugin (`claude-mem/openclaw/src/index.ts`, ~11K lines), which is a proven integration of claude-mem into a pi-mono-based runtime. Pi-mem distills that pattern into a lightweight extension (~250 lines).

## Installation

### Prerequisites

- claude-mem worker running (`npm run worker:start` from the claude-mem repo, or installed via the Claude Code plugin)
- pi-coding-agent or any pi-mono-based agent runtime

### As a Global Extension

```bash
# Copy to pi-mono's global extensions directory
cp src/pi-mem.ts ~/.pi/agent/extensions/pi-mem.ts
```

### As a Project Extension

```bash
# Copy to your project's local extensions
mkdir -p .pi/extensions
cp src/pi-mem.ts .pi/extensions/pi-mem.ts
```

### Verify

```bash
# Start your pi-agent — the extension auto-loads
pi-agent

# Use the /memory-status command to check connectivity
/memory-status
```

## Configuration

Pi-mem reads configuration from environment variables:

| Variable | Default | Description |
|---|---|---|
| `CLAUDE_MEM_PORT` | `37777` | Worker service port |
| `CLAUDE_MEM_HOST` | `127.0.0.1` | Worker service host |
| `PI_MEM_PROJECT` | (derived from cwd) | Project name for scoping observations |
| `PI_MEM_DISABLED` | — | Set to `1` to disable the extension |

## Cross-Engine Memory Sharing

All engines write to the same `~/.claude-mem/claude-mem.db`, tagged by `platform_source`:

| Engine | Platform Source | Example Project |
|---|---|---|
| Claude Code | `claude` | `my-app` |
| OpenClaw | `openclaw` | `openclaw-agent-123` |
| Pi-Agent | `pi-agent` | `pi-my-app` |
| Cursor | `cursor` | `my-app` |
| Codex | `codex` | `my-app` |

Context injection queries return observations from **all engines** for the same project by default. Pass `platform_source` to filter.

## Relationship to OpenClaw Plugin

The OpenClaw plugin (`claude-mem/openclaw/`) is a full-featured integration written against OpenClaw's plugin API (`PluginApi`). It handles multi-agent session tracking, SSE observation feeds to messaging channels, and gateway lifecycle events.

Pi-mem is a lighter-weight integration written against pi-mono's extension API (`ExtensionAPI`). It focuses on the core memory loop: capture observations, inject context, search history. If you're building on OpenClaw specifically, use the OpenClaw plugin. If you're building a standalone pi-agent or a custom pi-mono runtime, use pi-mem.

## Development

```bash
# The extension is a single file — edit and copy
vim src/pi-mem.ts

# Test with pi-coding-agent
cp src/pi-mem.ts ~/.pi/agent/extensions/pi-mem.ts
pi-agent
```

## License

Same as claude-mem: [AGPL-3.0](../LICENSE)
