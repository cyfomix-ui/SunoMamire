# SunoMamire-Win + SunoTakumi-Simple v0.0.83

Windows x64 · 2026-12-15

## v0.0.82 からの変更

Takumiは送信前にSunoのアカウントを確認します。曲IDを受け取れなかった依頼は、再起動や再接続だけでは再送しません。**「同じ依頼を再送」を押す前に、Sunoのライブラリで曲ができていないか確認してください。** 未受付の場合は再送時にクレジットを使用します。

Mamire連携時に認証エラーを検出すると、ログイン画面を開かずに再接続を一度試みます。自己テスト131件が通りました。実際の認証切れからの復旧とクレジットを使った作曲・再送は未検証です。

## Changes since v0.0.82

Takumi checks your Suno account before submitting a request. If Suno has not returned song IDs, restarting or reconnecting will not resend the request. **Check your Suno library before choosing Resend request.** If Suno did not accept the original request, resending will use credits.

When a session check fails because Suno requires a new sign-in, Mamire tries to reconnect once in the background. All 131 self-tests passed. Recovery from a live session expiry and submissions or retries that spend credits have not been tested.

| Asset | 内容 / Contents |
|---|---|
| `SunoMamire-Win-v0.0.83-win-x64.zip` | 推奨。EXE・日英ガイド・権利表記 / Recommended bundle with executable, bilingual guides and notices |
| `SunoMamire-Win.exe` | MamireとTakumiの共通実行ファイル / Both apps in one executable |
| `SHA256SUMS.txt` | ZIPとEXEの確認用 / Checksums for the archive and executable |

ZIPを展開してEXEを起動してください。WebView2が必要です。自動字幕はPython、Whisper、FFmpegを別途導入してください。

Extract the ZIP and launch the EXE. WebView2 is required. Automatic subtitles require a separate Python, Whisper and FFmpeg setup.

[日本語](../../README.md) · [English](../../README.en.md) · [変更履歴 / Changes](../../CHANGELOG.md)
