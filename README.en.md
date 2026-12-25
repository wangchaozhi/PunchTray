<div align="center">

<img src="assets/punchtray.svg" width="96" height="96" alt="PunchTray Logo" />

# PunchTray

<p align="center">
  <img src="docs/cover.png" alt="PunchTray cover" width="800" />
</p>

**Native C++ system-tray app showing missed Beisen iTalent attendance punches in a liquid glass card**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/PunchTray?color=007aff&label=Release)](https://github.com/wangchaozhi/PunchTray/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/PunchTray?style=flat&color=f59e0b)](https://github.com/wangchaozhi/PunchTray/stargazers)

[简体中文](README.md) | **English** | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/PunchTray/releases/latest)

</div>

A system-tray app for Beisen iTalent (北森 iTalent) attendance. It runs in the tray, calls the attendance `TableList` API on a timer, parses the "未打卡" (missed punch) records, and shows them in a frosted "liquid glass" card in the top-right corner of the screen.

## Features

- Left-click the tray icon to show or hide the card. Right-click for: **立即刷新** (refresh now), **设置** (settings, e.g. updating the Cookie), **打开配置文件** (open the config file), **开机自启动** (launch at login; Windows uses the HKCU Run key, macOS a LaunchAgent, Linux `~/.config/autostart`), and **退出** (quit).
- The tray icon shows a red badge with the number of missed punches, or an orange `!` when the query fails or the Cookie has expired.
- Drag the card anywhere; the position is remembered. Double-click the card (or use **面板回到右上角** in the tray menu) to snap it back to the top-right corner.
- Only one instance runs per user; launching it again just shows the existing card.
- When a new missed punch appears, the card pops up automatically. For today's records it counts down to the punch time.

## Configuration

The config file is `config.json` in Qt's `AppConfigLocation`:

| Platform | Path |
| --- | --- |
| Windows | `%LOCALAPPDATA%\PunchTray\PunchTray\config.json` |
| macOS | `~/Library/Preferences/PunchTray/PunchTray/config.json` |
| Linux | `~/.config/PunchTray/PunchTray/config.json` |

Fields: `cookie`, `staffId`, `staffText`, `url`, `intervalMinutes`, `daysBack` (0 = today only), `autoPopup`.
When the Cookie expires, the server returns a 302 redirect to the login page. The card then shows "登录已失效" (session expired): copy a new Cookie from the browser and paste it into **设置** (settings).

## Build (Qt 6.5+)

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=<Qt>/6.x/<kit>
cmake --build build --config Release
```

On Windows, run `windeployqt --release build\Release\PunchTray.exe` afterwards. On macOS, use `macdeployqt`.

## Auto Update

When the app starts and every 6 hours after that, it checks the latest GitHub Release. You can also check from the tray menu (**检查更新**).
If a newer version exists, a notification appears. Clicking it, or choosing **更新到 vX** in the tray menu, downloads the package for your platform and installs it:

- **Windows:** unpacks the zip over the program folder. The folder must be writable, so don't put it under Program Files.
- **macOS:** replaces the running `.app` bundle with the one from the dmg.
- **Linux:** replaces the running AppImage file.

The app then restarts. `PunchTray --update` does the same from the command line without asking; if PunchTray is already running, the running instance performs the update. If it can't tell how it was installed, it opens the release page in the browser instead.
While the repository is private, the GitHub API needs a token. Enter it in **设置** (Settings) → **GitHub Token**. A fine-grained token with read-only Contents permission is enough.

## Release

`.github/workflows/release.yml` builds Windows x64 (zip), macOS arm64 (dmg) and Linux x64 (AppImage) packages and publishes them as a GitHub Release. It runs either way:

- Push a tag: `git tag v1.0.1 && git push origin v1.0.1`.
- Run "Build and Release" manually from the Actions tab. Leave the tag empty to bump the latest tag's patch version.

The macOS build is only ad-hoc signed. On first launch, right-click the app and choose Open.

## Liquid Glass

The card captures the desktop behind it, then blurs it, boosts its saturation and magnifies it slightly to look like refraction. It adds a rim highlight, a specular sheen and a gradient bevel on top. Text switches between light and dark based on the brightness of the background.

- **Windows 10 2004+:** the window is excluded from screen capture (`WDA_EXCLUDEFROMCAPTURE`), so the backdrop refreshes live while the card is visible. Set `PUNCHTRAY_CAPTURABLE=1` if you need to take a screenshot of the card.
- **macOS:** the backdrop is captured once each time the card is shown, which requires the "Screen Recording" permission. Without it, the card falls back to a semi-transparent gradient.
- **Linux X11:** same as macOS. On Wayland, the screen can't be captured, so the card uses the fallback gradient.
