## 開発するための準備
以下はMac OSXユーザー向けの方法です.ですが基本的にはNode.jsさえ入ればどこの環境でも開発を始めることができます.

Node.jsはOSXであればHomebrewを用いて簡単にインストールすることができます.

```bash
$ brew install nodejs redis
```

Node.jsがインストールできたらCoffeeScriptとhubotをインストールします.

```bash
$ npm install -g coffeescript hubot
```

これで以上です.

次に,リポジトリをフォークしてクローンします.クローンした後のディレクトリ構成を以下に示しておきます.

```
├── Procfile
├── README.md
├── app.json
├── bin
├── external-scripts.json
├── hubot-scripts.json
├── node_modules
├── package.json
├── scripts
└── tools
```

Hubotの実行例としては`./bin/hubot`というスクリプトを端末上で起動してください.

初回起動時はNode.jsが必要なライブラリを取得しインストールするため時間がかかります.しばらくまって起動してみてください.
もしかするとOSXの場合,redisを起動するために許可するかどうかのコンソールが現れるかもしれません.そんなときはAllowしてあげてください.

Hubotが起動したら,あとは適当なコマンドを使ってみましょう.以下は実行例です.

```bash
$ ./bin/hubot
Hubot> [Fri Jul 03 2015 12:35:02 GMT+0900 (JST)] INFO Using default redis on localhost:6379

Hubot> ごちうさ
http://imgcc.naver.jp/kaze/mission/USER/20140411/14/1275194/21/1920x1080xaf557654e25099c1cb7cc0.jpg
Hubot> 3飜2符
ロン：親は 2000 点です
      子は 1300 点です
ツモ：親は 700 オールです
      子は (700 ,400) です
```

## 開発の仕方
例えば新しい機能を追加する場合は`./scripts/*.coffee`というファイル形式のファイルを作り新しい機能を書いていきます.
なお別にCoffeeScriptを書く必要もなく, JavaScriptにも対応しているのでどちらを投げてくれても構いません.(多分ですがNodejsで動ければ何でもOKだと思われる.

