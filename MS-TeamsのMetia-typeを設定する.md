Zabbix Server 6.0 LTSでの監視状態をTeamsのチャネルに通知するため、Zabbix ServerにMS TeamsのMedia typeを設定する。
* 設定
  * Super admin roleの権限が付与されたユーザで、Zabbix Serverにサインインする
  * Administration > Media typesを選択し、[MS Teams]のリンクを選択する
  * 表示されたページのParameters欄のteams_endpointに、通知したいTeamsのチャネルに設定したZabbix WebhookコネクタのWebhook URLを設定し、[Update]ボタンを押す
* 動作確認
  * teams_endpointを設定したMS Teams欄の右端にある[Test]リンクを選択する
  * event_source欄に1を入力し、[Test]ボタンを押す
  * Teamsの当該チャネルにZabbix Webhookから下記メッセージが投稿されることを確認する
    ```
    {ALERT.SUBJECT}
    {ALERT.MESSAGE}
    ```

