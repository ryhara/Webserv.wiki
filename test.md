# Config


# GET 



# POST 
- [ ] curlでchunked, Content-Length
- [ ] telnetでchunked, Content-Length
- [ ] pythonでテスト

# DELETE
- [ ] curlでDELETE
- [ ] telnetでDELETE
- [ ] pythonでDELETE


# Errorケース
- [ ] `Host:`つけない→400 Bad Request
- [ ] 対応していないメソッド→505 Not Implementeed
- [ ] リクエストライン、スペース多くする、3つ以上にする
- [ ] Header、2つ以上の要素、`:SP`以外で区切る →400 Bad Request
- [ ] chunkedで異なるサイズ送る→400 Bad Request
- [ ] Content-Length以上、以下の値を送る→以上の場合、413 Payload Too Large、以下にはならないようにしてる
- [ ] body sizeより大きい値を送る。→413 Payload Too Large
