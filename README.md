# `@helms-ai/mcp-kit-ts`

Strict, cloud-agnostic TypeScript runtime for **Helms AI MCP Kit**, symmetric with `mcp-kit-go` and `mcp-kit-py`.

For the canonical umbrella documentation, architecture guides, and cross-language specifications, see **[Helms-AI/mcp-kit](https://github.com/Helms-AI/mcp-kit)**.

## Subpaths

| Subpath | Purpose |
| --- | --- |
| `@helms-ai/mcp-kit-ts` | Barrel export of all runtime contracts and helpers |
| `@helms-ai/mcp-kit-ts/commands` | Dual-surface `MCP / CLI -> API` `CommandSpec<TIn, TOut, TCtx>` registry & dispatcher |
| `@helms-ai/mcp-kit-ts/guards` | `x-mcp-read-only`, `[WRITE]` description invariant, `x-request-id`, and K8s file-store guard |
| `@helms-ai/mcp-kit-ts/audit` | Typed `AuditEvent` and `AuditSink` (`MemoryAuditSink`, `JsonlStreamAuditSink`, `CompositeAuditSink`) |
| `@helms-ai/mcp-kit-ts/errors` | Structured `KitError` and `KitErrorCode` wire payloads |
| `@helms-ai/mcp-kit-ts/client` | `VendorClient` with strict origin allowlist, retry/backoff, and token-bucket rate limiting |
| `@helms-ai/mcp-kit-ts/transport` | `runStdio` and Streamable HTTP (`runHttp`) with `/healthz`, `/readyz`, and `/mcp` |
| `@helms-ai/mcp-kit-ts/compaction` | Byte-budget clamping and response compaction (`compactList`, `compactText`) |
| `@helms-ai/mcp-kit-ts/testing` | In-memory MCP `callTool` harness and deterministic `fakeFetch` |

## Development

```bash
npm ci
npm run typecheck
npm run build
npm run test:coverage
```
