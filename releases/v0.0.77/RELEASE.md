# SunoMamire-Win + SunoTakumi-Simple v0.0.77

Windows x64 · 2026-12-15

## v0.0.72 からの主な変更

- 再生の途切れを減らすため、音声の先読みを要求し、曲間の保存処理と字幕生成の負荷を軽減しました。
- SRT歌詞の左に、曲頭からの開始時刻を表示します。別窓で歌詞を拡大しても時刻は小さいままです。「追随」をオフにすると手動でスクロールできます。
- 再生中の「いいね」はすぐに表示に反映し、曲の終了・停止・切替時にSunoへ送信します。

## Changes since v0.0.72

- Mamire requests audio preloading and reduces work during track changes and transcription to help prevent playback interruptions.
- Both lyrics views show fixed-size timestamps for SRT lines. Turn **Follow** off to scroll freely or on to return to the current line.
- Likes appear immediately and sync to Suno when the track ends, stops or changes.

| Asset | 内容 / Contents |
|---|---|
| `SunoMamire-Win-v0.0.77-win-x64.zip` | 推奨。EXE・日英ガイド・権利表記 / Recommended bundle with executable, bilingual guides and notices |
| `SunoMamire-Win.exe` | MamireとTakumiの共通実行ファイル / Both apps in one executable |
| `SHA256SUMS.txt` | ZIPとEXEの確認用 / Checksums for the archive and executable |

ZIPを展開してEXEを起動してください。WebView2が必要です。自動字幕はPython、Whisper、FFmpegを別途導入してください。

Extract the ZIP and launch the EXE. WebView2 is required. Automatic subtitles require a separate Python, Whisper and FFmpeg setup.

[日本語](../../README.md) · [English](../../README.en.md) · [変更履歴 / Changes](../../CHANGELOG.md)
