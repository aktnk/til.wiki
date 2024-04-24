[フロントエンドへの言語追加](https://www.zabbix.com/documentation/6.0/jp/manual/appendix/install/locales)に従い、Zabbix Serverが稼働しているマシンにlocale設定を追加すればよい。
* `locale -a`でインストールされている言語のすべて表示し、確認する
```
# locale -a
C
C.UTF-8
POSIX
en_US.utf8
#
```
* /etc/locale.gen を編集し、追加する言語のコメントアウトを解除する
```
# vi /etc/local.gen
ja_JP.UTF-8 UTF-8
```
* locale-genを実行し、Webサーバを再起動する
```
# locale-gen
Generating locales (this might take a while)...
  en_US.UTF-8... done
  ja_JP.UTF-8... done
Generation complete.
# service apache2 restart
```
