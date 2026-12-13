<sub>[한국어](Direct-Line-ko)</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/direct-line-dark.png">
  <img src="https://raw.githubusercontent.com/NenkaLab/proxy-dock/main/docs/images/wiki/direct-line-light.png" width="100%" alt="Direct line settings">
</picture>

## What it is for

Even when a VPN, TUN or another app holds the whole PC's network, setting a block's **Network interface** to **Direct line** sends only that block straight out through the network card. You do not have to touch the VPN's split-tunnel settings.

## How to use it

- In **Settings > Direct line**, add a VM with a name, choose its network card (wired / Wi-Fi), memory (200 to 2048 MB) and address (DHCP, or a fixed address, gateway and DNS), then press **Create**. A warning appears when you create it for the first time and when you change the network card; you must tick the box that accepts the responsibility before [Create] works.
- Then choose "Direct line (name)" as the network interface of an exit block. The editor shows a ⚠ warning that your real IP is exposed.
- You can have several VMs. Deleting one removes the VM and the virtual switch ProxyDock made for it.

## VM settings and state

- **On switch**: off stops the VM and the cards that use it. A card cannot use a VM that is off.
- **Keep the VM running**: off, the VM stops when the last card using it stops; on, it keeps running and VMs left on are started with the app.
- **Health watch**: Healthy / Unstable / Network card not connected / No address from the router / Gateway not answering / VM not answering, with uptime, recent failures and recovery count. **Check now** tests at once.
- **Auto recovery**: when the internet is not reachable it asks for the address again, and if that fails it restarts the VM (at most 3 times an hour, the cards keep running).
- **Maximum speed** (Windows): a speed limit on the VM's network card, applied at once.
- An admin helper gets permission once per run, creates the VM and links it to a 127.0.0.1 port. The SOCKS5 inside the VM has a random account that changes at each start, so no other program on the PC can use this path. The VM image is downloaded from the release the first time and checked with SHA256SUMS.

## By platform

| Platform | How it works |
|---|---|
| Windows | A tiny Linux VM on a Hyper-V (Pro / Enterprise / Education) bridge switch. Needs administrator permission |
| Linux | No VM: a network namespace (macvlan, ipvlan for Wi-Fi). Needs `ip` (iproute2) and pkexec. Tried in a container only |
| macOS (Apple Silicon) | A Virtualization.framework VM. Not tried on a real Mac yet |

## Cautions

- This traffic shows your real IP address and the VPN's kill switch and DNS protection do not cover it. With a company or school VPN this may break their rules, and you are responsible for what follows from turning it on.
- A VM shows up on your router as a new device (its own MAC and IP). A provider that gives one address per line may not give it one.

---

← [Settings and backup](Settings-and-Backup) · [Home](Home) · [Troubleshooting](Troubleshooting) →
