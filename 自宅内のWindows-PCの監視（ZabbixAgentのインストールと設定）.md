監視対象であるWindowsPCにZabbix agentをインストールし、設定します。
* Zabbix agentのインストールと起動
  * [Download and install Zabbix](https://www.zabbix.com/download_agents?version=6.0+LTS&release=6.0.29&os=Windows&os_version=Any&hardware=amd64&encryption=OpenSSL&packaging=MSI&show_legacy=0)のサイトにて、Zabbix Agentを導入するWindowsPC環境、稼働しているZabbix環境に合わせて下記を指定
    * OS DISTRIBUGTION:Windows
    * OS VERSION:Any
    * HARDWARE:Amd64
    * ZABBIX VERSION:Zabbix 6.0LTS
    * ENCRYPTION:OpenSSL
    * PACKAGING:MSI
  * [Download]ボタンを押し、インストーラを保存します。インストーラの保存が完了したら、起動してインストールします。インストーラーが起動すると下記項目を入力します。
    * Host name:(Zabbix AgentをインストールしているWindows PCのホスト名)
    * Zabbix server IP/DNS:(ZabbixServerのDNS名)
    * Agent Listen Port:10050
    * Server or Proxy for active checks:(Zabbix ProxyのローカルIPアドレス)
      (注)Zabbix Proxyを複数指定する場合、"(IPアドレス1),(IPアドレス2)"とカンマ区切りで入力することで指定可能。
* Zabbix Serverに監視対象のWindowsPCを登録する
  * ブラウザでZabbix Serverにアクセスし、Configration>Hostsを選択する
  * 表示されたページの右上にある[Create host]ボタンを押し、下記項目を設定する
    * Host name:(Zabbix Agentインストール時に入力したWindows PCのホスト名)
    * Template:Windows by Zabbix Agent
    * Groups:Windows PC
    * Interfaces>Addボタンを押し、下記を入力
      * Agent IP address:(Windows PCのローカルIPアドレス(Zabbix Proxyから見たIPアドレス))
      * Connect to:IP
      * Port:10050
    * Monitored by proxy:(Zabbix Proxyに登録したホスト名を選らぶ)
　* 入力が完了したら[Add]ボタンを押す
  * しばらく待って、当該HostのAvailabilityがZBXと表示されればOK