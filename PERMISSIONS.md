# Android権限

現行AndroidManifest.xmlに宣言されている権限と想定用途です。

| 権限 | 用途 |
|---|---|
| INTERNET | インターネット通信・外部リンク |
| WAKE_LOCK | 再生中のスリープ対策 |
| POST_NOTIFICATIONS | 再生通知 |
| FOREGROUND_SERVICE | バックグラウンドサービス |
| FOREGROUND_SERVICE_MEDIA_PLAYBACK | 音楽再生サービス |

位置情報、カメラ、マイク、連絡先の権限は現行Manifestに宣言されていません。最終APKの権限監査は未実施です。
