`Protocol Buffers` は通称 `protobuf` と呼ばれている。

## コンパイラのインストール

1. github上の[リリースページ](https://github.com/protocolbuffers/protobuf/releases)から最新バージョンをダウンロード。<br>
   C++などヘッダーに大きく記載されており分かりにくいが、Assetsの中に対象OSのコンパイラが必ずある。現時点(2022/09/14)では protoc-21.6-osx-aarch_64.zip を選択した。
2. ダウンロードしたら解凍しつつ、`/usr/local/protobuf` 配下にディレクトリ一式を格納。<br>
   注意点として `include/` 配下のプラグインがなければコンパイルできないので、コンパイラである `bin/protoc` と併せて移動すること。
3. `export PATH="$PATH:/usr/local/protobuf/bin"` を `.zprofile` に記述してパスを通す。（書籍では.zshenvを指定している）
4. 最後に `protoc --version` でパスが通っていることを確認できればインストール完了。<br>
   .zprofile を読み込み直すかターミナルを再起動するのを忘れずに。またappleが検証できないため開けないといったメッセージが出てくる場合、`/usr/local/protobuf/protoc` を `ctrl` + ダブルクリックで開けば良い。

