# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an MCP (Model Context Protocol) server for Kaiten API integration. It provides 33 tools for managing Kaiten cards, comments, checklists, spaces, and boards directly from Claude Desktop. The server is production-ready with comprehensive logging, caching, retry logic, and concurrency control.

**Current Version:** 2.4.1

## Development Commands

```bash
# Install dependencies
npm install

# Build TypeScript to dist/
npm run build

# Run in development mode with tsx
npm run dev

# Watch mode (rebuild on changes)
npm run watch

# Start compiled server
npm start

# Test with MCP Inspector
npm run inspector
```

## MCP I/O Protocol Requirements

**CRITICAL:** MCP uses stdio-transport for client-server communication:
- **stdout** - ONLY JSON-RPC protocol messages (must stay clean)
- **stderr** - All logs, debug info, errors

**Never use `console.log()` in this codebase** - it breaks the protocol. Always use:
- `safeLog.info()`, `safeLog.error()`, `safeLog.warn()`, `safeLog.debug()` from `src/config.ts`
- These wrappers redirect to stderr and include automatic token redaction

Reference: src/config.ts:126-152 implements the `safeLog` wrapper.

## Architecture Overview

The server is a thin MCP transport layer over a Kaiten API client. The flow is always:
**MCP tool handler (src/index.ts) → KaitenClient method (src/kaiten-client.ts) → Kaiten REST API**

**src/index.ts** — Entry point. Registers all 26 tools, resources, and prompts. All tool handlers follow the same pattern: validate input with Zod, call the appropriate KaitenClient method, apply verbosity/formatting via `src/utils.ts`, return. Uses Zod schemas from `src/schemas.ts` for all parameter validation.

**src/kaiten-client.ts** — Single Axios instance with retry logic (3 retries, exponential backoff). All API calls go through `queuedRequest()` which enforces concurrency limits via p-queue. Exposes one method per API endpoint. Custom error type `KaitenError` categorizes failures (AUTH_ERROR, RATE_LIMITED, NOT_FOUND, etc.) with a `hint` field for actionable guidance.

**src/config.ts** — Zod validation of all ENV variables at startup. Exports `safeLog` (stderr-only logging wrapper) and `redactSecrets()` (masks tokens in all output).

**src/utils.ts** — Verbosity application (`applyCardVerbosity`, `applyUserVerbosity`, `applyBoardVerbosity`) and response formatting (`applyResponseFormat`). Also handles response truncation at 100k characters.

**src/schemas.ts** — All Zod schemas. `VerbosityEnum` = `minimal | normal | detailed`. `ResponseFormatEnum` = `json | markdown`.

