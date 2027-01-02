# Changelog

Only the current version is kept here: each `vX.Y.Z` tag publishes the TV and Android APKs, and this section becomes the release notes.

## 1.14.0

- 上流 v2.39.0 を取り込み。**ホームとメニューの並びを自分で決められます**: 設定＞ホームとメニューで、ホームの行やメニューのタブの表示／非表示と順序、起動時に開くタブを選べます。
- **ポスターに評価を表示**: 自分用の無料 MDBList キーを入れると、ポスターに IMDb と Rotten Tomatoes の評価が出ます。タイトルページで評価を押すとブラウザで開きます。キーを入れなければオフのままです。
- **再生できるサイトが先に並びます**: サイトは毎日確認され、再生できなかったサイトは一覧の下の方へ回ります。ソースに M3U リンクを貼ると IPTV に追加されるようになりました。
- **寄付のお願い**: 2週間に一度、小さなポップアップが出ます（TVではQRコード表示）。リンクはブラウザで開きます。
- 変更・修正: アンビエントライトは初期オフになり、プレイヤーの「その他」でオンにできます。ページ読み込み中に行が動かなくなり、チャンネル一覧がすぐ開くようになりました。「次のサイト」は同じエピソードを保ち、各サイトを一度ずつ試すボタンになりました。お気に入りサイトの重複表示、新着アニメがシーズン初めに少なくなる問題、長い名前の表示、マウス使用時の二重ポインター等を修正。
- 日本語化: 新規文字列17件を翻訳し、削除された2件を除去して、文字列リソース全726件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.13.0

- 上流 v2.38.0（v2.37.0 を含む）を取り込み。**Android 5.1 / Fire OS 5 に対応**: 古いTVでも同じ2種のAPKでインストールできるようになりました（新しいJava機能の互換ライブラリ同梱を含む）。
- **次のサイトへ自動で進みます**: ストリームが無い・プレビューだけ・再生が始まらないサイトは、次のサイトが自動で試されます。プレイヤー内のボタンでも切り替えできます（#61）。タイトルページを読んでいる間にサイトが先読みされ、映画の冒頭も先行取得されるため、再生開始が速くなりました。
- **プレイヤーでピンチズーム**: 2本指で50〜300%の拡大・縮小と移動ができ、アンビエントライトも追随します。通常サイズ近くでは Fit に吸着します。
- **プレイヤーの表示追加**: 終了時刻が12時間表示になり、再生元のサイトとサーバーも表示されます。映画のプラットフォームに MUBI が追加（#62）。
- 変更・修正: シリーズで選んだ字幕トラック（オフを含む）が次のエピソードにも保持されます。字幕同期は、新しい位置が直近数分により明確に合う場合だけ移動するようになり安定しました。広告だけのプレイリストが映画の代わりに再生される問題、18+タブで再生した作品がホームの「続きから観る」に出る問題、全話分が1エントリのアニメがエピソードページでなくサイト検索を開く問題を修正。上流の Windows 版向け修正（再生開始直後のクラッシュ、読み込み画面の表示、更新の再試行）も含まれます。
- 日本語化: 新規文字列4件を翻訳し、文字列リソース全711件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.12.0

