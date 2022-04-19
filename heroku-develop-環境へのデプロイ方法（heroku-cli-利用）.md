https://mkt-apps.slack.com/archives/C028UJ1NW4X/p1650332402711839
```
heroku develop 環境へのデプロイ方法（heroku-cli 利用）
# ローカルの otonari リポジトリに移動
$ cd otonari

# heroku develop 環境を git の remote に追加
$ heroku git:remote -a otonari-api

# heroku develop 環境に develop ブランチを push
git push heroku develop:main
remote の追加は1回だけやればOKです。
その後は push だけすればデプロイが実行されます。
https://devcenter.heroku.com/ja/articles/git
```