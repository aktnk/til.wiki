### Zabbix環境で使用する待受けポート
* Zabbix Server は 10051 ポートで Zabbix Agent や Zabbix Proxy から Acctive Check の通信を受ける
* Zabbix Proxy は 10051 ポートで Zabbix Agent から Acctive Chack の通信を受ける
* Zabbix Agent は 10050 ポートで Zabbix Server や Zabbix Proxy から Paasive Check の通信を受ける

![zabbix_memo](https://github.com/aktnk/til/assets/13390370/8efe41ec-0aa2-49fc-9c01-3e0a164c6031)