- 上流 v2.36.0（v2.34.0 / v2.34.1 / v2.35.0 を含む）を取り込み。**キッズタブを新設**: 全年齢向け映画・子ども向け番組、自国のキッズ向けライブチャンネル、スタジオ、映画シリーズ、全作品のグリッド表示（スクロールで続きを読み込み）。
- **映画シリーズ（コレクション）**: 映画・キッズに Marvel、Harry Potter、Spider-Man、Jurassic Park、Kung Fu Panda、Minions 等100以上、映画タブ全体では約600（Comedy、Romance、Asian、Anime、War & History 等の分類追加）、キッズに約160。18+タブにも専用の行（20以上）を追加し、検索でもシリーズ名や収録作品名から見つかります。映画タブには Dark & Twisted（Sin City、エロティックスリラー、ファム・ファタール、Dracula 等）も追加（American Pie は18+タブへ移動）。
- **プレイヤーにアンビエントライト**: 横長映像の左右の余白が、隣り合う映像の色で光ります。タイミングがずれる場合は「その他＞ライトのタイミング」で0.05秒単位で調整可能。「その他＞アンビエントライト」でオフも可（メモリ1 GBのTVでは初期オフ）。v2.34.1 で光が映像の始まる位置で正確に終わるよう修正。
- **終了時刻と残り時間の表示**: プレイヤーのタイトル下に「〜に終了」を表示し、「続きから観る」には残り時間（あと○分／あと○時間○分）が出ます。
- **タイトルごとに再生言語を記憶**: プレイヤーで選んだ言語が、そのタイトルの再開時と次のエピソードで使われます。
- **アニメタブにジャンル別行**: 27ジャンルそれぞれに新着・高評価・名作・人気の行を追加。
- 変更・修正: 映画・TVタブは上部のサービスから開くようになり、スタジオと映画シリーズが見える位置に。シーク中は時刻だけを表示。スタジオと映画シリーズはグリッドで開き、「続きから観る」は最新10件（「その他」で全件グリッド）。検索でEnter後に数秒固まる問題、言語や画質の変更後に音だけ・映像だけになる問題、スポーツサイトのストリームがサーバーに拒否される問題（#58）、切り抜き／引き伸ばしが2秒ごとに引っかかる問題、キッズタブが「新着」ではなくチャンネルで開くことがあった問題を修正。
- 日本語化: 新規文字列7件を翻訳し、文字列リソース全707件に追随。アニメのジャンル名27種も JaLabels で表示だけ日本語化（照合用の英語値は保持）。邦題表示（Wikidata）も従来どおり維持。映画シリーズの分類名・作品群の名前はデータ由来のため英語のままです。

## 1.11.3

- 上流 v2.33.0 を取り込み。**接続の経路を選べます**: 設定＞接続＞経路。WARP（初期設定）ではサイトにあなたの国が見え、Opera ヨーロッパ／アメリカ大陸／アジアを選ぶとサイトにはその地域が見えます。ヨーロッパが最速です。
- **AnantPlayer が自動／手動／オフの3択に**: 手動では再生ボタンの操作や Cookie・年齢確認の承諾はアプリが行いますが、動画はサイト側のプレイヤーで再生され、AnantPlayer ボタンを押したときだけ切り替わります。設定またはページのメニューで選べます（従来のオン／オフの選択は引き継がれます）。
- **SNS系サイトの短い動画ビューアがリモコン対応**: 上下で前後の動画、左右でシーク、OKで再生／一時停止、視聴中はカーソルが隠れます。動画は次々と続き、TV画面いっぱいに表示され、そのサイトでは AnantPlayer は手動のままになります。
- **ホームの大きな画像をスワイプ**（スマートフォン）で前後のタイトルへ移動できます。
- 変更・修正: アプリの言語は、端末の第一言語にアプリが対応していない場合は英語になりました（従来は端末の言語リストの次の言語を使っていました。#56）。ページへ伝えるブラウザ情報がユーザーエージェントと同じく Chrome 名義になりました（従来は「Android WebView」）。ホームの大きな画像をスワイプするとそのタイトルが開いてしまう問題（#55）、おとりのプレイリストを渡すサイトで映画の代わりに偽の動画が再生される問題（おとりをスキップ）、SNS系サイトでタップが効かず動画が数秒で一時停止・ミュートになる問題、センシティブ指定の動画が年齢確認なしで再生できない問題を修正。
- 日本語化: 新規文字列10件を翻訳し、変更された1件（AnantPlayer の説明）に追随して、文字列リソース全700件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.11.2

