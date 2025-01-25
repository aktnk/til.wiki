## 要求

* Ubuntuに導入したZabbixのパッケージリポジトリが不要となったので削除したい

## やり方

1. repository listからzabbix.listを削除
   ```
   $ cd /etc/apt/sources.list.d/
   $ ls
   docker.list zabbix.list
   $ sudo rm zabbix.list
   $ ls
   docker.list
   ```
1. ZabbixのGPGキーを削除
   ```
   $ sudo apt-key list
   (省略)
   /etc/apt/trusted.gpg.d/zabbix-official-repo.gpg
   -----------------------------------------------
   pub   rsa2048 2016-07-15 [SC]
         A184 8F53 .... .... (省略)  .... .... .... A14F E591
   uid           [ unknown] Zabbix LLC <packager@zabbix.com>
   sub   rsa2048 2016-07-15 [E]

   $ sudo apt-key del A14FE591 # pub行の末尾8桁
   OK
   $ sudo apt-key list
   # 上記で指定したGPGキーが表示されないことを確認する
   $
   ```
