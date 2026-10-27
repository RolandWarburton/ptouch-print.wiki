On the host that runs the other MCP servers (Docker, the external `services`
network, Traefik with a `letsencrypt` resolver):

1. Copy this repo to `~/services/ptouch/`.
2. `cp .env.example .env` and fill it in: the SBC token hash, any client
   tokens, and for claude.ai the Dex settings below.
3. `docker compose up -d --build`. It serves `https://ptouch.<MCP_DOMAIN>`.

Jobs live in SQLite on the `jobs` volume, kept for 365 days.

**claude.ai (MCP):** register a Dex client `ptouch-mcp`, set up like
bookstack-mcp's. Set `MCP_OIDC_ISSUER` to Dex's URL,
`MCP_RESOURCE_URL=https://ptouch.<MCP_DOMAIN>/mcp` and `MCP_ALLOWED_EMAILS` to
who may print. `MCP_OIDC_AUDIENCE` (default `ptouch-mcp`) rarely needs
changing. Then add `https://ptouch.<MCP_DOMAIN>/mcp` as a connector in
claude.ai. Without Dex, MCP clients can use a client token.
