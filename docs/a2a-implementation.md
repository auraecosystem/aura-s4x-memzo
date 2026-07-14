# A2A Integration

This module wires the [A2A RC 1.0](https://github.com/a2a-protocol) protocol into the Aura web server via [`a2a-rs-server`](https://github.com/a2aproject/a2a-rs).

## Enabling A2A

A2A is **disabled by default**. Enable it with the `--enable-a2a` flag or `AURA_ENABLE_A2A` environment variable:

| Flag | Env var | Default |
|------|---------|---------|
| `--enable-a2a` | `AURA_ENABLE_A2A` | `false` |

```bash
AURA_ENABLE_A2A=true cargo run --bin aura-web-server
# or
cargo run --bin aura-web-server -- --enable-a2a
```

When disabled, the A2A endpoints (`/a2a/v1/*`, `/.well-known/agent-card.json`) are not mounted and return 404.

## Endpoints

| Method | Path | Transport | Description |
|--------|------|-----------|-------------|
| `GET` | `/.well-known/agent-card.json` | — | Agent card (capability discovery) |
| `GET` | `/health` | — | Health check |
| `POST` | `/a2a/v1/message:send` | REST (HTTP+JSON) | Send a message; returns task in `Working` state immediately |
| `POST` | `/a2a/v1/message:stream` | REST (SSE) | Send a message and stream task updates |
| `GET` | `/a2a/v1/tasks` | REST | List tasks |
| `GET` | `/a2a/v1/tasks/{id}` | REST | Get a task by ID |
| `POST` | `/a2a/v1/tasks/{id}:cancel` | REST | Cancel a task |
| `GET` | `/a2a/v1/tasks/{id}:subscribe` | REST (SSE) | Subscribe to task updates |
| `GET/POST` | `/a2a/v1/tasks/{id}/subscribe` | REST (SSE) | Subscribe to task updates (legacy path) |
| `POST` | `/a2a/v1/tasks/{id}/cancel` | REST | Cancel a task (legacy path) |
| `POST` | `/a2a/v1/rpc` | JSON-RPC 2.0 | All of the above via JSON-RPC envelope |

### `message:send` — immediate return

`AuraRequestHandler` forces `return_immediately = true` on every `message:send` request. The HTTP response returns as soon as the task is queued in `Working` state, without waiting for the agent to finish. Poll `GET /a2a/v1/tasks/{id}` or subscribe via `message:stream` / `tasks/{id}:subscribe` to track completion.

## Agent card URL (`AURA_SERVER_URL`)

The agent card's `supportedInterfaces[].url` fields **must be absolute** (per the A2A spec). A2A clients read these URLs from the card and pass them straight to their HTTP layer, which rejects relative paths — so a client that fetches the card successfully will still fail on `message:send` if the advertised URLs are relative.

Aura builds the interface URLs from a single canonical origin, configured via:

| Flag | Env var | Default |
|------|---------|---------|
| `--server-url` | `AURA_SERVER_URL` | derived from `--host` / `--port` |

When `AURA_SERVER_URL` is unset, the origin is derived from the bind host/port, with a wildcard bind (`0.0.0.0` / `::`) mapped to `127.0.0.1`. That default is fine for local development but **wrong whenever the server is reached at a different address than it binds** — behind a reverse proxy, load balancer, Kubernetes Service/Ingress, or when the container port is remapped. In those cases set `AURA_SERVER_URL` to the externally-reachable origin clients actually use (scheme + host + optional port, **no path**):

```bash
AURA_SERVER_URL=https://aura.example.com cargo run --bin aura-web-server
```

The card then advertises absolute endpoints under that origin:

```jsonc
{
  "supportedInterfaces": [
    { "url": "https://aura.example.com/a2a/v1",     "protocolBinding": "HTTP+JSON", "protocolVersion": "1.0" },
    { "url": "https://aura.example.com/a2a/v1/rpc", "protocolBinding": "JSONRPC",   "protocolVersion": "1.0" }
  ]
}
```

A trailing slash on `AURA_SERVER_URL` is trimmed before the paths are appended.

## Model selection (`x-aura-model`)

When the server is started with multiple agent configs (e.g. `--config agent-a.toml --config agent-b.toml`), A2A clients can target a specific agent by sending the `x-aura-model` request header. This mirrors the `model` field in the OpenAI-compatible `/v1/chat/completions` endpoint.

| Scenario | Behavior |
|----------|----------|
| Single config loaded | Header is ignored — the only config is always used |
| Multi-config, header present | Matches against `agent.alias` (if set), otherwise `agent.name` |
| Multi-config, header absent | Falls back to the server's default agent (`--default-agent` / `AURA_DEFAULT_AGENT`) |
| No matching config found | Returns an `invalid_params` A2A error |

The error message when no config matches:
- Header provided: `"no agent configuration found for model '<name>'"` (A2A `invalid_params`)
- No header and no default: `"no agent configuration available"` (A2A `invalid_params`)

`x-aura-model` is **not** part of the A2A spec — it is an Aura extension. Like all request headers, it is also forwarded to the agent's MCP connections via the `headers_from_request` mechanism.

## Investigations from Mezmo Platform

The Mezmo Platform can start an Aura investigation from a pipeline alert or a notification channel. The trigger reaches Aura through an intermediary. When a pipeline alert fires or a notification channel routes an event, the Mezmo pipeline service posts the investigation to the ai-history-service, which sends an A2A message to Aura's `/a2a/v1/message:send` endpoint. Aura handles that request like any other A2A message. It selects the target agent from the `x-aura-model` header, joins the message parts into the agent's command, and returns a task in `Working` state. This is an inbound integration. To Aura, the ai-history-service is the A2A client, and Aura is the agent it calls.

### Request headers

The ai-history-service sends the following headers with each investigation request:

| Header | Value | Purpose |
|--------|-------|---------|
| `Content-Type` | `application/json` | Standard JSON content type |
| `A2A-Version` | `1.0` | A2A protocol version |
| `x-auth-access-type` | `pipeline` | Identifies the caller as the pipeline service |
| `x-auth-subject-id` | `<pipeline id>` | The pipeline that triggered the investigation |
| `x-auth-account-short-id` | `<account short id>` | The Mezmo account that owns the pipeline |
| `x-aura-model` | `<model name>` | Selects the investigation agent (see [Model selection](#model-selection-x-aura-model)) |

The ai-history-service sets `x-aura-model` to its configured investigation model, which defaults to `Internal AURA Investigation`. Load a config whose `agent.alias` (or `agent.name`) matches that value so the request resolves to the agent you want to handle investigations. The `x-auth-*` headers carry the caller identity that the pipeline service attached and the ai-history-service forwarded. Like all A2A request headers, they are forwarded to the agent's MCP connections via `headers_from_request`, so MCP tools can scope their work to the calling account and pipeline.

### Message parts

The ai-history-service sends two text parts. The first holds the investigation instructions written by the alert or channel author. The second holds a JSON `alert_information` object that describes what triggered the investigation. Aura's executor joins all text parts with newlines into a single command string, so the agent receives the instructions followed by the encoded alert context.

```jsonc
{
  "message": {
    "messageId": "<uuid>",
    "role": "ROLE_USER",
    "parts": [
      { "text": "<investigation instructions>" },
      { "text": "<encoded alert_information JSON>" }
    ]
  }
}
```

The `alert_information` object carries the context for the investigation:

| Field | Description |
|-------|-------------|
| `trigger_source` | What started the investigation: `Pipeline Alert: <name>` or `Notification Channel: <title>`, where `<title>` is the notification channel's human-readable title |
| `linked_alert_id` | The ID of the pipeline alert or notification channel |
| `evidence_refs` | Alert details. For a pipeline alert this includes `alert_type` and `conditional`; for a notification channel it is empty |
| `ai_investigation_id` | The ID of the investigation record the ai-history-service created for this trigger. The ai-history-service adds this field; it is not part of the payload the pipeline service sends |

### Throttling

The ai-history-service throttles investigations before they reach Aura. It enforces a cooldown, 30 minutes by default, keyed on the account, trigger source, and linked alert. As a result, Aura receives at most one investigation for a given alert within that window.

## Testing with curl

Assumes the server is running on `localhost:8080`.

### Agent card

```bash
curl http://localhost:8080/.well-known/agent-card.json | jq .
```

### Health check

```bash
curl http://localhost:8080/health
```

---

### REST — send a message

```bash
# Single-config server — no x-aura-model needed
curl -s -X POST http://localhost:8080/a2a/v1/message:send \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -d '{
    "message": {
      "messageId": "msg-001",
      "role": "ROLE_USER",
      "parts": [{ "text": "What is 2 + 2?" }]
    }
  }' | jq .

# Multi-config server — target a specific agent by alias or name
curl -s -X POST http://localhost:8080/a2a/v1/message:send \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -H "x-aura-model: my-agent-alias" \
  -d '{
    "message": {
      "messageId": "msg-001",
      "role": "ROLE_USER",
      "parts": [{ "text": "What is 2 + 2?" }]
    }
  }' | jq .
```

The response is a task object in `Working` state. Grab the `id` field for follow-up calls.

### REST — get a task by ID

```bash
curl -s http://localhost:8080/a2a/v1/tasks/<task-id> | jq .
```

### REST — list tasks

```bash
curl -s http://localhost:8080/a2a/v1/tasks | jq .
```

### REST — cancel a task

```bash
curl -s -X POST http://localhost:8080/a2a/v1/tasks/<task-id>:cancel | jq .
```

---

### JSON-RPC — send a message

```bash
curl -s -X POST http://localhost:8080/a2a/v1/rpc \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -H "x-aura-model: my-agent-alias" \
  -d '{
    "jsonrpc": "2.0",
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "msg-002",
        "role": "ROLE_USER",
        "parts": [{ "text": "Summarize the A2A protocol." }]
      }
    },
    "id": 1
  }' | jq .
```

### JSON-RPC — get a task

```bash
curl -s -X POST http://localhost:8080/a2a/v1/rpc \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -d '{
    "jsonrpc": "2.0",
    "method": "GetTask",
    "params": { "id": "<task-id>" },
    "id": 2
  }' | jq .
```

### JSON-RPC — cancel a task

```bash
curl -s -X POST http://localhost:8080/a2a/v1/rpc \
  -H "Content-Type: application/json" \
  -H "A2A-Version: 1.0" \
  -d '{
    "jsonrpc": "2.0",
    "method": "CancelTask",
    "params": { "id": "<task-id>" },
    "id": 3
  }' | jq .
```

---

## Notes

- **`A2A-Version` is optional** — when present on `/a2a/v1/rpc` requests, the version is validated. An unsupported value returns `-32009 Version not supported`. REST endpoints do not enforce the header.
- **`messageId` and `role` are required** on the `Message` object — malformed bodies return `-32602 Invalid params`.
- **Text-only parts** — the executor only accepts `text` parts; `file` and `data` parts return an error.
- Tasks are stored in the `a2a-rs-server` in-memory `TaskStore` for the lifetime of the process. Use `GET /a2a/v1/tasks/{id}` or `GetTask` to poll after `message:send` returns.
- Request headers passed to `/a2a/v1/message:send` are forwarded to the agent's MCP connections (same `headers_from_request` mechanism as the OpenAI-compatible endpoint). This includes `x-aura-model`.
- **`x-aura-model` is an Aura extension**, not part of the A2A spec. It selects the agent configuration when multiple configs are loaded — see [Model selection](#model-selection-x-aura-model).

## Module layout

| File | Purpose |
|------|---------|
| `aura-web-server/src/a2a/mod.rs` | Module root — re-exports `AuraAgentExecutor` and `AuraRequestHandler` |
| `aura-web-server/src/a2a/agent_executor.rs` | `AuraAgentExecutor` — implements the `AgentExecutor` trait; bridges A2A task execution to the Aura agent streaming pipeline and builds the agent card |
| `aura-web-server/src/a2a/request_handler.rs` | `AuraRequestHandler` — wraps `DefaultRequestHandler` and forces `return_immediately = true` on every `message:send` so HTTP responses return immediately in `Working` state |
