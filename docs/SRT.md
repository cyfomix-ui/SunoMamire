# Mamireで自動字幕を作る

[トップ](../README.md) · [English](SRT.en.md)

すでにSRTがある場合は、歯車の「SRTを選ぶ」で読み込めます。以下は音声から字幕を新規に作る場合の手順です。録音が許可されている曲でお試しください。

## 初回の準備

1. アプリ単位の録音にはWindowsビルド20348以降が必要です。Windows 11 x64を推奨します。
2. [Python for Windows](https://www.python.org/downloads/windows/) から64ビット版（例 3.11）を導入し、python.exeのあるフォルダーをPATHに追加します。
3. [FFmpegのダウンロードページ](https://ffmpeg.org/download.html) のWindows向けビルドを展開し、ffmpeg.exeのあるbinフォルダーをPATHに追加します。
4. PowerShellを新しく開き、[OpenAI Whisper](https://github.com/openai/whisper#setup) を導入します。最後にWhisperの場所、PyTorchのバージョン、FFmpegのパスが表示されれば準備完了です。

```powershell
where.exe python
ffmpeg -version
python -m pip install -U openai-whisper
python -c "import whisper, torch, shutil; print(whisper.__file__, torch.__version__); print(shutil.which('ffmpeg'))"
```

初回のダウンロードを再生前に済ませたい場合は、次のコマンドでsmallモデルを取得します。モデルは通常 `%USERPROFILE%\.cache\whisper` に保存されます。音声認識はPC内で行います。

```powershell
python -c "import whisper; whisper.load_model('small', device='cpu')"
```

## 1曲で確認する

Mamireを起動し直し、歌詞欄の▶の左にあるチェックを入れます。まだ★のない歌詞付きの曲を先頭から最後まで、停止・曲送り・シークをせずに再生します。録音はメモリに保持され、自然終了後に別プロセスが字幕を仕上げます。次の曲に進んでも処理が終わるまでMamireを開いておきます。

| 曲名横 | 状態 |
|---|---|
| ○ → ● | 待機 → 録音中 |
| ◷ | 字幕を生成中。初回はモデルの取得で時間がかかる場合があります |
| ★ | SRTあり。自動生成時の保存先は `%LOCALAPPDATA%\SunoMamire\srt` |
| × / ! | 中止 / エラー。曲一覧の該当曲名をクリックして理由を確認します |

**★が付かないとき**　最初に曲名の状態を確認します。環境が見つからない場合は上記の確認コマンドを再実行してください。MamireはPATH上のpython.exeを探し、WindowsAppsのエイリアスを除外します。PowerShell内だけで有効な仮想環境を使う場合は、その環境を有効にした同じ画面からEXEを起動してください。認識結果やタイミングには誤差が生じます。
