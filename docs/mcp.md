# Connect the check_d MCP server

The check_d MCP server lets AI assistants answer questions with live check_d data: which public RPC to use, why it ranks where it does and whether a chain is healthy. This guide shows how to connect it to VS Code, GitHub Copilot, Cursor, Windsurf, Claude, ChatGPT, Codex, Gemini CLI and OpenCode.

Menus and commands last reviewed: 23 December 2026. Cursor, Windsurf and Gemini CLI: 29 December 2026.

- [Connection details](#connection-details)
- [VS Code and GitHub Copilot](#vs-code-and-github-copilot)
- [Cursor (now Grok Build)](#cursor-now-grok-build)
- [Windsurf (now Devin Desktop)](#windsurf-now-devin-desktop)
- [Claude](#claude)
- [ChatGPT](#chatgpt)
- [Codex](#codex)
- [Gemini CLI and Antigravity](#gemini-cli-and-antigravity)
- [OpenCode](#opencode)
- [Example questions](#example-questions)
- [Troubleshooting](#troubleshooting)

## Connection details

Every client uses the same URL, with no key and no sign-in.

| Field | Value |
|---|---|
| URL | `https://mcp.cumulo.com.es/checkd` |
| Transport | Streamable HTTP |
| Authentication | None |
| Access | Read-only |
| Limit | 60 calls per minute per IP |
| Chains | Mainnets and testnets of Cosmos Hub, Celestia, XRPL EVM (CometBFT and EVM), Gnoland and Starknet |

A network name alone always means its mainnet. For a testnet, say so in the question.

check_d monitors more networks in its dashboards and its API. See [Coverage](../README.md#-coverage).

Use the URL exactly as shown, without adding `/mcp`. To check that the service is up, open [checkd/healthz](https://mcp.cumulo.com.es/checkd/healthz), which answers `{"status":"ok"}`.

## VS Code and GitHub Copilot

Use the button, or add it by hand.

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

## Cursor (now Grok Build)

Cursor was renamed Grok Build in November 2026. The desktop app still reads the same files.

Add this to `~/.cursor/mcp.json` for all projects, or to `.cursor/mcp.json` in the root of one project:

```json
{
  "mcpServers": {
    "cumulo-checkd": {
      "url": "https://mcp.cumulo.com.es/checkd"
    }
  }
}
```

If the file already exists, add only the `cumulo-checkd` entry. Then open **Customize** in the sidebar and make sure the server is on.

In the Grok Build terminal app:

```bash
grok mcp add cumulo-checkd https://mcp.cumulo.com.es/checkd
grok mcp doctor
```

The second command should show the server as healthy, with 6 tools.

## Windsurf (now Devin Desktop)

Windsurf was renamed Devin Desktop in June 2026. Add this to `~/.config/devin/mcp_config.json`, or to `%APPDATA%\devin\mcp_config.json` on Windows:

```json
{
  "mcpServers": {
    "cumulo-checkd": {
      "url": "https://mcp.cumulo.com.es/checkd"
    }
  }
}
```

If the file already exists, add only the `cumulo-checkd` entry. Then open **Customize > MCPs** and refresh the list.

In Devin CLI, which uses the same file:

```bash
devin mcp add -s user cumulo-checkd https://mcp.cumulo.com.es/checkd
devin mcp list
```

If you still use a version named Windsurf, the file is `~/.codeium/windsurf/mcp_config.json` and the field is `serverUrl` instead of `url`.

## Claude

### Web and desktop

Custom connectors work on every plan. The Free plan allows one.

1. Open [Customize > Connectors](https://claude.ai/customize/connectors).
2. Select **+ Add**, then **Add custom connector**.
3. Paste `https://mcp.cumulo.com.es/checkd` and continue.
4. If Claude asks for a name, enter `Cumulo check_d`.
5. If Claude asks how to sign in, choose **No sign-in**. Leave any OAuth field empty.
6. Select **Add**.
7. In a chat, open **+ > Connectors** and make sure the connector is on.

On Team and Enterprise plans, an Owner adds it in [Organization settings > Connectors](https://claude.ai/admin-settings/connectors) with **Add > Custom > Web**. Each member then selects **Connect** on their own connectors page.

### Claude Code

Run this in a terminal to add the server to all your projects:

```bash
claude mcp add --scope user --transport http cumulo-checkd https://mcp.cumulo.com.es/checkd
claude mcp list
```

The list should show `cumulo-checkd` as connected. If you already added the connector on claude.ai and use the same account, Claude Code loads it automatically.

To share the server with a team, save this as `.mcp.json` in the root of the repository:

```json
{
  "mcpServers": {
    "cumulo-checkd": {
      "type": "http",
      "url": "https://mcp.cumulo.com.es/checkd"
    }
  }
}
```

## ChatGPT

Add the server as a plugin from ChatGPT on the web. Custom MCP servers are not available on mobile.

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins).
2. Select **+**, then **Add custom MCP server**.
3. Enter the name `Cumulo check_d` and this description: `Health and ranking of the public RPC endpoints of Cosmos Hub, Celestia, XRPL EVM, Gnoland and Starknet, mainnets and testnets`.
4. Under **Connection**, keep **Server URL** and paste `https://mcp.cumulo.com.es/checkd`.
5. For authentication, choose **No authentication**.
6. Select **I understand and want to continue**, then **Create as a plugin**.
7. Review the tools found and install the plugin.
8. Start a new chat, type `@`, select Cumulo check_d and ask your question.

**Plans.** On Business, only admins and owners can create and publish custom servers. On Enterprise and Edu, admins can also let selected members create them. Pro allows read-only servers such as this one. OpenAI's help page does not mention Free, Go or Plus, so the option may be missing on those plans.

**Updates.** ChatGPT can keep an earlier list of tools. If something is missing, open the plugin, select **Refresh** and start a new chat.

## Codex

```bash
codex mcp add cumulo-checkd --url https://mcp.cumulo.com.es/checkd
codex mcp list
```

The list should show `cumulo-checkd` as enabled. `Unsupported` in the `Auth` column is expected, because the server has no sign-in.

Codex CLI, its IDE extension and the ChatGPT desktop app share this configuration. ChatGPT on the web does not use it and needs the plugin described above.

## Gemini CLI and Antigravity

### Gemini CLI

```bash
gemini mcp add --scope user --transport http cumulo-checkd https://mcp.cumulo.com.es/checkd
gemini mcp list
```

The list should show `cumulo-checkd` as connected. If it shows `Disabled`, the current folder is not trusted: open Gemini CLI in it, trust the folder and run the list again.

### Antigravity

Google has replaced Gemini CLI with Antigravity CLI for free and Google One accounts. Its command is:

```bash
agy mcp add cumulo-checkd https://mcp.cumulo.com.es/checkd
agy mcp list
```

To configure it by hand, add this to `~/.gemini/config/mcp_config.json`, which the Antigravity app also uses:

```json
{
  "mcpServers": {
    "cumulo-checkd": {
      "serverUrl": "https://mcp.cumulo.com.es/checkd"
    }
  }
}
```

## OpenCode

The configuration format depends on the version. Check yours with `opencode --version`.

### Version 2

```bash
opencode mcp add cumulo --url https://mcp.cumulo.com.es/checkd --global
opencode mcp list
```

The list should show `cumulo` as connected. If it is empty the first time, wait a few seconds and run it again.

To configure it by hand, add this to `~/.config/opencode/opencode.json` for all projects, or to `opencode.json` in the root of one project:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "cumulo": {
        "type": "remote",
        "url": "https://mcp.cumulo.com.es/checkd"
      }
    }
  }
}
```

If the file already exists, add only the `mcp` block.

### Version 1

Use the same file with this format, then restart OpenCode. Version 2 also reads it.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "cumulo": {
      "type": "remote",
      "url": "https://mcp.cumulo.com.es/checkd",
      "enabled": true
    }
  }
}
```

### Use it without naming it

Add this line to the `AGENTS.md` file of your project:

```text
To choose, compare or check public RPC endpoints of Cosmos Hub, Celestia, XRPL EVM, Gnoland or Starknet, or their testnets, use the cumulo tools.
```

## Example questions

- "Give me an XRPL EVM RPC for MetaMask."
- "Why is the first Celestia RPC ranked first?"
- "Is Gnoland healthy, and which RPC do you recommend?"
- "Which Starknet RPC should I use for a browser wallet?"
- "Which Celestia testnet RPC should I use?"
- "Give me a Starknet Sepolia RPC."
- "Give me a group of Cosmos Hub RPCs from different operators to cross-check data."

If the assistant answers without calling a tool, mention Cumulo check_d in the question. In ChatGPT, select the plugin with `@`.

## Troubleshooting

| Symptom | Likely cause | Solution |
|---|---|---|
| Error 404 when connecting | The URL is incomplete or has `/mcp` added | Use exactly `https://mcp.cumulo.com.es/checkd` |
| Error 405 in a browser | The server only accepts POST requests | This is expected. Test it from an MCP client |
| The client asks for a sign-in or OAuth | Wrong authentication option | Add it again with **No sign-in** (Claude) or **No authentication** (ChatGPT) |
| ChatGPT does not show new tools or options | It keeps the earlier list | Select **Refresh** in the plugin and start a new chat |
| ChatGPT on the web does not show the server | It was added to Codex or the desktop app | Create the plugin at [chatgpt.com/plugins](https://chatgpt.com/plugins) |
| Claude Code does not find it in another project | It was added without `--scope user` | Run the command again with `--scope user` |
| `RATE_LIMITED` | More than 60 calls in one minute | Wait the number of seconds given in the answer |
