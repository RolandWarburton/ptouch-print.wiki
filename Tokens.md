There are three kinds of credential. The server stores only SHA-256 hashes of
the static tokens, so a token is shown once, when you make it.

| Who | Credential | Server setting | Where the token goes |
| --- | --- | --- | --- |
| The SBC | SBC token | `PTOUCH_BOARD_TOKEN_SHA256` | `/etc/ptouch-print-board/token` on the SBC, owner `ptouch`, mode `0600` |
| Scripts and other systems | named client token | `PTOUCH_CLIENT_TOKENS` (`name:hash,...`) | the client, as `Authorization: Bearer <token>` |
| People via claude.ai | Dex sign-in | `MCP_RESOURCE_URL`, `MCP_ALLOWED_EMAILS` | nowhere: claude.ai signs in through Dex |
| People in a browser | Dex sign-in (web UI) | `WEB_UI`, `PTOUCH_WEB_OIDC_SECRET`, `MCP_ALLOWED_EMAILS` | nowhere: the browser keeps a session cookie |

Make a token with the server binary, locally (`make build`, then
`bin/ptouch-command-server token`) or on the server
(`docker compose run --rm ptouch ptouch-command-server token`):

```sh
ptouch-command-server token                 # the SBC's token
ptouch-command-server token -client ci      # a client token named "ci"
```

Each prints the token and the line to add to the server's `.env`. Then restart
the server (`docker compose up -d`).

- **Revoking a client:** remove its `name:hash` from `PTOUCH_CLIENT_TOKENS` and
  restart. Other clients keep working.
- **Replacing the SBC token:** make a new one, update
  `PTOUCH_BOARD_TOKEN_SHA256` and restart the server, then write the token on the
  SBC and restart it:

  ```sh
  ssh -t <pi> "echo '<token>' | sudo tee /etc/ptouch-print-board/token >/dev/null \
    && sudo systemctl restart ptouch-print-board"
  ```

  `tee` keeps the file's owner (`ptouch`) and mode (`0600`), which `setup-pi.sh`
  set when it created it. Check with `sudo ls -l /etc/ptouch-print-board/token`.

Client tokens work on `/api` and `/mcp`. The SBC token works only on `/board`.
A web UI session works only on `/api`; to end one for someone, take them off
`MCP_ALLOWED_EMAILS` and restart.
