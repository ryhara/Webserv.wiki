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
- [ ] python
- [ ] locationに登録されていないルートの、サブディレクトリをみれるか
- [ ] locationに登録されている、サブディレクトリをみれるか
- [ ] 先頭が`../`，なかに`/../`を含む

# autoindex
- [ ] 一覧で見れるか
- [ ] 他のディレクトリへとべるか
- [ ] 他のファイルへ飛べるか

# redirect
- [ ] redirectできるか

# POST 
- [ ] curlでchunked, Content-Length
- [ ] telnetでchunked, Content-Length
- [ ] pythonでテスト
- [ ] upload_pathを変えてみる

# DELETE
- [ ] curlでDELETE
- [ ] telnetでDELETE
- [ ] pythonでDELETE

# CGI
- [ ] 対応してる拡張子のみ実行できるか
- [ ] 実行ファイルにパーミションある場合
- [ ] subdir内でも実行できるか
- [ ] GETでクエリ付き
- [ ] POSTでボディつき
- [ ] クエリなし
- [ ] DELETEは出来ないようになっているか

# Header
- [ ] Hostでホスト名とポート番号を指定する，しない
- [ ] Host名が存在する場合としない場合
- [ ] Connection: closeを送った場合
- [ ] Transfer-EncodingとContent-Length２つある場合エラー

# Errorケース
- [ ] `Host:`つけない→400 Bad Request
- [ ] 対応していないメソッド→501 Not Implementeed
- [ ] 対応していないバージョン505
- [ ] methodを許可していない場合→405 Method Not Allowed
- [ ] リクエストライン、スペース多くする、3つ以上にする
- [ ] Header、2つ以上の要素、`:SP`以外で区切る →400 Bad Request
- [ ] chunkedで異なるサイズ送る→400 Bad Request
- [ ] Content-Length以上、以下の値を送る→以上の場合、413 Payload Too Large、以下にはならないようにしてる
- [ ] body sizeより大きい値を送る。→413 Payload Too Large
- [ ] CGIで無限ループしないか
- [ ] 権限系、htmlファイル自体や親ディレクトリにパーミッションかける
- [ ] upload_pathにパーミッションかける 
