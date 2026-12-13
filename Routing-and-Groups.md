<sub>[한국어](Routing-and-Groups-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/router-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/router-light.png" width="100%" alt="Router editor">
</picture>

## Router

- Rules are checked from the top and the **first match wins**. With no match, traffic goes to the **Default** output. Each rule has its own output: an outbound block, Block, or another Router.
- **Conditions**: domain (with subdomains / exact / keyword), IP or range, GeoIP country (`kr, jp, us`), Geosite category (`google, netflix, category-ads-all`), destination port (`443, 8000-9000`), program name (`chrome.exe`), private network.
- Inside one rule, any one of the address conditions (domain, IP, GeoIP, Geosite, private network) is enough, while port and program must also match. Separate several values with commas.
- The **Simple** view is one row per condition, with a program picker and templates (ads and trackers → Block, local network → Direct, sites of one country and so on). **Advanced** shows every field.
- **Client IP / range** (`192.168.0.10, 10.0.0.0/24`) sends each device on the LAN its own way, and **From cards** makes a rule count only for the cards named (one Router shared by several cards). Both must match too, like port and program.
- Program rules work for connections from this PC. ProxyDock downloads the GeoIP and Geosite rule files itself and refreshes them every day; if it cannot, it keeps the previous copy.

## IF

- One condition splits traffic into **then / else**.
- In **manual switch** mode there is no condition: switched on, everything goes to then; off, to else. This makes a handy kill switch. Flip it on the block, on the list card, or from the tray menu and status window.

## Group

- **auto**: uses the fastest member. You set the test address, the interval (10 to 3600 s) and the tolerance (0 to 5000 ms). It only switches when another member is faster by more than the tolerance.
- **failover**: uses the first member that works. When it fails it moves to the next and stays there until that one fails too.
- **select**: uses the member you choose, which you change in the editor, in the block's right-click menu or in the tray (running cards restart).
- Pick the members in the editor or link them on the canvas to the group's **members** output. A group with no members is an error. There is no load balancing.

## DNS block

- It sits right behind a card (card → DNS → router or exit). The cards passing through look names up with this block instead of their own DNS settings, and their traffic goes straight on. Behind a router or an exit it does nothing.
- **Servers**: plain (UDP), TCP, DoT (`tls://`), DoH (`https://`), DoQ (`quic://`), HTTP/3 (`h3://`), `local` (the PC's DNS). Per server you can pick the exit it is asked through (for example the company DNS through the company VPN), the default server, asking all at once (race, up to 5) and the address family.
- **Rules**: from the top, look at domain, suffix, keyword or Geosite and ask another server, or answer no such name (NXDOMAIN) or a null address (0.0.0.0).
- **Records**: fixed A, AAAA, CNAME and TXT answers, like a hosts file. `*.name` covers every name below it.
- A TUN card answers the apps' DNS queries themselves. A DNS server inbound can be linked to this block too.

## Chains (via) and UDP

- Choose an exit's **Through** and its connection goes through another exit (for example through a company proxy to a Shadowsocks server). UDP works over a chain, and a double VPN (WireGuard inside WireGuard) works too.
- Hysteria and Hysteria2 use QUIC (UDP), so they **cannot go through another exit**.
- WireGuard and TUIC need UDP, so they cannot go through an HTTP, HTTPS or SOCKS4 proxy or Direct. What they can go through: Shadowsocks, Hysteria, Hysteria2, WireGuard, SOCKS5, VLESS, VMess, Trojan, TUIC and subscriptions.
- Direct ends a chain, and no chain goes through a group. The editor and the checks report combinations that do not fit as errors.

## Pass-through and wireless pairs

- A **pass-through** is a box that tidies up wiring. You set the number of inputs and outputs (lanes) and edit the inner wiring as **Straight** or **Routed** (wire lanes freely). Each lane has a name chip (double-click to rename); collapsed, it is a small block but its inner lines stay visible.
- A **wireless pair** links two distant blocks with no line. The input block and the output block carry the same pair number.
- Neither costs anything at run time; they only tidy the paths.

---

← [Block types](Block-Types) · [Home](Home) · [Log, stats and connection test](Logs-and-Statistics) →
