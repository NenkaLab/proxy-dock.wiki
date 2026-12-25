<sub>**English** · [한국어](빠른-시작) · [日本語](クイックスタート) · [简体中文](快速上手) · [繁體中文](快速入門)</sub>

This makes your first **card**: a local proxy that your browser can use, going out through a server you have.

## 1. Make a card

**Step by step**: on the first start, with an empty canvas, RouteDock opens a guide. Choose **Make a card step by step**. Later, the same steps are behind **New card** on Home and **New card, step by step...** in the canvas menu. Choose who uses it, where it goes out (a share link, a subscription, a server you know ...), and its name and port. RouteDock makes it, starts it, checks the connection and shows the address to use.

**By hand**, block by block:

1. Open **Canvas**.
2. Press the **+** button (or right-click an empty spot) and add an **inbound** block, for example **SOCKS5**. This is the door on your PC.
3. Add an **outbound** block for your server, for example **Shadowsocks**, and fill in its address and password.
   Have a share link (`ss://`, `vless://`, `hy2://` ...)? Copy it and choose **Add outbound → From a share link (clipboard)** instead.
4. Drag from the inbound block's pin to the outbound block's pin to link them.

Double-click any block to edit it.

## 2. Turn it on

A card made step by step already runs. Otherwise right-click the inbound block → **Run**, use its switch on **Home**, or click it in the tray menu. It shows *Running*, or *Error* with the reason.

One inbound block and the path behind it is called a **card**. Each card runs on its own, so if one fails the others keep going.

## 3. Use it

Right-click the inbound block → **Copy address/link for clients**. You get something like `127.0.0.1:1080`. Put it in your browser's or app's proxy settings as SOCKS5.

Other ways to use it:

- **The whole PC**: use an **HTTP** or **SOCKS5 + HTTP** inbound and choose **Use as the PC proxy** from its menu. Windows uses it while the card runs, and your old setting comes back when you stop it.
- **Every app, even ones with no proxy setting**: use a **TUN** inbound (needs administrator rights).
- **A phone**: see [Other devices](Other-Devices).

## The Home page

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/home-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/home-light.png" width="100%" alt="Home">
</picture>

- The big switch turns all of RouteDock on or off. Off, every card stays ready but refuses all traffic, so it works as a kill switch.
- Below it: live speed with a 60-second graph, every card with its own switch (and why one failed), your IF switches, [Direct line](Direct-Line) VMs, profiles and routines.
- **New card** makes another one step by step, and **Stop all** stops every card.

## The tray

Closing the window keeps RouteDock running in the tray.

- **Left-click** the tray icon for a small status window.
- **Right-click** it to start or stop cards, flip switches, or quit.

---

← [Installation](Installation) · [Canvas](Canvas) →
