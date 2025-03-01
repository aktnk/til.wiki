## 解決したいこと

* コンテナで起動しているNode-REDの管理者パスワードがわからないので、パスワードを変更したい

## 前提条件

* [mqtt-node_red-influxdb-grafana](https://github.com/aktnk/mqtt-node_red-influxdb-grafana)を使いNode-RED他のコンテナを起動
* Node-REDは [nodered/node-red](https://hub.docker.com/r/nodered/node-red):3.1.15 を利用
* ホスト環境OS：Ubuntu 22.04 LTS
* docker：Docker version 28.0.1, build 068a01e
* docker compose：Docker Compose version v2.33.1

## 手順

1. docker/docker composeを使い[nodered/node-red:3.1.15](https://hub.docker.com/layers/nodered/node-red/3.1.15/images/sha256-c669dbdc783a4a212f7b3d8ce34b429082f6b7dcc53ab07c012095b534f94259)、Node-REDを起動
1. 起動しているNode-REDコンテナに入り、`npx node-red admin hash-pw`を実行し新しいパスワードハッシュを生成する
   ```
   $ docker compose exec node-red sh
   ~ $ npx node-red admin hash-pw
   Password: (新しいパスワードを入力)
   $2********************************************************wm　←　表示されたパスワードハッシュ値をコピーする
   npm notice
   npm notice New major version of npm available! 8.19.4 -> 11.1.0
   npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.1.0
   npm notice Run npm install -g npm@11.1.0 to update!
   npm notice
   ~ $ 
   ```
1. `/data/settings.js`のAdmin用パスワードを更新する
   * `/data/settings.js`内のSecutiryセクションにあるadminAuthのpasswordを書き換え、保存する
   ```
    ~ $ nano /data/settings.js
       adminAuth: {
          type: "credentials",
          users: [{
              username: "admin",
              password: "$2********************************************************wm",
              permissions: "*"
          }]
       },
   ```
   * node-redコンテナから抜ける
   ```
   ~ $ exit
   exit
   $
   ```
1. noderedディレクトリを作成し、settings.jsをコンテナボリュームからコピーする
   ```
   $ mkdir nodered
   $ sudo chown -R 1000:1000 nodered
   $ cd nodered
   $ docker cp node-red:/data/settings.js .
   Successfully copied 25.1kB to /home/******/mqtt/nodered/.
   $ ls
   settings.js
   ```
1. compose.yamlを変更し、settings.jsを読み込ませる
   * コンテナの停止
   ```
   $ docker compose stop
   [+] Stopping 4/4
    ✔ Container influxdb2  Stopped                                                                                    0.3s
    ✔ Container mqtt       Stopped                                                                                    0.3s
    ✔ Container grafana    Stopped                                                                                    0.3s
    ✔ Container node-red   Stopped                                                                                    2.
   $ 
   ```
   * node-redサービスのvolumesにsettings.jsを追加する
   ```
     node-red:
       image: nodered/node-red:3.1.15
       container_name: node-red
       ports:
         - "1880:1880"
       restart: unless-stopped
       environment:
         - TZ=Asia/Tokyo
       volumes:
         - node_red_data:/data
         - $PWD/nodered/settings.js:/data/settings.js  （この行を追加）
   ```
   * コンテナを起動する
   ```
   $ docker compose up -d0
   [+] Running 4/4
    ✔ Container mqtt       Started                                                                                    0.5s
    ✔ Container grafana    Started                                                                                    0.5s
    ✔ Container node-red   Started                                                                                    0.5s
    ✔ Container influxdb2  Started                                                                                    0.5s
   $
   ```
## 参考

* [Docker Hub : Node-RED](https://hub.docker.com/r/nodered/node-red)
* [Node-RED : Running under Docker](https://nodered.org/docs/getting-started/docker#docker-stack--docker-compose)