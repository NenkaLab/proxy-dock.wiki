<sub>**English** · [한국어](자동화) · [日本語](自動化) · [简体中文](自动化) · [繁體中文](自動化設定)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/routines-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/routines-light.png" width="100%" alt="Routines">
</picture>

## Profiles

A profile is a whole board saved under a name, such as *Home* or *Office*. Save one or switch on the Home page, or by right-clicking the empty canvas → **Profiles**. Switching saves the board you leave first.

## Routines

The **Routines** page does things for you when something changes.

Each routine has:

- **When**: the conditions, for example *on the Wi-Fi OFFICE-WIFI*, *wired network*, *my address is in 10.20.0.0/16*, *between 23:00 and 07:00*, *on weekdays*. All must match, or any one.
- **Then**: what to do: load a profile, flip a switch, turn ProxyDock or a card on or off, pick a group member, show a notice.
- **Otherwise** (optional): what to do when the routine stops being active.

**This network** fills in the network you are on now. ProxyDock checks the network every 20 seconds and the time every minute.

Examples:

- At the office, load the *Office* profile; elsewhere, load *Home*.
- At night, turn the kill switch off.

## Schedules

Cards, IF switches and hand-picked groups have a **Schedule** section in their editor. For example: start a card at 09:00 on weekdays, or use the *Work* server from 08:00 and *Home* from 18:00.

## Hotkeys

**Settings → System and startup → Hotkeys**: keys that work in any program, to turn ProxyDock on or off, flip a switch, or move a group to its next member.

## Command line

`proxydock-ctl` (next to the app) controls a running ProxyDock from a terminal or script:

```
proxydock-ctl status
proxydock-ctl start "Browser (HTTP)"
proxydock-ctl switch "Kill switch" off
proxydock-ctl group "Fastest VPN" "Tokyo WireGuard"
proxydock-ctl profile Home
proxydock-ctl off
```

---

← [Other devices](Other-Devices) · [Monitoring](Monitoring) →
