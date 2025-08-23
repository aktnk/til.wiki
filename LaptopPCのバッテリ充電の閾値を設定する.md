## 実現したいこと

Ubuntu 24.04LTS Serverが稼働しているLaptopPCのバッテリーをフル充電しないようにする

## 手順

1. `tlp`コマンドをインストールしてなければ、インストールする
   ```
   # tlp
   Command 'tlp' not found, but can be installed with:
   apt install tlp
   # apt update
   # apt install tlp
   Reading package lists... Done
   Building dependency tree... Done
   Reading state information... Done
   The following additional packages will be installed:
     dns-root-data dnsmasq-base iw libbluetooth3 libndp0 libnm0 libteamdctl0 network-manager network-manager-pptp ppp
     pptp-linux rfkill tlp-rdw
   Suggested packages:
     avahi-autoipd libteam-utils tp-smapi-dkms smartmontools linux-tools-generic | linux-tools
   The following NEW packages will be installed:
     Need to get 3,961 kB of archives.
   After this operation, 13.1 MB of additional disk space will be used.
   Do you want to continue? [Y/n] Y
   Get:1 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 dns-root-data all 2024071801~ubuntu0.24.04.1 [5,918 B]
   Get:2 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 dnsmasq-base amd64 2.90-2ubuntu0.1 [376 kB]
   <省略>
   No services need to be restarted.
   No containers need to be restarted.
   No user sessions are running outdated binaries.
   No VM guests are running outdated hypervisor (qemu) binaries on this host.
   ```
1. tlpサービスの状態を確認する
   ```
   # systemctl status tlp
   ○ tlp.service - TLP system startup/shutdown
        Loaded: loaded (/usr/lib/systemd/system/tlp.service; enabled; preset: enabled)
        Active: inactive (dead)
          Docs: https://linrunner.de/tlp
   ```
1. `/etc/tlp.conf`を編集し、START_CHARGE_TRESH_BAT0,STOP_CHARGE_THRESH_BAT0を設定する
   ```
   # Battery charge level below which charging will begin.
   START_CHARGE_THRESH_BAT0=35 ←　コメントアウトされているので、#を削除し、数値を指定する
   # Battery charge level above which charging will stop.
   STOP_CHARGE_THRESH_BAT0=80 ←　コメントアウトされているので、#を削除し、数値を指定する
   ```
1. tlpサービスを開始し、状態を確認する
   ```
   # systemctl start tlp
   # systemctl status tlp
   ● tlp.service - TLP system startup/shutdown
        Loaded: loaded (/usr/lib/systemd/system/tlp.service; enabled; preset: enabled)
        Active: active (exited) since Sun 2025-08-24 02:32:46 JST; 1s ago
          Docs: https://linrunner.de/tlp
       Process: 632092 ExecStart=/usr/sbin/tlp init start (code=exited, status=0/SUCCESS)
      Main PID: 632092 (code=exited, status=0/SUCCESS)
           CPU: 200ms
   
   Aug 24 02:32:45 systemd[1]: Starting tlp.service - TLP system startup/shutdown...
   Aug 24 02:32:46 tlp[632092]: Applying power save settings...done.
   Aug 24 02:32:46 tlp[632092]: Setting battery charge thresholds...done.
   Aug 24 02:32:46 systemd[1]: Finished tlp.service - TLP system startup/shutdown.
   ```
1. バッテリーの状態を確認する
   ```
   # tlp-stat -b
   --- TLP 1.6.1 --------------------------------------------
   
   +++ Battery Care
   Plugin: asus
   Supported features: charge threshold
   Driver usage:
   * natacpi (asus_wmi) = active (charge threshold)
   Parameter value range:
   * STOP_CHARGE_THRESH_BAT0/1: 0(off)..100(default)

   +++ Battery Status: BAT0
   /sys/class/power_supply/BAT0/manufacturer                   = ASUSTeK
   /sys/class/power_supply/BAT0/model_name                     = ASUS Battery
   /sys/class/power_supply/BAT0/cycle_count                    =    296
   /sys/class/power_supply/BAT0/energy_full_design             =  50117 [mWh]
   /sys/class/power_supply/BAT0/energy_full                    =  35177 [mWh]
   /sys/class/power_supply/BAT0/energy_now                     =  27802 [mWh]
   /sys/class/power_supply/BAT0/power_now                      =      0 [mW]
   /sys/class/power_supply/BAT0/status                         = Not charging ←　設定した閾値により充電中かどうかが変わる
   
   Charge                                                      =   79.0 [%] ←　今回、充電容量が35%をきらない充電を開始しない
   Capacity                                                    =   70.2 [%]
   
   #
   ```
