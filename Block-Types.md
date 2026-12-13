<sub>[한국어](Block-Types-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/proxies-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/proxies-light.png" width="100%" alt="Proxies">
</picture>

## Inbound blocks

| Type | Description |
|---|---|
| SOCKS5 | Optional username / password |
| SOCKS4 / 4a | No authentication, so use it on this PC only |
| HTTP | Optional authentication. Can be the PC's system proxy |
| HTTPS | An HTTP proxy over TLS. Give a certificate or one is generated (clients must skip verification) |
| SOCKS5 + HTTP | SOCKS5 and HTTP on one port (the app picks by the first byte). Optional authentication. Can be the PC's system proxy |
| Shadowsocks server | 2022 (blake3) and AEAD ciphers, password generator, share link |
| Hysteria2 server | Password, Salamander obfuscation, speed limit per client. When open to the network it also uses the official Hysteria2 core and ProxyDock's auth server (blocking, per-IP limits) |
| WireGuard server | Server key, add devices (key and address automatic), save or copy a `.conf` per device. Set the tunnel network and the address devices connect to |
| Port forward | TCP / UDP / both, to an address:port you choose |
| DNS server | A DNS server for other devices or this PC (UDP and TCP, port 53 by default). Answers from the linked DNS block's servers, rules and records, otherwise from the PC's DNS |
| TUN | All apps' traffic. Stack mixed / system / gvisor, strict route, Fake-IP DNS, program rules |

## Inbound settings

- **Start with the app** and **Restart automatically** (if it stops or fails to start, it retries after 3 s, then less often, up to every minute).
- **Detect site names** (sniffing): reads the site name from the start of each connection (TLS, HTTP, QUIC), so domain rules and allowed domains also work for apps that connect by IP address. TUN cards always do this.
- **PAC file port** (HTTP, SOCKS5 + HTTP and SOCKS5 cards): while the card runs, `http://<card address>:<port>/proxy.pac` serves a proxy auto-config file. Set a browser, Windows or a phone to "automatic proxy" with that address; local addresses go direct. "Copy PAC file address" is on the card's menu.
- **Address · port**: `127.0.0.1` is this PC only, `0.0.0.0` lets other PCs in. **Check availability** tells you whether the port is free.
- **Local settings (overrides)**: allowed domains, block private network, idle timeout, log connections, log close details, DNS server, DNS through the outbound. Uncheck "Use global" to give only this card its own value. The defaults come from the proxy defaults in **Settings**.
- **TUN** needs administrator rights: a UAC prompt on Windows, a password on macOS and Linux. **Strict route** also stops traffic that tries to go around the TUN, but it can break IPv6 on Windows, so turn it on only if needed. **Fake-IP DNS** hands apps placeholder addresses (198.18.x.x) and looks the real name up where the traffic leaves, so names do not leak.

## Outbound blocks

| Type | Description |
|---|---|
| Direct | Connect straight from this PC. Source address, network interface, IP version (automatic measures IPv4 and IPv6 per site and uses the faster first / IPv4 first / IPv6 first / IPv4 only / IPv6 only) |
| HTTP / HTTPS / SOCKS4 / SOCKS5 | An upstream proxy, with an optional account |
| Shadowsocks | 2022 and AEAD ciphers. Plugins obfs / v2ray-plugin (websocket) / ShadowTLS (v1, v2, v3) |
| Hysteria2 | SNI, certificate verification or pinning, Salamander, Brutal (your real line speed as up / down Mbps, 0 = automatic BBR), port hopping (for example 20000-30000, with an interval in seconds) |
| Hysteria (v1) | Auth string, obfuscation, up / down Mbps (both needed), UDP protocol only |
| WireGuard | Userspace tunnel. Private key, address, server public key, preshared key, allowed IPs, MTU, keepalive. Import a `.conf` |
| VLESS | Security none / TLS / REALITY (public key, short ID, SNI), flow `xtls-rprx-vision`, transport tcp / ws / grpc / httpupgrade / http / quic, uTLS fingerprint |
| VMess | Cipher, alterId (0 = current servers), TLS, the same transports |
| Trojan | Password, TLS, the same transports |
| AnyTLS | Password, TLS (SNI, verification, uTLS fingerprint) |
| TUIC | v5, congestion control bbr / cubic / new_reno, UDP relay native / quic |
| SSH | user with password or private key (pasted or a file path), key passphrase, server host key (empty = not checked). TCP only: UDP does not pass |
| Subscription | One subscription URL is one block. Pick a server yourself (select) or the fastest automatically (auto). Auto refresh, usage and expiry shown |
| Group | Several outbounds as one (see [Routing and groups](Routing-and-Groups)) |
| Block | An exit that refuses connections (see the refusal methods below) |

## Outbound settings

- **Through**: this exit's own connection goes through another exit (a chain). You can also link it on the canvas.
- **Network interface**: leave through a specific network card (Tailscale, WireGuard, a VPN app, Wi-Fi...) without changing the PC's routes. Pick **Direct line** to go out through a VM (see [Direct line](Direct-Line)).
- **SNI**: **Detect from server** reads the server's certificate, fills in the SNI and shows its SHA-256 fingerprint. Useful when connecting by IP or to servers that check the name (such as the official Hysteria2).
- **Split TLS handshake** (TCP segments / TLS records / both) and **ECH** (Encrypted Client Hello): hide the site name in the TLS handshake from filters. ECH needs a server that supports it; with no config it is looked up in DNS. Not for REALITY; splitting is not for QUIC (Hysteria, TUIC).
- **Multiplex** (Shadowsocks, Trojan, VMess, VLESS without Vision): h2mux, smux or yamux carries many connections in a few, with padding and **TCP Brutal** (fixed upload / download speed for lossy lines). The server must have it on: a ProxyDock Shadowsocks server card has "Accept multiplex". Clash `smux` is read.
- **Pin certificate fingerprint**: only a certificate with this fingerprint is accepted. For a server with a self-signed certificate, turn verification off and pin the fingerprint.
- **Check connection**: connects to an HTTPS site through this exit using the current, unsaved settings.

## Share links and subscriptions

- **Share links**: `ss://` (SIP002 and old base64, with plugin), `vless://`, `vmess://`, `trojan://`, `anytls://`, `tuic://`, `hysteria2://` and `hy2://` (with Salamander and port hopping), `hysteria://`, `socks://` and `socks5://`, `http://` and `https://`. Only addresses with a port and no path are read as proxies (a web page address is not).
- You can add a block from the clipboard, paste a link into the editor, and copy the link of a server inbound. WireGuard imports a `.conf` file (the first peer).
- **Subscription**: the address of a server list from your provider. ProxyDock reads a list of share links (plain or base64) and Clash YAML (ss, vmess, vless+REALITY, trojan, anytls, hysteria2, hysteria, tuic, socks5, http, wireguard). Entries it does not support are skipped.
- **Fetch as**: when a provider sends a different list to different apps, choose ProxyDock / Clash / v2rayN. If the list comes back empty, try Clash.
- The address and servers are stored encrypted, so it starts offline too. The usage and expiry the provider reports are shown on the block. The fastest-server mode measures the servers every few minutes and moves away from ones that stop working.

## Refusal methods

A Block block chooses **how to refuse**.

| Method | What it does |
|---|---|
| Connection: refuse / drop / close / hold open | TCP RST and UDP ICMP refusal / no answer / TCP FIN / tarpit (up to 15 minutes) |
| DNS (TUN cards, domain and geosite conditions only) | No such name (NXDOMAIN) / null address (0.0.0.0, ::) |
| TLS | TLS alert (choose the kind) / an own self-signed certificate per name (certificate error) |
| HTTP | Status code (403, 404, 410, 451, 503) / empty page (200) |

## Features that need the sing-box engine

Editor fields that need the bundled sing-box engine say so: choosing a network interface, Salamander, Fake-IP DNS on TUN, choosing a DNS server (DoT, DoH, DoQ, HTTP/3), pinning a certificate fingerprint (sing-box 1.15 and later). A Hysteria2 server open to the network also uses the official Hysteria2 core. Both come with the release.

---

← [Canvas](Canvas) · [Home](Home) · [Routing and groups](Routing-and-Groups) →
