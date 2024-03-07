- `- [ ] `で空のチェックボックス
- `- [X]`でチェック済み

# Config
- [X] 0_空
- [X] 1_サーバーネームが同じ
- [X] 2_port番号の上限、下限
- [X] 3_セミコロンなし、セミコロンの後ろに文字
- [X] 4_locationがslashで始まって終わってない
- [X] 5_aliasに相対パス含まれる，　スラッシュで終わっていない
- [X] 6_セミコロン２つ
- [X] 7_対応外のメソッド
- [ ] 8_serverまたは最後のlocationが閉じてない
- [X] 対応外のlocationの中の要素
- [X] 9_indexがディレクトリ
- [X] 10_locationに相対パスが含まれている
- [X] 空行
- [X] コメントアウト
- [X] カッコの周りに余計な要素がある

# GET 
- [ ] curl
- [ ] telnet
- [X] python
- [X] locationに登録されていないルートの、サブディレクトリをみれるか
- [X] locationに登録されている、サブディレクトリをみれるか
- [ ] telnetで先頭が`../`，なかに`/../`を含む

# autoindex
- [X] 一覧で見れるか
- [X] 他のディレクトリへとべるか
- [X] 他のファイルへ飛べるか

# redirect
- [X] redirectできるか

# POST 
- [ ] curlでchunked, Content-Length
- # [ ] telnetでchunked, Content-Length
- [X] pythonでテスト, chunked
- [X] body
- [X] file
- [ ] upload_pathを変えてみる

# DELETE
- [ ] curlでDELETE
- [ ] telnetでDELETE
- [X] pythonでDELETE

# CGI
- [ ] 対応してる拡張子のみ実行できるか
- [ ] 実行ファイルにパーミションある場合
- [ ] subdir内でも実行できるか
- [X] GET, sh, py
- [X] 対応していない.rbファイルの場合ファイルとして開かれる
- [X] GETでクエリ付き
- [X] POST，sh, py(POSTはファイルを作成するわけではないのでOKを返す)
- [ ] POSTでボディつき
- [X] 無限ループ→504
- [X] POSTで.rbなどをやるとbodyのない空ファイルに対するPOSTなので空のファイルが作成される
- [X] chunkedも計算できていることの確認
- [ ] DELETEは出来ないようになっているか

# Header
- [ ] Hostでホスト名とポート番号を指定する，しない
- [ ] Host名が存在する場合としない場合
- [X] Host名が適当な場合portの一番最初の設定を使う
- [X] 同じportでもHost名が正しい場合Host名の設定を使う
- [X] port番号が無い場合は80番として扱う
- [X] Connection: closeを送った場合→closeになっているtelnetで確認する
- [X] Transfer-EncodingとContent-Length２つある場合エラー

# Errorケース
- [X] `Host:`つけない→400 Bad Request
- [X] 対応していないバージョン505
- [X] 対応していないメソッド→501 Not Implementeed
- [X] methodを許可していない場合→405 Method Not Allowed
- [X] body sizeより大きい値を送る。→413 Payload Too Large
- [X] リクエストライン、スペース多くする、3つ以上にする
- [X] Header、2つ以上の要素、`:SP`以外で区切る →400 Bad Request `: `の１つ目でくぎってるだけだから２つ以上にしても設定できる
- [X] chunkedで異なるサイズ送る→400 Bad Request
- [X] Content-Length以上、以下の値を送る→以上の場合、413 Payload Too Large、以下にはならないようにしてる

- [ ] 権限系、htmlファイル自体や親ディレクトリにパーミッションかける
- [ ] upload_pathにパーミッションかける 
