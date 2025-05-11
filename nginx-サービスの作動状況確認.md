## 前提条件

* OS : Ubuntu 24.04 LTS
* インストール： nginxをaptコマンドによりインストール `sudo apt install nginx`

## 方法

* `sudo service nginx status`を実行して確認する
  ```
  $ sudo service nginx status
  ● nginx.service - A high performance web server and a reverse proxy server
       Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
       Active: active (running) since Sun 2025-05-11 21:19:03 JST; 39min ago
         Docs: man:nginx(8)
     Main PID: 1388 (nginx)
        Tasks: 2 (limit: 4607)
       Memory: 2.2M (peak: 8.3M swap: 1.9M swap peak: 2.0M)
          CPU: 204ms
       CGroup: /system.slice/nginx.service
               ├─1388 "nginx: master process /usr/sbin/nginx -g daemon on; master_process>
               └─1392 "nginx: worker process"
  
   5月 11 21:19:03 systemd[1]: Starting nginx.service - A high performanc>
   5月 11 21:19:03 systemd[1]: Started nginx.service - A high performance>
  $
  ```