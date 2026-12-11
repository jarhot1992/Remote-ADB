<a id="tutorial-automotive"></a>

# Ikonekta ang isang Android na display ng kotse

Magkonekta ng Android na display ng kotse na sumusuporta sa pag-debug ng network sa hotspot ng iyong telepono. Idagdag ang display sa adb toolbox at suriin ang koneksyon sa Terminal.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Bago ka magsimula](#preparation-title)
- [Ikonekta ang display ng kotse sa hotspot ng iyong telepono](#section-1)
- [I-on ang pag-debug at kumonekta](#section-2)
- [Kumpirmahin ang koneksyon](#connection-check)

Kung sinusuportahan ng Android car display ang pag-debug sa network, maaari ninyo itong ikonekta sa adb toolbox sa pamamagitan ng hotspot ng telepono. Iparada muna bago magsimula. Pagkatapos kumonekta at piliin ang display, patakbuhin ang `pwd` sa **Terminal**. Kung may lumabas na folder path, tumutugon ang display.

<a id="preparation-title"></a>

## Bago ka magsimula

- Tingnan ang mga tagubilin ng manufacturer para sa pag-debug sa network. Kung **Pag-debug sa USB (USB debugging)** lang ang switch sa display, itanong sa manufacturer kung sinusuportahan nito ang ADB sa network.
- Pagkatapos ikonekta ang car display sa hotspot, buksan ang pag-debug sa display.
- Kung nagpapakita ang display ng code ng pagpapares, gamitin ang address, port, at code nito at sundin ang [manual na mga hakbang sa pagpapares](remote-connection.md#section-2) sa iyong telepono. Kung sinusuportahan ng manufacturer ang isang direktang koneksyon sa pamamagitan ng IP address at port, sundin ang mga hakbang sa ibaba.

Maaaring mag-iba ang hitsura ng mga setting depende sa iyong bersyon ng Android. Gamitin ang IP address, mga port, at code ng pagpapares na ipinapakita sa device kung saan ka kumukonekta.

<a id="section-1"></a>

## Ikonekta ang display ng kotse sa hotspot ng iyong telepono

1. I-on ang Wi-Fi hotspot ng iyong telepono.

2. Sa mga setting ng network ng display ng kotse, piliin ang hotspot, ilagay ang password, at kumonekta.


<a id="section-2"></a>

## I-on ang pag-debug at kumonekta

1. Sundin ang mga tagubilin ng manufacturer para i-on ang pag-debug ng network para sa direktang koneksyon.

2. Kapag nasa iyong hotspot na ang display ng kotse, hanapin ang IP address nito sa mga network setting nito. Gamitin ang port sa mga setting ng display o sa mga tagubilin ng manufacturer. Ang port 5555 ay karaniwan.

3. Sa adb toolbox, buksan ang **Devices (Devices)** at i-tap ang **Magdagdag ng bagong device (Add new device)**. Piliin ang **Remote connection (Remote connection)** at **Universal method (Universal method)**, pagkatapos ay i-tap ang **Continue (Continue)**.

4. Sa adb toolbox, i-off ang **Pairing code**.

5. Ilagay ang IP address at port ng koneksyon ng display ng kotse.

   ![Gamitin ang address at port mula sa sarili mong display ng kotse.](../assets/tutorials/t20.webp)

   Gamitin ang address at port mula sa sarili mong display ng kotse.

6. I-tap ang **Connect (Connect)**.

7. Kung humihingi ng pahintulot ang display ng kotse na mag-debug, piliin ang **Allow (Allow)** sa display.

   Kung hindi pa rin ito kumonekta, tingnan kung nasa iyong hotspot pa rin ang display. I-verify ang kasalukuyang IP address nito at ang port na ibinigay ng manufacturer. Kung tinanggihan ang pag-access, tanungin ang manufacturer o ang iyong administrator kung available ang pag-debug para sa sasakyang ito.


### Nawawala pa rin ang mga opsyon ng developer pagkatapos i-tap ang build number

Ang ilang sasakyang nagpapatakbo ng Android Automotive OS ay nangangailangan ng manufacturer na pahintulutan ang pag-access sa mga opsyon ng Developer.

1. Suriin ang mga tagubilin ng manufacturer upang makita kung ang mga opsyon ng Developer o ADB ay pinaghihigpitan sa iyong modelo.
2. Kung ang mga awtorisadong tauhan lamang ang makakapag-enable nito, humingi ng tulong sa tagagawa o isang awtorisadong service center.

- [Android Dokumentasyon ng Automotive sa mga pinaghihigpitang opsyon ng Developer](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Kumpirmahin ang koneksyon

1. Sa adb toolbox, bumalik sa **Devices (Devices)** at kumpirmahin ang ipinapakitang display ng kotse **Connected**.
2. I-tap ang gear sa tabi ng display ng kotse at piliin ang **Piliin ang device na ito**. Hintayin ang **Device selected**.
3. Buksan ang **Terminal**. Sa ilalim ng **Listahan ng device (Device list)**, i-tap ang pangalan ng device, o lumipat sa tab nito kung nakabukas na ito. Patakbuhin ang `pwd`. Kung magpi-print ito ng path ng folder, kahit `/` lang, tumutugon ang device.
4. Kung walang ibinalik na command, tingnan ang [ano ang gagawin kapag hindi gagana ang mga ADB na command](FAQ.md#faq-command-not-working).