- 上流 v2.32.0 を取り込み。**ホームが軽く**: 「ライブ中」と自分の行（続きから見る・お気に入り・マイリスト）のあとに、映画とシリーズの新着行が1つずつ（映画・TVタブが開くもの、自分の言語で）、アニメとキッズの新着、スタジオとプラットフォームの小さなチップ1行、そして他のサイトが並びます。行の「その他」は映画・TV・アニメのタブを開きます。他の言語は「Arabic のサイト」のように表示されます。
- **どの絞り込みにも行が増えました**: 映画・TVでは、言語とジャンルのどの選び方でも（単独でも「Hindi とコメディ」のような組み合わせでも）、全リストの上に新着・人気・高評価・名作（2000年より前でよく観られている作品）の行が出ます。中身が無い行は表示されません。アニメタブにも、人気の上に新着・高評価・名作が追加されました。
- **メモリ1 GBのTVでも軽く**: メモリの少ない機種では画像が小さく少なく（1行8件）なり、タイトルページでは出演者行・大きな画像・追加の行を省きます。ホームでは回転する画像とスタジオ・キッズ・アニメの行を省き、離れた画面は画像を手放します。自動で有効になります。
- **更新なしでサイト修正**: サイトを動かすスクリプト（サーバー・言語・エピソードの検出、リモコンナビゲーション）は起動時と6時間ごとにダウンロードされるようになり、サイト向けの修正が新しいアプリ版なしで届きます。初回起動にはインターネットが必要です。
- 変更・修正: WARP は全アドレスを同時に試すようになり接続が速く（最悪でも約9秒）、ページの待ちは最大8秒に。バッファ中のダウンロード速度は1秒に2回更新。広告ブロックリストはメモリ使用量がごくわずかになり、初回起動時にダウンロードされます。ホームのアニメ新着と人気が同じ作品だった問題、言語ボタンが番号付き言語（「1. Hindi」）で「1.」と出ていた問題（HIN と表示）、一部のサイトで画質に再生速度やスキップ時間が混ざっていた問題、映画のジャンル全リスト（全言語）が新着行と同じ作品から始まっていた問題（よく観られている順に）を修正。
- 日本語化: 新規文字列3件を翻訳し、文字列リソース全690件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。言語名自体はデータ由来のため英語のままです（「Arabic のサイト」等）。

## 1.11.1

- 上流 v2.31.0 を取り込み。**「視聴する」がサイトの種類別に**: タイトルページのサイトは「おすすめ」（その作品のページを直接開けるサイトとお気に入り）と、種類ごとのチップに分かれました。各サイトは1つのチップにだけ表示され、10件ずつ「その他」で追加表示されます。サイトカードにはリスト名ではなく実際のアドレスが表示され、末尾の `*` はミラーがある印です（長押しでミラーを開け、タイトルページではその作品が開きます）。
- **1回押せば再生**: タイトルページでサイトを選ぶと、TVでもスマートフォンでも、シリーズでもそのまま再生が始まります（選んだサイトは「視聴」とエピソード用に記憶されます）。
- **「すべて」にも新着・人気の行**: 映画・TVタブの「すべて」チップでも、言語別ページと同じように新着行と人気行（全言語でよく観られている作品）のあとに全リストが表示されます。
- **アプリリンク**: `anantplay://` リンクで、他のアプリやランチャー、パソコンから任意のタブやページを開けます（例: `anantplay://movies?lang=Hindi`、`anantplay://title/movie/tt1375666`、`anantplay://search?q=batman`）。
- 変更・修正: AnantPlayer をオフにすると完全にオフになり、ブラウザで開いたときのようにサイトがそのまま動作します（AnantPlayer ボタンは出ず、タイトル入力や再生ボタンの自動操作もされません）。スマートフォンのプレイヤーのボタン行に画質ボタンが戻りました。チャンネルリストが未追加のときに IPTV タブが再描画を繰り返して重くなる問題、TVでフォーカスした「視聴」ボタンの左端が欠ける問題、リンクだけで開いたタイトルに名前が出ない問題を修正。
- 日本語化: 新規文字列1件を翻訳し、変更された1件（AnantPlayer の説明）に追随して、文字列リソース全687件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。サイト種類チップ名（All-in-one / Many servers 等）は上流がコード内に直書きしているため英語のままです。

## 1.11.0

