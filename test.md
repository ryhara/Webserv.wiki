- `- [ ] `で空のチェックボックス
- `- [X]`でチェック済み

# Config
- [ ] サーバーネームが同じ
- [ ] 対応外のメソッド
- [ ] 対応外のlocationの中の要素
- [ ] port番号の上限、下限
- [ ] セミコロンなし、セミコロンの後ろに文字
- [ ] カッコ閉じてない
- [ ] カッコの前後に改行がない
- [ ] 空行
- [ ] コメントアウト
- [ ] aliasの先頭が`../`，なかに`/../`を含む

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
