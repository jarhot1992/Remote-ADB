<a id="tutorial-remote-connection"></a>

# Ikonekta ang isa pang telepono o tablet

Kumonekta sa isa pang Android na telepono o tablet sa Wi-Fi. Hanapin ang pagpapares ng code at mga port nito para sa unang koneksyon, o muling kumonekta kung ipinares pa rin ito.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Bago ka magsimula](#preparation-title)
- [I-on ang Wireless debugging sa Android 11 o mas bago](#section-1)
- [Ilagay ang mga detalye ng pagpapares at kumonekta](#section-2)
  - [Muling ikonekta ang isang device na nakapares na](#already-paired)
- [I-on ang wireless debugging mula sa isang computer (Android 5.0 o mas bago)](#section-3)
- [Kumpirmahin ang koneksyon](#connection-check)

Una, i-on ang pag-debug sa Android na telepono o tablet na gusto mong ikonekta. Sa iyong sariling telepono, kumonekta dito sa Wi-Fi sa adb toolbox. Kapag ipinakita na ng ibang device ang **Connected**, buksan ang gear menu nito at piliin ang **Piliin ang device na ito**.

Kung ang ibang device ay may **Wireless debugging (Wireless debugging)**, [kunekta sa isang code ng pagpapares](#section-1). Kung nawawala ang switch o gusto mong gumamit ng computer, tingnan ang [I-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Bago ka magsimula

- Ikonekta ang parehong device sa parehong Wi-Fi network. Maaaring harangan ng mga network ng bisita ang mga koneksyon sa pagitan ng mga device.
- Sa kabilang device, buksan ang **Mga Setting → Tungkol sa telepono** o **Tungkol sa tablet** upang tingnan ang bersyon ng Android. Suriin kung mayroon itong **Wireless debugging (Wireless debugging)**.

Maaaring mag-iba ang hitsura ng mga setting depende sa iyong bersyon ng Android. Gamitin ang IP address, mga port, at code ng pagpapares na ipinapakita sa device kung saan ka kumukonekta.

<a id="section-1"></a>

## I-on ang Wireless debugging sa Android 11 o mas bago

1. Sa kabilang telepono o tablet, buksan ang Mga Setting, pagkatapos ay **Tungkol sa telepono** o **Tungkol sa tablet**.

   ![Sa teleponong gusto mong ikonekta, buksan ang Tungkol sa telepono.](../assets/tutorials/t1.webp)

   Sa teleponong gusto mong ikonekta, buksan ang Tungkol sa telepono.

2. I-tap ang **Build number (Build number)** nang paulit-ulit hanggang i-enable ng Android ang mga opsyon ng Developer.

   ![I-tap ang Build number nang maraming beses.](../assets/tutorials/t2.webp)

   I-tap ang Build number nang maraming beses.

3. Bumalik sa Mga Setting at buksan ang **Mga pagpipilian sa developer (Developer options)**. Kung hindi mo ito nakikita, hanapin ang Mga Setting para dito.

   ![Buksan ang mga opsyon sa Developer.](../assets/tutorials/t3.webp)

   Buksan ang mga opsyon sa Developer.

4. Buksan ang **Wireless debugging (Wireless debugging)**. I-on din ang **USB debugging (USB debugging)** kung hihilingin sa iyo ng telepono.

   ![Ang USB na pag-debug at Wireless na pag-debug ay pareho sa mga opsyon ng Developer.](../assets/tutorials/t4.webp)

   Ang USB na pag-debug at Wireless na pag-debug ay pareho sa mga opsyon ng Developer.

5. I-on ang Wireless debugging. Tandaan ang IP address at port ng koneksyon sa pangunahing screen nito.

   ![Gamitin ang IP address at port ng koneksyon na ipinapakita sa ilalim ng IP address at Port.](../assets/tutorials/t5.webp)

   Gamitin ang IP address at port ng koneksyon na ipinapakita sa ilalim ng IP address at Port.


<a id="section-2"></a>

## Ilagay ang mga detalye ng pagpapares at kumonekta


### Magpares ng bagong device o ipares itong muli

1. Sa kabilang telepono o tablet, i-tap ang **Ipares ang device sa code ng pagpapares (Pair device with pairing code)**. Tandaan ang pagpapares ng port at code, at hayaang bukas ang dialog.

2. Sa iyong sariling telepono, buksan ang adb toolbox, pumunta sa **Devices (Devices)**, at i-tap ang **Magdagdag ng bagong device (Add new device)**.

3. Piliin ang **Remote connection (Remote connection)** at **Universal method (Universal method)**, pagkatapos ay i-tap ang **Continue (Continue)**.

4. I-on ang **Code ng pagpapares** at i-off ang **I-enable ang TCP/IP 5555 (inirerekomenda)**. Gamitin ang port ng koneksyon na iyong nabanggit.

5. Sa adb toolbox sa iyong telepono, ilagay ang IP address ng ibang device at **Connection port (Connection port)** mula sa **Wireless debugging (Wireless debugging)** screen nito. Pagkatapos ay ilagay ang **Pairing port (Pairing port)** at anim na digit na code mula sa dialog ng pagpapares. Panatilihing bukas ang dialog sa kabilang device habang pinupunan mo ang form sa iyong telepono.

   ![Gamitin ang port ng koneksyon mula sa pangunahing screen ng pag-debug ng Wireless at ang port ng pagpapares mula sa dialog ng pagpapares.](../assets/tutorials/t9.webp)

   Gamitin ang port ng koneksyon mula sa pangunahing screen ng pag-debug ng Wireless at ang port ng pagpapares mula sa dialog ng pagpapares.

6. Sa sarili mong telepono, i-tap ang **Pair** at hintayin ang **Device na ipares. Maaari ka na ngayong kumonekta.** Pagkatapos ay i-tap ang **Connect (Connect)** sa parehong screen.

   Kung nabigo ang pagpapares, [buksan muli ang dialog ng pagpapares upang makakuha ng bagong code](device-debugging-restrictions.md#pairing-code-fails).

7. Bumalik sa **Devices (Devices)** at tingnan kung ipinapakita ng ibang device ang **Connected**. Kung hindi ito kumonekta pagkatapos ng pagpapares, tingnan ang [paano muling ikonekta ang isang nakapares na device](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Muling ikonekta ang isang device na nakapares na

1. Sa pangunahing **Wireless debugging (Wireless debugging)** screen ng kabilang device, tingnan ang kasalukuyang IP address at port ng koneksyon nito.

2. Sa adb toolbox, piliin ang **Magdagdag ng bagong device → Remote na koneksyon → Universal na paraan → Magpatuloy**.

3. Panatilihing naka-on ang **Pairing code** at i-off **I-enable ang TCP/IP 5555 (inirerekomenda)**. Ilagay ang IP address at port ng koneksyon. Hindi mo kailangang maglagay ng bagong code ng pagpapares.

4. I-tap ang **Connect (Connect)**. Kung nakikita mo ang `unauthorized`, sundin ang [ADB na mga hakbang sa awtorisasyon](FAQ.md#faq-unauthorized-device) bago muling ipares.


- Kung binago ng alinmang device ang Wi-Fi network o nag-restart ang ibang device, muling kumonekta sa [kasalukuyang address at port](device-debugging-restrictions.md#adb-reconnect-after-network).
- Kung nagpapakita ang device bilang hindi awtorisado, tingnan ang [paano ito pahintulutan](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## I-on ang wireless debugging mula sa isang computer (Android 5.0 o mas bago)

1. Gamit ang USB data cable, [i-set up ang wireless debugging mula sa isang computer](open-wireless-debugging.md), pagkatapos ay kumonekta sa adb toolbox. Gumagana rin ito sa mga teleponong may kakayahang ADB na nagpapatakbo ng Android 11 o mas bago. Kasama sa computer app ang ADB, at maaari mong kumpletuhin ang pag-setup nang hindi nagpapatakbo ng mga command.


[Mga gabay](open-wireless-debugging.md)


<a id="connection-check"></a>

## Kumpirmahin ang koneksyon

1. Sa **Devices (Devices)**, hanapin ang telepono o tablet na kakakonekta mo lang.
2. I-tap ang gear sa tabi ng pangalan nito, pagkatapos ay i-tap ang **Piliin ang device na ito**. Hintayin ang **Device selected** bago magbukas ng tool.
3. Buksan ang **Terminal**. Sa ilalim ng **Listahan ng device (Device list)**, i-tap ang pangalan ng device, o lumipat sa tab nito kung nakabukas na ito. Patakbuhin ang `pwd`. Kung magpi-print ito ng path ng folder, kahit `/` lang, tumutugon ang device.
4. Kung walang ibinalik na command, tingnan ang [ano ang gagawin kapag hindi gagana ang mga ADB na command](FAQ.md#faq-command-not-working).
5. Upang manood ng video mula sa ibang device, [hanapin ito sa mga file ng Device at i-play ito sa iyong browser](FAQ.md#faq-photos-and-videos) nang hindi muna ito dina-download.

### Kung hindi ka makakonekta

#### Hindi makakonekta ang device pagkatapos i-on muli ang Wireless debugging

1. Suriin muli ang port ng koneksyon sa pangunahing **Wireless debugging (Wireless debugging)** screen. Baka nagbago na.
2. Ilagay ang kasalukuyang port ng koneksyon sa adb toolbox at i-tap ang **Connect (Connect)**. Kung valid pa rin ang iyong pagpapares, hindi mo na kailangang ipares muli.

#### Ang wireless na koneksyon na na-set up ng computer ay hihinto sa paggana pagkatapos ng pag-restart ng telepono

1. Ikonekta muli ang telepono sa computer gamit ang USB data cable.
2. Sa computer, muling buksan ang [Open Wireless Debugging](open-wireless-debugging.md#run-tool). Payagan ang pag-debug sa telepono, pagkatapos ay piliin ang telepono sa computer app at i-click ang **Paganahin ang wireless debugging**.
