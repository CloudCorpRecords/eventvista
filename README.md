# eventvista

Live LA events, ticket price comparison, bars & nightlife with real-time happy hours. eventvista is a local forwarding client for the hosted MCP service at go.eventsynoptic.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_events`** — Search upcoming Los Angeles events (concerts, parties, theater, family, sport and more).
- **`get_event`** — Get full details of one event by its id (from search_events results), including `provenance` (source, last_seen_at, still_listed, price_as_of, confidence) and venue facilities. Required: `id`.
- **`get_best_ticket_prices`** — Compare ticket prices for an event across marketplaces (Ticketmaster, Gametime, StubHub, Vivid Seats...). Required: `event_id`.
- **`get_event_history`** — Change-only history of what the source said about an event over time: price moves, sold-out, date shifts, delisting/cancellation, with when we first saw the listing. Required: `event_id`.
- **`find_bars`** — Find Los Angeles bars and nightclubs: by vibe (cocktail, rooftop, dive, techno...), near a location, or with happy hour running right now.
- **`find_museums`** — Find Los Angeles museums and galleries: art, history, science, film, kids, cars, gardens, photography.
- **`whats_on_tonight`** — One call for "what to do tonight in LA": top events until ~6am plus bars with happy hour on right now.
- **`get_taxonomy`** — List all event category tags, bar/club vibe tags, kid-place categories and museum types used by the other tools.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/eventvista mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "eventvista": {
      "command": "npx",
      "args": ["-y", "@reneturcios/eventvista", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/eventvista
docker run --rm ghcr.io/cloudcorprecords/eventvista search_events '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
eventvista search_events '{}'
eventvista get_event '{"id":"test id"}'
eventvista --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `EVENTVISTA_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://go.eventsynoptic.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so eventvista sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `eventvista error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 8 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