- 上流 v2.30.1（v2.29.0 / v2.30.0 を含む）を取り込み。**18+タブを新設**: アダルトコンテンツは隠しタブ「18+」に集約され、他のタブには出なくなりました（IPTVのアダルトカテゴリ表示設定は廃止）。タブの出し方はアプリ内には表示されず、ユーザーガイドの「Mature channels」を参照してください。18+タブには「ライブと動画」「映画」「シリーズ」の3ビューがあり、アダルトTVチャンネルは各チャンネルのページからストリームを取得するためリンク切れになりにくくなりました。
- **AnantPlayer のオフ切替**: 設定＞プレイヤー、またはプレイヤー内から、サイト側のプレイヤーのまま再生するよう切り替えられます（ページ上の AnantPlayer ボタンでの切替は従来どおり可能）。
- **軽量ページ**: GIF・背景／プレビュー動画・モーション効果を省いてサイトを速く開く設定が追加されました（表示がおかしいサイトではオフに）。
- **映画・シリーズタブの絞り込み改善**: 言語チップとジャンルチップを組み合わせて使えるようになり、映画タブにはスタジオ行が追加。タイトル一覧はリリース済みの作品だけになりました。
- **プレイヤーの改善**: バッファ済み部分がプログレスバーに表示され、チャンネルストリップは選択元の行／絞り込みリストを通ります。TVでは18+動画のプレイヤー下段にホームボタンが出ます。
- 修正: 設定を開くとアプリが閉じる問題（v2.30.0）、設定とIPTV／18+タブがチャンネルリスト読み込み中に固まる問題、再生リンクの期限切れ時にページの次のリンクから再取得するよう改善、エピソード誤判定と WARP（32bit版・Android 8〜10）の修正など。
- 日本語化: 新規文字列21件を翻訳し、削除された2件を除去して文字列リソース全686件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.10.2

- 上流 v2.28.0 を取り込み。**「続きから観る」がタイトルページを開く方式に**: 視聴に使ったサイトでの Resume（続きから再生）／Restart（最初から）、別サイトでの視聴も選べます。
- **サイト一覧の並び替え**: サイトは利用実績順に並び、長押しの「移動」で手動並び替えもできます（TVは左右で移動・OKで決定、スマホは移動先の手前にあるサイトをタップ）。
- **プレイヤーの改善**: 言語ボタンが1つに統合され、Speed ボタンが追加。バッファ中はダウンロード速度を表示。字幕のタイミングは記憶されるため、再同期は不要になりました（「字幕を同期中…」表示あり）。
- 修正: タイトルページと Home のスクロールの引っかかりを解消。寄付先が Buy Me a Coffee / PayPal から Ko-fi に変更。
- 日本語化: 新規文字列7件を翻訳し、文字列リソース全667件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.10.1

- 上流 v2.27.3 を取り込み。**Macで本当の全画面表示**: プレイヤーの全画面ボタンでウィンドウが画面全体に広がります（タイトルバー・Dockなし。もう一度押すかプレイヤーを離れると戻ります。最新のAnantPlay for Macインストーラーが必要）。
- **「人間であることを確認」させるサイトは最後尾に**: ページやプレイヤーでCloudflareの確認が出るサイトは、タイトルのサイト一覧の末尾に並ぶようになりました（確認が出たサイトはアプリが学習します）。
- **行は近づいてから読み込み**: 全タブで行が画面に近づいた時点でタイトルを取得するようになり、タブが速く開きデータ使用量も減ります。IPTVタブの国・カテゴリカード（数百件）はスクロールに合わせて30件ずつ追加され、開いたとき・戻ったときに固まらなくなりました。
- **接続が切れたらメッセージ表示**: WARPが接続できない場合やインターネットが切れている場合、その旨と接続確認・アプリ再起動を促すメッセージが出ます。
- 修正: 「続き」への追加はプレイヤーで再生が始まってからだけに（開かなかったページや見ただけのページは入りません）。同じタイトルはサイトが変わってもカード1枚に統合され、再生位置を保持。「S1:E2」形式のページでもエピソードごとにカードが増えません。Sub / Dubに画質リスト（1080p等）が混ざらなくなります。通常のMP4ファイルで配信される映画もAnantPlayerで再生されるようになりました。Macで2本目以降の映像がグレーになる問題も修正。
- 日本語化: 新規文字列4件を翻訳し、文字列リソース全660件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

## 1.10.0

