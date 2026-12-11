<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Ayusin ang ADB na koneksyon at mga problema sa pahintulot

Hanapin ang iyong device ayon sa brand o modelo, o i-troubleshoot ang error na nakikita mo. Humingi ng tulong sa mga nawawalang switch sa pag-debug, nabigong pagpapares, mga naputol na koneksyon, at mga error sa pahintulot.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Hanapin ang iyong device](#device-brands)
  - [Pumili ng tatak](#choose-debugging-brand)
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
  - [Pumili ng operating system](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Mga problema sa pagpapares ng wireless](#wireless-pairing)
  - [Nawawala ang wireless debugging](#wireless-setting-missing)
  - [Ang adb toolbox ay natigil sa paghahanap ng serbisyo sa pagpapares](#pairing-service-search)
  - [Nakikita ang code ng pagpapares, ngunit walang notification](#pairing-notification-missing)
  - [Mag-e-expire o mabibigo kaagad ang code ng pagpapares](#pairing-code-fails)
- [Kapag bumaba ang koneksyon](#reconnect-adb)
  - [Nadidiskonekta ang device kapag nagla-lock ang screen o napupunta ang app sa background](#adb-background-disconnect)
  - [Inilipat mo ang Wi-Fi network o na-restart ang telepono](#adb-reconnect-after-network)
  - [Nakapares ang device ngunit hindi kumonekta](#adb-paired-no-connection)
- [ADB mga problema sa pahintulot](#adb-permissions)
  - [Ang debugging switch ay kulay abo](#debugging-switch-blocked)
  - [Kumokonekta ang device, ngunit tinatanggihan ang isang aksyon](#adb-operation-denied)
  - [Hindi mabubuksan ang mga file o lumabas na itim ang mga screenshot](#adb-files-and-screenshots)
  - [Ang isang APK ay hindi mag-i-install o mag-a-update](#adb-apk-installation)
    - [Hindi magkatugma ang mga lagda](#apk-signature-mismatch)
    - [Hindi tugmang bersyon ng Android](#apk-android-version)
    - [Hindi kumpletong installer](#apk-missing-split)
    - [Hindi mapapalitan ng mas lumang APK ang naka-install na bersyon](#apk-version-downgrade)
    - [Nabigo ang pag-verify sa pag-install](#apk-verification-failed)
    - [Tinanggihan ang pag-install](#apk-install-confirmation-cancelled)
- [Humihinto sa paggana ang USB debugging](#usb-debugging)
  - [Walang “Pahintulutan ang USB debugging?” prompt](#usb-authorization-missing)
  - [Nagcha-charge lang ang telepono kapag naka-lock](#usb-locked-charge-only)
  - [Bumaba ang koneksyon pagkatapos baguhin ang USB mode](#usb-mode-disconnect)

Hindi mahanap ang USB debugging o Wireless debugging? Tingnan ang [brand ng iyong device](#device-brands). Kung hindi ka makakonekta, magsimula sa [wireless na pagpapares](#wireless-pairing). Tingnan ang [pagbaba ng koneksyon](#reconnect-adb) o [mga error sa pahintulot](#adb-permissions) kung mangyari ang problema pagkatapos mong kumonekta.

<a id="device-brands"></a>

## Hanapin ang iyong device


<a id="choose-debugging-brand"></a>

### Pumili ng tatak

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Hindi makahanap ang computer ng Fire tablet kahit na naka-on ang USB debugging

Ang Fire OS 7 na may USB ay nakatakda sa **Camera (PTP)** o ibang mode.

1. Hilahin pababa ang notification shade, i-tap ang USB notification, at piliin ang **File transfer (File transfer)**. Kung walang notification, pumunta sa **Settings → Device Options → Developer Options → USB computer connection**.
2. Kapag tinanong **Pahintulutan ang pag-debug ng USB?**, tingnan kung para ito sa sarili mong computer bago ito payagan.

- [Gabay sa koneksyon ng Amazon's Fire tablet ADB](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Hindi makita ng computer ang telepono na may accessory na nakasaksak sa side port

Kapag ang parehong USB-C port ay ginagamit, ang side port ay karaniwang inuuna. Ang ilalim na port ay maaaring may limitadong pag-andar.

1. I-unplug ang accessory mula sa gilid na USB-C port at iwanan lamang ang data cable ng computer na nakakonekta sa ibabang port.
2. Tingnan kung lalabas na ngayon ang telepono sa listahan ng device ng computer.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Gabay sa dalawang USB-C port ng ASUS](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Ang pag-tap sa build number ay hindi naa-unlock ang mga opsyon ng Developer

Android 14, bersyon ng system 2.4.8.

1. Sa Bigme app store, pumunta sa **System → Settings** at i-update ang Settings app.
2. Bumalik sa **Tungkol sa telepono**, i-tap muli ang build number, at tingnan kung lalabas ang **Developer options (Developer options)**.

- Bigme HiBreak Pro

- [Mga detalye ng system ng HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### Hihinto ang pagtuklas ng pagpapares kapag lumipat ka sa adb toolbox

Android 14, firmware na 3.0.6, na may **Background App Refresh** na available sa Mga Setting.

1. Pumunta sa **Settings → Background App Refresh** at payagan ang adb toolbox na tumakbo. Buksan muli ang adb toolbox at ipares muli.

- Bigme HiBreak Pro Color

- [Mga detalye ng sistema ng HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Nadidiskonekta ang Wi-Fi kapag natutulog ang e-reader

Android 12.

1. Sa ilalim ng **Settings → Power**, taasan ang pagkaantala bago madiskonekta ang Wi-Fi habang natutulog. Maaari mo ring panatilihing gising ang screen habang nagde-debug.
2. Gisingin ang reader at tingnan kung nakakonekta ang Wi-Fi at naka-on ang **Wireless debugging (Wireless debugging)** bago muling kumonekta sa adb toolbox.

- Note Air3 C

- [BOOX power at mga setting ng pagtulog](https://help.boox.com/653d4/bf180/f6bee)
- [Opisyal na mga detalye ng BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### Magre-restart ang adb toolbox kapag lumipat ka pabalik mula sa Mga Setting

Android 15 sa isang build na mas luma sa FP5.VT2P.C.089.

1. Pumunta sa **Settings → System → System update** at i-install ang FP5.VT2P.C.089 o mas bago.
2. Pagkatapos mag-restart ang telepono, ipares muli sa adb toolbox.

- Fairphone 5

- [Mga tala sa paglabas ng Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Hindi makakonekta ang wireless na pag-debug sa 6 GHz Wi-Fi

Fairphone 5 running stock Android 15 sa isang build na mas luma sa FP5.VT31.C.114. Inaayos ng build na iyon ang isyu.

1. Ilagay ang parehong device sa parehong pinagkakatiwalaang 2.4 GHz o 5 GHz network, pagkatapos ay ipares muli.
2. Upang gamitin ang 6 GHz, pumunta sa **Settings → System → System update** at i-install ang FP5.VT31.C.114 o mas bago.

- [Fairphone 5 fix para sa 6 GHz Wi-Fi](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### Naka-on ang USB debugging, ngunit nagcha-charge lang ang telepono

Sa /e/OS 4.2, **Paghigpitan ang USB** sa ilalim ng **Trust** ay nakatakdang palaging tanggihan ang USB na koneksyon.

1. Pumunta sa **Settings → Security at privacy → Higit pang seguridad at privacy → Trust** at suriin ang **Restrict USB**.
2. Sa iyong sariling telepono, maaari mong pansamantalang payagan ang USB habang naka-unlock. I-unlock ang telepono at tingnan kung nakikita ito ng computer. Ibalik ang iyong orihinal na setting kapag tapos ka na.

- Fairphone 5

- [Suporta sa Fairphone 5 /e/OS](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Walang USB debugging prompt pagkatapos piliin ang File transfer

Android 15.

1. Pumunta sa **Mga opsyon ng developer → Default na configuration ng USB (Developer options → Default USB configuration)** at piliin ang **Walang paglilipat ng data (No data transfer)**.
2. Panatilihing naka-unlock ang telepono. Kung hihilingin nito ang **Pahintulutan ang USB na pag-debug?**, tingnan kung ito ay para sa iyong sariling computer bago ito payagan.

- Fairphone 6 (The Fairphone Gen. 6)

- [Mga sinusuportahang Android na bersyon para sa Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### Mawawala ang notification ng pagpapares pagkatapos i-clear ang memory

Ang bersyon ng au ay tumatakbo sa Android 16.

1. Muling buksan ang adb toolbox at simulan muli ang pagpapares.
2. Iwanang nakasara ang **メモリクリーナー** (Memory Cleaner) hanggang sa mailagay mo ang code ng pagpapares.

- arrows We2

- [arrow We2 manwal ng gumagamit](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Nasa Fastboot mode ang telepono at hindi ito nakikita ng ADB

1. Gamitin ang mga volume button para i-highlight ang **Start** at pindutin ang power button.
2. Kapag nagsimula na ang Android, i-unlock ang telepono, tingnan ang mga switch sa pag-debug, at muling kumonekta.

- [Android Fastboot na gabay sa mode](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### Hindi lumalabas ang notification sa pagpapares kung naka-on ang Extreme Battery Saver

Isang Pixel 3 o mas bago na sumusuporta sa Extreme Battery Saver.

1. Pumunta sa **Settings → Battery → Battery Saver → Extreme Battery Saver**.
2. Piliin ang adb toolbox bilang isang app na maaaring patuloy na tumakbo, pagkatapos ay simulan ang pagpapares.

- [Mga setting ng Pixel Extreme Battery Saver](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Magsasara ang keyboard sa sandaling i-tap mo ang notification ng pagpapares

Ang telepono ay nagpapatakbo ng Android 14 at may naka-install na Edge Gestures.

1. I-pause ang Edge Gestures. Palawakin ang notification ng pagpapares ng adb toolbox at ilagay ang anim na digit na code sa field ng text nito.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Nabigo ang code ng pagpapares sa Wi-Fi 7

Android 15 na may Wi-Fi 7 gamit ang parehong 5 GHz at 6 GHz band.

1. Ilagay ang telepono sa pinagkakatiwalaang 2.4 GHz network ng router. Kung nagpapares ka mula sa isa pang device, ilagay ito sa parehong network.
2. Magbukas ng bagong dialog ng pagpapares sa telepono at gamitin ang bagong anim na digit na code nito.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Ang telepono ay ipinares ngunit hindi kumonekta

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Tingnan ang build number sa ilalim ng **Mga Setting → Tungkol sa telepono**.
2. Kung tumugma ang build number, i-install ang anumang available na update sa system at ipares muli.

- [Android 17 QPR1 Beta 4 na mga tala sa paglabas](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Nadidiskonekta ang pag-debug pagkatapos i-tap ang mabilisang setting ng Wi-Fi

Sa Android 17 (CP3A.261005.005), maaaring i-drop ng telepono ang nakaraang network kahit na naka-on pa rin ang Wi-Fi.

1. Pindutin nang matagal ang mabilisang setting ng Wi-Fi upang buksan ang listahan ng network.
2. Sumali muli sa pinagkakatiwalaang Wi-Fi network kung saan ka nagde-debug. Kapag ipinakita nito ang **Connected**, suriin muli ang address sa ilalim ng **Wireless debugging (Wireless debugging)**.

- Google Pixel 10a

- [Mga setting ng koneksyon ng Pixel Wi-Fi](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Mawawala ang iyong mga app o file sa Repair Mode

Isang sinusuportahang Pixel na may update sa Disyembre 2023 Android 14 o mas bago.

1. Pagkatapos ng pagkumpuni, maaaring lumabas ang may-ari sa pamamagitan ng **Mga Setting → System → Repair mode** at i-verify ang kanilang pagkakakilanlan kapag na-prompt.
2. Pagkatapos mag-restart ang telepono, buksan ang adb toolbox at tingnan ang mga orihinal na app o file.

- [Gabay sa Pixel Repair Mode](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### Hindi mai-install ang 32-bit APK

Ang dalawang modelong Pixel na ito ay sumusuporta lang sa 64-bit na app mula noong orihinal na inilabas ang Android 13. Maaaring mabigo ang 32-bit APK sa INSTALL_FAILED_NO_MATCHING_ABIS.

1. Hilingin sa publisher ng app ang isang release na 64-bit at i-install ang bersyong iyon.

- Google Pixel 7
- Google Pixel 7 Pro

- [Pagiging tugma ng 64-bit na app sa Android](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### May lalabas na babala sa likido o debris at hindi makita ng computer ang telepono

1. I-unplug ang USB cable. Kung basa ang port, i-off ang telepono at hayaang matuyo ito sa temperatura ng kuwarto.
2. Ikonekta muli ang computer kapag sinabi ng Android na ligtas na gamitin ang USB port.

- [Tulong sa babala ng Pixel USB port](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Nabigo ang mga bagong USB na koneksyon habang naka-lock ang telepono

Android 16 o mas bago na may **USB Protection** na pinagana sa ilalim ng Advanced na Proteksyon.

1. I-unlock ang iyong telepono, pagkatapos ay muling ikonekta ito sa iyong computer.

- [Mga modelo ng pixel at petsa ng paglabas](https://support.google.com/pixelphone/answer/15738422)
- [Mga bersyon ng Android na may Proteksyon ng USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Proteksyon ng USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Ang tungkol sa telepono ay walang build number na maaari mong i-tap

Ang stock ng Hisense na Android 11.

1. Pumunta sa **Mga Setting → Tungkol sa telepono** at i-tap ang **Bersyon ng kernel** nang paulit-ulit hanggang sa paganahin ng telepono ang Developer mode.
2. Bumalik sa Mga Setting at buksan ang **Mga pagpipilian sa developer (Developer options)** upang mahanap ang mga switch sa pag-debug.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Nawawala ang mga opsyon ng developer kapag naka-set up ang device para sa isang bata

Magic UI 4–6 o MagicOS 7–11, na naka-enable ang child mode sa Digital Balance sa isang telepono o tablet.

1. Buksan ang **Digital Balance** sa Mga Setting at tingnan kung naka-on ang child mode.
2. Hilingin sa magulang na kumpirmahin kung pinapayagan ang pag-debug. Gumamit ng ibang device kung kailangang manatili sa lugar ang mga proteksyon ng bata.

- [HONOR mga paghihigpit sa child mode at mga sinusuportahang bersyon](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR Mga paghihigpit sa device ng Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Nawawala ang wireless debugging sa mga opsyon ng Developer

HONOR 50 sa Magic UI 5.0 o HONOR X30 sa Magic UI 6.1 (Android 12).

1. Suriin ang bersyon sa ilalim ng **Mga Setting → Tungkol sa telepono**. Sa HONOR 50, hanapin ang MagicOS 7.0 o mas bago sa ilalim ng **System & updates → Software update**.
2. Kung nawawala pa rin ang switch pagkatapos mag-update, [i-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### Ang unang koneksyon ay nagpapakita ng "Hindi awtorisado" pagkatapos ng pagpapares

Android 14 kapag gumagamit ng awtomatikong natuklasang address.

1. Tingnan kung lumalabas pa rin ang tala sa **Mga ipinares na device**. Bumalik sa **Wireless debugging (Wireless debugging)** at tandaan ang kasalukuyang IP address at connection port.
2. Ilagay ang address at port nang manu-mano sa adb toolbox. Kung ang unang koneksyon ay hindi awtorisado, subukang muli gamit ang parehong mga detalye.
3. Kung hindi pa rin ito kumonekta, [i-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md) at gumamit ng nakapirming port.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### Bumababa ang Wi-Fi kapag naka-off ang screen

Magic UI 4–6 o MagicOS 7–11 na may **Manatiling konektado habang natutulog** sa Mga Setting.

1. Maghanap sa Mga Setting para sa **Manatiling konektado habang natutulog**, i-on ito, pagkatapos ay muling kumonekta sa adb toolbox.

- [HONOR Wi-Fi mga setting ng pagdiskonekta at mga sinusuportahang bersyon](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR access sa network habang natutulog](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Isinasara ng Android ang app kapag nag-off ang screen o napunta ang app sa background

Ang MagicOS na may **App launch** na available at ang adb toolbox ay awtomatikong pinamamahalaan pa rin.

1. Maghanap sa Mga Setting para sa **Paglunsad ng app**, hanapin ang adb toolbox, at i-off ang **Awtomatikong Pamahalaan**.
2. I-on ang **Run in background**. Muling buksan ang adb toolbox at i-lock muli ang screen upang suriin.

- [HONOR mga setting ng background app](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Naka-on ang wireless na pag-debug pagkatapos ng pag-restart, ngunit hindi makakonekta ang telepono

MagicOS 11 (Android 17).

1. I-unlock ang telepono at muling sumali sa pinagkakatiwalaang Wi-Fi network na ginamit mo para sa pag-debug.
2. Pumunta sa **Developer options → Wireless debugging** at i-off ito at i-on muli. Muling kumonekta sa adb toolbox gamit ang kasalukuyang address at port.

- HONOR Magic8 Pro (BKQ-N49)

- [HONOR Magic8 Pro na mga modelo at update](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Nawawala ang iyong mga file sa Maintenance Mode

Sa mga sinusuportahang bersyon ng Magic UI o MagicOS, itinatago ng Maintenance Mode ang personal na data ng may-ari habang nagkukumpuni.

1. Pagkatapos ng repair, maaaring pumunta ang may-ari sa **My HONOR → Services → More → Device repair → Maintenance mode**.
2. I-back up ang anumang mga file na ginawa sa panahon ng pag-aayos na gusto mong panatilihin. I-off ang Maintenance Mode, i-unlock ang device kapag na-prompt, pagkatapos ay muling kumonekta sa adb toolbox.

- [HONOR Maintenance Mode: mga hakbang sa paglabas at mga sinusuportahang bersyon](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Paano pinoprotektahan ng HONOR Maintenance Mode ang personal na data](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### Nakakonekta ang USB, ngunit walang prompt sa pag-debug

Ang MagicOS 7.0 na may USB ay nakatakda sa **Sisingilin lamang**.

1. Tiyaking naka-on ang **USB debugging (USB debugging)**. Kung available ang **Pinagmulan ng audio** sa ilalim ng **Mga opsyon ng developer → Piliin ang USB Configuration**, subukan itong pansamantalang piliin.
2. Kapag lumabas ang debugging prompt, kumpirmahin na para ito sa iyong sariling computer at i-tap ang **Allow (Allow)**. Suriin ang listahan ng device. I-restore ang iyong orihinal na USB mode kapag tapos ka na.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### Ang USB na pag-debug ay nag-o-off pagkatapos mong umalis sa mga opsyon ng Developer o hayaan ang telepono na idle

1. Sa **Mga opsyon ng developer (Developer options)**, i-on ang **Allow ADB debugging in charge only mode**.
2. I-on muli ang **USB debugging (USB debugging)** at tingnan kung nahanap ng computer ang telepono.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### Nawawala ang wireless debugging sa mga opsyon ng Developer

Ilang release ng EMUI 10–13, EMUI 15.0, at HarmonyOS 2–4, at EMUI 14.2 sa Mate X3.

1. Buksan ang **Settings → About phone** at tandaan ang buong build number. Ihambing ito sa mga gabay ng Huawei sa ibaba.
2. Kung walang wireless pairing switch ang bersyong iyon, inirerekomenda ng Huawei ang USB na pag-debug gamit ang data cable at computer.

- [Mga bersyon ng Huawei na walang Wireless debugging switch](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Impormasyon ng Huawei Mate X3 para sa EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Hindi available sa child mode ang mga opsyon ng developer o USB debugging

Naka-enable ang child mode sa Digital Balance sa Huawei phone o tablet.

1. Hilingin sa magulang na kumpirmahin kung pinapayagan ang pag-debug sa device na ito.

- [Pag-troubleshoot ng switch ng pag-debug ng Huawei USB](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### Ang HarmonyOS NEXT ay hindi nagpapakita ng Android wireless pairing code

Hindi makakonekta ang adb toolbox sa pamamagitan ng ADB sa mga teleponong gumagamit ng HarmonyOS NEXT. Gumagamit ang mga device na ito ng HDC para sa pag-debug.

1. Suriin ang bersyon ng system sa ilalim ng **Mga Setting → Tungkol sa telepono**.
2. Kung ang pag-tap sa **Developer options (Developer options)** sa Zhuoyitong ay walang magagawa at walang anim na digit na code, gumamit ng Android device na sumusuporta sa ADB.

- [Mga modelo at bersyon ng system](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Mga modelo at bersyon ng produkto](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB at HDC suporta ng operating system](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC gabay sa pag-debug](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Gabay sa compatibility ng HarmonyOS app ng Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Hihinto ang pagtuklas ng pagpapares kapag lumipat ka sa Mga Setting

EMUI 9.0 o mas bago na may **App launch** sa system manager.

1. Buksan ang **Optimizer → Paglunsad ng app** at hanapin ang adb toolbox.
2. Pamahalaan ang app nang manu-mano at payagan itong tumakbo sa background. Pagkatapos ay bumalik sa adb toolbox at ipares.

- [Mga setting ng background app ng Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Lilipat ang telepono sa mobile data at ibinabagsak ang pag-debug kapag mahina ang Wi-Fi

Ang telepono ay mayroong **Wi-Fi+** sa Mga Setting.

1. Magbukas ng higit pang mga opsyon sa ilalim ng **Mga Setting → Wi-Fi** at hanapin ang **Wi-Fi+**.
2. Pansamantalang i-off ang **Wi-Fi+** at muling sumali sa pinagkakatiwalaang Wi-Fi network na ginamit mo para sa pag-debug. Kung kinakailangan, tingnan ang [paano muling kumonekta pagkatapos ng pagbabago o pag-restart ng Wi-Fi](#adb-reconnect-after-network).

- [Gabay sa Huawei Wi-Fi+](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Gumagana pa rin ang mga opsyon ng developer, ngunit nawawala ang iyong mga app at file

Aktibo ang Maintenance Mode sa isang Huawei phone o tablet. May ganitong setting ang ilang EMUI 12–15 device.

1. Pagkatapos ng pagkumpuni, maaaring buksan ng may-ari ang **Maintenance mode (Maintenance mode)** na notification at piliin ang **Isara**. Ang isa pang landas ay **My HUAWEI → Support → Quick services → More → Maintenance mode**.
2. I-back up ang anumang mga file na gusto mong panatilihin mula sa Maintenance Mode bago ka lumabas. Ilagay ang PIN, pattern, o password ng iyong lock screen kapag na-prompt, pagkatapos ay muling kumonekta.

- [Mga paghihigpit sa Huawei Maintenance Mode sa mga app at file](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Huawei Maintenance Mode at mga sinusuportahang bersyon ng EMUI](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### Maaaring kumonekta ang HiSuite, ngunit hindi mahanap ng tool ng ADB ng computer ang telepono

Nalalapat ito kung nakakonekta ang HiSuite sa pamamagitan ng HDB at sinusuportahan din ng telepono ang USB debugging.

1. Ang setting ng HDB ng HiSuite ay hiwalay sa **USB debugging (USB debugging)**. Sa telepono, i-on ang **USB debugging (USB debugging)** sa **Developer options (Developer options)**.
2. Kapag nagtanong ang telepono ng **Allow USB debugging?**, i-verify na ito ay para sa sarili mong pinagkakatiwalaang computer, pagkatapos ay i-tap ang **Allow (Allow)**.

- [Gabay sa koneksyon ng Huawei HiSuite HDB at ADB](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### Ang ADB ay hindi gumagana sa charge-only mode

Ang telepono ay nagpapatakbo ng bersyon ng EMUI o HarmonyOS 4.x na sumusuporta sa ADB. Hanapin sa **Mga opsyon ng developer (Developer options)** para sa setting na nagbibigay-daan sa ADB na pag-debug sa charge-only mode.

1. Sa **Developer options (Developer options)**, i-on ang setting na nagbibigay-daan sa ADB debugging sa **Charge only** mode.
2. Tingnan kung naka-on ang **USB debugging (USB debugging)**.

- [Mga modelo at bersyon ng system](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [ADB debugging sa charge-only mode](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Humihingi ng pahintulot ang telepono sa unang pagkakataong mag-install ka ng APK sa pamamagitan ng ADB

XOS 16 (Android 16).

1. Basahin ang **I-install sa pamamagitan ng USB** na prompt sa telepono kung saan mo ini-install ang app. Kumpirmahin na sinimulan mo ang pag-install.
2. Kung pinagkakatiwalaan mo ang pinagmulan ng APK, kumpirmahin sa telepono. Pagkatapos ay bumalik sa adb toolbox para tingnan ang resulta.

- Infinix HOT 60 Pro+ (X6886)

- [Availability ng pag-update ng XOS 16 para sa Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### Nakakonekta ang ADB, ngunit tinanggihan ng telepono ang pag-install ng APK

Modelong X678B na tumatakbo sa Android 14.

1. Tingnan kung available ang app sa app store.
2. Kung available lang ang app bilang isang APK, tiyaking nakuha mo ito mula sa publisher. Buksan ito sa file manager sa telepono kung saan mo gustong i-install ito. Kung naka-block pa rin ito, basahin ang prompt at humingi sa publisher ng isang katugmang bersyon.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### Humihinto ang app sa paghahanap ng serbisyo sa pagpapares kapag lumipat ka sa Mga Setting

Kung hihinto ang pagtuklas kapag lumipat ka sa Mga Setting, hanapin ang **Mataas na pagkonsumo ng kuryente sa background** o pamamahala ng power sa background sa mga setting ng baterya. May ganitong opsyon din ang ilang OriginOS 6 device.

1. Pumunta sa **Mga Setting → Baterya** at buksan ang setting para sa paggamit ng kuryente sa background. Payagan ang adb toolbox na tumakbo sa background, pagkatapos ay simulan muli ang pagpapares.


<a id="iqoo-usb-simulated-touch"></a>

##### Ang mga pag-tap na ipinadala sa USB ay walang ginagawa

Ang ilang OriginOS o Funtouch OS phone ay may USB tap simulation option sa **Developer options (Developer options)**.

1. I-on ang **USB simulated tap** sa **Developer options (Developer options)** at subukang mag-tap muli.
2. I-restore ang orihinal na setting kapag tapos ka na.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Hindi available ang mga opsyon ng developer o USB debugging sa isang pinamamahalaang telepono

Kung pinamamahalaan ang iyong telepono gamit ang Kyocera Device Control 6.0, maaaring i-disable ng administrator ang mga opsyon sa Developer o USB debugging. Maaari din itong makaapekto sa isang DuraForce EX na tumatakbo sa Android 13–15.

1. Kung hindi mo mabuksan ang **Developer options (Developer options)**, hilingin sa administrator na suriin ang **Disable debugging features** (デバッグ機能の無効化) sa Device Control.
2. Kung USB debugging lang ang hindi available, hilingin sa administrator na suriin ang **Disable USB debugging** (USB デバッグの無効化) sa ilalim ng USB restrictions.

- [Mga device at system na sinusuportahan ng Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Mga patakaran sa pag-debug ng Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### Hindi makita ng computer ang tablet na may parehong USB-C port na ginagamit

Kung ang parehong USB-C port ay may mga accessory o cable na nakasaksak, binibigyang-priyoridad ng tablet ang 10 Gbps port sa gilid.

1. I-unplug ang accessory mula sa iba pang USB-C port. Iwanan lamang ang cable sa computer na nakakonekta.
2. Kung ang computer ay konektado sa ibabang port, ilipat ang cable sa 10 Gbps side port at suriin muli ang listahan ng device.

- Lenovo Legion Tab (TB320FC)

- [Lenovo Legion Tab USB-C diagram at priority sa port](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Isang Flyme na telepono ang kumokonekta, ngunit ang isang aksyon ay tinanggihan

Maghanap ng **Flyme payment protection** sa **Developer options (Developer options)**.

1. Kung hinaharangan ng proteksyon sa pagbabayad ng Flyme ang pagkilos, tandaan ang kasalukuyang setting, pagkatapos ay pansamantalang i-off ito. Naka-pause ang proteksyon sa pagbabayad habang naka-off ito.
2. Muling kumonekta at subukang muli ang naka-block na pagkilos. I-restore ang orihinal na setting kapag tapos ka na.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Naka-on ang developer mode, ngunit walang USB debugging switch

Android 11, bersyon ng system MAS_EPD305_L81B804_T44_V09.

1. Buksan ang **Settings → App management** sa e-reader at i-on ang **USB debugging (USB debugging)** doon.
2. Suriin kung nakikita ng computer ang device. Kung wala pa rin ito, tingnan ang [Hindi na gumagana ang pag-debug sa USB](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Ang wireless debugging ay nagpapakita ng IP address ngunit walang port pagkatapos ng pag-restart

Ito ay maaaring mangyari sa Android 15 kung magre-restart ka pagkatapos gamitin ang USB debugging.

1. Sa teleponong gusto mong kumonekta, i-off ang **Wireless debugging (Wireless debugging)** at i-on muli sa **Developer options (Developer options)**.
2. Hintaying lumabas ang parehong value sa ilalim ng **IP address at Port**, pagkatapos ay muling kumonekta sa adb toolbox gamit ang bagong port.

- motorola edge 40 neo

- [Manwal ng Android 15 para sa Motorola Edge 40 Neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### Hindi nagpapakita ng notification sa pagpapares ang app sa Secure Folder

Kung naka-install ang adb toolbox sa **Secure Folder** ng Moto Secure sa Android 13, 14, o 16, tingnan kung nagtatago ang folder ng mga notification.

1. Maaari kang magpares gamit ang isang kopya ng adb toolbox sa labas ng Secure Folder.
2. Upang ipares sa loob ng folder, i-unlock ito at buksan ang **Notification manager** mula sa menu nito. Sa mga mas bagong bersyon, buksan muna ang **Higit pang mga setting**. Payagan ang mga notification bago muling ipares.

- [Mga notification ng Moto Secure sa Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Mga notification ng Moto Secure sa Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Mga notification ng Moto Secure sa Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Nawawala ang notification ng pagpapares kapag naka-on ang Moto Unplugged

Sa Android 14 at 16, itinatago ng Moto Unplugged ang mga notification mula sa shade.

1. Tapusin ang Moto Unplugged mula sa Quick Settings o sa home screen widget nito.
2. Buksan muli ang adb toolbox at ipares muli. Hilahin pababa ang notification shade at hanapin ang pagpapares ng notification.

- [Moto Unplugged na gabay para sa Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged na gabay para sa Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Ang Battery Saver ay na-gray out ang adb toolbox at itinatago ang pagpapares ng notification

Sa Android 16 na may **Maximum na pangtipid ng baterya** naka-on.

1. Buksan ang Mga Mabilisang Setting at pindutin nang matagal ang **Baterya Saver**. Lumipat sa **Standard** o pansamantalang i-off ang Battery Saver.
2. Hintaying bumalik sa normal ang icon na adb toolbox, pagkatapos ay buksan ang app at ipares.

- [Motorola Maximum battery saver sa Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### Ang koneksyon ay bumaba lamang kapag ang screen ay naka-off

Android 16.

1. Pumunta sa **Mga Setting → Baterya → App standby optimization** at piliin ang adb toolbox.
2. I-off ang awtomatikong pag-optimize para sa app. Itakda ang **Standby sleep optimization** sa **Huwag i-optimize**, pagkatapos ay i-off ang screen at subukang muli.

- moto g35 5G

- [Moto G35 5G standby na mga setting ng pag-optimize](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### Hindi magbubukas ang notification ng pagpapares habang ibinabahagi ang iyong screen

Modelong CPH2451 na tumatakbo sa OxygenOS 15.0.0.203.

1. Ihinto ang pagbabahagi ng iyong screen at muling ipares. Kung wala pa ring notification, tingnan ang [Nakikita ang code ng pagpapares pero walang notification](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Saglit na nadidiskonekta ang pag-debug kapag ni-lock o na-unlock mo ang screen

Android 16 gamit ang fixed port 5555.

1. Hintaying bumalik online ang telepono, pagkatapos ay ipagpatuloy ang iyong ginagawa.
2. Kung mananatili itong offline, muling kumonekta sa adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB mga problema sa pahintulot

Sa OnePlus Nord CE5 (OxygenOS 16.0.0), tinatanggihan ang isang aksyon kahit na nakakonekta ang telepono. Sa OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)), maaaring nawawala ang **Permission monitoring** switch.

1. Buksan ang **Developer options (Developer options)** at hanapin ang switch na inilalarawan sa ibaba. Pansinin ang orihinal na setting nito.
2. I-off ang **Pagsubaybay sa pahintulot**, o pansamantalang i-on ang **I-disable ang pagsubaybay sa pahintulot** o **I-disable ang pag-optimize ng system** kung ginagamit ng iyong telepono ang label na iyon.
3. Muling kumonekta sa adb toolbox at subukang muli ang pagkilos. Ibalik ang orihinal na setting ng switch kapag tapos ka na.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Gumagana ang paglilipat ng file, ngunit hindi makahanap ang computer ng USB debugging device

Ang telepono ay nagpapatakbo ng OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) at ang computer ay gumagamit ng Windows 10.

1. Kung ang mga opsyon ng Developer ay may **I-disable ang pagsubaybay sa pahintulot**, maaari mo itong pansamantalang i-on. I-restart ang telepono at piliin ang **File transfer (File transfer)** bilang USB mode.
2. Suriin ang listahan ng device. Kapag pinahintulutan muli ang telepono, ibalik ang **I-disable ang pagsubaybay sa pahintulot** sa orihinal nitong estado at tiyaking gumagana pa rin ang koneksyon.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Nawawala ang mga opsyon ng developer pagkatapos ng pag-optimize sa Phone Manager

1. Pumunta sa **Mga Setting → Tungkol sa device → Bersyon** at i-tap ang **Build number (Build number)** nang pitong beses.
2. Bumalik sa **Mga opsyon ng developer (Developer options)** at tingnan kung naka-on ang **Wireless debugging (Wireless debugging)**.

- [Gabay sa mga opsyon ng OPPO Developer](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Hindi maabot ng adb toolbox ang isa pang device kahit na ang telepono ay nasa Wi-Fi

ColorOS 7 o mas bago na may mga setting ng access sa network para sa mga indibidwal na app.

1. Pumunta sa **Mga Setting → Mobile network** o **SIM card at mobile data**, pagkatapos ay hanapin ang mga pahintulot sa network ng app sa ilalim ng **Data usage**.
2. Hanapin ang adb toolbox at payagan itong gamitin ang Wi-Fi. Kung hindi pa rin mahanap ng app ang device, tingnan ang [ano ang gagawin kapag natigil ang pagpapares](#pairing-service-search).

- [Mga pahintulot sa network ng app ng OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### Maaaring huminto sa paggana ang TCP/IP pagkatapos idiskonekta o i-off ang screen

Sa ilang mga OPPO phone, ang TCP/IP port ay maaaring tumigil sa paggana pagkatapos mong idiskonekta o mag-off ang screen. Kung hindi ka makakonekta muli, i-on muli ang TCP/IP.

1. Ikonekta ang telepono sa iyong computer gamit ang isang USB cable, pagkatapos ay sundan ang [I-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md) upang i-on muli ang TCP/IP.
2. Bumalik sa adb toolbox at muling kumonekta sa device.


<a id="oppo-adb-permissions"></a>

##### ADB mga problema sa pahintulot

Kung tinanggihan ang isang aksyon, hanapin ang pagsubaybay sa pahintulot sa **Mga opsyon ng developer (Developer options)**.

1. Tandaan ang orihinal na setting. I-off ang **Permission monitoring**, o i-on **I-disable ang permission monitoring** kung ganyan ang label sa switch.
2. Muling kumonekta at subukang muli ang naka-block na pagkilos. I-restore ang orihinal na setting kapag tapos ka na.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Mawawala ang mga opsyon ng developer pagkatapos ng pag-scan ng Security app

1. Buksan ang **About phone** at i-tap ang OS o MIUI na bersyon ng ilang beses.
2. Pumunta sa **Mga karagdagang setting → Mga opsyon ng developer** at suriin ang **USB debugging (USB debugging)**.
3. Maghintay hanggang matapos ka sa pag-debug bago i-scan o i-optimize muli ang telepono.

- [Mawawala ang mga opsyon ng developer pagkatapos ng pag-optimize sa Security app](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Nabigo ang pagpapares sa sandaling ipasok mo ang code

Tingnan kung kasama sa mga setting ng notification ng MIUI ang **Estilo ng pagpapakita ng notification (Notification display style)**.

1. Sa mga setting ng notification, buksan ang **Estilo ng pagpapakita ng notification (Notification display style)** at piliin ang **Android** o ang katutubong istilo.
2. Buksan muli ang dialog ng pagpapares at ilagay ang bagong anim na digit na code sa notification ng pagpapares.
3. Kapag may lumabas na bagong entry sa ilalim ng **Wireless debugging → Paired device**, kumonekta sa adb toolbox.


<a id="poco-adb-permissions"></a>

##### Kumokonekta ang telepono, ngunit hinaharangan ng Android ang isang aksyon

Hanapin ang **USB debugging (Security settings) (USB debugging (Security settings))** sa **Developer options (Developer options)**.

1. I-on ang parehong **USB debugging (USB debugging)** at **USB debugging (Security settings) (USB debugging (Security settings))** sa Developer options.
2. Kung hihilingin sa iyo ng telepono na i-verify ang iyong account o SIM, sundin ang prompt.
3. Kumonekta muli at subukang muli ang pagkilos. Maaari pa ring i-block ng Android ang access sa mga pribadong file ng iba pang app.


<a id="poco-miui-debugging-account"></a>

##### Hinihiling sa iyo ng telepono na mag-sign in o magpasok ng SIM

Hinihiling sa iyo ng ilang MIUI o HyperOS na telepono na mag-sign in sa isang Xiaomi Account o maglagay ng SIM kapag na-on mo ang **USB debugging (Security settings) (USB debugging (Security settings))** o **Install sa pamamagitan ng USB**.

1. Panatilihing online ang telepono. Sundin ang prompt para mag-sign in sa iyong Xiaomi Account o tingnan kung kinikilala ng telepono ang iyong SIM.
2. Bumalik sa **Mga pagpipilian sa developer (Developer options)** at subukang muli ang parehong switch. Kung hindi mo pa rin ito ma-on, makipag-ugnayan sa suporta ng Xiaomi.

- [Mga paghihigpit ng Xiaomi SIM para sa pag-install ng USB](https://privacy.mi.com/security-pad-global/en_US/)

##### Ang mga key press na ipinadala mula sa adb toolbox ay hindi gumagana

Android 12 na may **USB debugging (Mga setting ng seguridad) (USB debugging (Security settings))** na available sa mga opsyon ng Developer.

1. Sa mga opsyon ng Developer, i-on ang **USB debugging (USB debugging)** at **USB debugging (Security settings) (USB debugging (Security settings))**.
2. Kumpletuhin ang anumang account o SIM verification na hinihiling ng telepono.
3. I-restart ang telepono, muling kumonekta sa adb toolbox, at subukang muli ang key.

- POCO F3

- [Gabay sa pag-set up ng pag-debug ng device ng Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Kumokonekta ang wireless debugging, ngunit tinatanggihan ang isang aksyon

Android 13 (realme UI 4.0) na may **I-disable ang pagsubaybay sa pahintulot** sa mga opsyon ng Developer.

1. Mag-scroll pababa sa **Apps** sa **Developer options (Developer options)** at i-on ang **Disable permission monitoring** sa ibaba ng seksyong iyon.
2. Bumalik sa adb toolbox at subukang muli ang aksyon. I-restore ang orihinal na setting kapag tapos ka na.

- realme GT 2 Pro

- [realme GT 2 Pro Android 13 na mga tala](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Ang telepono ay naniningil lamang ng higit sa USB pagkatapos ng pag-update

Sa REDMAGICOS10.0.6MR1_EU, maaaring mangyari ito kapag naka-on ang USB debugging at walang prompt na pumili ng USB mode.

1. I-save ang iyong trabaho. I-off nang buo ang telepono, pagkatapos ay pindutin ang power button para i-on ito.
2. Kung patuloy itong nangyayari, tingnan ang **System update** para sa mas bagong release.

- REDMAGIC 9S Pro (NX769J)

- [Opisyal na mga tala sa paglabas ng REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Hihinto ang pagtuklas kapag nag-off ang screen at nagpapatuloy kapag nagising ito

HyperOS OS4.0.5 (Android 16).

1. I-wake ang teleponong gusto mong ikonekta at tingnan ang kasalukuyang IP address at connection port sa pangunahing **Wireless debugging (Wireless debugging)** na screen.
2. Kung ipinares pa rin ang device, ilagay ang address at port na iyon sa adb toolbox at muling kumonekta.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Ang nakaiskedyul na pag-shutdown ay nakakaabala sa pag-debug

Kung ang koneksyon ay bumaba sa parehong oras araw-araw, tingnan kung ang telepono ay nakatakdang isara sa isang iskedyul.

1. Pumunta sa **Mga Setting → Baterya → Mga karagdagang feature → Iskedyul ang power on/off** at tingnan ang oras ng pagsara.
2. Iiskedyul ang pag-shutdown para sa pagkatapos mong tapusin ang pag-debug. Kung naka-off na ang telepono, i-on ito at i-unlock ito. Suriin ang **Wireless debugging (Wireless debugging)** at muling kumonekta.

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G naka-iskedyul na pag-troubleshoot ng power](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Ang mga key press na ipinadala mula sa adb toolbox ay hindi gumagana

Android 12 na may **USB debugging (Mga setting ng seguridad) (USB debugging (Security settings))** na available sa mga opsyon ng Developer.

1. Sa mga opsyon ng Developer, i-on ang **USB debugging (USB debugging)** at **USB debugging (Security settings) (USB debugging (Security settings))**.
2. Kumpletuhin ang anumang account o SIM verification na hinihiling ng telepono.
3. I-restart ang telepono, muling kumonekta sa adb toolbox, at subukang muli ang key.

- Redmi K40

- [Gabay sa pag-set up ng pag-debug ng device ng Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Hinihiling sa iyo ng telepono na mag-sign in o magpasok ng SIM

Hinihiling sa iyo ng ilang MIUI o HyperOS na telepono na mag-sign in sa isang Xiaomi Account o maglagay ng SIM kapag na-on mo ang **USB debugging (Security settings) (USB debugging (Security settings))** o **Install sa pamamagitan ng USB**.

1. Panatilihing online ang telepono. Sundin ang prompt para mag-sign in sa iyong Xiaomi Account o tingnan kung kinikilala ng telepono ang iyong SIM.
2. Bumalik sa **Mga pagpipilian sa developer (Developer options)** at subukang muli ang parehong switch. Kung hindi mo pa rin ito ma-on, makipag-ugnayan sa suporta ng Xiaomi.

- [Mga paghihigpit ng Xiaomi SIM para sa pag-install ng USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Hindi mabubuksan ang mga opsyon ng developer

Isang Samsung phone na pinamamahalaan ng isang organisasyon at nagpapatakbo ng Android 11 o mas bago.

1. Tanungin ang administrator kung hindi pinagana ng Knox Guard ang ADB at Developer mode.

- [Mga patakaran sa pag-debug ng Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Pinipigilan ng Auto Blocker ang pag-debug

One UI 6.0 o mas bago. Sa Galaxy S23 Ultra, tingnan ang Auto Blocker kung ang parehong mga switch sa pag-debug ay naka-gray out.

1. Buksan ang **Mga Setting → Seguridad at privacy → Auto Blocker** at tingnan kung naka-on ito.
2. I-off lang ang **Auto Blocker (Auto Blocker)** sa sarili mong device at habang gumagamit ng pinagkakatiwalaang network sa mga device na pinagkakatiwalaan mo. Bumalik sa **Developer options (Developer options)** at i-on ang debugging switch na kailangan mo. I-on muli ang Auto Blocker kapag tapos ka na.
3. Kung gumana ang pag-debug at pagkatapos ay huminto, suriin ang **Awtomatikong i-on**. Sa One UI 8.5 o mas bago, maaaring i-on muli ng Auto Blocker ang sarili pagkatapos ng humigit-kumulang 30 minuto kapag naka-enable ang setting na ito.
4. Kung ang device ay pinamamahalaan ng isang paaralan o kumpanya at hindi mo mababago ang switch, hilingin sa iyong administrator na tingnan ang mga setting ng Auto Blocker.

- [Mga modelo at bersyon ng One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [One UI na anunsyo sa pag-update at mga sinusuportahang modelo](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Auto Blocker at mga paghihigpit sa USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Ang setting ng pag-restart ng 30-minute ng Samsung Auto Blocker](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Mga patakaran ng Samsung Auto Blocker para sa mga pinamamahalaang device](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Ang telepono ay nagpapakita ng code ng pagpapares, ngunit ang notification ay walang input field

1. Pumunta sa **Mga Setting → Mga Notification → Mga advanced na setting** at i-on ang **Pamahalaan ang mga kategorya ng notification para sa bawat app**.
2. Pumunta sa **Settings → Apps → adb toolbox → Notifications → Notification categories** at i-on ang **Wireless pairing discovery**. Pair ulit. Kung wala pa rin ang notification, tingnan ang [Nakikita ang code ng pagpapares pero walang notification](#pairing-notification-missing).

- [Mga setting ng kategorya ng notification ng Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### Hindi nagpapakita ng notification sa pagpapares ang adb toolbox sa Secure Folder

Naka-install ang adb toolbox sa loob ng **Secure Folder** ng Samsung.

1. Pumunta sa **Secure Folder → Higit pang opsyon → Settings → Notifications → App notifications** at tingnan kung pinapayagan ang mga notification para sa adb toolbox.
2. Kung mawawala lang ang mga notification kapag naka-lock ang folder, i-unlock ito, buksan ang adb toolbox sa loob nito, at ipares muli.

- [Pag-troubleshoot ng notification ng Samsung Secure Folder](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Itinatago ng Huwag istorbohin ang notification ng pagpapares mula sa panel ng mga notification

**Huwag istorbohin** ay nakatakda sa **Itago lahat** o para itago ang mga notification mula sa panel.

1. Pindutin nang matagal ang **Huwag istorbohin** sa Mga Mabilisang Setting, pagkatapos ay buksan ang **Pinapayagan sa panahon ng Huwag istorbohin → Mga notification ng app**.
2. Idagdag ang adb toolbox sa mga app na pinapayagang magpakita ng mga notification, pagkatapos ay simulan ang pagpapares.

- [Samsung Huwag istorbohin ang mga setting ng notification](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### Ihihinto ng adb toolbox ang pagtuklas kapag lumipat ka sa Mga Setting

1. Pumunta sa **Mga Setting → Baterya → Mga limitasyon sa paggamit sa background → Deep sleeping apps**.
2. Kung nakalista ang adb toolbox, alisin ito at buksan muli upang ipares. Kung hindi pa rin mahanap ng app ang device, tingnan ang [ano ang gagawin kapag natigil ang pagpapares](#pairing-service-search).

- [Mga setting ng Samsung Deep sleeping app](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Ang telepono ay magre-restart kapag idle at ang pag-debug ay nadiskonekta

Kung mag-re-restart ang telepono nang mag-isa, tingnan kung naka-on ang **Restart kapag kailangan** o **Restart on schedule** sa ilalim ng Device care.

1. Buksan ang **Settings → Device care → Auto optimization → Auto restart**.
2. Pansamantalang i-off ang **I-restart kung kinakailangan** habang nagde-debug, o ilipat ang nakaiskedyul na pag-restart sa ibang pagkakataon.
3. Kung nag-restart na ang telepono, i-unlock ito, tingnan ang **Wireless debugging (Wireless debugging)**, at muling kumonekta.

- [Gabay sa auto optimization at restart ng Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Ang pag-debug ay nadidiskonekta pagkatapos na ilagay ang screen-lock PIN

Android 16 sa USB o isang nakapirming Wi-Fi port.

1. I-unlock ang telepono at hintayin ang home screen bago muling kumonekta sa adb toolbox.
2. Kapag nag-online muli ang device, ipagpatuloy ang iyong ginagawa.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Mga modelo ng Samsung Galaxy S21 FE at manual na Android 16](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Nawawala ang iyong mga app o file sa Maintenance mode

One UI 5 o mas bago.

1. Pagkatapos ng pagkumpuni, maaaring pumunta ang may-ari sa **Mga Setting → Pangangalaga sa device → Mode ng pagpapanatili**, piliin na lumabas at mag-restart, at i-verify ang kanilang pagkakakilanlan.
2. Pagkatapos mag-restart, bumalik sa account ng may-ari at tingnan ang mga orihinal na app at file sa adb toolbox.

- [Gabay sa Samsung Maintenance mode](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Ang mga file na na-save ng pangalawang kopya ng isang app sa pagmemensahe ay nawawala sa adb toolbox

Sa Galaxy Note10+ na tumatakbo sa Android 11, ang mga file na na-download sa pamamagitan ng **Dual Messenger** ay iniimbak nang hiwalay.

1. Sa telepono, pumunta sa **My Files → Internal storage → DualApp → DCIM** at buksan ang folder ng messaging app.
2. Kung hinahayaan ka ng My Files na kopyahin o ibahagi ang mga item, i-save ang mga ito sa isang normal na folder gaya ng **Download** sa ilalim ng account ng may-ari, pagkatapos ay suriin ang adb toolbox.

- Samsung Galaxy Note10+

- [Gabay sa Samsung Dual Messenger](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Nabigo ang mga screenshot sa ilang app sa isang Samsung device na pinamamahalaan ng trabaho o paaralan

Android 8 o mas bago na may Knox Pamahalaan at na-disable ng administrator ang screen capture.

1. Magbukas ng ilang ordinaryong screen sa telepono o sa profile sa trabaho at subukan ang built-in na screenshot shortcut ng Android.
2. Kung sinabi ng telepono na pinaghihigpitan ng administrator ang mga screenshot, hilingin sa administrator na tingnan ang setting ng screen capture sa Knox Manage.

- [Samsung Knox Pamahalaan ang mga setting ng screen capture](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Nadidiskonekta ang pag-debug kapag nagsaksak ka ng USB o binago ang USB mode

Sa Galaxy S20 (One UI 5.1, Android 13), maaari itong mangyari kapag kumokonekta sa isang computer. Sa Galaxy S23 (One UI 9, Android 17), maaari itong mangyari kapag inililipat ang USB sa **File transfer (File transfer)**.

1. Hintaying lumitaw muli ang telepono sa listahan ng device.
2. Kumonekta muli bago ipagpatuloy ang iyong ginagawa.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Impormasyon sa bersyon ng Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### Nagsasara ang DeX kapag ikinonekta mo ang isang computer para sa pag-debug

Ang telepono ay nagpapatakbo ng DeX sa isang DeX Station dock.

1. Para patuloy na magamit ang DeX, ikonekta ang telepono at ang device kung saan ka nagde-debug sa parehong pinagkakatiwalaang network.
2. Kung sinusuportahan ng telepono ang Wireless debugging, magpatuloy sa Wi-Fi.

- [Gabay sa pag-debug ng Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Ang telepono ay naniningil lamang ng higit sa USB pagkatapos ng isang oras sa lock screen

One UI 7 na may **I-block ang USB na mga koneksyon habang naka-lock** naka-on. Ang setting ay naghihigpit sa mga bagong USB na koneksyon pagkatapos ma-lock ang telepono sa loob ng isang oras.

1. Kung sasabihin sa iyo ng Android na i-unlock at muling kumonekta, i-unlock muna ang telepono.
2. Ikonekta muli ang computer at tingnan kung gumagana muli ang USB debugging.

- [Mga paghihigpit sa Samsung One UI 7 USB habang naka-lock](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Ang pagpapares ng pagtuklas ay humihinto sa power saving mode

Naka-on ang **長エネスイッチ** setting ng power-saving.

1. Pansamantalang i-off ang **長エネスイッチ** at manatili sa parehong Wi-Fi network.
2. Bumalik sa adb toolbox at ipares muli.

- AQUOS sense8

- [AQUOS sense8 mga setting ng power-saving](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Ino-off mismo ng telepono ang sarili pagkatapos mong alisin ito sa charging dock

Android 14 na may **USB Power Saving** nakatakdang i-shut down ang telepono pagkatapos madiskonekta ang external power.

1. I-on at i-unlock ang telepono. Pumunta sa **Mga Setting → Baterya → USB Power Saving**.
2. Suriin ang **Awtomatikong I-OFF ang kuryente** pagkatapos ma-disconnect ang kuryente. Kung ikaw mismo ang nagtakda nito, pahabain ang pagkaantala o i-off ito, pagkatapos ay muling kumonekta sa adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Gabay sa Sonim XP Pro USB Power Saving](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Gabay sa Sonim XP Pro Thermal USB Power Saving](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Hihinto ang pagtuklas ng pagpapares sa Mga Setting kapag naka-on ang STAMINA

Nalalapat ang mga hakbang na ito kung naka-on ang STAMINA at maaari mong baguhin ang mga setting ng baterya para sa mga indibidwal na app.

1. Pumunta sa **Mga Setting → Apps → adb toolbox → Paggamit ng baterya ng app**.
2. I-on ang **Payagan ang paggamit sa background**, piliin ang **Unrestricted**, pagkatapos ay bumalik sa adb toolbox upang ipares.

- [Mga setting ng Sony STAMINA](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Mga setting ng paggamit ng baterya ng Sony app](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### Itatanong ng telepono kung aling USB mode ang gagamitin

1. Panatilihin ang kasalukuyang mode at isara ang dialog.
2. Kung lalabas ang **Allow USB debugging?**, tingnan kung para ito sa sarili mong computer bago ito payagan.
3. Tingnan ang listahan ng device ng computer upang makita kung nandoon pa rin ang telepono.

- [Gabay sa koneksyon ng Xperia USB](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Walang build number, at ang pagpindot sa confirm key ay hindi magbubukas ng mga opsyon sa Developer

Android 11 na may **SVN** na nakalista sa ilalim ng **Software information**.

1. Pumunta sa **Mga Setting → Tungkol sa telepono → Impormasyon ng software** at i-highlight ang **SVN**.
2. Pindutin ang kaliwang soft key sa ibaba ng screen nang paulit-ulit hanggang sa paganahin ang Developer mode. Bumalik sa Mga Setting at hanapin ang **Mga opsyon ng developer (Developer options)**.

- TCL FLIP Go (4058W)

- [Opisyal na mga modelo at suporta ng TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Hihinto ang pagtuklas ng pagpapares kapag nag-off ang screen

Jelly 2 (Android 11) o Jelly Star (Android 13). Kung hindi nakatulong ang pagpapalit ng pag-optimize ng baterya, tingnan ang dalawang setting sa ibaba.

1. Pumunta sa **Mga Setting → DuraSpeed** at payagan ang adb toolbox na tumakbo sa background.
2. Sa ilalim ng **Settings → Smart assistance → App blocker**, tiyaking hindi naka-block ang adb toolbox. Pagkatapos ay ipares muli.

- [Android 11 gabay sa background ng app](https://www.unihertz.com/products/jelly-2)
- [Android 13 gabay sa background ng app](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Hihinto ang pagtuklas kapag binuksan mo ang Mga Setting o i-off ang screen

OriginOS na may background na setting ng pamamahala ng kapangyarihan sa ilalim ng Baterya.

1. Kung huminto ang adb toolbox sa paghahanap ng mga device, pumunta sa **Settings → Battery → Background power management**, piliin ang adb toolbox, at payagan ang paggamit ng mas mataas na background power.
2. Kung idiskonekta din ng **Sleep mode** ang Wi-Fi, pansamantalang i-off ito sa **Mga Setting → Baterya**. Sumali muli sa Wi-Fi at muling kumonekta sa adb toolbox.

- [vivo background power at mga setting ng network](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo Wi-Fi disconnections sa Sleep mode](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Bumababa ang pag-debug kapag lumipat ang telepono sa mobile data

Ang OriginOS na may **Auto switch data network** ay naka-on sa **Network assistant**.

1. Pumunta sa **Settings → WLAN → Network assistant** at pansamantalang i-off ang **Auto switch data network**. Sumali muli sa orihinal na Wi-Fi network at muling kumonekta sa adb toolbox.

- [vivo awtomatikong pag-troubleshoot ng paglipat ng network](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Itim ang mga screenshot ng screen ng password

OriginOS 4 (Android 14) na may secure na input o screenshot at naka-on ang proteksyon sa pagre-record.

1. Ipasok ang password sa telepono. Kunin ang screenshot pagkatapos umalis sa screen ng password.

- vivo S18

- [Mga pagtutukoy ng system ng vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### Ang mga pag-tap na ipinadala sa USB ay walang ginagawa

Ang ilang OriginOS o Funtouch OS phone ay may USB tap simulation option sa **Developer options (Developer options)**.

1. I-on ang **USB simulated tap** sa **Developer options (Developer options)** at subukang mag-tap muli.
2. I-restore ang orihinal na setting kapag tapos ka na.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Mawawala ang mga opsyon ng developer pagkatapos ng pag-scan ng Security app

1. Buksan ang **About phone** at i-tap ang OS o MIUI na bersyon ng ilang beses.
2. Pumunta sa **Mga karagdagang setting → Mga opsyon ng developer** at suriin ang **USB debugging (USB debugging)**.
3. Maghintay hanggang matapos ka sa pag-debug bago i-scan o i-optimize muli ang telepono.

- [Mga modelo at bersyon ng system](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Mga feature ng Xiaomi Security app](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Nakatago ang mga opsyon ng developer pagkatapos ng pag-optimize](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Maghanap ng mga opsyon sa Developer](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Nabigo ang pagpapares sa sandaling ipasok mo ang code

Tingnan kung kasama sa mga setting ng notification ng MIUI ang **Estilo ng pagpapakita ng notification (Notification display style)**.

1. Sa mga setting ng notification, buksan ang **Estilo ng pagpapakita ng notification (Notification display style)** at piliin ang **Android** o ang katutubong istilo.
2. Buksan muli ang dialog ng pagpapares at ilagay ang bagong anim na digit na code sa notification ng pagpapares.
3. Kapag may lumabas na bagong entry sa ilalim ng **Wireless debugging → Paired device**, kumonekta sa adb toolbox.


<a id="xiaomi-network-switching"></a>

##### Nadidiskonekta ang pag-debug kapag lumipat ng network ang telepono

Kung nagpalit ng network ang telepono nang bumaba ang koneksyon, tingnan kung may setting na **Network switch**.

1. Pumunta sa **Settings → Wi-Fi → Network acceleration** at hanapin ang **Network switch**.
2. Pansamantalang i-off ang **Network switch** at muling sumali sa pinagkakatiwalaang Wi-Fi network na ginagamit mo para sa pag-debug. Kung hindi ka pa rin makakonekta, tingnan ang [paano muling kumonekta pagkatapos ng pagbabago o pag-restart ng Wi-Fi](#adb-reconnect-after-network).

- [Gabay sa paglipat ng network ng Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Ang mga key press na ipinadala mula sa adb toolbox ay hindi gumagana

Android 12 na may **USB debugging (Mga setting ng seguridad) (USB debugging (Security settings))** na available sa mga opsyon ng Developer.

1. Sa mga opsyon ng Developer, i-on ang **USB debugging (USB debugging)** at **USB debugging (Security settings) (USB debugging (Security settings))**.
2. Kumpletuhin ang anumang account o SIM verification na hinihiling ng telepono.
3. I-restart ang telepono, muling kumonekta sa adb toolbox, at subukang muli ang key.

- Mi 11X

- [Gabay sa pag-set up ng pag-debug ng device ng Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Kumokonekta ang telepono, ngunit hinaharangan ng Android ang isang aksyon

Hanapin ang **USB debugging (Security settings) (USB debugging (Security settings))** sa **Developer options (Developer options)**.

1. I-on ang parehong **USB debugging (USB debugging)** at **USB debugging (Security settings) (USB debugging (Security settings))** sa Developer options.
2. Kung hihilingin sa iyo ng telepono na i-verify ang iyong account o SIM, sundin ang prompt.
3. Kumonekta muli at subukang muli ang pagkilos. Maaari pa ring i-block ng Android ang access sa mga pribadong file ng iba pang app.
4. Kung hindi pa rin gumagana ang mga simulate na key, i-restart ang telepono, muling kumonekta, at subukang muli ang mga key.


<a id="miui-debugging-sim-account"></a>

##### Hinihiling sa iyo ng telepono na mag-sign in o magpasok ng SIM

Hinihiling sa iyo ng ilang MIUI o HyperOS na telepono na mag-sign in sa isang Xiaomi Account o maglagay ng SIM kapag na-on mo ang **USB debugging (Security settings) (USB debugging (Security settings))** o **Install sa pamamagitan ng USB**.

1. Panatilihing online ang telepono. Sundin ang prompt para mag-sign in sa iyong Xiaomi Account o tingnan kung kinikilala ng telepono ang iyong SIM.
2. Bumalik sa **Mga pagpipilian sa developer (Developer options)** at subukang muli ang parehong switch. Kung hindi mo pa rin ito ma-on, makipag-ugnayan sa suporta ng Xiaomi.

- [Mga paghihigpit ng Xiaomi SIM para sa pag-install ng USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Ang pagbubukas ng dalawahang app ay naglulunsad ng orihinal na app

MIUI o HyperOS na may naka-enable na **Dual app**.

1. Sa home screen ng telepono, i-tap ang icon ng app na may dual app badge.
2. Tingnan kung naka-sign in ka sa account na inaasahan mo sa pangalawang kopya bago magpatuloy.

- [Gabay sa Xiaomi Dual apps](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Gawi sa paglunsad ng Android app sa mga user](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### Ang ADB ay konektado, ngunit ang USB ay naka-block

MIUI na may hiwalay na **I-install sa pamamagitan ng USB** switch sa **Developer options (Developer options)** at INSTALL_FAILED_USER_RESTRICTED error.

1. Tiyaking pinagkakatiwalaan mo ang pinagmulan ng APK. I-unlock ang telepono at maghanap ng prompt sa pag-install na naghihintay ng kumpirmasyon.
2. Kung naka-off ang **Install via USB**, i-on ito at subukang muli. Maaari mo ring i-install ang app mula sa orihinal nitong tindahan.
3. Kung ang pag-on sa **Install sa pamamagitan ng USB** ay hihilingin sa iyong mag-sign in o mag-verify ng SIM, tingnan ang [Hinihiling sa iyo ng telepono na mag-sign in o maglagay ng SIM](#miui-debugging-sim-account).

- [Mga paghihigpit sa pag-install ng Xiaomi USB](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Pumili ng operating system

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Hinaharang ng firewall ang wireless na koneksyon

Kung pinaghigpitan mo ang Wi-Fi o background network access para sa adb toolbox sa **Firewall**, tingnan ang setting na iyon.

1. Buksan ang CalyxOS firewall, payagan ang adb toolbox na gamitin ang kasalukuyang network, at ipares muli.

- [Payagan ang access sa network ng app sa CalyxOS firewall](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### Hindi magsisimula ang USB debugging habang naka-lock ang telepono

Sa mga default na setting ng USB, pinaghihigpitan ng lock screen ang mga bagong konektadong USB na device. Kung ang isang naka-lock na Fairphone 5 ay tumatanggap pa rin ng mga bagong USB device, mag-update sa CalyxOS 6.4.1 o mas bago.

1. I-unlock ang telepono, pagkatapos ay muling ikonekta ito sa iyong computer.
2. Kung nagcha-charge lang ito habang naka-unlock, tumingin sa ilalim ng **Mga Setting → Seguridad at privacy → Limitahan ang USB** at tingnan kung nakatakda itong palaging tanggihan. Kung pinapayagan ang USB na mga koneksyon ngunit walang prompt, tingnan ang [Walang "Allow USB debugging?" prompt](#usb-authorization-missing).

- [Default na CalyxOS USB na mga paghihigpit](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 USB mga paghihigpit sa koneksyon](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Wala na ang Wireless debugging quick setting

Maaaring mawala ang tile pagkatapos mag-upgrade sa Android 17.

1. Pumunta sa **Settings → System → Developer options** at i-on ang **Wireless debugging (Wireless debugging)**.

- [Android Wireless na mga setting ng pag-debug](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### Hindi mahanap ng adb toolbox ang device pagkatapos mong i-off ang pahintulot sa Network

Kung walang pahintulot **Network**, hindi makakonekta ang adb toolbox sa iyong sariling telepono kahit na sa pamamagitan ng isang lokal na address.

1. Sa Mga Setting ng Android, buksan ang **Impormasyon ng app** para sa adb toolbox, i-on ang **Network**, at ipares muli. Kung hindi pa rin mahanap ng app ang device, tingnan ang [ano ang gagawin kapag natigil ang pagpapares](#pairing-service-search).

- [GrapheneOS Pahintulot sa network](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### Nagcha-charge lang ang USB pagkatapos mong i-unlock ang telepono

Suriin kung ang **USB-C port** ay nakatakda sa **Charging-only**.

1. Pumunta sa **Settings → Security → Exploit protection → USB-C port** at suriin ang mode.
2. Para sa pag-debug ng USB, piliin ang default na **Nagcha-charge-lang kapag naka-lock**. I-unlock ang telepono bago ito ikonekta sa iyong sariling computer. Kung walang prompt, tingnan ang [Walang "Allow USB debugging?" prompt](#usb-authorization-missing).

- [GrapheneOS USB-C mga setting ng port](https://grapheneos.org/faq#file-transfer)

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

## Mga problema sa pagpapares ng wireless


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Nawawala ang wireless debugging

1. Ang pagpapares ayon sa code ay nangangailangan ng Android 11 o mas bago sa isang telepono. Suriin ang bersyon sa **Settings → About phone**, pagkatapos ay hanapin ang **Wireless debugging (Wireless debugging)** sa **Developer options (Developer options)**.
2. Kung nagho-host lang ng hotspot ang iyong telepono o nakakonekta sa pamamagitan ng Ethernet, sumali muna sa isang pinagkakatiwalaang Wi-Fi network. Kung nakikita ang switch ngunit hindi available, tingnan ang [Hindi mapindot ang switch sa pag-debug](#debugging-switch-blocked).
3. Kung walang switch na ito ang iyong telepono, maaari mong [i-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md).

- [Ang wireless na gabay sa pag-debug ng Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### Ang adb toolbox ay natigil sa paghahanap ng serbisyo sa pagpapares

1. Sa device na gusto mong ikonekta, buksan ang **Pair device with pairing code (Pair device with pairing code)** at hayaang bukas ang dialog. Sa teleponong gumagamit ng adb toolbox, buksan ang Mga Setting at payagan ang app na tumakbo sa background. Sa Android 17 o mas bago, i-tap ang **Allow (Allow)** kung humihingi ang Android ng access sa lokal na network. Kung dati mong tinanggihan ang access, i-on ito sa ilalim ng **Mga Pahintulot** ng app sa Mga Setting.
2. Para sa isa pang device, ilagay ang parehong device sa parehong pinagkakatiwalaang Wi-Fi network. Lumipat ng mga network kung pinipigilan ng iyong bisitang Wi-Fi ang mga device na maabot ang isa't isa.
3. Kung nakalista na ang adb toolbox sa ilalim ng **Mga ipinares na device**, tingnan ang [paano muling kumonekta nang hindi muling ipinares](#adb-paired-no-connection).

- [Ang wireless na gabay sa pag-debug ng Android](https://developer.android.com/tools/adb#wireless)
- [Mga pahintulot ng lokal na network ng Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Gabay sa paghihiwalay ng kliyente ng router](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Nakikita ang code ng pagpapares, ngunit walang notification

1. I-unlock ang telepono at hilahin pababa ang notification shade para hanapin ang adb toolbox notification. Kapag naka-on ang **Notification cooldown**, maaari lang itong lumabas sa shade.
2. Sa Android 13 o mas bago, pumunta sa **Settings → Apps → adb toolbox → Notifications** at payagan ang mga notification, pagkatapos ay ipares muli.
3. Kung itinigil mo ang adb toolbox, buksan itong muli. Kung ang app ay nasa Pribadong espasyo o isang profile sa trabaho, i-unlock ang space o ipagpatuloy muna ang profile. Kung itinago ng pagbabahagi ng screen ang notification, ihinto ang pagbabahagi at muling ipares.

- [Android 13 mga pahintulot sa notification](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 pagbabahagi ng screen](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Mag-e-expire o mabibigo kaagad ang code ng pagpapares

1. Bumalik sa **Wireless debugging (Wireless debugging)** at muling buksan ang dialog ng pagpapares.
2. Iwanang bukas ang dialog. Kung gumagamit ka ng notification para ipares ang sarili mong telepono, ilagay ang bagong anim na digit na code sa notification. Kung nawawala ito, tingnan ang [Nakikita ang code ng pagpapares, ngunit walang notification](#pairing-notification-missing). Kung nagpapares ka ng isa pang device, i-update ang code at port ng pagpapares sa form na adb toolbox.
3. Kung magsasara ang dialog ng pagpapares kapag umalis ka sa Mga Setting, buksan itong muli at sundin ang mga hakbang para sa [iyong sariling telepono](local-connection.md#section-2) o [isa pang device](remote-connection.md#section-2).

- [Mga tagubilin sa pagpapares ng wireless ng Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Kapag bumaba ang koneksyon


<a id="adb-background-disconnect"></a>

### Nadidiskonekta ang device kapag nagla-lock ang screen o napupunta ang app sa background

1. I-unlock ang telepono. Tiyaking nasa Wi-Fi ito at naka-on pa rin ang **Wireless debugging (Wireless debugging)**, pagkatapos ay muling kumonekta.
2. Kung madidiskonekta ito sa sandaling umalis ka sa adb toolbox, payagan ang app na tumakbo sa background sa mga setting ng baterya nito.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Inilipat mo ang Wi-Fi network o na-restart ang telepono

1. Para sa built-in na Wireless debugging ng Android, i-unlock ang device at ikonekta ito sa Wi-Fi. Buksan ang **Wireless debugging (Wireless debugging)** at muling kumonekta gamit ang IP address at port ng koneksyon na ipinapakita ngayon.
2. Kung gumagamit ka ng fixed port na 5555 para kumonekta sa isa pang device, tingnan ang bago nitong IP address pagkatapos lumipat ng Wi-Fi network. Karaniwang kakailanganin mong paganahin muli ang port pagkatapos ng pag-restart. Kung pinagana mo ito sa pamamagitan ng pagpapares ng notification, tingnan ang [muling ikonekta ang iyong sariling telepono](local-connection.md#tcpip-reconnect). Kung gumamit ka ng computer, sundin ang [mga hakbang sa pag-setup ng computer](open-wireless-debugging.md#after-restart).

- [Pag-troubleshoot sa wireless debugging ng Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Nakapares ang device ngunit hindi kumonekta

1. Kung nakalista pa rin ang adb toolbox sa ilalim ng **Mga ipinares na device**, gamitin ang kasalukuyang IP address at port ng koneksyon mula sa **Wireless debugging (Wireless debugging)**. Tingnan ang [muling ikonekta ang sariling telepono](local-connection.md#connection-check) o [muling ikonekta ang ibang device](remote-connection.md#already-paired).
2. Kung nabigo lang ito kapag naka-on ang VPN, tingnan kung pinapayagan ng VPN ang access sa iyong lokal na network.
3. Ipares muli kung makakita ka ng error sa pahintulot o nawawala ang lumang pagpapares. Kung na-clear mo ang data ng app ng adb toolbox, kalimutan ang lumang pagpapares sa telepono kung saan ka kumukonekta bago ka muling magpares.

- [Pag-troubleshoot sa wireless debugging ng Android](https://developer.android.com/tools/adb#wireless)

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

## ADB mga problema sa pahintulot


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Ang debugging switch ay kulay abo

1. Kung gumagamit ka ng bisita o ibang user profile, bumalik sa profile ng may-ari bago buksan ang **Developer options (Developer options)**.
2. Kung pinamamahalaan ng magulang, paaralan, o kumpanya ang device, tanungin ang magulang o administrator kung pinapayagan ang pag-debug.

- [Android mga paghihigpit sa pamamahala ng device](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Mga setting ng Family Link para sa Android device](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Kumokonekta ang device, ngunit tinatanggihan ang isang aksyon

1. Kung ang mga app lang na may icon ng briefcase ang apektado, tanungin ang iyong administrator kung pinapayagan ng profile sa trabaho ang pag-debug.
2. Kung hindi mo ma-disable o ma-uninstall ang isang system app, tingnan kung **Disable (Disable)** o **Uninstall (Uninstall)** sa ilalim ng **Settings → Apps** sa telepono. Para sa mga problema sa file o screenshot, tingnan ang [Hindi magbubukas ang mga file o lalabas ang mga screenshot na itim](#adb-files-and-screenshots).
3. Kung gumagana ang mga numero ngunit hindi gumagana ang mga Chinese na character o emoji, bumalik sa **Text input mode (default)** sa adb toolbox at ilagay muli ang text.

- [Android mga paghihigpit sa pag-debug ng profile sa trabaho](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Hindi mabubuksan ang mga file o lumabas na itim ang mga screenshot

1. Kung kaka-restart mo lang ng telepono, i-unlock ito nang isang beses bago subukang basahin ang nakabahaging storage. Para sa mga file sa ibang user o profile sa trabaho, lumipat sa profile na iyon at ibahagi o i-export ang mga file mula sa app na gumawa sa kanila, kung pinahihintulutan. Ang paglipat ng mga profile ay hindi awtomatikong nagbibigay sa ADB ng access sa mga file ng profile na iyon.
2. Sa Android 11 o mas bago, hindi mabuksan ng **Local files** page sa adb toolbox ang folder ng `Android/data` ng isa pang app. I-export ang mga file mula sa orihinal na app kung kailangan mo ang mga ito.
3. Kung lumabas ang isang screenshot na itim, kumuha ng screenshot ng home screen upang makita kung gumagana ito doon. Kung partikular na screen lang ang apektado, gamitin ang sariling share o opsyon sa pag-export ng app kung available.

- [Android mga paghihigpit sa screenshot para sa mga secure na bintana](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android mga paghihigpit sa storage sa mga profile ng user](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Ang isang APK ay hindi mag-i-install o mag-a-update

1. Hanapin ang error code na ipinapakita sa adb toolbox sa ibaba. Kung hihilingin sa iyo ng telepono na i-install ang app, i-verify ang pangalan ng app at kung saan mo nakuha ang APK bago kumpirmahin.

<a id="apk-signature-mismatch"></a>

#### Hindi magkatugma ang mga lagda

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

Ang APK ay may ibang lagda mula sa naka-install na app. Mag-update sa pamamagitan ng orihinal na app store o humiling ng APK na may katugmang lagda mula sa publisher. Kung kailangan mo munang mag-uninstall, i-back up ang data ng app bago gawin ito.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Hindi tugmang bersyon ng Android

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

Ang ibig sabihin ng OLDER_SDK ay kailangan ng installer ng mas bagong bersyon ng Android. Kumuha ng release na sumusuporta sa iyong telepono. Ang ibig sabihin ng DEPRECATED_SDK_VERSION ay na-block ng Android ang isang app na binuo para sa mas lumang bersyon. Magtanong sa publisher ng app para sa isang mas bagong release.

<a id="apk-missing-split"></a>

#### Hindi kumpletong installer

- `INSTALL_FAILED_MISSING_SPLIT`

Ang app na ito ay nangangailangan ng higit sa isang file sa pag-install, at hindi bababa sa isa ang nawawala. I-install ito mula sa orihinal na tindahan o humingi sa publisher ng kumpletong installer.

<a id="apk-version-downgrade"></a>

#### Hindi mapapalitan ng mas lumang APK ang naka-install na bersyon

- `INSTALL_FAILED_VERSION_DOWNGRADE`

Ang APK ay mas luma kaysa sa bersyon sa iyong telepono. Kunin ang parehong bersyon o mas bago.

<a id="apk-verification-failed"></a>

#### Nabigo ang pag-verify sa pag-install

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Ang installer ay hindi pumasa sa pag-verify ng Android. Basahin ang prompt sa telepono, pagkatapos ay kunin ang APK mula sa orihinal na app store o publisher.

<a id="apk-install-confirmation-cancelled"></a>

#### Tinanggihan ang pag-install

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Tinanggihan ng telepono ang kahilingan sa pag-install. I-unlock ito at subukang muli. Kapag na-prompt, suriin ang pangalan ng app bago kumpirmahin.

- [Mga panuntunan sa pag-update ng Android app](https://developer.android.com/google/play/app-updates)
- [Minimum na bersyon ng Android para sa isang app](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14 na mga paghihigpit sa mga mas lumang app](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle split APK kinakailangan](https://developer.android.com/guide/app-bundle#other_considerations)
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

## Humihinto sa paggana ang USB debugging


<a id="usb-authorization-missing"></a>

### Walang “Pahintulutan ang USB debugging?” prompt

1. I-unlock ang telepono at tiyaking naka-on ang **USB debugging (USB debugging)** sa **Developer options (Developer options)**. Ang isang computer na pinahintulutan mo na ay maaaring hindi ma-trigger muli ang prompt. Kung ang Open Wireless Debugging sa computer ay nagpapakita ng **Ready**, maaari kang magpatuloy.
2. Tanggalin sa saksakan ang anumang USB accessory mula sa telepono, gaya ng flash drive o keyboard. Kung ang iyong telepono ay pinamamahalaan ng trabaho o paaralan at ang switch ay naka-gray out, tanungin ang administrator kung pinapayagan ang USB na paglipat ng data.


<a id="usb-locked-charge-only"></a>

### Nagcha-charge lang ang telepono kapag naka-lock

1. I-unlock ang telepono at tingnan kung nakikita ito ng computer.


<a id="usb-mode-disconnect"></a>

### Bumaba ang koneksyon pagkatapos baguhin ang USB mode

1. I-unlock ang telepono at bumalik sa USB mode na ginagamit mo bago ang pag-drop.
2. Kapag lumabas ang prompt ng pahintulot, tingnan kung para sa iyong sariling computer ito at i-tap ang **Allow (Allow)**. Kung walang prompt, tingnan ang [Walang "Allow USB debugging?" prompt](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Tingnan [ang mga hakbang sa pag-troubleshoot sa gabay sa TV](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Tingnan ang [ang mga hakbang sa pag-troubleshoot sa gabay sa pag-setup ng computer](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Tingnan [ang mga hakbang sa pag-troubleshoot sa gabay sa TV](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Tingnan ang [ang mga hakbang sa pag-troubleshoot sa gabay sa pag-setup ng computer](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Tingnan ang [ang mga hakbang sa pag-troubleshoot sa gabay sa pag-setup ng computer](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Tingnan ang [ang mga hakbang sa pag-troubleshoot sa gabay sa pag-setup ng computer](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Tingnan ang [ang mga hakbang sa pag-troubleshoot sa gabay sa pag-setup ng computer](open-wireless-debugging.md#chromebook-usb-debugging-port).
