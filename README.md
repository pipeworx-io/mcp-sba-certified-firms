# @pipeworx/sba-certified-firms

HUBZone-certified small businesses by U.S. state or territory, with UEI, city and certification date, from the U.S. Small Business Administration.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6458+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `sba_hubzone_firms(state, city?, naics?, sort?, limit?)` — the state's total and, per firm, legal and trade name, UEI, CAGE code, city, county, ZIP, primary NAICS code, year established, HUBZone certification date and expiry. Answers "which HUBZone firms are in Vermont".

## Auth

Keyless.

## Data sources

- U.S. Small Business Administration, Small Business Search (certified small businesses). Read live on every call; nothing is stored.

## Honest limits

- HUBZone certifications only, and only those active when the call is made. The 8(a), women-owned and veteran-owned lists are not covered: veteran-owned firms in one large state alone are over 20 MB, more than a call can read.
- One state or territory per call, for the same reason.
- Contact people, principals, e-mail, phone, fax and street address are in the source and are left out on purpose. A sole proprietorship can be registered under its owner's name, which is then the firm's legal name.
- The search silently ignores a filter it does not understand. The tool checks that the state and HUBZone filters were applied, and fails with an error if they were not.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "sba-certified-firms": {
      "url": "https://gateway.pipeworx.io/sba-certified-firms/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/sba-certified-firms/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/sba-certified-firms/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/sba-certified-firms/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6458+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/sba_hubzone_firms \
  -H 'Content-Type: application/json' \
  -d '{"state":"VT"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/sba_hubzone_firms`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-sba-certified-firms` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/sba-certified-firms/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "sba-certified-firms": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-sba-certified-firms"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Sba Certified Firms data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
