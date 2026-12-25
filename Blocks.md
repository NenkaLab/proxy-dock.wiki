<sub>**English** · [한국어](블록) · [日本語](ブロック) · [简体中文](块) · [繁體中文](區塊)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/proxies-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/proxies-light.png" width="100%" alt="Cards on Home">
</picture>

**Home** lists your cards, each with a switch that turns it on or off. You can also right-click an inbound block on the [canvas](Canvas) → **Run**, or click the card in the tray menu. Blocks are added and edited on the canvas.

## Inbound blocks (where traffic enters)

| Block | Use it for |
|---|---|
| SOCKS5 · HTTP · SOCKS5 + HTTP | Apps and browsers on this PC. Can have a password. HTTP can be the PC's system proxy |
| HTTPS | An HTTP proxy over TLS |
| SOCKS4 | Old apps. No password, so this PC only |
| TUN | Every app at once, even without proxy settings. Needs administrator rights |
| Port forward | A program with no proxy setting (SSH, remote desktop): a fixed local port to one address |
| DNS server | Answer DNS for this PC or other devices |
| Shadowsocks · Hysteria2 · WireGuard · OpenVPN · VLESS · VMess · Trojan · TUIC · AnyTLS server | Let your phone or another PC connect in. See [Other devices](Other-Devices) |

**Address**: `127.0.0.1` means this PC only. `0.0.0.0` lets other devices in; then always set a password.

Useful options on every inbound block:

- **Start with the app** and **Restart automatically**.
- **Detect site names**, so site rules also work for apps that connect by IP.
- **Monthly limit** in GB: get a notice, or stop the card, when it is reached.

## Outbound blocks (where traffic leaves)

| Block | What it is |
|---|---|
| Direct | Straight out from this PC |
| HTTP · HTTPS · SOCKS4 · SOCKS5 | Another proxy |
| Shadowsocks · Hysteria2 · Hysteria · WireGuard · VLESS · VMess · Trojan · AnyTLS · TUIC · SSH | A server you have |
| Subscription | Your provider's server list as one block; picks the fastest server or the one you choose |
| Group | Several outbounds as one. See [Routing](Routing) |
| Block | Refuses the connection |

**Easiest way to add a server**: copy its share link (`ss://`, `vless://`, `vmess://`, `trojan://`, `hy2://`, `tuic://` ...) and add a block from the clipboard. WireGuard can import a `.conf` file.

Useful options on outbound blocks:

- **Through**: send this server's connection through another one (a chain). You can also just link them on the canvas.
- **Network interface**: leave through one network card, such as Wi-Fi or a VPN app, or through a [Direct line](Direct-Line).
- **Check connection**: test the settings before saving.

## A few limits

- Hysteria and Hysteria2 cannot go through another server.
- WireGuard and TUIC cannot go through HTTP, SOCKS4 or Direct.
- SSH carries TCP only.

The editor tells you when a combination does not work.

---

← [Canvas](Canvas) · [Routing](Routing) →
