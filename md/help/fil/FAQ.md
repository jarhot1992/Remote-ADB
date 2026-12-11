<a id="faq"></a>

# Mga FAQ

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga kategorya ng FAQ

- [Pagkonekta at pagpapares](#faq-group-connection-and-pairing)
- [Mga problema sa koneksyon](#faq-group-connection-troubleshooting)
- [Mga problema sa app at tool](#faq-group-app-and-tool-troubleshooting)
- [Mga utos at pahintulot](#faq-group-commands-and-permissions)
- [Pagbawi ng data](#faq-group-data-recovery)
- [Gamit ang mga kasangkapan](#faq-group-features-and-learning)
- [Pagkapribado at seguridad](#faq-group-privacy-and-security)

[Ayusin ang ADB na koneksyon at mga problema sa pahintulot](device-debugging-restrictions.md)

Hanapin ang iyong device ayon sa brand o modelo, o i-troubleshoot ang error na nakikita mo. Humingi ng tulong sa mga nawawalang switch sa pag-debug, nabigong pagpapares, mga naputol na koneksyon, at mga error sa pahintulot.

<a id="faq-group-connection-and-pairing"></a>

## Pagkonekta at pagpapares

<a id="faq-connection-methods"></a>

### Aling device ang gusto mong ikonekta?

Sa adb toolbox, buksan ang **Devices → Add new device**. Piliin ang **Lokal na koneksyon (Local connection)** upang ikonekta ang teleponong gumagamit ng adb toolbox. Piliin ang **Remote na koneksyon (Remote connection)** para sa ibang device. Kung pipiliin mong mag-set up ng wireless debugging mula sa isang computer, maghanda ng isang computer at isang USB data cable.

#### Ikonekta ang iyong sariling telepono · Lokal na koneksyon

Sa adb toolbox, i-tap ang **Magdagdag ng bagong device (Add new device)**, pagkatapos ay piliin ang **Lokal na koneksyon (Local connection)**.

[Ikonekta ang iyong sariling telepono](local-connection.md#section-1)

##### Shizuku · Inirerekomenda

Sa isang teleponong may **Wireless debugging (Wireless debugging)** (Android 11 o mas bago), buksan ang dialog ng pagpapares at ilagay ang code nito sa notification na adb toolbox sa parehong teleponong iyon.

[Panoorin kung paano ipares sa iyong telepono](https://youtube.com/shorts/5k7PbHxuu_8)

##### Unibersal na pamamaraan

Ilagay ang address at port na ipinapakita sa iyong telepono. Kung manu-mano kang magpares, panatilihing bukas ang Mga Setting at adb toolbox sa split screen.

[Panoorin ang walkthrough ng lokal na koneksyon](https://youtube.com/shorts/ePioznkFEVg)

##### Paraan ng terminal

Maglagay ng ADB command sa adb toolbox terminal para kumonekta sa teleponong ito.

[Panoorin kung paano kumonekta nang lokal mula sa terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Ikonekta ang isa pang device · Remote na koneksyon

Ilagay ang iyong telepono at ang iba pang telepono, tablet, o TV sa parehong Wi-Fi network. Para sa isang display ng kotse na Android na sumusuporta sa pag-debug ng network, sundin ang mga hakbang sa hotspot sa gabay sa pagpapakita ng kotse.

[Kumonekta sa isa pang telepono o tablet](remote-connection.md#section-1)

[Kumonekta ng Android TV o streaming box](android-tv.md#section-1)

[Kumonekta ng Android na display ng kotse](automotive.md#section-1)

##### Unibersal na pamamaraan · Inirerekomenda

Ilagay ang address at port ng koneksyon ng ibang device. Kung nangangailangan ito ng pagpapares, ilagay din ang port at code ng pagpapares nito.

[Panoorin ang walkthrough ng malayuang koneksyon](https://youtube.com/shorts/zF-EuqXL35c)

##### Paraan ng terminal

Maglagay ng ADB command sa adb toolbox terminal para kumonekta sa ibang device.

[Panoorin kung paano kumonekta nang malayuan mula sa terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### I-on ang wireless debugging mula sa isang computer

Gumagana ang pag-setup ng computer sa Android 5.0 at mas bago, kasama ang Android 11 at mas bago. Kailangang suportahan ng iyong telepono ang ADB at hayaan kang i-on ang USB debugging. I-on ang **USB debugging (USB debugging)**, isaksak ang telepono sa computer gamit ang USB data cable, at i-tap ang **Allow (Allow)** sa telepono kung sinenyasan. Kapag sinabi ng computer na naka-on ang wireless debugging, i-unplug ang cable at piliin ang **Universal method (Universal method)** sa adb toolbox. Upang ikonekta ang isang Android 5 o 6 na telepono, patakbuhin ang adb toolbox sa isang hiwalay na telepono gamit ang Android 7.0 o mas bago.

[Tingnan kung paano i-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md#download)

Para sa Android built-in **Wireless debugging (Wireless debugging)**, kunin ang IP address at **Connection port (Connection port)** mula sa pangunahing screen. Buksan ang **Pair device with pairing code (Pair device with pairing code)** para mahanap ang **Pairing port (Pairing port)** at anim na digit na code.

**Hindi mahanap ang Wireless debugging?** Tumingin muna sa **Developer options (Developer options)**. Kung ang isang telepono ay walang switch na iyon, subukang i-on ang wireless na pag-debug mula sa isang computer. Para sa isang TV, tingnan ang Android TV na gabay upang makita kung sinusuportahan nito ang pag-debug ng network.

**Ipinares ngunit hindi makakonekta?** Kung gumagamit ka ng built-in na Wireless debugging ng Android, tiyaking naka-on pa rin ito at tingnan ang kasalukuyang port ng koneksyon sa pangunahing screen. Kapag nagkokonekta ng dalawang device, ilagay ang mga ito sa parehong Wi-Fi network. Kung ikaw ay nasa isang guest network na humaharang sa mga koneksyon sa pagitan ng mga device, subukan ang iyong pangunahing Wi-Fi network.

<a id="faq-connection-setup"></a>

### Ano ang kailangan kong ikonekta ang isang device?

Hanapin ang **Wireless debugging (Wireless debugging)** sa device na gusto mong ikonekta. Para sa isa pang telepono, tablet, o TV, ilagay ang parehong device sa parehong Wi-Fi network. Kung nagkokonekta ka ng isang display ng kotse sa pamamagitan ng hotspot ng iyong telepono, sundin ang gabay sa pagpapakita ng kotse.

**Magpares nang walang computer.** Gumamit ng teleponong gumagamit ng Android 11 o mas bago na mayroong **Wireless debugging (Wireless debugging)**. Ikonekta ito sa Wi-Fi bago i-on ang pag-debug.

Para sa sarili mong telepono, tingnan ang [paano i-on ang Wireless debugging](local-connection.md#section-1).

Para sa isa pang telepono o tablet, tingnan ang [paano mag-set up ng pag-debug sa device na iyon](remote-connection.md#section-1).

**Mag-set up mula sa isang computer.** Kakailanganin mo ng isang computer at isang USB cable na maaaring maglipat ng data. Gumagana ang paraang ito sa mga sinusuportahang Android device na nagpapatakbo ng Android 5.0 o mas bago.

Sundin ang [USB na mga hakbang sa pag-debug](open-wireless-debugging.md#prepare-phone) upang ikonekta ang telepono sa iyong computer at pahintulutan ang pag-debug. I-on ang wireless debugging sa computer app, pagkatapos ay [ilagay ang address at port sa adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**TV o car display.** Tingnan kung sinusuportahan ng device ang ADB, pagkatapos ay sundin ang gabay nito. Ang **USB debugging (USB debugging)** switch lamang ay hindi ginagarantiyahan na ang device ay tumatanggap ng mga koneksyon sa network.

[Kumonekta sa isang Android TV](android-tv.md#section-1)

[Kumonekta ng Android na display ng kotse](automotive.md)

<a id="faq-local-connection"></a>

### Paano ko ikokonekta ang sarili kong telepono?

Kung sinusuportahan ng iyong telepono ang ADB, maaari kang gumamit ng computer para paganahin ang port 5555 nang walang pagpapares na code. Gumagana ito sa Android 5.0 at mas bago, kasama ang Android 11 at mas bago. Kung ang iyong telepono ay may switch na **Wireless debugging (Wireless debugging)**, maaari mo ring ipares mismo sa telepono.

#### Sa isang teleponong may Wireless debugging

1. Buksan ang **Devices (Devices)** sa adb toolbox at i-tap ang **Magdagdag ng bagong device (Add new device)**.
2. Piliin ang **Lokal na koneksyon → Shizuku**, pagkatapos ay i-tap ang **Magpatuloy (Continue)**.

Gamitin ang [gabay sa pagkonekta sa iyong sariling telepono](local-connection.md) upang i-on ang pag-debug, payagan ang pag-access, at ilagay ang code ng pagpapares.

**I-set up mula sa isang computer.** Sundin muna ang [gabay sa pag-setup gamit ang computer](open-wireless-debugging.md#download). Sa Android 7.0 o mas bago, sundin ang [mga hakbang sa lokal na koneksyon](open-wireless-debugging.md#connect-own-phone) pagkatapos ng setup. Para sa teleponong gumagamit ng Android 5 o 6, [kunekta nang malayuan](open-wireless-debugging.md#connect-another-phone) mula sa isa pang telepono.

Kung ipinares ang telepono ngunit hindi kumonekta, tingnan kung ang **Devices (Devices)** ay nagpapakita ng **Pairing mode** o **TCP/IP wireless mode** sa ilalim ng pangalan nito. Pagkatapos ay sundin ang [mga hakbang sa muling pagkonekta para sa iyong sariling telepono](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Maaari ko bang ikonekta ang aking sariling telepono nang walang computer?

Oo, kung tumatakbo ito ng Android 11 o mas bago at mayroong **Wireless debugging (Wireless debugging)**.

1. Ikonekta ang iyong telepono sa Wi-Fi.
2. Sundin ang [mga hakbang sa pagpapares para sa iyong sariling telepono](local-connection.md).

Sa Android 10 o mas maaga, o kapag nawawala ang **Wireless debugging (Wireless debugging)** switch, karaniwang kailangan mo ng computer para sa pag-setup. Sundin ang [mga hakbang sa pag-setup ng computer](open-wireless-debugging.md#prepare-phone). Kapag nakumpirma ng computer na naka-on ang pag-debug, i-unplug ang cable at kumonekta mula sa adb toolbox.

Kung aktibo pa rin ang fixed port na 5555, [ilagay ang address at port sa adb toolbox](open-wireless-debugging.md#connect-own-phone) upang muling kumonekta. Pagkatapos mag-restart ang telepono, karaniwang kailangan mong paganahin muli ang nakapirming port.

<a id="faq-wireless-pairing-code"></a>

### Saan ko mahahanap ang wireless pairing code, at saan ko ito ilalagay?

Sa device na gusto mong ikonekta, pumunta sa **Developer options → Wireless debugging → Ipares device with pairing code** para makita ang anim na digit na code. Para ipares ang sarili mong telepono sa **Shizuku**, buksan ang notification **Wireless pairing** at i-tap ang **Enter pairing code**. Para sa isa pang telepono o tablet, iwanan ang code nito sa screen at ilagay ito sa adb toolbox sa iyong telepono.

Kung nakumpirma na ng computer na naka-on ang wireless debugging, i-off ang **Pairing code** sa adb toolbox. Gamitin ang address at port mula sa [mga hakbang sa koneksyon](open-wireless-debugging.md#connect-in-adb-toolbox).

[Ilagay ang code mula sa notification shade](local-connection.md#section-2)

Para sa isa pang telepono o tablet, [manu-manong ipasok ang mga detalye ng pagpapares](remote-connection.md#section-2).

Upang manu-manong ipares sa iyong sariling telepono, ilagay ang Mga Setting at adb toolbox sa split screen. Kung hindi sinusuportahan ng iyong telepono ang split screen, gamitin ang notification para ipares.

Kung gumagamit ka ng dalawang telepono, hayaang bukas ang dialog ng pagpapares sa kabilang telepono habang pinupunan mo ang form sa adb toolbox sa iyo.

#### Ipares ang sarili mong telepono sa split screen

1. Sa adb toolbox, piliin ang **Lokal na koneksyon → Universal na paraan**, pagkatapos ay i-tap ang **Magpatuloy (Continue)**.
2. I-on ang **Code ng pagpapares** at i-off ang **I-enable ang TCP/IP 5555 (inirerekomenda)**. Gamitin ang port ng koneksyon mula sa pangunahing **Wireless debugging (Wireless debugging)** screen.
3. Ilagay ang Mga Setting at adb toolbox sa split screen para manatiling nakikita ang dalawa.
4. Sa pangunahing **Wireless debugging (Wireless debugging)** screen ng iyong telepono, tandaan ang IP address at port ng koneksyon.
5. Buksan ang dialog ng pagpapares, tandaan ang port at code ng pagpapares, at hayaang bukas ang dialog.
6. Sa adb toolbox, ilagay ang IP address, port ng koneksyon, port ng pagpapares, at code. Panatilihing bukas ang dialog ng pagpapares sa Mga Setting.
7. I-tap ang **Pair** at hintayin ang **Device paired. Maaari ka na ngayong kumonekta.** Pagkatapos ay i-tap ang **Kumonekta (Connect)**.

Maaaring baguhin ng muling pagbubukas ng dialog ng pagpapares ang code at port ng pagpapares. Gamitin ang mga numero sa bukas na dialog.

<a id="faq-wireless-pairing-port"></a>

### Aling port ang ilalagay ko kapag nagpapares?

Sa adb toolbox, punan ang **Connection port (Connection port)** ng numero pagkatapos ng colon sa pangunahing **Wireless debugging (Wireless debugging)** na screen. Para sa **Pairing port (Pairing port)**, gamitin ang numero pagkatapos ng colon sa **Pair device with pairing code (Pair device with pairing code)** dialog.

Maaaring magbago ang port ng koneksyon kung isasara at i-on mo ang Wireless debugging. Kapag muling kumonekta, gamitin ang port na ipinapakita sa pangunahing screen ngayon.

**Gumagamit ng fixed port 5555?** Kung naka-enable na ang port, ilagay ang `5555` sa ilalim ng **Connection port (Connection port)** at i-off ang **Pairing code**. Tingnan ang [halimbawa ng address](open-wireless-debugging.md#connect-in-adb-toolbox).

Para sa isa pang telepono o tablet, tingnan ang [halimbawa ng form ng pagpapares](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Mga problema sa koneksyon

<a id="faq-connection-troubleshooting"></a>

### Bakit hindi kumonekta ang aking device pagkatapos ipares o lumabas sa USB?

Kung ipinares ang device ngunit hindi kumonekta, buksan ang pangunahing **Wireless debugging (Wireless debugging)** screen sa device na iyon. Ilagay ang kasalukuyang IP address at port ng koneksyon nito sa adb toolbox at i-tap ang **Connect (Connect)**. Kailangan mo lang muling ipares kung hindi na gumagana ang lumang pagpapares.

**Hindi na-detect ng computer ang iyong telepono sa USB?** I-unlock ang telepono, i-on ang **USB debugging (USB debugging)**, at i-tap ang **Allow (Allow)** kung na-prompt. Ikonekta itong muli gamit ang isang USB data cable. Kung wala pa rin ito sa listahan, tingnan ang [pagsusuri sa USB cable, driver, at mga pahintulot](open-wireless-debugging.md#computer-usb-problems).

#### Hindi makakonekta ang device

1. Kung gumagamit ka ng built-in na Wireless debugging ng Android, tiyaking naka-on pa rin ang switch. Kung gumagamit ka ng nakapirming port na 5555, karaniwang kakailanganin mong i-enable itong muli pagkatapos i-restart ang telepono.
2. Para sa isa pang telepono, tablet, o TV, ikonekta ang parehong device sa parehong Wi-Fi network. Lumipat ng mga network kung bina-block ng iyong bisitang Wi-Fi ang mga koneksyon sa pagitan ng mga device.
3. Para sa built-in na Wireless debugging ng Android, tingnan ang IP address at port ng koneksyon sa pangunahing **Wireless debugging (Wireless debugging)** screen ng device. Para sa fixed port 5555, suriin ang mga ito sa [mga hakbang sa koneksyon gamit ang nakapirming port](open-wireless-debugging.md#connect-in-adb-toolbox).

**Gustong mag-set up mula sa isang computer?** Sa mga sinusuportahang teleponong gumagamit ng Android 5.0 o mas bago, kasama ang Android 11 at mas bago, [i-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md#prepare-phone).

**Nakumpirma ba ng computer na naka-on ang pag-debug?** Maaari mong laktawan ang pagpapares. Suriin ang uri ng koneksyon, IP address, at port laban sa [mga hakbang sa adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Naka-off ba ang switch o huminto ang USB debugging sa charge-only mode?** Tingnan ang [USB na mga setting ng pag-debug para sa iyong modelo](device-debugging-restrictions.md#usb-debugging).

Kung kailangan mong muling ipares, sundin ang mga hakbang para sa iyong device.

Ang iyong sariling telepono: [ipares sa pamamagitan ng notification](local-connection.md#section-2).

Isa pang telepono o tablet: [manual na ipares](remote-connection.md#section-2).

Kung ang iyong sariling telepono ay ipinares pa rin, sundin ang [mga hakbang sa muling pagkonekta](local-connection.md#connection-check).

#### Kumokonekta ang device, ngunit nagpapakita ng error ang isang tool

1. Sa **Devices (Devices)**, i-tap ang gear sa tabi ng device at piliin ang **Disconnect**.
2. Kumonekta muli, pagkatapos ay buksan muli ang gear menu at piliin ang **Piliin ang device na ito**.
3. Buksan muli ang tool na nagpakita ng error.

Kung bumalik ang error, tingnan kung may update kung saan mo na-download ang app, pagkatapos ay muling buksan ito. Kung na-install mo ito mula sa Google Play, tingnan ang [pahina ng adb toolbox sa tindahan](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Maaaring burahin ng pag-uninstall ang data na nakaimbak sa app. Bago muling i-install, i-save ang mga file at setting na kailangan mo at tiyaking available pa rin ang orihinal na pag-download.

<a id="faq-unauthorized-device"></a>

### Bakit sinasabi ng ADB na "hindi awtorisado"?

Kung ipinapakita ng ADB ang `unauthorized` o binanggit ang `$ADB_VENDOR_KEYS`, kadalasang hindi pinapahintulutan ng teleponong kinokonekta mo ang ADB. Para sa USB o fixed-port debugging, i-unlock ang telepono at i-tap ang **Allow (Allow)** kapag na-prompt. Kung nagpares ka sa isang code, alisin ang lumang pagpapares sa teleponong iyon at muling ipares.

1. I-unlock ang teleponong gusto mong ikonekta. Kung nakasaksak ito ng USB, ilunsad ang **Open Wireless Debugging** sa computer. Kung gumagamit ka ng fixed port, i-tap ang **Connect (Connect)** sa adb toolbox.
2. I-tap ang **Allow (Allow)** kapag hiniling ng telepono na payagan ang pag-debug. Para sa fixed-port na koneksyon, tingnan kung ipinapakita na ngayon ng device ang **Connected** sa adb toolbox.

Kung nakikita mo pa rin ang "Hindi awtorisado" pagkatapos ng wireless na pagpapares, buksan ang **Wireless debugging (Wireless debugging)** sa teleponong gusto mong ikonekta, kalimutan ang adb toolbox pagpapares, at ipares muli.

Ang iyong sariling telepono: [ipares sa pamamagitan ng notification](local-connection.md#section-2).

Isa pang telepono o tablet: [manual na ipares](remote-connection.md#section-2).

Kung lumalabas pa rin ang device bilang hindi awtorisado, maaari mong i-reset ang ADB key sa adb toolbox. Maaaring kailanganin mong muling pahintulutan ang iba pang mga device sa susunod na kumonekta ka sa kanila.

#### I-reset ang ADB key

1. Sa mga setting ng adb toolbox, i-tap ang **I-reset ang ADB key**.
2. Ipares muli o payagan ang koneksyon sa telepono kapag sinenyasan.

<a id="faq-pairing-client-error"></a>

### Paano kung hindi masimulan ng adb toolbox ang pagpapares ng kliyente?

Sa teleponong gusto mong kumonekta, buksan ang **Wireless debugging → Ipares ang device sa pagpapares ng code**. Iwanang bukas ang dialog.

1. Para sa isa pang telepono, ilagay ang parehong mga telepono sa parehong Wi-Fi network.
2. Sa teleponong gusto mong kumonekta, i-off at i-on ang **Wireless debugging (Wireless debugging)**, pagkatapos ay i-tap ang **Ipares ang device sa pagpapares ng code (Pair device with pairing code)**.
3. Panatilihing bukas ang dialog at subukang muli gamit ang pagpapares na port at code na ipinapakita nito ngayon.

#### Walang pagpapares na notification sa iyong sariling telepono

1. Payagan ang mga notification mula sa adb toolbox sa Mga Setting ng Android.
2. Bumalik sa gabay sa koneksyon sa app at i-tap ang **Connect (Connect)**.

Maaari mo ring piliin ang **Pangkalahatang paraan (Universal method)** at [manu-manong ipasok ang mga detalye ng pagpapares](#faq-wireless-pairing-code).

Kung nabigo pa rin ang pagpapares, tingnan kung may update kung saan mo na-download ang app, pagkatapos ay muling buksan ito at subukang muli. Kung na-install mo ito mula sa Google Play, tingnan ang [pahina ng adb toolbox sa tindahan](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [gabay sa wireless na pagpapares sa Android](https://developer.android.com/tools/adb#wireless)

Ang iyong sariling telepono: [ipares sa pamamagitan ng notification](local-connection.md#section-2).

Isa pang telepono o tablet: [manual na ipares ang ibang device](remote-connection.md#section-2).

Kung nabigo ang code sa sandaling ipasok mo ito, o patuloy na hinahanap ng app ang serbisyo ng pagpapares, sundin ang [mga hakbang sa pag-troubleshoot ng wireless pairing](device-debugging-restrictions.md#wireless-pairing).

Kung mayroon kang computer, maaari mo ring [i-set up ang wireless debugging sa USB](open-wireless-debugging.md#prepare-phone) sa isang sinusuportahang telepono na gumagamit ng Android 5.0 o mas bago. Kapag naka-on na ito, kumonekta mula sa adb toolbox nang hindi muling nagpapares.

<a id="faq-adb-server"></a>

### Paano kung ang serbisyo ng ADB ay hindi magsisimula o huminto sa pagtugon?

1. Sa adb toolbox, buksan ang **Devices (Devices)** at i-tap ang **Restart** sa **ADB service** card.
2. Maghintay hanggang ipakita ng serbisyo ang **Tumatakbo**, pagkatapos ay ikonekta ang device.
3. I-tap ang gear sa tabi ng device at piliin ang **Piliin ang device na ito**.
4. Baguhin ang **ADB service port** sa mga setting lamang kung ang error ay nagsasabi na ang port ay ginagamit na.

Ang **ADB service port** ay para sa serbisyong tumatakbo sa telepono kung saan mo binuksan ang adb toolbox.

Kapag kumokonekta sa isang telepono o TV, ilagay ang port ng koneksyon na ipinapakita sa device na iyon.

<a id="faq-unstable-connection"></a>

### Ano ang maaari kong gawin kung ang aking ADB na koneksyon ay patuloy na bumababa?

#### Ang built-in na Wireless debugging ng Android

1. Tingnan kung naka-on pa rin ang telepono sa Wi-Fi at naka-on pa rin ang **Wireless debugging (Wireless debugging)**.
2. Pagkatapos magpalit ng mga network o i-on muli ang Wireless debugging, tingnan ang IP address at connection port sa pangunahing screen nito. Ilagay ang na-update na mga detalye sa adb toolbox.

**Kung na-enable mo na ang fixed port 5555.** Para sa sarili mong telepono, patuloy na gamitin ang `127.0.0.1:5555`. Para sa isa pang telepono, tingnan ang bagong IP address ng teleponong iyon pagkatapos lumipat ng network at panatilihin ang port `5555`.

#### Bumababa ang koneksyon kapag nag-lock ang screen o napupunta ang app sa background

1. Sa mga setting ng adb toolbox, i-tap ang **Balewalain ang pag-optimize ng baterya** upang payagan ang app na tumakbo sa background.
2. Kung may hiwalay na setting ang iyong telepono para sa mga background na app, payagan ang adb toolbox na tumakbo din doon, pagkatapos ay muling kumonekta.

Kung kumokonekta ka sa sarili mong telepono at aktibo ang TCP/IP 5555, maaari mong i-off ang Wi-Fi. Tingnan ang [gumamit ng nakapirming port sa iyong sariling telepono](local-connection.md#tcpip-on-pairing).

Pagkatapos i-restart ang telepono, karaniwang kailangan mong paganahin muli ang nakapirming port. Kung gumamit ka ng computer, sundin ang [mga hakbang upang i-on muli ang pag-debug](open-wireless-debugging.md#after-restart). Kung nagpares ka mula sa isang notification, sundin ang [mga hakbang upang muling ikonekta ang iyong sariling telepono](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Paano kung ang koneksyon ay natigil o nag-hang ang isang utos?

#### Ang app ay nananatili sa "Kumokonekta"

1. Kung ipinares mo ang isang code, tingnan kung naka-on ang **Wireless debugging (Wireless debugging)** at kumpirmahin ang IP address at port ng koneksyon sa pangunahing screen nito. Para sa isang nakapirming port, tiyaking aktibo pa rin ito. Karaniwang kakailanganin mong paganahin itong muli pagkatapos ng pag-restart.
2. Para sa isa pang telepono, tiyaking ang parehong mga telepono ay nasa parehong Wi-Fi network at muling kumonekta.

#### Nakakonekta ang device, ngunit walang ibinabalik na utos

1. Buksan ang **Terminal** at pumili ng session na hindi nagpapatakbo ng isa pang command.
2. Ipasok ang `pwd` upang makita ang kasalukuyang folder.

Kung magpi-print ang `pwd` ng landas ng folder, gumagana ang koneksyon. Maaaring tumatakbo pa rin ang iyong orihinal na utos.

Kung walang ibinalik ang `pwd`, sundin ang [mga hakbang upang muling kumonekta at subukang muli ang isang command](#faq-command-not-working).

Maaaring magtagal ang mga command na nag-scan ng maraming file o gumagawa ng maraming output. Ang mga utos tulad ng mga live na log ay patuloy na tumatakbo hanggang sa ihinto mo ang mga ito.

<a id="faq-multiple-devices"></a>

### Paano ako pipili sa pagitan ng ilang device o emulator?

Sa **Devices (Devices)**, gamitin ang **Piliin ang device na ito** sa telepono, TV, o emulator na dapat tumanggap ng iyong mga command. Hanapin ang **Device selected** bago bumalik sa tool.

1. Buksan ang **Mga Device (Devices)** sa adb toolbox. Kung nawawala ang device, i-tap ang **I-refresh ang listahan ng device**.
2. Hanapin ang device, i-tap ang gear sa kanan, at piliin ang **Piliin ang device na ito**.
3. Kapag nakita mo na ang **Device selected**, bumalik sa terminal at ilagay ang iyong command.

Kung gumagamit ka ng ADB mula sa isang computer terminal, gamitin ang serial number ng device para tukuyin kung aling device ang dapat makatanggap ng command.

[Mga halimbawa ng pagpili ng device](#r7-adb-设备选择命令) · [Dokumentasyon ng Android ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### ADB command para sa pagpili ng device

Kung kailangan mo lang i-enable ang TCP/IP 5555, buksan ang [Open Wireless Debugging](open-wireless-debugging.md), piliin ang telepono, at i-click ang **Enable wireless debugging**. Ang app ay kasama ng ADB. Ipinapakita ng mga halimbawa sa ibaba kung paano pumili ng device nang manu-mano.

Patakbuhin ang mga command na ito sa iyong computer. Kung wala kang ADB, kunin ang package para sa iyong computer mula sa [opisyal na pahina ng pag-download ng Platform-Tools](https://developer.android.com/tools/releases/platform-tools) at i-extract ito.

Magbukas ng terminal sa na-extract na `platform-tools` na folder.

Sa Windows PowerShell, palitan ang `adb` sa simula ng bawat command ng `.\adb`. Sa macOS o Linux, gamitin ang `./adb`. Iwanan ang natitirang utos tulad ng ipinapakita.

1. Ipasok ang sumusunod na command upang makita ang listahan ng iyong device.

   ```sh
   adb devices
   ```

   Ang halimbawang ito ay naglilista ng isang telepono, isang TV, at isang emulator. Gamitin ang serial number na ipinapakita sa iyong sariling computer.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Hanapin ang device at kopyahin ang identifier mula sa unang column. Ang pangalawang column ay nagbabasa ng `device` kapag nakakonekta ito. Sa halimbawang ito:

   Ang `R58N123ABCD` ay isang teleponong konektado ng USB.

   Ang `192.168.1.50:5555` ay isang TV na konektado sa Wi-Fi.

   Ang `emulator-5554` ay isang Android emulator na tumatakbo sa iyong computer.

   Gamitin ang identifier at port mula sa sarili mong listahan ng device.

3. Bago patakbuhin ang alinmang halimbawa, palitan ang identifier pagkatapos ng `-s` ng iyong kinopya.

   Tingnan ang bersyon ng Android ng telepono

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Tingnan ang bersyon ng Android ng TV

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Basahin ang numero ng bersyon na ibinalik ng command.

   Halimbawang output

   ```text
   14
   ```

   Dito, ang ibig sabihin ng `14` ay ang piniling device ay tumatakbo sa Android 14. Maaaring magpakita ng ibang bersyon ang iyong device.

Ang `-s` na opsyon ay pumipili ng device para sa isang command sa isang pagkakataon. Isama ang `-s DEVICE_ID` sa bawat kasunod na command.

Kung ang listahan ay nagpapakita ng `unauthorized`, tingnan ang [paano pahintulutan ang device](#faq-unauthorized-device).

Kung ang listahan ay nagpapakita ng `offline`, tingnan ang [pag-troubleshoot ng koneksyon](#faq-connection-troubleshooting) at muling kumonekta.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Mga problema sa app at tool

<a id="faq-app-not-working"></a>

### Bakit hindi magbubukas o gagana ang adb toolbox?

#### Ang app ay hindi magbubukas o patuloy na nag-crash

1. Tingnan kung may update kung saan mo na-download ang app. Kung na-install mo ito mula sa Google Play, buksan ang [pahina ng adb toolbox sa tindahan](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Muling buksan ang app.

Kung hindi makakatulong ang isang update, subukang i-install muli. Maaaring burahin ng pag-uninstall ang data ng app. I-save muna ang anumang mga file at setting na kailangan mo, at tingnan kung maaari mo pa ring i-download ang app mula sa parehong lugar.

#### Nagbubukas ang app, ngunit hindi gumagana ang isang tool

1. Buksan ang **Devices (Devices)** at tingnan kung ipinapakita ng device na gusto mo ang **Connected**.
2. Kung hindi ito nakakonekta, gamitin ang [checklist ng koneksyon](#faq-connection-setup) para tingnan ang mga setting ng pag-debug, ang IP address, at ang port.
3. I-tap ang gear sa tabi ng device at piliin ang **Piliin ang device na ito**.
4. Kung isang tool lang ang nagpapakita ng error, tingnan ang [ano ang gagawin kapag nagpakita ng error ang isang tool](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Bakit hindi magbubukas ang mga tool kung ang device ay nagpapakita ng "Konektado"?

Sa **Devices (Devices)**, buksan ang gear menu sa tabi ng nakakonektang telepono o TV at piliin ang **Piliin ang device na ito**. Buksan ang tool kapag nakita mo ang **Device selected**. Kung hindi pa rin ito maglo-load, muling kumonekta at subukang muli.

1. Sa **Devices (Devices)**, i-tap ang gear sa tabi ng device at piliin ang **Disconnect**.
2. Ikonekta muli ang device, pagkatapos ay piliin ang **Piliin ang device na ito** mula sa gear menu nito.
3. Buksan muli ang tool.

Kung gumagana ang mga terminal command at isang tool lang ang hindi magbubukas, tingnan ang [kung ano ang gagawin kapag nagpakita ng error ang isang tool](#faq-tool-errors).

Ang ilang tool ay nangangailangan ng access sa impormasyon ng device o mga feature ng system. Ang gumaganang koneksyon ay hindi nagbibigay ng pahintulot para sa bawat pagkilos.

Kung makakita ka ng ADB na error sa pahintulot, hanapin ang error sa [gabay sa mga pahintulot sa pag-debug](device-debugging-restrictions.md#adb-permissions).

<a id="faq-tool-errors"></a>

### Ano ang dapat kong gawin kung nagpapakita ng error ang isang tool?

1. Sa **Devices (Devices)**, hanapin ang device na gusto mo at tingnan kung ipinapakita nito ang **Connected**.
2. I-tap ang gear sa kanan at piliin ang **Piliin ang device na ito**.
3. Muling buksan ang tool at ulitin ang pagkilos. Kopyahin ang buong error o kumuha ng screenshot.
4. Kung maulit ito, tandaan ang modelo ng telepono, bersyon ng Android, bersyon ng app, at kung ano ang na-tap mo bago ang error. Isama ang buong error sa iyong ulat.
5. Bago magbahagi ng screenshot, takpan ang mga code ng pagpapares at iba pang pribadong impormasyon.
6. Ipadala ang ulat mula sa **Feedback** sa app o mag-email sa `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Bakit patuloy na binubuksan ng app ang screen ng impormasyon ng App ng Android?

Tingnan kung may update kung saan mo na-download ang app, pagkatapos ay muling buksan ito. Kung na-install mo ito mula sa Google Play, gamitin ang [pahina ng adb toolbox sa tindahan](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Bubukas ang impormasyon ng app kapag nagbukas ka ng file o nag-save ng screenshot

1. Sa iyong telepono, pumunta sa **Mga Setting → Apps**, hanapin ang adb toolbox, at tingnan ang mga pahintulot ng file nito.
2. Sa Android 11 o mas bago, hanapin ang Mga Setting para sa **All file access** at payagan ito para sa adb toolbox. Sa mga mas lumang bersyon ng Android, payagan ang access sa storage.
3. Bumalik sa adb toolbox at subukang buksan ang file o i-save muli ang screenshot.

Kung bubukas ang **impormasyon ng app** sa tuwing sisimulan mo ang app at hindi sinabi sa iyo kung aling pahintulot ang kailangan, gamitin ang opsyon sa feedback ng in-app upang ilarawan kung ano ang nangyari bago bumukas ang screen.

<a id="faq-libfs-error"></a>

### Paano kung ang `lib/arm/libfs.so` ay hindi ma-access o mahanap?

Basahin ang buong error na nagbabanggit ng `lib/arm/libfs.so`. Tandaan kung ito ay lumitaw noong binuksan ang app o pagkatapos mong magpatakbo ng isang command.

1. Tingnan kung may update kung saan mo na-download ang app. Kung na-install mo ito mula sa Google Play, buksan ang [pahina ng adb toolbox sa tindahan](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Pagkatapos mag-update, muling buksan ang app at subukang muli.
2. Kung ito ay nagmula sa isang command na iyong inilagay, tingnan kung ito ay tumutukoy sa isang path mula sa isang mas lumang bersyon ng app at kung ang file ay umiiral pa rin doon.
3. Kung patuloy itong nangyayari, ipadala ang buong error, bersyon ng app, at ang mga hakbang na humantong dito sa pamamagitan ng in-app na feedback.

<a id="faq-storage-permission"></a>

### Bakit kailangan ng adb toolbox ng access sa mga file sa aking telepono?

Kailangan ng adb toolbox ng access sa storage ng iyong telepono upang mag-browse ng mga lokal na file, mag-save ng mga file mula sa isa pang device, o mag-save ng mga screenshot.

Sa Android 11 at mas bago, humihingi ang Android ng **All file access**. Sa mga mas lumang bersyon, payagan ang pag-access sa storage kapag na-prompt.

Nalalapat ang pahintulot na ito sa storage sa teleponong gumagamit ng adb toolbox. Sa ibang telepono, nakadepende ang pag-access sa file sa mga pahintulot ng system ng teleponong iyon. Ang mga pribadong folder ng ibang app ay mananatiling protektado. [mga pahintulot sa nakabahaging storage ng Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Bakit nasa aking telepono ang adb toolbox?

1. Buksan ang **Settings → Apps**, hanapin ang adb toolbox, at buksan ang **App info**.
2. Hanapin ang pinagmulan ng pag-install o **Mga detalye ng app**. Kung may link sa isang app store, buksan ito at tingnan ang pangalan ng app at developer.

Maaaring na-install ang app noong naglipat ka ng data mula sa ibang telepono o nag-restore ng backup. Hindi masasabi sa iyo ng pangalan ng app kung sino ang nag-install nito. Kung hindi mo ito kailangan, maaari mo itong i-uninstall sa Mga Setting ng Android.

<a id="faq-group-commands-and-permissions"></a>

## Mga utos at pahintulot

<a id="faq-command-not-working"></a>

### Nakakonekta ang device. Bakit hindi tatakbo ang mga utos ng ADB?

#### Suriin muna ang koneksyon

1. Buksan ang **Devices (Devices)** sa adb toolbox at tingnan kung ang device na gusto mo ay ipinapakita **Connected**.
2. I-tap ang gear sa tabi ng device at piliin ang **Piliin ang device na ito**.
3. Buksan ang **Terminal**. Sa ilalim ng **Listahan ng device (Device list)**, i-tap ang pangalan ng device, o lumipat sa tab nito kung nakabukas na ito. Kung hindi mo nakikita ang listahan, i-tap ang icon ng bahay. Patakbuhin ang `pwd`.

Kung magpi-print ang `pwd` ng landas ng folder, tumutugon ang terminal. Suriin ang spelling, path, at mga pahintulot sa iyong orihinal na command.

#### Kung ang utos ay walang ibinalik

1. Bumalik sa **Devices (Devices)**, i-tap ang gear sa tabi ng device, at piliin ang **Disconnect**.
2. Buksan muli ang gear menu, piliin ang **Select this device**, at hintayin ang **Device selected**.
3. Bumalik sa terminal ng device na iyon at ipasok muli ang `pwd`.

Para sa isang error sa pahintulot ng ADB, tingnan ang [mga pahintulot sa pag-debug para sa iyong device](device-debugging-restrictions.md#adb-permissions). Kung sinabi ng error na wala ang file, tingnan kung nasa konektadong device ito at tama ang landas.

<a id="faq-command-errors"></a>

### Bakit nabigo ang isang utos o nagbalik ng maling resulta?

1. Tingnan ang napiling device sa **Devices (Devices)**. Ang iyong sariling telepono at isa pang device ay maaaring may magkaibang mga file, Android na bersyon, at mga pahintulot.
2. Kung hindi makahanap ng file ang command, tingnan kung nasa device kung saan ka nakakonekta at i-verify ang pangalan at buong path nito.
3. Kung makakita ka ng error sa pahintulot, tingnan kung kailangang basahin ng command ang mga pribadong file ng isa pang app o baguhin ang isang protektadong setting.

Gamitin ang buong path sa file sa device na iyon, gaya ng `"/sdcard/Download/My File.txt"`. Palitan ito ng iyong aktwal na landas. Kung ang landas ay naglalaman ng mga puwang, maglagay ng mga quote sa buong landas.

Gumagana lang ang ilang command sa partikular na bersyon o modelo ng Android. Suriin kung ano ang ginagawa ng isang command bago ito patakbuhin kung maaari nitong tanggalin ang mga file o baguhin ang mga setting ng system.

<a id="faq-permission-denied"></a>

### Ano ang dapat kong gawin kung ang isang utos ay nagsasabing `Permission denied`?

Ang ibig sabihin ng `Permission denied` ay na-block ng Android ang pagkilos sa device kung saan ka nakakonekta. Tingnan kung ano ang sinusubukang gawin ng command: magbasa ng mga file ng isa pang app, magpatakbo ng script, o magbago ng setting ng system.

#### Pagbabasa ng mga pribadong file ng isa pang app

1. Pinoprotektahan ng Android ang mga file na ito. Buksan ang orihinal na app sa device na may hawak sa kanila at maghanap ng opsyon na **Export** o **Share**.
2. Kung available ang opsyon, i-save ang mga file sa isang regular na folder tulad ng **Downloads**, pagkatapos ay bumalik sa adb toolbox.

**Pagpapatakbo ng script.** Hindi pinapayagan ng Android ang direktang pagpapatupad mula sa nakabahaging storage (`/sdcard`). Tingnan ang [paano magpatakbo ng script mula sa pansamantalang direktoryo ng ADB](#faq-sdcard-execute-permission).

**Pagbabago ng mga setting ng system.** Ang ilang pagkilos ay available lang sa Android mismo o sa mga app na may mga partikular na pahintulot.

Kung ang error ay nauugnay sa isang karagdagang setting ng ADB sa iyong telepono, tingnan ang [mga setting ng pag-debug para sa iyong modelo](device-debugging-restrictions.md#adb-permissions). Nananatiling pinaghihigpitan ang mga pribadong file at protektadong function ng system ng iba pang app.

<a id="faq-stdin-error"></a>

### Bakit sinasabi ng `sh: <stdin>` na may file na nawawala o hindi mabubuksan?

1. Suriin ang spelling ng command at pangalan ng file.
2. Tiyaking ang file ay nasa device kung saan ka nakakonekta.
3. Kung ang pangalan ng file lamang ay hindi gumagana, gamitin ang buong path, halimbawa `/sdcard/Download/filename`. Palitan ito ng aktwal na lokasyon ng file.
4. Kung umiiral ang file ngunit hindi mo pa rin ma-access ito, suriin kung pinapayagan ang command na basahin ito.

Ang ibig sabihin ng `<stdin>` ay binasa ng shell ang utos mula sa terminal. Ang natitirang bahagi ng error ay nagsasabi sa iyo kung ang file ay nawawala o hindi mabasa.

<a id="faq-sdcard-execute-permission"></a>

### Bakit hindi ako makagawa ng script sa `/sdcard` na maipapatupad?

Ang `/sdcard` ay ang nakabahaging storage ng telepono. Hinaharang ng Android ang direktang pagpapatupad ng mga script at program mula sa lokasyong ito. Hindi mababago ng `chmod +x` ang paghihigpit na iyon.

#### Magpatakbo ng shell script na pinagkakatiwalaan mo

1. Sa adb toolbox, buksan ang terminal para sa device na may hawak ng script. Gumagamit ang halimbawang ito ng `example.sh` sa folder na **Downloads** ng device na iyon.
2. Ipasok ang `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` upang kopyahin ang script sa pansamantalang direktoryo ng ADB. Gamitin ang aktwal na landas patungo sa iyong script. Kung mayroon nang file na may parehong pangalan doon, gumamit ng ibang pangalan ng patutunguhan bago subukang muli.
3. Pagkatapos makopya, ilagay ang `sh "/data/local/tmp/example.sh"`. Kung binago mo ang pangalan ng patutunguhan, gamitin din ang pangalang iyon dito.

Kung nabigo ang pagkopya nang may error sa pahintulot, tingnan kung nababasa mo ang script at hinahayaan ng device ang ADB na magsulat sa pansamantalang direktoryo. Kung magsisimula ang script at pagkatapos ay mag-ulat ng error sa pahintulot, tingnan kung aling command na Android ang na-block.

<a id="faq-slow-commands"></a>

### Bakit ang bagal ng mga utos ko?

1. Sa **Terminal**, ilagay ang `pwd` sa isang session na walang ibang pinapatakbo. Ini-print nito ang kasalukuyang folder.
2. Kung mabagal din ang `pwd`, idiskonekta at muling kumonekta. Kung nagkokonekta ka ng isa pang telepono o TV, tingnan din kung ang parehong device ay may stable na Wi-Fi na koneksyon.
3. Kung isang command lang ang mabagal, tingnan kung nag-scan ito ng maraming file o nagpi-print ng malaking halaga ng output.

Ang mga utos tulad ng mga live na log ay patuloy na tumatakbo hanggang sa ihinto mo ang mga ito.

<a id="faq-group-data-recovery"></a>

## Pagbawi ng data

<a id="faq-deleted-files"></a>

### Maaari ko bang mabawi ang mga tinanggal na file?

Hindi mabawi ng adb toolbox ang mga tinanggal na file. Maaari lamang kopyahin ng **Pull** ang mga file na mababasa pa rin ng device.

Magsimula sa pamamagitan ng pagsuri sa basurahan at anumang mga backup. Kung hindi mo alam kung saan mahahanap ang iyong mga backup, tanungin ang manufacturer ng telepono.

#### Mga larawan at video

1. Buksan ang **Kamakailang na-delete** o **Trash** sa iyong gallery app. Sa Google Photos, pumunta sa **Collections → Trash**.
2. Piliin ang mga larawan o video na gusto mo at i-tap ang **I-restore**. [Ibalik ang mga larawan sa Google Photos](https://support.google.com/photos/answer/9343482)

#### Mga dokumento at pag-download

1. Buksan ang app na ginamit mo para tanggalin ang file at hanapin ang basura nito. Sa Files by Google, buksan ang menu sa kaliwang sulok sa itaas at i-tap ang **Trash**.
2. Piliin ang file at i-tap ang **I-restore**. Ang mga file na na-delete mula sa isang terminal ay karaniwang hindi napupunta sa trash ng app. [I-restore ang mga file sa Files by Google](https://support.google.com/files/answer/10607740)

Kung walang laman ang basurahan, maghanap ng kopya sa cloud backup, sa isang computer, o sa isang memory card.

Binubura ng factory reset ang data na kasalukuyang nasa telepono at hindi na ibabalik ang mga na-delete na file.

<a id="faq-sms-and-chat-recovery"></a>

### Maaari ko bang mabawi ang mga text o chat message?

Hindi ma-recover ng adb toolbox ang mga tinanggal na text o mensahe sa chat. Tingnan kung may mga backup na ginawa ng Android o ng app na nag-imbak ng mga mensahe.

#### Mga text message

1. Tanungin ang manufacturer ng telepono kung saan mahahanap ang mga backup ng text message para sa iyong modelo at kung paano i-restore ang mga ito.
2. Kung gumamit ka ng backup ng Google, hanapin ang Android Settings para sa **Backup** at tingnan kung may kasama itong SMS at MMS.
3. Tingnan kung ano ang nilalaman ng backup at kung paano i-restore ito bago ka magsimula. [I-back up at i-restore ang Android data](https://support.google.com/android/answer/2819582)

Kung ang pagpapanumbalik ng backup ay nangangailangan ng pag-reset, tandaan na ang pag-reset ay nagbubura ng lokal na data. Suriin ang iyong backup bago magpasya kung i-reset.

#### Mga mensahe sa chat

1. Sa orihinal na app sa pagmemensahe, hanapin ang **Backup**, **Transfer**, o ang opisyal na mga tagubilin sa pagbawi nito.
2. Suriin kung aling account ang ginamit para sa backup at kung kailan ito ginawa.
3. Alamin kung papalitan ng pagpapanumbalik ang iyong mga kasalukuyang mensahe. I-save muna ang anumang mga kamakailang mensahe na kailangan mo.

<a id="faq-group-features-and-learning"></a>

## Gamit ang mga kasangkapan

<a id="faq-capabilities"></a>

### Ano ang maaari kong gawin sa adb toolbox?

Kumonekta at pumili ng telepono, tablet, o TV para magpatakbo ng mga command, tingnan ang mga log, pamahalaan ang mga app, at maglipat ng mga file. Maaari ka ring kumuha ng mga screenshot, magkontrol ng TV, maglagay ng text, o tingnan ang CPU, memorya, at katayuan ng baterya.

Ang mga available na tool ay nakadepende sa modelo ng device, sa Android na bersyon nito, at sa mga pahintulot na binibigay ng Android.

<a id="faq-photos-and-videos"></a>

### Maaari ko bang tingnan ang mga larawan at video sa isa pang device?

Maaari kang mag-play ng mga video sa iyong browser nang hindi muna dina-download ang mga ito.

1. Sa **Devices (Devices)**, kumonekta sa device na may mga larawan o video at piliin ang **Piliin ang device na ito**.
2. Buksan ang **Device files** at pumunta sa folder na may mga larawan o video. Ang listahan ay nagpapakita ng mga thumbnail para sa mga larawan at video.
3. I-tap ang pangalan ng file ng larawan para i-preview ito. Para sa isang video, i-tap ang pangalan ng file nito, pagkatapos ay i-tap ang I-play sa browser.

Kung hindi magpe-play ang isang video, tingnan kung sinusuportahan ng iyong browser ang format nito. Upang mag-save ng larawan o video sa iyong telepono, gamitin ang **Pull mula sa device (Pull from device)**.

#### Mag-save ng larawan o video sa iyong telepono

1. Pumunta sa **Settings → Local files → Default pull folder**. Buksan ang destination folder at i-tap ang **Itakda bilang default na direktoryo ng pull**.
2. Bumalik sa **Device files**, hanapin ang file, i-tap ang tatlong tuldok sa tabi nito, at piliin ang **Pull from device (Pull from device)**.
3. Kapag kinumpirma ng app na na-save ang file, buksan ang folder na pinili mo sa file manager ng iyong telepono.

<a id="faq-scheduled-screenshots"></a>

### Maaari ba akong kumuha ng screenshot sa isang timer o sa mga regular na pagitan?

Oo. Piliin ang device, buksan ang **Screenshot**, at piliin ang **Delayed screenshot** para sa isang larawan o **Loop screenshot** para sa paulit-ulit na pagkuha. Ang mga larawan ay mapupunta sa iyong screenshot save folder.

#### Naantalang screenshot

1. Pumili ng **Screenshot save folder** sa Mga Setting.
2. Piliin ang device na gusto mong kunan at buksan ang **Screenshot**. Mula sa menu nito, i-tap ang **Naantala ang screenshot**. Kung humihingi ng access sa file ang Android, i-tap ang **Allow (Allow)**.
3. Maglagay ng pagkaantala mula 1 hanggang 60 segundo at i-tap ang check mark sa kanang sulok sa itaas upang simulan ang timer. Kapag natapos na ito, tingnan ang folder na iyong pinili.
4. Kapag kinukuha ang sarili mong telepono, maaari kang lumipat sa app na gusto mong kunan. Iwanang bukas ang tool sa screenshot.

#### Paulit-ulit na screenshot (Loop screenshot)

1. Sa **Screenshot** menu, i-tap ang **Loop screenshot**. Maglagay ng pagitan mula 1 hanggang 60 segundo at i-tap ang check mark sa kanang sulok sa itaas. Ang bawat larawan ay nai-save sa folder ng screenshot.
2. Panatilihing nakakonekta ang device. Kapag tapos ka na, i-tap ang icon ng paghinto sa kanang ibaba ng tool sa screenshot.

Kung hihilingin sa iyo ng tool na pumili muna ng folder, pumili ng isa, pagkatapos ay i-tap muli ang **Naantala ang screenshot** o **I-loop ang screenshot**. Panatilihing nakakonekta at nakapili ang device habang tumatakbo ang timer. Ang timer ay patuloy na tumatakbo kapag lumipat ka ng mga pahina. I-tap ang icon ng paghinto o isara ang tool sa screenshot upang tapusin ito.

<a id="faq-shell-profiles"></a>

### Paano ko magagamit ang kasaysayan ng utos at mga profile ng shell?

#### Patakbuhin muli ang isang utos

1. Sa **Terminal** toolbar, i-tap ang icon ng orasan upang makita ang history ng command.
2. Mag-tap ng command para ilagay ito sa input field. Hindi ito tatakbo hangga't hindi mo ito ipinapadala.
3. Suriin ang napiling device at ang mga landas at argumento sa command bago mo ito patakbuhin.

#### Gumamit ng naka-save na profile

1. Sa **Mga Setting → Mga variable ng kapaligiran**, i-save ang mga variable, command alias, o `PATH`. Ang `PATH` variable ay nagsasabi sa shell kung aling mga folder ang hahanapin ng mga command.
2. Bumalik sa terminal, palawakin ang toolbar, at i-tap ang hugis terminal na icon ng profile upang buksan ang **Ilapat ang mga variable ng kapaligiran**.
3. Piliin ang lokal o malayuang profile. Maghintay para sa adb toolbox na kumpirmahin na inilapat nito ang profile, pagkatapos ay ilagay ang iyong command.

Pagkatapos lumipat ng mga device, tingnan kung ang mga path sa iyong command ay umiiral sa bagong napiling device.

<a id="faq-apk-backup-and-installation"></a>

### Paano ako magse-save o mag-i-install ng APK?

Para kopyahin ang mga file sa pag-install ng app, buksan ang mga detalye nito at i-tap ang **Hilahin ang app na ito**. Para mag-install ng standalone na APK, buksan ito sa file manager ng iyong telepono.

Ang pag-tap sa isang APK sa adb toolbox ay nagpapakita ng mensahe at nagbubukas ng menu ng mga pagkilos ng file. [Patakaran ng Google Play sa mga pahintulot sa pag-install ng app](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Mag-save ng app installer

1. Sa **Devices (Devices)**, piliin ang device na mayroong app. Buksan ang **Apps**, pagkatapos ay buksan ang mga detalye ng app na iyon.
2. I-tap ang **Hilahin ang app na ito**. Kung humihingi ang iyong telepono ng pag-access sa file, payagan ito. Kung hindi ka pa nagtakda ng save folder, pumili ng isa kapag na-prompt.
3. Kapag kinumpirma ng app na na-save ang file, buksan ang path na ipinapakita sa file manager ng iyong telepono.

Ang isang installer ay naglalaman ng mga file na kailangan para i-install ang app. Ang mga chat, account, at setting ay nangangailangan ng hiwalay na backup sa pamamagitan ng orihinal na app o Android. [I-back up at i-restore ang Android data](https://support.google.com/android/answer/2819582)

Gumagamit ang ilang app ng ilang APK file. Ang pag-save lamang ng isa ay maaaring mag-iwan sa iyo ng hindi kumpletong installer. I-install ang app mula sa orihinal nitong tindahan o humingi sa publisher nito ng kumpletong installer para sa iyong device. [Tungkol sa Android app bundle](https://developer.android.com/guide/app-bundle/)

#### Mag-install ng standalone na APK

1. Tingnan kung pinagkakatiwalaan mo ang pinagmulan. Sa device kung saan mo gustong i-install ang app, buksan ang APK sa file manager ng Android.
2. Sundin ang mga senyas sa Android installer. Kung ang app ay nasa Google Play, maaari mo rin itong i-install mula doon.

<a id="faq-battery-simulation"></a>

### Ano ang maaari kong gawin sa simulation ng baterya?

Pansamantalang binabago ng battery simulation ang antas ng baterya o status ng pag-charge na iniulat ng Android. Halimbawa, magtakda ng mababang antas upang makita kung nagpapakita ang Android ng babala sa mababang baterya. Hindi nito binabago ang aktwal na pagsingil o simulan o ihinto ang pagsingil.

1. Piliin ang device, buksan ang **Baterya**, at i-tap ang **Start battery simulation**.
2. Magtakda ng simulate na antas ng baterya o status ng pag-charge, pagkatapos ay tingnan kung paano tumugon ang Android.
3. Kapag tapos ka na, i-tap ang **Ibalik ang totoong katayuan ng baterya**. Ipapakita muli ng pahina ng Baterya ang kasalukuyang antas at katayuan ng pag-charge.

<a id="faq-learn-adb"></a>

### Saan ko malalaman ang tungkol sa ADB?

Magsimula sa [opisyal na Android ADB na gabay](https://developer.android.com/tools/adb).

Sinasaklaw nito ang Wi-Fi na mga koneksyon, listahan at pagpili ng mga device, at pagpapatakbo ng mga shell command.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Pagkapribado at seguridad

<a id="faq-suspicious-device"></a>

### Ano ang dapat kong gawin kung pinaghihinalaan ko ang malware o hindi gustong pagsubaybay sa aking telepono?

1. Makipag-ugnayan sa manufacturer ng telepono. Sabihin sa kanila ang modelo at kung ano ang napansin mo para matulungan ka nilang suriin ang device.
2. Kung may Google Play ang iyong telepono, i-tap ang iyong larawan sa profile sa store, pumunta sa **Play Protect → Settings**, at i-on ang pag-scan ng app. [Android tulong sa seguridad](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Tingnan kung may mga update sa seguridad sa Mga Setting ng Android.
4. Kung may napansin kang hindi pamilyar na pag-sign in, gumamit ng isa pang pinagkakatiwalaang device para suriin ang aktibidad ng seguridad at mga naka-sign in na device para sa apektadong account. Para sa isang Google Account, tingnan ang mga setting ng seguridad nito.

Kung hindi ka makapag-sign in, gamitin ang mga opisyal na hakbang sa pagbawi ng account provider. [Secure a Google Account](https://support.google.com/accounts/answer/6294825)

Kung kailangan mong i-reset ang telepono, i-save muna ang mahalagang data. Tingnan kung maaari mong buksan ang backup at mag-sign in sa account na nasa telepono na.

Binubura ng factory reset ang lokal na data. [Bago ang factory reset](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Maaari bang i-unlock ng adb toolbox ang aking telepono kung nakalimutan ko ang aking PIN, pattern, o password?

Hindi ma-recover o ma-bypass ng adb toolbox ang isang PIN, pattern, o password ng lock ng screen. Sinusuri ito ng Android kahit na ginagamit mo ang pagkilos na **Unlock screen** ng app.

Tanungin ang manufacturer ng telepono para sa mga opisyal na hakbang para sa iyong modelo. [Android tulong sa lock ng screen](https://support.google.com/android/answer/7663172)

Kung nagrerekomenda ang manufacturer ng pag-reset, dumaan muna sa mga pagsusuri sa ibaba. Binubura ng pag-reset ang lokal na data, at maaaring hilingin sa iyo ng telepono na i-verify ang account na nasa loob na nito.

#### Bago mo i-reset

1. Tingnan kung may backup. Ang pagpapanumbalik ng ilang backup ay nangangailangan ng orihinal na lock ng screen.
2. Sa isa pang device, tiyaking makakapag-sign in ka sa account na nasa telepono na.
3. Kung pinalitan mo ang iyong password sa Google Account kamakailan, inirerekomenda ng Google na maghintay ng 24 na oras bago i-reset ang telepono.
4. Kapag nasuri mo na ang iyong backup at account, magpasya kung susundin ang mga tagubilin sa pag-reset ng manufacturer. [Bago ang factory reset](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Anong data ang kinokolekta ng adb toolbox?

Itinatala ng app ang impormasyon sa paggamit, gaya ng mga pagbisita sa pahina. Nangongolekta din ito ng mga ulat tungkol sa mga pag-crash at pag-freeze upang matulungan kaming mag-diagnose ng mga problema.

Maaaring iproseso ng mga serbisyong ito ang mga detalye gaya ng iyong IP address, modelo ng device, bersyon ng Android, at bersyon ng app. Maaari nilang gamitin ang IP address upang tantiyahin ang iyong pangkalahatang lokasyon.

Kung magpapadala ka ng feedback, kasama sa ulat kung ano ang iyong ilalagay at anumang mga file na iyong ikinakabit.

Tingnan ang [patakaran sa privacy](https://nextaix.com/droidkit/privacy) para sa mga detalye sa kung ano ang proseso ng pag-advertise at iba pang mga serbisyo ng third-party, kung paano nila ginagamit ang data, at kung paano makipag-ugnayan sa amin.

<a id="faq-tracking-components"></a>

### Bakit ang isang scanner ay nag-flag ng mga bahagi sa pagsubaybay?

Minsan ay inuuri ng mga scanner ang mga bahagi ng advertising, analytics, at diagnostic bilang mga tagasubaybay.

Ang **Advertising** ay naglo-load at nagpapakita ng mga ad.

Ipinapakita ng **Analytics** kung paano ginagamit ng mga tao ang mga page at feature.

Tumutulong ang **Diagnostics** na mag-imbestiga ng mga pag-crash, pag-freeze, at hindi tumutugon na mga screen.

Para sa higit pa sa data na pinoproseso ng mga serbisyong ito, tingnan ang [patakaran sa privacy ng adb toolbox](https://nextaix.com/droidkit/privacy) at [Firebase's crash at ANR documentation](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### Ang adb toolbox ba ay malware?

Ang adb toolbox ay isang tool sa pag-debug para sa mga Android device na pinahintulutan mong pamahalaan. Kung hindi ka sigurado tungkol sa kopyang naka-install sa iyong telepono, tingnan kung saan ito nanggaling.

1. Buksan ang **Settings → Apps**, hanapin ang adb toolbox, at buksan ang **App info**. Hanapin ang pinagmulan ng pag-install o **Mga detalye ng app**.
2. Ihambing ang impormasyon ng developer at app sa [opisyal na adb toolbox store listing](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### Maaari bang subaybayan ng adb toolbox ang telepono ng ibang tao?

Ang app ay walang nakatagong tampok sa pagsubaybay. Kumuha ng pahintulot ng may-ari bago kumonekta, pagkatapos ay paganahin ang pag-debug at payagan ang koneksyon sa teleponong iyon.

<a id="faq-unauthorized-access"></a>

### Maaari bang makapasok ang adb toolbox sa device ng ibang tao?

Hindi ma-bypass ng adb toolbox ang lock screen o pag-verify ng account ng ibang tao. Dapat payagan ng telepono ang pag-debug bago ka makakonekta. Kung nakalimutan mo ang iyong sariling passcode, humingi ng tulong sa manufacturer ng telepono.
