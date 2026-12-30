<div align="center">

<img src="assets/banner.png" alt="Check_d MCP: endpoint and chain verification for AI assistants" width="100%">

![Version](https://img.shields.io/badge/version-0.8.1-FFA500?labelColor=321A0C)
![Transport](https://img.shields.io/badge/transport-Streamable_HTTP-606C37?labelColor=321A0C)
![Access](https://img.shields.io/badge/access-read--only-606C37?labelColor=321A0C)
![Sign-in](https://img.shields.io/badge/sign--in-none-A86A24?labelColor=321A0C)

**[Connect](#-connect)** &nbsp;·&nbsp; **[Tools](#%EF%B8%8F-tools)** &nbsp;·&nbsp; **[Full connection guide](../docs/mcp.md)** &nbsp;·&nbsp; **[Live dashboards](https://cumulo.pro/services/check_d/)** &nbsp;·&nbsp; **[Privacy](PRIVACY.md)**

</div>

**Endpoint and chain verification for AI assistants.** Ask which public RPC to use and get a measured answer, with the evidence behind it. Your assistant can also compare every RPC of a chain, check whether the chain is healthy and find operators to confirm a block.

This is a hosted, read-only MCP server with live data from [Check_d](../README.md), which verifies public blockchain infrastructure from four regions: the United States, France, Spain and Asia-Pacific. It is free and needs no key, account or installation.

| | |
|---|---|
| **URL** | `https://mcp.cumulo.com.es/checkd` |
| **Transport** | Streamable HTTP |
| **Authentication** | None |
| **Chains** | Mainnets and testnets of Cosmos Hub, Celestia, XRPL EVM (CometBFT and EVM), Gnoland and Starknet |
| **Limit** | 60 calls per minute per IP |
| **Official MCP Registry** | `es.com.cumulo/checkd` |

---

## 🔌 Connect

### VS Code and GitHub Copilot

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_server-606C37?labelColor=321A0C)](https://insiders.vscode.dev/redirect/mcp/install?name=cumulo-checkd&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.cumulo.com.es%2Fcheckd%22%7D)

To share it with a team, save this as `.mcp.json` in the root of the repository:

```json
{
  "mcpServers": {
    "cumulo-checkd": {
      "type": "http",
      "url": "https://mcp.cumulo.com.es/checkd",
      "tools": ["*"]
    }
  }
}
```

### GitHub Copilot CLI

```bash
copilot mcp add --transport http cumulo-checkd https://mcp.cumulo.com.es/checkd
```

### Claude Code

```bash
claude mcp add --scope user --transport http cumulo-checkd https://mcp.cumulo.com.es/checkd
```

### Codex

```bash
codex mcp add cumulo-checkd --url https://mcp.cumulo.com.es/checkd
```

### Other clients

Any client that supports remote MCP servers connects with the same URL. The [connection guide](../docs/mcp.md) has the steps for Cursor, Windsurf, Claude on the web, ChatGPT, Gemini CLI and OpenCode, with troubleshooting.

---

## 💬 Try it

- "Which Celestia RPC should I use?"
- "Give me an XRPL EVM RPC for MetaMask."
- "Why is the first Cosmos Hub RPC ranked first?"
- "Is Gnoland healthy right now?"
- "Which Celestia testnet RPC should I use?"
- "Give me three Cosmos Hub RPCs from different operators to cross-check a block."

Text returned by `get_best_endpoint` for Celestia on 28 December 2026 (live data, so your answer will differ):

```text
Celestia: https://celestia-mainnet-rpc.itrocket.net (itrocket, Reference) verdict use; chain healthy.
Guidance: low stakes use, high stakes verify_minimum_quorum. 20 eligible of 26 candidates; 2 alternative(s) from other operators.
Track record: 42.1 days without incidents; 0 incident(s) in the 42.1 days observed. Observed network: behind proxy Cloudflare (ASN 13335). The network of the underlying RPC host is unknown.
Cumulo certifies the source at its last check, not the data read from it afterwards.
```

---

## 🛠️ Tools

| Tool | Answers |
|---|---|
| `get_best_endpoint` | Which RPC should I use now, and what are the alternatives? |
| `get_rpc_ranking` | How do the public RPCs of a chain compare? |
| `explain_ranking` | Why does an endpoint have that score or position? |
| `get_chain_health` | Is the public RPC layer of this chain healthy? |
| `get_quorum_set` | Which RPCs from different operators can I use to cross-check data, and how? |
| `list_chains` | Which chains and interfaces are covered? |

All six are marked read-only. Answers come as structured data with a short text summary. They include when the data was measured and its limitations, and recommendations carry a verdict with coded reasons.

Two resources are also available: `cumulo://methodology` (how answers are built) and `cumulo://scoring` (weights and thresholds).

---

## 🧭 How it works

1. Check_d measures every listed endpoint from the four regions and publishes the results in its [open API](https://endpoints-api.cumulo.com.es/v1/openapi.json).
2. The MCP server reads that API when your assistant calls a tool, with a cache of 60 seconds.
3. The assistant gets the verdict, the evidence and the limits of that evidence.

The [scoring method](https://endpoints-api.cumulo.com.es/v1/scoring) is public. Cumulo also operates some of the endpoints in the ranking. They are measured with the same rules as every other one.

---

## ⚠️ Limitations

- Verification here means agreement between independent observations. It is not a cryptographic proof.
- An answer describes an endpoint at its last check. It does not certify the data you read from it afterwards. For high stakes, use `get_quorum_set` and compare several sources from your own network.
- Different operators can share the same network provider. The answer warns when the observed network is the same.
- A testnet can be reset and change its chain id. Until the server is updated, it then returns an error instead of an endpoint.
- REST, gRPC and the Celestia Node API are not measured by this server.
- It gives no price, trading or investment data, and it never signs or sends transactions.

---

## 🔐 Security and privacy

The server is read-only and asks for no wallet, key or account. See the [security policy](SECURITY.md) and the [privacy policy](PRIVACY.md). Usage totals are public: [checkd/usage](https://mcp.cumulo.com.es/checkd/usage).

---

## 🕓 Revision history

| Version | Date | In short |
|---|---|---|
| **0.8.1** (current) | 30 December 2026 | Starknet testnet (Sepolia) |
| 0.8.0 | 29 December 2026 | Testnets of Cosmos Hub, Celestia, XRPL EVM and Gnoland |
| 0.7.4 | 29 December 2026 | The public usage totals name the networks asked for that are not covered |
| 0.7.3 | 28 December 2026 | Registry entry with repository, icon size and tags. Registry entry only, no change in the service |
| 0.7.2 | 28 December 2026 | Public usage totals |
| 0.7.0 | 26 December 2026 | Starknet mainnet |

---

## 🗂️ About this folder

It holds the documentation, the policies and the registry entry ([server.json](server.json)) of the hosted MCP server. The source code of the server is not published here.

Questions, errors and requests for new chains are welcome: please open an issue.

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
