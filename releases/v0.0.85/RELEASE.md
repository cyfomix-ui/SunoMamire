# SunoMamire-Win + SunoTakumi-Simple v0.0.85

Windows x64 · 2026-12-16

## v0.0.83 からの変更

Mamireは接続の有効期限が近づくと、自動更新を試みます。起動時や使用中にSunoが再認証を求めた場合は、Mamireの内蔵ブラウザでログイン画面が開きます。使用中に同じ認証切れで繰り返し開くことはありません。閉じた場合はMamireの設定から再ログインできます。

Mamireから開いたTakumiでは、認証切れを検知すると作成ボタンが「再ログインが必要」に変わります。入力内容は残ります。再接続しても作曲依頼を自動で再送しません。**「同じ依頼を再送」を押す前に、Sunoのライブラリで曲ができていないか確認してください。**

## Changes since v0.0.83

Mamire tries to renew your session before it expires. If Suno requires you to sign in again at startup or during use, Mamire opens its built-in browser. The same expiry will only prompt you once during use. If you close the window, you can sign in later from Mamire settings.

When Takumi detects that the shared Mamire session needs a new sign-in, it pauses creation and retries and keeps your draft. Reconnecting does not automatically resubmit your request. **Check your Suno library before choosing Resend request.**

| Asset | 内容 / Contents |
|---|---|
| `SunoMamire-Win-v0.0.85-win-x64.zip` | 推奨。EXE・日英ガイド・権利表記 / Recommended bundle with executable, bilingual guides and notices |
| `SunoMamire-Win.exe` | MamireとTakumiの共通実行ファイル / Both apps in one executable |
| `SHA256SUMS.txt` | ZIPとEXEの確認用 / Checksums for the archive and executable |

ZIPを展開してEXEを起動してください。WebView2が必要です。自動字幕はPython、Whisper、FFmpegを別途導入してください。

Extract the ZIP and launch the EXE. WebView2 is required. Automatic subtitles require a separate Python, Whisper and FFmpeg setup.

[日本語](../../README.md) · [English](../../README.en.md) · [変更履歴 / Changes](../../CHANGELOG.md)
