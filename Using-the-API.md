From Claude, with the connector added: "print a barcode label for TG17573" or
"print a label saying Shelf A". The tools are `print_barcode`, `print_text`,
`get_job`, `list_jobs` and `printer_status`.

With a client token:

```sh
curl -H "Authorization: Bearer $TOKEN" -d '{"kind":"barcode","text":"TG17573"}' \
  https://ptouch.example.com/api/jobs
curl -H "Authorization: Bearer $TOKEN" https://ptouch.example.com/api/jobs/1
```

A job goes `queued`, then `sent` when the SBC takes it (within 15 s), then
`done` or `failed`. A job that stays `sent` was taken but never reported: check
the printer before printing it again.

For a text label, send `{"kind":"text","lines":["Shelf A","Bin 3"]}`: one line,
or two on 24 mm tape, drawn in Go Bold by the SBC for the loaded tape. Add
`"size"` (`large`, the default, `medium` or `small`) and `"align"` (`left`, the
default, `center` or `right`, for two lines). Empty lines and two lines on 12 mm
tape are refused at once; a label over 15 cm, or with a character Go Bold can't
draw, fails when the SBC draws it.

For a PNG, get the height from
`GET /api/status` (`height_dots`) and send
`{"kind":"image","tape_mm":24,"image":"<base64 PNG>"}`.

`GET /api/status` says whether the SBC is `online`, the loaded `tape_mm` and
`height_dots`, and when the printer can't print, `problem` (such as
`editor_lite`) with `fix`, how to fix it. `wifi` is the Wi-Fi network the SBC
was on when it last checked in; it stays while the SBC is offline, as a clue to
where it went.

With the web UI on, `https://ptouch.example.com/` does the same in a browser,
including text labels. It shows no label previews: the SBC draws the label, and
any problem shows when you press Print.
