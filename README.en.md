# SunoMamire-Win + SunoTakumi-Simple

[日本語](README.md) · [Automatic subtitles](docs/SRT.en.md) · [Change log](CHANGELOG.md) · [v0.0.85](releases/v0.0.85/RELEASE.md)

**[Download for Windows · v0.0.85 (x64 ZIP)](https://github.com/cyfomix-ui/SunoMamire/releases/download/v0.0.85/SunoMamire-Win-v0.0.85-win-x64.zip)** · [All releases](https://github.com/cyfomix-ui/SunoMamire/releases)

Listen to your Suno songs with synchronized lyrics in **Mamire**, then open **Takumi** to draft your next song. Both Windows apps run from one executable. This is an independent client unaffiliated with Suno.

🎧 **[Listen to Cyfomix on Suno](https://suno.com/@cyfomix)** — Explore the music behind Mamire, including “This Wait Time II” in the screenshot below.

<a href="docs/images/mamire.jpg"><img src="docs/images/mamire.jpg" width="280" alt="SunoMamire-Win · This Wait Time II"></a>
<a href="docs/images/takumi.jpg"><img src="docs/images/takumi.jpg" width="280" alt="SunoTakumi-Simple · 夜明けの軌道"></a>

Left: Mamire playing [“This Wait Time II” by Cyfomix](https://suno.com/@cyfomix). Green text marks the current line. Right: a sample draft in Takumi. Click either screenshot for the full image.

## Install

1. We recommend Windows 11 x64. Install the [WebView2 Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) if missing.
2. Under **Releases → v0.0.85 → Assets** on GitHub, choose `SunoMamire-Win-v0.0.85-win-x64.zip` and extract all files. If you already extracted the package, continue below.
3. Double-click `SunoMamire-Win.exe`. Playback and composition require neither Python nor a separate .NET installation. To update, close both apps and extract the new release to a fresh folder.

## Language and updates

Both apps use Japanese when the Windows display language is Japanese and English otherwise. Choose the language of the lyrics separately. The screenshots show v0.0.71 in Japanese.

The main app checks public GitHub releases once at startup. For a manual check, open **Settings → Check for updates**. Review the changes. **Later** skips the download. **Update** downloads the shared executable, verifies its size, SHA-256, product and version, then replaces it and restarts the app.

Finish playback, transcription and song creation first. Close other copies of Mamire and Takumi, including alternate accounts. Use a writable folder. The previous executable stays alongside the new one as `SunoMamire-Win.exe.previous`. To upgrade from v0.0.71 or earlier, extract the new ZIP manually.

## Connect to Suno and listen

1. Go online, open the gear menu in Mamire and select **Sign in to Suno**. Check the account shown by Suno and approve access.
2. Once your songs appear, press Play. The embedded Suno player may also ask you to sign in. Library access and player sign-in can require separate steps.
3. Hover over the top title for metadata or click it to open the song on Suno. Click a title in the list to inspect its prompt. Use the label to its left to play that song.

## Read along

Click **▶** beside the lyrics to open a separate window that follows track changes. Drag its edges to resize or use Ctrl + mouse wheel to adjust text size. Click ▶ again or close the window to dismiss it.

To use existing subtitles, select the song and choose the SRT file in Settings (SRTを選ぶ). Timed lyrics scroll and highlight the current line in green. For automatic transcription, follow the [SRT guide](docs/SRT.en.md).

Each SRT line shows its start time in minutes and seconds from the beginning of the song. The timestamps stay the same size when you enlarge the lyrics. Turn **Follow** off to scroll freely and back on to return to the current line. Lyrics without SRT timing stay in place.

## Compose in Takumi

Takumi checks your Suno account before submitting a request. If Suno has not returned song IDs, restarting or reconnecting will not resend the request. **Check your Suno library before choosing Resend request.** If Suno did not accept the original request, resending will use credits.

Use the menu beside **Create on Suno** to choose a model. **Auto** uses Suno’s default. Available models depend on your account and may include v6.1 and v6.1-wild. Your selection survives clearing the form and restarting the app. If your saved model is unavailable, choose Auto or another available model.

The upper right shows your plan and remaining credits. “Cached” means Takumi is using saved information. Click the plan to refresh. When launched from Mamire, Takumi shares its connection. Mamire tries to renew your session before it expires. If Suno requires you to sign in again at startup or during use, Mamire opens its built-in browser. The same expiry will only prompt you once during use. If you close the window, you can sign in later from Mamire settings.

- **Start from a song** — Right-click its title in the list and choose **Use this song in Takumi**.
- **Start fresh** — Right-click a blank area in Mamire and choose **New song in Takumi**.
- **Run independently** — Open PowerShell in the extracted folder and run `.\SunoMamire-Win.exe --takumi`.

Keep Mamire open when launching from it. In Takumi’s gear menu, use **Check Mamire connection** to check the shared connection or **Connect to Suno** to connect in standalone mode. Pick a genre, instruments, voice and mood. Combine any of the 20 mood options or add your own. Review the prompt, lyrics and credit balance before pressing **Create on Suno**. This submits a real generation request and may spend Suno credits.

## Local data

Settings, library data, drafts and sign-in state live mainly under `%LOCALAPPDATA%\SunoMamireWindows` and `%LOCALAPPDATA%\TakumiSimple`. Generated subtitles are saved in `%LOCALAPPDATA%\SunoMamire\srt`. Removing the app leaves these folders in place. Keep sign-in data private. Follow Suno’s terms and use material you have rights to use.

[Third-party notices](THIRD-PARTY.md)
