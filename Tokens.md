There are three kinds of credential. The server stores only SHA-256 hashes of
the static tokens, so a token is shown once, when you make it.

| Who | Credential | Server setting | Where the token goes |
| --- | --- | --- | --- |
| Each printer's board | board token | `PRINT_PRINTERS` (`name:family:hash,...`) | the board's settings: see [[Set up a board]] |
| Scripts and other systems | named client token | `PRINT_CLIENT_TOKENS` (`name:hash,...`) | the client, as `Authorization: Bearer <token>` |
| People via claude.ai | Dex sign-in | `MCP_RESOURCE_URL`, `MCP_ALLOWED_EMAILS` | nowhere: claude.ai signs in through Dex |
| People in a browser | Dex sign-in (web UI) | `WEB_UI`, `PRINT_WEB_OIDC_SECRET`, `MCP_ALLOWED_EMAILS` | nowhere: the browser keeps a session cookie |

Make a token with the server binary, locally (`make build`, then
`bin/ptouch-command-server token`) or on the server
(`docker compose run --rm ptouch ptouch-command-server token`):

```sh
ptouch-command-server token -printer office-dymo -family lw550   # a printer's board: ptouch, lw450 or lw550
ptouch-command-server token -client ci                           # a client token named "ci"
```

Each prints the token and the line to add to the server's `.env`. Then restart
the server (`docker compose up -d`).

- **Revoking a client:** remove its `name:hash` from `PRINT_CLIENT_TOKENS` and
  restart. Other clients keep working.
- **Replacing a board's token:** make a new one with the same name and family, put its
  entry in `PRINT_PRINTERS` in place of the old one and restart the server, then write
  it to the board as in step 3 of [[Set up a board]].
- `PTOUCH_BOARD_TOKEN_SHA256` is the older setting for one P-touch called `ptouch`, and
  is still read. It can't be set along with a `ptouch` in `PRINT_PRINTERS`.

Client tokens work on `/api` and `/mcp`. A board's token works only on `/board`,
for its own printer.
A web UI session works only on `/api`; to end one for someone, take them off
`MCP_ALLOWED_EMAILS` and restart.