**src/logging/** — v2.4.0 logging system: `logger.ts` (singleton), `file-logger.ts` (Pino JSON), `mcp-logger.ts` (MCP notifications), `metrics.ts` (latency, success rate, cache hit rate).

**src/middleware/logging-middleware.ts** — Axios interceptor that logs all requests/responses and records metrics.

### Key Design Patterns

**Default Space ID:**
- All card operations default to `KAITEN_DEFAULT_SPACE_ID` if set
- User must explicitly ask to search "in all spaces" to override
- See DEFAULT_SPACE_GUIDE.md for details

**Verbosity Control Pattern:**
- All read tools support `verbosity` parameter:
  - `minimal` - Only id + name/title (for lists)
  - `normal` - Simplified/essential fields (default)
  - `detailed` - Full API response with all metadata
- Applied via `applyCardVerbosity()` in src/utils.ts

**Idempotency:**
- Mutations (create_card, update_card, create_comment, update_comment) support `idempotency_key` parameter
- Client sends `Idempotency-Key` header to Kaiten API
- Prevents duplicate operations on retry

**Error Handling:**
- `KaitenError` class with types: AUTH_ERROR, RATE_LIMITED, NOT_FOUND, TIMEOUT, VALIDATION_ERROR, API_ERROR, NETWORK_ERROR
- Each error includes a `hint` field with actionable guidance
- All errors are JSON-serializable via `toJSON()`

**Helper Functions (src/index.ts):**
- `simplifyUser()`, `simplifySpace()`, `simplifyCard()`, `simplifyComment()` — strip base64 avatars, permissions, UI metadata; reduce response sizes by 92-96%
- `simplifyCard()` adds human-readable fields: `board_title`, `column_title`, `owner_name`, `members`
- `simplifyCardCompact()` — ultra-minimal for list views

## Configuration

Required ENV variables (see .env.example):
```env
KAITEN_API_URL=https://your-domain.kaiten.ru/api/latest  # Must end with /api/latest
KAITEN_API_TOKEN=your_token_here                         # Min 20 chars
KAITEN_DEFAULT_SPACE_ID=12345                            # Optional, recommended
```

Optional performance tuning:
```env
KAITEN_MAX_CONCURRENT_REQUESTS=5    # 1-20, default: 5
KAITEN_CACHE_TTL_SECONDS=300        # 0 to disable, default: 300
KAITEN_REQUEST_TIMEOUT_MS=10000     # 1-60000, default: 10000
```

Logging configuration (v2.4.0):
```env
KAITEN_LOG_ENABLED=true                          # Master switch
KAITEN_LOG_LEVEL=error                           # debug|info|notice|warning|error|critical|alert|emergency
KAITEN_LOG_MCP_ENABLED=false                     # Send logs to MCP client
KAITEN_LOG_FILE_ENABLED=false                    # Write to logs/kaiten-mcp.log
KAITEN_LOG_FILE_PATH=./logs/kaiten-mcp.log       # Log file location
KAITEN_LOG_REQUESTS=false                        # Log all HTTP requests
KAITEN_LOG_METRICS=false                         # Collect performance metrics
```

**Ready-made profiles** (see README.md line 362-386):
- Production: errors only, no files
- Development: info level, files + metrics
- Debug: full logging (debug + MCP + files + requests + metrics)

## Adding New Tools

When adding a new MCP tool:

1. **Define Zod schema** in src/schemas.ts
2. **Add to KaitenClient** in src/kaiten-client.ts if a new API call is needed
   ```typescript
   async myMethod(param: number): Promise<Result> {
     return this.queuedRequest<Result>('/endpoint', {
       method: 'POST',
       data: { param }
     });
   }
   ```
3. **Register tool** in src/index.ts: add to `tools` array (ListToolsRequest) and add a case (CallToolRequest). Use `applyCardVerbosity()` for read operations and `applyResponseFormat()` for output.
4. **Update docs**: Increment tool count in package.json, README.md, CHANGELOG.md

## Testing with MCP Inspector

```bash
npm run build
npm run inspector
```

MCP Inspector provides:
- Tool testing UI
- Request/response inspection
- Resource browser
- Prompt testing

## Common Pitfalls

1. **Never write to stdout directly** - Use safeLog.* functions from src/config.ts
2. **Always simplify responses** - Use `applyCardVerbosity()` etc. from src/utils.ts to avoid "Tool result is too large"
3. **Default space ID** - All card operations default to `KAITEN_DEFAULT_SPACE_ID` if set
4. **Condition parameter** - Cards default to `condition=1` (active); user must explicitly request `condition=2` (archived)
5. **Board справочники** - Use `kaiten_list_columns/lanes/types` to get valid IDs before creating/updating cards
6. **Verbosity values** - Use `minimal | normal | detailed` (not `debug` or other values)
7. **No test suite** - `npm test` is a stub; there are no test files or test framework configured

## Deployment to Claude Desktop

1. Build: `npm run build`
2. Configure Claude Desktop's `claude_desktop_config.json`:
   ```json
   {
     "mcpServers": {
       "kaiten": {
         "command": "node",
         "args": ["/full/path/to/MCP Kaiten/dist/index.js"],
         "cwd": "/full/path/to/MCP Kaiten"
       }
     }
   }
   ```
3. Restart Claude Desktop completely (⌘+Q / Alt+F4)
