# jetcost

Private-jet operating cost calculator: published inputs and assumptions, plus enquiry documentation. jetcost is a local forwarding client for the hosted MCP service at jetoperatingcost.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`calculator_describe`** — The inputs this calculator takes (with units, ranges and defaults), the outputs it returns, and the assumptions and tables behind it.
- **`calculate`** — Run the Jet operating cost model calculator: Fuel per flight hour; Trip fees spread per flight hour; Variable cost per flight hour; Variable cost, per year.
- **`enquiry_describe`** — Read first.
- **`enquiry_fields`** — Every field of the Jet Operating Cost enquiry: key, label, type, whether required, help text and the allowed options where there are any.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/jetcost mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "jetcost": {
      "command": "npx",
      "args": ["-y", "@reneturcios/jetcost", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/jetcost
docker run --rm ghcr.io/cloudcorprecords/jetcost calculator_describe '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
jetcost calculator_describe '{}'
jetcost calculate '{}'
jetcost --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://jetoperatingcost.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so jetcost sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `jetcost error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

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
