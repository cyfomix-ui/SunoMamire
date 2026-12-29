# 更新履歴 / Change log

[日本語](README.md) · [English](README.en.md)

2026-12-29 · Windows x64 · 主な変更 / Selected changes

| Version | 日本語 | English |
|---|---|---|
| [0.0.90](releases/v0.0.90/RELEASE.md) | メイン画面のホイールで音量を2ポイントずつ調整できます。字幕の認識言語を設定できるようになり、別窓では字幕の下に原詞も表示します。SRTの再生成中は赤い★にカーソルを合わせると進行状況を確認できます。 | Scroll in the main window to adjust volume in steps of two. Choose the transcription language in settings and view original lyrics below subtitles in the separate window. Hover over the red star to check SRT regeneration progress. |
| [0.0.85](releases/v0.0.85/RELEASE.md) | 認証の期限前に自動更新を試行。再ログインが必要な間はTakumiで作成・再送を一時停止 | Try to renew the session before expiry. Pause creation and retries in Takumi while sign-in is required |
| [0.0.83](releases/v0.0.83/RELEASE.md) | 作曲前にアカウントを確認。曲IDを受け取れなかった依頼は手動でのみ再送 | Verify the account before submitting. Requests without song IDs now require an explicit retry |
| [0.0.82](releases/v0.0.82/RELEASE.md) | Takumiで作曲モデルを選択・保存。Mamireからプランとモデル情報を引き継ぎ、再認証の自動表示を起動時の一度に限定 | Choose and remember a model in Takumi. Share plan and model details from Mamire and limit automatic reauthorization prompts to once at startup |
| [0.0.77](releases/v0.0.77/RELEASE.md) | 歌詞欄と別窓にSRTの行ごとの開始時刻を表示。チェック欄の名称を「追随」に変更 | Added fixed-size timestamps to both lyrics views and shortened the Japanese Follow label |
| 0.0.76 | 歌詞の自動スクロールと強調を切り替える設定を追加 | Added a switch for scrolling and highlighting timed lyrics |
| 0.0.75 | いいねを即時表示し、再生中の変更は曲の終了・停止・切替時に送信 | Likes appear immediately and sync when the track ends, stops or changes |
| 0.0.74 | 音声の先読みを要求し、歌詞の自動追随をSRTのある曲に限定 | Requested audio preloading and limited automatic lyric tracking to SRT tracks |
| 0.0.73 | 曲間のリスト保存をバックグラウンド化し、字幕生成のCPU使用を抑制 | Moved playlist saves off the playback thread and reduced CPU use during transcription |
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
