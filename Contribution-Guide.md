# Contribution Guide
ここはこのプロジェクトに新たな機能の追加やバグ修正を行うための方法を書いた所謂指南書的なページです.

開発の準備に関しては[How to begin development](https://github.com/jtwp470/gochiusa-bot/wiki/How-to-begin-development)を参照してください.

## Before sending Pull Requests
Pull Request(以下, PRと称す)を送ってくれるのは非常に嬉しいのですがなるべく以下のルールを守っていただけるとこちらとしてもマージしやすいですし議論も捗りますので一読していただければ幸いです.

### Fork
まずプロジェクトをフォークします.GitHubでは他人のリポジトリにプッシュすることはできないのでフォークしてそこにブランチを切りコミットをしてPRを飛ばすという仕組みを取ります.
PRを飛ばす前はなるべく飛ばす段階での最新のmasterブランチをマージしてからにしてください.またなるべくPRを送るブランチのコミットログは1本化し綺麗な形で送ってください.歴史を巻き戻ったりして**コンフリクトを起こしたブランチをPRされてもどんなに良い修正や追加であってもマージしない**ので気をつけてください.

### テスト
テストを通過するコードを書いてください.あなたが書いたコードがテストを通過するかどうかを判定するにはローカルで
```bash
$ npm test
```
とするだけでLintのテストが行われます.このLintのルールについては`coffeelint.json`というファイルにルールが書かれているのでそれを参考にしてください.
またCoffeeScriptのコードをJavaScriptに変換するテストも行われるので文法的な誤りもテストで弾かれます.

**テストを通過しないコードをPRされてもマージしない**ので気をつけてください.

## Using secret key
よく外部のAPI等を叩くときなどにシークレットキーなどを用いてAPIを利用することができるようなサービスが多々有ります.このようなとき基本的にはシークレットキーは公開すべきな値ではありません.しかしコード中に実際に埋め込まずにどのように用いればいいでしょうか?
ベストプラクティスとしては環境変数に埋め込んでしまう方法があります.Herokuにデプロイされたアプリ側も環境変数として正しく保存しておけばよいわけですから秘匿性を保ちつつ外部のAPIを利用した面白い機能を使うことができるのです.

今までのコード例としては以下のコードが参考になります.

https://github.com/jtwp470/gochiusa-bot/blob/master/scripts/cole.js#L24

つまり,

```javascript
var secret_key = process.env.ANY_SERVICE_SECRET_KEY;
```

のようにコード中に書けば利用できるわけですね.

現在, このBOTで利用できるAPIキーは以下のものがあります.

^Environment^説明^ドキュメンテーション等^
|HUBOT_SLACK_INCOMING_WEBHOOK|Slack|https://api.slack.com/incoming-webhooks|
|GOO_APP_ID|Goo提供のAPI (@sga0221)|https://labs.goo.ne.jp/|