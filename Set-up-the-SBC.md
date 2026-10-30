1. **Image the SD card** with Raspberry Pi Imager (Raspberry Pi OS Lite, 32-bit).
   In its settings, set the hostname, your SSH key, and the Wi-Fi SSID and
   password (any network is fine: the SBC only needs outgoing HTTPS).
2. **Plug the printer into the data micro-USB port** (not PWR), and turn off the
   printer's Editor Lite mode.
3. **Install** from this repo:

   ```sh
   make armv6
   ssh <pi> 'mkdir -p ~/ptouch'
   scp bin/ptouch-print-board-linux-armv6 <pi>:ptouch/ptouch-print-board
   scp deploy/board/* <pi>:ptouch/
   ssh -t <pi> 'cd ~/ptouch && sudo sh setup-pi.sh'
   ```

4. **Configure:** set `url` in `/etc/ptouch-print-board/config.toml` (see
   [deploy/board/config.example.toml](https://github.com/RolandWarburton/ptouch-print/blob/master/deploy/board/config.example.toml)), and
   write the SBC token into `/etc/ptouch-print-board/token` as shown under
   [Tokens](Tokens). Then `sudo systemctl restart ptouch-print-board`.

`setup-pi.sh` is also how you upgrade: copy over the new binary and
`deploy/board/*` as in step 3, then run it again.
It creates the `ptouch` user, installs the binary, the config (if missing), an
empty token file (owner `ptouch`, mode `0600`, if missing), the udev rule and the
systemd unit. It starts the service only once the URL and token are set.

On the Pi:

- Don't install CUPS. Its USB backend can take the printer away from the
  kernel's `usblp` driver.
- Check it can see the printer and the server:

  ```sh
  lsusb | grep 04f9:2061
  journalctl -u ptouch-print-board -f
  ```

  Then `GET /api/status` on the server should say `"online": true` with the
  loaded tape, and `"wifi"` with the name of the network the SBC joined. If the
  printer can't print, it shows `"problem"` instead, such as `editor_lite` or
  `printer_error` (cover open, no tape).
