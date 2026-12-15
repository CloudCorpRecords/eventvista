# Changelog

## 0.1.0 (2026-12-15)

- First release: a forwarding client for the hosted com.eventsynoptic.go/event-synoptic MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_events`, `get_event`, `get_best_ticket_prices`, `get_event_history`, `find_bars`, `find_museums`, `whats_on_tonight`, `get_taxonomy` — the kept captured surface, 8 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `eventvista error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
