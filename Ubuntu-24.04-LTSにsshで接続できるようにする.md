## 実現したいこと

* Ubuntu 24.04 LTSのマシンにssh接続できるようにする

## 実現手順

1. openssh-serverのインストール
   ```
   $ sudo apt install openssh-server
   パッケージリストを読み込んでいます... 完了
   依存関係ツリーを作成しています... 完了        
   状態情報を読み取っています... 完了        
   以下のパッケージが自動でインストールされましたが、もう必要とされていません:
     libgl1-amber-dri libglapi-amber linux-headers-6.11.0-21-generic
     linux-hwe-6.11-headers-6.11.0-21 linux-hwe-6.11-tools-6.11.0-21
     linux-image-6.11.0-21-generic linux-modules-6.11.0-21-generic
     linux-modules-extra-6.11.0-21-generic linux-tools-6.11.0-21-generic
   これを削除するには 'sudo apt autoremove' を利用してください。
   以下の追加パッケージがインストールされます:
     ncurses-term openssh-sftp-server ssh-import-id
   提案パッケージ:
     molly-guard monkeysphere ssh-askpass
   以下のパッケージが新たにインストールされます:
     ncurses-term openssh-server openssh-sftp-server ssh-import-id
   アップグレード: 0 個、新規インストール: 4 個、削除: 0 個、保留: 0 個。
   832 kB のアーカイブを取得する必要があります。
   この操作後に追加で 6,743 kB のディスク容量が消費されます。
   続行しますか? [Y/n] y
   取得:1 http://jp.archive.ubuntu.com/ubuntu noble-updates/main amd64 openssh-sftp-server amd64 1:9.6p1-3ubuntu13.13 [37.1 kB]
   <省略>
   ufw (0.36.2-6) のトリガを処理しています ...
   ```
1. sshサービスの有効化と起動
   ```
   $ sudo systemctl enable ssh
   Synchronizing state of ssh.service with SysV service script with /lib/systemd/systemd-sysv-install.
   Executing: /lib/systemd/systemd-sysv-install enable ssh
   $ sudo systemctl start ssh
   ```
1. sshサービスの起動確認
   ```
   $ sudo systemctl status ssh
   ● ssh.service - OpenBSD Secure Shell server
        Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: e>
        Active: active (running) since Sat 2025-08-09 01:04:09 JST; 29s ago
          Docs: man:sshd(8)
                man:sshd_config(5)
      Main PID: 4952 (sshd)
         Tasks: 1 (limit: 2265)
        Memory: 1.7M
           CPU: 18ms
        CGroup: /system.slice/ssh.service
                └─4952 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
   
    8月 09 01:04:09 ubunt-dt-22lts systemd[1]: Starting OpenBSD Secure Shell serve>
    8月 09 01:04:09 ubunt-dt-22lts sshd[4952]: Server listening on 0.0.0.0 port 22.
    8月 09 01:04:09 ubunt-dt-22lts sshd[4952]: Server listening on :: port 22.
    8月 09 01:04:09 ubunt-dt-22lts systemd[1]: Started OpenBSD Secure Shell server.
   $
   ```
1. firewallの有効化とssh接続ポートの許可
   ```
   $ sudo ufw status
   状態: 非アクティブ
   $ sudo ufw enable
   ファイアウォールはアクティブかつシステムの起動時に有効化されます。
   $ sudo ufw default deny
   デフォルトの incoming ポリシーは 'deny' に変更しました
   (適用したい内容に基づいて必ずルールを更新してください)
   $ sudo ufw allow ssh
   ルールをアップデートしました
   ルールをアップデートしました(v6)
   $ sudo ufw status
   状態: アクティブ
   
   To                         Action      From
   --                         ------      ----
   22/tcp                     ALLOW       Anywhere                  
   22/tcp (v6)                ALLOW       Anywhere (v6)             
   
   ```

1. 他のホストから `ssh (ユーザ名)@(ホスト名もしくはIPアドレス)` でアクセスする
