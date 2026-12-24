<sub>**English** · [한국어](길-나누기) · [日本語](経路の振り分け) · [简体中文](分流) · [繁體中文](流量分流)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/router-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/router-light.png" width="100%" alt="Router editor">
</picture>

Middle blocks decide where each connection goes.

## Router: split by rules

A Router has a list of rules. Each rule has its own output. Rules are checked **from the top**, the first that matches wins, and anything left goes to **Default**.

A rule can look at:

| Condition | Example |
|---|---|
| Site name | `youtube.com` (includes subdomains) |
| IP address or range | `10.0.0.0/8` |
| Country of the IP | `kr, jp` |
| Site category | `netflix`, `category-ads-all` |
| Port | `443, 8000-9000` |
| Program | `game.exe` |
| Device on your network | `192.168.0.10` |
| A rule list from the web | an AdGuard list, a Clash rule-provider |

The **Simple** view has ready-made templates: *Ads and trackers → Block*, *Local network → Direct*, *Sites of one country*, and more.

Not sure where a site goes? Open the canvas's [inspection mode](Canvas) → **Test rules**.

## IF switch: an on / off lever

An IF block in **switch** mode has no condition: on sends everything to *then*, off sends it to *else*. Flip it on the canvas, the Home page, the tray, a hotkey or a [routine](Automation).

It takes effect at once, without restarting the card: only the connections whose way changed are closed.

Typical use is a **kill switch**: *then* goes to your VPN, *else* goes to Block.

An IF block can also check one condition, like a Router with one rule.

## Group: several servers as one

| Mode | Uses |
|---|---|
| Fastest automatically | The fastest member, tested every few minutes |
| Failover in order | The first member that works |
| Manual | The member you pick (in the editor, the block menu, the tray or the web dashboard) |

Link members to the group's **Members** pin.

## DNS block

Put it right after an inbound block to choose how names are looked up: DNS over HTTPS / TLS / QUIC, a different server per site, fixed answers like a hosts file, or blocking.

---

← [Blocks](Blocks) · [Other devices](Other-Devices) →
