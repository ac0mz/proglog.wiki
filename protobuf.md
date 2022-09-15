`Protocol Buffers` は通称 `protobuf` と呼ばれている。


## コンパイラのインストール

### 1. 資材のダウンロード
github上の[リリースページ](https://github.com/protocolbuffers/protobuf/releases)から最新バージョンをダウンロード。<br>
C++などヘッダーに大きく記載されていて分かりにくいが、Assetsの中に対象OSのコンパイラが必ずある。現時点(2022/09/14)では protoc-21.6-osx-aarch_64.zip を選択した。

### 2. 資材の解凍と配置
ダウンロードしたら解凍しつつ、`/usr/local/protobuf` 配下にディレクトリ一式を格納。<br>
注意点として `include/` 配下のプラグインがなければコンパイルできないので、コンパイラである `bin/protoc` と併せて移動すること。

### 3. コンパイラのパスを通す
`export PATH="$PATH:/usr/local/protobuf/bin"` を `.zprofile` に記述してパスを通す。（書籍では.zshenvを指定している）

最後に `protoc --version` でパスが通っていることを確認できればインストール完了。<br>
.zprofile を読み込み直すかターミナルを再起動するのを忘れずに。またappleが検証できないため開けないといったメッセージが出てくる場合、`/usr/local/protobuf/protoc` を `ctrl` + ダブルクリックで開けば良い。


## プロトコルバッファの定義

protobuf を `api/` 配下に置くために、以下コマンドでディレクトリを作成。

※書籍上で「Goプロジェクトの規約として api ディレクトリに置くことになっている」と記載されているが、翻訳版の注釈にもある通り golang-standards を指しており、これは実際には標準ではない。また現時点(2022/09/14)では公式で推奨されているプロジェクト構成は存在しない。
```sh
mkdir -p api/v1 && cd $_
```

log.proto ファイルに以下を記述する。
```proto
syntax = "proto3";

package log.v1;

option go_package = "https://github.com/ac0mz/proglog/api/log_v1";

message Record {
  bytes value = 1;
  uint64 offset = 2;
}
```

Goにおける構造体（struct）は、protobuf においては message となる。


## プロトコルバッファのコンパイル
protobuf をあるプログラミング言語のコードにコンパイルするには、その言語固有のランタイムが別途必要となる。<br>
ランタイムには gogoprotobuf や APIv2 があるが、現時点では `APIv2` が推奨される。

以下コマンドでランタイムを取得、およびコンパイルする。
```sh
# go/bin 配下に protoc-gen-go を格納しパスを通しておきたいため go install で取得する (個別プロジェクトではなくグローバルで利用したい)
# 最新版を取得する場合、@latestと指定する
go install google.golang.org/protobuf/...@v1.28.0

# コンパイルを実行すると protobuf と同階層に log.pb.go が生成される
protoc api/v1/*.proto \
  --go_out=. \
  --go_opt=paths=source_relative \
  --proto_path=.
```
生成されたコードには、protobuf のバイナリワイヤ形式 (binary wire format) にマーシャルするための構造体のメソッドと、フィールドのゲッターが含まれる。

protobuf を変更する度にコンパイルを実行する。

