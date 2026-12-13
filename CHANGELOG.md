# 更新履歴 / Change log

[日本語](README.md) · [English](README.en.md)

2026-12-13 · Windows x64 · 主な変更 / Selected changes

| Version | 日本語 | English |
|---|---|---|
| [0.0.72](releases/v0.0.72/RELEASE.md) | 両アプリの英語表示を拡充。確認ダイアログ付きのGitHub更新機能を追加 | Expanded English UI support and added user-confirmed GitHub updates |
| [0.0.71](releases/v0.0.71/RELEASE.md) | 公式プレイヤーの初期化で録音が中止される問題を修正。曲名にSRTの状態と理由を表示 | Reduced false recording cancellations at player startup. Added subtitle status and diagnostics |
| 0.0.70 | 曲の終了後に別プロセスで字幕を生成・保存 | Moved post-playback subtitle processing and saving to a worker |
| 0.0.69 | 歌詞別窓の文字サイズをCtrl＋ホイールで8〜48ptに変更可能 | Added Ctrl + wheel text sizing from 8 to 48 pt |
| 0.0.68 | 歌詞別窓をリサイズ可能に変更 | Made the lyrics window resizable |
| 0.0.67 | 歌詞別窓を追加。自動通信を曲間に集約 | Added a separate lyrics window and grouped background requests between songs |
| 0.0.66 | 曲情報の操作を変更。再生中の保存を延期 | Revised title actions and deferred writes during playback |
| 0.0.65 | Takumiの雰囲気を20候補と自由入力から複数選択 | Added multi-select moods and custom entries to Takumi |
| 0.0.64 | 公式プレイヤーの定期ログイン確認を廃止 | Removed periodic player sign-in checks |
| 0.0.63 | 字幕検索に索引を導入。曲一覧同期と作曲結果の確認を見直し | Indexed subtitles and revised library sync and generation notifications |
| 0.0.62 | 再生位置の定期保存を廃止。前回の曲の先頭から再開 | Stopped periodic position writes. Resume at the start of the previous track |

最新の配布対象は0.0.72です。 / The current package is v0.0.72.
