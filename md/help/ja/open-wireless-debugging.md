<a id="tutorial-open-wireless-debugging"></a>

# パソコンでワイヤレスデバッグを有効にする（Android 5.0 以降）

ADB に対応した Android 5.0 以降のスマートフォンを USB データケーブルでパソコンに接続します。Open Wireless Debugging で固定ポート 5555 を開き、adb toolbox から接続する手順です。

[README](../../../README.md) · [ヘルプ](README.md) · [よくある質問](FAQ.md) · [ガイド](tutorials.md) · [Languages](../README.md)

## ガイドの目次

- [始める前に](#preparation-title)
- [アプリをダウンロードして展開する](#download)
- [スマートフォンで USB デバッグを有効にする](#prepare-phone)
- [パソコンでワイヤレスデバッグを有効にする](#run-tool)
- [adb toolbox で接続する](#connect-in-adb-toolbox)
  - [このスマートフォンに接続する](#connect-own-phone)
  - [別のスマートフォンに接続する](#connect-another-phone)
- [接続を確認する](#connection-check)
- [よくある問題](#common-problems)
  - [パソコンでアプリが開かない、スマートフォンが認識されない](#computer-usb-problems)
  - [ワイヤレスデバッグを有効にできない](#enable-problems)
  - [デバッグは有効だが接続できない、切断される](#connection-problems)
  - [特殊なデバイス](#device-debugging-restrictions)

スマートフォンを USB データケーブルでパソコンに接続し、Open Wireless Debugging で ADB ポート `5555` を開きます。ケーブルを抜いた後、adb toolbox から接続できます。Android 5.0 以降で、ADB に対応し、USB デバッグを有効にできるスマートフォンが必要です。

1. [パソコン用のバージョンを選び](#download)、Open Wireless Debugging をダウンロードして展開します。

   [GitHub から v1.0.6 をダウンロード](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub プロジェクトを見る](https://github.com/jarhot1992/adb-usb-to-wifi)

2. USB データケーブルでスマートフォンを接続し、[USB デバッグを有効にしてパソコンからの接続を許可](#prepare-phone)します。

3. **USB devices** の **Ready** 表示を確認し、対象を選んで **Enable wireless debugging** を押します。有効になったと表示されたらケーブルを抜きます。

4. adb toolbox で、ポート `5555` を使って[このスマートフォン](#connect-own-phone)か[別のスマートフォン](#connect-another-phone)に接続します。


adb toolbox には Android 7.0 以降が必要です。Android 5 または 6 のスマートフォンに接続する場合は、別のスマートフォンに adb toolbox をインストールし、[リモート接続の手順](#connect-another-phone)に従ってください。

<a id="preparation-title"></a>

## 始める前に

- パソコンと、データ転送に対応した USB ケーブルを用意します。
- スマートフォンのロックを解除したまま、USB デバッグの確認画面を操作できるようにします。

<a id="download"></a>

## アプリをダウンロードして展開する

1. Windows は x64、Mac はチップに合わせて Apple Silicon か Intel、Linux はプロセッサーに合わせて x64 か ARM64 を選びます。ZIP や .tar.xz の中身をすべて同じフォルダーに展開してください。


[GitHub から v1.0.6 をダウンロード](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub プロジェクトを見る](https://github.com/jarhot1992/adb-usb-to-wifi)

公式サイトから v1.0.6 をダウンロード

- [Windows x64 用をダウンロード](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Windows 10・11 の x64 パソコン用です。Windows 11 ARM64 では x64 互換モードでの実行を試してください。 · 17.0 MiB

  展開後に開くファイル： `Open Wireless Debugging.exe`

- [macOS (Apple Silicon) 用をダウンロード](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — macOS 12 以降の Apple Silicon 搭載 Mac 用です。 · 13.6 MiB

  展開後に開くファイル： `Open Wireless Debugging.app`

- [macOS (Intel) 用をダウンロード](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — macOS 12 以降の Intel 搭載 Mac 用です。 · 14.8 MiB

  展開後に開くファイル： `Open Wireless Debugging.app`

- [Linux x64 用をダウンロード](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Linux デスクトップ環境、GTK 3、USB デバイスへのアクセス権限が必要です。 · 10.5 MiB

  展開後に開くファイル： `open-wireless-debugging`

- [Linux ARM64 用をダウンロード](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Linux デスクトップ環境、GTK 3、USB デバイスへのアクセス権限が必要です。 · 9.2 MiB

  展開後に開くファイル： `open-wireless-debugging`

<a id="prepare-phone"></a>

## スマートフォンで USB デバッグを有効にする

1. **設定 → デバイス情報**で**ビルド番号（Build number）**を探します。Samsung Galaxy では通常、**端末情報 → ソフトウェア情報 → ビルド番号**を開きます。見つからない場合は設定で**ビルド番号**を検索してください。

   ![デバイス情報の下部にあるビルド番号（Build number）。](../assets/tutorials/t2.webp)

   デバイス情報の下部にあるビルド番号（Build number）。

2. **ビルド番号**を 7 回タップします。求められたら画面ロックの PIN やパスワードを入力し、開発者になったと表示されたら設定に戻ります。

3. 設定に戻り、**開発者向けオプション（Developer options）**を開きます。通常は**システム**にあります。設定で直接検索することもできます。

   ![システム設定から開発者向けオプション（Developer options）を開きます。](../assets/tutorials/t3.webp)

   システム設定から開発者向けオプション（Developer options）を開きます。

4. 下にスクロールし、**デバッグ**の**USB デバッグ（USB debugging**）をオンにします。確認画面が出たら **OK** をタップします。

   ![開発者向けオプションで USB デバッグ（USB debugging）が有効になっています。](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   開発者向けオプションで USB デバッグ（USB debugging）が有効になっています。

5. スマートフォンのロックを解除し、データ転送用 USB ケーブルでパソコンに接続します。展開したフォルダーから **Open Wireless Debugging** を起動します。

6. スマートフォンに **USB デバッグを許可しますか？** と表示されます。画面の RSA フィンガープリントを確認し、接続したパソコンからの要求なら**許可**をタップします。

   以前に許可したパソコンでは、確認画面が出ない場合があります。認識されない、引き続き許可を求められる場合は、[パソコンと USB の問題](#computer-usb-problems)を確認してください。


- 接続されない場合は、[USB の許可と接続状態](usb-debugging.md#connection-check)を確認してください。
- USB デバッグがない、グレーになっている場合は、[メーカーや OS 別の説明](device-debugging-restrictions.md#device-brands)を確認してください。

<a id="run-tool"></a>

## パソコンでワイヤレスデバッグを有効にする

1. 展開したフォルダーでアプリを起動します。Windows は `Open Wireless Debugging.exe`、macOS は `Open Wireless Debugging.app`、Linux は `open-wireless-debugging` を実行します。スマートフォン側の許可手順は、[USB デバッグを有効にしてパソコンからの接続を許可する](#prepare-phone)を確認してください。

   ![USB 接続を検出するまでは「Plug in your Android device」と表示されます。](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   USB 接続を検出するまでは「Plug in your Android device」と表示されます。

2. **USB devices（USB デバイス**）でスマートフォンを探します。**Ready（準備完了**）と表示されたら、そのスマートフォンのチェックボックスを選び、**Enable wireless debugging（ワイヤレスデバッグを有効にする**）を押します。複数台ある場合は、ワイヤレスデバッグを有効にするスマートフォンだけを選んでください。

   **Ready** にならない場合は、[パソコンと USB の問題](#computer-usb-problems)を確認してください。

   ![対象のチェックボックスを選び、右下の Enable wireless debugging を押します。](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   対象のチェックボックスを選び、右下の Enable wireless debugging を押します。

3. **Enabling**…と表示されている間はケーブルを抜かず、パソコンに成功と表示されるまで待ちます。

   ![「Enabling…」はワイヤレスデバッグを有効にしている状態です。](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   「Enabling…」はワイヤレスデバッグを有効にしている状態です。

4. 対象の横に緑色の **Wireless debugging is on** と表示されたらケーブルを抜きます。バージョンによっては **Wireless debugging enabled** と表示されます。

   adb toolbox で[このスマートフォン](#connect-own-phone)か[別のスマートフォン](#connect-another-phone)に接続します。

   ![緑色のメッセージの下に IP アドレスとポートが表示されます。](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   緑色のメッセージの下に IP アドレスとポートが表示されます。


<a id="connect-in-adb-toolbox"></a>

## adb toolbox で接続する


<a id="connect-own-phone"></a>

### このスマートフォンに接続する

1. 設定したスマートフォンで adb toolbox を開き、**デバイス → 新しいデバイスを追加 → ローカル接続**を選びます。

2. **汎用方式 → 続行**を選びます。**初心者ガイド**が出たら **OK** をタップし、ページの上部までスクロールします。**ペアリングコード（Pairing code**）をオフにします。

3. アドレスに `127.0.0.1`、接続ポートに `5555` を入力して**接続**をタップします。このスマートフォンへの接続に Wi-Fi は不要です。


<a id="connect-another-phone"></a>

### 別のスマートフォンに接続する

1. 両方のスマートフォンを同じ Wi-Fi に接続します。

2. パソコン用アプリで接続先のスマートフォンの IP アドレスを控えます。表示されなければ、そのスマートフォンの Wi-Fi 設定で IP アドレスを確認してください。

3. 操作するスマートフォンの adb toolbox で**デバイス → 新しいデバイスを追加 → リモート接続**を選びます。

4. **汎用方式 → 続行**を選びます。**初心者ガイド**が出たら **OK** をタップし、ページの上部までスクロールします。**ペアリングコード（Pairing code**）をオフにします。

5. **IP アドレスまたはドメイン（IP address or domain**）に先ほど控えた IP アドレス、**接続ポート（Connection port**）に `5555` を入力し、**接続（Connect**）をタップします。画像の `192.0.2.10:5555` は例なので、接続するスマートフォンの実際の IP アドレスを使ってください。

   ![別のスマートフォンの IP アドレスと、接続ポート 5555 を入力します。](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   別のスマートフォンの IP アドレスと、接続ポート 5555 を入力します。


<a id="connection-check"></a>

## 接続を確認する

1. adb toolbox の**デバイス**に戻り、スマートフォンが**接続済み**と表示されることを確認します。

2. スマートフォン名の右側の歯車アイコンから**このデバイスを選択**をタップし、**デバイスを選択しました**と表示されたらターミナルを開きます。

3. **ターミナル**を開き、**デバイス一覧**でこのデバイスの名前が表示されたターミナルカードをタップします。このデバイスのターミナルが開いている場合は、そのタブに切り替えます。`pwd` を入力して送信し、フォルダーのパスが表示されれば、そのデバイスのターミナルは応答しています。`/` だけが表示された場合も同じです。

   応答がない場合は、[ADB コマンドが動かないときの対処法](FAQ.md#faq-command-not-working)を確認してください。


<a id="common-problems"></a>

## よくある問題


<a id="computer-usb-problems"></a>

### パソコンでアプリが開かない、スマートフォンが認識されない

#### Mac でアプリの開発元を確認できないと表示される

1. 一度起動を試し、**システム設定 → プライバシーとセキュリティ**で**このまま開く**を押して許可します。会社や学校が管理する Mac は、管理者に確認してください。

- [Apple の Mac アプリ起動手順](https://support.apple.com/102445)

#### スマートフォンが表示されない、USB デバッグの許可を求められる

1. スマートフォンのロックを解除し、**USB デバッグ**がオンか確認します。**USB デバッグを許可しますか？**と表示されたら**許可**をタップします。
2. 表示されない場合は、ケーブルを抜いて接続し直します。別のデータ転送用ケーブルや USB ポートも試してください。


#### Windows が認識しない、Linux で USB 権限エラーが出る

1. Windows は[メーカーの USB ドライバー](https://developer.android.com/studio/run/oem-usb)をインストールします。ARM 版 Windows には ARM64 対応ドライバーが必要です。
2. Linux で USB 権限エラーが出る場合は、[Android の USB デバッグ設定手順](https://developer.android.com/studio/run/device#setting-up)に従い、現在のパソコンのユーザーアカウントに USB デバイスへのアクセスを許可します。
3. ドライバーや権限を設定したら、ケーブルを接続し直してアプリを開きます。


#### 一覧の更新が続く、スマートフォンが消える

1. パソコンでほかのスマートフォン用デバッグツールが開いている場合は、先に閉じて Open Wireless Debugging を開き直します。切断が繰り返される場合は、パソコンのデバッグツールに更新があるか確認してください。


<a id="samsung-older-adb-detection"></a>

#### パソコンの古い ADB では Samsung のスマートフォンが認識されない

1. パソコンのデバッグツールに ADB が同梱されていれば、まずツールを更新して試し直します。Google Platform-Tools を別途インストールしている場合は、36.0.2 以降に更新してください。

- [Google Platform-Tools リリースノート](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### ワイヤレスデバッグを有効にできない

#### 有効化ボタンを押せない

1. **Enabling…** が表示されていれば完了を待ちます。それでも押せない場合は、**Ready** のスマートフォンを選んでいるか確認してください。


#### Enable wireless debugging を押した後に失敗する

1. デバイスの横のエラーを確認します。**Unauthorized** ならスマートフォンでデバッグを**許可**します。切断されていれば、USB ケーブルを接続し直してください。
2. デバイスの横の **Retry（再試行**）を押します。複数台で失敗した場合は **Retry failed devices（失敗したデバイスを再試行**）でまとめて再試行できます。
3. Android 11 以降で**ワイヤレス デバッグ**がある場合は、[スマートフォンだけでペアリング](local-connection.md)することもできます。


<a id="connection-problems"></a>

### デバッグは有効だが接続できない、切断される

#### パソコンに成功と出るが adb toolbox は接続できない

1. このスマートフォンに接続する場合は、[ローカル接続の手順](#connect-own-phone)でアドレスとポートを確認し、**ペアリングコード**がオフになっていることを確認します。
2. 別のスマートフォンに接続する場合は、[リモート接続の手順](#connect-another-phone)で IP アドレスとポートを確認します。両方を同じ Wi-Fi に接続してください。ゲスト Wi-Fi ではデバイス間の通信が制限される場合があります。


<a id="after-restart"></a>

#### スマートフォンを再起動した、Wi-Fi を変更した

1. スマートフォンの再起動後は通常、USB データケーブルでパソコンに接続し直し、元のアプリで[ワイヤレスデバッグを有効にし直す](#run-tool)必要があります。
2. Wi-Fi だけを変更した場合は、両方を同じネットワークに接続し、接続先の新しい IP アドレスと同じポートで接続し直します。固定ポートが有効なら、パソコンは不要です。


<a id="device-debugging-restrictions"></a>

### 特殊なデバイス

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook の更新後に「Android アプリの開発」が見つからない

1. **設定 → ChromeOS について**で更新を確認し、Linux 開発環境の設定で**Android アプリの開発**を探します。


<a id="managed-chromebook-adb"></a>

#### 管理対象の Chromebook で ADB を使えない

1. 会社や学校が管理する Chromebook は、ADB デバッグを許可できるか管理者に確認してください。

- [ChromeOS の ADB デバッグ制限](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### 別のパソコンが Chromebook を USB で認識しない

1. まず対応一覧で自分の Chromebook の型番を調べ、USB デバッグに対応しているか、ケーブルをどのポートに接続するか確認します。ネットワーク接続に切り替える必要がある場合は、ChromeOS のネットワークデバッグ手順に従ってください。

- [Chromium の USB デバッグ対応機種とポート一覧](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS のネットワークデバッグ説明](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### パソコンは Waydroid に接続できるが、スマートフォンはできない

1. Waydroid の標準ネットワークでは、スマートフォンから Waydroid の IP アドレスに到達できません。Waydroid を実行する Linux パソコンで[公式の接続手順](https://docs.waydro.id/faq/using-adb-with-waydroid)に従ってください。

- [Waydroid 公式 ADB 接続ガイド](https://docs.waydro.id/faq/using-adb-with-waydroid)

- デバッグスイッチが見つからない、またはペアリングコードで接続できない場合は、[デバイスごとのデバッグ制限](device-debugging-restrictions.md)で機種を探してください。
- 接続に成功しても、コマンドの実行時に権限不足と表示される場合は、[Permission denied の対処法](FAQ.md#faq-permission-denied)を確認してください。
