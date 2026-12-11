<a id="tutorial-android-tv"></a>

# Android TV に接続する

ADB のネットワークデバッグに対応した Android TV や TV ボックスでデバッグを有効にし、スマートフォンにテレビのペアリングコード、またはアドレスとポートを入力します。接続後はスマートフォンをリモコンとして使えます。

[README](../../../README.md) · [ヘルプ](README.md) · [よくある質問](FAQ.md) · [ガイド](tutorials.md) · [Languages](../README.md)

## ガイドの目次

- [始める前に](#preparation-title)
- [テレビでデバッグを有効にする](#section-1)
- [コードが表示されるテレビをペアリングする](#section-2)
- [テレビに IP アドレスとポートだけが表示される場合](#section-3)
- [接続を確認する](#connection-check)

このガイドは、ADB のネットワークデバッグに対応した Android TV と TV ボックスを対象としています。テレビにペアリングコードが表示される場合は、先にスマートフォンでペアリングします。メーカーが直接接続に対応している場合は、adb toolbox にテレビのアドレスとポートを入力します。接続してテレビを選択したら、**TVリモコン**を開き、テレビ画面で選択位置が動くか試してください。

<a id="preparation-title"></a>

## 始める前に

- スマートフォンとテレビを同じ Wi-Fi に接続し、テレビのリモコンを用意します。
- Android TV 標準の 6 桁のコードによるペアリングは、Android 13 以降が必要です。**ペア設定コードによるデバイスのペア設定**があれば、[テレビのペアリング手順](#section-2)に従います。[Android のワイヤレスデバッグ説明](https://developer.android.com/tools/adb#wireless)
- ネットワーク経由のデバッグが有効で、IP アドレスとポートだけで接続するテレビは、[アドレスとポートで接続する手順](#section-3)に従ってください。
- テレビに**USB デバッグ**スイッチしかない場合は、まずメーカーの説明で、その機種がネットワーク接続に対応しているか確認してください。
- 接続後、[ターミナルでテレビの接続を確認](#connection-check)できます。
- TCL テレビの再起動後、アドレスとポートを使用できないと表示される場合は、[TCL の再接続手順](#tcl-google-tv-debug-port-unavailable)を確認してください。
- Fire TV にポート 5555 が出ても接続できない場合は、[Fire OS と Vega OS のどちらか確認](#fire-tv-vega-os)してください。

OS のバージョンによって設定画面が異なる場合があります。接続先に表示されている IP アドレス、ポート、ペアリングコードを使ってください。

<a id="section-1"></a>

## テレビでデバッグを有効にする

1. リモコンでテレビの**設定 → デバイス設定（Device Preferences）→ デバイス情報（About**）を開きます。

   ![About（デバイス情報）からバージョン情報の画面を開きます。](../assets/tutorials/t101.webp)

   About（デバイス情報）からバージョン情報の画面を開きます。

2. **Android TV OS ビルド**を選び、開発者向けオプションが有効になるまで決定ボタンを繰り返し押します。

   ![Android TV OS build（ビルド番号）を選び、リモコンの決定ボタンを繰り返し押します。](../assets/tutorials/t102.webp)

   Android TV OS build（ビルド番号）を選び、リモコンの決定ボタンを繰り返し押します。

3. **デバイス設定**に戻り、**開発者向けオプション**を開きます。

   ![Developer options（開発者向けオプション）を開きます。](../assets/tutorials/t103.webp)

   Developer options（開発者向けオプション）を開きます。

4. **USB デバッグ**またはテレビの **ADB デバッグ**をオンにします。

   ![開発者向けオプションで USB デバッグか ADB デバッグを探します。](../assets/tutorials/t104.webp)

   開発者向けオプションで USB デバッグか ADB デバッグを探します。

5. テレビに**ワイヤレス デバッグ**があれば開いて有効にします。

   ![Enabled（有効）を選んでワイヤレス デバッグを有効にします。](../assets/tutorials/t105.webp)

   Enabled（有効）を選んでワイヤレス デバッグを有効にします。


<a id="sony-bravia-developer-options"></a>

### Sony BRAVIA のビルド番号を 7 回押しても開発者向けオプションが出ない

Sony BRAVIA 業務用ディスプレイ BZ40P、BZ35P、BZ30P が対象です。

1. リモコンの **Options** を押し、**設定 → デバイス情報**で **Android TV OS ビルド**を選びます。
2. 決定ボタンを 10 回押してから、**設定 → システム → 開発者向けオプション**でワイヤレス デバッグを有効にします。

- [Sony BRAVIA 業務用ディスプレイの説明書](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### USB デバッグが有効でもパソコンが SHIELD TV を認識しない

USB-A ポートが 2 個あり、Micro-USB のデバッグポートがない SHIELD TV は、次の手順でパソコンに接続します。

1. **開発者向けオプション → USB デバッグ**がオンになっていることを確認し、メーカーの説明書に従って HDMI から最も離れた USB ポートでパソコンに接続します。
2. デバッグ終了後、同じポートに USB メモリーやキーボードなどを再接続する場合は、先に標準の USB モードに戻します。

- [NVIDIA SHIELD TV の MTP・ADB ポートの説明](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL に IP アドレスとポートしか表示されず、ペアリングコードの項目がない

V8-0015T11-LF1V487 を使用する TCL 85Q9M Pro、75Q9L Pro で発生する場合があります。

1. テレビの**設定 → デバイス情報**で、機種とファームウェアのバージョンを確認します。
2. ADB を有効にしても IP アドレスとポートしか出ず、**ペア設定コードによるデバイスのペア設定**がない場合は、TCL に機種とファームウェアのバージョンを伝えて接続の許可方法を確認してください。


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30 で 7 回押しても開発者向けオプションが出ない

Fire OS 搭載の Insignia F30 で Amazon アカウントに未ログインなら、先にログインしてから**開発者向けオプション**を探してください。

1. テレビで Amazon アカウントにログインします。
2. **設定 → My Fire TV → バージョン情報**でテレビ名を選び、リモコンの決定ボタンを7回押します。前の画面に戻り、**開発者オプション**（Developer Options）を探します。

- [Home Assistant の Insignia F30 設定説明](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Amazon Fire TV の ADB 設定ガイド](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV に開発者向けオプションはあるが ADB 接続できない

Fire TV Stick 4K Select (2025) など、Vega OS 搭載モデルが対象です。

1. **設定 → My Fire TV → バージョン情報**で OS を確認するか、型番で Amazon のデバイス一覧を調べます。
2. Vega OS の場合は、Amazon の VDA デバッグ手順に従ってください。ポート 5555 が表示されても、このガイドの ADB 手順では接続できません。

- [Amazon Fire TV のモデルと OS](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Amazon Vega OS のデバッグガイド](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Fire TV スマートテレビに USB ポートはあるが、パソコンが ADB デバイスを認識しない

Fire OS 内蔵テレビ向けの Amazon の ADB 接続手順は、Wi-Fi を使います。

1. テレビの**開発者オプション**（Developer Options）で**ADB デバッグ**（ADB Debugging）を有効にします。
2. テレビと adb toolbox を実行するデバイスを、同じ信頼できる Wi-Fi に接続し、[テレビのアドレスとポートで接続](#section-3)します。

- [Amazon Fire TV スマートテレビのデバッグガイド](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Fire TV で USB デバッグを有効にすると、USB メモリーやキーボードが使えない

Fire OS を搭載した Fire TV で、独立した**USB デバッグ**（USB Debugging）スイッチがオンになっている場合が対象です。

1. USB デバッグが終わったら、Fire TV の**開発者オプション**（Developer Options）で**USB デバッグ**（USB Debugging）をオフにします。
2. USB メモリーやキーボードを接続し直し、動作を確認します。

- [Amazon Fire TV の USB デバッグ説明](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## コードが表示されるテレビをペアリングする

1. テレビの**ワイヤレス デバッグ**の最初の画面で、IP アドレスと接続ポートを控えます。

   ![最初の画面の IP アドレスをアドレス欄、ポートを接続ポート欄に入力します。](../assets/tutorials/t106.webp)

   最初の画面の IP アドレスをアドレス欄、ポートを接続ポート欄に入力します。

2. テレビでペアリングコードの画面を開き、ペアリングポートとコードを控えます。画面は開いたままにします。

3. スマートフォンの adb toolbox で**デバイス → 新しいデバイスを追加 → リモート接続 → 汎用方式 → 続行**を選びます。

4. **ペアリングコード**をオン、**TCP/IP 5555 を有効にする (推奨**)をオフにします。

5. テレビの**ワイヤレス デバッグ**の最初の画面の IP アドレスと**接続ポート**をスマートフォンに入力します。テレビのペアリング画面の**ペアリングポート**と 6 桁の**ペアリングコード**も入力します。

   ![テレビのペアリング画面のポートをペアリングポートに、6 桁の数字をペアリングコードに入力します。](../assets/tutorials/t107.webp)

   テレビのペアリング画面のポートをペアリングポートに、6 桁の数字をペアリングコードに入力します。

6. スマートフォンで**ペアリング**をタップし、**デバイスがペアリングされました。接続できるようになりました**。と表示されるまで待ちます。

7. **接続**をタップします。ペアリング済みなのに接続できない場合は、テレビの**ワイヤレス デバッグ**の最初の画面で IP アドレスと接続ポートを確認し直します。テレビの Wi-Fi を変えた場合は、スマートフォンも同じネットワークに接続してください。


### Chromecast の有線 LAN 接続中にペアリングが進まない

Android 14 の Chromecast with Google TV で、有線 LAN 接続中にペアリングが止まる場合は Wi-Fi を試してください。

1. LAN ケーブルを抜き、Chromecast とスマートフォンを同じ信頼できる Wi-Fi に接続します。
2. **ワイヤレス デバッグ**を有効にし直し、新しいペアリングコードを表示します。


<a id="section-3"></a>

## テレビに IP アドレスとポートだけが表示される場合

1. ネットワーク経由のデバッグが有効か確認します。スイッチがない場合は、メーカーに対応状況を確認してください。

2. テレビの設定やメーカーの説明で IP アドレスとポートを確認します。一般的なポートは 5555 ですが、テレビが実際に使っているポートを入力してください。

3. スマートフォンの adb toolbox で**新しいデバイスを追加 → リモート接続 → 汎用方式**を選び、**続行**をタップします。

4. **ペアリングコード**をオフにします。

5. テレビの IP アドレスと接続ポートを入力します。

   ![接続するテレビの IP アドレスとポートを使います。](../assets/tutorials/t20.webp)

   接続するテレビの IP アドレスとポートを使います。

6. **接続**をタップします。

7. テレビにデバッグの確認画面が出たら、リモコンで許可します。


<a id="philips-tpm191e-network-adb"></a>

### Philips テレビにペアリングコードの項目がなく、初回接続で未承認と表示される

Android TV 12（STT2.230526.001、4215）の Philips 55OLED705/12、43PUS7304/12、55PUS7334/12 では、有線 LAN による初回接続時に未承認と表示される場合があります。

1. テレビの**開発者向けオプション**で **USB デバッグ**を有効にし、ネットワーク設定で IP アドレスを確認します。
2. スマートフォンをテレビと同じホームネットワークに接続し、テレビの IP アドレスとポート 5555 で接続します。**USB デバッグを許可しますか**？と表示されたらリモコンで許可し、接続し直します。


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant では TCL テレビを操作できるが adb toolbox は接続できない

TCL 55C61B（Google TV 12、V8-0008T01-LF1V548.002110）を Home Assistant の **Android Debug Bridge** 連携で操作している場合は、連携を一時停止して試してください。

1. Home Assistant で対象のテレビの **Android Debug Bridge** 連携を一時停止します。
2. adb toolbox に戻り、テレビに接続し直します。

- [Home Assistant の ADB 接続のトラブルシューティング](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### USB デバッグを有効にすると TV ボックスの USB LAN アダプターが切れる

USB LAN アダプターで接続している Xiaomi TV Box S 第 3 世代（MiTV-AFMU0、Google TV 14）で、**USB デバッグ**を有効にした直後に接続が切れる場合は、先に Wi-Fi へ切り替えてみてください。

1. デバッグを続ける必要がある場合は、まず TV ボックスを信頼できる Wi-Fi に接続し、ネットワーク設定に表示された現在の IP アドレスで接続します。
2. 終了後に **USB デバッグ**をオフにし、USB LAN アダプターが再接続されるか確認します。


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Xiaomi・REDMI テレビが再起動後に再接続されない

Xiaomi・REDMI MiTV-ASTP0（mulan、Android 9）は、再起動後に **ADB デバッグ**がオフになっていないか確認します。

1. テレビの開発者向けオプションで **ADB デバッグ**を有効にし直します。
2. ネットワーク設定で現在の IP アドレスを確認し、adb toolbox から接続し直します。


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 の画面を消すと ADB 接続が切れる

Fire OS 搭載の Insignia F30 が対象です。以下の設定には、**画面オフ時の音声コマンド**（Voice Commands When TV Screen Is Off）が必要です。

1. リモコンでテレビをスリープから復帰させ、adb toolbox から接続します。
2. 画面を消したまま接続を維持するには、**設定 → ディスプレイとサウンド → 電源制御**（Settings → Display & Sounds → Power Controls）で、**画面オフ時の音声コマンド**（Voice Commands When TV Screen Is Off）を有効にします。
3. 画面を消して試し直します。この設定では待機電力が増えます。

- [Home Assistant の Insignia F30 切断時の説明](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Amazon Fire TV の低消費電力モード説明](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### 再起動後にペアリングはできるが IP アドレスとポートが使用できない

Google TV（Android 14、UTT2.250416.001 AU02）の TCL 65Q7D Pro（V8-T653T01-LF1V641）、65T8C（V8-T653T01-LF1V643）で発生する場合があります。

1. テレビが Wi-Fi に接続するまで待ち、**ワイヤレス デバッグ**をオフ・オンします。
2. 65T8C で改善しない場合は、更新のインストール中でないことを確認し、通常の手順で電源を切ります。その後、電源ケーブルを抜き、接続して起動し直します。
3. **IP アドレスとポート**に値が表示されたら、adb toolbox で新しいアドレスと接続ポートを使って接続します。


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### プロジェクターにデバッグは有効と表示されるがネットワーク接続を拒否される

Aurzen BOOM air（Google TV、Android 11、RTMA.250416.043）で、以前にコマンドで ADB をオフにしたのに、設定では**USB デバッグ**がオンと表示されている場合は、このスイッチを有効にし直してみてください。

1. プロジェクターの開発者向けオプションで **USB デバッグ**をオフ・オンし、再起動します。
2. スマートフォンとプロジェクターを同じ信頼できる Wi-Fi に接続し、[アドレスとポートで接続](#section-3)します。このバージョンではポート 5555 を試せます。

- [BOOM air 公式ヘルプ](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## 接続を確認する

1. adb toolbox の**デバイス**で、テレビが**接続済み**と表示されることを確認します。
2. テレビの右側にある歯車アイコンから**このデバイスを選択**をタップし、**デバイスを選択しました**と表示されるまで待ちます。
3. **ターミナル**を開き、**デバイス一覧**でこのデバイスの名前が表示されたターミナルカードをタップします。このデバイスのターミナルが開いている場合は、そのタブに切り替えます。`pwd` を入力して送信し、フォルダーのパスが表示されれば、そのデバイスのターミナルは応答しています。`/` だけが表示された場合も同じです。
4. 応答がない場合は、[ADB コマンドが動かないときの対処法](FAQ.md#faq-command-not-working)を確認してください。
5. **TVリモコン**を開き、方向ボタンを 1 回押して、テレビのメニューの選択位置が動くか確認します。