- 上流 v2.27.2（v2.27.0 / v2.27.1 含む）を取り込み。**AIOMetadata 対応**: 映画・シリーズ・アニメや配信サービスのリストが AIOMetadata 経由になり（アプリ標準の公開設定を使用）、鮮明な画像、タイトルのロゴ、写真付きの出演者、自国の年齢レーティングが表示されます。設定＞AIOMetadata に自分用のリンクを設定すると、そのカタログがホームにも表示されます（空欄で標準設定）。ポスター下には年齢レーティングも表示されます。
- **リストの続き読み込み**: 行の「その他」を開くとスクロールで続きを読み込むグリッドになります（配信サービスの人気・ジャンル行、スタジオ／ブランドの作品は最大1,000件まで）。タイトルページには出演者（選ぶとその出演作）と「似ている作品」、自国の新着行、週間視聴ベースの「人気」も追加。プレイヤーにも「似ている作品」が表示されます。
- **サイト一覧の並び替え（v2.27.2）**: AnantPlayer で再生確認済みのサイト（サーバー・言語付き）が先頭に並び、4Kサイトが優先されます。4Kサイトのタイトルリンクは再生が始まるページを開くよう確認済みで、対応サイトも6件追加（この分はソース経由で全バージョンに配信）。
- **IPTV の自動再接続**: 再生中にチャンネルのリンクが切れるとプレイヤーが自動で開き直します（「再接続中…」表示、最大5回）。開始直後に拒否された場合はサーバーの応答を表示。カテゴリは Kids（アニメーション・ファミリー統合）等、人々が探す分類に統合されました。
- その他の修正: WARP ヘルパーが一部TV・Fire TV Stickで即終了する問題（#20）。サイト側字幕（プレイヤーが未読込のもの）をページから検出（#37）。ソース追加時のリンク事前チェック（#38、不正なリンクは理由を表示して追加不可に）。視聴履歴にライブ試合・チャンネルが入らないように。サイトページ全体を覆う偽ポップアップ広告ボックスの非表示化（v2.27.1）。サーバー・音声言語の検出対応サイト拡大、エピソード選択の対応拡大（v2.27.2）。Mac / Windows 版は TV レイアウトになり、右クリックで長押し相当の操作が可能に。
- 日本語化: 新規文字列6件を翻訳し、文字列リソース全656件に追随。邦題表示（Wikidata）・ジャンル名等の日本語化も従来どおり維持。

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

## 2.39.0

### ✨ New
- **Your own order**: Settings, Home and menu moves or hides Home's rows and the menu's tabs, and picks the tab the app opens on.
- **Ratings on posters**: with your own free MDBList key, every poster shows its IMDb and Rotten Tomatoes rating. On a title's page, pressing a rating opens it in the browser.
- **Sites that play come first**: the sites are checked every day, and one where nothing played goes further down the list.
- **M3U links work in Sources**: a playlist's address pasted there is added to your IPTV.
- **Donate**: a small popup every two weeks, with a QR code on TVs. Links open in the browser, or inside the app when the TV has none.

### ⚡ Faster
- **Nothing moves while a page loads**: every row keeps its place from the start, and the next ones are ready before you get there.
- **The channel list opens at once** instead of being read again at every start.

### 🔧 Changed
- **Ambient light is off** until you turn it on under More in the player.

### 🐛 Fixed
- **Next site keeps the episode**, tries each site once, and is a real button now: a single wrong key press no longer leaves the site.
- **Favorite sites are not listed twice** after they moved to another address.
- **The remote's highlight no longer gets lost** on a row that is still loading.
- **New anime is full again** in the first weeks of a season.
- **Long names run past** while the remote is on them, instead of being cut off.
- **The on-screen keyboard no longer squeezes the menu**, and a mouse on a TV shows one pointer, not two.

## 2.38.0

### ✨ New
- **Pinch to zoom in the player**: two fingers make the picture larger (up to 300%) or smaller (down to 50%) and move it about. The ambient light follows it. Close to its normal size it snaps back to Fit.

### 🐛 Fixed
- **Windows: the player no longer crashes** a few seconds into a video.
- **Windows: the loading screen stays up** until the player opens, instead of the site's page showing through.
- **Windows: updates arrive on networks where they failed**: the check and the download now try again. For this one, run the new `AnantPlay-Windows-Setup.exe` once.

