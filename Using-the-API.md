From Claude, with the connector added: "print a barcode label for TG17573" or
"print a label saying Shelf A". The tools are `print_barcode`, `print_text`,
`get_job`, `list_jobs` and `printer_status`.

With a client token:

```sh
curl -H "Authorization: Bearer $TOKEN" -d '{"kind":"barcode","text":"TG17573"}' \
  https://ptouch.example.com/api/jobs
curl -H "Authorization: Bearer $TOKEN" https://ptouch.example.com/api/jobs/1
```

A job goes `queued`, then `sent` when the board takes it (within 15 s), then
`done` or `failed`. A job that stays `sent` was taken but never reported: check
the printer before printing it again.

With more than one printer, every job needs `"printer"`, its name. The server draws the
label for what is loaded, and refuses at once what can't be drawn: an empty line, text
that doesn't fit, a character the font doesn't have. If what's loaded changes before the
board asks, a job that no longer fits fails without printing.

For a text label, send `{"kind":"text","lines":["Shelf A","Bin 3"]}`. Add `"size"`
(`large`, the default, `medium` or `small`) and `"align"` (`left`, the default, `center`
or `right`). On tape: one line, or two on 24 mm, at most 15 cm long. On a LabelWriter: up
to eight lines that fit, in ASCII, and `"orientation"` (`portrait`, the default, or
`landscape`), which barcodes take too.

For a PNG, get its size from `GET /api/status`: `height_dots` on tape, with any length up
to 3600, and also `width_dots` on a LabelWriter. Send
`{"kind":"image","tape_mm":24,"image":"<base64 PNG>"}`; `tape_mm` is for tape only.

`GET /api/status` is `{"printers":[...]}`. Each says whether its board is `online`, the
loaded `media` (and `tape_mm` for tape), and when it can't print, `problem` (such as
`editor_lite`) with `fix`, how to fix it. `wifi` is the Wi-Fi network the board was on
when it last checked in; it stays while the board is offline, as a clue to where it went.

With the web UI on, `https://ptouch.example.com/` does the same in a browser,
including text labels. It shows no label previews; any problem shows when
you press Print.
