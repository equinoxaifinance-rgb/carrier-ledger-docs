# Carrier Ledger by Steel Lantern

Look up U.S. trucking companies and freight brokers in FMCSA public records before you book or pay them. Every fact cites the FMCSA dataset it came from.

- Website: https://carrierledger.steellantern.com
- Remote MCP server (Streamable HTTP, no sign-in): `https://carrierledger.steellantern.com/mcp`
- [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=io.github.steel-lantern%2Fcarrier-ledger): `io.github.steel-lantern/carrier-ledger`

This repository contains setup instructions and the public registry entry. The service runs on Steel Lantern. If you already use the URL above, keep it. No reinstall is needed.

## Tools

All three tools are read-only. They never return phone numbers or email addresses.

| Tool | What it does |
|---|---|
| `lookup_carrier` | Looks up one carrier or broker by USDOT number (for example `2544963`) or MC number (for example `MC-885837`). Returns operating authority, liability insurance and bond on file, suspension or revocation notices, and plain-English red flags, each with its FMCSA dataset. |
| `check_carrier_list` | Checks up to 25 carriers or brokers at once (USDOT numbers, or up to 10 MC numbers) and returns each one's most important red flag, urgent ones first. |
| `recent_suspension_notices` | Lists recent suspension and revocation notices with the dates they were served and when they take effect. A notice alone does not tell you whether the carrier is still authorized today. |

## Add it to your client

VS Code / GitHub Copilot (`.vscode/mcp.json`):

```json
{
  "servers": {
    "carrier-ledger": {
      "type": "http",
      "url": "https://carrierledger.steellantern.com/mcp"
    }
  }
}
```

Any other MCP client: add a remote (Streamable HTTP) server with the URL above. No key is needed.

## Example prompts

- "Check carrier USDOT 2544963 before I book them for a load."
- "Screen this shortlist for red flags: 2544963, 80806"
- "Which carriers did FMCSA recently serve suspension notices to? Show 5."

## Where the data comes from

Carrier Ledger links each fact to a public FMCSA dataset on data.transportation.gov. Publication schedules vary. Check the record date before relying on a result.

## Limits

- U.S. FMCSA records only.
- It is not a carrier rating and not a vetting decision. It gives your team the facts faster.
- Not affiliated with FMCSA or the U.S. DOT.

## Pricing

All three MCP tools are free. To get alerts when a carrier's record changes, [start a watchlist or compare plans](https://carrierledger.steellantern.com/pricing). Free covers 5 carriers. Pro covers 250 and Team covers 2,000. The pricing page shows current monthly and annual rates, trial terms and usage limits.

## Links

- Privacy: https://carrierledger.steellantern.com/privacy
- Terms: https://carrierledger.steellantern.com/terms
- Support: https://carrierledger.steellantern.com/support
