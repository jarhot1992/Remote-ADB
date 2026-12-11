<a id="tutorial-open-wireless-debugging"></a>

# Draadloze foutopsporing inschakelen via een computer (Android 5.0 en nieuwer)

Gebruik Open Wireless Debugging en een USB-datakabel om de vaste ADB-poort 5555 in te schakelen op telefoons met Android 5.0 of nieuwer die ADB ondersteunen. Maak daarna verbinding via adb toolbox.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Voordat je begint](#preparation-title)
- [De app downloaden en uitpakken](#download)
- [USB-foutopsporing op de telefoon inschakelen](#prepare-phone)
- [Open Wireless Debugging starten](#run-tool)
- [De telefoon verbinden in adb toolbox](#connect-in-adb-toolbox)
  - [Verbinding maken met je eigen telefoon](#connect-own-phone)
  - [Een andere telefoon verbinden](#connect-another-phone)
- [De verbinding controleren](#connection-check)
- [Veelvoorkomende problemen](#common-problems)
  - [De app opent niet of je telefoon ontbreekt](#computer-usb-problems)
  - [Draadloze foutopsporing gaat niet aan](#enable-problems)
  - [Foutopsporing staat aan, maar verbinding mislukt of valt weg](#connection-problems)
  - [Chromebook en Waydroid](#device-debugging-restrictions)

Sluit je telefoon met een USB-datakabel aan op een computer en schakel ADB-poort `5555` in met Open Wireless Debugging. Zodra dat gelukt is, kun je de kabel loskoppelen en in adb toolbox verbinding maken met de telefoon. Je telefoon moet Android 5.0 of nieuwer hebben, ADB ondersteunen en USB-foutopsporing kunnen inschakelen.

1. [Kies de versie voor je computer](#download), download Open Wireless Debugging en pak het uit.

   [Download v1.0.6 via GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Bekijk het GitHub-project](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Sluit de telefoon met een USB-datakabel aan op de computer. [Schakel daarna USB-foutopsporing in en autoriseer je computer](#prepare-phone).

3. Wacht tot je telefoon onder **USB devices** (USB-apparaten) de status **Ready** (gereed) toont. Vink de telefoon aan en klik op **Enable wireless debugging** (draadloze foutopsporing inschakelen). Koppel de kabel pas los als de app bevestigt dat het inschakelen is gelukt.

4. Verbind in adb toolbox met [je eigen telefoon](#connect-own-phone) of [een andere telefoon](#connect-another-phone) op poort `5555`.


adb toolbox vereist Android 7.0 of nieuwer. Gebruik voor een Android 5- of 6-telefoon adb toolbox op een tweede telefoon en volg de [externe verbindingsstappen](#connect-another-phone).

<a id="preparation-title"></a>

## Voordat je begint

- Zorg voor een computer en een USB-kabel voor gegevensoverdracht.
- Houd de telefoon ontgrendeld om USB-foutopsporingsverzoeken te zien en goed te keuren.

<a id="download"></a>

## De app downloaden en uitpakken

1. Kies x64 voor Windows. Kies voor Mac de versie voor Apple silicon of Intel die bij je chip past, en voor Linux x64 of ARM64 op basis van je processor. Pak alle bestanden uit het ZIP- of .tar.xz-bestand uit in één map.


[Download v1.0.6 via GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Bekijk het GitHub-project](https://github.com/jarhot1992/adb-usb-to-wifi)

Download v1.0.6 via deze website

- [Downloaden voor Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Voor x64-pc’s met Windows 10 of 11. Probeer deze versie op Windows 11 ARM64 in de x64-compatibiliteitsmodus te starten. · 17.0 MiB

  Open na het uitpakken `Open Wireless Debugging.exe`

- [Downloaden voor macOS (Apple silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Voor Macs met Apple silicon en macOS 12 of nieuwer. · 13.6 MiB

  Open na het uitpakken `Open Wireless Debugging.app`

- [Downloaden voor macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Voor Intel-Macs met macOS 12 of nieuwer. · 14.8 MiB

  Open na het uitpakken `Open Wireless Debugging.app`

- [Downloaden voor Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Vereist een grafische Linux-desktop, GTK 3 en toegangsrechten voor USB-apparaten. · 10.5 MiB

  Open na het uitpakken `open-wireless-debugging`

- [Downloaden voor Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Vereist een grafische Linux-desktop, GTK 3 en toegangsrechten voor USB-apparaten. · 9.2 MiB

  Open na het uitpakken `open-wireless-debugging`

<a id="prepare-phone"></a>

## USB-foutopsporing op de telefoon inschakelen

1. Open **Instellingen → Over de telefoon** en zoek **Buildnummer**. Ga op Samsung Galaxy naar **Over de telefoon → Softwaregegevens → Buildnummer**. Zoek bij andere menu’s in Instellingen naar **Buildnummer**.

   ![Buildnummer (Build number) staat onderaan het scherm Over de telefoon.](../assets/tutorials/t2.webp)

   Buildnummer (Build number) staat onderaan het scherm Over de telefoon.

2. Tik zeven keer achter elkaar op **Buildnummer**. Voer desgevraagd de pincode of het wachtwoord voor schermvergrendeling in. Zodra Android meldt dat de ontwikkelaarsmodus is ingeschakeld, kun je teruggaan naar Instellingen.

3. Ga terug naar **Instellingen** en open **Ontwikkelaarsopties**, meestal onder **Systeem**. Zoek anders in Instellingen naar **Ontwikkelaarsopties**.

   ![Open Ontwikkelaarsopties (Developer options) in de systeeminstellingen.](../assets/tutorials/t3.webp)

   Open Ontwikkelaarsopties (Developer options) in de systeeminstellingen.

4. Blader naar **Foutopsporing** en zet **USB-foutopsporing** aan. Tik op **OK** als Android bevestiging vraagt.

   ![USB-foutopsporing (USB debugging) staat aan in Ontwikkelaarsopties.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   USB-foutopsporing (USB debugging) staat aan in Ontwikkelaarsopties.

5. Ontgrendel de telefoon en sluit die met een USB-datakabel aan op de computer. Start op de computer **Open Wireless Debugging** vanuit de map die je zojuist hebt uitgepakt.

6. Controleer op de telefoon **USB-foutopsporing toestaan?** en de RSA-vingerafdruk. Herken je de zojuist verbonden computer, tik dan op **Toestaan**.

   Eerder toegestane computers kunnen zonder nieuwe melding verbinden. Vindt de app je telefoon niet of blijft die autorisatie vragen, bekijk dan [Computer- of USB-problemen](#computer-usb-problems).


- Wacht je nog op verbinding, [controleer dan USB-autorisatie en apparaatstatus](usb-debugging.md#connection-check).
- Ontbreekt USB-foutopsporing of is die grijs, bekijk dan de [instructies voor je merk of besturingssysteem](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Open Wireless Debugging starten

1. Start vanuit de uitgepakte map: `Open Wireless Debugging.exe` op Windows, `Open Wireless Debugging.app` op macOS en `open-wireless-debugging` op Linux. [Sta USB-foutopsporing toe](#prepare-phone) als autorisatie nodig is.

   ![De app toont “Plug in your Android device” (sluit je Android-apparaat aan) totdat een USB-verbinding is gedetecteerd.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   De app toont “Plug in your Android device” (sluit je Android-apparaat aan) totdat een USB-verbinding is gedetecteerd.

2. Zoek de telefoon onder **USB devices** (USB-apparaten). Wacht op de status **Ready** (gereed), vink de telefoon aan en klik op **Enable wireless debugging** (draadloze foutopsporing inschakelen). Zijn er meerdere telefoons aangesloten, vink dan alleen de telefoon aan die je wilt instellen.

   Verschijnt **Ready** niet, bekijk dan [Computer- of USB-problemen](#computer-usb-problems).

   ![Vink je telefoon aan en klik rechtsonder op Enable wireless debugging (draadloze foutopsporing inschakelen).](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Vink je telefoon aan en klik rechtsonder op Enable wireless debugging (draadloze foutopsporing inschakelen).

3. Laat de kabel aangesloten zolang **Enabling…** wordt weergegeven en wacht tot de computer bevestigt dat het inschakelen is gelukt.

   ![Enabling… betekent dat draadloze foutopsporing wordt ingeschakeld.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Enabling… betekent dat draadloze foutopsporing wordt ingeschakeld.

4. Trek de kabel los na de groene melding **Wireless debugging is on** naast je telefoon. Sommige versies tonen **Wireless debugging enabled**.

   Gebruik daarna adb toolbox om verbinding te maken met [je eigen telefoon](#connect-own-phone) of [een andere telefoon](#connect-another-phone).

   ![IP-adres en poort van de telefoon staan onder de groene melding.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   IP-adres en poort van de telefoon staan onder de groene melding.


<a id="connect-in-adb-toolbox"></a>

## De telefoon verbinden in adb toolbox


<a id="connect-own-phone"></a>

### Verbinding maken met je eigen telefoon

1. Open adb toolbox op de zojuist ingestelde telefoon. Tik in **Apparaten** op **Nieuw apparaat toevoegen** en kies **Lokale verbinding**.

2. Kies **Universele methode** en **Doorgaan**. Verschijnt **Aan de slag**, tik dan op **OK** en blader terug naar boven. Zet **Koppelcode** uit.

3. Voer adres `127.0.0.1` en verbindingspoort `5555` in en tik op **Verbinden**. Voor deze verbinding met je eigen telefoon is wifi niet nodig.


<a id="connect-another-phone"></a>

### Een andere telefoon verbinden

1. Verbind beide telefoons met hetzelfde wifinetwerk.

2. Noteer het IP-adres van de andere telefoon in de computerapp. Ontbreekt dat, controleer dan de wifi-instellingen op die telefoon.

3. Open adb toolbox op je eigen telefoon. Tik in **Apparaten** op **Nieuw apparaat toevoegen** en kies **Externe verbinding**.

4. Kies **Universele methode** en **Doorgaan**. Verschijnt **Aan de slag**, tik dan op **OK** en blader terug naar boven. Zet **Koppelcode** uit.

5. Voer het genoteerde IP-adres bij **IP-adres of domein** en `5555` bij **Verbindingspoort** in en tik op **Verbinden**. Het screenshot gebruikt voorbeeldadres `192.0.2.10:5555`. Gebruik het echte IP-adres van de doeltelefoon.

   ![Voer het IP-adres van de andere telefoon en verbindingspoort 5555 in.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Voer het IP-adres van de andere telefoon en verbindingspoort 5555 in.


<a id="connection-check"></a>

## De verbinding controleren

1. Ga terug naar **Apparaten** en controleer of de telefoon **Verbonden** toont.

2. Tik op het tandwiel en kies **Dit apparaat selecteren**. Open Terminal na **Apparaat geselecteerd**.

3. Open **Terminal**. Tik onder **Apparaatlijst** op de apparaatnaam of wissel naar het bestaande tabblad. Voer `pwd` uit. Verschijnt een mappad, ook alleen `/`, dan reageert het apparaat.

   Geeft de opdracht niets terug, bekijk dan [wat te doen als ADB-opdrachten niet werken](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Veelvoorkomende problemen


<a id="computer-usb-problems"></a>

### De app opent niet of je telefoon ontbreekt

#### Je Mac kan de appontwikkelaar niet verifiëren

1. Probeer de app één keer te openen. Ga daarna naar **Systeeminstellingen → Privacy en beveiliging**, klik op **Open toch** en bevestig. Vraag bij een beheerde werk- of school-Mac de beheerder om hulp.

- [Apple-gids voor apps openen op je Mac](https://support.apple.com/102445)

#### De telefoon staat niet in de lijst of wacht nog op toestemming voor USB-foutopsporing

1. Ontgrendel de telefoon en controleer of **USB-foutopsporing** is ingeschakeld. Verschijnt **USB-foutopsporing toestaan?**, tik dan op **Toestaan**.
2. Ontbreekt de telefoon nog, sluit de kabel dan opnieuw aan. Probeer zo nodig een andere datakabel of USB-poort.


#### Windows ziet de telefoon niet of Linux meldt USB-machtigingsproblemen

1. Installeer op Windows de [USB-driver van de telefoonfabrikant](https://developer.android.com/studio/run/oem-usb). Windows op ARM vereist een ARM64-driver.
2. Volg bij USB-machtigingsproblemen op Linux [Androids USB-foutopsporingsinstructies](https://developer.android.com/studio/run/device#setting-up) om je computeraccount USB-toegang te geven.
3. Sluit de USB-kabel opnieuw aan nadat je de driver hebt geïnstalleerd of de machtigingen hebt aangepast. Open daarna de app opnieuw.


#### De lijst blijft verversen of de telefoon verdwijnt

1. Sluit op de computer andere hulpmiddelen die ADB gebruiken en open Open Wireless Debugging opnieuw. Blijft de telefoon steeds de verbinding verliezen, controleer dan of er updates zijn voor de hulpmiddelen voor foutopsporing op je computer.


<a id="samsung-older-adb-detection"></a>

#### Een oudere ADB-versie vindt een Samsung-telefoon niet

1. Werk eerst het computerhulpmiddel bij als dat ADB meelevert. Werk afzonderlijk geïnstalleerde Google Platform-Tools bij naar 36.0.2 of nieuwer.

- [Versie-informatie van Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Draadloze foutopsporing gaat niet aan

#### De inschakelknop is niet beschikbaar

1. Wacht bij **Enabling…** op voltooiing. Kun je daarna nog niet klikken, controleer dan of een telefoon met **Ready** is geselecteerd.


#### Instellen mislukt na klikken op Enable wireless debugging

1. Lees de fout naast het apparaat. Tik bij **Unauthorized** op **Toestaan** in de telefoonmelding. Sluit de USB-kabel opnieuw aan als de verbinding wegviel.
2. Klik naast het apparaat op **Retry** (opnieuw proberen). Is het instellen op meerdere telefoons mislukt, klik dan op **Retry failed devices** om het voor die telefoons tegelijk opnieuw te proberen.
3. Heeft je telefoon Android 11 of nieuwer en **Draadloze foutopsporing**, dan kun je ook [op de telefoon zelf koppelen](local-connection.md).


<a id="connection-problems"></a>

### Foutopsporing staat aan, maar verbinding mislukt of valt weg

#### De computer meldt succes maar adb toolbox verbindt niet

1. Controleer voor je eigen telefoon adres en poort in de [lokale verbindingsstappen](#connect-own-phone). Zet **Koppelcode** uit.
2. Vergelijk voor een andere telefoon IP-adres en poort met de [externe stappen](#connect-another-phone). Zet beide op hetzelfde wifinetwerk. Gastnetwerken kunnen onderlinge verbindingen blokkeren.


<a id="after-restart"></a>

#### De telefoon is herstart of van wifinetwerk gewisseld

1. Na een herstart moet je de telefoon meestal met een USB-datakabel opnieuw op de computer aansluiten en in de computerapp [draadloze foutopsporing opnieuw inschakelen](#run-tool).
2. Zet na alleen een netwerkwisseling beide telefoons op hetzelfde netwerk en verbind met het nieuwe IP-adres van de andere telefoon en dezelfde poort. Zolang de vaste poort actief blijft, is geen computer nodig.


<a id="device-debugging-restrictions"></a>

### Chromebook en Waydroid

<a id="chromebook-144-develop-android-apps-missing"></a>

#### “Android-apps ontwikkelen” ontbreekt na een Chromebook-update

1. Controleer updates bij **Instellingen → Over ChromeOS**. Zoek daarna **Android-apps ontwikkelen** in de Linux-ontwikkelomgeving.


<a id="managed-chromebook-adb"></a>

#### ADB is niet beschikbaar op een beheerde Chromebook

1. Vraag bij een school- of bedrijfs-Chromebook de beheerder of ADB-foutopsporing ingeschakeld mag worden.

- [ChromeOS-beperkingen voor ADB-foutopsporing](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Een andere computer vindt de Chromebook niet via USB

1. Zoek je Chromebook in de lijst met ondersteunde modellen. Controleer of die USB-foutopsporing ondersteunt en welke aansluiting je voor de kabel moet gebruiken. Wil je via het netwerk verbinden, volg dan de stappen van ChromeOS voor ADB via het netwerk.

- [Chromium-lijst met modellen en poorten voor USB-foutopsporing](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS-handleiding voor ADB via het netwerk](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### De computer verbindt met Waydroid, maar de telefoon niet

1. In Waydroids standaardnetwerk kan de telefoon het getoonde IP-adres niet bereiken. Volg op de Linux-computer met Waydroid de [officiële verbindingsstappen](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Officiële Waydroid ADB-verbindingsgids](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Ontbreekt foutopsporing of mislukt koppelen, zoek dan je model bij [ADB-verbindings- en machtigingsproblemen](device-debugging-restrictions.md).
- Weigert Android na verbinding een opdracht, bekijk dan [wat je kunt controleren bij Permission denied](FAQ.md#faq-permission-denied).
