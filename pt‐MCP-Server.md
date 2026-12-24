> **🇵🇹 Português** | [🇺🇸 English](MCP-Server) | [Language Hub](Languages)

# OmniRoute MCP Server Documentation (Português (Portugal))

🌐 **Languages:** 🇺🇸 [English](pt‐MCP-Server) · 🇸🇦 [ar](pt‐MCP-Server) · 🇧🇬 [bg](pt‐MCP-Server) · 🇧🇩 [bn](pt‐MCP-Server) · 🇨🇿 [cs](pt‐MCP-Server) · 🇩🇰 [da](pt‐MCP-Server) · 🇩🇪 [de](pt‐MCP-Server) · 🇪🇸 [es](pt‐MCP-Server) · 🇮🇷 [fa](pt‐MCP-Server) · 🇫🇮 [fi](pt‐MCP-Server) · 🇫🇷 [fr](pt‐MCP-Server) · 🇮🇳 [gu](pt‐MCP-Server) · 🇮🇱 [he](pt‐MCP-Server) · 🇮🇳 [hi](pt‐MCP-Server) · 🇭🇺 [hu](pt‐MCP-Server) · 🇮🇩 [id](pt‐MCP-Server) · 🇮🇹 [it](pt‐MCP-Server) · 🇯🇵 [ja](pt‐MCP-Server) · 🇰🇷 [ko](pt‐MCP-Server) · 🇮🇳 [mr](pt‐MCP-Server) · 🇲🇾 [ms](pt‐MCP-Server) · 🇳🇱 [nl](pt‐MCP-Server) · 🇳🇴 [no](pt‐MCP-Server) · 🇵🇭 [phi](pt‐MCP-Server) · 🇵🇱 [pl](pt‐MCP-Server) · 🇵🇹 [pt](pt‐MCP-Server) · 🇧🇷 [pt-BR](pt‐MCP-Server) · 🇷🇴 [ro](pt‐MCP-Server) · 🇷🇺 [ru](pt‐MCP-Server) · 🇸🇰 [sk](pt‐MCP-Server) · 🇸🇪 [sv](pt‐MCP-Server) · 🇰🇪 [sw](pt‐MCP-Server) · 🇮🇳 [ta](pt‐MCP-Server) · 🇮🇳 [te](pt‐MCP-Server) · 🇹🇭 [th](pt‐MCP-Server) · 🇹🇷 [tr](pt‐MCP-Server) · 🇺🇦 [uk-UA](pt‐MCP-Server) · 🇵🇰 [ur](pt‐MCP-Server) · 🇻🇳 [vi](pt‐MCP-Server) · 🇨🇳 [zh-CN](pt‐MCP-Server)

---

> Model Context Protocol server with 16 intelligent tools

## Instalar

OmniRoute MCP is built-in. Start it with:

```bash
omniroute --mcp
```

Or via the open-sse transport:

```bash
# HTTP streamable transport (port 20130)
omniroute --dev  # MCP auto-starts on /mcp endpoint
```

## IDE Configuration

See [IDE Configs](integrations/ide-configs.md) for Antigravity, Cursor, Copilot, and Claude Desktop setup.

---

## Essential Tools (8)

| Tool                            | Description                              |
| :------------------------------ | :--------------------------------------- |
| `omniroute_get_health`          | Gateway health, circuit breakers, uptime |
| `omniroute_list_combos`         | All configured combos with models        |
| `omniroute_get_combo_metrics`   | Performance metrics for a specific combo |
| `omniroute_switch_combo`        | Switch active combo by ID/name           |
| `omniroute_check_quota`         | Quota status per provider or all         |
| `omniroute_route_request`       | Send a chat completion through OmniRoute |
| `omniroute_cost_report`         | Cost analytics for a time period         |
| `omniroute_list_models_catalog` | Full model catalog with capabilities     |

## Advanced Tools (8)

| Tool                               | Description                                                 |
| :--------------------------------- | :---------------------------------------------------------- |
| `omniroute_simulate_route`         | Dry-run routing simulation with fallback tree               |
| `omniroute_set_budget_guard`       | Session budget with degrade/block/alert actions             |
| `omniroute_set_resilience_profile` | Apply conservative/balanced/aggressive preset               |
| `omniroute_test_combo`             | Live-test all models in a combo via a real upstream request |
| `omniroute_get_provider_metrics`   | Detailed metrics for one provider                           |
| `omniroute_best_combo_for_task`    | Task-fitness recommendation with alternatives               |
| `omniroute_explain_route`          | Explain a past routing decision                             |
| `omniroute_get_session_snapshot`   | Full session state: costs, tokens, errors                   |

## Authentication

MCP tools are authenticated via API key scopes. Each tool requires specific scopes:

| Scope          | Tools                                            |
| :------------- | :----------------------------------------------- |
| `read:health`  | get_health, get_provider_metrics                 |
| `read:combos`  | list_combos, get_combo_metrics                   |
| `write:combos` | switch_combo                                     |
| `read:quota`   | check_quota                                      |
| `write:route`  | route_request, simulate_route, test_combo        |
| `read:usage`   | cost_report, get_session_snapshot, explain_route |
| `write:config` | set_budget_guard, set_resilience_profile         |
| `read:models`  | list_models_catalog, best_combo_for_task         |

## Audit Logging

Every tool call is logged to `mcp_tool_audit` with:

- Tool name, arguments, result
- Duration (ms), success/failure
- API key hash, timestamp

## Files

| File                                         | Purpose                                     |
| :------------------------------------------- | :------------------------------------------ |
| `open-sse/mcp-server/server.ts`              | MCP server creation + 16 tool registrations |
| `open-sse/mcp-server/transport.ts`           | Stdio + HTTP transport                      |
| `open-sse/mcp-server/auth.ts`                | API key + scope validation                  |
| `open-sse/mcp-server/audit.ts`               | Tool call audit logging                     |
| `open-sse/mcp-server/tools/advancedTools.ts` | 8 advanced tool handlers                    |
