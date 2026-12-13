<sub>**English** · [한국어](다른-기기에서-쓰기) · [日本語](ほかの端末で使う) · [简体中文](在其他设备上使用) · [繁體中文](在其他裝置上使用)</sub>

## Let a phone connect to your PC

1. Add a **server** inbound block: Shadowsocks, Hysteria2, WireGuard, VLESS, VMess, Trojan, TUIC or AnyTLS, and set its password (the editor can make one).
2. Link it to an outbound block and run it.
3. Right-click the block → **QR code for clients**, and scan it with the app on your phone (v2rayNG, Shadowrocket, the WireGuard app ...).
   For WireGuard, add a device in the editor and scan that device's QR code.

**From outside your home**: forward the port on your router to this PC (UDP for WireGuard and Hysteria2).

**Another PC on the same network**: an HTTP or SOCKS5 block on `0.0.0.0` with a password also works.

## One address for all your servers

**Settings → Proxy defaults → Subscription for other devices** gives one address. Add it as a subscription on a phone and it gets every server card that is running. Add `/clash` to the end for Clash apps.

## A PAC file

HTTP and SOCKS5 blocks can serve a **PAC file** (automatic proxy setup). Copy its address from the block's menu and set it as "automatic proxy" on a device. Local addresses go direct.

## Control ProxyDock from your phone

**Settings → Proxy defaults → Web dashboard** gives a private web page (copy the address or scan the QR code). From a phone on the same network you can start and stop cards, flip switches, pick group members and change profiles.

## Keep it safe

- Anyone who has these addresses or QR codes can use your proxy. Do not share them.
- On `0.0.0.0`, always set a password. ProxyDock warns in the log when you do not.
- Repeated wrong passwords block that address for a while.

---

← [Routing](Routing) · [Automation](Automation) →
