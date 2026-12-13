<sub>[한국어](Getting-Started-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/home-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/home-light.png" width="100%" alt="Home">
</picture>

## What ProxyDock is

ProxyDock is a desktop app that runs several proxies and tunnels side by side. On the canvas you link **inbound** blocks (how traffic enters) to **outbound** blocks (how it leaves) with lines, and turn each card on or off. The engine is [sing-box](https://github.com/SagerNet/sing-box), which comes with the release.

## Basic ideas

- An **inbound** block accepts connections on this PC. Examples: a SOCKS5 port, an HTTP port, TUN.
- An **outbound** block is where the traffic leaves: Direct, another proxy, a tunnel, a subscription and so on.
- **Middle blocks** (Router, IF, Group, DNS, Pass-through) choose the way between inbounds and outbounds.
- A **card** is one path from an inbound block to an outbound block. Each card runs its own engine process, so one card dying does not affect the others.

## Make your first proxy

- On the **Canvas**, add an inbound block (for example SOCKS5) and an outbound block (for example Shadowsocks).
- Drag from the inbound's output pin to the outbound's input pin. Double-click a block to edit it.
- Start the card with the **Run** check on the inbound block, or by clicking it in the tray menu. The card shows Starting / Running / Error (with the reason).
- **Check connection** in the editor tests the current, unsaved settings: it connects to an HTTPS site and checks that the inbound port can be opened.
- If you have a server link, paste it into the editor or add a block straight from the clipboard (see share links in [Block types](Block-Types)).

## Use it in an app

- Right-click an inbound block → **Copy address/link for clients**, then enter it in the app's proxy settings.
  On a phone, **QR code for clients** shows the same address or link as a QR code to scan; a WireGuard server's devices have a **QR code** button for their config.
- The address is `127.0.0.1:port`. Enter it as SOCKS5 or HTTP in a browser or game launcher.
- For programs with no proxy setting (SSH, remote desktop and so on), a **port forward** inbound connects a fixed address and port for them.
- To catch every app at once, use a **TUN** inbound (needs administrator rights, see [Block types](Block-Types)).

## Use it for the whole PC

Right-click an HTTP inbound → **Use as the PC proxy**, and it becomes the Windows system proxy while it runs. The original setting is backed up and restored when you turn it off, quit, or after a crash. You can also press **Restore previous** in the PC bar of the list page. macOS (networksetup) and Linux (GNOME, KDE) work too.

## Use it on phones and other PCs

- For Shadowsocks, Hysteria2 and WireGuard server inbounds, right-click → copy the link and put it in the app on the phone or other PC. For WireGuard you save or copy a `.conf` per device.
- Set the inbound address to `0.0.0.0` to let other PCs connect. Always turn on user authentication and check your firewall. An open proxy without authentication gets a warning in the log.
- To reach it from the internet, forward the port (UDP for WireGuard and Hysteria2) on your router to this PC.

## Home and the app-wide switch

- Home has a big **app-wide switch (kill switch)**. Off, every running card keeps its port open but refuses all connections and cuts the open ones. On again, traffic flows at once without a restart. Each card keeps its own on / off state, and the setting survives a restart.
- You see running and failed cards, live download and upload speed with totals, and the state of the Direct line VMs.
- The same switch is in the tray menu and the tray status window.

## Tray and closing

- X hides the window and the proxies keep running in the tray. Quit from the tray menu (what X does can be changed in the settings).
- **Left-click** the tray icon for the status window: the app-wide switch, running proxies, current speed, connection counts and a 60-second graph. The Switches tab flips IF switches and the Groups tab changes the member of a group you pick yourself.
- The **right-click** menu has Open window, Log, the card list (click to run / stop), Stop all, IF switches, group members, Turn off PC proxy, Restart and Quit.
- Starting the app a second time shows the window that is already open. Start with `--hidden` for the tray only.

---

← [Installation](Installation) · [Home](Home) · [Canvas](Canvas) →
