<div align="center">

<img src="assets/punchtray.svg" width="96" height="96" alt="PunchTray Logo" />

# PunchTray

<p align="center">
  <img src="docs/cover.png" alt="PunchTray cover" width="800" />
</p>

**Beisen iTalent の打刻漏れをリキッドグラスカードで表示するネイティブ C++ システムトレイアプリ**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/PunchTray?color=007aff&label=Release)](https://github.com/wangchaozhi/PunchTray/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/PunchTray?style=flat&color=f59e0b)](https://github.com/wangchaozhi/PunchTray/stargazers)

[简体中文](README.md) | [English](README.en.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/PunchTray/releases/latest)

</div>

Beisen iTalent（北森 iTalent）の勤怠管理向けシステムトレイアプリです。トレイに常駐して定期的に勤怠 `TableList` API を呼び出し、「未打卡」（打刻漏れ）レコードを解析して、画面右上のすりガラス風「リキッドグラス」カードに表示します。

## 主な機能

- トレイアイコンを左クリックするとカードを表示/非表示にします。右クリックメニューでは **立即刷新**（今すぐ更新）、**设置**（Cookie 更新などの設定）、**打开配置文件**（設定ファイルを開く）、**开机自启动**（ログイン時自動起動：Windows は HKCU Run レジストリ、macOS は LaunchAgent、Linux は `~/.config/autostart`）、**退出**（終了）を利用できます。
- トレイアイコンには打刻漏れ件数が赤いバッジで表示され、取得失敗や Cookie 期限切れ時はオレンジ色の `!` が表示されます。
- カードは自由にドラッグでき、位置が記憶されます。ダブルクリック（またはトレイメニューの **面板回到右上角**）で右上に戻せます。
- ユーザーごとに単一インスタンスで動作し、再起動すると既存カードを表示します。
- 新しい打刻漏れを検出すると自動でポップアップし、当日のレコードについては打刻時刻までのカウントダウンを表示します。

## 設定

設定ファイル `config.json` は Qt の `AppConfigLocation` に保存されます：

| プラットフォーム | パス |
| --- | --- |
| Windows | `%LOCALAPPDATA%\PunchTray\PunchTray\config.json` |
| macOS | `~/Library/Preferences/PunchTray/PunchTray/config.json` |
| Linux | `~/.config/PunchTray/PunchTray/config.json` |

設定項目：`cookie`、`staffId`、`staffText`、`url`、`intervalMinutes`、`daysBack`（`0` = 当日のみ）、`autoPopup`。
Cookie の有効期限が切れるとサーバーからログインページへの 302 リダイレクトが返り、カードに「登录已失效」（セッション期限切れ）と表示されます。ブラウザーから新しい Cookie をコピーし、**设置**（設定）に貼り付けてください。

## ビルド（Qt 6.5+）

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=<Qt>/6.x/<kit>
cmake --build build --config Release
```

Windows ではビルド後に `windeployqt --release build\Release\PunchTray.exe` を、macOS では `macdeployqt` を実行してください。

## 自動アップデート

起動時およびその後 6 時間ごとに最新の GitHub Release を確認します。トレイメニュー（**检查更新**）からも手動確認できます。
新しいバージョンが見つかると通知が表示され、通知をクリックするかトレイメニューの **更新到 vX** を選択すると、各プラットフォーム向けパッケージをダウンロードして適用します：

- **Windows:** プログラムフォルダーに zip を上書き展開します（書き込み権限が必要なため Program Files 配下には置かないでください）。
- **macOS:** 実行中の `.app` バンドルを dmg 内のものに置き換えます。
- **Linux:** 実行中の AppImage ファイルを置き換えます。

その後アプリは自動で再起動します。コマンドラインから `PunchTray --update` を実行しても確認なしで同様に更新でき、すでに起動中の場合は既存インスタンスが更新を実行します。インストール方法を判定できない場合はブラウザーでリリースページを開きます。
リポジトリが非公開の場合、GitHub API 用のトークンが必要です。**设置**（設定）→ **GitHub Token** に入力してください（Contents の読み取り専用権限を持つ Fine-grained トークンで十分です）。

## リリース

`.github/workflows/release.yml` は Windows x64（zip）、macOS arm64（dmg）、Linux x64（AppImage）をビルドして GitHub Release として公開します：

- タグをプッシュ：`git tag v1.0.1 && git push origin v1.0.1`
- Actions タブから「Build and Release」を手動実行（タグを空にすると最新タグのパッチバージョンを自動インクリメントします）。

macOS ビルドはアドホック署名のみのため、初回起動時はアプリを右クリックして「開く」を選択してください。

## リキッドグラス表現

カード背面のデスクトップをキャプチャしてぼかし・彩度アップ・わずかな拡大を加えることで屈折感を表現し、縁のハイライト・鏡面光沢・グラデーションベベルを重ねています。背景の明るさに応じて文字色も明暗を自動切り替えします。

- **Windows 10 2004+:** `WDA_EXCLUDEFROMCAPTURE` によりウィンドウ自体をキャプチャ対象から除外しているため、表示中も背景がリアルタイムに更新されます。カードをスクリーンショットしたい場合は `PUNCHTRAY_CAPTURABLE=1` を設定してください。
- **macOS:** カード表示時に背景を 1 回キャプチャします（「画面収録」権限が必要）。権限がない場合は半透明グラデーションにフォールバックします。
- **Linux X11:** macOS と同様です。Wayland では画面キャプチャ不可のためフォールバックのグラデーションを使用します。
