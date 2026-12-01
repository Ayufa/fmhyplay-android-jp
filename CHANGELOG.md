# Changelog

Only the current version is kept here: each `vX.Y.Z` tag publishes the TV and Android APKs, and this section becomes the release notes.

## 1.9.4

- 上流 v2.26.0（v2.25.1 含む）を取り込み。**スポーツのライブイベント**に対応: ホームの先頭に「ライブ中」の行が表示され、スポーツタブには開催中と今後12時間以内に始まるイベント（チームのバッジ付き）が並びます。イベントを選ぶと視聴するサイトを選べます。自国のスポーツと大きな試合が優先表示され、イベント一覧は新しい「スポーツイベント」ソースから取得されます（AnantPlay インデックス利用時は自動追加、設定＞ソースで削除可。30分ごとに再構築、アプリは15分ごとに新版を確認）。
- **スポーツチャンネル**: スポーツタブに、プレイリスト内のスポーツチャンネルの行を追加（視聴したことのあるチャンネル、自国のチャンネルの順）。
- **字幕言語の修正**: 設定＞プレイヤー＞自動字幕が一覧形式になり（オフ／すべての動画で最初に使う言語）、サイト側の字幕ファイルもファイル名に言語が含まれていれば自動で選ばれます。
- 修正: 画像ホストに映像を画像として置くスポーツ配信が「container malformed」で止まる問題（展開して再生可能に）。プレイヤーで再生できないストリームはサイト側プレイヤーが自動で引き継ぎ、そのストリームは以後サイト側に任せるように。ソースのリンク切れインデックスがエラーを繰り返し表示する問題（1回だけ試行し、追加済みインデックスに「削除」表示を追加）。横長画面でグリッドが収まるように（v2.25.1）。Mac アプリが Android の更新を取得しないように（v2.25.1）。
- 日本語化: 新規文字列6件を翻訳し、文字列リソース全650件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.9.3

- 上流 v2.25.0 を取り込み。**字幕が音声に自動で同期します（数秒で完了）**: 字幕ファイルを選ぶと、動画の音声を先読みしてセリフと行を照合します。フレームレート違いでずれていく字幕にも対応し、サイト自体の字幕ファイルでも使えます。やり直しは「字幕＞音声に合わせて同期」から。
- **字幕の入手先が増えました**: TheSubtitleDB が OpenSubtitles と一緒に検索されます（キー不要）。設定＞プレイヤーで自分用の無料キーを登録すると SubDL / Subsource の字幕も加わります。シーズン一括ダウンロードの中から該当エピソードのファイルを探し、機械生成の字幕には AI マークが付きます。
- **プレイヤーに「似ている作品」**を追加。その作品と同じ種類のタイトルが並びます。映画の「ほかの作品」ボタン、シリーズ／アニメの「その他」から開けます。
- **タイトルページに評価バッジ**: IMDb、Rotten Tomatoes、居住国の年齢レーティングを表示。出演者・監督・国・受賞歴にはアイコンが付きました。
- **TV がキャスト前に確認します**: 「（端末名）からキャストしますか？」に 再生／常に許可／拒否。許可していない端末が再生中の動画を停止・シークすることもできなくなりました。
- その他の追加・修正: インドの言語チップにグジャラート語（字幕はグジャラート語・パンジャブ語も）。アドレスが変わったサイト（7Movies 等）でもタイトルを直接開け、選択したサイトのままになります。更新ダウンロードの進捗が画面に残るように。IPTV でカテゴリ／言語を選んでもリモコンのフォーカスがそのチップに留まります。DLNA で TV が再生を拒否したとき、理由（UPnP コードと内容）が表示されます。シンハラ語・中国語・オランダ語・カタルーニャ語のリストに他言語の作品が混ざる問題も修正。
- 日本語化: 新規文字列15件を翻訳し、文字列リソース全644件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.9.2

- 上流 v2.24.0 を取り込み。**MyAnimeList と AniList に対応**: 設定＞プレイヤーで各サービスのサインインページからアカウントを接続すると、アニメのエピソードをプレイヤーで80%まで観た時点で進捗が記録され、最終話で完走扱いになります（Trakt の行も、クライアントID登録済みのため設定に表示されるようになりました）。
- **字幕アドオン**（設定＞プレイヤー＞字幕アドオン）: OpenSubtitlesにない言語向けに、Stremio字幕アドオンへ先に問い合わせできるようになりました。シンハラ語字幕は同梱フォントで表示し、アドオンが作成中の字幕は自動で再取得します。
- **読み込み画面の猫が復活（任意）**: 設定＞サイト＞読み込み画面で「猫」を選べます。初期設定はスピナーのままで、端末のアニメーションがオフのときは猫もオフです。
- 修正: **Fire TVで検索ボックスに文字入力できるようになりました**（OKでキーボードが開きます）。アニメのタイトルページにお気に入りサイトがすべて表示されるようになりました（手入力したサイトも含む）。
- 日本語化: 新規文字列28件を翻訳し、文字列リソース全629件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.9.1

- 上流 v2.23.1 を取り込み。**タイトルページがすぐ開くように戻りました**（v2.23.0 では開くのに数秒かかり、一部のTVではアプリが終了していました）。リストで表示していたポスターがページにも即座に表示されます。
- **IPTV**: 再生に失敗したチャンネルがリストから消えなくなりました（隠すのはバックグラウンド確認だけに）。IPTVタブの「オフラインを表示」から、オフラインとして隠されたチャンネルを1つずつ、またはすべて戻せます（戻したチャンネルは以後隠されません）。
- **プレイヤー設定に「スワイプで明るさ・音量」を追加**（スマートフォンのみ、初期はオン）。画面左側の上下スワイプで明るさ、右側で音量を変える操作をオフにできます。その他、スマートフォンで上部バーの下に余白を追加。
- 日本語化: 新規文字列7件を翻訳し、文字列リソース全601件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.9.0

