HerokuのAddonでCLEARDBのMySQLを使えるようにしました.

# 接続情報
URL等接続するための情報は環境変数`CLEARDB_DATABASE_URL`に格納されています.
これは `mysql://<username>:<password>/<hostname>/<db_name>`のようになっています.
開発環境ではDockerのMySQLコンテナ等を使って開発すると良いでしょう.

さらなる詳細ドキュメントは https://devcenter.heroku.com/articles/cleardb を参考にしてください.