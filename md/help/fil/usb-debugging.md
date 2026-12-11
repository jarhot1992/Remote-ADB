<a id="tutorial-usb-debugging"></a>

# I-enable ang USB debugging sa Android

Hanapin ang Build number, paganahin ang USB debugging, at pahintulutan ang iyong computer sa Android. May kasamang mga kumpletong screenshot at pag-aayos para sa hindi awtorisado o nawawalang mga device.

[README](../../../README.md) · [Sentro ng tulong](README.md) · [Mga FAQ](FAQ.md) · [Mga gabay](tutorials.md) · [Languages](../README.md)

## Mga nilalaman ng gabay

- [Bago ka magsimula](#preparation-title)
- [Paganahin ang mga opsyon ng developer](#enable-developer-options)
- [I-on ang USB debugging](#turn-on-usb-debugging)
- [Ikonekta at pahintulutan ang computer](#authorize-computer)
- [I-verify ang USB na koneksyon](#connection-check)
- [Ayusin ang mga problema sa pag-debug ng USB](#troubleshoot-usb-debugging)

Upang patakbuhin ang mga ADB na command mula sa isang computer, i-on ang USB debugging sa iyong Android na telepono at payagan ang computer na iyon na kumonekta.

<a id="preparation-title"></a>

## Bago ka magsimula

- Isang USB cable na sumusuporta sa paglipat ng data.
- Isang Android na telepono at isang computer na pinagkakatiwalaan mo.

<a id="enable-developer-options"></a>

## Paganahin ang mga opsyon ng developer

1. Buksan ang **Mga Setting → Tungkol sa telepono** at hanapin ang **Build number (Build number)**. Sa Samsung Galaxy, pumunta sa **About phone → Software information → Build number**. Kung iba ang hitsura ng menu, hanapin ang Mga Setting para sa **Build number (Build number)**.

   ![Ang Build number ay malapit sa ibaba ng Tungkol sa telepono.](../assets/tutorials/t2.webp)

   Ang Build number ay malapit sa ibaba ng Tungkol sa telepono.

2. I-tap ang **Build number (Build number)** nang pitong beses. Ilagay ang iyong screen lock PIN o password kung sinenyasan. Kapag kinumpirma ng Android na isa kang developer, bumalik sa Mga Setting.


- [Gabay ng Android sa mga opsyon ng Developer](https://developer.android.com/studio/debug/dev-options) ay naglilista ng lokasyon ng Build number sa higit pang device.

<a id="turn-on-usb-debugging"></a>

## I-on ang USB debugging

1. Bumalik sa **Settings (Settings)** at buksan ang **Developer options (Developer options)**, kadalasan sa ilalim ng **System (System)**. Kung hindi mo ito nakikita doon, hanapin ang Mga Setting para sa **Mga opsyon ng developer (Developer options)**.

   ![Buksan ang Mga opsyon ng Developer sa mga setting ng System.](../assets/tutorials/t3.webp)

   Buksan ang Mga opsyon ng Developer sa mga setting ng System.

2. Mag-scroll sa **Debugging** at i-on ang **USB debugging (USB debugging)**. I-tap ang **OK** kung hihilingin sa iyo ng Android na kumpirmahin.

   ![Ang USB na pag-debug ay naka-on sa mga opsyon ng Developer.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Ang USB na pag-debug ay naka-on sa mga opsyon ng Developer.


<a id="authorize-computer"></a>

## Ikonekta at pahintulutan ang computer

1. I-unlock ang telepono at ikonekta ito sa computer gamit ang USB data cable. Sa computer, ilunsad ang **Open Wireless Debugging** o patakbuhin ang `adb devices` kung mayroon ka nang naka-install na ADB.

2. Kapag lumabas ang **Allow USB debugging?** sa telepono, tingnan kung para ito sa computer na kakakonekta mo lang, pagkatapos ay i-tap ang **Allow (Allow)**. Kasama sa prompt ang RSA fingerprint ng computer.


<a id="connection-check"></a>

## I-verify ang USB na koneksyon

1. Sa Open Wireless Debugging, hanapin ang iyong telepono sa ilalim ng **USB device**. Kinukumpirma ng **Ready** status ang USB na koneksyon. Pagkatapos ay maaari mong [paganahin ang ADB port 5555 mula sa iyong computer](open-wireless-debugging.md#run-tool).

2. Kung mayroon kang Android Platform Tools na naka-install, patakbuhin ang `adb devices`. Kung hindi nahanap ang command, magbukas ng terminal sa folder ng Platform Tools. Patakbuhin ang `.\adb.exe devices` sa Windows PowerShell o `./adb devices` sa macOS o Linux. Hanapin ang serial number ng iyong telepono na sinusundan ng `device`. Ipinapaliwanag ng [sanggunian ng mga command ng ADB](https://developer.android.com/tools/adb) ang listahan ng device.


<a id="troubleshoot-usb-debugging"></a>

## Ayusin ang mga problema sa pag-debug ng USB


- **Nawawala o naka-gray out ang switch.** Tiyaking naka-enable ang mga opsyon ng Developer, pagkatapos ay [suriin ang mga setting para sa brand o system ng iyong device](device-debugging-restrictions.md#device-brands).
- **Walang lalabas na prompt ng pahintulot.** I-unlock ang telepono, buksan ang desktop app, at muling ikonekta ang cable. Ang **Ready** o `device` status ay nangangahulugan na ang computer ay awtorisado na.
- **ADB ay nagpapakita ng `unauthorized`.** Tingnan ang telepono at i-tap ang **Allow (Allow)**. Kung ipinapakita pa rin ng ADB ang `unauthorized`, i-tap ang **Bawiin ang USB na mga pahintulot sa pag-debug (Revoke USB debugging authorizations)** sa mga opsyon ng Developer, pagkatapos ay muling kumonekta. Binawi nito ang USB debugging access para sa bawat computer. Payagan ang koneksyon muli kapag sinenyasan.
- **Hindi na-detect ng computer ang telepono.** Subukan ang isa pang USB data cable o direktang kumonekta sa ibang USB port. Kung hindi pa rin ito lumalabas, [tingnan ang mga driver at pahintulot ng USB](open-wireless-debugging.md#computer-usb-problems).
