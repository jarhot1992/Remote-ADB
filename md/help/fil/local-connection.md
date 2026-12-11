<a id="tutorial-local-connection"></a>

# Ikonekta ang iyong sariling telepono

Kumonekta sa iyong sariling telepono nang walang computer gamit ang Wireless debugging sa Android 11 o mas bago. Alamin kung saan ilalagay ang code ng pagpapares at kung paano muling kumonekta.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Bago ka magsimula](#preparation-title)
- [I-on ang Wireless debugging](#section-1)
- [Ilagay ang code ng pagpapares](#section-2)
- [Opsyonal: Gumamit ng nakapirming port kapag nagpapares](#tcpip-on-pairing)
- [Opsyonal: Magtakda ng nakapirming port sa isang nakakonektang device](#tcpip-connected-device)
- [Kumonekta muli pagkatapos ng pag-restart](#tcpip-reconnect)
- [Kumpirmahin ang koneksyon](#connection-check)

Kung gumagamit ang iyong telepono ng Android 11 o mas bago at mayroong **Wireless debugging (Wireless debugging)**, maaari kang magpares at kumonekta nang walang computer. Sa sandaling ipakita ng telepono ang **Connected** sa adb toolbox, piliin ito para makapagpatakbo ka ng command o magbukas ng tool.

Kung nawawala ang switch na iyon o mas gusto mong gumamit ng computer, tingnan ang [I-on ang wireless debugging mula sa isang computer](open-wireless-debugging.md). Upang mapanatili ang parehong port sa pagitan ng mga koneksyon, sundin ang mga hakbang sa ibaba para sa pagtatakda ng nakapirming port.

<a id="preparation-title"></a>

## Bago ka magsimula

- Kailangan ng iyong telepono ng Android 11 o mas bago at **Wireless debugging (Wireless debugging)**.
- Ikonekta ang iyong telepono sa Wi-Fi.
- Payagan ang mga notification mula sa adb toolbox para mailagay mo ang code ng pagpapares mula sa notification shade.

Maaaring mag-iba ang hitsura ng mga setting depende sa iyong bersyon ng Android. Gamitin ang IP address, mga port, at code ng pagpapares na ipinapakita sa device kung saan ka kumukonekta.

<a id="section-1"></a>

## I-on ang Wireless debugging

1. Sa Mga Setting ng iyong telepono, buksan ang **About phone**.

   ![Hanapin ang Tungkol sa telepono sa Mga Setting.](../assets/tutorials/t1.webp)

   Hanapin ang Tungkol sa telepono sa Mga Setting.

2. I-tap ang **Build number (Build number)** nang paulit-ulit hanggang sa sabihin ng Android na naka-on ang mga opsyon ng Developer.

   ![I-tap ang naka-highlight na Build number nang maraming beses.](../assets/tutorials/t2.webp)

   I-tap ang naka-highlight na Build number nang maraming beses.

3. Bumalik sa **Mga Setting → System → Mga pagpipilian sa developer**. Kung hindi mo ito nakikita sa ilalim ng **System (System)**, hanapin ang Mga Setting para sa **Developer options (Developer options)**.

   ![Buksan ang mga opsyon sa Developer.](../assets/tutorials/t3.webp)

   Buksan ang mga opsyon sa Developer.

4. Kung hihilingin sa iyo ng iyong telepono na paganahin ang **USB debugging (USB debugging)** o **Allow ADB debugging in charge only mode**, gawin muna iyon. Pagkatapos ay i-on ang Wireless debugging sa susunod na hakbang.

   ![Hanapin ang USB debugging switch sa ilalim ng mga setting ng pag-debug.](../assets/tutorials/t4.webp)

   Hanapin ang USB debugging switch sa ilalim ng mga setting ng pag-debug.

5. Buksan ang **Wireless debugging (Wireless debugging)** at i-on ito.

   ![I-on ang Wireless debugging.](../assets/tutorials/t5.webp)

   I-on ang Wireless debugging.


<a id="section-2"></a>

## Ilagay ang code ng pagpapares

1. Sa adb toolbox, buksan ang **Devices (Devices)** at i-tap ang **Magdagdag ng bagong device (Add new device)**.

2. Piliin ang **Lokal na koneksyon (Local connection)** at **Shizuku**, pagkatapos ay i-tap ang **Magpatuloy (Continue)**.

3. I-tap ang **Connect (Connect)** sa setup screen. **I-enable ang TCP/IP 5555 (inirerekomenda)** ay naka-on bilang default. Kapag naipares at nakakonekta ka na, susubukan ng app na gumamit ng fixed port na 5555.

4. Kung humihingi ang app ng access sa lokal na network, i-tap ang **Allow access** at aprubahan ang Android prompt. Magpapatuloy ang pag-setup kapag bumalik ka sa adb toolbox. Hindi mo kailangang i-tap muli ang **Connect (Connect)**.

5. Kung ipinapakita ng adb toolbox ang **Payagan ang mga notification**, i-tap ang **OK**. Sa Android prompt, i-tap ang **Allow (Allow)**, pagkatapos ay i-tap ang **Connect (Connect)** muli sa setup screen.

6. Kapag ipinakita ng adb toolbox ang **Ipares ang device sa isang code ng pagpapares**, i-tap ang **OK** para buksan ang **Wireless debugging (Wireless debugging)** sa Mga Setting.

7. I-tap ang **Ipares ang device sa pagpapares ng code (Pair device with pairing code)** at hayaang bukas ang dialog.

   ![Ang anim na digit na numero sa dialog ay ang code ng pagpapares.](../assets/tutorials/t6.webp)

   Ang anim na digit na numero sa dialog ay ang code ng pagpapares.

8. Mag-swipe pababa mula sa itaas ng screen at buksan ang notification **Wireless pairing** mula sa adb toolbox. I-tap ang **Enter pairing code**, i-type ang anim na digit na code, at i-tap ang icon na ipadala.

   Kung hindi mo nakikita ang notification, [tingnan kung pinapayagan ang mga notification](device-debugging-restrictions.md#pairing-notification-missing). Kung nabigo kaagad ang code, [kumuha ng bagong code ng pagpapares](device-debugging-restrictions.md#pairing-code-fails).

   ![I-type ang code sa notification, pagkatapos ay i-tap ang icon na ipadala.](../assets/tutorials/t7.webp)

   I-type ang code sa notification, pagkatapos ay i-tap ang icon na ipadala.

9. Kapag nakita mo ang **Matagumpay ang pagpapares**, bumalik sa **Devices (Devices)** sa adb toolbox at hintaying lumabas ang teleponong ito **Connected**.

   Nakapares pero offline pa rin? Sa ilalim ng **Devices (Devices)**, tingnan kung ipinapakita ng telepono ang **Pairing mode** o **TCP/IP wireless mode**, pagkatapos ay sundin ang [mga hakbang para sa mode na iyon](#connection-check).

10. I-tap ang gear sa tabi ng telepono at piliin ang **Piliin ang device na ito**. Kapag nakita mo na ang **Device selected**, [run a command](#connection-check) para tingnan ang koneksyon.


<a id="tcpip-on-pairing"></a>

## Opsyonal: Gumamit ng nakapirming port kapag nagpapares

1. Sa **Mga Device (Devices)**, i-tap ang **Magdagdag ng bagong device (Add new device)** at piliin ang **Lokal na koneksyon → Shizuku → Magpatuloy**.

2. Iwanan ang **I-enable ang TCP/IP 5555 (inirerekomenda)** sa. Ito ay pinagana bilang default.

3. I-tap ang **Connect (Connect)** at sundin ang [mga hakbang sa pagpapares ng notification](#section-2). Pagkatapos kumonekta, susubukan ng app na lumipat sa nakapirming port.


- Kapag nagtagumpay ang paglipat sa port 5555, gamitin ang port na iyon sa susunod na kumonekta ka. Karaniwang kakailanganin mong paganahin itong muli pagkatapos i-restart ang telepono.

<a id="tcpip-connected-device"></a>

## Opsyonal: Magtakda ng nakapirming port sa isang nakakonektang device

1. Sa **Devices (Devices)**, i-tap ang gear sa tabi ng device at piliin ang **Piliin ang device na ito**.

2. Buksan muli ang gear menu at i-tap ang **I-enable o i-reset ang TCP/IP debugging port**.

3. Ilagay ang `5555` bilang port at kumpirmahin.

4. Hintaying awtomatikong kumonekta muli ang adb toolbox.

5. Kapag ipinakita ng device ang **Connected**, buksan ang gear menu at i-tap muli ang **Piliin ang device na ito**.


<a id="tcpip-reconnect"></a>

## Kumonekta muli pagkatapos ng pag-restart

1. Kung gumamit ka ng nakapirming port na 5555, karaniwang kakailanganin mong i-enable itong muli pagkatapos i-restart ang telepono. Kung sinusuportahan ng iyong telepono ang Wireless debugging, sundin ang [mga hakbang sa pagpapares ng notification](#section-2). Maaari mo ring ikonekta ang telepono sa isang computer gamit ang USB data cable at sundin ang [mga hakbang sa pag-setup ng computer](open-wireless-debugging.md#run-tool).

2. Kung nabigo ang paglipat sa isang nakapirming port, i-off ang **Enable TCP/IP 5555 (recommended)** sa setup ng pagpapares at sundin ang [mga hakbang sa pagpapares gamit ang notification](#section-2). Panatilihing naka-on ang Wi-Fi at Wireless debugging, at gamitin ang kasalukuyang port ng koneksyon mula sa pangunahing Wireless debugging screen.

   ![Sa ilalim ng IP address at Port, ang numero pagkatapos ng colon ay ang connection port.](../assets/tutorials/t21.webp)

   Sa ilalim ng IP address at Port, ang numero pagkatapos ng colon ay ang connection port.


<a id="connection-check"></a>

## Kumpirmahin ang koneksyon

1. Buksan ang **Terminal**. Sa ilalim ng **Listahan ng device (Device list)**, i-tap ang pangalan ng device, o lumipat sa tab nito kung nakabukas na ito. Patakbuhin ang `pwd`. Kung magpi-print ito ng path ng folder, kahit `/` lang, tumutugon ang device.
2. Kung walang ibinalik na command, tingnan ang [ano ang gagawin kapag hindi gagana ang mga ADB na command](FAQ.md#faq-command-not-working).

### Kung hindi ka makakonekta

#### Ipinapakita ng mga device ang "Pairing mode"

1. Panatilihing naka-on ang Wi-Fi at Wireless debugging. Tandaan ang IP address at port ng koneksyon sa pangunahing screen ng pag-debug ng Wireless.
2. Sa adb toolbox, piliin ang **Magdagdag ng bagong device → Lokal na koneksyon → Universal na paraan → Magpatuloy**.
3. Panatilihing naka-on ang **Pairing code** at i-off **I-enable ang TCP/IP 5555 (inirerekomenda)**. Ginagamit pa rin ang kasalukuyang pagpapares, kaya hindi mo kailangang ilagay ang code.
4. Ilagay ang IP address at connection port, pagkatapos ay i-tap ang **Connect (Connect)**. Maaari mong laktawan ang **Pair**.
5. Kung nakikita mo ang `unauthorized`, tingnan ang [ADB na mga hakbang sa pahintulot](FAQ.md#faq-unauthorized-device), pagkatapos ay [magpasok ng bagong code ng pagpapares](#section-2).

#### Ipinapakita ng mga device ang “TCP/IP wireless mode” sa port 5555

1. Sa **Mga Device (Devices)**, i-tap ang **Magdagdag ng bagong device (Add new device)** at piliin ang **Lokal na koneksyon → Universal na paraan → Magpatuloy**.
2. I-off ang **Pairing code**.
3. Gamitin ang `127.0.0.1` bilang IP address at `5555` bilang port ng koneksyon.
4. I-tap ang **Connect (Connect)**.

#### Nabigo ang paglipat sa TCP/IP 5555

1. Bumalik sa screen ng pag-setup ng Shizuku at i-off ang **I-enable ang TCP/IP 5555 (inirerekomenda)**.
2. Panatilihing naka-on ang Wi-Fi at Wireless debugging, pagkatapos ay sundan ang [Ilagay ang code ng pagpapares](#section-2) upang muling kumonekta.

#### Hindi na muling kumonekta ang app pagkatapos mong magtakda ng nakapirming port

1. I-tap ang **Magdagdag ng bagong device (Add new device)**. Piliin ang **Lokal na koneksyon (Local connection)** para sa iyong sariling telepono o **Remote na koneksyon (Remote connection)** para sa isa pang device.
2. Piliin ang **Pangkalahatang paraan (Universal method)**, i-tap ang **Magpatuloy (Continue)**, at i-off ang **Pairing code**.
3. Para sa sarili mong telepono, ilagay ang `127.0.0.1`. Para sa isa pang device, ilagay ang IP address na ipinapakita sa mga setting ng Wi-Fi ng device na iyon.
4. Ilagay ang `5555` bilang port ng koneksyon, pagkatapos ay i-tap ang **Connect (Connect)**.
