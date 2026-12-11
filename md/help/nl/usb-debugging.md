<a id="tutorial-usb-debugging"></a>

# USB-foutopsporing inschakelen op een Android-telefoon

Zoek Buildnummer en Ontwikkelaarsopties op je Android-telefoon, schakel USB-foutopsporing in en autoriseer je computer. Met volledige screenshots en stappen voor apparaten die niet worden herkend of nog niet zijn geautoriseerd.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Voordat je begint](#preparation-title)
- [Ontwikkelaarsopties inschakelen](#enable-developer-options)
- [USB-foutopsporing inschakelen](#turn-on-usb-debugging)
- [Verbind en autoriseer de computer](#authorize-computer)
- [Controleer de USB-verbinding](#connection-check)
- [USB-foutopsporingsproblemen oplossen](#troubleshoot-usb-debugging)

Schakel USB-foutopsporing op je Android-telefoon in en autoriseer de computer om ADB-opdrachten vanaf die computer uit te voeren.

<a id="preparation-title"></a>

## Voordat je begint

- Een USB-kabel die gegevensoverdracht ondersteunt.
- Een Android-telefoon en een computer die je vertrouwt.

<a id="enable-developer-options"></a>

## Ontwikkelaarsopties inschakelen

1. Open **Instellingen → Over de telefoon** en zoek **Buildnummer**. Ga op Samsung Galaxy naar **Over de telefoon → Softwaregegevens → Buildnummer**. Zoek bij andere menu’s in Instellingen naar **Buildnummer**.

   ![Buildnummer (Build number) staat onderaan het scherm Over de telefoon.](../assets/tutorials/t2.webp)

   Buildnummer (Build number) staat onderaan het scherm Over de telefoon.

2. Tik zeven keer achter elkaar op **Buildnummer**. Voer desgevraagd de pincode of het wachtwoord voor schermvergrendeling in. Zodra Android meldt dat de ontwikkelaarsmodus is ingeschakeld, kun je teruggaan naar Instellingen.


- De [Android-gids voor ontwikkelaarsopties](https://developer.android.com/studio/debug/dev-options) noemt de locatie van Buildnummer op meer apparaten.

<a id="turn-on-usb-debugging"></a>

## USB-foutopsporing inschakelen

1. Ga terug naar **Instellingen** en open **Ontwikkelaarsopties**, meestal onder **Systeem**. Zoek anders in Instellingen naar **Ontwikkelaarsopties**.

   ![Open Ontwikkelaarsopties (Developer options) in de systeeminstellingen.](../assets/tutorials/t3.webp)

   Open Ontwikkelaarsopties (Developer options) in de systeeminstellingen.

2. Blader naar **Foutopsporing** en zet **USB-foutopsporing** aan. Tik op **OK** als Android bevestiging vraagt.

   ![USB-foutopsporing (USB debugging) staat aan in Ontwikkelaarsopties.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   USB-foutopsporing (USB debugging) staat aan in Ontwikkelaarsopties.


<a id="authorize-computer"></a>

## Verbind en autoriseer de computer

1. Ontgrendel de telefoon en sluit die met een USB-datakabel aan op de computer. Start op de computer **Open Wireless Debugging**, of voer `adb devices` uit als ADB al geïnstalleerd is.

2. Controleer bij **USB-foutopsporing toestaan?** of het om de zojuist verbonden computer gaat en tik op **Toestaan**. Het venster bevat de RSA-vingerafdruk van de computer.


<a id="connection-check"></a>

## Controleer de USB-verbinding

1. Zoek je telefoon in Open Wireless Debugging onder **USB devices** (USB-apparaten). De status **Ready** (gereed) bevestigt dat de USB-verbinding werkt. Daarna kun je [ADB-poort 5555 via de computer inschakelen](open-wireless-debugging.md#run-tool).

2. Heb je Android Platform Tools geïnstalleerd, voer dan `adb devices` uit. Wordt de opdracht niet gevonden, open dan een terminal in de map Platform Tools. Gebruik `.\adb.exe devices` in Windows PowerShell of `./adb devices` op macOS of Linux. Staat er `device` naast het serienummer van je telefoon, dan is de verbinding gelukt. De [ADB-documentatie](https://developer.android.com/tools/adb) legt de statussen in de apparaatlijst uit.


<a id="troubleshoot-usb-debugging"></a>

## USB-foutopsporingsproblemen oplossen


- **De schakelaar ontbreekt of is grijs.** Controleer of Ontwikkelaarsopties is ingeschakeld en [bekijk de instellingen voor het merk of systeem van je apparaat](device-debugging-restrictions.md#device-brands).
- **Geen autorisatievenster.** Ontgrendel de telefoon, open de computerapp en sluit de kabel opnieuw aan. **Ready** of `device` betekent dat de computer al geautoriseerd is.
- **ADB toont `unauthorized`.** Controleer de telefoon en tik op **Toestaan**. Blijft `unauthorized` staan, tik dan in ontwikkelaarsopties op **USB-foutopsporingsautorisaties intrekken** en verbind opnieuw. Dit trekt de toegang voor alle computers in. Sta de nieuwe verbinding desgevraagd toe.
- **De computer detecteert de telefoon niet.** Probeer een andere USB-datakabel of verbind direct met een andere USB-poort. Bekijk zo nodig [USB-drivers en machtigingen](open-wireless-debugging.md#computer-usb-problems).
