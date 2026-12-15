# SunoMamire-Win ＋ SunoTakumi-Simple

[English](README.en.md) · [自動字幕のセットアップ](docs/SRT.md) · [更新履歴](CHANGELOG.md) · [v0.0.82](releases/v0.0.82/RELEASE.md)

**[Windows版をダウンロード · v0.0.82 (x64 ZIP)](https://github.com/cyfomix-ui/SunoMamire/releases/download/v0.0.82/SunoMamire-Win-v0.0.82-win-x64.zip)** · [リリース一覧](https://github.com/cyfomix-ui/SunoMamire/releases)

Sunoの曲を歌詞と一緒に楽しみ、気に入った曲から次の曲のアイデアを練るためのWindowsアプリです。再生用の **Mamire** と作曲用の **Takumi** を1本のEXEにまとめています。Suno公式アプリではありません。

🎧 **[Cyfomixの楽曲をSunoで聴く](https://suno.com/@cyfomix)**　画面で再生中の「This Wait Time II」をはじめ、Cyfomixの曲をお楽しみください。

<a href="docs/images/mamire.jpg"><img src="docs/images/mamire.jpg" width="280" alt="SunoMamire-Win · This Wait Time II"></a>
<a href="docs/images/takumi.jpg"><img src="docs/images/takumi.jpg" width="280" alt="SunoTakumi-Simple · 夜明けの軌道"></a>

左は[Cyfomixの「This Wait Time II」](https://suno.com/@cyfomix)を再生中のMamire。緑の行が現在の歌詞です。右はTakumiにサンプルの作曲条件を入力した画面です。画像をクリックすると拡大できます。

## インストール

1. Windows 11 x64を推奨します。[WebView2 Evergreen ランタイム](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) がない場合は先にインストールします。
2. GitHubの **Releases → v0.0.82 → Assets** で配布用の `SunoMamire-Win-v0.0.82-win-x64.zip` を選び、任意のフォルダーにすべて展開します。展開済みの方は次へ進んでください。
3. `SunoMamire-Win.exe` をダブルクリックします。通常の再生や作曲にPythonや別途の.NETインストールは不要です。更新時は両アプリを終了し、新版を別フォルダーに展開してください。

## 表示言語とアップデート

Mamire・Takumiとも、Windowsの表示言語が日本語なら日本語、それ以外なら英語で表示します。歌詞の言語は作曲画面で別に指定できます。掲載画像はv0.0.71の日本語画面です。

通常起動時に一度、GitHubの公開リリースを確認します。手動では歯車 → **更新を確認** を押します。新版の内容を確認し、**あとで** を選ぶとダウンロードしません。**更新** を押すと共通EXEを取得し、サイズ・SHA-256・製品名・バージョンを検証して入れ替え、アプリを再起動します。

更新時は再生・字幕生成・作曲を終え、もう一方のアプリや別アカウントの窓を閉じてください。書き込み可能なフォルダーでご利用ください。直前のEXEは同じ場所に `SunoMamire-Win.exe.previous` として残ります。v0.0.71以前からの初回更新はZIPを手動で展開します。

## Sunoに接続して再生する

1. インターネットに接続し、Mamireの右上の歯車から **Sunoにサインイン** を選びます。Sunoの画面で使用するアカウントを確認して接続を許可します。
2. 曲一覧が反映されたら再生ボタンを押します。公式プレイヤーにもサインインを求められたら、そちらでもログインしてください。曲一覧の認可と再生画面のログインは別々に求められることがあります。
3. 上の曲名にマウスを合わせると作成日などを確認でき、クリックするとSunoの曲ページが開きます。下の曲名をクリックするとプロンプトを含む曲情報が開きます。再生するには左の「現在曲」「次曲」などを押します。

## 歌詞を大きく表示する

歌詞欄右下の **▶** で別窓を開きます。曲が変わると表示も切り替わります。窓の端をドラッグしてサイズを、Ctrl＋ホイールで文字の大きさを変えられます。閉じるには再度▶か窓の×を押します。

手持ちの字幕は、対象曲を選んで設定の **SRTを選ぶ** から指定します。字幕があれば再生位置に合わせて歌詞が緑色になり、スクロールします。自動で作る場合だけ [SRT生成ガイド](docs/SRT.md) をご覧ください。

SRTの各行の左に、曲の先頭からの表示開始時間（分:秒）が出ます。別窓で本文を拡大しても時刻は同じ大きさです。歌詞欄の **追随** をオフにすると、時刻を見ながら手動でスクロールできます。オンに戻すと現在の行に移動します。SRTのない歌詞は自動でスクロールしません。

## Takumiで作曲する

「SUNO作成」の左でモデルを選べます。初期値の **Auto** はSuno側の既定モデルを使います。v6.1やv6.1-wildなど、候補は接続先によって異なります。選択はすぐに保存され、作成条件のクリアや再起動後も残ります。選んだモデルが使えない場合は、Autoまたは利用可能なモデルを選び直してください。

右上にプランと残クレジットが表示されます。「前回」は保存した情報を使用中という意味です。プラン表示を押すと再取得できます。Mamireから開いた場合は起動時の接続情報を引き継ぎます。Sunoが再認証を求めた場合、Mamireの起動時に一度だけ認証画面が開きます。閉じた場合は、必要なときにMamireの設定からサインインできます。

- **曲を参考にする**　下の曲名を右クリックして「この曲でTakumiに依頼」を選びます。
- **白紙から始める**　Mamireの余白を右クリックして「Takumiで新規曲依頼」を選びます。
- **単独で起動する**　展開先でPowerShellを開き、`.\SunoMamire-Win.exe --takumi` を実行します。

Mamireから開いた場合はMamireを起動したままにし、必要に応じて歯車の「Mamireの接続を確認」を押します。単独起動時は「Sunoにログイン・連携」を使います。ジャンル、楽器、歌声、雰囲気を選び、プロンプトや歌詞を調整します。雰囲気は20候補から複数選べ、自由入力で追加できます。**SUNO作成** は実際の作曲依頼です。送る内容と残クレジットを確認してから押してください。

## データの取り扱い

設定・曲一覧・下書き・ログイン状態などは主に `%LOCALAPPDATA%\SunoMamireWindows` と `%LOCALAPPDATA%\TakumiSimple`、自動字幕は `%LOCALAPPDATA%\SunoMamire\srt` に保存されます。アプリの削除だけではこれらは残ります。ログイン情報を含むフォルダーは共有しないでください。Sunoの利用条件を確認し、使用権限のある素材をお使いください。

[依存ライブラリと権利表記](THIRD-PARTY.md)
