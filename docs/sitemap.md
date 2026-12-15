# Lunariel サイトマップ

## 1. サイト全体構成

本サイトは、トップページを起点とした階層構造とする。

各ページには共通ナビゲーションを設置し、ユーザーが目的のページへ円滑に移動できる構成とする。

### 1.1 サイト階層

```text
TOP（index.html）
├── COLLECTION（collection.html）
│   └── PRODUCT（product.html）
├── LOOKBOOK（lookbook.html）
├── ABOUT（about.html）
├── NEWS（news.html）
└── CONTACT（contact.html）
```

### 1.2 構成方針

- トップページをサイト全体の起点とする。
- 商品一覧ページから商品詳細ページへ遷移できる構成とする。
- 共通ナビゲーションから主要ページへアクセスできるようにする。
- 各ページからトップページへ戻れる構成とする。
- ページ階層を必要以上に深くせず、閲覧性および操作性を確保する。

## 2. ページ一覧

### 2.1 ページ基本情報

| ページID | ページ名 | ファイル名 | 役割 |
|---|---|---|---|
| P-01 | TOP | index.html | ブランド全体の紹介および各ページへの誘導 |
| P-02 | COLLECTION | collection.html | 商品一覧およびカテゴリー別の商品紹介 |
| P-03 | PRODUCT | product.html | 個別商品の詳細情報の提供 |
| P-04 | LOOKBOOK | lookbook.html | コーディネートおよび着用イメージの紹介 |
| P-05 | ABOUT | about.html | ブランドコンセプトおよび世界観の紹介 |
| P-06 | NEWS | news.html | 新商品やキャンペーンなどのお知らせ |
| P-07 | CONTACT | contact.html | お問い合わせ方法の案内 |

### 2.2 ページ別実装優先度

| ページID | ページ名 | 優先度 |
|---|---|---|
| P-01 | TOP | 最優先 |
| P-02 | COLLECTION | 高 |
| P-03 | PRODUCT | 高 |
| P-04 | LOOKBOOK | 中 |
| P-05 | ABOUT | 中 |
| P-06 | NEWS | 中 |
| P-07 | CONTACT | 中 |

### 2.3 ページ管理方針

- 各ページに一意のページIDを割り当てる。
- ファイル名は半角英小文字で統一する。
- 各HTMLファイルはプロジェクトのルートディレクトリに配置する。
- トップページの実装を優先し、段階的に下層ページを実装する。
- ページの追加や変更が発生した場合は、関連する仕様書を更新する。

## 3. ページ別構成

### 3.1 TOP（P-01）

| セクション | 内容 |
|---|---|
| HEADER | ブランドロゴ、ナビゲーション |
| HERO | メインビジュアル、スライダー |
| NEW ARRIVALS | 新着商品の紹介 |
| LOOKBOOK | コーディネートの紹介 |
| CATEGORY | 商品カテゴリーへの誘導 |
| FEATURE | 特集バナー |
| NEWS | 最新のお知らせ |
| FOOTER | サイト内リンク、SNS、著作権表記 |

### 3.2 COLLECTION（P-02）

| セクション | 内容 |
|---|---|
| HEADER | 共通ヘッダー |
| PAGE TITLE | ページタイトル |
| CATEGORY FILTER | カテゴリー絞り込み |
| PRODUCT LIST | 商品画像、商品名、価格、お気に入りボタン |
| FOOTER | 共通フッター |

### 3.3 PRODUCT（P-03）

| セクション | 内容 |
|---|---|
| HEADER | 共通ヘッダー |
| BREADCRUMB | パンくずリスト |
| PRODUCT IMAGE | 商品画像 |
| PRODUCT INFO | 商品名、価格、カラー、サイズ、商品説明 |
| FAVORITE | お気に入りボタン |
| BACK LINK | 商品一覧ページへのリンク |
| FOOTER | 共通フッター |

### 3.4 LOOKBOOK（P-04）

| セクション | 内容 |
|---|---|
| HEADER | 共通ヘッダー |
| PAGE TITLE | ページタイトル |
| LOOKBOOK GALLERY | モデルの着用画像、コーディネート紹介 |
| FOOTER | 共通フッター |

### 3.5 ABOUT（P-05）

| セクション | 内容 |
|---|---|
| HEADER | 共通ヘッダー |
| PAGE TITLE | ページタイトル |
| BRAND VISUAL | ブランドイメージ画像 |
| CONCEPT | ブランドコンセプト |
| BRAND MESSAGE | ブランドメッセージ |
| FOOTER | 共通フッター |

### 3.6 NEWS（P-06）

| セクション | 内容 |
|---|---|
| HEADER | 共通ヘッダー |
| PAGE TITLE | ページタイトル |
| NEWS LIST | 掲載日、タイトル、お知らせ本文 |
| FOOTER | 共通フッター |

### 3.7 CONTACT（P-07）

