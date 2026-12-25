<sub>**English** · [한국어](설치) · [日本語](インストール) · [简体中文](安装) · [繁體中文](安裝)</sub>

Download from [Releases](https://github.com/NenkaLab/route-dock/releases). The engine that runs the cards ([sing-box](https://github.com/SagerNet/sing-box)) is included.

## Windows 10 / 11

Run `RouteDock-<version>-windows-x64-setup.exe`. It installs for your user only, so no administrator rights are needed.

Prefer no installer? The `.zip` is the same app in a folder.

## macOS (Apple Silicon)

1. Open the `.dmg` and drag RouteDock into Applications.
2. The app is not notarized by Apple, so macOS blocks the first start. Go to **System Settings → Privacy & Security** and click **Open Anyway**.

Or remove the download mark in Terminal:

```
xattr -dr com.apple.quarantine /Applications/RouteDock.app
```

## Linux (x64)

Make the `.AppImage` executable (`chmod +x`) and run it. The `.tar.gz` is the same app in a folder.

## Where settings are kept

| System | Folder |
|---|---|
| Windows | `%APPDATA%\RouteDock` |
| macOS | `~/Library/Application Support/RouteDock` |
| Linux | `~/.config/RouteDock` |

Coming from version 2.x or 3.x? Your settings are read as they are.

## Updates

RouteDock checks for a new version once a day and installs it for you (installed copies only). You can turn this off in **Settings → System and startup**.

---

← [Home](Home) · [Quick start](Quick-Start) →
