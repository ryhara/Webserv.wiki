# curl

使用例
```shell
curl -X POST -T ./hoge.dummy -H "Transfer-Encoding: chunked" http://localhost:4242
```

### -I / ResponseHeaderのみ出力
```
curl -I http://localhost:4242
```

### -i  / ResponseHeaderとResponseBodyを出力
```
curl -i http://localhost:4242
```
### -v  / RequestHeaderとResponseHeaderとResponseBodyを出力
`-v`

```shell
curl -v http://localhost:4242
*   Trying 127.0.0.1:4242...
* Connected to localhost (127.0.0.1) port 4242 (#0)
> GET / HTTP/1.1
> Host: localhost:4242
> User-Agent: curl/8.1.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Connection: keep-alive
< Content-Length: 220
< Date: Fri, 09 Feb 2024 14:26:23 GMT
< Server: webserv/1.0
<
レスポンスのbody...
```

### -d / データ送信
dの内容がPOSTで作成したファイル内に書き込まれる。

```shell
curl -X POST -d value=1  http://localhost:4242
```

```shell
$ curl -v -X POST http://localhost:8000/ \
> -d 'aaa=111' \
> -d 'bbb=222' \
> -d 'ccc=333'
```

### -X <method>  / HTTP メソッドの指定
`curl -X POST -d value=1 http://localhost:4242`


### -T  / ファイル転送
```shell
curl -X POST -T ./hoge.dummy -H "Transfer-Encoding: chunked" http://localhost:4242
```


### -H, --header　<header info> /  ヘッダー情報の付与
chunkedを試すのに使用

```shell
 -H "Transfer-Encoding: chunked"
```


- [Linux | curlコマンドの使い方(HTTPリクエスト) - わくわくBank](https://www.wakuwakubank.com/posts/800-linux-network-curl/)
- [curl option 覚え書き #ShellScript - Qiita](https://qiita.com/takayukioda/items/edf371b3566bea64d046)

# telnet
-d はデバック用オプション、何が違うかは分からない
GETやPOSTのリクエストラインの後に、ヘッダー情報を追加出来るらしいが、自分の環境だと１回Enter押しただけでリクエストが送信されてしまう。
本来は2回のEnterで送信されるらしい。

**誤ったリクエストを作成出来るからエラーチェックに良いかも**

使用例
```
$ telnet -d localhost 4242
Trying ::1...
telnet: connect to address ::1: Connection refused
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
追加で入力する
GET / HTTP/1.1
```


- [telnetでHTTP GETリクエストを送ってみる #Apache - Qiita](https://qiita.com/honeycom/items/d44590dd27d5dccb4b5a)
