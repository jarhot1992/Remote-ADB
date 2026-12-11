<a id="tutorial-usb-debugging"></a>

# Android で USB デバッグを有効にする

Android スマートフォンでビルド番号と開発者向けオプションを探し、USB デバッグを有効にしてパソコンからの接続を許可します。画面全体のスクリーンショットと、未承認・パソコンに認識されない場合の対処手順を掲載しています。

[README](../../../README.md) · [ヘルプ](README.md) · [よくある質問](FAQ.md) · [ガイド](tutorials.md) · [Languages](../README.md)

## ガイドの目次

- [始める前に](#preparation-title)
- [開発者向けオプションを有効にする](#enable-developer-options)
- [USB デバッグを有効にする](#turn-on-usb-debugging)
- [パソコンに接続してデバッグを許可する](#authorize-computer)
- [USB 接続を確認する](#connection-check)
- [USB デバッグの問題を解決する](#troubleshoot-usb-debugging)

パソコンから ADB コマンドを実行するには、Android スマートフォンの USB デバッグを有効にし、そのパソコンからの接続を許可します。

<a id="preparation-title"></a>

## 始める前に

- データ転送に対応した USB ケーブル。
- Android スマートフォンと、信頼できるパソコン。

<a id="enable-developer-options"></a>

## 開発者向けオプションを有効にする

1. **設定 → デバイス情報**で**ビルド番号（Build number）**を探します。Samsung Galaxy では通常、**端末情報 → ソフトウェア情報 → ビルド番号**を開きます。見つからない場合は設定で**ビルド番号**を検索してください。

   ![デバイス情報の下部にあるビルド番号（Build number）。](../assets/tutorials/t2.webp)

   デバイス情報の下部にあるビルド番号（Build number）。

2. **ビルド番号**を 7 回タップします。求められたら画面ロックの PIN やパスワードを入力し、開発者になったと表示されたら設定に戻ります。


- ほかの機種のビルド番号の場所は、[Android の開発者向けオプションの説明](https://developer.android.com/studio/debug/dev-options)で確認できます。

<a id="turn-on-usb-debugging"></a>

## USB デバッグを有効にする

1. 設定に戻り、**開発者向けオプション（Developer options）**を開きます。通常は**システム**にあります。設定で直接検索することもできます。

   ![システム設定から開発者向けオプション（Developer options）を開きます。](../assets/tutorials/t3.webp)

   システム設定から開発者向けオプション（Developer options）を開きます。

2. 下にスクロールし、**デバッグ**の**USB デバッグ（USB debugging**）をオンにします。確認画面が出たら **OK** をタップします。

   ![開発者向けオプションで USB デバッグ（USB debugging）が有効になっています。](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   開発者向けオプションで USB デバッグ（USB debugging）が有効になっています。


<a id="authorize-computer"></a>

## パソコンに接続してデバッグを許可する

1. スマートフォンのロックを解除し、データ転送用 USB ケーブルでパソコンに接続します。パソコンで **Open Wireless Debugging** を開きます。ADB をインストール済みなら、ターミナルで `adb devices` を実行しても構いません。

2. スマートフォンに **USB デバッグを許可しますか？** と表示されたら、接続したパソコンであることを確認して**許可**をタップします。確認画面にはパソコンの RSA フィンガープリントが表示されます。


<a id="connection-check"></a>

## USB 接続を確認する

1. Open Wireless Debugging の **USB devices（USB デバイス**）一覧でスマートフォンを探します。**Ready（準備完了**）と表示されれば USB 接続は正常です。続けて[パソコンから固定ポート 5555 を開く](open-wireless-debugging.md#run-tool)ことができます。

2. Android Platform Tools をインストール済みのパソコンでは、`adb devices` を実行できます。コマンドが見つからない場合は、Platform Tools フォルダーでターミナルを開きます。Windows PowerShell は `.\adb.exe devices`、macOS や Linux は `./adb devices` を使います。スマートフォンのシリアル番号の横に `device` と表示されれば接続済みです。[Android 公式 ADB ドキュメント](https://developer.android.com/tools/adb)で、デバイス一覧の各状態の意味を確認できます。


<a id="troubleshoot-usb-debugging"></a>

## USB デバッグの問題を解決する


- **スイッチがない、グレーになっている場合：** 開発者向けオプションが有効か確認し、[メーカーや OS ごとの設定](device-debugging-restrictions.md#device-brands)を調べてください。
- **許可画面が出ない場合：** ロックを解除し、パソコンのアプリを開いてケーブルを接続し直します。**Ready** や `device` と表示される場合は、そのまま操作を続けられます。
- **ADB に `unauthorized` と表示される場合：** スマートフォンの許可画面で**許可**をタップします。未承認のままなら、開発者向けオプションの**USB デバッグの許可を取り消す**をタップします。すべてのパソコンの許可記録が消去されます。接続し直して、再び**許可**をタップしてください。
- **パソコンが認識しない場合：** 別のデータ転送用 USB ケーブルや、パソコンの別の USB ポートに直接接続して試します。認識されなければ [USB ドライバーとアクセス権限](open-wireless-debugging.md#computer-usb-problems)を確認してください。
