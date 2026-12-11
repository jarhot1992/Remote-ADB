<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# デバイスごとのデバッグ制限

Android の機種や表示されたメッセージから、デバッグの問題への対処手順を探せます。USB デバッグやワイヤレス デバッグが見つからない、ペアリング後に接続できない、接続が切れる、権限が足りないといった場合を扱います。

[README](../../../README.md) · [ヘルプ](README.md) · [よくある質問](FAQ.md) · [ガイド](tutorials.md) · [Languages](../README.md)

## ガイドの目次

- [機種別に探す](#device-brands)
  - [メーカーを選択](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [OS を選択](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [ワイヤレスペアリングに失敗する](#wireless-pairing)
  - [ワイヤレス デバッグが見つからない](#wireless-setting-missing)
  - [ペアリングサービスの検索が終わらない](#pairing-service-search)
  - [ペアリングコードは出るが通知がない](#pairing-notification-missing)
  - [コードが期限切れになる、入力直後に失敗する](#pairing-code-fails)
- [切れた接続を復旧する](#reconnect-adb)
  - [画面をロックするかアプリをバックグラウンドにすると接続が切れる](#adb-background-disconnect)
  - [Wi-Fi を変えた、スマートフォンを再起動した](#adb-reconnect-after-network)
  - [ペアリング済みだが接続できない](#adb-paired-no-connection)
- [ADB の権限制限](#adb-permissions)
  - [デバッグのスイッチがグレー、またはオンにできない](#debugging-switch-blocked)
  - [接続済みでも操作に必要な権限がない](#adb-operation-denied)
  - [一部のファイルを読めない、スクリーンショットが黒くなる](#adb-files-and-screenshots)
  - [APK のインストールや更新ができない](#adb-apk-installation)
    - [署名が一致しない](#apk-signature-mismatch)
    - [Android バージョンが合わない](#apk-android-version)
    - [インストールファイルが不足している](#apk-missing-split)
    - [古い APK で新しいバージョンを上書きできない](#apk-version-downgrade)
    - [インストールの検証に失敗した](#apk-verification-failed)
    - [インストールの確認をキャンセルした](#apk-install-confirmation-cancelled)
- [USB デバッグが使えなくなる](#usb-debugging)
  - [「USB デバッグを許可しますか？」が出ない](#usb-authorization-missing)
  - [ロック中は充電しかできない](#usb-locked-charge-only)
  - [USB モードを変えた後に接続が切れる](#usb-mode-disconnect)

USB デバッグやワイヤレス デバッグのスイッチが見つからない場合は、スマートフォンやタブレットの[メーカー別の説明](#device-brands)を確認してください。接続できない場合は[ワイヤレスペアリングの対処法](#wireless-pairing)を確認してください。接続後に[何度も切れる](#reconnect-adb)、[権限不足と表示される](#adb-permissions)場合は、それぞれの対処手順を直接確認できます。

<a id="device-brands"></a>

## 機種別に探す


<a id="choose-debugging-brand"></a>

### メーカーを選択

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### USB デバッグが有効でもパソコンが Fire タブレットを認識しない

Fire OS 7 で USB が**カメラ（PTP**）などのモードになっている場合です。

1. 通知パネルを下にスワイプし、USB 通知をタップして**ファイル転送**を選びます。通知がない場合は、**設定 → 端末オプション → 開発者オプション → USB コンピューター接続**で変更します。
2. **USB デバッグを許可しますか**？と表示されたら、自分のパソコンであることを確認して許可します。

- [Amazon Fire タブレットの ADB 接続説明](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### 側面ポートにアクセサリーを挿すとパソコンが認識しない

2 個の USB-C ポートを同時に使うと、通常は側面ポートが優先され、下部ポートの機能が制限される場合があります。

1. 側面 USB-C ポートのアクセサリーを外し、下部にはパソコンのデータケーブルだけを接続します。
2. パソコンのデバイス一覧にスマートフォンが表示されるか確認します。

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [ASUS の 2 個の USB-C ポートの説明](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### ビルド番号をタップしても開発者向けオプションが出ない

Android 14、システムバージョン 2.4.8。

1. Bigme アプリストアの**システム → 設定**（System → Settings）で設定アプリを更新します。
2. **デバイス情報**でビルド番号をタップし直し、**開発者向けオプション**が出るか確認します。

- Bigme HiBreak Pro

- [HiBreak Pro のシステム仕様](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### adb toolbox から別の画面に切り替えるとペアリングの検索が止まる

Android 14、ファームウェア3.0.6で、設定に**アプリのバックグラウンド更新**（Background App Refresh）がある場合です。

1. **設定 → アプリのバックグラウンド更新**（Settings → Background App Refresh）で adb toolbox のバックグラウンド実行を許可し、アプリを開き直してペアリングします。

- Bigme HiBreak Pro Color

- [HiBreak Pro Color のシステム仕様](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### 電子書籍リーダーのスリープ中に Wi-Fi が切れる

Android 12。

1. **設定 → 電源**で、スリープ時に Wi-Fi が切れるまでの時間を延ばします。デバッグ中は画面をオンにしておく方法もあります。
2. スリープを解除し、Wi-Fi 接続と**ワイヤレス デバッグ**が有効なことを確認してから adb toolbox で再接続します。

- Note Air3 C

- [BOOX の電源・スリープ設定](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX 公式システム仕様](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### 設定から戻ると adb toolbox が再起動する

Android 15、ビルド FP5.VT2P.C.089 より前のバージョン。

1. **設定 → システム → システムアップデート**から FP5.VT2P.C.089 以降をインストールします。
2. 再起動後、adb toolbox でペアリングし直します。

- Fairphone 5

- [Fairphone 5 リリースノート](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### ワイヤレスデバッグに使う 6 GHz Wi-Fi に接続できない

標準の Android 15 を使用し、FP5.VT31.C.114 より前のビルドの Fairphone 5 が対象です。このビルドで修正されています。

1. 両方を同じ信頼できる 2.4 GHz または 5 GHz のネットワークに接続し、ペアリングし直します。
2. 6 GHz を使う場合は、**設定 → システム → システムアップデート**で FP5.VT31.C.114 以降をインストールします。

- [Fairphone 5 の 6 GHz Wi-Fi 修正説明](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### USB デバッグが有効なのに充電しかできない

/e/OS 4.2 の **Trust** にある**USB 制限**（Restrict USB）が、常に USB 接続を拒否する設定の場合です。

1. **設定 → セキュリティとプライバシー → その他のセキュリティとプライバシー → Trust**で、**USB 制限**（Restrict USB）を確認します。
2. 自分のスマートフォンなら、一時的にロック解除中のみ許可する設定に変更できます。ロックを解除し、パソコンで認識されるか確認します。終了後は元に戻してください。

- Fairphone 5

- [Fairphone 5 の /e/OS バージョン対応説明](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### ファイル転送を選んでも USB デバッグの確認画面が出ない

Android 15。

1. **開発者向けオプション → デフォルトの USB 設定**で**データ転送なし**を選びます。
2. ロックを解除しておき、**USB デバッグを許可しますか**？と表示されたら自分のパソコンか確認して許可します。

- Fairphone 6 (The Fairphone Gen. 6)

- [Fairphone 6 の対応 Android バージョン](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### メモリーを解放するとペアリング通知が消える

Android 16 の au 版が対象です。

1. adb toolbox を開き直し、ペアリングを始めます。
2. コードを入力するまで**メモリクリーナー**を実行しないでください。

- arrows We2

- [arrows We2 の取扱説明書](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Fastboot モードのため ADB に表示されない

1. 音量ボタンで **Start** を選び、電源ボタンを押します。
2. Android が起動したらロックを解除し、デバッグ設定を確認して接続し直します。

- [Android Fastboot モードの説明](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### スーパー バッテリー セーバーでペアリング通知が出ない

スーパー バッテリー セーバーに対応した Pixel 3 以降が対象です。

1. **設定 → バッテリー → バッテリー セーバー → スーパー バッテリー セーバー**を開きます。
2. 実行を継続できるアプリとして adb toolbox を選び、ペアリングを始めます。

- [Pixel のスーパー バッテリー セーバー設定](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### ペアリング通知をタップするとキーボードがすぐ閉じる

Android 14 で Edge Gestures がインストールされている場合です。

1. 先に Edge Gestures を一時停止します。adb toolbox のペアリング通知を展開し、入力欄をタップして 6 桁のペアリングコードを入力します。

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Wi-Fi 7 に接続中、コードを入力するとペアリングに失敗する

Android 15 で、Wi-Fi 7 の 5 GHz・6 GHz を同時に使う場合です。

1. スマートフォンをルーターの信頼できる 2.4 GHz ネットワークに接続します。別のデバイスからペアリングする場合は、そちらも同じネットワークに接続します。
2. スマートフォンでペアリング画面を開き直し、新しい 6 桁のコードを使います。

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### ペアリング済みなのに接続できない

Android 17 QPR1 Beta 1（CP31.260403.005.A1）。

1. **設定 → デバイス情報**でビルド番号を確認します。
2. 該当するビルドなら、利用可能なシステム更新をインストールしてペアリングし直します。

- [Android 17 QPR1 Beta 4 リリースノート](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Wi-Fi のクイック設定を押した後にデバッグ接続が切れる

Android 17（CP3A.261005.005）では、Wi-Fi がオンでも、それまでのネットワークから切断される場合があります。

1. Wi-Fi のクイック設定を長押しし、ネットワーク一覧を開きます。
2. デバッグに使っていた信頼できる Wi-Fi に接続し直します。**接続済み**になったら、**ワイヤレス デバッグ**のアドレスを確認します。

- Google Pixel 10a

- [Pixel の Wi-Fi 接続設定](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### 修理モードに入ると元のアプリやファイルが見えない

2023 年 12 月の Android 14 更新以降をインストールし、修理モードに対応した Pixel が対象です。

1. 修理後、所有者が**設定 → システム → 修理モード**から終了し、求められたら本人確認を行います。
2. 再起動後に adb toolbox を開き、元のアプリやファイルを確認します。

- [Pixel の修理モード説明](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32 ビット APK をインストールできない

この 2 機種の Pixel は、Android 13 での発売時から 64 ビットアプリのみに対応しています。32 ビット APK は INSTALL_FAILED_NO_MATCHING_ABIS で失敗する場合があります。

1. アプリの配布元から 64 ビット版を入手して、インストールしてください。

- Google Pixel 7
- Google Pixel 7 Pro

- [Android の 64 ビットアプリ互換性](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### USB ポートに液体や異物の警告が出て、パソコンがスマートフォンを認識しない

1. USB ケーブルを外します。ポートが濡れている場合は電源を切り、室温で乾かしてください。
2. Android に USB ポートを安全に使えると表示されたら、パソコンに接続し直します。

- [Pixel の USB ポート警告のヘルプ](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### ロック中に新しい USB 接続が拒否される

Android 16 以降で、高度な保護の **USB 保護**が有効な場合です。

1. スマートフォンのロックを解除してから、自分のパソコンに接続し直します。

- [Pixel の機種と発売日](https://support.google.com/pixelphone/answer/15738422)
- [USB 保護機能に対応する Android バージョン](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB 保護機能](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### デバイス情報にタップできるビルド番号がない

Hisense 標準の Android 11 が対象です。

1. **設定 → デバイス情報**で、開発者モードの案内が出るまで**カーネルバージョン**を繰り返しタップします。
2. 設定に戻り、**開発者向けオプション**でデバッグのスイッチを探します。

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### 子ども用に設定されたデバイスに開発者向けオプションがない

Magic UI 4〜6、MagicOS 7〜11 のスマートフォン・タブレットで、デジタルバランスの子どもモードが有効な場合です。

1. 設定の**デジタルバランス**で子どもモードが有効か確認します。
2. デバッグを許可できるか保護者に確認してください。保護機能を維持する必要がある場合は、デバッグが許可されている別のデバイスを使ってください。

- [HONOR の子どもモードによる ADB 制限と対象システム](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR デジタルバランスのデバイス制限](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### 開発者向けオプションにワイヤレス デバッグがない

Magic UI 5.0 の HONOR 50、または Magic UI 6.1（Android 12）の HONOR X30 が対象です。

1. **設定 → デバイス情報**でバージョンを確認します。HONOR 50 は**システムと更新 → ソフトウェア更新**で MagicOS 7.0 以降が利用可能か確認します。
2. 更新後もスイッチがない場合は、[パソコンでワイヤレスデバッグを有効にする方法](open-wireless-debugging.md)を使います。

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### ペアリング後の初回接続で「Unauthorized」と表示される

Android 14 で、自動検出されたアドレスを使っている場合です。

1. **ペア設定済みのデバイス**に記録が残っているか確認します。**ワイヤレス デバッグ**画面に戻り、現在の IP アドレスと接続ポートを控えます。
2. adb toolbox にアドレスとポートを手動入力します。初回に未承認と表示されたら、同じ情報で試し直してください。
3. 接続できない場合は、[パソコンでワイヤレスデバッグを有効にし](open-wireless-debugging.md)、固定ポートを使います。

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### 画面を消すとデバッグ接続と Wi-Fi が切れる

設定に**スリープ中も接続を維持**がある Magic UI 4〜6、MagicOS 7〜11 が対象です。

1. 設定で**スリープ中も接続を維持**を検索してオンにし、adb toolbox で再接続します。

- [HONOR の Wi-Fi 切断設定と対象システム](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR のスリープ中のネットワーク接続](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### 画面を消すかアプリをバックグラウンドにすると、システムがアプリを終了する

**アプリ起動**設定がある MagicOS で、adb toolbox が自動管理されている場合です。

1. 設定で**アプリ起動**を検索し、adb toolbox の**自動管理**をオフにします。
2. **バックグラウンドで実行**をオンにし、adb toolbox を開き直して画面をロックし、確認します。

- [HONOR のバックグラウンドアプリ設定](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### 再起動後にワイヤレス デバッグは有効だが接続できない

MagicOS 11（Android 17）。

1. ロックを解除し、デバッグに使っていた信頼できる Wi-Fi に接続し直します。
2. **開発者向けオプション → ワイヤレス デバッグ**をオフ・オンし、現在のアドレスとポートで adb toolbox から接続し直します。

- HONOR Magic8 Pro (BKQ-N49)

- [HONOR Magic8 Pro の機種と更新情報](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### メンテナンスモードに入ると元のデータが見えない

対応する Magic UI・MagicOS のメンテナンスモードは、修理中に所有者の個人データを隠します。

1. 修理後、所有者が**My HONOR → サービス → その他 → デバイスの修理 → メンテナンスモード**を開きます。
2. 修理中に作ったファイルで残したいものはバックアップします。メンテナンスモードを終了し、画面ロックのパスワードを入力してから adb toolbox で再接続します。

- [HONOR メンテナンスモードの終了手順と対象システム](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [HONOR メンテナンスモードによる個人データ保護](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB は接続済みだがデバッグの確認画面が出ない

MagicOS 7.0 で USB が**充電のみ**の場合です。

1. **USB デバッグ**がオンか確認します。**開発者向けオプション → USB 設定の選択**に**音声ソース**があれば、一時的に選んでください。
2. 許可画面が出たら、自分のパソコンか確認して**許可**をタップし、デバイス一覧を確認します。デバッグ終了後は元の USB モードに戻せます。

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### 開発者向けオプションを離れる、しばらく使わないと USB デバッグがオフになる

1. **開発者向けオプション**で**充電のみのモードで ADB デバッグを許可**をオンにします。
2. **USB デバッグ**を有効にし直し、パソコンが認識するか確認します。

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### 開発者向けオプションにワイヤレス デバッグがない

一部の EMUI 10〜13、EMUI 15.0、HarmonyOS 2〜4 と、Mate X3 の EMUI 14.2 が対象です。

1. **設定 → デバイス情報**でビルド番号全体を控え、以下の Huawei の説明と比較します。
2. そのバージョンにワイヤレスペアリングのスイッチがない場合、Huawei はデータケーブルとパソコンによる USB デバッグを案内しています。

- [ワイヤレス デバッグのない Huawei バージョン](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Huawei Mate X3 の EMUI 14.2 説明](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### 子どもモードで開発者向けオプションや USB デバッグを使えない

Huawei のスマートフォンやタブレットのデジタルバランスで、子どもモードが有効な場合です。

1. このデバイスでデバッグを許可できるか保護者に確認してください。

- [Huawei の USB デバッグスイッチの対処法](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT に Android のペアリングコードがない

HarmonyOS NEXT は ADB の代わりに HDC を使うため、adb toolbox から ADB 接続できません。

1. **設定 → デバイス情報**でシステムバージョンを確認します。
2. Zhuoyitong の**開発者向けオプション**をタップしても反応せず、6 桁のコードも出ない場合は、ADB 対応の Android デバイスを使ってください。

- [機種とシステムバージョン](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [機種と製品バージョン](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [OS ごとの ADB・HDC 対応状況](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC デバッグの説明](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Huawei HarmonyOS のアプリ互換性説明](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### 設定に切り替えるとペアリングの検索が止まる

システム管理に**アプリ起動**がある EMUI 9.0 以降が対象です。

1. **端末管理 → アプリ起動**（Optimizer → App launch）で adb toolbox を探します。
2. 手動管理に切り替え、バックグラウンド実行を許可します。adb toolbox に戻ってペアリングしてください。

- [Huawei のバックグラウンドアプリ設定](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Wi-Fi が弱くなるとモバイルデータに切り替わりデバッグが切れる

設定に **Wi-Fi+** がある機種が対象です。

1. **設定 → Wi-Fi** の詳細設定で **Wi-Fi+** を探します。
2. **Wi-Fi+** を一時的にオフにして、使っていた信頼できる Wi-Fi に接続し直します。必要なら [Wi-Fi 変更・再起動後の再接続](#adb-reconnect-after-network)を確認してください。

- [Huawei Wi-Fi+ の説明](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### 開発者向けオプションは使えるがアプリやファイルが見えない

Huawei のスマートフォンやタブレットでメンテナンスモードを使っている場合です。EMUI 12〜15 の一部のスマートフォンにこの設定があります。

1. 修理後、所有者が**メンテナンスモード**の通知で**閉じる**を選びます。**My HUAWEI → サービス → クイックサービス → その他 → メンテナンスモード**からも終了できます。
2. 案内に従って画面ロックのパスワードを入力し、モードを終了してから接続し直します。修理中に新しく作ったファイルを残したい場合は、終了前にバックアップしてください。

- [Huawei メンテナンスモードのアプリ・ファイル制限](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Huawei メンテナンスモードと対応 EMUI](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite は接続できるが、パソコンの ADB ツールが認識しない

HiSuite が HDB で接続しており、スマートフォンも USB デバッグに対応している場合です。

1. HiSuite の HDB 設定は **USB デバッグ**とは別です。スマートフォンの**開発者向けオプション**で **USB デバッグ**を有効にします。
2. **USB デバッグを許可しますか**？と表示されたら、信頼できる自分のパソコンであることを確認し、**許可**をタップします。

- [Huawei HiSuite の HDB・ADB 接続説明](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### 充電のみのモードで ADB が動かない

ADB に対応する EMUI や HarmonyOS 4.x が対象です。**開発者向けオプション**で、充電のみのモードで ADB デバッグを許可する設定を探します。

1. **開発者向けオプション**で、**充電のみ**のモードでの ADB デバッグを許可します。
2. **USB デバッグ**がオンか確認します。

- [機種とシステムバージョン](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [充電のみのモードでの ADB デバッグ](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### ADB で APK を初めてインストールすると「USB 経由でインストール」と表示される

XOS 16（Android 16）。

1. インストール先の**USB 経由でインストール**の確認画面で、自分が始めたインストールか確認します。
2. APK の入手先を信頼できる場合は許可し、adb toolbox に戻って結果を確認します。

- Infinix HOT 60 Pro+ (X6886)

- [Infinix HOT 60 Pro+ の XOS 16 アップデート対象範囲](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB は接続済みだが APK インストールを拒否される

Android 14 の X678B モデルが対象です。

1. アプリストアで入手できるか確認します。
2. APK のみの配布なら、アプリの配布元から入手したファイルであることを確認し、インストール先のスマートフォンのファイルマネージャーで開きます。引き続き拒否される場合は表示を読み、配布元に対応するバージョンを確認してください。

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### 設定に切り替えるとペアリングサービスの検索が止まる

設定に切り替えると検索が止まる場合は、バッテリー設定に**バックグラウンドの高電力消費**か**バックグラウンドの電力管理**があるか確認します。一部の OriginOS 6 デバイスにもこの設定があります。

1. **設定 → バッテリー → バックグラウンドの高電力消費**または**バックグラウンドの電力管理**で adb toolbox を探し、バックグラウンド実行を許可してからペアリングをやり直します。


<a id="iqoo-usb-simulated-touch"></a>

##### USB は接続済みだが、タップのシミュレーションが反応しない

一部の OriginOS・Funtouch OS 搭載機種には、**開発者向けオプション**に USB タップのシミュレーション設定があります。

1. **開発者向けオプション**で **USB タップのシミュレーション**をオンにし、もう一度タップしてみます。
2. 終了後は元の設定に戻してください。


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### 管理対象のスマートフォンで開発者向けオプションや USB デバッグを使えない

Kyocera Device Control 6.0 で管理されているスマートフォンでは、管理者が開発者向けオプションや USB デバッグを無効にできます。Android 13〜15 の DuraForce EX にも該当する場合があります。

1. **開発者向けオプション**自体が開かない場合は、Device Control の**デバッグ機能の無効化**を管理者に確認してください。
2. USB デバッグだけが使えない場合は、USB 制限の **USB デバッグの無効化**を管理者に確認してください。

- [Kyocera Device Control の対応機種とシステム](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kyocera Device Control 6.0 のデバッグポリシー](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### 2 個の USB-C ポートを同時に使うとパソコンが認識しない

両方の USB-C ポートにケーブルやアクセサリーを接続すると、側面の 10 Gbps ポートが優先されます。

1. もう片方の USB-C ポートからアクセサリーを外し、パソコンのケーブルだけを接続します。
2. 下部にパソコンを接続している場合は、側面の 10 Gbps ポートに差し替え、デバイス一覧を確認します。

- Lenovo Legion Tab (TB320FC)

- [Lenovo Legion Tab の USB-C 配置と優先順位](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Flyme のスマートフォンに接続できるが、操作時に権限不足と表示される

**開発者向けオプション**で **Flyme 決済保護**を探します。

1. 決済保護が操作を拒否している場合は、元の設定を控えて一時的にオフにします。その間、決済保護は機能しません。
2. 再接続して、拒否された操作を試します。終了後は元の設定に戻してください。


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### 開発者モードは有効だが USB デバッグがない

Android 11、システムバージョン MAS_EPD305_L81B804_T44_V09。

1. 電子書籍リーダーの**設定 → アプリ管理**で **USB デバッグ**をオンにします。
2. パソコンが認識するか確認します。認識されなければ、[USB デバッグが使えない場合](#usb-debugging)を確認してください。

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### USB デバッグ使用後に再起動すると、ワイヤレス デバッグに IP アドレスだけが表示され、ポートが出ない

Android 15 で、USB デバッグを使った後に再起動すると発生する場合があります。

1. 接続先の**開発者向けオプション**で**ワイヤレス デバッグ**をオフ・オンします。
2. **IP アドレスとポート**に両方の値が出たら、新しいポートで adb toolbox から接続し直します。

- motorola edge 40 neo

- [motorola edge 40 neo の Android 15 説明書](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### セキュリティフォルダ内のアプリにペアリング通知が出ない

Android 13・14・16 の Moto Secure の**セキュリティフォルダ**内に adb toolbox を入れている場合は、通知が隠されていないか確認します。

1. フォルダー外の adb toolbox でペアリングすることもできます。
2. フォルダー内でペアリングする場合は、先にロックを解除し、メニューの**通知マネージャー**を開きます。新しい版では、先に**その他の設定**をタップしてください。通知の表示を許可してからペアリングします。

- [Android 13 の Moto Secure 通知](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Android 14 の Moto Secure 通知](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Android 16 の Moto Secure 通知](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Moto Unplugged を使うとペアリング通知が出ない

Android 14・16 の Moto Unplugged は、通知パネルの通知を隠します。

1. クイック設定かホーム画面のウィジェットで Moto Unplugged を終了します。
2. adb toolbox を開き直してペアリングし、通知パネルを下にスワイプしてペアリング通知が表示されるか確認します。

- [Android 14 の Moto Unplugged 説明](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Android 16 の Moto Unplugged 説明](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### 省電力モードで adb toolbox のアイコンがグレーになり、ペアリング通知も出ない

Android 16 の**最大バッテリーセーバー（Maximum battery saver**）が有効な場合です。

1. クイック設定の**バッテリーセーバー**を長押しし、**標準**に変えるか、一時的にオフにします。
2. adb toolbox のアイコンが通常に戻ったら、アプリを開いてペアリングします。

- [Motorola の Android 16 最大バッテリーセーバー](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### 画面を消したときだけ接続が切れる

Android 16。

1. **設定 → バッテリー → アプリのスタンバイ最適化**で adb toolbox を選びます。
2. アプリの自動最適化をオフにし、**スタンバイスリープ最適化（Standby sleep optimization）**を**最適化しない**に変更します。画面を消して試し直してください。

- moto g35 5G

- [moto g35 5G のスタンバイ最適化設定](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### 画面共有中にペアリング通知が開かない

OxygenOS 15.0.0.203 の CPH2451 モデルが対象です。

1. 画面共有を止めてペアリングし直します。通知がなければ、[コードは出るが通知がない場合](#pairing-notification-missing)を確認してください。

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### 画面のロック・解除でデバッグが一時的に切れる

Android 16 で固定ポート 5555 を使う場合です。

1. スマートフォンがオンラインに戻ったら、操作を続けます。
2. オフラインのままなら、adb toolbox で接続し直します。

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB の権限制限

OnePlus Nord CE5（OxygenOS 16.0.0）に接続しても操作時に権限不足と表示される場合、または OnePlus 15（ColorOS 16.0.8.301(CN01B60P01)）で**権限監視**が見つからない場合です。

1. **開発者向けオプション**で以下のスイッチを探し、元の設定を控えます。
2. スイッチ名が**権限監視**ならオフにします。**権限監視を無効にする**または**システム最適化を無効にする（Disable system optimization**）なら、一時的にオンにします。
3. adb toolbox で接続し直して操作を試します。終了後は元の設定に戻してください。


<a id="oneplus-12-file-transfer-no-adb"></a>

##### ファイル転送はできるが、パソコンが USB デバッグのデバイスを認識しない

スマートフォンが OxygenOS 15（CPH2573_15.0.0.840(EX01V80P01)）、パソコンが Windows 10 の場合です。

1. 開発者向けオプションに**権限監視を無効にする**があれば、一時的にオンにします。再起動後、USB モードを**ファイル転送**にします。
2. デバイス一覧を確認します。スマートフォン側で接続が許可されたら、**権限監視を無効にする**を元の状態に戻し、接続が引き続き使えるか確認してください。

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### 端末管理の最適化後に開発者向けオプションが消える

1. **設定 → デバイス情報 → バージョン**で**ビルド番号**を 7 回タップします。
2. **開発者向けオプション**に戻り、**ワイヤレス デバッグ**が有効か確認します。

- [OPPO の開発者向けオプション説明](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### スマートフォンは Wi-Fi に接続しているのに、adb toolbox だけが別のデバイスに接続できない

アプリ別のネットワーク権限設定がある ColorOS 7 以降が対象です。

1. **設定 → モバイルネットワーク**か **SIM カードとモバイルデータ**を開き、**データ使用量**でアプリのネットワーク権限を探します。
2. adb toolbox の Wi-Fi 利用を許可します。デバイスが見つからなければ、[ペアリングサービスの検索が終わらない場合](#pairing-service-search)を確認してください。

- [OPPO のアプリネットワーク権限](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### 切断後や画面が消えた後に TCP/IP が使えなくなることがある

一部の OPPO スマートフォンでは、接続を切ったり画面が消えたりすると、TCP/IP ポートが使えなくなることがあります。再接続できないときは、TCP/IP を有効にし直してください。

1. スマートフォンを USB ケーブルでパソコンにつなぎ、[パソコンでワイヤレスデバッグを有効にする](open-wireless-debugging.md)の手順で TCP/IP を有効にし直してください。
2. adb toolbox に戻り、もう一度デバイスに接続してください。


<a id="oppo-adb-permissions"></a>

##### ADB の権限制限

操作時に権限不足と表示される場合は、まず**開発者向けオプション**で**権限監視**を探します。

1. 元の設定を控え、**権限監視**をオフにします。**権限監視を無効にする**という名前ならオンにします。
2. 再接続して、拒否された操作を試します。終了後は元の設定に戻してください。


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### セキュリティアプリで検査すると開発者向けオプションが消える

1. **デバイス情報**で OS または MIUI バージョンを繰り返しタップします。
2. **追加設定 → 開発者向けオプション**で **USB デバッグ**を確認します。
3. デバッグが終わるまで、再び検査や最適化を実行しないでください。

- [セキュリティアプリの最適化後に開発者向けオプションが消える](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### コード入力直後にペアリングが失敗する

MIUI の通知設定に**通知の表示スタイル**があるか確認します。

1. 通知設定の**通知の表示スタイル**で、**Android 標準のスタイル**を選びます。
2. ペアリング画面を開き直し、新しい 6 桁のコードを通知に入力します。
3. **ワイヤレス デバッグ → ペア設定済みのデバイス**に新しい項目が出たら、adb toolbox で接続します。


<a id="poco-adb-permissions"></a>

##### スマートフォンに接続できるが、操作時に権限不足と表示される

**開発者向けオプション**で **USB デバッグ（セキュリティ設定**）を探します。

1. 開発者向けオプションで **USB デバッグ**と **USB デバッグ（セキュリティ設定**）を両方オンにします。
2. アカウントや SIM の確認を求められたら、画面の案内に従って確認を済ませます。
3. 接続し直して操作を試します。ほかのアプリの非公開ファイルは、引き続き Android に制限される場合があります。


<a id="poco-miui-debugging-account"></a>

##### デバッグスイッチをオンにすると、ログインや SIM の挿入を求められる

一部の MIUI・HyperOS 搭載機種では、**USB デバッグ（セキュリティ設定）**や**USB 経由でインストール**をオンにすると、この確認画面が表示されます。

1. スマートフォンのインターネット接続を維持し、画面の案内に従って自分の Xiaomi アカウントにログインするか、自分の SIM が認識されていることを確認します。
2. **開発者向けオプション**に戻り、同じスイッチをもう一度オンにします。引き続き一時的に制限されていると表示される場合は、Xiaomi サポートに確認してください。

- [Xiaomi の USB インストール時の SIM 制限](https://privacy.mi.com/security-pad-global/en_US/)

##### スマートフォンに接続できるが、キー入力のシミュレーションが反応しない

Android 12 で、開発者向けオプションに **USB デバッグ（セキュリティ設定**）がある場合です。

1. 開発者向けオプションで **USB デバッグ**と **USB デバッグ（セキュリティ設定**）をオンにします。
2. アカウントや SIM の確認を求められたら、先にスマートフォンの案内に従って確認を完了します。
3. 再起動後に adb toolbox で接続し直し、キー入力を試します。

- POCO F3

- [Android 公式のデバイスデバッグ設定](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### ワイヤレス デバッグに接続できるが、操作時に権限不足と表示される

開発者向けオプションに**権限監視を無効にする**がある Android 13（realme UI 4.0）が対象です。

1. **開発者向けオプション**の**アプリ**までスクロールし、その項目の下部で**権限監視を無効にする**をオンにします。
2. adb toolbox で操作を試し直します。終了後は元の設定に戻してください。

- realme GT 2 Pro

- [realme GT 2 Pro の Android 13 説明](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### 更新後に USB で充電しかできず、用途を選ぶ画面も出ない

REDMAGICOS10.0.6MR1_EU で USB デバッグを有効にしていても、充電しかできない場合です。

1. 作業を保存し、電源を完全に切ってから、電源ボタンで起動します。
2. 繰り返す場合は、**システムアップデート**で新しい版を確認してください。

- REDMAGIC 9S Pro (NX769J)

- [REDMAGIC 9S Pro 公式リリースノート](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### 画面を消すとデバイスが見つからず、つけると見つかる

HyperOS OS4.0.5（Android 16）。

1. まず接続先のスマートフォンの画面をつけ、**ワイヤレス デバッグ**の最初の画面で現在の IP アドレスと接続ポートを確認します。
2. 以前のペアリング記録が残っていれば、そのアドレスとポートを adb toolbox に入力して再接続します。

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### 電源オフの予約でデバッグが切れる

いつも同じ時刻に切れる場合は、電源オフの予約が設定されていないか確認します。

1. **設定 → バッテリー → その他の機能 → 電源オン／オフの予約**で電源が切れる時刻を確認します。
2. デバッグが終わった後に電源が切れるよう時刻を変更します。すでに切れていれば起動してロックを解除し、**ワイヤレス デバッグ**を確認して接続し直します。

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G の電源予約の対処法](https://www.mi.com/global/support/faq/details/KA-569519/)

##### スマートフォンに接続できるが、キー入力のシミュレーションが反応しない

Android 12 で、開発者向けオプションに **USB デバッグ（セキュリティ設定**）がある場合です。

1. 開発者向けオプションで **USB デバッグ**と **USB デバッグ（セキュリティ設定**）をオンにします。
2. アカウントや SIM の確認を求められたら、先にスマートフォンの案内に従って確認を完了します。
3. 再起動後に adb toolbox で接続し直し、キー入力を試します。

- Redmi K40

- [Android 公式のデバイスデバッグ設定](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### デバッグスイッチをオンにすると、ログインや SIM の挿入を求められる

一部の MIUI・HyperOS 搭載機種では、**USB デバッグ（セキュリティ設定）**や**USB 経由でインストール**をオンにすると、この確認画面が表示されます。

1. スマートフォンのインターネット接続を維持し、画面の案内に従って自分の Xiaomi アカウントにログインするか、自分の SIM が認識されていることを確認します。
2. **開発者向けオプション**に戻り、同じスイッチをもう一度オンにします。引き続き一時的に制限されていると表示される場合は、Xiaomi サポートに確認してください。

- [Xiaomi の USB インストール時の SIM 制限](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### 開発者向けオプションがまったく開かない

組織が管理する Android 11 以降の Samsung スマートフォンが対象です。

1. Knox Guard が ADB と開発者モードを無効にしていないか管理者に確認してください。

- [Samsung Knox Guard のデバッグポリシー](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### 自動ブロッカーがデバッグを制限する

One UI 6.0 以降が対象です。Galaxy S23 Ultra で 2 つのデバッグスイッチがグレーなら、自動ブロッカーを確認してください。

1. **設定 → セキュリティおよびプライバシー → 自動ブロッカー**が有効か確認します。
2. 自分のデバイスで、周囲の機器とネットワークをすべて信頼できることを確認してから、**自動ブロッカー**を一時的にオフにします。**開発者向けオプション**に戻って必要なデバッグスイッチをオンにし、デバッグ終了後は保護をオンに戻してください。
3. 途中で使えなくなった場合は、**自動的に有効にする**を確認します。One UI 8.5 以降では、この設定がオンなら約 30 分後に自動ブロッカーが再び有効になります。
4. 学校や会社の管理で変更できない場合は、管理者に自動ブロッカー設定を確認してください。

- [機種と One UI バージョン](https://www.samsung.com/us/support/answer/ANS10001639/)
- [機種と One UI の更新案内](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [自動ブロッカーと USB 制限](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Samsung 自動ブロッカーの 30 分後の再有効化](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [管理対象デバイスの Samsung 自動ブロッカーポリシー](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### ペアリングコードは出るが通知に入力欄がない

1. **設定 → 通知 → 詳細設定**で**アプリごとに通知カテゴリを管理**を有効にします。
2. **設定 → アプリ → adb toolbox → 通知 → 通知カテゴリ**で**ワイヤレスペアリングの検出**をオンにし、もう一度ペアリングします。通知がなければ、[コードは出るが通知がない場合](#pairing-notification-missing)を確認してください。

- [Samsung の通知カテゴリ設定](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### セキュリティフォルダ内の adb toolbox にペアリング通知が出ない

Samsung の**セキュリティフォルダ**内に adb toolbox をインストールしている場合です。

1. **セキュリティフォルダ → その他のオプション → 設定 → 通知 → アプリの通知**で、adb toolbox の通知が許可されているか確認します。
2. フォルダーのロック中だけ通知が消える場合は、ロックを解除して中の adb toolbox を開き、ペアリングします。

- [Samsung のセキュリティフォルダの通知対処](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### 「通知をミュート」をオンにすると、通知パネルにもペアリング通知が出ない

**通知をミュート**で**すべて非表示**か、通知パネルから隠す設定になっている場合です。

1. クイック設定の**通知をミュート**を長押しし、**通知をミュート中の許可 → アプリの通知**を開きます。
2. 通知を許可するアプリに adb toolbox を追加し、ペアリングを始めます。

- [Samsung の「通知をミュート」設定](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### 設定に切り替えると adb toolbox の検索が止まる

1. **設定 → バッテリー → バックグラウンドでの使用を制限 → ディープスリープ中のアプリ**を開きます。
2. 一覧に adb toolbox があれば、その一覧から外してからアプリを開き、ペアリングします。デバイスがまだ見つからなければ、[ペアリングサービスの検索が終わらない場合](#pairing-service-search)を確認してください。

- [Samsung のディープスリープアプリ設定](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### 使っていない間に再起動し、デバッグが切れる

勝手に再起動する場合は、デバイスケアの**必要に応じて再起動**や**スケジュールに従って再起動**を確認します。

1. **設定 → デバイスケア → 自動最適化 → 自動再起動**を開きます。
2. デバッグ中は**必要に応じて再起動**を一時的にオフにするか、予約時刻を後にずらします。
3. すでに再起動した場合は、ロックを解除し、**ワイヤレス デバッグ**を確認して接続し直します。

- [Samsung の自動最適化と再起動の説明](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### 画面ロックの PIN 入力後にデバッグが切れる

Android 16 で USB または固定 Wi-Fi ポートを使う場合です。

1. ロックを解除し、ホーム画面が出るまで待ってから adb toolbox で再接続します。
2. オンラインに戻ったら、操作を続けます。

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Samsung Galaxy S21 FE の機種情報と Android 16 説明書](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### メンテナンスモードに入ると元のアプリやファイルが見えない

One UI 5 以降。

1. 修理後、所有者が**設定 → デバイスケア → メンテナンスモード**から終了と再起動を選び、案内に従って本人確認を行います。
2. 再起動後、所有者のアカウントに戻り、adb toolbox で元のアプリとファイルを確認します。

- [Samsung のメンテナンスモード説明](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### メッセージアプリの複製で保存したファイルが adb toolbox で見つからない

Android 11 の Galaxy Note10+ では、**デュアルメッセンジャー（Dual Messenger**）でダウンロードしたファイルは別の場所に保存されます。

1. スマートフォンの**マイファイル → 内部ストレージ → DualApp → DCIM**でメッセージアプリのフォルダーを開きます。
2. マイファイルでコピーや共有ができれば、所有者アカウントの**Download**など通常のフォルダーに保存し、adb toolbox に戻って確認します。

- Samsung Galaxy Note10+

- [Samsung デュアルメッセンジャーの説明](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### 会社・学校が管理する Samsung で複数のアプリの画面を撮影できない

Android 8 以降で Knox Manage を使用し、管理者が画面キャプチャを禁止している場合です。

1. スマートフォンや仕事用プロファイルで通常の画面をいくつか開き、スマートフォン標準のスクリーンショット機能を試します。
2. 管理者が制限していると表示されたら、Knox Manage の画面キャプチャ設定を管理者に確認してください。

- [Samsung Knox Manage の画面キャプチャ設定](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### パソコンに接続したり USB の用途を変えたりするとデバッグが切れる

Galaxy S20（One UI 5.1、Android 13）はパソコンへの接続時、Galaxy S23（One UI 9、Android 17）は USB モードを**ファイル転送**へ変更したときに発生する場合があります。

1. スマートフォンがデバイス一覧に再び表示されるまで待ちます。
2. 接続し直してから操作を続けます。

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Samsung One UI 9 のバージョン情報](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX Station に載せたスマートフォンをパソコンでデバッグすると DeX が終了する

DeX Station ドックで DeX を実行中の場合です。

1. DeX を使い続ける場合は、スマートフォンと操作元のデバイスを同じ信頼できるネットワークに接続します。
2. ワイヤレス デバッグに対応していれば、Wi-Fi で操作を続けます。

- [Samsung DeX Station のデバッグ説明](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### 1 時間ロックしたままにすると、パソコンに接続しても充電しかできない

One UI 7 で**ロック中に USB 接続をブロック**が有効な場合です。1 時間ロックされると、新しい USB 接続が制限されます。

1. ロックを解除して接続し直すよう表示されたら、先にロックを解除します。
2. パソコンに接続し直し、USB デバッグが使えるか確認します。

- [Samsung One UI 7 のロック中の USB 制限](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### 省電力モードをオンにするとペアリングサービスが見つからない

**長エネスイッチ**が有効な場合です。

1. **長エネスイッチ**を一時的にオフにし、同じ Wi-Fi に接続したままにします。
2. adb toolbox に戻ってペアリングし直します。

- AQUOS sense8

- [AQUOS sense8 の省電力設定](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### 充電ドックから外してしばらくすると電源が自動で切れる

Android 14 で、**USB 省電力**（USB Power Saving）が、外部電源を外すと自動的に電源を切る設定になっている場合です。

1. 起動してロックを解除し、**設定 → バッテリー**で**USB 省電力**（USB Power Saving）を探します。
2. 外部電源を外した後の**自動電源オフ**（Automatic power OFF）を確認します。自分で設定した場合は、待ち時間を延ばすかオフにしてから adb toolbox で再接続します。

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro の USB 省電力設定](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal の USB 省電力設定](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### STAMINA をオンにして設定に切り替えるとペアリングサービスが見つからない

まず STAMINA がオンになっていて、アプリごとのバックグラウンドのバッテリー使用を設定できるか確認します。

1. **設定 → アプリ → adb toolbox → アプリのバッテリー使用量**を開きます。
2. **バックグラウンドでの使用を許可**をオンにし、**制限なし**を選んで adb toolbox からペアリングします。

- [Sony STAMINA の設定](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony のアプリバッテリー設定](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### USB モードの選択を求められる

1. 現在のモードのまま画面を閉じます。
2. **USB デバッグを許可しますか**？と表示されたら、自分のパソコンか確認して許可します。
3. パソコンのデバイス一覧に残っているか確認します。

- [Xperia の USB 接続説明](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### ビルド番号がなく、決定キーを押しても開発者向けオプションが出ない

Android 11 で、**ソフトウェア情報**に **SVN** がある場合です。

1. スマートフォンで**設定 → デバイス情報 → ソフトウェア情報**を開き、**SVN** にカーソルを合わせます。
2. 開発者モードが有効になったと表示されるまで、画面下の左ソフトキーを続けて押します。設定に戻り、**開発者向けオプション**が表示されるか確認します。

- TCL FLIP Go (4058W)

- [TCL FLIP Go の公式機種・サポート情報](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### 画面を消すとペアリングの検索が止まる

Jelly 2（Android 11）、Jelly Star（Android 13）が対象です。バッテリー最適化を変えても画面を消すと検索が止まる場合は、以下の 2 つの設定を確認してください。

1. **設定 → DuraSpeed** で adb toolbox のバックグラウンド実行を許可します。
2. **設定 → スマートアシスト → アプリブロッカー（App blocker**）で adb toolbox がブロックされていないことを確認し、ペアリングし直します。

- [Android 11 のバックグラウンドアプリ説明](https://www.unihertz.com/products/jelly-2)
- [Android 13 のバックグラウンドアプリ説明](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### 設定を開く、画面を消すと検索が止まる

バッテリーにバックグラウンド電源管理がある OriginOS が対象です。

1. adb toolbox だけが検索を停止する場合は、**設定 → バッテリー → バックグラウンド電源管理**で adb toolbox を選び、**バックグラウンドの高電力消費を許可**をオンにします。
2. **スリープモード**が Wi-Fi も切る場合は、**設定 → バッテリー**で一時的にオフにします。Wi-Fi に接続し直し、adb toolbox で再接続します。

- [vivo のバックグラウンド電力・ネットワーク設定](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo のスリープモードでの Wi-Fi 切断](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### モバイルデータに切り替わるとデバッグが切れる

OriginOS の**ネットワークアシスタント**で**データネットワークの自動切り替え**が有効な場合です。

1. **設定 → WLAN → ネットワークアシスタント**で**データネットワークの自動切り替え**を一時的にオフにします。元の Wi-Fi に接続し直し、adb toolbox を開いて再接続します。

- [vivo のデータネットワーク自動切り替えの対処法](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### パスワード画面のスクリーンショットが黒い

OriginOS 4（Android 14）で、セキュア入力や画面キャプチャ・録画の保護が有効な場合です。

1. スマートフォンでパスワードを入力し、その画面を離れてから撮影します。

- vivo S18

- [vivo S18 のシステム仕様](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB は接続済みだが、タップのシミュレーションが反応しない

一部の OriginOS・Funtouch OS 搭載機種には、**開発者向けオプション**に USB タップのシミュレーション設定があります。

1. **開発者向けオプション**で **USB タップのシミュレーション**をオンにし、もう一度タップしてみます。
2. 終了後は元の設定に戻してください。


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### セキュリティアプリで検査すると開発者向けオプションが消える

1. **デバイス情報**で OS または MIUI バージョンを繰り返しタップします。
2. **追加設定 → 開発者向けオプション**で **USB デバッグ**を確認します。
3. デバッグが終わるまで、再び検査や最適化を実行しないでください。

- [機種とシステムバージョン](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Xiaomi セキュリティアプリの機能](https://www.mi.com/global/support/faq/details/KA-507670/)
- [最適化後に開発者向けオプションが隠れる](https://www.mi.com/global/support/faq/details/KA-168765/)
- [開発者向けオプションを探す](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### コード入力直後にペアリングが失敗する

MIUI の通知設定に**通知の表示スタイル**があるか確認します。

1. 通知設定の**通知の表示スタイル**で、**Android 標準のスタイル**を選びます。
2. ペアリング画面を開き直し、新しい 6 桁のコードを通知に入力します。
3. **ワイヤレス デバッグ → ペア設定済みのデバイス**に新しい項目が出たら、adb toolbox で接続します。


<a id="xiaomi-network-switching"></a>

##### スマートフォンがネットワークを自動で切り替えるとデバッグが切れる

切断時にスマートフォンのネットワークが変わっていた場合は、**ネットワーク切り替え**を確認します。

1. **設定 → Wi-Fi → ネットワーク高速化**で**ネットワーク切り替え**を探します。
2. **ネットワーク切り替え**を一時的にオフにし、デバッグに使っていた信頼できる Wi-Fi に接続し直します。接続できなければ [Wi-Fi 変更・再起動後の再接続](#adb-reconnect-after-network)を確認してください。

- [Xiaomi のネットワーク切り替え説明](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### スマートフォンに接続できるが、キー入力のシミュレーションが反応しない

Android 12 で、開発者向けオプションに **USB デバッグ（セキュリティ設定**）がある場合です。

1. 開発者向けオプションで **USB デバッグ**と **USB デバッグ（セキュリティ設定**）をオンにします。
2. アカウントや SIM の確認を求められたら、先にスマートフォンの案内に従って確認を完了します。
3. 再起動後に adb toolbox で接続し直し、キー入力を試します。

- Mi 11X

- [Android 公式のデバイスデバッグ設定](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### スマートフォンに接続できるが、操作時に権限不足と表示される

**開発者向けオプション**で **USB デバッグ（セキュリティ設定**）を探します。

1. 開発者向けオプションで **USB デバッグ**と **USB デバッグ（セキュリティ設定**）を両方オンにします。
2. アカウントや SIM の確認を求められたら、画面の案内に従って確認を済ませます。
3. 接続し直して操作を試します。ほかのアプリの非公開ファイルは、引き続き Android に制限される場合があります。
4. キー入力のシミュレーションが反応しないままなら、スマートフォンを再起動します。接続し直して、キー入力が反応するか確認してください。


<a id="miui-debugging-sim-account"></a>

##### デバッグスイッチをオンにすると、ログインや SIM の挿入を求められる

一部の MIUI・HyperOS 搭載機種では、**USB デバッグ（セキュリティ設定）**や**USB 経由でインストール**をオンにすると、この確認画面が表示されます。

1. スマートフォンのインターネット接続を維持し、画面の案内に従って自分の Xiaomi アカウントにログインするか、自分の SIM が認識されていることを確認します。
2. **開発者向けオプション**に戻り、同じスイッチをもう一度オンにします。引き続き一時的に制限されていると表示される場合は、Xiaomi サポートに確認してください。

- [Xiaomi の USB インストール時の SIM 制限](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### 複製したアプリを開こうとすると、元のアプリが起動する

MIUI・HyperOS の**デュアルアプリ**が有効な場合です。

1. 接続先のスマートフォンのホーム画面で、デュアルアプリのマークがあるアイコンをタップします。
2. 複製側のアカウントが表示されたら、操作を続けます。

- [Xiaomi のデュアルアプリ説明](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android でユーザーを指定してアプリを起動する方法](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB は接続済みだが、USB 経由の APK インストールを拒否される

MIUI の**開発者向けオプション**に **USB 経由でインストール**があり、INSTALL_FAILED_USER_RESTRICTED が出る場合です。

1. APK の入手元を信頼できるか確認します。ロックを解除し、インストールの確認画面が出ていないか調べます。
2. **USB 経由でインストール**がオフならオンにして APK をインストールし直します。元のストアからインストールする方法もあります。
3. **USB 経由でインストール**をオンにするとログインや SIM 確認を求められる場合は、[ログインや SIM の挿入を求められる場合](#miui-debugging-sim-account)を確認してください。

- [Xiaomi の USB インストール制限](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### OS を選択

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### ファイアウォールがワイヤレス接続を拒否する

**ファイアウォール（Firewall**）で adb toolbox の Wi-Fi やバックグラウンド通信を制限したことがある場合は、その設定を確認します。

1. CalyxOS のファイアウォールを開き、adb toolbox に現在のネットワークの使用を許可してからペアリングし直します。

- [CalyxOS ファイアウォールのアプリ通信許可](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### ロック中は USB デバッグが始まらない

標準設定は、ロック中に新しい USB デバイスを制限します。ロック中の Fairphone 5 が新しい USB デバイスを許可する場合は、CalyxOS 6.4.1 以降に更新してください。

1. スマートフォンのロックを解除し、自分のパソコンに接続し直します。
2. ロック解除後も充電しかできない場合は、**設定 → セキュリティとプライバシー → USB 制限**（Restrict USB）が常に拒否になっていないか確認します。接続が許可されているのに確認画面が出なければ、[USB デバッグの許可が出ない場合](#usb-authorization-missing)を確認してください。

- [CalyxOS の標準 USB 制限](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 の USB 接続制限](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### ワイヤレス デバッグのクイック設定が消えた

Android 17 への更新後にタイルが消える場合があります。

1. **設定 → システム → 開発者向けオプション**で**ワイヤレス デバッグ**をオンにします。

- [Android のワイヤレス デバッグ設定](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### ネットワーク権限をオフにするとデバイスが見つからない

**ネットワーク**権限がないと、ローカルアドレスでもこのスマートフォンに接続できません。

1. Android の設定で adb toolbox の**アプリ情報**を開き、**ネットワーク**をオンにしてペアリングします。見つからなければ、[ペアリングサービスの検索が終わらない場合](#pairing-service-search)を確認してください。

- [GrapheneOS のネットワーク権限](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### ロック解除後も USB で充電しかできない

**USB-C ポート**が**充電のみ**になっていないか確認します。

1. **設定 → セキュリティ → 脆弱性対策 → USB-C ポート**（Settings → Security → Exploit protection → USB-C port）で、ポートのモードを確認します。
2. USB デバッグを使う場合は、標準の**ロック中は充電のみ**（Charging-only when locked）を選びます。スマートフォンのロックを解除してから、自分のパソコンに接続してください。確認画面が出なければ、[USB デバッグの許可が出ない場合](#usb-authorization-missing)を確認してください。

- [GrapheneOS の USB-C ポート設定](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## ワイヤレスペアリングに失敗する


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### ワイヤレス デバッグが見つからない

1. スマートフォンのコードによるペアリングは Android 11 以降が必要です。**設定 → デバイス情報**でバージョンを確認し、**開発者向けオプション**で**ワイヤレス デバッグ**を探します。
2. スマートフォンがテザリングの親機になっているだけ、または有線 LAN にしか接続していない場合は、まず信頼できる Wi-Fi に接続します。スイッチはあるが押せない場合は、[デバッグのスイッチがグレー、またはオンにできない場合](#debugging-switch-blocked)を確認してください。
3. スイッチがない場合は、[パソコンでワイヤレスデバッグを有効にする方法](open-wireless-debugging.md)を使えます。

- [Android のワイヤレスデバッグ説明](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### ペアリングサービスの検索が終わらない

1. まず接続先で**ペア設定コードによるデバイスのペア設定**を開き、そのままにします。adb toolbox を実行するスマートフォンの設定で、アプリのバックグラウンド実行を許可します。Android 17 以降でローカルネットワークへのアクセスを求められたら**許可**をタップします。以前拒否した場合は、adb toolbox のアプリの**権限**でローカルネットワーク権限を有効にしてください。
2. 別のデバイスに接続する場合は、両方を同じ信頼できる Wi-Fi に接続します。ゲスト Wi-Fi で相互通信が制限される場合は、別のネットワークに切り替えます。
3. スマートフォンにペアリング記録が残っている場合は、[ペアリング済みなのに接続できない場合](#adb-paired-no-connection)を確認してください。

- [Android のワイヤレスデバッグ説明](https://developer.android.com/tools/adb#wireless)
- [Android のローカルネットワーク権限](https://developer.android.com/privacy-and-security/local-network-permission)
- [ルーターのクライアント分離機能の説明](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### ペアリングコードは出るが通知がない

1. ロックを解除し、通知パネルを下にスワイプして adb toolbox のペアリング通知を探します。**通知のクールダウン**が有効な場合は、通知パネル内だけに表示されることがあります。
2. Android 13 以降は、**設定 → アプリ → adb toolbox → 通知**で通知を許可し、ペアリングし直します。
3. adb toolbox を停止したばかりなら、アプリを開き直します。プライベートスペースや仕事用プロファイル内にある場合は、先にロックを解除するかプロファイルを再開してからアプリを開きます。画面共有で通知の内容が隠れる場合は、共有を止めてからペアリングし直してください。

- [Android 13 の通知権限](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 の画面共有](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### コードが期限切れになる、入力直後に失敗する

1. **ワイヤレス デバッグ**に戻り、ペアリング画面を開き直します。
2. 画面は開いたままにします。このスマートフォンを通知でペアリングする場合は、新しい 6 桁のコードを入力します。通知がなければ[コードは出るが通知がない場合](#pairing-notification-missing)を確認してください。別のデバイスをペアリングする場合は、adb toolbox に新しいコードとペアリングポートを入力します。
3. 設定を閉じたり別の画面に切り替えたりするとペアリング画面が閉じる場合は、ペアリング画面を開き直し、[このスマートフォン](local-connection.md#section-2)か[別のデバイス](remote-connection.md#section-2)の手順に従います。

- [Android のワイヤレスペアリング手順](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## 切れた接続を復旧する


<a id="adb-background-disconnect"></a>

### 画面をロックするかアプリをバックグラウンドにすると接続が切れる

1. ロックを解除し、Wi-Fi 接続と**ワイヤレス デバッグ**が有効なことを確認して再接続します。
2. adb toolbox を離れるとすぐに切れる場合は、バッテリー設定でバックグラウンド実行を許可します。


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Wi-Fi を変えた、スマートフォンを再起動した

1. Android 標準のワイヤレス デバッグでは、ロックを解除して Wi-Fi に接続し、**ワイヤレス デバッグ**に現在表示された IP アドレスと接続ポートで再接続します。
2. 固定ポート 5555 で別のデバイスに接続する場合は、Wi-Fi 変更後の IP アドレスを確認します。再起動後は通常、ポートを開き直します。通知で設定した場合は[このスマートフォンへの再接続](local-connection.md#tcpip-reconnect)、パソコンで設定した場合は[パソコンでの設定手順](open-wireless-debugging.md#after-restart)に従ってください。

- [Android のワイヤレスデバッグの対処法](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### ペアリング済みだが接続できない

1. ペアリング記録が残っていれば、**ワイヤレス デバッグ**に現在表示されている IP アドレスと接続ポートを使います。このスマートフォンに接続する場合は[このスマートフォンへの再接続手順](local-connection.md#connection-check)、別のデバイスに接続する場合は[リモート再接続手順](remote-connection.md#already-paired)に従ってください。
2. VPN を有効にしたときだけ失敗する場合は、ローカルネットワークへのアクセスを許可しているか確認します。
3. 許可エラーが出る場合や以前のペアリングがない場合は、ペアリングし直します。adb toolbox のアプリデータを消去した場合は、接続先で古いペアリングを削除してからやり直してください。

- [Android のワイヤレスデバッグの対処法](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## ADB の権限制限


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### デバッグのスイッチがグレー、またはオンにできない

1. ゲストなど別のユーザーなら、所有者のプロファイルに戻ってから**開発者向けオプション**を開きます。
2. 保護者、学校、会社が管理するデバイスは、デバッグを許可できるか保護者や管理者に確認してください。

- [Android のデバイス管理による制限](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Android の Family Link 設定](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### 接続済みでも操作に必要な権限がない

1. かばんのアイコンがあるアプリだけで問題が出る場合は、仕事用プロファイルでデバッグが許可されているか管理者に確認してください。
2. システムアプリを無効化、削除できない場合は、スマートフォンの**設定 → アプリ**で**無効にする**や**アンインストール**を探します。ファイルやスクリーンショットの問題は、[一部のファイルを読めない、スクリーンショットが黒くなる場合](#adb-files-and-screenshots)を確認してください。
3. 数字は入力できても中国語や絵文字が入力できない場合は、adb toolbox の**テキスト入力モード（デフォルト**）に戻して入力し直します。

- [Android の仕事用プロファイルのデバッグ制限](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### 一部のファイルを読めない、スクリーンショットが黒くなる

1. 再起動直後は、一度ロックを解除してから共有ストレージを読み取ります。別のユーザーや仕事用プロファイルのファイルは、そのプロファイルに切り替え、許可されていれば元のアプリから共有・エクスポートします。切り替えるだけで ADB にアクセス権限が与えられるわけではありません。
2. Android 11 以降では、adb toolbox の**ローカルファイル**から他のアプリの `Android/data` フォルダーを開けません。元のアプリからエクスポートしてください。
3. スクリーンショットが黒くなる場合は、スマートフォンのホーム画面に戻ってもう 1 枚撮影します。ホーム画面を正常に撮影できたら、元のアプリに戻り、必要な内容を共有またはエクスポートできるか確認してください。

- [Android の保護された画面のキャプチャ制限](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android のユーザー間のストレージ制限](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### APK のインストールや更新ができない

1. adb toolbox に出たエラーコードを以下から探してください。インストール確認が表示されたら、アプリ名と APK の入手元を確認してください。

<a id="apk-signature-mismatch"></a>

#### 署名が一致しない

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

新しいインストールファイルとインストール済みアプリの署名が異なります。元のアプリストアで更新するか、配布元に同じ署名のインストールファイルを依頼してください。先にアンインストールする必要がある場合は、アプリデータをバックアップします。

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Android バージョンが合わない

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK は、インストールファイルがより新しい Android を必要とすることを示します。スマートフォンの現在のシステムに対応したバージョンに替えてください。DEPRECATED_SDK_VERSION は、古い Android 向けに開発されたアプリをシステムが拒否したことを示します。アプリの配布元から新しいバージョンをダウンロードしてください。

<a id="apk-missing-split"></a>

#### インストールファイルが不足している

- `INSTALL_FAILED_MISSING_SPLIT`

複数のインストールファイルで構成されたアプリで、一部のファイルが不足しています。元のアプリストアからインストールするか、アプリの配布元に必要なインストールファイル一式を依頼してください。

<a id="apk-version-downgrade"></a>

#### 古い APK で新しいバージョンを上書きできない

- `INSTALL_FAILED_VERSION_DOWNGRADE`

スマートフォンに入っているアプリより APK が古い状態です。同じか新しいバージョンを入手してください。

<a id="apk-verification-failed"></a>

#### インストールの検証に失敗した

- `INSTALL_FAILED_VERIFICATION_FAILURE`

インストールファイルがシステムの検証を通過していません。まずスマートフォンの表示を確認し、元のアプリストアやアプリの配布元からインストールファイルを入手してください。

<a id="apk-install-confirmation-cancelled"></a>

#### インストールの確認をキャンセルした

- `INSTALL_FAILED_ABORTED: User rejected permissions`

スマートフォンがインストールを拒否しました。ロックを解除して試し直し、確認画面が出たらアプリ名を確認して許可してください。

- [Android アプリの更新ルール](https://developer.android.com/google/play/app-updates)
- [アプリに必要な Android の最低バージョン](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14 からの古いアプリのインストール制限](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle の分割 APK 要件](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect](https://support.google.com/googleplay/answer/2812853)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## USB デバッグが使えなくなる


<a id="usb-authorization-missing"></a>

### 「USB デバッグを許可しますか？」が出ない

1. ロックを解除し、**開発者向けオプション**で **USB デバッグ**がオンか確認します。許可済みのパソコンでは確認画面が出ない場合があります。パソコンの Open Wireless Debugging の一覧に **Ready（準備完了**）と表示されていれば、そのまま続行できます。
2. USB メモリーやキーボードなどをスマートフォンから外します。会社や学校が管理し、スイッチがグレーになっている場合は、USB データ転送を許可できるか管理者に確認してください。


<a id="usb-locked-charge-only"></a>

### ロック中は充電しかできない

1. ロックを解除し、パソコンが認識するか確認します。


<a id="usb-mode-disconnect"></a>

### USB モードを変えた後に接続が切れる

1. ロックを解除し、切断前の USB モードに戻します。
2. 許可画面が出たら自分のパソコンか確認し、**許可**をタップします。画面が出ない場合は、[USB デバッグの許可が出ない場合](#usb-authorization-missing)を確認してください。


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

[テレビ接続ガイドの対処法](android-tv.md#aurzen-boom-air-debugging-toggle-stale)を確認してください。

<a id="samsung-older-adb-detection"></a>

[パソコンで接続できない場合の対処法](open-wireless-debugging.md#samsung-older-adb-detection)を確認してください。

<a id="tcl-google-tv-debug-port-unavailable"></a>

[テレビ接続ガイドの対処法](android-tv.md#tcl-google-tv-debug-port-unavailable)を確認してください。

<a id="chromebook-144-develop-android-apps-missing"></a>

[パソコンで接続できない場合の対処法](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing)を確認してください。

<a id="managed-chromebook-adb"></a>

[パソコンで接続できない場合の対処法](open-wireless-debugging.md#managed-chromebook-adb)を確認してください。

<a id="waydroid-default-bridge-adb"></a>

[パソコンで接続できない場合の対処法](open-wireless-debugging.md#waydroid-default-bridge-adb)を確認してください。

<a id="chromebook-usb-debugging-port"></a>

[パソコンで接続できない場合の対処法](open-wireless-debugging.md#chromebook-usb-debugging-port)を確認してください。
