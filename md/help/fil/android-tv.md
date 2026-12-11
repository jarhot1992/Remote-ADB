<a id="tutorial-android-tv"></a>

# Ikonekta ang isang Android TV

Magkonekta ng Android TV o streaming box na sumusuporta sa pag-debug ng network. Gamitin ang code ng pagpapares ng TV o ang address at port nito, pagkatapos ay buksan ang TV Remote sa iyong telepono.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Bago ka magsimula](#preparation-title)
- [I-on ang pag-debug sa TV](#section-1)
- [Magpares ng TV na nagpapakita ng code](#section-2)
- [Ikonekta ang isang TV sa pamamagitan ng IP address at port](#section-3)
- [Kumpirmahin ang koneksyon](#connection-check)

Maaari mong gamitin ang adb toolbox upang kontrolin ang isang Android TV o streaming box na sumusuporta sa pag-debug ng network. Kung nagpapakita ang TV ng code ng pagpapares, gamitin ito upang ipares mula sa iyong telepono. Kung sinusuportahan ng manufacturer ang pagkonekta sa pamamagitan ng address at port, gamitin ang mga iyon sa halip. Pagkatapos mong kumonekta at piliin ang TV, buksan ang **TV Remote** at pindutin ang pindutan ng direksyon. Ang naka-highlight na item ay dapat ilipat sa TV.

<a id="preparation-title"></a>

## Bago ka magsimula

- Ilagay ang telepono at TV sa parehong Wi-Fi network. Ihanda ang remote ng TV.
- Ang karaniwang anim na digit na paraan ng pagpapares sa Android TV ay nangangailangan ng Android 13 o mas bago. Kung nag-aalok ang iyong TV ng **Ipares ang device na may code ng pagpapares (Pair device with pairing code)**, sundin ang [mga hakbang sa pagpapares ng TV](#section-2). Tingnan ang [Android's wireless debugging guide](https://developer.android.com/tools/adb#wireless).
- Kung naka-on na ang pag-debug ng network at kailangan lang ng iyong TV ng IP address at port para kumonekta, sundan ang [Kumonekta gamit ang address at port](#section-3).
- Kung mayroon lang **USB debugging (USB debugging)** switch ang iyong TV, tingnan kung sinusuportahan ng manufacturer ang pag-debug ng network sa modelong iyon.
- Pagkatapos kumonekta, maaari mong [kumpirmahin ang koneksyon sa TV sa Terminal](#connection-check).
- Kung sinabi ng iyong TCL TV na hindi available ang address at port nito pagkatapos mag-restart, tingnan ang [paano muling ikonekta ang iyong TCL TV](#tcl-google-tv-debug-port-unavailable).
- Kung ang iyong Fire TV ay nagpapakita ng port ng 5555 ngunit hindi kumonekta, [suriin kung ito ay nagpapatakbo ng Fire OS o Vega OS](#fire-tv-vega-os).

Maaaring mag-iba ang hitsura ng mga setting depende sa iyong bersyon ng Android. Gamitin ang IP address, mga port, at code ng pagpapares na ipinapakita sa device kung saan ka kumukonekta.

<a id="section-1"></a>

## I-on ang pag-debug sa TV

1. Gamitin ang remote para buksan ang mga setting ng TV. Pumunta sa **Mga Kagustuhan sa Device → Tungkol sa**.

   ![Buksan ang About para mahanap ang build number.](../assets/tutorials/t101.webp)

   Buksan ang About para mahanap ang build number.

2. I-highlight ang **Android TV OS build** at pindutin nang paulit-ulit ang confirm button ng remote hanggang sa ma-enable ang mga opsyon ng Developer.

   ![I-highlight ang Android TV OS build at pindutin nang ilang beses ang confirm button ng remote.](../assets/tutorials/t102.webp)

   I-highlight ang Android TV OS build at pindutin nang ilang beses ang confirm button ng remote.

3. Bumalik sa **Device Preferences** at buksan ang **Developer options (Developer options)**.

   ![Buksan ang mga opsyon sa Developer.](../assets/tutorials/t103.webp)

   Buksan ang mga opsyon sa Developer.

4. I-on ang **USB debugging (USB debugging)** o ang **ADB debugging** na opsyon ng TV.

   ![Hanapin ang USB debugging o ADB debugging sa mga opsyon ng Developer.](../assets/tutorials/t104.webp)

   Hanapin ang USB debugging o ADB debugging sa mga opsyon ng Developer.

5. Kung ang TV ay may **Wireless debugging (Wireless debugging)**, buksan ito at i-on.

   ![Piliin ang Pinagana upang i-on ang wireless debugging.](../assets/tutorials/t105.webp)

   Piliin ang Pinagana upang i-on ang wireless debugging.


<a id="sony-bravia-developer-options"></a>

### Hindi lumalabas ang mga opsyon ng developer pagkatapos pindutin ang build number ng pitong beses sa isang Sony BRAVIA

Nalalapat ang mga hakbang na ito sa mga komersyal na display ng Sony BRAVIA BZ40P, BZ35P, at BZ30P.

1. Pindutin ang **Options** sa remote. Pumunta sa **Mga Setting → Tungkol sa** at i-highlight ang **Android TV OS build**.
2. Pindutin ang button na kumpirmahin 10 beses, pagkatapos ay pumunta sa **Settings → System → Developer options** at i-on ang Wireless debugging.

- [Manwal ng komersiyal na display ng Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### Hindi mahanap ng computer ang SHIELD TV kahit na naka-on ang pagde-debug ng USB

Kung ang iyong SHIELD TV ay may dalawang USB-A port at walang Micro-USB debugging port, gamitin ang mga hakbang na ito para ikonekta ito sa isang computer.

1. Tiyaking naka-on ang **Mga opsyon ng developer → USB debugging**. Pagkatapos ay sundin ang mga tagubilin ng NVIDIA at ikonekta ang computer sa USB port na pinakamalayo mula sa HDMI.
2. Kapag natapos mo na ang pag-debug, ibalik ang port sa default nitong USB mode bago muling ikonekta ang isang flash drive, keyboard, o iba pang accessory.

- [NVIDIA SHIELD TV MTP at ADB gabay sa port](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### Nagpapakita ang TCL ng IP na address at port ngunit walang opsyon sa pagpapares na code

Maaaring mangyari ito sa TCL 85Q9M Pro at 75Q9L Pro na tumatakbo sa V8-0015T11-LF1V487.

1. Sa TV, buksan ang **Settings → About** at tingnan ang bersyon ng modelo at firmware.
2. Kung ang pag-on ng ADB ay nagpapakita lang ng IP na address at port at walang **Pair device with pairing code (Pair device with pairing code)** option, bigyan ng TCL support ang iyong modelo at bersyon ng firmware at magtanong kung paano pahintulutan ang koneksyon.


<a id="insignia-f30-developer-options-sign-in"></a>

### Hindi lumalabas ang Mga Opsyon ng Developer pagkatapos pindutin ang pangalan ng TV ng pitong beses sa isang Insignia F30

Kung ang iyong Insignia F30 ay nagpapatakbo ng Fire OS at hindi ka pa naka-sign in sa Amazon, mag-sign in muna.

1. Mag-sign in sa iyong Amazon account sa TV.
2. Pumunta sa **Settings → My Fire TV → About**. I-highlight ang pangalan ng TV at pindutin nang pitong beses ang confirm button ng remote. Bumalik sa isang screen at hanapin ang **Developer Options**.

- [Mga tala sa pag-setup ng Home Assistant para sa Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Gabay sa pag-setup ng Fire TV ADB ng Amazon](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### May Mga Opsyon sa Developer ang Fire TV, ngunit hindi makakonekta ang ADB

Nalalapat ito sa mga modelo ng Fire TV na nagpapatakbo ng Vega OS, gaya ng Fire TV Stick 4K Select (2025).

1. Suriin ang OS sa ilalim ng **Settings → My Fire TV → About**, o hanapin ang iyong modelo sa listahan ng device ng Amazon.
2. Para sa Vega OS, gamitin ang mga tagubilin sa pag-debug ng VDA ng Amazon. Maaaring lumitaw ang Port 5555 kahit na ang mga hakbang na ADB sa gabay na ito ay hindi nalalapat.

- [Mga modelo at operating system ng Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Gabay sa pag-debug ng Vega OS ng Amazon](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Ang computer ay hindi makahanap ng isang Fire TV smart TV sa USB

Ang mga tagubilin sa ADB ng Amazon para sa mga TV na may Fire OS na binuo sa paggamit ng Wi-Fi.

1. Sa TV, i-on ang **ADB Debugging** sa **Developer Options**.
2. Ilagay ang TV at ang device na nagpapatakbo ng adb toolbox sa parehong pinagkakatiwalaang Wi-Fi network, pagkatapos ay [kunekta sa address at port ng TV](#section-3).

- [Gabay sa pag-debug ng smart TV ng Fire TV ng Amazon](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Hihinto sa paggana ang isang flash drive o keyboard pagkatapos mong i-on ang USB debugging

Nalalapat ito sa mga Fire OS device na may hiwalay na **USB Debugging** switch.

1. Kapag natapos mo na ang pag-debug, i-off ang **USB Debugging** sa **Developer Options** ng Fire TV.
2. Ikonekta muli ang flash drive o keyboard at tingnan kung gumagana ito.

- [Gabay sa pag-debug ng Fire TV USB ng Amazon](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Magpares ng TV na nagpapakita ng code

1. Sa pangunahing **Wireless debugging (Wireless debugging)** screen ng TV, tandaan ang IP address at connection port.

   ![Ipasok ang IP address mula sa pangunahing screen sa address field at ang port sa Connection port.](../assets/tutorials/t106.webp)

   Ipasok ang IP address mula sa pangunahing screen sa address field at ang port sa Connection port.

2. Sa TV, buksan ang dialog ng pagpapares. Tandaan ang pagpapares ng port at code, at hayaang bukas ang dialog.

3. Sa iyong telepono, buksan ang adb toolbox. Sa **Devices (Devices)**, i-tap ang **Magdagdag ng bagong device → Remote na koneksyon → Universal na paraan → Magpatuloy**.

4. I-on ang **Code ng pagpapares** at i-off ang **I-enable ang TCP/IP 5555 (inirerekomenda)**.

5. Sa telepono, ilagay ang IP address at **Connection port (Connection port)** mula sa pangunahing **Wireless debugging (Wireless debugging)** screen ng TV. Ilagay ang **Pairing port (Pairing port)** at anim na digit na **Pairing code** mula sa pairing dialog ng TV.

   ![Punan ang Pairing port at Pairing code gamit ang mga numero mula sa pairing dialog ng TV.](../assets/tutorials/t107.webp)

   Punan ang Pairing port at Pairing code gamit ang mga numero mula sa pairing dialog ng TV.

6. I-tap ang **Pair** sa iyong telepono at hintayin ang **Device paired. Maaari ka na ngayong kumonekta.**

7. I-tap ang **Connect (Connect)**. Kung ang TV ay ipinares ngunit hindi kumonekta, tingnan ang kasalukuyang IP address at port ng koneksyon sa pangunahing **Wireless debugging (Wireless debugging)** na screen. Kung binago ng TV ang Wi-Fi network, ilagay ang iyong telepono sa parehong network.


### Nakulong ang wireless na pagpapares kapag nakakonekta ang Chromecast sa pamamagitan ng Ethernet

Kung ang iyong Chromecast na may Google TV ay nagpapatakbo ng Android 14 at nagpapares ng mga stall habang ito ay nasa Ethernet, subukan na lang ang Wi-Fi.

1. I-unplug ang Ethernet cable at ilagay ang Chromecast at ang iyong telepono sa parehong pinagkakatiwalaang Wi-Fi network.
2. I-on muli ang **Wireless debugging (Wireless debugging)** at kumuha ng bagong code ng pagpapares.


<a id="section-3"></a>

## Ikonekta ang isang TV sa pamamagitan ng IP address at port

1. Tiyaking bukas ang pag-debug sa network. Kung wala ang switch, itanong sa manufacturer kung sinusuportahan ito ng inyong modelo.

2. Hanapin ang IP address at port sa mga setting ng TV o sa mga tagubilin ng manufacturer. Maraming TV ang gumagamit ng port 5555. Ilagay ang port na para sa inyong modelo.

3. Sa telepono, piliin ang **Magdagdag ng bagong device → Remote na koneksyon → Pangkalahatang paraan (Add new device → Remote connection → Universal method)** at i-tap ang **Magpatuloy (Continue)**.

4. I-off ang **Pairing code**.

5. Ilagay ang IP address at connection port ng TV.

   ![Gamitin ang IP address at port mula sa sarili ninyong TV.](../assets/tutorials/t20.webp)

   Gamitin ang IP address at port mula sa sarili ninyong TV.

6. I-tap ang **Connect (Connect)**.

7. Kung magtanong ang TV kung papayagan ang pag-debug, gamitin ang remote nito upang piliin ang Payagan (Allow).


<a id="philips-tpm191e-network-adb"></a>

### Walang opsyon sa pagpapares ang Philips TV at sinasabing hindi ito awtorisado

Maaaring mangyari ito sa unang koneksyon sa Ethernet ng mga Philips na modelong 55OLED705/12, 43PUS7304/12, at 55PUS7334/12 na gumagamit ng Android TV 12 (STT2.230526.001, 4215).

1. Sa TV, buksan ang **Pag-debug sa USB (USB debugging)** sa **Mga opsyon ng developer (Developer options)**, pagkatapos ay hanapin ang IP address ng TV sa mga setting ng network nito.
2. Ikonekta ang telepono sa home network ng TV, pagkatapos ay kumonekta gamit ang IP address ng TV at port 5555. Kapag nagtanong ang TV ng **Payagan ang pag-debug sa USB? (Allow USB debugging?)**, kumpirmahin gamit ang remote at subukang kumonekta muli.


<a id="tcl-home-assistant-adb-conflict"></a>

### Nakokontrol ng Home Assistant ang TCL TV, pero hindi makakonekta ang adb toolbox

Kung kinokontrol ng integration na **Android Debug Bridge** ng Home Assistant ang inyong TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110), pansamantalang ihinto ito at subukan muli.

1. Pansamantalang ihinto ang integration na **Android Debug Bridge** para sa TV sa Home Assistant.
2. Bumalik sa adb toolbox at kumonekta muli sa TV.

- [Paglutas ng problema sa ADB sa Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### Nadidiskonekta ang USB Ethernet adapter ng TV box kapag binuksan ang pag-debug sa USB

Kung nawawala ang koneksyon sa USB network ng Xiaomi TV Box S (ikatlong henerasyon, MiTV-AFMU0, Google TV 14) sa sandaling buksan ang **Pag-debug sa USB (USB debugging)**, gumamit na lang ng Wi-Fi.

1. Ikonekta ang box sa pinagkakatiwalaang Wi-Fi network upang magpatuloy sa pag-debug. Gamitin ang kasalukuyang IP address nito mula sa mga setting ng network para kumonekta.
2. Patayin ang **Pag-debug sa USB (USB debugging)** kapag tapos na at tingnan kung muling nakakonekta ang USB Ethernet adapter.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Hindi muling makakonekta ang Xiaomi o REDMI TV matapos mag-restart

Sa Xiaomi o REDMI MiTV-ASTP0 (mulan, Android 9), tingnan kung napatay ang **Pag-debug sa ADB (ADB debugging)** matapos ang pag-restart.

1. Bumalik sa Mga opsyon ng developer ng TV at muling buksan ang **Pag-debug sa ADB (ADB debugging)**.
2. Tingnan ang kasalukuyang IP address ng TV sa mga setting ng network, pagkatapos ay kumonekta muli sa adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### Nadidiskonekta ang Insignia F30 kapag namatay ang screen

Nalalapat ito sa mga Insignia F30 TV na gumagamit ng Fire OS at may setting na **Mga voice command kapag patay ang screen ng TV (Voice Commands When TV Screen Is Off)**.

1. Gisingin ang TV gamit ang remote at kumonekta muli sa adb toolbox.
2. Para manatiling nakakonekta habang patay ang screen, pumunta sa **Mga Setting → Display at Tunog → Mga kontrol sa power (Settings → Display & Sounds → Power Controls)** at buksan ang **Mga voice command kapag patay ang screen ng TV (Voice Commands When TV Screen Is Off)**.
3. Patayin ang screen at subukan muli. Mas malakas sa kuryente ang setting na ito habang naka-standby.

- [Mga tala ng Home Assistant tungkol sa pagdiskonekta ng Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Gabay ng Amazon sa low power mode ng Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Gumagana pa rin ang pagpapares matapos mag-restart, pero hindi available ang IP address at port

Maaaring maapektuhan nito ang TCL 65Q7D Pro (V8-T653T01-LF1V641) at TCL 65T8C (V8-T653T01-LF1V643) na gumagamit ng Google TV (Android 14, UTT2.250416.001 AU02).

1. Hintaying kumonekta muli ang TV sa Wi-Fi. Patayin at muling buksan ang **Wireless na pag-debug (Wireless debugging)**.
2. Kung hindi pa rin available ang address at port sa 65T8C, tiyaking hindi ito nag-i-install ng update bago magpatuloy. I-shut down nang normal ang TV, tanggalin sa saksakan, at muling buksan.
3. Kapag may lumabas nang address at port sa **IP address at Port (IP address & Port)**, gamitin ang mga bagong halagang iyon sa adb toolbox.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Sinasabi ng projector na bukas ang pag-debug pero tinatanggihan nito ang koneksyon sa network

Sa Aurzen BOOM air (Google TV, Android 11, RTMA.250416.043), maaaring magmukhang bukas pa rin ang **Pag-debug sa USB (USB debugging)** kung dati kayong gumamit ng command para patayin ang ADB. Patayin at buksan muli ang switch upang muling paganahin ito.

1. Sa Mga opsyon ng developer ng projector, patayin at muling buksan ang **Pag-debug sa USB (USB debugging)**, pagkatapos ay i-restart ang projector.
2. Ikonekta ang telepono at projector sa iisang pinagkakatiwalaang Wi-Fi network at [kumonekta gamit ang address at port](#section-3). Sa bersyong ito, maaari ninyong subukan ang port 5555.

- [Opisyal na tulong para sa BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Kumpirmahin ang koneksyon

1. Sa adb toolbox, tingnan kung ipinapakita ng TV ang **Nakakonekta (Connected)** sa **Mga Device (Devices)**.
2. I-tap ang gear sa tabi ng TV at piliin ang **Piliin ang device na ito (Select this device)**. Hintayin ang **Napili ang device (Device selected)**.
3. Buksan ang **Terminal**. Sa ilalim ng **Listahan ng device (Device list)**, i-tap ang pangalan ng device, o lumipat sa tab nito kung nakabukas na ito. Patakbuhin ang `pwd`. Kung magpi-print ito ng path ng folder, kahit `/` lang, tumutugon ang device.
4. Kung walang ibinalik na command, tingnan ang [ano ang gagawin kapag hindi gagana ang mga ADB na command](FAQ.md#faq-command-not-working).
5. Buksan ang **Remote ng TV (TV Remote)** at pindutin ang isang direction button. Tingnan kung gumagalaw ang pagpili sa TV.
