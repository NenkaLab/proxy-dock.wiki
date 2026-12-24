<sub>**English** · [한국어](회선-직결) · [日本語](回線直結) · [简体中文](线路直连) · [繁體中文](線路直連)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/direct-line-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/route-dock/main/docs/images/wiki/direct-line-light.png" width="100%" alt="Direct line settings">
</picture>

When a VPN or TUN takes over your whole PC, **Direct line** lets chosen blocks skip it and go straight out through your network card. You do not need to change the VPN's settings.

## How to use it

1. **Settings → Direct line**: type a name and press **Add**. Choose its network card (wired or Wi-Fi) and press **Create**. Read the warning and accept it.
2. Edit an outbound block and set **Network interface** to **Direct line (*name*)**.
3. Traffic through that block now goes around the VPN.

You can make several. On Windows each one is a tiny virtual machine; RouteDock creates, starts and watches it for you, and restarts it if it loses the internet.

## Before you use it

- This traffic shows your **real IP address**. The VPN's protection does not cover it.
- With a company or school VPN this may be against their rules. You are responsible for using it.
- Each one appears on your router as a new device. Some internet providers give only one address per line, and then it may not get one.

## What it needs

| System | Needs |
|---|---|
| Windows | Windows Pro, Enterprise or Education (Hyper-V) and administrator permission |
| Linux | `ip` (iproute2) and root through pkexec. Tried in a container only |
| macOS | Apple Silicon. Not tried on a real Mac yet |

---

← [Settings and backup](Settings-and-Backup) · [Troubleshooting](Troubleshooting) →
