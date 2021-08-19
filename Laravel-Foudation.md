## 5つのDirectoryとファイルを頭に入れておく

・`/.env`：環境設定やDatabase設定を行うファイル \
・`/config/app.php`：アプリケーション基本設定 \
・`/routes/web.php`：Route定義を行う \
・`/resources/views/...`：ViewやHTMLなどの表示要素を設定する \
・`/app/Http/Controllers/...`：Controll, Modelを設定する


**LaravelはModel間でRelationを作成する**

## MVCの考え方
**Model：`/app/`内に作成**
Webシステムのデータを扱う本体部分。Webシステムの中でデータ連携処理などの役割はココ。
データベースから必要な情報の抽出、登録、更新、削除などが主なタスク

**View：`resource/views/`内に作成**
表示させることを担当。Controller、Modelの実行結果をViewが受け取る。Viewが受け取ったデータを元に、htmlを生成して、browserに表示させるhtmlを出力。

**Controller：`/app/Http/Controllers/`内に作成**
ModelとViewをControllするのがController。RequestされたURLやフォームの入力値にしたがって処理を行う。