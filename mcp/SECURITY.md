# Security policy

## Report a vulnerability

Email **info@cumulo.pro** with the subject `Security: check_d MCP`. Please do not open a public issue.

Include what you found, the steps to reproduce it and what an attacker could do with it. Do not run load tests against the service.

## Scope

- The MCP server at `https://mcp.cumulo.com.es/checkd`
- The files in this folder

The RPC endpoints that appear in the answers belong to their operators. Report their problems to them.

## Design

- All tools are read-only. The server signs nothing and sends no transactions.
- It asks for no key, wallet or account, so it holds no user credentials.
- It accepts 60 calls per minute per IP.
- It reads a single source, the check_d API, and does not connect to addresses sent by the user.

## Supported version

Only the version in production is supported. It is hosted, so there is nothing to update on your side.
