<a href="https://arche.fi?utm_source=github&utm_medium=org-profile"><img src="https://raw.githubusercontent.com/arche-mcp-api/.github/main/profile/arche-banner.png" alt="Arche: SEC fundamentals your AI can cite and prove" width="100%"></a>

Arche is a read MCP server and API for point-in-time financial statements built from SEC EDGAR filings: income statements, balance sheets and cash flow statements for 17,000+ filers since 2009, 8,000+ currently reporting. Query any date and get the figures as they stood then. Operated by Protos Systems.

- **Cited.** Every value carries the accession number of the filing it was read from and the XBRL concept it came from. Figures Arche derived rather than read are marked as derived.
- **Checked.** Statements come with the results of their accounting checks, including any that failed.
- **As filed.** Amendments are kept as filed, never overwritten. Each restatement comes with per-metric deltas and a materiality score.
- **Provable.** Snapshots carry a hash, and queries return a replay token. Anyone can re-run a token at [arche.fi/verify](https://arche.fi/verify?utm_source=github&utm_medium=org-profile), with no account or key.

Arche serves filed fundamentals only. It is not a market-data or price feed.

## Interfaces

| | |
| --- | --- |
| **MCP** | `https://api.arche.fi/mcp`, streamable HTTP. Start without a key, sign in, or send an `X-Api-Key` header. [Setup guide](https://docs.arche.fi/mcp) · [manifest](https://api.arche.fi/mcp/manifest) |
| **REST** | `https://api.arche.fi`. [Reference](https://docs.arche.fi/reference) · [OpenAPI](https://api.arche.fi/openapi.json) |
| **Python** | `pip install arche-sdk` · [docs](https://docs.arche.fi/sdks/python) |
| **Webhooks** | Signed `restatement.detected` and `statement.created` events. Developer plan and up. |

## Get started

Sign up at [app.arche.fi](https://app.arche.fi/sign-up) for a Free key: any 25 companies you choose, no card, no expiry, for personal use and evaluation. An AI agent can also [open a Free account for its owner](https://docs.arche.fi/agent-signup) with a single API call.

Paid plans cover the full corpus; see [pricing](https://arche.fi/pricing?utm_source=github&utm_medium=org-profile).

## Repositories

- [arche-mcp](https://github.com/arche-mcp-api/arche-mcp): configurations for connecting Claude, Cursor, VS Code and other MCP clients to Arche, with examples.
- [arche-sdks](https://github.com/arche-mcp-api/arche-sdks): Python and TypeScript SDKs, and LangChain, LlamaIndex and CrewAI integrations.

## Links

[arche.fi](https://arche.fi?utm_source=github&utm_medium=org-profile) · [Docs](https://docs.arche.fi) · [Blog](https://arche.fi/blog?utm_source=github&utm_medium=org-profile) · [Newsletter](https://newsletter.arche.fi) · [Contact](https://arche.fi/contact?utm_source=github&utm_medium=org-profile)
