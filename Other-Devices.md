<sub>**English** · [한국어](다른-기기에서-쓰기) · [日本語](ほかの端末で使う) · [简体中文](在其他设备上使用) · [繁體中文](在其他裝置上使用)</sub>

## Let a phone connect to your PC

1. Add a **server** inbound block: Shadowsocks, Hysteria2, WireGuard, VLESS, VMess, Trojan, TUIC or AnyTLS, and set its password (the editor can make one).
2. Link it to an outbound block and run it.
3. Right-click the block → **QR code for clients**, and scan it with the app on your phone (v2rayNG, Shadowrocket, the WireGuard app ...).
   For WireGuard, add a device in the editor and scan that device's QR code. For OpenVPN, see below.

**From outside your home**: forward the port on your router to this PC (UDP for WireGuard and Hysteria2, UDP or TCP for OpenVPN as you set it).

**Another PC on the same network**: an HTTP or SOCKS5 block on `0.0.0.0` with a password also works.

## An OpenVPN server

For the official OpenVPN app, on a phone or a PC. It has no password or QR code: each device gets its own `.ovpn` file.

1. Add an **OpenVPN** inbound block. Choose UDP (faster) or TCP (gets through networks that block UDP); the port is 1194 unless you change it.
2. In the editor, type a name under **Add device** for each phone or PC and press **Add**. Press **Save .ovpn** beside each device, then save the card.
3. Link the block to an outbound block and run it.
4. Move the file to the device and open it in the OpenVPN app.

- A new card lets devices reach the internet but not your local network. To allow it, turn off **Block private network destinations** in the card's editor.
- After you change UDP/TCP, the port or the address devices connect to, save a new `.ovpn` for each device.
- Remove a device in the editor and its file no longer connects.
- The devices' IPv6 is refused, so it does not leak past the VPN. If the exit has IPv6, you can choose **Allow**.

## One address for all your servers

**Settings → Remote access → Subscription for other devices** gives one address. Add it as a subscription on a phone and it gets every server card that is running, except WireGuard and OpenVPN, which are set up device by device. Add `/clash` to the end for Clash apps.

## A PAC file

HTTP and SOCKS5 blocks can serve a **PAC file** (automatic proxy setup). Copy its address from the block's menu and set it as "automatic proxy" on a device. Local addresses go direct.

## Control RouteDock from your phone

**Settings → Remote access → Web dashboard** gives a private web page (copy the address or scan the QR code). From a phone on the same network you can start and stop cards, flip switches, pick group members and change profiles.

## Keep it safe

- Anyone who has these addresses, QR codes or `.ovpn` files can use your cards. Do not share them.
- On `0.0.0.0`, always set a password. RouteDock warns in the log when you do not.
- Repeated wrong passwords block that address for a while.

---

← [Routing](Routing) · [Automation](Automation) →
