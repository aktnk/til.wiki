## 実現したいこと

Plubable の USB-C ネットワークアダプター TE1000 を Ubuntu 24.04LTS Serverで使えるようにする

## 手順

1. UbuntuマシンにUSB-Cネットワークアダプターを接続する
1. `lshw`コマンドでシステムに認識されていることを確認する
   ```
   # lshw -c network -businfo
   Bus info          Device           Class         Description
   ============================================================
   pci@0000:02:00.0  wlp2s0           network       Wireless 8260
   usb@2:4           enx8c********93  network       Ethernet interface  ←　このようにUSBのEthernet interfaceが認識されていればOK
                        ~~~~~~~~~~~~MACアドレス
   #
   ```
1. DHCPサーバからIPv4アドレスを取得するよう`netplan`コマンドを実行する
   ```
   # netplan set --origin-hinto (yamlファイル名) ethernet.enx(MACアドレス).dhcp4=true
   ```
1. `ip`コマンドでMACアドレスが間違っていないか確認する
   ```
   # ip a
   <省略>
   3: enx8cae4ce1ca93: <>BROADCAST,MULTICAST> mtu 150 qdisc noop state DOWN group default qlen 1000
       link/ether 8c:**:**:**:**:93 brd ff:ff:ff:ff:ff:ff
                  ~~~~~~~~~~~~~~~~~(MACアドレス:区切り)
   ```
1. 有線LANケーブルを接続する
1. `netplan apply`コマンドで有効化する
   ```
   # netplan apply
   ```
1. `ip`コマンドでIPアドレスが割り振られたか確認する
   ```
   # ip a
   <省略>
   3: enx8cae4ce1ca93: <>BROADCAST,MULTICAST> mtu 150 qdisc noop state DOWN group default qlen 1000
       link/ether 8c:**:**:**:**:93 brd ff:ff:ff:ff:ff:ff
       inet (IPアドレス)/24 metric 100 brd ***.***.***.255 scope global dynamic enx(MACアドレス) ←IPアドレスが表示されていればOK
          valid_lft 86390sec preferred_lft 86391sec
       inet6 **********************************
          valid_lft forever *****************
   ```