<sub>[한국어](More-Features-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/routines-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/routines-light.png" width="100%" alt="Routines">
</picture>

- **Subscription for other devices** (Settings → Proxy defaults): phones and other PCs on the network add one address as a subscription and get the running server cards they can reach (Shadowsocks, Hysteria2, SOCKS5, HTTP), as share links or, with `/clash` at the end, a Clash file. Keep the address private: it carries the passwords.

- **Usage over time** (Statistics): besides the live minute, the graph shows the last hour, day or 30 days, and the totals for today and this month; they are kept across restarts (`usage.json`). A card can have a **monthly limit** (GB, in its editor): reaching it notifies you, or notifies and stops the card.

- **Connections** page (Alt+5): every running card's open connections, refreshed each second: where each goes, its rate, the card, client, program, exit and rule that matched, the amount and age. Filter by any word, close one connection or all shown.

- **Rule lists** (router condition "Rule list (URL or file)"): a web address or a file of a sing-box rule-set (.srs or .json), a Clash rule-provider, an AdGuard / Adblock list or a hosts file. ProxyDock converts it to a rule-set; a web list is refreshed daily (the last copy keeps working offline), a file is read again at each start.

- **Canvas notes, search and minimap** (empty canvas right-click): "Add a note" puts free text on the board (move it by its top strip); Ctrl+F finds blocks by name or text and goes to each match with Enter; "Minimap" shows the whole board in the corner, click it to go there.

- **First-run guide**: on an empty board ProxyDock offers a way to start: a local SOCKS5 proxy, a server from a copied share link, a subscription, or exploring the canvas yourself.

- **Profiles** (empty canvas right-click → Profiles): keep whole boards under names, such as Home and Work, and switch in one step; the board you leave is saved into its profile first and the new board's autostart cards start. `proxydock-ctl profile <name>` switches too.

- **Routines** (its own page, Alt+8): what to do when the network, the time or another routine says so, and what to do when that stops. Each routine is a card with a name. **When**: all of its conditions hold, or any one of them: a wired network is connected, a Wi-Fi is (any, or one by name), a network's name, this PC's address is in a range (such as `10.20.0.0/16`), the gateway is an address, no network at all, a time of day (`22:00`–`06:00` goes over midnight), weekdays, or another routine is active; any condition can be turned round (**Not**), and conditions can be put in groups of their own, two steps deep ("wired and the office gateway, or the office Wi-Fi"). A routine can instead be **Any other network**: active while no other routine is. **Then**: load a profile, turn a switch on or off, turn ProxyDock on or off, start or stop a card, pick a hand-picked group's member, show a notification, or run another routine's actions. **Otherwise** (optional): what to do when the routine stops being active. **This network** fills in the network this PC is on now; the arrows set the order (the first profile wins); a routine can be switched off without deleting it, and stops without its Otherwise. A routine that is active has a coloured border; what is wrong with one is written at the top. ProxyDock looks at every connection (wired, Wi-Fi; TUN and virtual adapters left out) every 20 seconds and at the time every minute, on Windows, macOS and Linux alike.

- **Import a whole config** (canvas menu → Import a Clash / sing-box config..., or `proxydock-ctl import <file>`): a Clash / mihomo YAML or a sing-box JSON becomes blocks: its servers, its proxy groups as groups, its rules as one Router (DOMAIN, DOMAIN-SUFFIX, DOMAIN-KEYWORD, IP-CIDR, GEOIP, GEOSITE, DST-PORT, PROCESS-NAME, SRC-IP-CIDR, RULE-SET, MATCH) and a stopped Mixed card on its port. What has no block (AND/OR rules, providers) is listed in the log.

- **Server cards for other devices**: VLESS (TLS or REALITY, Vision flow), VMess, Trojan, TUIC and AnyTLS inbounds. A new card gets a UUID / password (and a REALITY key pair and short ID) at once; with TLS a self-signed certificate is made unless you give one. The card's QR, "Copy address" and the subscription for other devices hand out the matching share link.

- **Web dashboard** (Settings → Proxy defaults): a page for a phone's browser on the same network, at a secret address (Copy or QR code). It shows the cards, IF switches, hand-picked groups and profiles and changes them (start / stop, on / off, member, profile, ProxyDock's own switch). Anyone with the address can use it: keep it private. The address it listens on is a setting too: 0.0.0.0 for every network, 127.0.0.1 for this PC only, or one of this PC's addresses. The port is set in its own row: **Automatic** picks a free port no card uses and keeps it while it stays free; with Automatic off the port is kept for the dashboard, and saving refuses it while a card listens on it.

**Check exit IP and DNS** (an exit's menu) shows the address sites see through that exit, with its country and network, and the DNS servers that look names up for it (with the bash.ws service). A warning appears when the DNS servers are in another country.

**Watch exits** (Settings > Proxy defaults) measures the exits of running cards every few minutes. When one fails twice in a row, a notification and a log line say so, and again when it answers.

---

← [Log, stats and connection test](Logs-and-Statistics) · [Home](Home) · [Settings and backup](Settings-and-Backup) →
