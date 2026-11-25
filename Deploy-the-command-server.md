On the host that runs the other MCP servers (Docker, the external `services`
network, Traefik with a `letsencrypt` resolver):

1. Copy this repo to `~/services/ptouch/`.
2. `cp .env.example .env` and fill it in: the printers, any client tokens, and for
   claude.ai the Dex settings below.
3. `docker compose up -d --build`. It serves `https://ptouch.<MCP_DOMAIN>`.

**Upgrading from before there were several printers:** rename these in `.env`, as the old
names are no longer read: `PTOUCH_CLIENT_TOKENS`, `PTOUCH_DB`, `PTOUCH_HOST` and
`PTOUCH_WEB_OIDC_SECRET` become `PRINT_...`. `PTOUCH_BOARD_TOKEN_SHA256` keeps its name.
The database is upgraded when the server starts.

Jobs live in SQLite on the `jobs` volume, kept for 365 days.

**claude.ai (MCP):** register a Dex client `ptouch-mcp`, set up like
bookstack-mcp's. Set `MCP_OIDC_ISSUER` to Dex's URL,
`MCP_RESOURCE_URL=https://ptouch.<MCP_DOMAIN>/mcp` and `MCP_ALLOWED_EMAILS` to
who may print. `MCP_OIDC_AUDIENCE` (default `ptouch-mcp`) rarely needs
changing. Then add `https://ptouch.<MCP_DOMAIN>/mcp` as a connector in
claude.ai. Without Dex, MCP clients can use a client token.

**Web UI:** off unless `WEB_UI=true` in `.env`. It serves a page at
`https://ptouch.<MCP_DOMAIN>/` to see the printer and print labels, and needs
the Dex settings above, since people sign in through Dex. Register a second,
confidential Dex client `ptouch-web` with the redirect URI
`https://ptouch.<MCP_DOMAIN>/auth/callback`, and put its secret in
`PRINT_WEB_OIDC_SECRET`. Only emails in `MCP_ALLOWED_EMAILS` can sign in.
Restarting the server signs everyone out.
