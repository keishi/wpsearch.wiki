# Windows用インストール手順

Windows 10を想定した手順です。

1. Python3をインストールする。
  - 16.04の場合：以下のコマンドを実行する。コマンド名はpython3.6になります。
```shell-prompt
$ sudo add-apt-repository ppa:deadsnakes/ppa
$ sudo apt-get update
$ sudo apt-get install python3.6
```
  - 16.10以降の場合：以下のコマンドを実行する。コマンド名はpython3.6になります。
```shell-prompt
$ sudo apt-get update
$ sudo apt-get install python3.6
```
3. pipをインストールする。コマンド名はpipになります。
```shell-prompt
$ curl -s "https://bootstrap.pypa.io/get-pip.py" | sudo python3.6
```
4. gitをインストールする。
```shell-prompt
$ sudo apt-get install git
```
5. sqlite3をインストールする。
```shell-prompt
$ sudo apt-get install sqlite3
```
5. MeCabをインストールする。
```shell-prompt
$ sudo apt-get install mecab libmecab-dev mecab-ipadic-utf8
```