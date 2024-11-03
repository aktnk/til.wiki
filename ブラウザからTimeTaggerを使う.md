* TimeTaggerサーバに入力することで、今実施するタスクの時間を記録することができる
* ここではWebブラウザを使い入力する手順を紹介する

## default userでLoginする

1. ブラウザ（ここではFirefoxを使用）を起動し、TimeTaggerサーバのURL（ここでは "localhost:8080/"）にアクセスし、[App]ボタンを押す
   ![start](https://github.com/user-attachments/assets/4cccf3f4-9c55-4013-b0ea-cb5e7d361d5d)
1. [Login]ボタンを押す
   ![app_clicked](https://github.com/user-attachments/assets/15e4977b-871d-40ce-bd2c-c8bde383e74a)
1. [Login as default user(on localhost)]ボタンを押す
   ![login_clicked](https://github.com/user-attachments/assets/aa995835-5f94-42c9-8d93-166da53e0c0c)
1. ログインすると下記画面が表示される
   （注）通常最初にログインした場合、データは入力されていないので、何も表示されません。
   ![defaultuser_loginned](https://github.com/user-attachments/assets/f8138222-d5ce-44ab-a8c6-8a271a48a25f)

## タスクの実行を記録する

1. [Record]ボタンを押す
   ![defaultuser_loginned](https://github.com/user-attachments/assets/f8138222-d5ce-44ab-a8c6-8a271a48a25f)
1. Start record画面が表示されるので、[ペン]アイコンを押す
   ![record_clicked](https://github.com/user-attachments/assets/327a6015-3dff-44df-a836-33fd0c6f9223)
1. Tag presets画面が表示されるので、タスクの分類として幾つかTagを入力する
   ![pen_clicked](https://github.com/user-attachments/assets/41ad9753-e012-4457-a890-012d52265933)
1. 入力したら[Check&Save]ボタンを押し、[×]で閉じる
   ![check_save_clicked](https://github.com/user-attachments/assets/9b498d22-8a30-4a5c-b033-814c00317c30)
1. Start record画面が表示されるので、[Presets]ボタンを押し、先ほど定義したタグを選択する
   ![presets_select](https://github.com/user-attachments/assets/75fd2316-8846-44f1-94df-56fd047d1d11)
1. タスクの状況に応じて、下記のいずれかの方法でタスクを記録する
   * 今から開始するタスクはTime欄の[Start now]を選択し、[Start]ボタンを押す
      ![now_starting](https://github.com/user-attachments/assets/84890248-610f-45c8-8510-2ace28d781bc)
   * 既に開始しているタスクはTime欄の[Started earlier]を選択し、開始した日付と時刻を入力し、[Start]ボタンを押す
      ![already_started](https://github.com/user-attachments/assets/fe0101c9-8311-45e8-851c-cbe8d4c938cf)
   * 既に完了しているタスクはTime欄の[Already done]を選択し、開始した日時、終了した日時を入力し、[Create]ボタンを押す
      ![already_done](https://github.com/user-attachments/assets/81d0e514-2c00-4c45-96f0-1160fecc6022)

## 入力したタスクを表示・出力（CSVファイル、PDFファイル）する

1. Login後の画面で、[^]ボタンを押すと、前日の入力結果が表示される（[v]ボタンを押すと、1日後の入力結果が表示される）
   ![previous_day_clicked](https://github.com/user-attachments/assets/2def5fb4-ae62-42e1-808f-458747b581e9)
1. Login後の画面で、[カレンダー]アイコンを押すと、カレンダー選択ウィンドウがポップアップするので、いずれかを選択・入力し、[Done]ボタンを押すと選択に応じた日付・期間で入力結果が表示される
   ![period_entered](https://github.com/user-attachments/assets/02a0c0f8-c272-4954-9066-fbf20031cb0e)
   * 開始日・終了日を入力した場合
      ![period_entered_main](https://github.com/user-attachments/assets/477a6fab-2a13-4e74-bad2-5a393fe1a477)
1. Login後の画面で、[拡大]アイコンをクリックすると、時間間隔を広げて入力結果が表示される
   ![plus_icon_clicked](https://github.com/user-attachments/assets/17716a2c-1e57-41fd-a82d-c586004a1c36)
1. Login後の画面で、[縮小]アイコンをクリックすると、時間間隔を狭めて入力結果が表示される
   ![minus_icon_clicked](https://github.com/user-attachments/assets/092ba5d7-1b43-47ec-ad24-ee7cd6f48cec)
1. Login後の画面で、[Report]ボタンを押すと、Reportのポップアップウィンドウが表示される（表示方法はGrouping。Group by period等設定可能）
   ![report_clicked](https://github.com/user-attachments/assets/5bc3f473-0f46-42d2-85ba-eec0b51faa95)
1. Report画面で[Save CSV]ボタンを押すと、入力結果がCSVファイルとして保存される
   ![CSVファイルをExcelで開いた結果](https://github.com/user-attachments/assets/b6d366d3-1081-4fe7-bd5e-ea13d7b92968)
1. Report画面で[Save PDF]ボタンを押すと、入力結果がPDFファイルとして保存される
   ![PDFファイルイメージ](https://github.com/user-attachments/assets/e337441d-d0e2-4d2d-bfa8-56f4193ca2da)

## Logoutする

1. 左上のハンバーガーアイコンをクリックすると、メニューが表示されるので、[Logout]を選択するとLogoutできる
  ![menu_clicked](https://github.com/user-attachments/assets/8bb1d6c4-3313-4ccb-9980-28fc02899b30)

## default user以外でログインする

1. ブラウザのURLに "localhost:8080/timetagger/cred" と入力すると、Generate credentialsのページが表示される
   ![cred_entered](https://github.com/user-attachments/assets/aa88c219-3ca7-48b3-9ed5-c840f3c338eb)
1. テキストボックスにユーザ名、パスワードを入力すると、BCryptハッシュ値が計算され資格情報として表示される
   ![user_pass_entered](https://github.com/user-attachments/assets/e162ab11-1360-4dd7-a60e-adcc934bdbeb)
1. TimeTaggerサーバを起動環境・方法により、上記で表示された資格情報（ユーザ名:パスワードのBCryptハッシュ値）のいずれかを使い、TimeTaggerサーバを起動する
   * Ubuntuに設定したPythonコマンドでTimeTaggerサーバを起動する場合、2つ目のDollar signs escaped with backslash, for Unix shell用の文字列を`--credensials`オプションとして与えて起動する
      ```
      (venv310) $ python -m timetagger --bind=0.0.0.0:8080 --credentials=user1:\$2a\$08\$XWPHsJp2HjhI7eeX7332zuAV8wTkpZmylKyltMwTf54hyGZgq4zOu &
      ```
   * `docker-compose.yml`に視覚情報を記載し、`docker compose`コマンドでTimeTaggerサーバを起動する場合、3つ目のDouble dollar signs, for docker-compose scrip用の文字列を環境変数'TIMETAGGER_CREDENTIALS'として与えて起動する
      ```
      services:
        timetagger:
          image: ghcr.io/almarklein/timetagger80
          ports:
            - "8080:80"
          volumes:
            - ./_timetagger:/root/_timetagger
          environment:
            - TIMETAGGER_BIND=0.0.0.0:8080
            - TIMETAGGER_DATADIR=/root/_timetagger
            - TIMETAGGER_LOG_LEVEL=info
            - TIMETAGGER_CREDENTIALS=user1:$$2a$$08$$XWPHsJp2HjhI7eeX7332zuAV8wTkpZmylKyltMwTf54hyGZgq4zOu # ここを3つ目の資格情報文字列を指定する
      ```
1. ブラウザで"localhost:8080/"にアクセスし、Loginのユーザ名・パスワードに先に設定したユーザ名・パスワードを入力し、[Submit]ボタンを押せば新しいユーザでログインできる
   ![new_user](https://github.com/user-attachments/assets/6b39447c-c249-41b9-b77c-147dd5eb2509)

   