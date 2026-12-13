# Generate subtitles in Mamire

[Home](../README.en.md) · [日本語](SRT.md)

To use an existing SRT, select it in Settings. Follow these steps only to transcribe a song you have permission to record.

## Set up once

1. Per-app recording requires Windows build 20348 or newer. Windows 11 x64 is recommended.
2. Install [64-bit Python for Windows](https://www.python.org/downloads/windows/) such as 3.11. Add the folder containing python.exe to PATH.
3. Extract a Windows build linked from [FFmpeg downloads](https://ffmpeg.org/download.html). Add the bin folder containing ffmpeg.exe to PATH.
4. Open a fresh PowerShell window and install [OpenAI Whisper](https://github.com/openai/whisper#setup). The last command should show the Whisper location, PyTorch version and FFmpeg path.

```powershell
where.exe python
ffmpeg -version
python -m pip install -U openai-whisper
python -c "import whisper, torch, shutil; print(whisper.__file__, torch.__version__); print(shutil.which('ffmpeg'))"
```

To download the small model before playback, run the command below. The usual cache is `%USERPROFILE%\.cache\whisper`. Transcription runs locally.

```powershell
python -c "import whisper; whisper.load_model('small', device='cpu')"
```

## Test one song

Restart Mamire. Check the box immediately left of ▶ in the lyrics panel. Choose a vocal track without a star. Play it from the beginning to its natural end without pausing, skipping or seeking. Mamire buffers the recording in memory. A separate process finishes the subtitles after the song ends. Keep Mamire open while it works, even if another track has started.

| Mark | Meaning |
|---|---|
| ○ → ● | Waiting → recording |
| ◷ | Processing. The first run may need to download a model |
| ★ | SRT available. Generated files go to `%LOCALAPPDATA%\SunoMamire\srt` |
| × / ! | Cancelled / error. Click the song title in the list for details |

**No star?** Check the status by the title first. For runtime errors repeat the checks above. Mamire searches PATH for python.exe and skips WindowsApps aliases. If using a virtual environment, start Mamire from the same PowerShell session after activation. Recognition and timing can vary.
