Linux OS のディストリビューション、バージョン、アーキテクチャを確認する方法として 4つの方法がある
### 実行環境
Windows 11 Professional上で稼働している WSL2 にインストールした Ubuntu 20.04 LTS

### 4つの確認方法 
1. `uname -a`の実行結果
   ```
   $ uname -a
   Linux GBA5X1 5.15.146.1-microsoft-standard-WSL2 #1 SMP Thu Jan 11 04:09:03 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
   ```
1. `lsb_release -a`の実行結果
   ```
   $ lsb_release -a
   No LSB modules are available.
   Distributor ID: Ubuntu
   Description:    Ubuntu 20.04.6 LTS
   Release:        20.04
   Codename:       focal
   ```
1. `hostnamectl`の実行結果
   ```
   $ hostnamectl
      Static hostname: GBA5X1
            Icon name: computer-container
              Chassis: container
           Machine ID: bcf363992c7a3b612565477462f762f5
              Boot ID: 2f6cad9fa8e64aa78732d0ee552ec645
       Virtualization: wsl
     Operating System: Ubuntu 20.04.6 LTS
               Kernel: Linux 5.15.146.1-microsoft-standard-WSL2
         Architecture: x86-64
   ```
1. `cat /etc/os-release`の実行結果
   ```
   $ cat /etc/os-release
   NAME="Ubuntu"
   VERSION="20.04.6 LTS (Focal Fossa)"
   ID=ubuntu
   ID_LIKE=debian
   PRETTY_NAME="Ubuntu 20.04.6 LTS"
   VERSION_ID="20.04"
   HOME_URL="https://www.ubuntu.com/"
   SUPPORT_URL="https://help.ubuntu.com/"
   BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
   PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
   VERSION_CODENAME=focal
   UBUNTU_CODENAME=focal
   ```
