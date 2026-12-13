<sub>[한국어](Settings-and-Backup-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/settings-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/settings-light.png" width="100%" alt="Settings">
</picture>

## The settings page

Settings is a list of categories: Proxy defaults / System / Display / Engine / Logs / Backup / Updates / Direct line. Below them are How to use (this help), About and Licenses. When you change something, an apply bar appears at the bottom: [Apply] or Ctrl+S saves, cancel reverts. If you try to leave for another page without applying, the bar shakes, turns red and the page stays.

## Proxy defaults

- **Allowed domains** (`*` = all, `*.example.com` = including subdomains), **block private network** (private IPs, localhost) and **idle timeout**.
- **Log connections**, **log close details**, **DNS server** (several separated by commas) and **DNS through the outbound**.
- Each card can override them with its local settings in the editor.

## System

- **Start at login** and **hide the start notice** (on Windows it starts with `--hidden`).
- **Run as administrator** (Windows): from the next start a single elevated copy opens through UAC. If you refuse UAC it keeps running without administrator rights and the log gets a warning.
- **Hotkeys**: keys that work in any program while ProxyDock runs: turn ProxyDock on or off, flip an IF switch, move a hand-picked group to its next member. Click the field and press the keys (Ctrl, Alt or Win with a key; F1–F24 alone). A key another program already holds is shown in red. On Linux they need X11.
- **Command line**: `proxydock-ctl` (next to ProxyDock) controls the running app from a terminal or script: `proxydock-ctl status`, `start|stop|restart <card|all>`, `switch <name> on|off|toggle`, `group <name> <member>`, `on|off`. Names are matched in any case. Exit code 0 = done, 1 = not done, 3 = ProxyDock is not running.
- **Windows firewall** block external access: turns a rule on or off that blocks connections from other PCs into ProxyDock, sing-box and Hysteria (UAC). The same PC (127.0.0.1) still works.

## Display

Language (8), **Technical terms** (networking words such as inbound, outbound and router as tools and documents write them, instead of plain words), theme (system / light / dark), theme colour (app default / system accent / preset / custom), app scale, text size, UI font and log font.

## Engine

Shows the version of the bundled sing-box. **Use the latest sing-box** (experimental) downloads the newest version in the background.

## Logs

Log text size, save to file, hide addresses in saved logs, the saved log size and deleting it, and opening the log folder. You can have the logs **backed up once a day as tar.xz**; set how long to keep them (days, months, years) and older backups are deleted automatically.

## Backup

- **Manual backup**: saves all blocks, cards and settings to one file (JSON); [Open] restores it. Restoring asks first, and Ctrl+Z brings the blocks back. A file that is not a ProxyDock settings file gives "Not a ProxyDock settings file" and changes nothing.
- **Automatic backup**: saves your settings by itself at the interval you set.
- Backup files are **locked with DPAPI** by default (they open only for this Windows user account), so passwords do not leave in plain text. For a backup you want to use on another PC, turn on the **plain text** switch. The file then holds the passwords as they are, so store it carefully.
- When you restore on another PC, the passwords are encrypted again on that PC.

## Updates

**Check for updates at start** (once a day, sends only the app version) and a **Check now** button. A new version is downloaded for this PC, verified with SHA256SUMS and installed. This works only from an installed copy, and the installer closes a running ProxyDock before changing files. If it runs as administrator, you are asked whether to quit it.

## Title bar

Windows 11 uses a custom one-line title bar (Windows 10 keeps the normal title bar). Hover over the title bar to get an **opacity slider** that makes the window see-through, and a **pin** button keeps the window always on top. The window position is remembered, and in a narrow window buttons keep only their icons.

## Security features

- It stops the endless loop of a card connecting back to its own port.
- Authentication failures are recorded, an IP that keeps failing is blocked for a while, and connections per IP are limited.
- TCP connections with no data for the idle time are closed.
- Passwords, keys and subscription addresses are stored encrypted (Windows DPAPI, macOS keychain, Linux Secret Service, or a key file in the settings folder if there is nowhere else). The engine's config file exists only while it runs.

---

← [More features](More-Features) · [Home](Home) · [Direct line](Direct-Line) →
