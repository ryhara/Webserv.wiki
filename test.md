# GET 



# POST 
- telnetでchunked, Content-Length
- curlでchunked, Content-Length
- pythonでテスト

# DELETE
- curlでDELETE


# Errorケース
- `Host:`つけない
- 対応していないメソッド
- リクエストライン、スペース多くする、3つ以上にする
- Header、2つ以上、`:SP`以外 
- chunkedで異なるサイズ送る
- Content-Length以上、以下の値を送る
- body sizeより大きい値を送る。
- 