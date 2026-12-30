<div align="center">

<img src="assets/banner.png" alt="Check_d: intelligent endpoint and chain verification, by Cumulo" width="100%">

![Version](https://img.shields.io/badge/version-5.8-FFA500?labelColor=321A0C)
![Regions](https://img.shields.io/badge/regions-4-606C37?labelColor=321A0C)
![Checks](https://img.shields.io/badge/checks-every%205%20min-606C37?labelColor=321A0C)
![API](https://img.shields.io/badge/API-v1%2C%20no%20key-A86A24?labelColor=321A0C)

**[Live dashboards](https://cumulo.pro/services/check_d/)** &nbsp;·&nbsp; **[OpenAPI](https://endpoints-api.cumulo.com.es/v1/openapi.json)** &nbsp;·&nbsp; **[Scoring method](https://endpoints-api.cumulo.com.es/v1/scoring)** &nbsp;·&nbsp; **[MCP server](#-use-it-from-an-ai-assistant-mcp)** &nbsp;·&nbsp; **[Revision history](#-revision-history)**

</div>

**Intelligent endpoint and chain verification.** Check_d verifies the public endpoints of each blockchain and, by comparing them, the chain behind them. It shows which endpoints work, how well and why they fail, whether they all serve the same chain, and which ones deserve your trust. Every verdict comes with its evidence, measured from four regions with an open method.

People read it in the dashboards, software in the open API, and AI assistants through the MCP server. Check_d is built and operated by Cumulo.

---

## 🛡️ What Check_d verifies

### Each endpoint

The origin of Check_d and the base of everything else: real protocol requests to every listed endpoint, from four regions.

| Question | How it is verified | Where to read it |
|---|---|---|
| Does it work, and how fast? | Status by majority of regions, and latency from each one | `status`, `latencyByRegion` and `methods` |
| Is its data current? | Distance to the head of the chain | `lagBlocks` |
| Why does it fail? | Cause of each failure, by region | `failure` |
| Can it be trusted over time? | Days without incidents, downtime and last incident | `stability` and `availability` |
| Which one should I use? | Score from 0 to 100, with profiles for each use | `best` and `rank` |

### The chain behind them

| Question | How it is verified | Where to read it |
|---|---|---|
| Is the chain moving? | Chain halts, detected when most of the endpoints that answer stop advancing | `halt` in `/{chain}/summary` |
| Does everyone serve the same chain? | Chain id, and block hash at a common height against the majority, from each region | `network` and `integrity` of each endpoint |
| Has a source ever diverged? | Log of confirmed changes in block hash or chain id, on RPC endpoints since November 2026 | `/{chain}/events?type=integrity` |
| Is it the endpoint or the whole chain? | Incidents on RPC endpoints are marked when they start during a chain halt | `duringChainHalt` in `/{chain}/incidents` |
| Who can confirm an answer? | Sets of endpoints from different operators, and the network where each one is seen | `set` and `hosting` |

An endpoint that serves a different block hash or chain id is disqualified, however fast it is.

**What a verdict means:** agreement between independent observations, not a cryptographic proof. It describes each source at its last check. For high stakes, compare several sources yourself with `set`, or run your own node.

Which checks apply depends on the chain and the interface. See [Coverage](#-coverage).

---

## 🕓 Revision history

What changes in each version of Check_d, newest first. Each release adds a new entry.

| Version | Date | In short |
|---|---|---|
| **5.8** (current) | 27 December 2026 | Starknet mainnet and MCP server |
| **5.7** | 23 December 2026 | Latency and errors of each method |
| **5.6** | 22 December 2026 | Failure causes, track record and network of each endpoint |
| **5.5** | 30 November 2026 | EVM JSON-RPC in the API v1 |
| **5.4** | November 2026 | Score, new RPC measurements and public API v1 |
| **5.1** | 29 September 2026 | Asia-Pacific region |
| **5.0** | 4 September 2026 | CORS, TLS, timestamps and Smart Endpoint Selector |
| **4.1** | 3 August 2026 | Clearer errors and cleaner history |
| **4.0** | May 2026 | Direct REST checks and Europe region |
| **1 to 3** | 2024 and 2025 | First checkers |

<details open>
<summary><b>Version 5.8 (27 December 2026)</b></summary>

Starknet joins Check_d, with its own checks and score (`starknet-1.0`). The scoring methods of the other interfaces stay at 5.4 (RPC) and `evm-1.0` (EVM).

**➕ Added**
- Starknet mainnet: public JSON-RPC endpoints checked from four regions every 5 minutes.
- Block lag, history and old state, `starknet_getEvents`, WebSocket, CORS preflight, chain id, block hash integrity and JSON-RPC specification version.
- Latency and errors of five Starknet methods, including block traces.
- Score from 0 to 100, failure causes, track record and network for each Starknet endpoint.
- Endpoint selection, history, status check, badges and Prometheus metrics for Starknet in the API v1.
- RPC Scan, Status and Developers pages for Starknet.
- [MCP server](docs/mcp.md): Check_d data from AI assistants such as Claude or ChatGPT, Starknet included.

</details>

<details>
<summary><b>Version 5.7 (23 December 2026)</b></summary>

Each endpoint now shows how it performs method by method, not only on a light call. The scoring methods stay at 5.4 (RPC) and `evm-1.0` (EVM).

**➕ Added**
- Latency and errors of each method over the last 24 hours, by region. RPC: `block`, `block_results`, `validators`, `abci_query` and `tx_search`. EVM: `eth_blockNumber`, `eth_getBlockByNumber`, `eth_call` and `eth_getLogs`.
- Largest block range that `eth_getLogs` accepts on each EVM endpoint, tried up to 10,000 blocks.
- 99th percentile of latency (`p99`) by region in the history and in the reports.

**🔼 Improved**
- Level definitions now say that they always use the balanced profile.

</details>

<details>
<summary><b>Version 5.6 (22 December 2026)</b></summary>

Each endpoint now explains itself: why it fails, how long it has been stable and in which network it runs. The scoring methods stay at 5.4 (RPC) and `evm-1.0` (EVM).

**➕ Added**
- Cause of each failure, by region: DNS, connection, timeout, TLS, HTTP errors, stale data, wrong chain and others. Status events include it too.
- Track record per endpoint: days without incidents, last incident with its cause, and incidents and downtime over 7, 30 and 90 days.
- Network of each endpoint: autonomous system, provider and whether it sits behind a known proxy or CDN.
- `snapshot` route for RPC and EVM: health, summary, every endpoint and the ranking from one single collection, with the reason for each exclusion.
- Chain halts in progress, the state of each checker and the majority block hash.

**🔼 Improved**
- Exclusion reasons also available in the RPC ranking with `includeExcluded=true`.
- Clearer definitions in the OpenAPI specification.

</details>

<details>
<summary><b>Version 5.5 (30 November 2026)</b></summary>

EVM JSON-RPC endpoints of XRPL EVM join the API v1, with their own score (`evm-1.0`). The RPC scoring method stays at 5.4.

**➕ Added**
- EVM JSON-RPC interface in the API v1 for XRPL EVM mainnet and testnet, checked from four regions every 5 minutes.
- Block lag, history served, `eth_getLogs`, WebSocket, CORS preflight, chain id and block hash integrity for these endpoints.
- Score from 0 to 100 with a fifth profile for relayers.
- Endpoint selection, history, status check, badges and Prometheus metrics for EVM endpoints.

**🔼 Improved**
- EVM RPC Scan rebuilt on the API in the style of RPC Scan, with score and best pick per profile.
- Developers page with an EVM JSON-RPC section.

</details>

<details>
<summary><b>Version 5.4 (November 2026)</b></summary>

Scoring method 5.4. Includes the intermediate steps 5.2 and 5.3. The new measurements and the score apply to RPC endpoints.

**➕ Added**
- Score from 0 to 100 built on six perspectives, with an integrity gate, four profiles and five levels.
- Block lag, history served, search tests, WebSocket, CORS preflight, block hash integrity and application version.
- Declared archive endpoints checked and listed as separate entries.
- Public API v1 with OpenAPI specification: endpoint selection, history, reports (beta), events, status check, badges and Prometheus metrics.
- "Status over time" and "Developers" pages, and daily history kept for 400 days.
- Gnoland mainnet.

**🔼 Improved**
- Endpoint status decided by the majority of regions.
- Chain halts are not counted against availability.
- A region is left out for an endpoint hosted at the same site as that checker.
- Checks aligned every 5 minutes; expired and repeated results are discarded.
- RPC Scan redesigned: detail view, best pick, CSV export, dark mode and mobile view.

**➖ Removed or replaced**
- Status taken from a single region: replaced by the majority.
- Ordering by reliability and latency: replaced by the score in v1. The `best-rpc` and `rank-rpcs` URLs keep the previous ordering.

</details>

<details>
<summary><b>Version 5.1 (29 September 2026)</b></summary>

**➕ Added**
- Fourth monitoring region, Asia-Pacific (RPC and REST API).

**🔼 Improved**
- Global latency weighted by zone, so North America counts once.
- An endpoint with no data from a zone can no longer lead the ranking because of it.

</details>

<details>
<summary><b>Version 5.0 (4 September 2026)</b></summary>

**➕ Added**
- Last check and last success timestamps, and smoothed latency.
- CORS, TLS certificate and rate limit information.
- Smart Endpoint Selector (`best-rpc`, `rank-rpcs`, `best-api`, `rank-apis`).

**➖ Removed or replaced**
- Pruned or archive guessed from the earliest block height: replaced by the data declared by each operator.

</details>

<details>
<summary><b>Version 4.1 (3 August 2026)</b></summary>

**🔼 Improved**
- Clearer error detail for HTTP failures.
- Reliability history cleared for endpoints that are no longer listed.
- A broken endpoint list is shown as a configuration error instead of an empty table.

</details>

<details>
<summary><b>Version 4.0 (May 2026)</b></summary>

**➕ Added**
- Europe monitoring region.
- Aggregator cache and protection against overlapping check cycles.

**🔼 Improved**
- RPC checks through `GET /status`, with an 8 second timeout.
- No latency recorded for failed requests.

**➖ Removed or replaced**
- Browser based REST checks (Puppeteer): replaced by direct requests.

</details>

<details>
<summary><b>Version 1 to 3 (2024 and 2025)</b></summary>

**➕ Added**
- First RPC and REST API checkers.
- Grouping by chain, several regions and reliability history.

</details>

---

## 📊 Dashboards

**[RPC Scan](https://cumulo.pro/services/cosmos/rpcscan):** score, lag and latency per region, with the current best pick.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rpc-scan-dark.png">
  <img src="assets/rpc-scan-light.png" alt="RPC Scan table for Cosmos Hub with score, lag and latency per region" width="100%">
</picture>

<details>
<summary><b>Endpoint detail:</b> every check behind the score and the profiles it suits</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/endpoint-detail-dark.png">
  <img src="assets/endpoint-detail-light.png" alt="Detail view of one endpoint with all checks and score parts" width="100%">
</picture>

</details>

<details>
<summary><b>Status over time:</b> network overview and daily availability per endpoint</summary>
<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/status-dark.png">
  <img src="assets/status-light.png" alt="Status over time page with network overview and 30 day availability" width="100%">
</picture>

</details>

<sub>Cosmos Hub mainnet, December 2026.</sub>

---

## 🌐 How it works

Independent checkers in the **United States, France, Spain and Asia-Pacific** query every listed endpoint. An aggregator merges the regional results, decides each status and publishes them through the API and the dashboards.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.png">
  <img src="assets/how-it-works-light.png" alt="Endpoint lists feed the regional checkers in the United States, France, Spain and Asia-Pacific, which query the public endpoints. An aggregator sets the majority status and the score and publishes them to the API, the dashboards, badges and Prometheus." width="100%">
</picture>

| Checker | Request | Regions | Frequency |
|---|---|---|---|
| RPC (CometBFT) | `GET /status`, plus the deeper checks below | US, EU, ES, AS | 5 minutes |
| REST API (Cosmos SDK) | `GET /cosmos/auth/v1beta1/bech32` | US, EU, ES, AS | 5 minutes |
| EVM JSON-RPC in API v1 (XRPL EVM) | `eth_chainId` and `eth_blockNumber`, plus the deeper checks below | US, EU, ES, AS | 5 minutes |
| Starknet JSON-RPC in API v1 | `starknet_chainId` and `starknet_blockNumber`, plus the deeper checks below | US, EU, ES, AS | 5 minutes |
| EVM JSON-RPC, basic check | `eth_blockNumber` | US, EU, ES | 1 hour |

The region codes are `US` (United States), `EU` (France), `ES` (Spain) and `AS` (Asia-Pacific).

### Status

| RPC status | Meaning |
|---|---|
| Synced | Answers, is not catching up and its latest block is less than 5 minutes old |
| Not Synced | Answers, but is catching up or its latest block is older |
| Error | No valid answer |

EVM and Starknet endpoints in the API v1 use the same three states: Error also covers a wrong chain id, and Not Synced also covers more than 50 blocks behind.

RPC, EVM and Starknet endpoints in the API v1 take the status reported by the majority of regions. REST API and basic EVM checks report working or not.

### Latency

Latency is measured from request to valid response, and failed requests record none. For RPC, REST API, and API v1 EVM and Starknet endpoints, the global figure averages three zones (North America, Europe and Asia), so the two European regions count once, and a smoothed value reduces the effect of single spikes.

---

## 🔎 What it measures on RPC endpoints

| Measurement | What it tells | Frequency |
|---|---|---|
| Status and latency | Whether it answers, and how fast from each region | 5 minutes |
| Block lag | Estimated from the age of the latest block | 5 minutes |
| History | Blocks served by the node, and declared archive endpoints | 30 minutes |
| Searches | `tx_search`, search by event and `block_results`, on a recent block with known transactions | 30 minutes |
| WebSocket | Connection, first block header, delay and missed blocks | 30 minutes |
| Browser access | CORS, including the `OPTIONS` preflight | 30 minutes |
| TLS | Certificate validity and expiry | 1 hour |
| Each method | Time and errors of `block`, `block_results`, `validators`, `abci_query` and `tx_search` | 30 minutes (`block`, 1 hour) |
| Integrity | Block hash against the majority at a common height, and chain id | 30 minutes |
| Application version | Compared with the one most used on the chain | 30 minutes |

- A check that does not apply to a chain, or cannot be measured, is left out and never guessed.
- Results that cannot be refreshed expire.
- Rate limit headers are shown when a server sends them.
- Archive RPC endpoints are the ones their operator declares as such.

### EVM JSON-RPC endpoints (XRPL EVM)

| Measurement | What it tells | Frequency |
|---|---|---|
| Status and latency | Whether it answers with the right chain id, and how fast from each region | 5 minutes |
| Block lag | Blocks behind the highest head seen on the chain | 5 minutes |
| History | Blocks served, old state (a balance at block 2) and block 1 | 5 minutes |
| Logs | `eth_getLogs` over a small recent range | 5 minutes |
| Log range | Largest range accepted by `eth_getLogs`: 100, 1,000 or 10,000 blocks | 6 hours |
| Each method | Time and errors of `eth_blockNumber`, `eth_getBlockByNumber`, `eth_call` and `eth_getLogs` | 30 minutes |
| WebSocket | Connection, block headers through `eth_subscribe` `newHeads`, delay and missed blocks | 5 minutes |
| Browser access | CORS, including the `OPTIONS` preflight | 5 minutes |
| TLS | Certificate validity and expiry | 1 hour |
| Integrity | Chain id, and block hash against the majority at a common height | 5 minutes |

The WebSocket address comes from the endpoint list and is published as `ws_url` only when it delivers block headers.

### Starknet JSON-RPC endpoints

| Measurement | What it tells | Frequency |
|---|---|---|
| Status and latency | Whether it answers with the right chain id, and how fast from each region | 5 minutes |
| Block lag | Blocks behind the highest head seen on the chain | 5 minutes |
| Events | `starknet_getEvents` over 10 recent blocks | 5 minutes |
| Integrity | Chain id, and block hash against the majority at a common height | 5 minutes |
| History | Old state and block 0 | 30 minutes |
| WebSocket | Connection, block headers through `starknet_subscribeNewHeads`, delay and missed blocks | 30 minutes |
| Browser access | CORS, including the `OPTIONS` preflight | 30 minutes |
| Each method | Time and errors of `starknet_blockNumber`, `starknet_call`, `starknet_getEvents`, `starknet_getBlockWithTxHashes` and `starknet_traceBlockTransactions` | 30 minutes |
| Specification version | Version of the Starknet JSON-RPC specification. Shown as information, it does not score | 30 minutes |
| TLS | Certificate validity and expiry | 1 hour |

Only endpoints that work without a key are listed.

---

## 🏅 Score

Each RPC endpoint, and each EVM and Starknet endpoint in the API v1, gets a score from 0 to 100. They share the six perspectives and the levels; the EVM and Starknet scores are versioned apart (`evm-1.0` and `starknet-1.0`).

| Perspective | Question | Balanced | Wallet | Indexer | Backend | Relayer (EVM) |
|---|---|---|---|---|---|---|
| Availability | Is it there, steadily? | 25 | 25 | 20 | 35 | 35 |
| Freshness | Does it have the latest data? | 20 | 25 | 15 | 25 | 30 |
| Speed | Does it answer fast from where I am? | 20 | 25 | 10 | 10 | 5 |
| Depth | How much history and which searches? | 15 | 5 | 35 | 10 | 5 |
| Capabilities | Which interfaces can I use? | 10 | 15 | 15 | 10 | 20 |
| Operation | Is it well maintained? | 10 | 5 | 5 | 10 | 5 |

| Level | Rule |
|---|---|
| Reference | 90 or more, with integrity passed, at least 99% availability (statistical lower bound, 30 days) and every perspective measured on the chain |
| Solid | 75 or more |
| Usable | 50 to 74.9 |
| Degraded | Under 50, or integrity failed |
| Insufficient data | Less than 3 days of samples |

- **Availability** covers the last 30 days. Chain halts are not counted against it.
- **Integrity** adds no points: a different block hash or chain id disqualifies the endpoint.
- **Profiles:** Wallet requires CORS and a valid certificate. Indexer requires transaction search (`eth_getLogs` on EVM, `starknet_getEvents` on Starknet) and enough history. Relayer requires `eth_getLogs`.
- **Coverage:** each score shows how much of it was measured.

The formulas are published at [/v1/scoring](https://endpoints-api.cumulo.com.es/v1/scoring), generated by the same code that computes the scores. The weights are an editorial choice by Cumulo, not an industry standard.

---

## 🧭 Context for each endpoint

The score says how good an endpoint is. These three fields of the API v1 say why it fails, how it has behaved and where it runs. They apply to RPC, EVM and Starknet endpoints and do not change the score or the order.

| Field | Question | Content |
|---|---|---|
| `failure` | Why does it fail? | Cause and HTTP code, overall and by region. `null` when every region sees it healthy |
| `stability` | Has it been steady? | Days without incidents, last incident and its cause, and incidents and downtime over 7, 30 and 90 days |
| `hosting` | Where does it run? | Autonomous system, provider, and the proxy or CDN in front of it, if a known one is seen |

- **Causes:** `dns`, `connection`, `timeout`, `tls`, `http_5xx`, `http_blocked`, `http_other`, `invalid_response`, `rpc_error`, `wrong_chain`, `stale`, `syncing` and `unknown`.
- **Windows:** each one says whether it is `complete`, so a recent endpoint is not mistaken for a proven one.
- **Networks:** useful to choose a fallback on a different provider. Behind a proxy, the network shown is the one of the proxy. The `hosting` field does not include IP addresses. Autonomous system data comes from Team Cymru.

---

## ⚡ Speed of each method

A node can be quick with a light call and slow when it reads blocks, state or transactions. The `methods` field of the API v1 shows each one apart, for RPC, EVM and Starknet endpoints. It does not change the score or the order.

| Value | Meaning |
|---|---|
| `ok` | Whether the last measurement worked. `false` also when the operator does not offer that method |
| `ms`, `p95Ms` | Median and 95th percentile over the last 24 hours |
| `byRegion` | Median from each region |
| `errorRate`, `samples` | Percentage of failed measurements, and how many were taken |
| `reason` | Why the last failure happened |

- **Same question for everyone:** every endpoint of a chain is asked for the same block, and the answer is checked.
- **Only the work of the node:** the time starts with the connection already open, so it is lower than the general latency and the two are not comparable.
- **Light on operators:** a few requests every 30 minutes, one at a time, that stop at the first rate limit.

On EVM endpoints, `logsRange` adds the largest block range accepted by `eth_getLogs`. With `complete: true` the limit is that range or higher.

---

## ✅ What to check before choosing an endpoint

| Question | Where to look |
|---|---|
| Is it fast from where my users are? | `latencyByRegion`, and `p50`, `p95` and `p99` in `history` |
| Is it fast with the calls I make? | `methods` |
| Is its data current and correct? | `lagBlocks` and `integrity` |
| Has it been steady? | `stability`, `availability` and `incidents` |
| Does it keep the history I need? | `retentionBlocks`, `search`, `history` on EVM and Starknet, and `logsRange` on EVM |
| Can I use it from a browser or with subscriptions? | `corsPreflight`, `tls` and `wsProbe` |
| Which one do I use as a fallback? | `set`, which picks different operators, and `hosting` |

Price, support and capacity under load depend on the agreement with each provider. Check_d does not run load tests against public endpoints.

---

## 🤝 Fair measurement

- A checker is not used for an endpoint hosted at the same site, and the response lists the excluded region.
- Endpoints operated by Cumulo are labelled and scored with the same rules as every other endpoint.
- Events and incidents are recorded only once confirmed, and an outage of one of our regions is not counted as an endpoint incident.

---

## 🔌 Public API v1

Base URL: `https://endpoints-api.cumulo.com.es/v1`. Cosmos chains and Gnoland have RPC routes, XRPL EVM mainnet and testnet also have EVM JSON-RPC routes, and Starknet mainnet and testnet have their own. `/chains` lists the interfaces of each chain.

No API key, open CORS and about 60 requests per minute per IP (status checks and badges allow more). Beyond the limit the answer is `429` with a `Retry-After` header. Inside v1, fields are only added, never renamed or removed.

| Route | Returns |
|---|---|
| `/chains` | Monitored chains and their ids |
| `/{chain}/summary` | Totals, latency by region and median lag |
| `/{chain}/rpc/endpoints` | Every endpoint with all its measurements (`/{id}` for one) |
| `/{chain}/rpc/best` | One endpoint |
| `/{chain}/rpc/rank` | Healthy endpoints in order |
| `/{chain}/rpc/set` | Endpoints from different operators, to compare answers |
| `/{chain}/rpc/snapshot` | Health, summary, endpoints, ranking and exclusion reasons, all from the same collection |
| `/{chain}/rpc/endpoints/{id}/history` | Availability and latency percentiles (`p50`, `p95` and `p99`) |
| `/{chain}/rpc/endpoints/{id}/daily` | Day by day series |
| `/{chain}/report` | Monthly, quarterly or custom report, JSON or CSV (beta) |
| `/{chain}/events` | Changes in status, capabilities, versions and chain halts |
| `/{chain}/incidents` | Periods when an endpoint was not healthy |
| `/{chain}/upgrades` | Versions, adoption and recovery after halts |
| `/{chain}/rpc/endpoints/{id}/status` | `200` if healthy, `503` if not, for uptime monitors |
| `/{chain}/rpc/endpoints/{id}/badge.svg` | Badge: status, uptime, latency or lag |
| `/metrics`, `/{chain}/metrics` | Prometheus metrics |
| `/health`, `/scoring`, `/openapi.json` | Service health, method and specification |

For `xrplevm-mainnet` and `xrplevm-testnet`, the endpoint routes (list and detail, `best`, `rank`, `set`, `snapshot`, `history`, `daily`, `status` and `badge.svg`) also exist with `evm` in place of `rpc`. `/chains`, `summary`, `metrics` and `/scoring` include the EVM data. Reports, events, incidents and upgrades cover RPC endpoints.

For `starknet-mainnet` and `starknet-testnet`, the same endpoint routes exist with `starknet` in place of `rpc`. `/chains`, `summary`, `metrics` and `/scoring` include the Starknet data.

### Choosing an endpoint

| Filter | Values |
|---|---|
| `preset` | `balanced` (default), `wallet`, `indexer`, `backend`. EVM also: `relayer` |
| `region` | `US`, `EU`, `ES`, `AS`. `CA`, used until December 2026, is still accepted and answered as `US` |
| `need` | RPC: `ws`, `cors`, `tls`, `search`, `events`, `fullhistory`, `archive`<br>EVM: `ws`, `cors`, `tls`, `logs`, `fullhistory` (block 1), `archive` (old state)<br>Starknet: `ws`, `cors`, `tls`, `events`, `fullhistory` (block 0), `archive` (old state) |
| `maxLag` | Maximum blocks behind |
| `minUptime` | Minimum 30 day uptime percentage |
| `limit`, `size` | Number of results (`limit` in `rank` and `snapshot`, `size` in `set`) |
| `includeExcluded=true` | Adds the endpoints left out of the RPC `rank` and why. `snapshot` always includes them |
| `sort=latency` | Order by reliability and latency instead of score |

```text
# Three endpoints for a browser wallet in Europe
GET https://endpoints-api.cumulo.com.es/v1/cosmos-mainnet/rpc/rank?preset=wallet&region=EU&need=cors,ws&maxLag=3&limit=3

# Best XRPL EVM endpoint for a relayer, with working logs
GET https://endpoints-api.cumulo.com.es/v1/xrplevm-mainnet/evm/best?preset=relayer&need=logs

# Best Starknet endpoint with working events
GET https://endpoints-api.cumulo.com.es/v1/starknet-mainnet/starknet/best?need=events

# Everything about Cosmos Hub endpoints in one response
GET https://endpoints-api.cumulo.com.es/v1/cosmos-mainnet/rpc/snapshot
```

Rankings reflect the latest check, so keep a fallback endpoint. The API does not proxy requests.

### Live badges

Cumulo's own Cosmos Hub endpoint, measured with the same rules as every other one:

![status](https://endpoints-api.cumulo.com.es/v1/cosmos-mainnet/rpc/endpoints/cumulo/badge.svg?metric=status)
![uptime](https://endpoints-api.cumulo.com.es/v1/cosmos-mainnet/rpc/endpoints/cumulo/badge.svg?metric=uptime)
![lag](https://endpoints-api.cumulo.com.es/v1/cosmos-mainnet/rpc/endpoints/cumulo/badge.svg?metric=lag)

Add one to your own README:

```markdown
![status](https://endpoints-api.cumulo.com.es/v1/{chain}/rpc/endpoints/{id}/badge.svg?metric=status)
```

---

## 🤖 Use it from an AI assistant (MCP)

The Check_d MCP server lets assistants such as Claude or ChatGPT answer with live Check_d data: which RPC to use and why, how the public RPCs of a chain compare, whether the chain is healthy, and which operators can confirm a block. It is read-only and needs no key.

| | |
|---|---|
| URL | `https://mcp.cumulo.com.es/checkd` |
| Transport | Streamable HTTP, no authentication |
| Chains | Mainnets of Cosmos Hub, Celestia, XRPL EVM (CometBFT and EVM), Gnoland and Starknet. Testnets of the first four |
| Limit | 60 calls per minute per IP |

| Tool | Answers |
|---|---|
| `list_chains` | Which chains and interfaces are covered? |
| `get_best_endpoint` | Which RPC should I use now, and what are the alternatives? |
| `get_rpc_ranking` | How do the public RPCs of a chain compare? |
| `explain_ranking` | Why does an endpoint have that score or position? |
| `get_chain_health` | Are there healthy RPCs from independent operators on this chain? |
| `get_quorum_set` | Which RPCs from different operators can I use to cross-check data? |

Add it to Claude Code:

```bash
claude mcp add --scope user --transport http cumulo-checkd https://mcp.cumulo.com.es/checkd
```

Or install it in VS Code:

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_server-606C37?labelColor=321A0C)](https://insiders.vscode.dev/redirect/mcp/install?name=cumulo-checkd&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.cumulo.com.es%2Fcheckd%22%7D)

Any other client that supports remote MCP servers connects with the same URL. The [connection guide](docs/mcp.md) has the steps for VS Code, GitHub Copilot, Cursor, Windsurf, Claude, ChatGPT, Codex, Gemini CLI and OpenCode. The [MCP folder](mcp/README.md) has a real answer, the limitations, the [privacy policy](mcp/PRIVACY.md) and the [security policy](mcp/SECURITY.md). Then ask, for example:

- "Is Celestia healthy right now?"
- "Give me an XRPL EVM RPC for MetaMask."
- "Why is the first Celestia RPC ranked first?"
- "Which Starknet RPC should I use for a browser wallet?"
- "Give me three Cosmos Hub RPCs from different operators to cross-check a block."

---

## 🏆 Smart Endpoint Selector

For new integrations use `best`, `rank` and `set` in [API v1](#-public-api-v1). The earlier routes remain available and keep their ordering (healthy endpoints by 7 day reliability, then smoothed latency):

| Route | Returns |
|---|---|
| `https://aggregate-rpcs.cumulo.com.es/best-rpc?chain={chain}` | Top RPC endpoint |
| `https://aggregate-rpcs.cumulo.com.es/rank-rpcs?chain={chain}` | Ranked RPC list |
| `https://aggregate-apis.cumulo.com.es/best-api?chain={chain}` | Top REST API endpoint |
| `https://aggregate-apis.cumulo.com.es/rank-apis?chain={chain}` | Ranked REST API list |

`chain` is the name used in [`chains.json`](https://raw.githubusercontent.com/Cumulo-pro/Cumulo-Front-Chain/refs/heads/main/chains.json), URL encoded (for example `Cosmos+mainnet`). Add `&region=US`, `EU`, `ES` or `AS` to order by one region.

Full results of each checker:

- RPC: `https://aggregate-rpcs.cumulo.com.es/aggregate-rpcs`
- REST API: `https://aggregate-apis.cumulo.com.es/aggregate-apis`
- EVM JSON-RPC: `https://aggregate-evm-rpcs.cumulo.com.es/aggregate-evm`

---

## 📍 Coverage

Every dashboard and developers page is also gathered in the [Check_d portal](https://cumulo.pro/services/check_d/).

| Chain | v1 chain id | RPC | REST API | EVM JSON-RPC |
|---|---|---|---|---|
| Cosmos Hub mainnet | `cosmos-mainnet` | [RPC Scan](https://cumulo.pro/services/cosmos/rpcscan), [Status](https://cumulo.pro/services/cosmos/endpoints-status) | [API Scan](https://cumulo.pro/services/cosmos/apiscan) | |
| Cosmos Hub testnet | `cosmos-testnet` | [RPC Scan](https://cumulo.pro/services/cosmos_testnet/rpcscan), [Status](https://cumulo.pro/services/cosmos_testnet/endpoints-status) | [API Scan](https://cumulo.pro/services/cosmos_testnet/apiscan) | |
| Celestia mainnet | `celestia-mainnet` | [RPC Scan](https://cumulo.pro/services/celestia/rpcscan), [Status](https://cumulo.pro/services/celestia/endpoints-status) | [API Scan](https://cumulo.pro/services/celestia/apiscan) | |
| Celestia testnet (Mocha) | `celestia-testnet` | [RPC Scan](https://cumulo.pro/services/celestia_mocha/rpcscan), [Status](https://cumulo.pro/services/celestia_mocha/endpoints-status) | [API Scan](https://cumulo.pro/services/celestia_mocha/apiscan) | |
| XRPL EVM mainnet | `xrplevm-mainnet` | [RPC Scan](https://cumulo.pro/services/xrplevm_mainnet/rpcscan), [Status](https://cumulo.pro/services/xrplevm_mainnet/endpoints-status) | [API Scan](https://cumulo.pro/services/xrplevm_mainnet/apiscan) | [EVM RPC Scan](https://cumulo.pro/services/xrplevm_mainnet/rpc_scan_evm), API v1 |
| XRPL EVM testnet | `xrplevm-testnet` | [RPC Scan](https://cumulo.pro/services/xrplevm/rpcscan), [Status](https://cumulo.pro/services/xrplevm/endpoints-status) | [API Scan](https://cumulo.pro/services/xrplevm/apiscan) | [EVM RPC Scan](https://cumulo.pro/services/xrplevm/rpc_scan_evm), API v1 |
| Dymension mainnet | `dymension-mainnet` | [RPC Scan](https://cumulo.pro/services/dymension/rpcscan) | [API Scan](https://cumulo.pro/services/dymension/apiscan) | [Basic check](https://cumulo.pro/services/dymension/rpc_scan_evm) |
| Gnoland mainnet | `gnoland-mainnet` | [RPC Scan](https://cumulo.pro/services/gnoland/rpcscan), [Status](https://cumulo.pro/services/gnoland/endpoints-status) | | |
| Gnoland testnet | `gnoland-testnet` | [RPC Scan](https://cumulo.pro/services/gnoland_testnet/rpcscan), [Status](https://cumulo.pro/services/gnoland_testnet/endpoints-status) | | |
| Starknet mainnet | `starknet-mainnet` | [RPC Scan](https://cumulo.pro/services/starknet/rpcscan), [Status](https://cumulo.pro/services/starknet/endpoints-status) | | |
| Starknet testnet (Sepolia) | `starknet-testnet` | [RPC Scan](https://cumulo.pro/services/starknet_testnet/rpcscan), [Status](https://cumulo.pro/services/starknet_testnet/endpoints-status) | | |
| Monad mainnet and testnet | | | | Basic check |

Which deeper checks apply depends on the chain. Starknet has its [own checks](#starknet-json-rpc-endpoints); for the rest:

| Check | Chains |
|---|---|
| History, searches, CORS preflight, integrity | All RPC chains |
| `tx_search` and search by event | All RPC chains except Gnoland, which has `block_results` |
| Block lag | All RPC chains except Dymension |
| Application version | All RPC chains except Gnoland |
| WebSocket | Cosmos Hub, Celestia and XRPL EVM |

---

## ➕ Add or update an endpoint

Endpoint lists are public JSON files. Open a pull request on the file of your chain:

| Chain | List |
|---|---|
| Cosmos Hub | [mainnet](https://github.com/Cumulo-pro/cumulo-cosmoshub-infra/blob/main/data/validators.json), [testnet](https://github.com/Cumulo-pro/cumulo-cosmoshub-infra/blob/main/data/validators_testnet.json) |
| Celestia | [mainnet](https://github.com/Cumulo-pro/Cumulo-Front-Chain/blob/main/Celestia/data/validators.json), [testnet](https://github.com/Cumulo-pro/Cumulo-Front-Chain/blob/main/Celestia/data/validators_mocha-5.json) |
| XRPL EVM | [mainnet](https://github.com/Cumulo-pro/xrplevmTools/blob/main/data/validators_mainnet.json), [testnet](https://github.com/Cumulo-pro/xrplevmTools/blob/main/data/validators_testnet.json) |
| Dymension | [mainnet](https://github.com/Cumulo-pro/Cumulo-Front-Chain/blob/main/Dymension/data/validators.json) |
| Gnoland | [mainnet](https://github.com/Cumulo-pro/cumulo-gnoland-infra/blob/main/data/validators_mainnet.json), [testnet](https://github.com/Cumulo-pro/cumulo-gnoland-infra/blob/main/data/validators_testnet.json) |
| Starknet | [mainnet](https://github.com/Cumulo-pro/starknet_tools/blob/main/data/validators.json), [testnet](https://github.com/Cumulo-pro/starknet_tools/blob/main/data/validators_testnet.json) |
| Monad | [mainnet](https://github.com/Cumulo-pro/cumulo-monad-infra/blob/main/data/validators_mainnet_monad.json), [testnet](https://github.com/Cumulo-pro/cumulo-monad-infra/blob/main/data/validators_testnet_monad.json) |

```json
{
  "name": "ProviderName",
  "rpc": "https://rpc.example.com",
  "archive_rpc": "https://rpc-archive.example.com",
  "api": "https://api.example.com",
  "evm": "https://evm.example.com",
  "evm_ws": "wss://evm-ws.example.com"
}
```

Fill in only the fields you offer (`evm_ws` is used for XRPL EVM). On Starknet use `rpc` for the JSON-RPC address and `websocket` for the WebSocket. Changes are picked up in the following check cycles.

---

## 🩺 Troubleshooting

| Symptom | What to check |
|---|---|
| Works in a browser but shows Error | Blocked data centre addresses (403), rate limits or answers slower than 8 seconds. Test `GET {rpc}/status`, or `starknet_chainId` on Starknet |
| REST API shows Error | `/cosmos/auth/v1beta1/bech32` must be exposed |
| CORS shown as not enabled or failing | `Access-Control-Allow-Origin` must be `*` or `https://cumulo.pro`. Browser access also needs the `OPTIONS` preflight to pass |
| A chain list is empty or shows "Config Error" | The JSON file of the chain has a syntax error |
| New endpoint shows Insufficient data | Normal during the first 3 days |
| An EVM or Starknet endpoint has no `ws_url` | Add `evm_ws` (EVM) or `websocket` (Starknet) to the list. The WebSocket must deliver block headers |

---

## 💬 Feedback

Feedback from validators, wallet and dApp developers, indexers and other operators is welcome. Please open an issue in this repository.

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
