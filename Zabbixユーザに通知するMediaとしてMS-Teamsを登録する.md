### 前提条件
* Media typesにMS TeamsのチャネルにZabbix WebhookもしくはIncoming WebhookのコネクタのURLを設定していること
* ブラウザからZabbix ServerにSuper admin roleの権限をもつユーザでサインインしていること

### 設定手順
* Administration > UsersからMS Teamsへの通知を実施させるユーザを選択し、Mediaタブを開く
* Addリンクを選択し、開いたウインドウにて下記項目を入力し、[Add]ボタンを押す
  * Type:(設定済みのMedia typeを選ぶ)
  * Send to:(通知先がわかるように名前を付ける)
  * When activa:1-7,00:00-24:00（デフォルトのまま）
* [Update]のボタンを押す