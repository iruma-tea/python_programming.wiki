# 11. Webとネットワーク

## 11.1. Webでよく使うファイル形式

### JSONファイルを操作しよう
JSON形式のファイルを扱う場合、標準ライブラリの*json*をインポートする。
- JSONを作成する際は、まずは辞書型を作成する。
- 辞書型を*json.dumps*関数の引数に渡す。(JSON形式の文字列に変換できる)
- JSONファイルに書き込む
  - *dump*の引数に辞書型とファイルを渡す。
- JSONファイルに読み込む
  - *json.load*を使うと、JSONファイルを辞書型として読むことができる。

## 11.2. Pythonで通信してみよう

### urllibでREST API
*REST*とは*HTTPメソッド*を用いてクライアントからWEBサーバーにアクセスする手法のこと。    
|HTTPメソッド|説明|
|:---|:----|
|GET|データの参照|
|POST|データの新規登録|
|PUT|データの更新|
|DELETE|データの削除|

- urllib
  - 標準ライブライ
- requests
  - サードパーティのライブラリ
  - pip install requests

## 11.3. PythonでWebサーバーを作ろう
PythonのWebフレームワークには、*Django*や*Pyramid*がある。ここでは*Flask*を例に学習する。

- flask
  - pip install flask

## 11.4. Webスクレイピングしてみよう
*BeautifulSoup*というライブラリを使って、Webページのタグなどを解析して内容を取得するWebスクレイピングをやってみる。    

- BeautifulSoupのインストール
  - pip install bs4
  - pip install lxml