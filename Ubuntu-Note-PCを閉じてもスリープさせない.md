Note PCにインストールしたUbuntu Server 24.04 LTS　に SSH でログイン中、当該Note PCを閉じると入力を受け付けなくなってしまいます。
スリープしている可能性があるので、スリープさせないように設定します。
* `/etc/systemd/logind.conf`を開き、`HandleLidSwitch`について記載している行を探し、`HandleLidSwitch=ignore`と変更します。
   ```
   HandleLigSwitch=ignore
   ```
* そして、`systemd-logind`サービスを再起動します
   ```
   $ sudo systemctl restart systemd-logind.service
   ```
