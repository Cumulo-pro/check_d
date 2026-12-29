# Privacy policy

Applies to the check_d MCP server at `https://mcp.cumulo.com.es/checkd`, operated by Cumulo Pro LLC ("Cumulo").

Last updated: 29 December 2026.

## In short

The server needs no account and asks for no personal data. It does not store your questions or your conversations. It counts calls to know how much the service is used.

## What the server receives

Your assistant sends the name of a tool and its parameters, such as the chain or the region. The server does not receive the rest of the conversation. As with any web service, it also receives the IP address of the connection and the name of the client program. With assistants on the web, that IP address usually belongs to the assistant's provider.

## What is stored

| Data | Purpose | How long |
|---|---|---|
| Daily totals of calls by tool, chain, result and client program, and the number of different clients | Measure the use of the service | Kept without a fixed limit. They contain no IP address |
| A code calculated from the IP address with a random key, and the days on which it called a tool | Count different clients | One week. Each Monday (UTC) the key and the codes are replaced, and one week cannot be linked to the next |
| Web server access logs: IP address, time, requested address, result and client program | Operation, security and abuse prevention | About 15 days. Logs rotate daily and older files are deleted |

The tool parameters are not stored as sent. Only a known chain and interface are counted. When the chain is not covered, it is counted by name only if it is on a fixed list of known networks. Any other text is counted as "other" and is not kept.

The totals of the last 90 days are public at [checkd/usage](https://mcp.cumulo.com.es/checkd/usage).

## What is not done

- No cookies, advertising or profiles.
- No sale of data.
- No wallet, private key or transaction is requested.

## Other services

To answer, the server reads the check_d API, which is also operated by Cumulo. It does not send your IP address to it. The assistant you use (Claude, ChatGPT, GitHub Copilot or another) handles your conversation under its own privacy policy. If you connect to an RPC endpoint from an answer, its operator receives your request.

## Your requests

To ask about your data or request its deletion, write to [info@cumulo.pro](mailto:info@cumulo.pro).

## Changes

Changes are published in this file with a new date. Its history is public in this repository.
