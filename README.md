# DONIX C-WALK 📼

レトロなカセットプレイヤーを再現したAndroid音楽プレイヤー。

## 📥 Download

[![Download APK](https://img.shields.io/badge/Download-Android_APK-brightgreen?style=for-the-badge&logo=android)](https://github.com/884poki-beep/DONIX-C-WALK/releases/latest/download/app-release.apk)

[リリース一覧](https://github.com/884poki-beep/DONIX-C-WALK/releases)

## スクリーンショット

<p align="center">
<img src="images/1000157847.png" width="30%" alt="カセット再生画面">
<img src="images/1000157849.png" width="30%" alt="カセット開閉画面">
<img src="images/1000157851.png" width="30%" alt="本体カラー変更">
</p>

## 主な特徴

- レトロなカセットプレイヤーの操作感
- カセットの開閉演出と回転するリール
- アルバムジャケットの表示
- 本体カラー変更（6色）
- 前後の曲への移動、10秒送り・戻し
- バックグラウンド再生対応（端末や省電力設定によって停止する場合があります）

## インストール方法

1. Download Android APK ボタンを押します。
2. app-release.apk をAndroid端末にインストールします。
3. 既存ユーザーはアンインストールせず上書き更新してください。

Android 8.0以上対応。


## プライバシーと安全性

- [プライバシーについて](PRIVACY.md)
- [使用するAndroid権限](PERMISSIONS.md)
- [セキュリティ報告](SECURITY.md)
- [更新履歴](CHANGELOG.md)

GitHubから直接配布するAPKのため、Androidでは提供元不明のアプリに関する確認が表示される場合があります。公式リリースから取得し、警告内容を確認してください。安全性を保証するものではありません。インストール後は提供元のインストール許可を解除できます。

## 開発・サポート

開発元：dongurikobo / poki

**UI/UXデザイン：mochi** — [@mochimusicpop](https://x.com/mochimusicpop)

- [X (@pokiposty)](https://x.com/pokiposty)
- [不具合報告・機能要望](https://github.com/884poki-beep/DONIX-C-WALK/issues)

Developed by **dongurikobo**

<details>
<summary>開発者向け情報（旧版のビルド手順・注意事項）</summary>

# DONIX C-WALK (Android) v1.0.0

**dongurikobo** / Android cassette music player.

This project wraps `app/src/main/assets/index.html` (DONIX C-WALK HTML v15.3) in an Android WebView.

## Build on GitHub (no Android Studio required)
1. Create a new GitHub repository, e.g. `DONIX-C-WALK`.
2. Upload the **contents** of this folder, preserving `.github/workflows/build-apk.yml` and all directories. (The GitHub website may not preserve empty directories; this project has no empty required directories.)
3. Go to **Actions → Build Android APK → Run workflow**. A push to `main` or `master` also triggers a build.
4. Open the completed workflow → **Artifacts** → download `DONIX-C-WALK-v1.0.0-APK` ZIP → extract `DONIX-C-WALK-v1.0.0.apk`.
5. Test installation and MP3 playback on Android. Then create a GitHub **Release** with tag `v1.0.0` and attach the APK.

### Important
- The generated APK is a **debug-signed test/distribution build**, not a properly release-signed production build. GitHub runners generate different debug keys on subsequent runs; an APK from a later build may **not update in place**. Plan a stable, securely stored release signing key before ongoing releases. Never publish your private release keystore or password in the repository.
- Android WebView does not guarantee lockscreen/media notifications or reliable background playback. These require separate native implementation and device testing.
- Test local MP3 file selection, audio playback, image art, and Apple Music/Spotify external links on real Android hardware.
- `INTERNET` permission is used only for opening online links. The player HTML and images are bundled locally; music files are selected on the user's device.
- Some mobile browsers' local file restrictions differ from Android WebView.


</details>
