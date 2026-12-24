> **🇧🇷 Português (Brasil)** | [🇺🇸 English](A2A-Server) | [Language Hub](Languages)

# OmniRoute A2A Server Documentation (Português (Brasil))

🌐 **Languages:** 🇺🇸 [English](pt-BR‐A2A-Server) · 🇸🇦 [ar](pt-BR‐A2A-Server) · 🇧🇬 [bg](pt-BR‐A2A-Server) · 🇧🇩 [bn](pt-BR‐A2A-Server) · 🇨🇿 [cs](pt-BR‐A2A-Server) · 🇩🇰 [da](pt-BR‐A2A-Server) · 🇩🇪 [de](pt-BR‐A2A-Server) · 🇪🇸 [es](pt-BR‐A2A-Server) · 🇮🇷 [fa](pt-BR‐A2A-Server) · 🇫🇮 [fi](pt-BR‐A2A-Server) · 🇫🇷 [fr](pt-BR‐A2A-Server) · 🇮🇳 [gu](pt-BR‐A2A-Server) · 🇮🇱 [he](pt-BR‐A2A-Server) · 🇮🇳 [hi](pt-BR‐A2A-Server) · 🇭🇺 [hu](pt-BR‐A2A-Server) · 🇮🇩 [id](pt-BR‐A2A-Server) · 🇮🇹 [it](pt-BR‐A2A-Server) · 🇯🇵 [ja](pt-BR‐A2A-Server) · 🇰🇷 [ko](pt-BR‐A2A-Server) · 🇮🇳 [mr](pt-BR‐A2A-Server) · 🇲🇾 [ms](pt-BR‐A2A-Server) · 🇳🇱 [nl](pt-BR‐A2A-Server) · 🇳🇴 [no](pt-BR‐A2A-Server) · 🇵🇭 [phi](pt-BR‐A2A-Server) · 🇵🇱 [pl](pt-BR‐A2A-Server) · 🇵🇹 [pt](pt-BR‐A2A-Server) · 🇧🇷 [pt-BR](pt-BR‐A2A-Server) · 🇷🇴 [ro](pt-BR‐A2A-Server) · 🇷🇺 [ru](pt-BR‐A2A-Server) · 🇸🇰 [sk](pt-BR‐A2A-Server) · 🇸🇪 [sv](pt-BR‐A2A-Server) · 🇰🇪 [sw](pt-BR‐A2A-Server) · 🇮🇳 [ta](pt-BR‐A2A-Server) · 🇮🇳 [te](pt-BR‐A2A-Server) · 🇹🇭 [th](pt-BR‐A2A-Server) · 🇹🇷 [tr](pt-BR‐A2A-Server) · 🇺🇦 [uk-UA](pt-BR‐A2A-Server) · 🇵🇰 [ur](pt-BR‐A2A-Server) · 🇻🇳 [vi](pt-BR‐A2A-Server) · 🇨🇳 [zh-CN](pt-BR‐A2A-Server)

---

> Agent-to-Agent Protocol v0.3 — OmniRoute as an intelligent routing agent

## Agent Discovery

```bash
curl http://localhost:20128/.well-known/agent.json
```

Returns the Agent Card describing OmniRoute's capabilities, skills, and authentication requirements.

---

## Authentication

All `/a2a` requests require an API key via the `Authorization` header:

```
Authorization: Bearer YOUR_OMNIROUTE_API_KEY
```

If no API key is configured on the server, authentication is bypassed.

---

## JSON-RPC 2.0 Methods

### `message/send` — Synchronous Execution

Sends a message to a skill and waits for the complete response.

```bash
curl -X POST http://localhost:20128/a2a \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "message/send",
    "params": {
      "skill": "smart-routing",
      "messages": [{"role": "user", "content": "Write a hello world in Python"}],
      "metadata": {"model": "auto", "combo": "fast-coding"}
    }
  }'
```

**Response:**

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": { "id": "uuid", "state": "completed" },
    "artifacts": [{ "type": "text", "content": "..." }],
    "metadata": {
      "routing_explanation": "Selected claude-sonnet via provider \"anthropic\" (latency: 1200ms, cost: $0.003)",
      "cost_envelope": { "estimated": 0.005, "actual": 0.003, "currency": "USD" },
      "resilience_trace": [
        { "event": "primary_selected", "provider": "anthropic", "timestamp": "..." }
      ],
      "policy_verdict": { "allowed": true, "reason": "within budget and quota limits" }
    }
  }
}
```

### `message/stream` — SSE Streaming

Same as `message/send` but returns Server-Sent Events for real-time streaming.

```bash
curl -N -X POST http://localhost:20128/a2a \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "id": "1",
    "method": "message/stream",
    "params": {
      "skill": "smart-routing",
      "messages": [{"role": "user", "content": "Explain quantum computing"}]
    }
  }'
```

**SSE Events:**

```
data: {"jsonrpc":"2.0","method":"message/stream","params":{"task":{"id":"...","state":"working"},"chunk":{"type":"text","content":"..."}}}

: heartbeat 2026-03-03T17:00:00Z

data: {"jsonrpc":"2.0","method":"message/stream","params":{"task":{"id":"...","state":"completed"},"metadata":{...}}}
```

### `tasks/get` — Query Task Status

```bash
curl -X POST http://localhost:20128/a2a \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":"2","method":"tasks/get","params":{"taskId":"TASK_UUID"}}'
```

### `tasks/cancel` — Cancel a Task

```bash
curl -X POST http://localhost:20128/a2a \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_KEY" \
  -d '{"jsonrpc":"2.0","id":"3","method":"tasks/cancel","params":{"taskId":"TASK_UUID"}}'
```

---

## Available Skills

| Skill              | Description                                                                                                                     |
| :----------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| `smart-routing`    | Routes prompts through OmniRoute's intelligent pipeline. Returns response with routing explanation, cost, and resilience trace. |
| `quota-management` | Answers natural-language queries about provider quotas, suggests free combos, and provides quota rankings.                      |

---

## Task Lifecycle

```
submitted → working → completed
                    → failed
                    → cancelled
```

- Tasks expire after 5 minutes (configurable)
- Terminal states: `completed`, `failed`, `cancelled`
- Event log tracks every state transition

---

## Error Codes

| Code   | Meaning                        |
| :----- | :----------------------------- |
| -32700 | Parse error (invalid JSON)     |
| -32600 | Invalid request / Unauthorized |
| -32601 | Method or skill not found      |
| -32602 | Invalid params                 |
| -32603 | Internal error                 |

---

## Integration Examples

### Python (requests)

```python
import requests

resp = requests.post("http://localhost:20128/a2a", json={
    "jsonrpc": "2.0", "id": "1",
    "method": "message/send",
    "params": {
        "skill": "smart-routing",
        "messages": [{"role": "user", "content": "Hello"}]
    }
}, headers={"Authorization": "Bearer YOUR_KEY"})

result = resp.json()["result"]
print(result["artifacts"][0]["content"])
print(result["metadata"]["routing_explanation"])
```

### TypeScript (fetch)

```typescript
const resp = await fetch("http://localhost:20128/a2a", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: "Bearer YOUR_KEY",
  },
  body: JSON.stringify({
    jsonrpc: "2.0",
    id: "1",
    method: "message/send",
    params: {
      skill: "smart-routing",
      messages: [{ role: "user", content: "Hello" }],
    },
  }),
});
const { result } = await resp.json();
console.log(result.metadata.routing_explanation);
```
