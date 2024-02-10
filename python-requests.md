# python requests

実行方法
```
python3 test.py
```

## GET

使用例
```python
import requests

url = 'http://localhost:4242'

response = requests.get(url)
print("Status Code ", response.status_code)
print("Response Headers ", response.headers)
print(response.text)
```

- [7. 単純文 (simple statement) — Python 3.12.2 ドキュメント](https://docs.python.org/ja/3/reference/simple_stmts.html#the-yield-statement)

### クエリパラメータを指定したい時
```python
https://www.google.com/?gl=us&hl=en&gws_rd=cr&pws=0
# 上記の場合、　gl=us&hl=en&gws_rd=cr&pws=0　がパラメータ部分
```

```python
url = 'https://www.google.co.jp/'
params = {'q': 'Python',
          'oe': 'utf-8'}
response = requests.get(url, params=params)
```

## POST

使用例
```python
url = 'https://www.google.co.jp/'
data = {'key1': 'value1'}
response = requests.post(url, data=data)
```

### headerを使用したい時

```python
import requests

url = 'http://localhost:4242'
headers = {'Transfer-Encoding': 'chunked'}
data = {'key1': 'value1'}
response = requests.post(url, headers=headers, data=data)
print(response.text)
```

### chunkedのテスト例
- yieldとは


```
import requests

url = 'http://localhost:4242'
headers = {'Transfer-Encoding': 'chunked'}

def generate_data():
    # ここでチャンクデータを生成します
    yield 'hello'
    yield 'world'

response = requests.post(url, headers=headers, data=generate_data())
print(response.text)
```

## DELETE
```python
url = 'http://localhost:4242/delete.html'
response = requests.delete(url)
```

##  出力
```python
# request
print("--------------------")
print("URL:", response.request.url)
print("Method:", response.request.method)
print("Headers:")
for key, value in response.request.headers.items():
	print(key, ":", value)
print("Body:", response.request.body)
print("--------------------")
# response
print("Status Code:", response.status_code)
print("Headers:")
for key, value in response.headers.items():
	print(key, ":", value)
print(response.text)
```


- [Requests: HTTP for Humans™ — Requests 2.31.0 documentation](https://requests.readthedocs.io/en/latest/)
- [【Python Requests】使用方法まとめ – get、post、put、delete、例外処理、Basic認証まで網羅 –｜Zero-Cheese](https://zero-cheese.com/9053/)