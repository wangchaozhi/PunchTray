<div align="center">

<img src="assets/punchtray.svg" width="96" height="96" alt="PunchTray Logo" />

# PunchTray

<p align="center">
  <img src="docs/cover.png" alt="PunchTray cover" width="800" />
</p>

**原生 C++ 系统托盘应用，以液态玻璃卡片实时提醒北森 iTalent 未打卡记录**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/PunchTray?color=007aff&label=Release)](https://github.com/wangchaozhi/PunchTray/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/PunchTray?style=flat&color=f59e0b)](https://github.com/wangchaozhi/PunchTray/stargazers)

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

[下载最新版](https://github.com/wangchaozhi/PunchTray/releases/latest)

</div>

面向北森 iTalent 考勤的系统托盘小工具。常驻托盘定时调用考勤 `TableList` 接口，解析其中的「未打卡」记录，并在屏幕右上角以磨砂「液态玻璃」卡片形式展示提醒。

## 功能特性

- 左键点击托盘图标显示或隐藏卡片；右键菜单支持：**立即刷新**、**设置**（如更新 Cookie）、**打开配置文件**、**开机自启动**（Windows 使用 HKCU Run 注册表项，macOS 使用 LaunchAgent，Linux 使用 `~/.config/autostart`）以及**退出**。
- 托盘图标会以红色角标显示未打卡条数；当查询失败或 Cookie 失效时显示橙色 `!`。
- 支持任意拖动卡片并自动记住位置；双击卡片（或在托盘菜单点击**面板回到右上角**）可吸附回屏幕右上角。
- 单实例运行（按用户隔离），重复启动只会唤起已有卡片。
- 检测到新的未打卡记录时卡片自动弹出；当天记录会实时倒计时至打卡时间。

## 配置文件

配置文件 `config.json` 位于 Qt 的 `AppConfigLocation` 目录下：

| 平台 | 路径 |
| --- | --- |
| Windows | `%LOCALAPPDATA%\PunchTray\PunchTray\config.json` |
| macOS | `~/Library/Preferences/PunchTray/PunchTray/config.json` |
| Linux | `~/.config/PunchTray/PunchTray/config.json` |

配置字段：`cookie`、`staffId`、`staffText`、`url`、`intervalMinutes`、`daysBack`（`0` 表示仅查询今天）、`autoPopup`。
当 Cookie 过期时，服务端会返回 302 跳转至登录页，卡片会提示「登录已失效」：从浏览器复制新的 Cookie 粘贴到**设置**中即可恢复。

## 编译构建（Qt 6.5+）

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=<Qt>/6.x/<kit>
cmake --build build --config Release
```

Windows 下构建完成后请执行 `windeployqt --release build\Release\PunchTray.exe`，macOS 下使用 `macdeployqt`。

## 自动更新

程序启动时及之后每隔 6 小时会自动检查最新的 GitHub Release，也可以通过托盘菜单手动点击**检查更新**。
发现新版本后会弹出通知，点击通知或在托盘菜单中选择**更新到 vX** 即可下载对应平台安装包并完成更新：

- **Windows：** 将 zip 解压覆盖到程序目录（目录必须可写，请勿放在 Program Files 下）。
- **macOS：** 用 dmg 中的 `.app` 替换当前运行的 `.app` 包。
- **Linux：** 替换当前运行的 AppImage 文件。

更新完成后会自动重启。也可通过命令行 `PunchTray --update` 直接静默更新；若 PunchTray 已在运行，会交由运行中的实例执行更新。如果无法识别安装方式，则自动在浏览器中打开 Release 页面。
当仓库为私有时，调用 GitHub API 需要 Token，可在**设置** → **GitHub Token** 中填写（仅需 Contents 只读权限的 Fine-grained Token 即可）。

## 发布流程

`.github/workflows/release.yml` 会自动构建 Windows x64（zip）、macOS arm64（dmg）和 Linux x64（AppImage）并发布为 GitHub Release，支持以下两种触发方式：

- 推送 Tag：`git tag v1.0.1 && git push origin v1.0.1`。
- 在 Actions 页面手动运行 "Build and Release"（Tag 留空会自动递增最新 Tag 的补丁版本号）。

macOS 构建仅做 ad-hoc 签名，首次启动请右键应用选择「打开」。

## 液态玻璃效果

卡片会截取背后的桌面画面，经过模糊、提高饱和度并轻微放大以模拟玻璃折射效果，再叠加边缘高光、镜面光泽与渐变倒角，同时根据背景亮度自动切换浅色/深色文字。

- **Windows 10 2004+：** 窗口通过 `WDA_EXCLUDEFROMCAPTURE` 排除在截屏之外，因此卡片显示时背景可实时刷新。如需对卡片截屏，可设置环境变量 `PUNCHTRAY_CAPTURABLE=1`。
- **macOS：** 每次显示卡片时截取一次背景，需要授予「屏幕录制」权限；未授权时自动降级为半透明渐变背景。
- **Linux X11：** 行为与 macOS 相同；Wayland 下无法截屏，自动使用降级渐变背景。
