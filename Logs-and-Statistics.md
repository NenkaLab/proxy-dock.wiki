<sub>[한국어](Logs-and-Statistics-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/connection-test-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/connection-test-light.png" width="100%" alt="Connection test">
</picture>

## Log

- Colours by level, filter by card and level, search (Ctrl+F), copy and clear.
- Selecting lines: click, Shift or Ctrl+click, drag, Shift+↑↓, Home / End, Ctrl+A. Ctrl+C or right-click [Copy] copies only the chosen lines, or all visible lines when nothing is chosen. Esc clears the selection.
- Connection start and end are logged (bytes and time at the end), and a blocked connection says why: outside the allow list, private network, blocked IP, own port, router rule, ProxyDock off.
- Right-click a connection line → **Show path on the canvas** to see its path on the canvas.

## Log files and the event log

- **Save to file** starts a new file every 2 MB and keeps 3 backups. **Hide addresses in saved logs** leaves the first part of public IPs and a short code instead of site names (the same site always gets the same code). The screen still shows everything.
- The **event log** is always on. It keeps only error, warning, settings and info lines in one file a day (`events-YYYY-MM-DD.log`) for 7 days: why a card stopped or restarted, automatic restarts and Direct line VM state changes.
- Opening the log folder, the saved log size and [Delete log files] are in **Settings > Logs**. The daily log backup is covered in [Settings and backup](Settings-and-Backup).

## Statistics

- Six tiles: active TCP and UDP, total connections, download, upload, blocked / failed.
- A 60-second graph as total / per proxy / per exit. The scale shows speeds and hovering shows each line's value for that second.
- Right-click the graph: copy values (a table per second), update rate (1, 2, 5 s, pause), clear graph.

## Connection test

- It tests 21 default sites and your own sites (up to 30), six at a time.
- A waterfall by step (TCP, TLS, first byte) shows which step is slow, with sorting and scrolling.
- It is the quickest way to see that a card or exit really gets out.

## Latency

The latency badge on the canvas is measured for the selected block or for all exits. Subscriptions and auto groups measure their servers themselves and pick the faster one.

**Test speed (download and upload)** (an exit's right-click menu) measures through that exit: the response time five times (lowest, average and jitter), a download of up to 10 seconds or 100 MB (average and the fastest half second), then an upload sized to take a few seconds (up to 25 MB). The result opens in a window and the badge shows `↓ 85 ↑ 20 Mbps`. One test runs at a time. Both addresses are in Settings (empty = Cloudflare's speed test); an upload address that refuses only leaves the upload unmeasured.

---

← [Routing and groups](Routing-and-Groups) · [Home](Home) · [More features](More-Features) →
