# one-moment

iOSアプリ「OneMoment」のサポートサイト(GitHub Pages)。プレーンHTML/CSSのみで
ビルドステップは不要。

## ページ構成

- `index.html` — トップページ
- `privacy.html` — プライバシーポリシー(App Store Connect提出用URL)
- `terms.html` — 利用規約
- `support.html` — サポート・お問い合わせ(appfactorycloud@gmail.com)

## 公開設定

GitHub Pages: Settings → Pages → Source を `main` ブランチ / `/ (root)` に設定。

内容を更新する場合はHTMLを直接編集してpushするだけで反映される(Jekyllのビルドは使用していない)。
アプリ本体のコードは別リポジトリ(private: one-memoment-code)で管理している。
