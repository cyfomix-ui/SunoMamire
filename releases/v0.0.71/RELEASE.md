# SunoMamire-Win + SunoTakumi-Simple v0.0.71

Windows x64 · 2026-12-13

公式プレイヤー起動直後の一時的な停止や位置の戻りで字幕録音が中断されにくくなりました。曲名横で録音・生成の状態を、曲一覧の曲名クリックで中止や失敗の理由を確認できます。★はSRTがある曲です。

This build handles brief player initialization events that previously interrupted subtitle recording. Track recording and generation beside each title. Click a title in the list to inspect cancellations or errors. A star means an SRT is available.

| Asset | 内容 / Contents |
|---|---|
| `SunoMamire-Win-v0.0.71-win-x64.zip` | 推奨。EXE・日英ガイド・権利表記 / Recommended bundle with executable, bilingual guides and notices |
| `SunoMamire-Win.exe` | MamireとTakumiの共通実行ファイル / Both apps in one executable |
| `SHA256SUMS.txt` | ZIPとEXEの確認用 / Checksums for the archive and executable |

ZIPを展開してEXEを起動してください。WebView2が必要です。自動字幕はPython、Whisper、FFmpegを別途導入してください。

Extract the ZIP and launch the EXE. WebView2 is required. Automatic subtitles require a separate Python, Whisper and FFmpeg setup.

[日本語](../../README.md) · [English](../../README.en.md) · [変更履歴 / Changes](../../CHANGELOG.md)
