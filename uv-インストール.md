# Windows PowerShell 環境にuvをインストール

## 前提条件

* インストール環境: Windows 11 PowerShell
   ```
   > $PSVersionTable
   
   Name                           Value
   ----                           -----
   PSVersion                      5.1.26100.4652
   PSEdition                      Desktop
   PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}
   BuildVersion                   10.0.26100.4652
   CLRVersion                     4.0.30319.42000
   WSManStackVersion              3.0
   PSRemotingProtocolVersion      2.3
   SerializationVersion           1.1.0.1
   ```

## インストール方法

* Windowsのターミナルを開く
* [uvのドキュメント](https://docs.astral.sh/uv/getting-started/installation/)を参考にインストールする
   ```
   > powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   Downloading uv 0.8.4 (x86_64-pc-windows-msvc)
   Installing to C:\Users\ak2tn\.local\bin
     uv.exe
     uvx.exe
     uvw.exe
   everything's installed!
   > uv --version
   uv 0.8.4 (e176e1714 2025-07-30)
   >
   ```