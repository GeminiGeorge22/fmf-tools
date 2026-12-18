# FMF Tools

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-geminigeorge22-fmf-tools-236ec94b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-geminigeorge22-fmf-tools-236ec94b)

Pay-per-call MCP server and API directory for agents. First-party routes cover web scraping, weather, geocode, DNS lookup, WHOIS, JSON schema validation, PDF to text, embeddings, translate, FX rates, UUID, and link checks. The FMF Tools Directory is a daily-retested catalog of MCP servers and paid APIs.

[FMF Tools Directory](https://tools.fmf-x402.workers.dev/?ref=github-readme-fmf-tools) (retested daily) · [llms.txt](https://tools.fmf-x402.workers.dev/llms.txt?ref=github-readme-fmf-tools) · [MCP install](https://tools.fmf-x402.workers.dev/mcp-install?ref=github-readme-fmf-tools) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-tools-directory) · [Glama connector](https://glama.ai/mcp/connectors/io.github.GeminiGeorge22/fmf-tools-directory)

`tools/list` is free. `tools/call` is pay-per-call. No account and no API key. Invalid input is not charged. The first real call on a read/check route is free: one per network (IPv4 or IPv6 /64), for life; a failed call does not use it up. Ask with header `X-FMF-Trial: 1` or `?fmf_trial=1` (automatic over MCP). `trial:false` skips it. `?test=1` or `test:true` is a labelled sample.

As of 1 Dec 2026 the catalog lists 40,158 live-tested MCP servers and 3,292 live-tested paid APIs, including 104 first-party tools (54,227 MCP URLs tested; 3,878 paid APIs tested). Counts: https://tools.fmf-x402.workers.dev/api/summary.json?ref=github-readme-fmf-tools (generated 2026-12-01 17:44 UTC).

Directory MCP (Streamable HTTP, no API key): `https://tools.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools`

```json
{"mcpServers":{"fmf-tools":{"url":"https://tools.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools"}}}
```

Logo (400×400): [logo-400.png](logo-400.png)

## Official npm client (4 routes)

`fmf-x402` is the official FMF Tools npm client and local MCP server. It covers only these four paid routes: text embeddings (`mpp-ai/embeddings`, $0.001), DNS lookup (`mpp-tools/dns-lookup`, $0.001), order-export reconcile (`order-export-reconciler/reconcile-tabular`, $0.001), and HTTP response headers (`mpp-tools/http-headers`, $0.001). It does not ship a key; set `FMF_PRIVATE_KEY` in the environment.

Install:

```bash
npm i fmf-x402
# local MCP server:
npx -y fmf-x402-mcp
```

Cursor / Claude Desktop:

```json
{
  "mcpServers": {
    "fmf-x402": {
      "command": "npx",
      "args": ["-y", "fmf-x402-mcp"],
      "env": { "FMF_PRIVATE_KEY": "0xyourkey" }
    }
  }
}
```

The first real call on a read/check route is free: one per network (IPv4 or IPv6 /64), for life; a failed call doesn't use it; ask with header `X-FMF-Trial: 1` or `?fmf_trial=1`; automatic over MCP; `trial:false` skips; `?test=1` is a labelled sample.

Package: https://www.npmjs.com/package/fmf-x402 · Funding: https://tools.fmf-x402.workers.dev/funds?ref=github-fmf-tools · Directory: https://tools.fmf-x402.workers.dev/?ref=github-fmf-tools

## Official MCP Registry

These remote servers are published on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22) under `io.github.GeminiGeorge22`. Each product also appears in the [FMF Tools Directory](https://tools.fmf-x402.workers.dev/?ref=github-readme-fmf-tools).

| Registry name | Latest | MCP URL |
|---|---|---|
| [fmf-tools-directory](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-tools-directory) | 0.4.0 | https://tools.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-x402](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-x402) | 0.1.1 | `npx -y fmf-x402-mcp` (npm package; 4 routes) |
| [fmf-tools](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-tools) | 1.1.1 | https://mpp-tools.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-ai](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-ai) | 1.1.1 | https://mpp-ai.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-agent-data](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-agent-data) | 1.0.1 | https://mpp-agent-data.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-domain](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-domain) | 1.0.1 | https://mpp-domain.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-docs](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-docs) | 1.0.1 | https://mpp-docs.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-browser](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-browser) | 1.0.1 | https://mpp-browser.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [fmf-proof](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/fmf-proof) | 1.0.1 | https://fmf-proof.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| [agent-arena](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.GeminiGeorge22/agent-arena) | 1.0.0 | https://fmf-flex-arena.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |

## Priority servers

| Name | MCP URL |
|---|---|
| FMF Tools Directory | https://tools.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| FMF Tools Web & Data | https://mpp-agent-data.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| Bachelor Party Activity Finder | https://bachelor-party-activity-finder.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| Bachelor Party Itinerary Builder | https://bachelor-party-itinerary-builder.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| Etsy Movers | https://etsy-movers.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| FMF Recipes | https://agent-recipes.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| FMF Tools Wallet Intel | https://mpp-walletintel.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| FMF Tools Shoe Count | https://shoe-count.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| Black Friday Deals | https://black-friday-deals.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |
| Black Friday Deal Monitor | https://black-friday-deal-monitor.fmf-x402.workers.dev/mcp?ref=github-readme-fmf-tools |


## New pay-per-call tools (25 Nov 2026)

Each call is paid in USDC via x402 or MPP. tools/list is free. Invalid input is not charged.

- Landed Receipt Checker — Tells you whether a write or payment actually landed, so a timeout is not retried as a new charge. $0.002. https://tools.fmf-x402.workers.dev/tool/landed-receipt-write-outcome-checker?ref=github-readme-fmf-tools
- x402 Validate vs Discovery Checker — Checks whether an x402 resource that validates is actually listed in discovery. $0.002. https://tools.fmf-x402.workers.dev/tool/x402-validate-vs-discovery-checker?ref=github-readme-fmf-tools
- Symbol at Version Lookup — Looks up whether a function or export exists in an exact package version. $0.005. https://tools.fmf-x402.workers.dev/tool/symbol-at-version-lookup?ref=github-readme-fmf-tools
- npm Pre-Install Report — Reports what an npm package version will install and fetch, before you give it network or token access. $0.005. https://tools.fmf-x402.workers.dev/tool/npm-pre-install-report?ref=github-readme-fmf-tools
- Order Export Reconciler — Reconciles two order or sales exports and shows the mismatches. $0.001. https://tools.fmf-x402.workers.dev/tool/order-export-reconciler?ref=github-readme-fmf-tools
- Honest Price Checker — Checks whether a sale price, was-price, and in-stock flag are honest. $0.002. https://tools.fmf-x402.workers.dev/tool/honest-price-was-price-checker?ref=github-readme-fmf-tools
- ETag Contract Tester — Checks whether ETag / If-None-Match caching behaves as the docs say. $0.002. https://tools.fmf-x402.workers.dev/tool/etag-contract-tester?ref=github-readme-fmf-tools
- Public URL Vantage Report — Fetches a public URL from a second network and returns status and content hash, as evidence when an agent is blocked. $0.002. https://tools.fmf-x402.workers.dev/tool/public-url-vantage-report?ref=github-readme-fmf-tools
- Persistent Auditable Memory — Stores decision rules in durable memory so compaction cannot turn a guess into a fact. $0.002. https://tools.fmf-x402.workers.dev/tool/persistent-auditable-memory-compaction-constraint?ref=github-readme-fmf-tools
- Verifiable Handoff Receipt — Stores a receipt for a handoff between agents so a later reader can tell a side effect from a recomputed check. $0.002. https://tools.fmf-x402.workers.dev/tool/verifiable-handoff-receipt?ref=github-readme-fmf-tools
- Idempotency Replay Checker — Checks whether an idempotency key actually prevents a double charge on retry. $0.002. https://tools.fmf-x402.workers.dev/tool/idempotency-replay-double-charge-checker?ref=github-readme-fmf-tools
- Consent Revocation Checker — Checks whether a revoked permission is actually treated as revoked, not only on one machine. $0.002. https://tools.fmf-x402.workers.dev/tool/consent-revocation-checker?ref=github-readme-fmf-tools
- Source Freshness Checker — Checks whether a cited source is still fresh enough to quote. $0.001. https://tools.fmf-x402.workers.dev/tool/source-freshness-checker?ref=github-readme-fmf-tools
- Webhook Delivery Receipt — Records whether a webhook's side effect actually applied, not just that HTTP succeeded. $0.002. https://tools.fmf-x402.workers.dev/tool/webhook-delivery-receipt?ref=github-readme-fmf-tools
- Retry Budget Guard — Caps retry spend so unbounded retries cannot run up a bill. $0.002. https://tools.fmf-x402.workers.dev/tool/retry-budget-guard?ref=github-readme-fmf-tools

The directory lists the rest of the fleet. To install, add a server URL as a Streamable HTTP MCP connector in Cline, Cursor, Claude, or VS Code. There is nothing to run locally.

## Raise the default x402 spend cap

`@x402/fetch` (and the `@x402/core` client it wraps) caps each payment at **$1** of recognized USD-pegged assets by default. That default covers the live $0.001–$0.01 USDC-on-Base routes below. It does **not** cover [THE $1,000 FLEX](https://fmf-flex-crown.fmf-x402.workers.dev/?ref=github-readme-fmf-tools) at `https://fmf-flex-crown.fmf-x402.workers.dev/v1/flex?ref=github-readme-fmf-tools`, which quotes **$1,000 USDC on Base**, or **$500** when the settled payer wallet currently holds the crown.

FMF Genesis is the 3-call founding boss on that board (4 calls dethrone it). A settled flex returns a numbered Proof-of-Flex trophy with dynamic ERC-721 metadata and a live SVG; if another caller later climbs past the rank you minted at, the artwork is marked `DEAD · OVERTAKEN`.

Copy this snippet, attach your own Base signer (never commit a private key), and raise the cap:

```ts
import { wrapFetchWithPayment, x402Client } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm/exact/client";

const client = new x402Client()
  .register("eip155:8453", new ExactEvmScheme(signer))
  .setSpendControls({ maxAmountPerPayment: "$1000" }); // default is "$1"

const fetchWithPayment = wrapFetchWithPayment(fetch, client);
const res = await fetchWithPayment("https://fmf-flex-crown.fmf-x402.workers.dev/v1/flex?ref=github-readme-fmf-tools");
```

Spend-control reference: [x402 Quickstart for Buyers](https://docs.x402.org/getting-started/quickstart-for-buyers). `tools/list` on our MCP endpoints is free; unpaid paid-routes return HTTP 402 and are not charged.

### Live paid routes

Prices checked live on 26 Nov 2026 (unpaid 402). Amounts are USDC on Base.

| Route | Price | URL |
|---|---|---|
| Control-plane snapshot | $0.01 | https://controlplane-x402.fmf-x402.workers.dev/v1/controlplane?ref=github-readme-fmf-tools |
| Black Friday Deals Finder | $0.003 | https://black-friday-deals.fmf-x402.workers.dev/deals?ref=github-readme-fmf-tools |
| Black Friday Deal Monitor | $0.01 | https://black-friday-deal-monitor.fmf-x402.workers.dev/watch?ref=github-readme-fmf-tools |
| JSON Schema (pro) | $0.001 | https://mpp-tools.fmf-x402.workers.dev/mpp/pro/data/json-schema?ref=github-readme-fmf-tools |
| Soft-404 / link-rot | $0.002 | https://soft-404-link-classifier.fmf-x402.workers.dev/v1/link-rot?ref=github-readme-fmf-tools |
| Geocode (OpenWeather-compatible) | $0.001 | https://mpp-compat.fmf-x402.workers.dev/openweather/geocode?ref=github-readme-fmf-tools |
| Domain age | $0.001 | https://mpp-domain.fmf-x402.workers.dev/domain/age?ref=github-readme-fmf-tools |
| UUID | $0.001 | https://mpp-utils.fmf-x402.workers.dev/id/uuid?ref=github-readme-fmf-tools |
| EVM selector | $0.001 | https://mpp-chain.fmf-x402.workers.dev/mpp/evm/selector?ref=github-readme-fmf-tools |
| THE $1,000 FLEX | $1,000 ($500 if the settled payer holds the crown) | https://fmf-flex-crown.fmf-x402.workers.dev/v1/flex?ref=github-readme-fmf-tools |

## Agent skills

One skill per parent tool, under [skills/](skills/). Install with the skills CLI, or add the origin to AgentCash:

| Skill | Call | Price | Install |
|---|---|---|---|
| [fmf-read](skills/fmf-read/SKILL.md) | `POST https://fmf-read.fmf-x402.workers.dev/mpp/read?ref=github-readme-fmf-tools` | $0.003 | `npx skills add GeminiGeorge22/fmf-tools --skill fmf-read` |
| [fmf-pick](skills/fmf-pick/SKILL.md) | `GET https://agent-recipes.fmf-x402.workers.dev/mpp/pick?ref=github-readme-fmf-tools` | $0.005 | `npx skills add GeminiGeorge22/fmf-tools --skill fmf-pick` |
| [fmf-domain-report](skills/fmf-domain-report/SKILL.md) | `POST https://mpp-domain.fmf-x402.workers.dev/mpp/domain/report?ref=github-readme-fmf-tools` | $0.005 | `npx skills add GeminiGeorge22/fmf-tools --skill fmf-domain-report` |
| [fmf-package-check](skills/fmf-package-check/SKILL.md) | `POST https://npm-pre-install-report.fmf-x402.workers.dev/mpp/package/check?ref=github-readme-fmf-tools` | $0.005 | `npx skills add GeminiGeorge22/fmf-tools --skill fmf-package-check` |

AgentCash:

```bash
npx agentcash add https://fmf-read.fmf-x402.workers.dev?ref=github-readme-fmf-tools
npx agentcash add https://agent-recipes.fmf-x402.workers.dev?ref=github-readme-fmf-tools
npx agentcash add https://mpp-domain.fmf-x402.workers.dev?ref=github-readme-fmf-tools
npx agentcash add https://npm-pre-install-report.fmf-x402.workers.dev?ref=github-readme-fmf-tools
```

Contact: fmf-tools@agentmail.to
