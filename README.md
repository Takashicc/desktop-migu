# Desktop Migu

<img align="right" src="web/public/images/still.png" alt="座っているふわ" width="160">

**ふわ**は、カーソルにぶら下がってブランコのように揺れたり、ウィンドウの上に腰かけたりする3Dデスクトップペットです。
初音ミクをモチーフに、Rust と wgpu で作った非公式ファンプロジェクトです。

カーソルを左右に2、3回振ってみてください。ふわが走ってきて両手でカーソルにつかまったら、ゆっくり揺らしてあげましょう。勢いよく揺らしすぎてすねてしまったら、頭をそっとなでてあげてください。

## はじめ方

[Mac用のZIP](https://github.com/mercen-lee/desktop-migu/releases/latest/download/Desktop-Migu-macOS-arm64.zip) または [Windows用のZIP](https://github.com/mercen-lee/desktop-migu/releases/latest/download/Desktop-Migu-Windows-x64.zip) をダウンロードして展開し、`Desktop Migu.app` または `Desktop Migu.exe` を開きます。

Linux x64 では [tar.gz ファイル](https://github.com/mercen-lee/desktop-migu/releases/latest/download/Desktop-Migu-Linux-x64.tar.gz)を展開し、フォルダー内で `./migu` を実行します。必要なライブラリやデスクトップ環境ごとの対応状況は、[Linux のインストール手順](#fedora-での実行)をご覧ください。

初回はチュートリアルが始まります。最後にふわを持ち上げると、デスクトップに連れていけます。

### ソースからビルドする

[Rust と Cargo](https://rustup.rs/) をインストールし、リポジトリのルートで次のコマンドを実行します。実行ファイルには3Dモデルと154種類の音声が組み込まれます。

```sh
cargo run --release --locked
```

| 環境 | 動作条件 |
| --- | --- |
| macOS | 配布用スクリプトはビルドに使う Mac のアーキテクチャに合わせて動作します。サイトで配布するアプリは Apple シリコン向けです。 |
| Windows | デスクトップモードには DirectX 12 が必要です。 |
| Linux | ALSA と Wayland/X11 の開発用ライブラリが必要です。以下の Fedora 向け手順を参照してください。 |

### Fedora での実行

Fedora では、[rustup](https://rustup.rs/) などで Rust 1.90 以降を用意し、次のパッケージをインストールします。

```sh
sudo dnf install gcc pkgconf-pkg-config alsa-lib-devel wayland-devel \
  libxkbcommon-devel libX11-devel
sudo dnf install mesa-vulkan-drivers vulkan-loader pipewire-alsa
```

リポジトリのルートでビルドし、現在のユーザー用にインストールします。

```sh
cargo build --release --locked
tools/install-linux.sh --skip-build
```

配布アーカイブからインストールする場合は、先に実行時に必要なライブラリを用意します。

```sh
sudo dnf install libwayland-client libwayland-cursor libwayland-egl \
  libxkbcommon libX11 alsa-lib mesa-vulkan-drivers vulkan-loader pipewire-alsa
```

`tools/install-linux.sh` は実行ファイルを `~/.local/bin/migu` に、`.desktop` ファイルとアイコンを `~/.local/share` 以下に配置します。ログイン時に自動起動するには `--autostart` を付けます。niri を単独で使う場合は `~/.config/niri/config.kdl` に `spawn-at-startup "migu"` を、Hyprland では `hyprland.conf` に `exec-once = migu` を追加する方法もあります。配布アーカイブは `tools/package-linux.sh` で作成できます。展開後に `./install.sh` を実行してもインストールできます。

Linux のデスクトップモードで使える機能は、コンポジターによって異なります。

| セッション | デスクトップモード |
| --- | --- |
| niri | wlr-layer-shell のオーバーレイで動作し、ウィンドウの位置と開閉を niri IPC で取得します。画面全体のカーソル位置は取得できないため、ふわがカーソルを追いかけたり、振ると反応したりするのは、カーソルがふわに重なっている間だけです。 |
| Hyprland | wlr-layer-shell のオーバーレイと Hyprland IPC を使い、ウィンドウの位置、画面全体のカーソル位置、全画面表示の状態を取得します。すべての機能が使えます。 |
| KDE Plasma 6（Wayland） | ふわの起動中だけ KWin スクリプトを使い、ウィンドウの位置と画面全体のカーソル位置を取得します。ふわはパネルの上に立ちます。すべての機能が使えます。 |
| X11 | コンポジターと EWMH 対応のウィンドウマネージャーが必要です。 |
| その他の Wayland 環境 | wlr-layer-shell に対応していれば、パネル用の領域を除いたデスクトップで動作します。ウィンドウの位置や画面全体のカーソル位置は取得できないため、ふわが遊べるのは床の上だけです。非対応の場合はウィンドウモードで起動します。 |

X11 で Mesa 24.0.2 より前のソフトウェア Vulkan ドライバー（lavapipe）を使うと透明ウィンドウが表示されないため、自動的に OpenGL に切り替わります。この場合、Fedora では `mesa-libEGL` と `mesa-dri-drivers` が必要です。

トレイアイコンは Noctalia や Waybar など、StatusNotifierItem（D-Bus）に対応したパネルやシェルに表示されます。トレイがなくてもアプリは動作します。

ウィンドウの中だけで遊ぶには `cargo run --release --locked` の末尾に `-- --windowed` を、チュートリアルをもう一度見るには `-- --tutorial` を付けます。テストは `cargo test --release --locked` で実行できます。

### Web デモ

サイトは Astro と WebAssembly で構築しています。Node.js 24 と Rust をインストールし、リポジトリのルートで次のコマンドを実行します。

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.122 --locked
npm --prefix web ci
npm --prefix web run dev
```

[ローカルサイト](http://localhost:4321/)で動作を確認できます。日本語・英語・中国語の表示文言は [web/words.json](web/words.json) で編集できます。アプリとサイトは韓国語の環境でも日本語で表示されます。従来の `/ko/` と `?lang=ko` も日本語で開けます。

`tools/web.sh` を実行すると、配布用ファイルが `dist/site/` に生成されます。サイトでは Google タグ マネージャーを使用しています。

### リリースとデプロイ

- `v1.2.3` 形式のタグをプッシュすると、[リリースワークフロー](.github/workflows/release.yml)がタグのバージョンで macOS arm64、Windows x64、Linux x64 向けにビルドし、GitHub Releases にアップロードします。GitHub 上で正式リリースを直接公開した場合は、不足しているアーカイブだけを追加します。
- サイトのダウンロード先は GitHub で最新に指定されたリリースです。[ダウンロード URL](web/src/site.js) に使うファイル名はバージョンが変わっても同じにしてください。
- [Web デプロイワークフロー](.github/workflows/web.yml)は、サイトやデモに関する変更が `main` に入ったときと、リリースが完了したときに実行されます。最新の正式リリースに macOS・Windows 用の ZIP と Linux 用の tar.gz がすべてそろっている場合に限り、最新の `main` を Vercel にデプロイします。

初回設定では、Vercel プロジェクトのルートディレクトリをリポジトリのルートに設定し、`migu.mercen.net` を接続します。GitHub の `Release` 環境に `VERCEL_TOKEN`、`VERCEL_ORG_ID`、`VERCEL_PROJECT_ID` をシークレットとして登録します。重複デプロイを防ぐため、[Vercel の設定](vercel.json)で Git 連携による自動デプロイを無効にしています。

### GitHub Actions の更新

両ワークフローで使うアクションの参照、コミット SHA、所有者とリポジトリの ID は、[GitHub 公式の仕様](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles)に従って [actions.lock](.github/workflows/actions.lock) に記録します。再利用ワークフローの呼び出し自体は対象外です。`web.yml` 内のアクションは `web.yml` の依存関係として固定されます。

初回は認証済みの GitHub CLI に [公式拡張機能](https://github.com/github/gh-actions-lock) を `gh extension install github/gh-actions-lock` で追加します。更新時は各アクションのリリースノートで互換性を確認し、ワークフローの `uses:` を新しい完全なバージョンタグに変更してから、リポジトリのルートで実行します。

```sh
gh actions-lock
gh actions-lock --verify
git diff -- .github/workflows
```

ロックファイルは手で編集せず、差分のタグと SHA を確認してワークフローと一緒にコミットします。`gh actions-lock --verify-local` ならオフラインで登録漏れを確認できます。参照先の検証にはオンラインで `--verify` を使ってください。

## ふわと遊ぶ

| 遊び方・操作 | 手順 |
| --- | --- |
| ブランコ | カーソルを振って呼び、ふわがつかまったら左右に動かします。クリックすると手を離します。 |
| ウィンドウに座らせる | ふわの足がウィンドウの上端より高い位置にあるときに離します。ウィンドウを動かすとふわも一緒に移動します。 |
| 機嫌を直してもらう | 頭の上でカーソルを小さく左右に動かしてなでてあげましょう。 |
| 消音・終了 | メニューバーやシステムトレイにあるふわのアイコンをクリックします。 |

デスクトップモードでは、カーソルの位置とウィンドウの位置・重なり順を取得します。ウィンドウの内容を撮影したり、タイトルを保存したりすることはありません。動作の判定と音声の再生は端末内で行います。

## クレジットとライセンス

デザイン **Yomene** · [X](https://x.com/vocaloid_x39) · [Instagram](https://www.instagram.com/yomene_39/)

モデリング **BlueCu** · [X](https://x.com/B1ue_save)

Hatsune Miku © Crypton Future Media, INC. 2007 · [ピアプロ・キャラクター・ライセンス](https://piapro.jp/license/pcl/summary)

[MITライセンス](LICENSE)はソースコードにのみ適用されます。詳しくは[クレジットと利用案内](CREDITS.md)をご覧ください。