| セクション | 内容 |
|---|---|
| HEADER | 共通ヘッダー |
| PAGE TITLE | ページタイトル |
| CONTACT INFO | お問い合わせ方法の案内 |
| NOTICE | 架空のブランドサイトである旨の記載 |
| FOOTER | 共通フッター |

お問い合わせの送信機能は実装しない。

## 4. 画面遷移

### 4.1 共通画面遷移

| 操作対象 | 遷移先 |
|---|---|
| ブランドロゴ | index.html |
| COLLECTION | collection.html |
| LOOKBOOK | lookbook.html |
| ABOUT | about.html |
| NEWS | news.html |
| CONTACT | contact.html |

### 4.2 トップページからの画面遷移

| セクション | 操作対象 | 遷移先 |
|---|---|---|
| HERO | コレクションへのリンク | collection.html |
| NEW ARRIVALS | 商品カード | product.html |
| NEW ARRIVALS | VIEW ALL | collection.html |
| LOOKBOOK | VIEW MORE | lookbook.html |
| CATEGORY | カテゴリーカード | collection.html |
| FEATURE | 特集バナー | collection.html |
| NEWS | お知らせへのリンク | news.html |
| NEWS | VIEW ALL | news.html |

### 4.3 商品一覧ページからの画面遷移

| 操作対象 | 遷移先・動作 |
|---|---|
| 商品カード | product.html |
| カテゴリー選択 | 選択したカテゴリーの商品を表示 |
| ALL | 全カテゴリーの商品を表示 |
| お気に入りボタン | お気に入り登録・解除 |

カテゴリー選択およびお気に入り操作では、ページ遷移を行わない。

### 4.4 商品詳細ページからの画面遷移

| 操作対象 | 遷移先・動作 |
|---|---|
| パンくずリスト（TOP） | index.html |
| パンくずリスト（COLLECTION） | collection.html |
| 商品一覧へ戻るリンク | collection.html |
| お気に入りボタン | お気に入り登録・解除 |

### 4.5 パラメータによる情報の受け渡し

商品IDおよびカテゴリー情報の受け渡しには、URLクエリパラメータを使用する。

| 用途 | URL例 |
|---|---|
| 商品詳細の表示 | product.html?id=001 |
| トップスの一覧表示 | collection.html?category=tops |
| アウターの一覧表示 | collection.html?category=outer |

JavaScriptでURLクエリパラメータを取得し、対象の商品情報またはカテゴリーに応じた表示を行う。

存在しない商品IDが指定された場合は、商品が見つからない旨を表示し、商品一覧ページへのリンクを設置する。

### 4.6 画面遷移の共通ルール

- サイト内リンクは原則として同一タブで開く。
- ページ内の操作のみで完結する機能では、不要なページ遷移を行わない。
- リンク切れが発生しないように管理する。
- サイト内リンクには相対パスを使用する。
- 未実装の機能やリンクは、ユーザーに誤解を与えないようにする。

## 5. 共通ナビゲーション

### 5.1 ヘッダー

全ページに共通のヘッダーを設置する。

| 項目 | 遷移先・動作 |
|---|---|
| ブランドロゴ | index.html |
| COLLECTION | collection.html |
| LOOKBOOK | lookbook.html |
| ABOUT | about.html |
| NEWS | news.html |
| CONTACT | contact.html |
| ハンバーガーメニュー | ナビゲーションの開閉 |

### 5.2 PC・タブレット表示

- PCではブランドロゴおよびグローバルナビゲーションを表示する。
- タブレットでは画面幅に応じてナビゲーションの配置を調整する。
- ナビゲーションの項目および表示順序を統一する。
- 現在閲覧しているページを視覚的に識別できるようにする。

### 5.3 スマートフォン表示

- ブランドロゴおよびハンバーガーメニューを表示する。
- グローバルナビゲーションは初期状態では非表示とする。
- ハンバーガーメニューの操作によってナビゲーションを開閉する。
- メニュー内のリンクを選択すると、対象ページへ遷移する。
- 閉じるボタンおよびEscapeキーによるメニューの閉鎖に対応する。
- メニューの開閉状態を視覚的に識別できるようにする。

### 5.4 フッター

全ページに共通のフッターを設置する。

| 項目 | 遷移先・内容 |
|---|---|
| ブランドロゴ | index.html |
| COLLECTION | collection.html |
| LOOKBOOK | lookbook.html |
| ABOUT | about.html |
| NEWS | news.html |
| CONTACT | contact.html |
| SNSアイコン | ブランドのSNSを想定した表示 |
| COPYRIGHT | © Lunariel |
| NOTICE | 架空のブランドサイトである旨の記載 |

実在するブランドのSNSアカウントへのリンクは設定しない。

### 5.5 共通実装ルール

- 全ページでナビゲーションの構成および表示順序を統一する。
- ヘッダーおよびフッターのHTML構造を統一する。
- 共通するCSSおよびJavaScriptを使用する。
- ナビゲーションには適切なHTML要素を使用する。
- キーボード操作およびアクセシビリティに配慮する。
- リンク先に変更が発生した場合は、関連するページおよび仕様書を更新する。

