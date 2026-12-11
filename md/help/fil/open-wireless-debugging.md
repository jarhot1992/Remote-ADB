<a id="tutorial-open-wireless-debugging"></a>

# I-on ang wireless debugging mula sa isang computer

Gumamit ng Open Wireless Debugging at isang USB cable para i-enable ang ADB port na 5555 sa mga sinusuportahang Android 5.0+ na telepono, pagkatapos ay kumonekta sa adb toolbox.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Bago ka magsimula](#preparation-title)
- [I-download at i-extract ang app](#download)
- [I-on ang USB debugging sa telepono](#prepare-phone)
- [Patakbuhin ang Open Wireless Debugging](#run-tool)
- [Ikonekta ang telepono sa adb toolbox](#connect-in-adb-toolbox)
  - [Ikonekta ang iyong sariling telepono](#connect-own-phone)
  - [Ikonekta ang isa pang telepono](#connect-another-phone)
- [Kumpirmahin ang koneksyon](#connection-check)
- [Mga karaniwang problema](#common-problems)
  - [Hindi magbubukas ang app, o hindi nakalista ang iyong telepono](#computer-usb-problems)
  - [Hindi mag-on ang wireless na pag-debug](#enable-problems)
  - [Naka-on ang pag-debug, ngunit nabigo o bumaba ang koneksyon](#connection-problems)
  - [Chromebook at Waydroid](#device-debugging-restrictions)

Ikonekta ang iyong telepono sa isang computer sa pamamagitan ng USB, pagkatapos ay gamitin ang Open Wireless Debugging upang paganahin ang ADB port `5555`. Maaari mong i-unplug ang cable at kumonekta sa adb toolbox. Dapat magpatakbo ang iyong telepono ng Android 5.0 o mas bago at suportahan ang USB debugging.

1. [Pumili ng bersyon para sa iyong computer](#download), pagkatapos ay i-download at i-extract ang Open Wireless Debugging.

   [I-download ang v1.0.6 mula sa GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Tingnan ang proyekto ng GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Ikonekta ang telepono sa pamamagitan ng USB, pagkatapos ay [i-enable ang USB debugging at pahintulutan ang iyong computer](#prepare-phone).

3. Sa ilalim ng **USB device**, hintayin ang **Ready**, piliin ang iyong telepono, at i-click ang **Enable wireless debugging**. I-unplug kapag nakumpirma ng app na naka-on ito.

4. Sa adb toolbox, kumonekta sa [iyong sariling telepono](#connect-own-phone) o [isa pang telepono](#connect-another-phone) sa port `5555`.


Nangangailangan ang adb toolbox ng Android 7.0 o mas bago. Para sa Android 5 o 6 na telepono, patakbuhin ang adb toolbox sa pangalawang telepono at sundin ang [mga hakbang sa remote na koneksyon](#connect-another-phone).

<a id="preparation-title"></a>

## Bago ka magsimula

- Magkaroon ng isang computer at isang USB cable na maaaring maglipat ng data.
- Panatilihing naka-unlock ang telepono para makita at maaprubahan mo ang prompt ng pag-debug ng USB.

<a id="download"></a>

## I-download at i-extract ang app

1. Piliin ang x64 para sa Windows, Apple silicon o Intel para sa Mac, at x64 o ARM64 para sa Linux. I-extract ang lahat ng nasa ZIP o .tar.xz file sa isang folder.


[I-download ang v1.0.6 mula sa GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Tingnan ang proyekto ng GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Nagda-download ang website ng v1.0.6

- [I-download para sa Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Para sa mga x64 PC na nagpapatakbo ng Windows 10 o 11. Sa Windows 11 ARM64, subukang patakbuhin ang build na ito sa x64 compatibility mode. · 17.0 MiB

  Pagkatapos i-extract, buksan `Open Wireless Debugging.exe`

- [I-download para sa macOS (Apple silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Para sa mga Apple na silicon na Mac na tumatakbo sa macOS 12 o mas bago. · 13.6 MiB

  Pagkatapos i-extract, buksan `Open Wireless Debugging.app`

- [I-download para sa macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Para sa Intel Mac na tumatakbo sa macOS 12 o mas bago. · 14.8 MiB

  Pagkatapos i-extract, buksan `Open Wireless Debugging.app`

- [I-download para sa Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Nangangailangan ng Linux desktop, GTK 3, at pahintulot na i-access ang mga USB na device. · 10.5 MiB

  Pagkatapos i-extract, buksan `open-wireless-debugging`

- [I-download para sa Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Nangangailangan ng Linux desktop, GTK 3, at pahintulot na i-access ang mga USB na device. · 9.2 MiB

  Pagkatapos i-extract, buksan `open-wireless-debugging`

<a id="prepare-phone"></a>

## I-on ang USB debugging sa telepono

1. Buksan ang **Mga Setting → Tungkol sa telepono** at hanapin ang **Build number (Build number)**. Sa Samsung Galaxy, pumunta sa **About phone → Software information → Build number**. Kung iba ang hitsura ng menu, hanapin ang Mga Setting para sa **Build number (Build number)**.

   ![Ang Build number ay malapit sa ibaba ng Tungkol sa telepono.](../assets/tutorials/t2.webp)

   Ang Build number ay malapit sa ibaba ng Tungkol sa telepono.

2. I-tap ang **Build number (Build number)** nang pitong beses. Ilagay ang iyong screen lock PIN o password kung sinenyasan. Kapag kinumpirma ng Android na isa kang developer, bumalik sa Mga Setting.

3. Bumalik sa **Settings (Settings)** at buksan ang **Developer options (Developer options)**, kadalasan sa ilalim ng **System (System)**. Kung hindi mo ito nakikita doon, hanapin ang Mga Setting para sa **Mga opsyon ng developer (Developer options)**.

   ![Buksan ang Mga opsyon ng Developer sa mga setting ng System.](../assets/tutorials/t3.webp)

   Buksan ang Mga opsyon ng Developer sa mga setting ng System.

4. Mag-scroll sa **Debugging** at i-on ang **USB debugging (USB debugging)**. I-tap ang **OK** kung hihilingin sa iyo ng Android na kumpirmahin.

   ![Ang USB na pag-debug ay naka-on sa mga opsyon ng Developer.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Ang USB na pag-debug ay naka-on sa mga opsyon ng Developer.

5. I-unlock ang iyong telepono at ikonekta ito sa computer gamit ang isang USB data cable. Ilunsad ang **Open Wireless Debugging** mula sa na-extract na folder.

6. Tingnan ang iyong telepono para sa **Pahintulutan ang USB debugging?** at ang RSA fingerprint ng computer. Kung nakilala mo ang computer na kakakonekta mo lang, i-tap ang **Allow (Allow)**.

   Kung dati mo nang pinayagan ang computer na ito, maaaring kumonekta ang telepono nang hindi muling ipinapakita ang prompt. Kung hindi mahanap ng app ang iyong telepono o humihingi pa rin ng pahintulot, tingnan ang [Mga problema sa Computer o USB](#computer-usb-problems).


- Kung naghihintay ka pa rin ng koneksyon, [tingnan ang USB authorization at status ng device](usb-debugging.md#connection-check).
- Kung nawawala o na-gray out ang USB debugging, tingnan ang [mga tagubilin para sa brand o operating system ng iyong telepono](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Patakbuhin ang Open Wireless Debugging

1. Ilunsad ang app mula sa na-extract na folder. Sa Windows, buksan ang `Open Wireless Debugging.exe`. Sa macOS, buksan ang `Open Wireless Debugging.app`. Sa Linux, patakbuhin ang `open-wireless-debugging`. Kung kailangan ng telepono ng awtorisasyon, [payagan ang USB debugging](#prepare-phone).

   ![Ipinapakita ng app ang "I-plug in ang iyong Android device" hanggang sa maka-detect ito ng USB na koneksyon.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   Ipinapakita ng app ang "I-plug in ang iyong Android device" hanggang sa maka-detect ito ng USB na koneksyon.

2. Hanapin ang telepono sa ilalim ng **USB device**. Hintayin ang **Ready**, lagyan ng check ang kahon para sa teleponong iyon, at i-click ang **Enable wireless debugging**. Kung maraming telepono ang nakasaksak, tingnan lamang ang gusto mong i-set up.

   Kung hindi kailanman nagpapakita ang telepono ng **Ready**, tingnan ang [Mga problema sa Computer o USB](#computer-usb-problems).

   ![Lagyan ng check ang kahon sa tabi ng iyong telepono, pagkatapos ay i-click ang Paganahin ang wireless debugging sa kanang sulok sa ibaba.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Lagyan ng check ang kahon sa tabi ng iyong telepono, pagkatapos ay i-click ang Paganahin ang wireless debugging sa kanang sulok sa ibaba.

3. Habang nakikita mo ang **Pagana...**, hayaang nakasaksak ang cable at maghintay ng kumpirmasyon.

   ![Ang pagpapagana... ay nangangahulugan na ang wireless na pag-debug ay naka-on.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Ang pagpapagana... ay nangangahulugan na ang wireless na pag-debug ay naka-on.

4. Kapag ang berdeng **Wireless debugging ay naka-on** na mensahe ay lumabas sa tabi ng iyong telepono, tanggalin ang cable. Ipinapakita ng ilang bersyon ang **Wireless debugging enabled**.

   Susunod, gamitin ang adb toolbox para [ikonekta ang iyong sariling telepono](#connect-own-phone) o [ikonekta ang isa pang telepono](#connect-another-phone).

   ![Ang IP address at port ng telepono ay lalabas sa ibaba ng berdeng mensahe.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   Ang IP address at port ng telepono ay lalabas sa ibaba ng berdeng mensahe.


<a id="connect-in-adb-toolbox"></a>

## Ikonekta ang telepono sa adb toolbox


<a id="connect-own-phone"></a>

### Ikonekta ang iyong sariling telepono

1. Buksan ang adb toolbox sa telepono na kaka-set up mo lang. Sa **Mga Device (Devices)**, i-tap ang **Magdagdag ng bagong device (Add new device)** at piliin ang **Lokal na koneksyon (Local connection)**.

2. Piliin ang **Pangkalahatang paraan (Universal method)**, pagkatapos ay i-tap ang **Magpatuloy (Continue)**. Kung nakikita mo ang **Pagsisimula** prompt, i-tap ang **OK**, pagkatapos ay mag-scroll pabalik sa itaas. I-off ang **Pairing code**.

3. Ilagay ang `127.0.0.1` bilang address at `5555` bilang port ng koneksyon, pagkatapos ay i-tap ang **Connect (Connect)**. Hindi kailangan ang Wi-Fi para sa koneksyong ito sa sarili mong telepono.


<a id="connect-another-phone"></a>

### Ikonekta ang isa pang telepono

1. Ikonekta ang parehong mga telepono sa parehong Wi-Fi network.

2. Tandaan ang IP address ng ibang telepono sa computer app. Kung hindi ito ipinapakita doon, tingnan ang mga setting ng Wi-Fi sa teleponong iyon.

3. Buksan ang adb toolbox sa iyong sariling telepono. Sa **Devices (Devices)**, i-tap ang **Magdagdag ng bagong device (Add new device)** at piliin ang **Remote connection (Remote connection)**.

4. Piliin ang **Pangkalahatang paraan (Universal method)**, pagkatapos ay i-tap ang **Magpatuloy (Continue)**. Kung nakikita mo ang **Pagsisimula** prompt, i-tap ang **OK**, pagkatapos ay mag-scroll pabalik sa itaas. I-off ang **Pairing code**.

5. Sa **IP address o domain**, ilagay ang IP address na iyong nabanggit. Ilagay ang `5555` sa **Connection port (Connection port)**, pagkatapos ay i-tap ang **Connect (Connect)**. Ang screenshot ay gumagamit ng `192.0.2.10:5555` bilang isang halimbawa. Gamitin ang aktwal na IP address ng telepono kung saan ka kumukonekta.

   ![Ilagay ang IP address ng ibang telepono at gamitin ang 5555 para sa port ng koneksyon.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Ilagay ang IP address ng ibang telepono at gamitin ang 5555 para sa port ng koneksyon.


<a id="connection-check"></a>

## Kumpirmahin ang koneksyon

1. Bumalik sa **Devices (Devices)** at tingnan kung ipinapakita ng telepono ang **Connected**.

2. I-tap ang gear sa tabi ng telepono at piliin ang **Piliin ang device na ito**. Kapag lumitaw ang **Device selected**, buksan ang Terminal.

3. Buksan ang **Terminal**. Sa ilalim ng **Listahan ng device (Device list)**, i-tap ang pangalan ng device, o lumipat sa tab nito kung nakabukas na ito. Patakbuhin ang `pwd`. Kung magpi-print ito ng path ng folder, kahit `/` lang, tumutugon ang device.

   Kung walang ibinalik na command, tingnan ang [ano ang gagawin kapag hindi gagana ang mga ADB na command](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Mga karaniwang problema


<a id="computer-usb-problems"></a>

### Hindi magbubukas ang app, o hindi nakalista ang iyong telepono

#### Hindi ma-verify ng iyong Mac ang developer ng app

1. Subukang buksan ang app nang isang beses. Pagkatapos ay pumunta sa **System Settings → Privacy & Security**, i-click ang **Open Anyway**, at kumpirmahin. Kung ang iyong Mac ay pinamamahalaan ng trabaho o paaralan, makipag-ugnayan sa iyong administrator.

- [Gabay ng Apple sa pagbubukas ng mga app sa iyong Mac](https://support.apple.com/102445)

#### Nawawala ang telepono sa listahan o kailangan pa rin ng USB na pahintulot sa pag-debug

1. I-unlock ang telepono at tingnan kung naka-on ang **USB debugging (USB debugging)**. Kung nakikita mo ang **Allow USB debugging?**, i-tap ang **Allow (Allow)**.
2. Kung hindi pa rin lumalabas ang telepono, i-unplug at muling ikonekta ang cable. Subukan ang ibang data cable o USB port kung kinakailangan.


#### Hindi pa rin nakikita ng Windows ang telepono, o nag-uulat ang Linux ng USB na error sa mga pahintulot

1. Sa Windows, i-install ang [USB driver mula sa manufacturer ng telepono](https://developer.android.com/studio/run/oem-usb). Ang Windows sa ARM ay nangangailangan ng driver na sumusuporta sa ARM64.
2. Para sa USB na error sa mga pahintulot sa Linux, sundin ang [Android's USB na mga tagubilin sa pag-debug sa pag-setup](https://developer.android.com/studio/run/device#setting-up) upang bigyan ang iyong computer account ng access sa USB device.
3. Pagkatapos i-install ang driver o ayusin ang mga pahintulot, muling ikonekta ang USB cable at muling buksan ang app.


#### Ang listahan ay patuloy na nagre-refresh, o ang telepono ay mawawala

1. Isara ang anumang iba pang tool sa computer na gumagamit ng ADB, pagkatapos ay muling buksan ang Open Wireless Debugging. Kung patuloy itong nadidiskonekta, i-update ang mga tool sa pag-debug sa iyong computer.


<a id="samsung-older-adb-detection"></a>

#### Ang isang mas lumang bersyon ng ADB ay hindi makahanap ng Samsung phone

1. Kung may kasamang ADB ang tool sa pag-debug ng iyong computer, i-update muna ang tool. Kung hiwalay mong na-install ang Google Platform-Tools, i-update sa bersyong 36.0.2 o mas bago.

- [Mga tala sa paglabas ng Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Hindi mag-on ang wireless na pag-debug

#### Hindi available ang button na paganahin

1. Kung nakikita mo ang **Pagana...**, hintayin itong matapos. Kung hindi mo pa rin ma-click ang button, tingnan kung pinili mo ang isang teleponong may markang **Ready**.


#### Nabigo ang pag-setup pagkatapos mong i-click ang Paganahin ang wireless debugging

1. Basahin ang error sa tabi ng device. Kung ang error ay nagsasabing **Unauthorized**, tingnan ang telepono para sa pag-debug ng prompt at i-tap ang **Allow (Allow)**. Kung bumaba ang koneksyon, muling ikonekta ang USB cable.
2. I-click ang **Retry** sa tabi ng device. Kung maraming telepono ang nabigo, i-click ang **Subukan muli ang mga nabigong device** upang subukang muli ang mga ito nang magkasama.
3. Kung gumagamit ang iyong telepono ng Android 11 o mas bago at mayroong **Wireless debugging (Wireless debugging)** sa Mga Setting, maaari mo ring [ipares sa mismong telepono](local-connection.md).


<a id="connection-problems"></a>

### Naka-on ang pag-debug, ngunit nabigo o bumaba ang koneksyon

#### Ang computer ay nag-uulat ng tagumpay, ngunit ang adb toolbox ay hindi makakonekta

1. Para sa sarili mong telepono, tingnan ang address at port sa [mga hakbang sa lokal na koneksyon](#connect-own-phone). Tiyaking naka-off ang **Pairing code**.
2. Para sa isa pang telepono, ihambing ang IP address at port nito sa [mga hakbang sa remote na koneksyon](#connect-another-phone). Ilagay ang parehong mga telepono sa parehong Wi-Fi network. Maaaring harangan ng mga network ng bisita ang mga koneksyon sa pagitan ng mga device.


<a id="after-restart"></a>

#### Nag-restart ang telepono o binago ang Wi-Fi network

1. Pagkatapos ng pag-restart, karaniwang kailangan mong ikonekta muli ang telepono sa pamamagitan ng USB at [i-on muli ang wireless debugging](#run-tool) sa computer app.
2. Kung binago mo lang ang mga network na Wi-Fi, ilagay ang parehong mga telepono sa parehong network at muling kumonekta gamit ang bagong IP address ng isa pang telepono at ang parehong port. Hangga't ang nakapirming port ay aktibo pa rin, maaari kang kumonekta muli nang hindi gumagamit ng computer.


<a id="device-debugging-restrictions"></a>

### Chromebook at Waydroid

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Nawawala ang “Develop Android apps” pagkatapos ng update sa Chromebook

1. Tingnan ang mga update sa **Mga Setting → Tungkol sa ChromeOS**. Pagkatapos ay hanapin ang **Develop Android apps** sa Linux development environment settings.


<a id="managed-chromebook-adb"></a>

#### Hindi available ang ADB sa isang pinamamahalaang Chromebook

1. Kung ang iyong Chromebook ay pinamamahalaan ng isang paaralan o kumpanya, tanungin ang iyong administrator kung maaaring paganahin ang ADB debugging.

- [ChromeOS ADB mga paghihigpit sa pag-debug](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Hindi mahanap ng isa pang computer ang Chromebook sa USB

1. Tingnan ang listahan ng mga sinusuportahang modelo upang makita kung sinusuportahan ng iyong Chromebook ang USB debugging at kung aling port ang gagamitin. Para sa isang koneksyon sa network, sundin ang mga hakbang sa pag-debug ng network ng ChromeOS.

- [Listahan ng Chromium ng mga modelo at port ng pag-debug ng USB](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS na gabay sa pag-debug ng network](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Maaaring kumonekta ang computer sa Waydroid, ngunit hindi makakonekta ang telepono

1. Sa default na network ng Waydroid, hindi maabot ng telepono ang IP address na ipinakita ng Waydroid. Sa Linux computer na nagpapatakbo ng Waydroid, sundin ang [mga opisyal na hakbang sa koneksyon](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Opisyal na gabay sa koneksyon ng Waydroid ADB](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Kung nawawala ang pag-debug o nabigo ang pagpapares, hanapin ang [ADB na koneksyon at mga problema sa pahintulot](device-debugging-restrictions.md) para sa iyong modelo.
- Kung tumanggi ang Android sa isang utos pagkatapos mong kumonekta, tingnan ang [kung ano ang titingnan kapag tinanggihan ka ng Pahintulot](FAQ.md#faq-permission-denied).
