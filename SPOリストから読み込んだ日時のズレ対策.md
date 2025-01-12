## 現象

* PowerBIに読み込むデータソースとしてSPOリストを使用したレポートにおいて、SPOリストの日時のデータがズレてしまう
   * 例えば、3/9 AM8時のデータが、3/8のデータとして処理され、AM9時以降のデータは3/9のデータとして処理される
   ![image](https://github.com/user-attachments/assets/807955d6-d890-4a03-a759-6c67e7fbf8de)
   ![image](https://github.com/user-attachments/assets/8e8a99ce-aa57-44ae-aae7-6eef12d71dd0)

## 原因

* PowerBIに読み込まれた日時データはUTCとして扱われる

## 対策

* SPOリストの日時データがある場合、列を追加し文字列として保存
  ![image](https://github.com/user-attachments/assets/49f4ee04-5966-471f-92a3-e78c0b6bc9e1)

* PowerBI読み込んだ後に日時に変換する
  ![image](https://github.com/user-attachments/assets/c27443de-baab-4d1f-af66-ebb46b5e0217)
