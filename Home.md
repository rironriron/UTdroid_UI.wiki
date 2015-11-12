# 画面UI

#### 確認すべきファイル
* manifests/AndroidManifest.xml
* java/jp.ac.u_tokyo.t.utdroid_ui/MainActivity.java
* res/layout/activity_main.xml
* res/menu/menu_main.xml
* res/values/strings.xml

## Activityのライフサイクル

<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/life-cycle.png" width="662px">


## Viewのidについて
* レイアウト(xml)上で定義したViewを、ロジック(java)側から参照するための識別子
* アプリ内で一意な名前を付けることが望ましい
 * 実用上は、1つの画面内で重複が無ければ良い
* 明確な命名規則はないが、筆者は下記のようにすることが多い
 * editTextName（名前の入力欄）
 * radioButtonMale（男性を表すラジオボタン）
 * buttonSubmit（送信ボタン）
* ポイント
 * 表記はキャメルケース　→ Java側の変数名を同一の表記にできるため管理が楽
 * Viewのクラス名を含める　→ 変数名を見るだけでViewの種別が分かる
 * Viewが持つ役割を含める　→ 変数名を見るだけでViewの役割が分かる
 * 多少長くても気にしない　→ IDEの補完機能を活用する。変数名の省略は可読性を低下させるので避ける


## Permission
* ユーザに重大な影響を及ぼしうる機能を利用する際にはPermissionが必要となる
* アプリが要求するPermissionは、Google PLAYからアプリをインストールする際に一覧表示される
 * Android 6.0では、その機能を利用しようとした時に確認ダイアログが表示されるようになった

<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/permission.png" width="200px">

* [Android Developers](http://developer.android.com/intl/ja/reference/android/Manifest.permission.html)から利用頻度の高いものを抜粋しておく

|名称|説明|
|:----------|:----------|
|ACCESS_COARSE_LOCATION|大まかな位置情報の取得|
|ACCESS_FINE_LOCATION|詳細な位置情報の取得|
|ACCESS_NETWORK_STATE|ネットワーク接続状態の取得|
|CAMERA|カメラの利用|
|FLASHLIGHT|フラッシュライトの点灯|
|INTERNET|インターネット接続|
|READ_EXTERNAL_STORAGE|SDカードの読み込み|
|RECEIVE_BOOT_COMPLETED|OS起動完了の通知を受け取る|
|RECORD_AUDIO|マイクの利用|
|VIBRATE|バイブレータの利用|
|WAKE_LOCK|WakeLockの取得|
|WRITE_EXTERNAL_STORAGE|SDカードへの書き込み|


## メニュー
* 画面上部のActionBarに配置されるボタン
* ActionBarに常時表示するか、右端のメニュー内に配置するか、をボタン毎に指定できる
* Androidの標準的なUIの1つで、Android 4.0で導入された
 * それ以前の端末にはメニューキーが存在し、デザインも異なっていた（左：Android 5.0、右：Android 2.3）

<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/menu.png" width="240px">
<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/menu_old.png" width="240px">