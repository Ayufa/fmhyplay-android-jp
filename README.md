<p align="center">
  <img src="docs/banner.png" alt="AnantPlay" width="560">
</p>

<p align="center">
  <b>AnantPlay 日本語化版</b><br>
  AnantPlay（任意のストリーミングサイトを開き、動画をネイティブプレイヤーで再生するTV向けAndroidアプリ。旧称 FMHYPlay）の、非公式の日本語化コピーです。
</p>

<p align="center">
  <a href="https://github.com/Ayufa/fmhyplay-android-jp/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/Ayufa/fmhyplay-android-jp?color=ff3b5c"></a>
  <a href="https://github.com/Ayufa/fmhyplay-android-jp/actions/workflows/build.yml"><img alt="Build" src="https://img.shields.io/github/actions/workflow/status/Ayufa/fmhyplay-android-jp/build.yml?branch=main"></a>
  <img alt="Android 5.1+" src="https://img.shields.io/badge/Android-5.1%2B-3ddc84">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
</p>

<p align="center">
  <a href="https://github.com/Ayufa/fmhyplay-android-jp/releases/latest">ダウンロード</a> ·
  <a href="README.en.md">English README (上流の原文)</a> ·
  <a href="https://github.com/AnantPlay/android">上流リポジトリ</a>
</p>

## このリポジトリについて

- 上流 [AnantPlay/android](https://github.com/AnantPlay/android)（旧 fmhyplay/android。上流は v2.21.0 で改称し、履歴も新規に作り直されました）の**クローン＋翻訳のみ**のコピーです。機能・動作は上流そのままで、独自機能は追加していません。
- 上流とは独立したリポジトリで、上流への干渉（PR・Issue等）は一切行いません。取り込みは取得（fetch）のみの一方向です。運用ルールは [docs/UPSTREAM.md](docs/UPSTREAM.md)、翻訳方針は [docs/LOCALIZATION.md](docs/LOCALIZATION.md) にまとめています。
- 翻訳しているのは画面に表示されるUI文字列と説明文です。ブランド名（AnantPlay、ExoPlayer、Cloudflare WARP 等）、設定キー、サイト側ボタンの照合用文字列、内部ログ等は動作を壊さないため英語のまま残しています。
- 作品タイトルは Wikidata から邦題を取得して日本語表示します（v1.1.0〜。表示のみで、サイト検索等は英語タイトルのまま動作します）
- バージョンはこのリポジトリ独自の番号（v1.0.0〜）で、上流のバージョン番号とは対応しません。初回リリース v1.0.0 のベースは上流 v2.15.0 です。
- アプリ内アップデートはこのリポジトリのリリースを参照します。

## インストール

[Releases](https://github.com/Ayufa/fmhyplay-android-jp/releases/latest) から端末に合うAPKをダウンロードしてください。

| ファイル | 用途 |
| --- | --- |
| `AnantPlay-TV-vX.Y.Z.apk` | Android TV、Google TV、Fire TV、TVボックス（TVランチャー項目付き） |
| `AnantPlay-Android-vX.Y.Z.apk` | スマートフォン、タブレット |

- Android 5.1（API 22）以上が必要です。Fire OS 5 でも動作します。
- **上流版とは署名が異なるため、上流版の上書きインストールはできません。** 上流版を使っている場合は、先にアンインストールしてからインストールしてください（設定等のデータは引き継がれません）。
- このリポジトリのリリース同士は同じ署名なので、上書き更新できます。

## 上流の機能概要

- WebViewで開いたページの動画ストリーム（HLS / DASH）を検出し、ExoPlayer（ハードウェアデコーダ）でネイティブ再生
- サイト側プレイヤーのサーバー切替・画質ボタンをプレイヤー側から操作
- 広告・ポップアップ・トラッカーブロック
- アプリ内 Cloudflare WARP（アプリの通信のみを通すユーザースペース WireGuard、VPN権限・root不要）
- 設定の「ソース」からインデックスを追加して取り込むストリーミングサイト／チャンネル（上流 v2.21.0〜の方式。本体には同梱されません）、Cinemetaの映画・シリーズカタログ
- 配信サービス（Netflix、Disney+ 等）ごとのページ、スタジオ、キッズの各セクションと、各行の「その他」から開く全件グリッド表示、検索履歴（上流 v2.22.0〜）
- OpenSubtitles連携、Simklの視聴記録（任意）
- プレイヤーからのダウンロード保存（通常ファイルとHLS・DASH、シーク可能なMP4への変換、複数接続・一時停止／再開対応、保存先フォルダ選択可。上流 v2.23.0〜）
- ホーム上部のバナー（世界のトップ作品を20秒ごとに切替）と、スクロールで続けて読み込む無限リスト
- IPTV対応（iptv-orgの公開チャンネル11,000以上、プレイリスト・Xtream Codes追加可）
- TVリモコン（D-pad）とタッチの両対応
- 映画・シリーズタブで言語とジャンルのチップを組み合わせて絞り込み、映画タブにはスタジオ行も表示（上流 v2.30.0〜）
- 「軽量ページ」（GIF・背景動画・モーション効果を省いてサイトを高速表示）と、サイト側プレイヤーのまま再生する AnantPlayer オフ切替（上流 v2.29.0〜）
- キッズ専用タブ、映画シリーズ（コレクション）表示、アニメのジャンル別行、プレイヤーのアンビエントライト（周囲の余白が映像の色で光る）と終了時刻表示、タイトルごとに記憶される再生言語（上流 v2.34.0〜v2.36.0）
- Android 5.1 / Fire OS 5 対応、再生できないサイトから次のサイトへの自動切替とプレイヤー内の「次のサイト」ボタン、終了時刻の12時間表示と再生元サイト・サーバーの表示、プレイヤーのピンチズーム（50〜300%、アンビエントライトも追随）（上流 v2.37.0〜v2.38.0）
- ホームの行・メニューのタブの表示と順序、起動時に開くタブのカスタマイズ、MDBListキー（任意）によるポスターへの IMDb / Rotten Tomatoes 評価表示、再生できるサイトを優先する並び、ソースへの M3U リンク追加（上流 v2.39.0〜）
- アダルトコンテンツ専用の隠しタブ「18+」（ライブ／動画／映画／シリーズ。表示方法はユーザーガイド参照。上流 v2.30.0〜）

詳しい使い方は上流の [ドキュメント](https://anantplay.github.io/android/) と [ユーザーガイド](https://anantplay.github.io/android/guide.html) を参照してください。

## ソースからビルド

```sh
git clone https://github.com/Ayufa/fmhyplay-android-jp
cd fmhyplay-android-jp
warp/build.sh      # WARPヘルパーのビルド（Go と Android NDK が必要）
./build.sh         # Android SDK（platform 34、build-tools）と JDK 17+ が必要
```

## ライセンスとクレジット

- MIT ライセンス（[LICENSE](LICENSE)）。原著作権表記は保持しています。
- AnantPlay 本体は [AnantPlay/android](https://github.com/AnantPlay/android) の開発者・貢献者によるものです。このリポジトリは非公式の翻訳コピーであり、上流プロジェクトとは関係ありません。
- サードパーティについては [THIRD_PARTY.md](THIRD_PARTY.md) を参照してください。
