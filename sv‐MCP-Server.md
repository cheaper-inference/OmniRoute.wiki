> **🇸🇪 Svenska** | [🇺🇸 English](MCP-Server) | [Language Hub](Languages)

# OmniRoute MCP Server Documentation (Svenska)

🌐 **Languages:** 🇺🇸 [English](sv‐MCP-Server) · 🇸🇦 [ar](sv‐MCP-Server) · 🇧🇬 [bg](sv‐MCP-Server) · 🇧🇩 [bn](sv‐MCP-Server) · 🇨🇿 [cs](sv‐MCP-Server) · 🇩🇰 [da](sv‐MCP-Server) · 🇩🇪 [de](sv‐MCP-Server) · 🇪🇸 [es](sv‐MCP-Server) · 🇮🇷 [fa](sv‐MCP-Server) · 🇫🇮 [fi](sv‐MCP-Server) · 🇫🇷 [fr](sv‐MCP-Server) · 🇮🇳 [gu](sv‐MCP-Server) · 🇮🇱 [he](sv‐MCP-Server) · 🇮🇳 [hi](sv‐MCP-Server) · 🇭🇺 [hu](sv‐MCP-Server) · 🇮🇩 [id](sv‐MCP-Server) · 🇮🇹 [it](sv‐MCP-Server) · 🇯🇵 [ja](sv‐MCP-Server) · 🇰🇷 [ko](sv‐MCP-Server) · 🇮🇳 [mr](sv‐MCP-Server) · 🇲🇾 [ms](sv‐MCP-Server) · 🇳🇱 [nl](sv‐MCP-Server) · 🇳🇴 [no](sv‐MCP-Server) · 🇵🇭 [phi](sv‐MCP-Server) · 🇵🇱 [pl](sv‐MCP-Server) · 🇵🇹 [pt](sv‐MCP-Server) · 🇧🇷 [pt-BR](sv‐MCP-Server) · 🇷🇴 [ro](sv‐MCP-Server) · 🇷🇺 [ru](sv‐MCP-Server) · 🇸🇰 [sk](sv‐MCP-Server) · 🇸🇪 [sv](sv‐MCP-Server) · 🇰🇪 [sw](sv‐MCP-Server) · 🇮🇳 [ta](sv‐MCP-Server) · 🇮🇳 [te](sv‐MCP-Server) · 🇹🇭 [th](sv‐MCP-Server) · 🇹🇷 [tr](sv‐MCP-Server) · 🇺🇦 [uk-UA](sv‐MCP-Server) · 🇵🇰 [ur](sv‐MCP-Server) · 🇻🇳 [vi](sv‐MCP-Server) · 🇨🇳 [zh-CN](sv‐MCP-Server)

---

> Model Context Protocol server with 16 intelligent tools

## Installera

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
