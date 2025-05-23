## 改善したいこと

* `docker compose logs (コンテナ名)`でコンテナのログを表示できるが、リアルタイムで表示できない
* `docker compose up`では、起動した全コンテナのログが表示されてしまう

## 改善方法

* `docker compose logs -f (コンテナ名)`を実行する