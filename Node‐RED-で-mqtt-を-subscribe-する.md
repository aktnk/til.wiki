## 実現したいこと

* Node-RED の mqtt で送信される topic を subscribe する

### 前提条件

* 下記コンテナをUbuntu 22.04 LTS上にて立ち上げている
   * Node-REDは[Docker Hubのnodered/node-red:3.1.15](https://hub.docker.com/r/nodered/node-red)
   * MQTT Brokerは[Docker Hubのeclipse-mosquitto:2.0-20-openssl](https://hub.docker.com/_/eclipse-mosquitto)

### 方法

1. [mqtt in]ノードの[接続]タブに立ち上げているmqtt brokerを指定
   * 名前:mqtt-container（例）
   * サーバ:コンテナ名(例：mqtt)

   ![image](https://github.com/user-attachments/assets/87dcb408-6a5e-4a17-a666-257754971a35)
1. [mqtt in]ノードの[ユーザ]タブにmqtt brokerに設定したユーザ名・パスワードを指定し[更新]ボタンを押す
   * ユーザ名：mosquitto_passwdにて設定したユーザ名
   * パスワード：　同 パスワード

   ![image](https://github.com/user-attachments/assets/a05c09d1-72a0-48de-9145-f1bf36af8f8d)
1. [mqtt in]ノードのプロパティにtopic,QoS等を指定し[完了]ボタンを押す
   * トピック:mqttでpublishする際のトピック(例：test/sensors)
   * QoS：mqttでpublishする際のQoS(0,1,2のいずれか)
   * 名前：[mqtt in]ノードに表示される名前（例：mqtt sub sensors）

   ![image](https://github.com/user-attachments/assets/321e3d34-99c9-4b79-ba25-4a12fbfe4ac0)
1. 動作確認
　 * 動作確認用に[debug]ノートを設置し、上で設置した[mqtt in]ノードと接続し、[デプロイ]ボタンを押す
   ![image](https://github.com/user-attachments/assets/18569fcb-f9b8-4a9b-9fc8-03eb7aa5c464)
   * `mosquitto_pub`コマンドを使い、メッセージを送信、Node-REDのデバックメッセージタブで送信したメッセージが表示されることを確認する
     ```
     $  mosquitto_pub -d -h 192.168.0.90 -u (ユーザ名) -P (パスワード) -t test/sensors -m "{\"t\":1.0,\"h\":2.0}" -q 2
     ```
     ![image](https://github.com/user-attachments/assets/6add8600-4410-4266-979b-76c4c6dea2ea)
