# 有限会社シード Webサイト（デザイン案）

有限会社シード（兵庫県明石市）のWebサイトのリニューアル案です。

| ページ | ファイル |
|---|---|
| トップ | index.html |
| 会社案内 | company/index.html（/company/） |
| 事業内容 | services/index.html（/services/） |
| 制作実績 | achievements/index.html（/achievements/） |
| 採用情報 | recruit/index.html（/recruit/） |
| お問い合わせ | contact/index.html（/contact/） |
| 基本ポリシー | policy/index.html（/policy/） |

- 各ページはCSSとJavaScriptを含む1ファイルのHTMLです
- 写真の枠（PHOTO と表示された部分）は、実際の写真に差し替える前提の仮の枠です
- お問い合わせフォームは現行サイトと同じ受付窓口（AWS）へ送信します。送信先が office-seed.co.jp 以外からの送信を受け付けない設定の場合、GitHub Pages 上では送信に失敗します

## 本番（office-seed.co.jp）へ移すとき

いまは確認用のため、全ページに「検索に載せない」設定（`noindex`）が入っています。本番へ移すときは、生成スクリプト（build.py）の次の2か所を変えて作り直してください。

- `BASE`：本番のURL（例：`https://office-seed.co.jp/`）に変える。説明文の共有リンク、canonical、サイトマップのURLがすべてこれに合わせて変わります。
- `PREVIEW`：`False` にする。`noindex` が外れて、検索に載るようになります。

`robots.txt` と `sitemap.xml` は、サイトの一番上の階層に置いたときだけ検索エンジンに読まれます。

URLは今の本番サイト（office-seed.co.jp）と同じ形です（例：`/company/`）。本番と入れ替えても、検索結果やブックマークのリンクは切れません。
