> **🇮🇹 Italiano** | [🇺🇸 English](MCP-Server) | [Language Hub](Languages)

# OmniRoute MCP Server Documentation (Italiano)

🌐 **Languages:** 🇺🇸 [English](it‐MCP-Server) · 🇸🇦 [ar](it‐MCP-Server) · 🇧🇬 [bg](it‐MCP-Server) · 🇧🇩 [bn](it‐MCP-Server) · 🇨🇿 [cs](it‐MCP-Server) · 🇩🇰 [da](it‐MCP-Server) · 🇩🇪 [de](it‐MCP-Server) · 🇪🇸 [es](it‐MCP-Server) · 🇮🇷 [fa](it‐MCP-Server) · 🇫🇮 [fi](it‐MCP-Server) · 🇫🇷 [fr](it‐MCP-Server) · 🇮🇳 [gu](it‐MCP-Server) · 🇮🇱 [he](it‐MCP-Server) · 🇮🇳 [hi](it‐MCP-Server) · 🇭🇺 [hu](it‐MCP-Server) · 🇮🇩 [id](it‐MCP-Server) · 🇮🇹 [it](it‐MCP-Server) · 🇯🇵 [ja](it‐MCP-Server) · 🇰🇷 [ko](it‐MCP-Server) · 🇮🇳 [mr](it‐MCP-Server) · 🇲🇾 [ms](it‐MCP-Server) · 🇳🇱 [nl](it‐MCP-Server) · 🇳🇴 [no](it‐MCP-Server) · 🇵🇭 [phi](it‐MCP-Server) · 🇵🇱 [pl](it‐MCP-Server) · 🇵🇹 [pt](it‐MCP-Server) · 🇧🇷 [pt-BR](it‐MCP-Server) · 🇷🇴 [ro](it‐MCP-Server) · 🇷🇺 [ru](it‐MCP-Server) · 🇸🇰 [sk](it‐MCP-Server) · 🇸🇪 [sv](it‐MCP-Server) · 🇰🇪 [sw](it‐MCP-Server) · 🇮🇳 [ta](it‐MCP-Server) · 🇮🇳 [te](it‐MCP-Server) · 🇹🇭 [th](it‐MCP-Server) · 🇹🇷 [tr](it‐MCP-Server) · 🇺🇦 [uk-UA](it‐MCP-Server) · 🇵🇰 [ur](it‐MCP-Server) · 🇻🇳 [vi](it‐MCP-Server) · 🇨🇳 [zh-CN](it‐MCP-Server)

---

> Model Context Protocol server with 16 intelligent tools

## Installare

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
