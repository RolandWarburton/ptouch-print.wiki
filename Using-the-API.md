From Claude, with the connector added: "print a barcode label for TG17573". The
tools are `print_barcode`, `get_job`, `list_jobs` and `printer_status`.

With a client token:

```sh
curl -H "Authorization: Bearer $TOKEN" -d '{"kind":"barcode","text":"TG17573"}' \
  https://ptouch.example.com/api/jobs
curl -H "Authorization: Bearer $TOKEN" https://ptouch.example.com/api/jobs/1
```

A job goes `queued`, then `sent` when the SBC takes it (within 15 s), then
`done` or `failed`. A job that stays `sent` was taken but never reported: check
the printer before printing it again. For a PNG, get the height from
`GET /api/status` (`height_dots`) and send
`{"kind":"image","tape_mm":24,"image":"<base64 PNG>"}`.

`GET /api/status` says whether the SBC is `online`, the loaded `tape_mm` and
`height_dots`, and when the printer can't print, `problem` (such as
`editor_lite`) with `fix`, how to fix it.

With the web UI on, `https://ptouch.example.com/` does the same in a browser.
It can also print text labels: one line, or two on 24 mm tape, in Go Bold. The
browser draws the label and sends it as an `image` job, so the API has no text
kind.
