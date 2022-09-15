
## プロジェクト用意

```sh
# リポジトリ作成
gh repo create

# ? What would you like to do? Create a new repository on GitHub from scratch
# ? Repository name proglog
# ? Description hands-on by the book, distributed services with go.
# ? Visibility Public
# ? Would you like to add a .gitignore? Yes
# ? Choose a .gitignore template Go
# ? Would you like to add a license? Yes
# ? Choose a license MIT License
# ? This will create "proglog" as a public repository on GitHub. Continue? Yes
# ✓ Created repository ac0mz/proglog on GitHub
# ? Clone the new repository locally? No


# リポジトリのクローン
gh repo clone ac0mz/proglog && cd $_

# go mod生成
go mod init github.com/ac0mz/proglog
```

## レッツGo

```sh
# ルーター実装時に利用するライブラリを準備
go get -u github.com/gorilla/mux

# プロジェクトルート直下がカレントの前提で、ログサーバを起動する
go run cmd/server/main.go 

# 別ターミナルから疎通確認用curlを実行
# valueの値について、base64エンコード文字列で「Let's Go #1」を表し、続いて2, 3を表している
curl -X POST localhost:8080 -d '{"record": {"value": "TGV0J3MgR28gIzEK"}}'
curl -X POST localhost:8080 -d '{"record": {"value": "TGV0J3MgR28gIzIK"}}'
curl -X POST localhost:8080 -d '{"record": {"value": "TGV0J3MgR28gIzMK"}}'

# 初回レコード登録時に返却されるoffsetが0開始で、実行するたびに連番で返却される想定として1件目から取得する
curl -X GET localhost:8080 -d '{"offset": 0}'
curl -X GET localhost:8080 -d '{"offset": 1}'
curl -X GET localhost:8080 -d '{"offset": 2}'
```


