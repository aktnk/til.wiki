### Zabbix環境で使用する待受けポート
* Zabbix Server は 10051 ポートで Zabbix Agent や Zabbix Proxy から Acctive Check の通信を受ける
* Zabbix Proxy は 10051 ポートで Zabbix Agent から Acctive Chack の通信を受ける
* Zabbix Agent は 10050 ポートで Zabbix Server や Zabbix Proxy から Paasive Check の通信を受ける

![zabbix_memo](https://github.com/aktnk/til/assets/13390370/a446dd12-aa56-4a5d-8461-03361708a671)