- 上流 v2.23.0 を取り込み。**ダウンロードを大幅強化**: DASH ストリームのダウンロードに対応し、HLS も含めダウンロードはシーク可能な MP4 として保存されるように（.ts の断片は完了時に変換。旧 .ts ダウンロードにはダウンロード画面に「シーク可能にする」ボタンを追加）。音声のないストリーム等、保存できない場合はダウンロードを押した時点で理由を表示。DASH の音声は設定した音声言語の主トラックを選択（音声解説・コメンタリーは選ばない）。
- **映画／TV の言語行**: 言語チップを開くと「新着」「人気」の行が先に表示されるように（毎日更新）。プラットフォーム／ブランドページでは「トレンド」が「新着」に置き換え。
- **ズーム変更**: Fit／切り抜き（Crop）／引き伸ばしの3種に整理（16:9 と 4:3 は廃止）。切り抜きは映像内の黒帯も除去。**シリーズの続き再生**: サイトをタップしても再生せず選択だけになり、「視聴」で前回の続き（見終わった回の次）から再生（#22）。TV の検索は Enter を押したときに実行されるように。
- その他の修正: システムアニメーションがオフのTVで読み込みスピナーが回らない、ダウンロードした映画にシークバーが無い／LIVE表示になる（#23）、映像と音声の結合失敗時に理由が出ない、等の修正。ダウンロード時の一時空き容量が半分で済むようにもなった。
- 日本語化: 新規文字列8件を翻訳、削除された4件を除去、ズームの「画面いっぱい（Fill）」を「切り抜き（Crop）」に変更し、文字列リソース全594件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.8.0

- 上流 v2.22.0 を取り込み。**プラットフォーム**（Netflix、Prime Video、Disney+、HBO Max、Apple TV+、Paramount+、Crunchyroll 等の配信サービス）を行としてホーム／映画／TVに追加し、サービスごとのページと、Disney+ 内のブランド（Disney、Pixar、Marvel、Star Wars、National Geographic）ごとのページを表示。Marvel はチップで作品群を絞り込み可能。
- **スタジオ**（DreamWorks、Illumination、Paramount、Universal、Warner Bros.、Sony Pictures、20th Century、Lionsgate、A24、Studio Ghibli）と**キッズ**のセクションをホームに追加。各行の末尾の「その他」から、その行の全作品をグリッドで表示。
- **検索履歴**: 最近の検索が検索ボックスの下に表示されるように。設定＞あなたのデータから消去可能。プレイヤー設定に**最高画質**（自動画質の上限）と**音声言語**を追加し、自動画質は端末で滑らかに再生できる範囲までに制限。
- その他の変更: ポスターを拡大（TVで横6列）、画面やタブに戻ったときの表示位置を保持、読み込み画面をスピナーに変更（猫GIFを廃止）、小さいTVでのストリームバッファ削減、検索ボックス左へのマイク移動。自動再生されるミュート状態の予告編が止まったままになる等の修正も含む。
- 日本語化: 新規文字列19件を翻訳し、文字列リソース全590件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.7.0（日本語化版）

- 上流 v2.21.0 を取り込み。**アプリ名が FMHYPlay から AnantPlay に変わりました**（同じアプリとして上書き更新できます。パッケージ名と当リポジトリの署名は従来どおり）。
- 上流の新機能「ソース」に対応: サイト／チャンネル／タイトルリンクは本体同梱ではなくなり、設定の「ソース」からインデックスを追加して取り込む方式になりました。旧版からの更新時は、使っていたソースが自動で追加されます。
- 日本語化: 文字列リソース571件に追随（新規「ソース」画面の33件を翻訳、改称に伴う21件を変更、削除された13件を除去）。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。
- 上流が git 履歴を作り直したため、当リポジトリも新しい上流履歴を土台に再構築しました（旧履歴はブランチ archive/fmhyplay-line に保全）。

## 2.27.2

### ✨ New
- **Mac and Windows get the TV layout**: the big-screen Home, rows and title pages, used with the mouse. Web pages keep the round Home button, and the player's rotate button (it turned the window tall) is gone there.
- **The sites that work come first.** A title's list of sites starts with the ones checked to play in AnantPlayer, with their servers and languages; then the ones that open the episode's own page, then the title's page, then the rest. 4K sites first within each.
- **Title links checked for the 4K sites**: they open the page that starts playing, not a trailer page, at the sites' current addresses, and six more sites have them. This part reaches every version of the app through Sources.
- **More like this in the player** shows the same titles as the title page's row.

### 🐛 Fixed
- **Servers and languages from many more sites.** *Servers* now finds the server lists and the audio languages (dubs) in more players: dropdowns, settings menus, menus inside the player, and lists with badges or ping times, read as clean names with no repeats.
- **Finding the servers no longer leaves the player** for a site's own Settings page.
- **Picking an episode on a site's page** works on more sites: it waits for the season to switch, finds custom season menus, and opens episodes hidden as spoilers.
- **Play no longer starts another title**: a site that kept its home page under the player could have its featured title pressed instead.
- **A site's page no longer goes blank** after its announcement box is closed.

