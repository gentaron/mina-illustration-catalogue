# ミナ・エウレカ イラスト目録

## 対象

オリジナルキャラクターを描いたイラストを収録する静的サイトです。HTML、CSS、JavaScript で構成し、ビルド工程を必要としません。

## 構成

```
index.html          ギャラリー本体(単一ファイル、依存なし)
404.html            404ページ
_headers            Cloudflare Pages 用ヘッダー設定(キャッシュ・セキュリティ)
favicon.svg         ファビコン
robots.txt          クローラー設定
images/
  thumb/            グリッド表示用サムネイル(WebP、幅720px)
  full/             ライトボックス表示用フルサイズ(WebP)
```

## Cloudflare Pages へのデプロイ設定

配信に使用する設定は次のとおりです。

| 設定項目 | 値 |
|---|---|
| Production branch | `master` |
| Framework preset | **None** |
| Build command | **(空欄のまま)** |
| Build output directory | `/` |

手順: Cloudflare ダッシュボード → **Workers & Pages** → **Create** → **Pages** →
**Connect to Git** でこのリポジトリを選択し、上記の設定でデプロイ。

デプロイ成功後、プロジェクトページ上部に `https://<プロジェクト名>.pages.dev` が表示されます。
URL が表示されない場合は **Deployments** タブで本番ブランチへのデプロイが
Success になっているかを確認してください。

## ローカルでの確認

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## 閲覧仕様

- 配信用画像を WebP 形式で収録しています。
- 一覧用画像と拡大表示用画像を分け、遅延読み込みと隣接画像の先読みを使用します。
- ネイティブ `<dialog>` によるライトボックス(キーボード操作、スワイプ、フォーカス管理)
- JS 無効環境でも全作品閲覧可能(プログレッシブエンハンスメント)
- アクセシビリティ対応(altテキスト、スキップリンク、`prefers-reduced-motion`)
- OGP / 構造化データ / セキュリティヘッダー設定済み

<!-- ecosystem:begin -->

## 関連資料

画像素材は `image` から受け取り、先行試作は `dreamy-image-gallery-paradise` に収録されています。

<!-- ecosystem:end -->