## 2.37.0

### ✨ New
- **Works on older TVs**: Android 5.1 and Fire OS 5 can now install AnantPlay, with the same two APKs (#57).
- **Next site by itself**: when a site has no stream, only a preview, or a video that never starts, the next one is tried. A button in the player does it too (#61).
- **MUBI** among the platforms on Movies (#62).
- **The player shows more**: when the film ends, in 12-hour time, and which site and server it plays from.

### 🔧 Changed
- **Films start sooner**: the site loads while you read the title page, and the start of the film is fetched ahead.
- **Subtitles stay on in a series**: the track you pick, or Off, is kept for the next episodes.
- **Subtitle sync is steadier**: it moves the lines only when a new place clearly fits the last minutes better.

### 🐛 Fixed
- **An advert no longer takes the film's place**: on some sites the player got the advert, failed and closed.
- **18+ stays in its tab**: what you play from there no longer shows in Continue watching on Home, and the tab appears at once when you turn it on.
- **Anime with one long run** opens on its episode page again instead of the site's search.

## 2.36.0

### ✨ New
- **Film series in the 18+ tab**: a row of its own under Movies, with more than 20 collections, from vintage classics to today's. Search finds them too while 18+ is shown.
- **More film series on Movies**: a Dark & Twisted section (Sin City, erotic thrillers, femme fatales, Dracula and more). American Pie moved to the 18+ tab.

### 🔧 Changed
- **Movies and TV** open on the services at the top, so Studios and Film series are in view instead of scrolled away.

### 🐛 Fixed
- **Search froze for seconds after Enter**: sites, channels and film series are now looked up in the background, and the remote stays on the card you moved to while more results come in.

## 2.35.0

### ✨ New
- **Many more film series**: nearly 600 on Movies (American Pie, Scary Movie, Wrong Turn, Charlie's Angels, Sex and the City, 300, spoof movies and more, with new Comedy, Romance, Asian, Anime and War & History sections) and 160 on Kids.
- **Search finds film series**: by their name, or by a film in them ("goblet of fire" finds Harry Potter).
- **Each title remembers its language**: a language picked in the player is used again when you resume that title and for its next episodes. A pick made in the first seconds used to be lost, and the site's last pick used to win over the title's own.

### 🔧 Changed
- **Film series page**: children's series are only on the Kids tab, and rows fill as you scroll to them, so the page is smoother and takes less memory.
- **The Film series and Studios rows** keep their place while they load, instead of turning up late.

### 🐛 Fixed
- **The Kids tab** sometimes opened on the channels instead of New.

## 2.34.1

### ✨ New
- **A Kids tab**: films rated for all ages and children's shows, your country's live kids channels, studios, film series, and all the films as a grid that keeps loading.
- **Film series** on Movies and Kids: Marvel, Harry Potter, Spider-Man, Jurassic Park, Kung Fu Panda, Minions and over a hundred more. More opens them all: the popular ones first, then by kind.
- **Genres on the Anime tab**: 27 of them, each with its own New, Top rated, Classics and Popular.
- **Ambient light in the player**: the empty strips around a wide film glow in the colors of the picture next to them. On a TV that is slow to read a 4K picture, the colors come from the film's smallest version, so the film stays smooth; if the light runs ahead or behind there, More, Light timing moves it in steps of 0.05 s. Off under More, Ambient light (off from the start on 1 GB TVs).
- **When it ends**: the player says "Ends at 9:40 PM" under the title (#53), and Continue watching says how much is left.

### 🔧 Changed
- **Seeking shows only the time**, not all the controls.
- **A studio or a film series opens as a grid.**
- **Continue watching on Home** shows the newest 10, and More opens all of them as a grid.

### 🐛 Fixed
- **Sound over a black picture, or a picture without sound,** after changing the language or the quality on a site.
- **Streams of a sports site refused by its server** (#58).
- **Crop and Stretch hitched** every two seconds.

## 2.33.0

### ✨ New
- **Choose where sites see you from**: Settings, Connection, Route. WARP (the default) shows sites your own country; Opera Europe, Americas or Asia shows them that region instead. Europe is the fastest.
- **AnantPlayer: Auto, Manual or Off**: Manual still presses Play and accepts a page's cookie and age boxes for you, but the video stays in the site's player until you press the AnantPlayer button. Pick it in Settings or in a page's menu; your earlier on or off choice carries over.
- **A social site's short-video viewer on the remote**: Up and Down go to the next and previous video, Left and Right seek, OK plays or pauses, and the cursor hides while you watch. More videos keep coming as you go, the video fills a TV screen, and AnantPlayer stays on Manual there.
- **Swipe the big picture on Home** (phone) for the next or the previous title.

### 🔧 Changed
- **App language**: when your device's first language is not one the app has, the app is in English. It used to take the next language on the device's list (#56).
- **Pages see a Chrome browser**: what the app tells pages about itself now names Chrome, as its user agent does, not "Android WebView".

### 🐛 Fixed
- **A swipe on Home's big picture** opened the title on it (#55).
- **A fake video played instead of the film** on sites that hand players a decoy playlist: the decoy is skipped.
- **On a social site, taps did nothing and videos paused and muted** after a second.
- **Videos marked sensitive on a social site** play without its age check (AgebypassX, MIT licence).

## 2.32.0

### ✨ New
- **A lighter Home**: after Live now and your own rows (Continue watching, Favorites, My list) come one New row each for films and series (the one the Movies and TV tabs open on, in your language), new anime and new for kids, then studios and platforms as one line of small chips, then the other sites. More on a row opens the Movies, TV or Anime tab. Other languages read "Arabic Sites" and so on.
- **More rows for every pick**: on Movies and TV, every language and genre, alone or together (Hindi and Comedy), now has New, Popular, Top rated and Classics (the most watched from before 2000) above the full list. A row with nothing in it stays hidden.
- **Top rated and Classics on the Anime tab**: New, Top rated and Classics above Popular.
- **Lighter on 1 GB TVs**: on a box with little memory, pictures are smaller and fewer (rows of 8), and title pages leave out the cast row, the big picture and the extra rows. Home leaves out its rotating picture and the studios, kids and anime rows. Screens you leave let go of their pictures. It turns on by itself.
- **Site fixes without an update**: the scripts that drive sites (finding servers, languages and episodes, remote navigation) are now downloaded at start and every 6 hours, so a fix for a site reaches you without a new app version. The first start needs internet.

### 🔧 Changed
- **WARP connects faster**: it tries every address at once instead of one after another (about 9 seconds at worst instead of almost a minute), and a page waits at most 8 seconds for it.
- **Download speed while buffering** updates twice a second.
- **The ad block list** takes a fraction of the memory it did and is downloaded on first start.

### 🐛 Fixed
- **Anime New and Popular on Home** showed the same shows.
- **The language button** showed "1." for a site's numbered languages ("1. Hindi"); it shows HIN.
- **Quality on some sites** listed the player's speeds and skip times.
- **A genre's full list on Movies** (with All languages) began with the same films as its New row; it now starts with the most watched.

## 2.31.0

### ✨ New
- **Watch on, by kind**: a title's sites sit under chips: *Best* (the sites that open this title's own page, and your favorites), then one per kind of site (all-in-one, one server, many servers, free with ads, archives...). Each site shows under one chip only, 10 at a time with **More** for the next 10, on compact cards.
- **Full addresses on site cards**: the site's own address instead of its list name, so a site and its new address tell apart; a long one shrinks to fit. A `*` after it means the site has mirrors: hold OK on it to open one. On a title page, a mirror opens the title there, not its front page.
- **One press plays**: OK (or a tap) on a site on a title page plays it, on a TV as on a phone, for series too; the site is remembered for Watch and the episodes.
- **New and Popular on All**: the Movies and TV tabs with the All chip have a New row and a Popular row (the most watched of every language), then the full list, like a language's page.
- **App links**: `anantplay://` links open any tab or page from other apps, launchers or a computer (for example `anantplay://movies?lang=Hindi`, `anantplay://title/movie/tt1375666`, `anantplay://search?q=batman`, `anantplay://sites/Movies`).

### 🔧 Changed
- **AnantPlayer off now means off**: the site works on its own, as in a browser: no AnantPlayer button on the page, and the app no longer types the title, presses Play or picks episodes for you.
- **Player on a phone**: the Quality button is back in the button row.

### 🐛 Fixed
- **The IPTV tab kept redrawing** (and lagged) when no channel list was added.
- **TV: the focused Watch button** lost its left edge.
- **A title opened by its link alone** had no name.

## 2.30.1

### ✨ New
- **18+ tab**: everything adult now lives on one hidden tab, and nowhere else (no Erotic chip on Movies or TV, no adult studio in Studios, no adult site in Home's Continue watching, no Mature card on the IPTV tab). How to show it is in the guide (*Mature channels*), not in the app.
- **Three views on the 18+ tab**: *Live and videos* (its own Continue watching and Favorites, adult sites with your own added by **+**, live TV channels, then videos in rows by kind and studio instead of by the list they came from), *Movies* and *Series* (the streaming sites in one row, adult film studios, and the Erotic list).
- **Adult TV channels that do not go stale**: about 40 adult TV channels that play from their own pages: the app opens the page for a moment and moves the stream to AnantPlayer.
- **More adult film studios**: six now, films and series.
- **Lists follow your source list**: a list your index adds to its 18+ set joins the ones you have, and a list it drops is removed with its files. The old 18+ lists whose streams mostly stopped playing are gone; new ones replace them.
- **Player**: the buffered part shows on the progress bar; the Channels strip and +/- go through the row or filtered list a channel was picked from; on a TV, 18+ videos have a Home button in the bottom row.
- **Favorites**: the **+** comes first, and a new favorite lands right next to it.

### 🐛 Fixed
- **Settings closed the app** (2.30.0) when it was opened after the background channel check had finished.
- **Settings and the IPTV tab froze for seconds** on a slow TV while the channel lists were read; they now open at once.
- **The app closed on Home or the Movies tab** when the Studios row came into view with Mature off (2.29.0).
- **A video whose link ran out** (the site's signed link expired) is picked up again from the page's next link instead of stopping; after two in a row on one site, that site plays in its own player.
- **A site's own language menu** (in its header) was taken for the video's audio languages.
- **TV: the title page** sometimes put the remote on Search instead of Watch on a slow box.

## 2.28.0

### ✨ New
- **Continue watching opens the title's page**: a card now shows the title with **Resume** on the site you used (at your place, or the next episode) and **Restart**, and the list of sites below lets you watch it somewhere else.
- **Your sites first**: on a title's page your favorites come first, then the sites you played the most titles on. Hold a site and pick **Move** to set the order yourself (Left / Right and OK on a TV, tap the place on a phone); your order is kept.
- **One language button in the player**: its badge says what is playing (ENG, HIN, or SUB / DUB on anime). It lists the video's own audio tracks one by one, then the site's other languages. Sub / Dub opens a list now.
- **Speed is a button in the player**, on TV, phone and the desktop apps.
- **Download speed under the loading spinner** while a video buffers.
- **Subtitle timing is remembered**: a subtitle you picked comes back lined up for that movie or episode, also after a quality or server change, with no new sync. A new subtitle says "Syncing subtitles…" at the top while it is lined up.
- **Subtitle search mixes its sources**: files from every source show near the top, also when you set your own subtitle addon.
- **Phone player**: the buttons are spread evenly, Quality and Download moved into More, and Previous / Next sit beside the play button.
- **Recent searches on a TV** are buttons under the search box, so the remote reaches them without the keyboard.

### 🐛 Fixed
- **Opening a title froze the screen for a second or two**: the title's page now opens at once. Coming back to Home and opening the Sports tab no longer stall either.
- **Back from the player opened the player again** on sites whose page loads another stream when it wakes up. The page now waits for the AnantPlayer button.
- **Two language buttons with different lists** on movies: there is one now.
- **The app's own "AnantPlayer" button showed up as a server or language** on some sites.
- **Server names and page buttons listed as languages**: only real languages (and Sub / Dub) are listed.
- **The language, HD and CC badges had different sizes**: they match now.
- **The site lists were downloaded again on every screen** when one of your lists could not be reached. That is tried once an hour at most.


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

