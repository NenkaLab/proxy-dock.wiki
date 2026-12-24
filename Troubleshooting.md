<sub>**English** · [한국어](문제-해결) · [日本語](トラブルシューティング) · [简体中文](故障排除) · [繁體中文](疑難排解)</sub>

First look at the **Logs** page: it usually says why.

| Problem | Try this |
|---|---|
| A card does not start | Read the reason on the card. The port may be in use: **Check availability** in the editor |
| It runs but no site opens | Is the big switch on **Home** on? Check the Router rules with **Test rules** in the canvas's [inspection mode](Canvas) |
| My phone or another PC cannot connect | Use the address `0.0.0.0`, not `127.0.0.1`. Check the firewall (and **Settings → System and startup**). From outside, forward the port on your router |
| Certificate or server name error | In the editor, press **Detect from server** next to SNI |
| A subscription shows no servers | Change **Fetch as** to Clash or v2rayN |
| TUN does not start | Allow administrator rights. Try another network stack |
| IPv6 stops working with TUN | Turn off **Strict route** |
| A Direct line is not ready | Is Hyper-V on, and did you allow administrator rights? Press **Check now** |
| The update does not install | It works only for installed copies. Accept the prompt to close RouteDock |

## Keyboard shortcuts

| Key | Does |
|---|---|
| Alt+1 … Alt+8 | Home, Statistics, Connections, Canvas, Routines, Network test, Logs, Settings |
| Ctrl+S | Apply settings / save in an editor |
| Ctrl+F | Search (canvas, connections, logs, settings) |
| Esc | Close a dialog |

## Start options

- `--hidden`: start in the tray without a window.
- `--logs`: open the Logs page.
- `ROUTEDOCK_HOME=<folder>`: keep settings in another folder (portable use).

## Known limits

- macOS and Linux are built and tested automatically, but not tried much on real machines.
- TUN has not been tried enough on real setups.
- macOS / Linux: no firewall rule and no "Run as administrator"; TUN asks for your password when it starts.
- Linux: the PC proxy works on GNOME and KDE; hotkeys work on X11, not Wayland.
- Server blocks for VLESS, VMess, Trojan, TUIC and AnyTLS have no WebSocket or gRPC.

Found a bug? [Open an issue](https://github.com/NenkaLab/route-dock/issues). A security problem? [Report it privately](https://github.com/NenkaLab/route-dock/security/advisories/new), not in an issue ([security policy](https://github.com/NenkaLab/route-dock/blob/main/SECURITY.md)). Something hard to use with a screen reader, the keyboard or large text? [Tell us](https://github.com/NenkaLab/route-dock/issues/new?template=accessibility.yml) ([accessibility](https://github.com/NenkaLab/route-dock/blob/main/ACCESSIBILITY.md)). Want to help? See [contributing](https://github.com/NenkaLab/route-dock/blob/main/CONTRIBUTING.md).

---

← [Direct line](Direct-Line)
