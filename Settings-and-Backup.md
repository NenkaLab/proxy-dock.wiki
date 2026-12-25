<sub>**English** · [한국어](설정과-백업) · [日本語](設定とバックアップ) · [简体中文](设置与备份) · [繁體中文](設定與備份)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/settings-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/settings-light.png" width="100%" alt="Settings">
</picture>

Change something and a bar appears at the bottom: press **Apply** (or Ctrl+S) to save, or **Revert** to undo it. You can look at another page first; the changes wait.

## What is where

Each category has a tab. Features you turn on or off as a whole (web dashboard, sign-in, subscription, automatic backups) show their settings only while their switch is on. The search box at the top (**Ctrl+F**) finds any setting, in every tab, by a word of its name or description and takes you to it.

| Tab | Main settings |
|---|---|
| Cards and DNS | Allowed sites, block private network, idle timeout, DNS server, watch exits. Each card can override these in its editor |
| Display | Language (8), technical terms, theme and colour, text size, quit with the X button; window opacity and fonts |
| System and startup | Start at login, run as administrator, check for updates at start, hotkeys, firewall rule against other devices, newest sing-box (experimental) |
| Remote access | Web dashboard (port, address, HTTPS, sign-in), subscription for other devices. See [Other devices](Other-Devices) |
| Direct line | See [Direct line](Direct-Line) |
| Logs and backup | Save logs to files, hide addresses in them, daily log backup; back up and restore all settings, automatic backup |
| App lock | Ways to unlock, when to lock, two-step code, admin lock. See below |
| About | Versions of RouteDock and sing-box, how to use, licences |

## Backup

- **Back up the settings** saves all blocks, cards and settings to one file, with the passwords as they are: keep it safe. **Restore from a backup** brings it back; Ctrl+Z on the canvas brings the old blocks back.
- **Back up the settings automatically** saves at the interval you choose, and can delete backups older than the time you set.
- Automatic backups are locked to your user account, so passwords are not stored in plain text. For a backup to use on another PC, turn on **Restorable on other PCs**. That file holds the passwords as they are, so keep it safe.

## The window

- The **pin** button keeps the window on top.
- The **opacity** button opens a slider that makes the window see-through.
- In a narrow window the list of pages folds away. The **menu** button at the top left opens it over the page; press beside it or Esc to close it.

## App lock

**Settings → App lock** encrypts all the settings and asks for a way to unlock (a password, a PIN, a key file, Windows Hello ...) when RouteDock opens and before a setting changes. The cards keep running while it is locked. Write down the **recovery phrase** you get when you turn it on: it opens the settings when every other way is lost.

## Your passwords

Passwords, keys and subscription addresses are stored encrypted (Windows DPAPI, macOS Keychain, Linux Secret Service).

---

← [Monitoring](Monitoring) · [Direct line](Direct-Line) →
