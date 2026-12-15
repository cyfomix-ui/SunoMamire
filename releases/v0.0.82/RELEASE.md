# SunoMamire-Win + SunoTakumi-Simple v0.0.82

Windows x64 · 2026-12-15

## v0.0.77 からの主な変更

- Takumiの「SUNO作成」左で、アカウントに応じてv6.1やv6.1-wildなどを選べます。初期値はAutoです。選択は次回の起動時も維持されます。
- Mamireが起動時に確認したプラン・モデル・残クレジットをTakumiに引き継ぎます。Takumi右上のプラン表示から再取得できます。
- 保存済みの認証を優先します。Sunoが再認証を求めた場合、自動で画面を開くのはMamireの起動時に一度だけです。手動での再接続は設定から行えます。

## Changes since v0.0.77

- In Takumi, select an available model such as v6.1 or v6.1-wild beside **Create on Suno**. Auto is the default. Your choice persists across restarts.
- Takumi receives your plan, models and credit balance from Mamire. Click the plan in Takumi to refresh.
- Mamire reuses your saved sign-in. If Suno requires reauthorization, the automatic prompt appears at most once at Mamire startup. You can still reconnect in Settings.

| Asset | 内容 / Contents |
|---|---|
| `SunoMamire-Win-v0.0.82-win-x64.zip` | 推奨。EXE・日英ガイド・権利表記 / Recommended bundle with executable, bilingual guides and notices |
| `SunoMamire-Win.exe` | MamireとTakumiの共通実行ファイル / Both apps in one executable |
| `SHA256SUMS.txt` | ZIPとEXEの確認用 / Checksums for the archive and executable |

ZIPを展開してEXEを起動してください。WebView2が必要です。自動字幕はPython、Whisper、FFmpegを別途導入してください。

Extract the ZIP and launch the EXE. WebView2 is required. Automatic subtitles require a separate Python, Whisper and FFmpeg setup.

[日本語](../../README.md) · [English](../../README.en.md) · [変更履歴 / Changes](../../CHANGELOG.md)
