# Image 2 - GPT 画像2 日本語

[Image 2](https://www.gptimage2jp.com) は、GPT Image 2.0、ChatGPT Images 2.0、GPT 画像2 を日本語で使うための AI 画像生成・編集サービスです。

広告クリエイティブ、商品写真、EC 用ビジュアル、漫画風画像、キャラクター資料、日本語タイトルロゴなど、日本向けの制作ワークフローを短い導線で始められるように設計しています。

## できること

- 日本語プロンプトによる AI 画像生成
- 参照画像を使った画像編集
- 広告・SNS 用クリエイティブ制作
- 商品写真、商品モックアップ、EC バナー制作
- 漫画風・アニメ風ビジュアル制作
- キャラクター資料、和装ポートレート、ロゴ案の作成
- 日本語テキストや日本向けモチーフを含む画像制作

## 想定ユーザー

- 広告・SNS クリエイティブを制作するマーケター
- 商品写真やバナーを作成する EC 運営者
- 漫画風ビジュアル、キャラクター資料、ロゴ案を作るクリエイター
- 日本語で GPT Image 2.0 を使いたい個人・チーム
- 日本市場向けのビジュアルを素早く試作したい事業者

## 主な利用シーン

- 新商品のビジュアル案を複数パターン作る
- SNS 投稿や広告バナーの方向性を素早く検討する
- 日本語タイトルロゴやキービジュアル案を作る
- キャラクター設定、衣装、ポーズの参考画像を作る
- 既存画像をもとに構図、雰囲気、表現を編集する

## Chrome 拡張機能

このリポジトリには、Image 2 へすばやくアクセスするための Chrome 拡張機能が含まれています。

拡張機能のポップアップから、次のページへ直接移動できます。

- 画像生成: https://www.gptimage2jp.com/image
- 事例: https://www.gptimage2jp.com/showcases
- マイ画像: https://www.gptimage2jp.com/history
- 料金: https://www.gptimage2jp.com/pricing

拡張機能自体は追加権限を要求せず、個人情報を収集しません。

## ローカルで拡張機能を確認する

1. このリポジトリをダウンロード、または clone します。
2. Chrome で `chrome://extensions` を開きます。
3. `デベロッパー モード` をオンにします。
4. `パッケージ化されていない拡張機能を読み込む` をクリックします。
5. このプロジェクトのディレクトリを選択します。

## リポジトリ構成

```text
.
├── manifest.json
├── popup.html
├── popup.js
├── styles.css
├── icons/
├── store-assets/
├── scripts/
├── PRIVACY_POLICY.md
├── CHROME_WEB_STORE_SUBMISSION.md
└── SUBMISSION_INFO.zh-CN.md
```

## Chrome Web Store 提出

提出用の拡張機能 ZIP:

```text
image-2-chrome-extension-submit.zip
```

ストア掲載用の画像素材:

```text
store-assets/screenshots-1280x800/
store-assets/promotional/
```

提审字段、隐私问卷、权限说明、截图上传顺序は [CHROME_WEB_STORE_SUBMISSION.md](./CHROME_WEB_STORE_SUBMISSION.md) にまとめています。

中文辅助说明は [SUBMISSION_INFO.zh-CN.md](./SUBMISSION_INFO.zh-CN.md) にあります。

## プライバシー

この Chrome 拡張機能は、個人情報、閲覧履歴、Web ページ内容、認証情報、位置情報、ユーザー行動データを収集しません。

ユーザーがポップアップ内のボタンをクリックした場合のみ、選択された `gptimage2jp.com` のページを新しいタブで開きます。

詳しくは [PRIVACY_POLICY.md](./PRIVACY_POLICY.md) を確認してください。

## 関連リンク

- 公式サイト: https://www.gptimage2jp.com
- 画像生成: https://www.gptimage2jp.com/image
- 事例: https://www.gptimage2jp.com/showcases
- 料金: https://www.gptimage2jp.com/pricing

## ライセンス

公開前に任意のライセンスを追加してください。
