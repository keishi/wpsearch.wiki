macOS High Sierraで[HomeBrew](https://brew.sh/#install)がインストールしてある前提での手順です。

gitとsqlite3はデフォルトでインストールされています。

1. Python 3をHomeBrewでインストールする。
```shell-session
$ brew install python
```
  - &#x26a0; OSにデフォルトでインストールされているのはPython 2.7です。
2. MeCabと辞書をインストールする。
```shell-session
$ brew install mecab mecab-ipadic
```
3. gitはXcode Commandline Toolsの一部としてインストールされている可能性があります。まず、すでにインストールされているか確認してください。
```shell-session
$ git --version
```
4. gitがインストールされていなかった場合は、以下のコマンドでインストールします。
```shell-session
$ brew install git
```

