# 画面UI
* このサンプルコードでは、ボタンやテキストボックスなど基本的な画面UIの使い方を紹介する
* 画面レイアウトを思い通りに自由に構成できるようになることを目指す

#### 確認すべきファイル
* manifests/AndroidManifest.xml
    * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_ui/MainActivity.java
    * ロジック
* res/layout/activity_main.xml
    * 画面レイアウト
* res/menu/menu_main.xml
    * メニューの内容
* res/values/strings.xml
    * 文字列の定義
* res/values/styles.xml
    * 基本的な色設定

## Activityのライフサイクル
* Activityとは、ざっくり言うとアプリの1つの画面に対応するロジックが記載されたもの
* 通常はActivityクラスを継承（extends）して用いる

```
public class MainActivity extends Activity {
```

* ユーザとアプリの接点として機能すべく、さまざまなイベントやメソッドが定義されている
    * onCreate：Activityの開始時に呼ばれるメソッド
    * onKeyDown：物理ボタンが押下された時に呼ばれるメソッド
    * setContentView：画面レイアウトを指定して読み込むメソッド

* Activityが開始して終了するまでの流れは、以下のような状態機械で定義されている
    * 各状態に遷移した時にイベントを受け取ることができる
<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/life-cycle.png" width="662px">

##### 起動時
* onCreate
    * Activityのインスタンスが生成されたタイミング
    * 初期化の処理をここに記述する
* onStart
    * 当該画面が見える状態になったタイミング
* onResume
    * Activityがユーザからの入力を受け付け始める直前のタイミング

##### 終了時
* onPause
    * 当該画面が一部でも見えなくなったタイミング（通知バーを開くなど）
* onStop
    * 当該画面が完全に見えなくなったタイミング（電話の着信画面に遷移した時など）
    * このイベントは受け取れない場合があるので注意
* onDestory
    * Activityがメモリ上で破棄される直前のタイミング
    * このイベントは受け取れない場合があるので注意


## Viewのidについて
* レイアウト(xml)上で定義したViewを、ロジック(Java)側から参照するための識別子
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


## メニュー
* 画面上部のActionBarに配置されるボタン
* ActionBarに常時表示するか、右端のメニュー内に配置するか、をボタン毎に指定できる
* Androidの標準的なUIの1つで、Android 4.0で導入された
    * それ以前の端末にはメニューキーが存在し、デザインも異なっていた（左：Android 5.0、右：Android 2.3）

<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/menu.png" width="200px">
<img src="https://raw.github.com/wiki/rironriron/UTdroid_UI/menu_old.png" width="200px">

* どんなアイコン素材が用意されているか知りたい時は、[このサイト](http://androiddrawables.com/Menu.html)が役立つ


## Permission
* ユーザに重大な影響を及ぼしうる機能を利用する際にはPermissionが必要となる
    * AndroidManifest.xml内に宣言する
```
    <!-- バイブレータを使用するためのパーミッション宣言 -->
    <uses-permission android:name="android.permission.VIBRATE" />
```
* アプリが要求するPermissionは、Google Playからアプリをインストールする際に一覧表示される
    * Android 6.0以降では、その機能を利用しようとした時に確認ダイアログが表示される
    * このダイアログを出す手続きは、アプリ開発者が明示的に行う必要がある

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

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)