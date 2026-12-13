<sub>[한국어](Troubleshooting-ko)</sub>

## Common problems

| Problem | What to check |
|---|---|
| A card does not start | Read the error reason on the card and use **Check availability** to see whether the port is already in use. With automatic restart off it fails once and stops. The event log keeps the reason |
| It connects but no site opens | Is the app-wide switch on Home off (the log says "Blocked (ProxyDock off)")? Check allowed domains, block private network and the Router rules |
| Other PCs cannot connect | Is the address `0.0.0.0` and not `127.0.0.1`? Is the Windows firewall's block external access on? Is the router forwarding the port? |
| Server name or certificate error | Check the SNI in the editor and press **Detect from server**. For a self-signed server pin the fingerprint |
| A subscription loads no servers | Change Fetch as to Clash or v2rayN. Entries it does not support are skipped |
| A chain shows an error | Hysteria and Hysteria2 cannot go through another exit; WireGuard and TUIC cannot go through HTTP, SOCKS4 or Direct |
| TUN will not start | Did you allow administrator rights (UAC, a password on macOS and Linux)? Try a stack other than mixed. It has not been tried enough on real setups yet |
| IPv6 stops working with TUN | Turn off strict route |
| Only some apps misbehave | Change the TUN network stack |
| The port changed | If another program took a port the app had picked itself, it starts again on a new one |
| A Direct line VM is not ready | Is Hyper-V on (Pro or later), did you allow administrator rights? Look at the state and press **Check now** |
| The update will not install | It works only from an installed copy. If ProxyDock runs as administrator, accept the quit prompt |

## Shortcuts

| Key | Action |
|---|---|
| Alt+1 to 9 (or Ctrl+1 to 9, Cmd on macOS) | Home · Canvas · Proxies · Stats · Connections · Connection test · Log · Routines · Settings |
| Ctrl+S | Apply settings / save in the editor |
| Esc | Close confirm, consent, program picker, update windows and toasts; clear the log selection |
| Ctrl+F | Go to the log search box |
| Ctrl+C | Copy the selected log lines |
| Ctrl+Z / Ctrl+Y | Canvas undo / redo |
| F2 · Ctrl+D · Delete | Rename · duplicate · delete |
| Ctrl+0 | Fit the canvas view |
| Tab / Shift+Tab | Next / previous control (focus ring only with the keyboard) |
| Space / Enter | Press the focused control |
| Mouse back / forward | Go back / forward a page (Windows) |

## Command line and settings location

- `--hidden` starts in the tray with no window, `--logs` opens the log page and `--version` shows the version.
- Settings live in `%APPDATA%\ProxyDock` (Windows), `~/Library/Application Support/ProxyDock` (macOS) or `~/.config/ProxyDock` (Linux). Set the environment variable `PROXYDOCK_HOME` to use another folder (portable use). The settings of 2.x (the Python app) are read as they are.
- macOS and Linux have no firewall rule and no "Run as administrator" (TUN asks for the password when it starts). Both have not been tried enough on real machines yet.


### Limitations

- macOS and Linux are built and tested automatically but not tried on real machines yet.
- macOS / Linux: no rule that blocks other PCs (use the system's firewall), no "Run as administrator" at start (a
  TUN card asks for the password when it starts), the monitor's colour profile is not read (sRGB is assumed),
  and the mouse's back / forward buttons do not go back.
- Linux: the system proxy (PC block) is set for GNOME and KDE only; notifications need `notify-send`.
- TUN has not been tried on real setups yet.
- SOCKS4 has no password: use it only on this PC.
- Server cards for VLESS, VMess, Trojan, TUIC and AnyTLS have no WebSocket or gRPC transport.
- Global hotkeys on Linux work on X11 only, not Wayland.
- Routines on Linux read the Wi-Fi name with `iw`, `iwgetid` or NetworkManager (`nmcli`); without any of them, wired / Wi-Fi, address ranges and gateways still work. On macOS 14 and later the Wi-Fi name may be hidden without location access; match by gateway instead.
- Direct line: on Windows it needs Hyper-V (Pro, Enterprise or Education) and administrator permission; each VM
  shows up on your router as a new device (its own MAC and IP address), and a provider that gives one address per
  line may not give it one. Its traffic shows your real IP address and no VPN protects it: you are responsible for
  using it (the app asks before making a VM).
- Direct line on Linux: tried in a container only (a network namespace with macvlan; Wi-Fi uses ipvlan, where
  DHCP may not work: use a fixed address). Needs `ip` (iproute2) and root through pkexec.
- Direct line on macOS (Apple Silicon): written and type-checked, but **not tried on any Mac yet**
  (Virtualization.framework with a bridged vmnet interface, which needs the helper to run as root).

---

← [Direct line](Direct-Line) · [Home](Home)
