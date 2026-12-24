A minimal static web utility suite with interactive HTML pages for [homework](homework.html), [timer](timer.html), and [QR codes](qr.html). Each utility is standalone and can be deployed separately or together on any static host or local HTTP server. `qr.html` also needs `js/zxing-wasm/` (zxing-wasm 3.1.9) to scan codes.

## Customizing the Utilities
- To add a new counter, follow the pattern in `homework.html` (see `countIds` array and `changeCount` function).
- For new timers, use the structure in `timer.html` (see `startCountdown` and `playSound`).
- Task data is stored in localStorage by default.

## Quick Start
1. Run `python start_server.py`.
2. Open `http://localhost:8000` in your browser.
3. Edit HTML files directly for changes.

## Azure Web App
- Do not use start_server.py for Azure Web App.
- Instead, set the Start Command to `cd /home/site/wwwroot && python -m http.server $PORT --directory /home/site/wwwroot`.

## AriaNg
- Set `isInsecureProtocolDisabled` to `false` in `AriaNg-1.3.11.html` to disable HTTP protocol.
- Set `defaultSecureProtocol` to `http` in `AriaNg-1.3.11.html` to use HTTP by default.
- `e.rpcHost=i.defaultHost` in `AriaNg-1.3.11.html` to use the `localhost` as the RPC host.
