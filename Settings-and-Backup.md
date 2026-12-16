<sub>**English** · [한국어](설정과-백업) · [日本語](設定とバックアップ) · [简体中文](设置与备份) · [繁體中文](設定與備份)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/settings-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/settings-light.png" width="100%" alt="Settings">
</picture>

Change something and a bar appears at the bottom: press **Apply** (or Ctrl+S) to save.

## What is where

Features you turn on or off as a whole (watch exits, web dashboard, sign-in, subscription, automatic backups) are cards with a switch on top: their settings show only while the switch is on. Settings you rarely change are folded under **Advanced**. The search box at the top (**Ctrl+F**) finds any setting by a word of its name or description and takes you to it.

| Category | Main settings |
|---|---|
| General | Language (8), theme and colour, text size, app scale, quit with the X button; window see-through and fonts |
| System and startup | Start at login, run as administrator, hotkeys, firewall rule against other PCs |
| Proxy | Allowed sites, block private network, idle timeout, DNS server, watch exits. Each card can override these in its editor |
| Remote access | Web dashboard (port, address, HTTPS, sign-in), subscription for other devices. See [Other devices](Other-Devices) |
| Proxy engine | sing-box version |
| Logs and backup | Save logs to files, hide addresses in them, daily log backup; back up and restore all settings, automatic backup |
| Updates | Check for updates at start |
| Direct line | See [Direct line](Direct-Line) |

## Backup

- **Manual backup** saves all blocks and settings to one file. **Open** restores it; Ctrl+Z on the canvas brings the old blocks back.
- **Automatic backup** saves at the interval you choose and keeps as many as you want.
- Backups are locked to your user account, so passwords are not stored in plain text. To move settings to another PC, turn on **plain text** for that backup, and keep the file safe.

## The window

- The **pin** button keeps the window on top.
- Hover over the title bar for a slider that makes the window see-through.
- In a narrow window, buttons show only their icons.

## Your passwords

Passwords, keys and subscription addresses are stored encrypted (Windows DPAPI, macOS Keychain, Linux Secret Service).

---

← [Monitoring](Monitoring) · [Direct line](Direct-Line) →
