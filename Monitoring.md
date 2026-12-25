<sub>**English** · [한국어](상태-보기) · [日本語](状態を見る) · [简体中文](查看状态) · [繁體中文](檢視狀態)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/connection-test-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/connection-test-light.png" width="100%" alt="Connection test">
</picture>

| Page | Shows |
|---|---|
| **Statistics** | Speed and connection counts, live and over the last hour, day or 30 days, with totals for today and this month |
| **Connections** | Every open connection: where it goes, which card, program and rule, how fast. You can close any of them |
| **Network test** | Two tabs. **Connection test**: opens 56 well-known sites (plus your own) through a card or an outbound block and shows which step is slow. **Speed test**: ping, latency, download and upload through one of them |
| **Logs** | What happened, with the reason when a connection is blocked or a card fails |

## Is my server working?

- **Latency**: the small badge on an outbound block. Measure one block or all of them.
- **Test speed (download and upload)**: right-click an outbound block. Opens the speed test and measures ping, download and upload through that block.
- **Check exit IP and DNS**: right-click an outbound block. Shows the address and country websites see, and warns if DNS goes to another country.
- **Watch exits** (Settings → Cards and DNS): checks running servers every few minutes and tells you when one stops answering.

## Logs

- Filter by card or level, search with Ctrl+F, copy lines with Ctrl+C.
- Right-click a connection line → **Show its way on the canvas** to see the way it took.
- **Settings → Logs and backup** can save logs to files, hide addresses in them, and back them up once a day.
- An **event log** is always kept for 7 days: why a card stopped or restarted.

---

← [Automation](Automation) · [Settings and backup](Settings-and-Backup) →
