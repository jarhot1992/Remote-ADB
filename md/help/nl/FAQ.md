<a id="faq"></a>

# Veelgestelde vragen

[README](../../../README.md) · [Helpcentrum](README.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Vraagcategorieën

- [Verbinding maken en koppelen](#faq-group-connection-and-pairing)
- [Verbindingsproblemen](#faq-group-connection-troubleshooting)
- [Problemen met apps en hulpmiddelen](#faq-group-app-and-tool-troubleshooting)
- [Opdrachten en machtigingen](#faq-group-commands-and-permissions)
- [Gegevensherstel](#faq-group-data-recovery)
- [De hulpmiddelen gebruiken](#faq-group-features-and-learning)
- [Privacy en beveiliging](#faq-group-privacy-and-security)

[ADB-verbindings- en machtigingsproblemen oplossen](device-debugging-restrictions.md)

Zoek je apparaat op merk of model, of zoek de getoonde fout op. Hulp bij ontbrekende schakelaars voor USB- of draadloze foutopsporing, mislukte koppeling, geen verbinding na het koppelen, verbindingsverlies en machtigingsfouten.

<a id="faq-group-connection-and-pairing"></a>

## Verbinding maken en koppelen

<a id="faq-connection-methods"></a>

### Welk apparaat wil je verbinden?

Open **Apparaten → Nieuw apparaat toevoegen** in adb toolbox. Kies **Lokale verbinding** voor de telefoon waarop adb toolbox draait en **Externe verbinding** voor een ander apparaat. Wil je draadloze foutopsporing via een computer inschakelen, zorg dan dat je een computer en een USB-datakabel hebt.

#### Verbinding maken met je eigen telefoon · Lokale verbinding

Tik in adb toolbox op **Nieuw apparaat toevoegen** en kies **Lokale verbinding**.

[Verbind je eigen telefoon](local-connection.md#section-1)

##### Shizuku · Aanbevolen

Open op een telefoon met **Draadloze foutopsporing** (Android 11 of nieuwer) het koppelvenster en voer de code in de adb toolbox-melding op dezelfde telefoon in. Je hebt hiervoor geen computer nodig.

[Bekijk hoe je op je telefoon koppelt](https://youtube.com/shorts/5k7PbHxuu_8)

##### Universele methode

Voer het adres en de poort in die op deze telefoon worden getoond. Houd bij handmatig koppelen Instellingen en adb toolbox in gesplitst scherm open, zodat het venster met de koppelcode open blijft.

[Bekijk de uitleg voor lokale verbindingen](https://youtube.com/shorts/ePioznkFEVg)

##### Terminalmethode

Voer een ADB-opdracht in de terminal van adb toolbox in om verbinding te maken met deze telefoon.

[Bekijk hoe je via de terminal lokaal verbinding maakt](https://youtube.com/shorts/PPmwlESYqkw)

#### Verbind een ander apparaat · Externe verbinding

Verbind je telefoon en de andere telefoon, tablet of tv met hetzelfde wifinetwerk. Volg voor een Android-autoscherm dat ADB via het netwerk ondersteunt de hotspotstappen in de handleiding voor autoschermen.

[Verbind een andere telefoon of tablet](remote-connection.md#section-1)

[Verbind een Android TV of streamingbox](android-tv.md#section-1)

[Verbind een Android-autoscherm](automotive.md#section-1)

##### Universele methode · Aanbevolen

Voer het adres en de verbindingspoort van het andere apparaat in. Vul zo nodig ook de koppelpoort en code in.

[Bekijk de uitleg voor externe verbindingen](https://youtube.com/shorts/zF-EuqXL35c)

##### Terminalmethode

Voer een ADB-opdracht in de terminal van adb toolbox in om verbinding te maken met het andere apparaat.

[Bekijk hoe je via de terminal verbinding maakt met een ander apparaat](https://youtube.com/shorts/07cEMJ6YHII)

#### Draadloze foutopsporing inschakelen via een computer

Instellen via een computer werkt op Android 5.0 en nieuwer, ook op Android 11 en nieuwer. Je telefoon moet ADB ondersteunen en je moet **USB-foutopsporing** kunnen inschakelen. Schakel **USB-foutopsporing** in, sluit de telefoon met een USB-datakabel aan op de computer en tik op de telefoon op **Toestaan** als daarom wordt gevraagd. Geeft de computer aan dat draadloze foutopsporing is ingeschakeld, koppel dan de kabel los en kies **Universele methode** in adb toolbox. Gebruik voor een Android 5- of 6-telefoon adb toolbox op een andere telefoon met Android 7.0 of nieuwer.

[Bekijk hoe je draadloze foutopsporing via een computer inschakelt](open-wireless-debugging.md#download)

Bij Androids ingebouwde **Draadloze foutopsporing** staan het IP-adres en de **Verbindingspoort** op het hoofdscherm. Open **Apparaat koppelen met koppelcode** voor de **Koppelpoort** en de zescijferige code. Vul voor het koppelen de koppelpoort in en voor de verbinding de verbindingspoort; gebruik de koppelpoort niet als verbindingspoort.

**Kun je draadloze foutopsporing niet vinden?** Kijk eerst bij **Ontwikkelaarsopties**. Ontbreekt de schakelaar op je telefoon, probeer draadloze foutopsporing dan via een computer in te schakelen. Bekijk voor een tv de Android TV-gids om te controleren of de tv ADB via het netwerk ondersteunt.

**Wel gekoppeld maar geen verbinding?** Controleer bij Androids ingebouwde draadloze foutopsporing of die aanstaat en lees de actuele verbindingspoort op het hoofdscherm. Zet twee apparaten op hetzelfde wifinetwerk. Blokkeert een gastnetwerk onderlinge verbindingen, probeer dan je gewone netwerk.

<a id="faq-connection-setup"></a>

### Wat heb ik nodig om een apparaat te verbinden?

Zoek **Draadloze foutopsporing** op het doelapparaat. Verbind bij een andere telefoon, tablet of tv zowel je telefoon als het andere apparaat met hetzelfde wifinetwerk. Gebruik je voor een Android-autoscherm de hotspot van je telefoon, volg dan de handleiding voor autoschermen.

**Koppelen zonder computer.** Gebruik een telefoon met Android 11 of nieuwer en **Draadloze foutopsporing**. Verbind die met wifi voordat je foutopsporing inschakelt.

Bekijk voor je eigen telefoon [hoe je draadloze foutopsporing inschakelt](local-connection.md#section-1).

Bekijk voor een andere telefoon of tablet [hoe je daar foutopsporing instelt](remote-connection.md#section-1).

**Instellen via een computer.** Je hebt een computer en een USB-kabel voor gegevensoverdracht nodig. Je kunt deze methode proberen op een telefoon met Android 5.0 of nieuwer die ADB ondersteunt.

Volg de [stappen om USB-foutopsporing in te schakelen](open-wireless-debugging.md#prepare-phone): sluit de telefoon aan op je computer en geef toestemming voor foutopsporing. Schakel daarna draadloze foutopsporing in via de computerapp en [voer het adres en de poort in adb toolbox in](open-wireless-debugging.md#connect-in-adb-toolbox).

**Tv of autoscherm.** Controleer of het apparaat ADB ondersteunt en volg de handleiding voor dat type apparaat. Een schakelaar voor **USB-foutopsporing** betekent op zichzelf nog niet dat je draadloos verbinding kunt maken.

[Verbind een Android TV](android-tv.md#section-1)

[Verbind een Android-autoscherm](automotive.md)

<a id="faq-local-connection"></a>

### Hoe verbind ik mijn eigen telefoon?

Ondersteunt je telefoon ADB, dan kun je via een computer de vaste poort 5555 inschakelen. Je hebt dan geen koppelcode nodig om verbinding te maken. Dit werkt op Android 5.0 en nieuwer, ook op Android 11 en nieuwer. Heeft de telefoon een schakelaar voor **Draadloze foutopsporing**, dan kun je ook direct op de telefoon koppelen.

#### Zonder computer: op een telefoon met draadloze foutopsporing

1. Open **Apparaten** in adb toolbox en tik op **Nieuw apparaat toevoegen**.
2. Kies **Lokale verbinding → Shizuku** en tik op **Doorgaan**.

Gebruik de [gids voor je eigen telefoon](local-connection.md) om foutopsporing aan te zetten, toegang toe te staan en de koppelcode in te voeren.

**Instellen via een computer.** Volg eerst de [stappen voor het instellen via een computer](open-wireless-debugging.md#download). Op Android 7.0 of nieuwer kun je daarna de [stappen voor verbinding met je eigen telefoon](open-wireless-debugging.md#connect-own-phone) volgen. Met een telefoon met Android 5 of 6 moet je [vanaf een andere telefoon verbinding maken](open-wireless-debugging.md#connect-another-phone).

Is de telefoon gekoppeld maar lukt het niet om verbinding te maken? Kijk dan op de pagina **Apparaten** of er onder de telefoonnaam **Koppelmodus** of **TCP/IP draadloze modus** staat. Volg daarna de [stappen om opnieuw verbinding te maken met je eigen telefoon](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Kan ik mijn eigen telefoon zonder computer verbinden?

Ja, met Android 11 of nieuwer en **Draadloze foutopsporing**.

1. Verbind je telefoon met wifi.
2. Volg de [koppelstappen voor je eigen telefoon](local-connection.md).

Op Android 10 of ouder, of als de schakelaar voor **Draadloze foutopsporing** ontbreekt, heb je meestal een computer nodig voor de eerste keer instellen. Volg de [stappen voor het instellen via een computer](open-wireless-debugging.md#prepare-phone). Zodra de computer bevestigt dat draadloze foutopsporing is ingeschakeld, kun je de kabel loskoppelen en verbinding maken vanuit adb toolbox.

Is vaste poort 5555 nog actief, [voer dan adres en poort in adb toolbox in](open-wireless-debugging.md#connect-own-phone) om opnieuw te verbinden. Na een herstart moet je de vaste poort meestal opnieuw inschakelen.

<a id="faq-wireless-pairing-code"></a>

### Waar vind ik de draadloze koppelcode en waar voer ik die in?

Ga op het apparaat waarmee je verbinding wilt maken naar **Ontwikkelaarsopties → Draadloze foutopsporing → Apparaat koppelen met koppelcode**. Daar zie je de zescijferige code. Gebruik je **Shizuku** voor je eigen telefoon, trek dan het meldingenscherm omlaag, vouw de melding **Draadloos koppelen** uit en tik op **Koppelcode invoeren**. Voor een andere telefoon of tablet laat je het koppelvenster daar open en voer je de gegevens in adb toolbox op je eigen telefoon in.

Heeft de computer al bevestigd dat draadloze foutopsporing aanstaat, zet dan **Koppelcode** uit in adb toolbox. Gebruik adres en poort uit de [verbindingsstappen](open-wireless-debugging.md#connect-in-adb-toolbox).

[Voer de code via het meldingenscherm in](local-connection.md#section-2)

[Voer koppelgegevens handmatig in](remote-connection.md#section-2) voor een andere telefoon of tablet.

Zet Instellingen en adb toolbox in gesplitst scherm om handmatig op je eigen telefoon te koppelen. Ondersteunt je telefoon dat niet, gebruik dan de melding.

Laat bij twee telefoons het koppelvenster op de andere telefoon open terwijl je de koppelgegevens in adb toolbox op je eigen telefoon invult. Een gesplitst scherm is dan niet nodig.

#### Koppel je eigen telefoon in gesplitst scherm

1. Kies **Lokale verbinding → Universele methode** in adb toolbox en tik op **Doorgaan**.
2. Zet **Koppelcode** aan en **TCP/IP 5555 inschakelen (aanbevolen)** uit. Gebruik de verbindingspoort van het hoofdscherm **Draadloze foutopsporing**.
3. Zet Instellingen en adb toolbox in gesplitst scherm zodat beide zichtbaar blijven.
4. Noteer IP-adres en verbindingspoort op het hoofdscherm **Draadloze foutopsporing** van je telefoon.
5. Open het koppelvenster, noteer koppelpoort en code en laat het venster open.
6. Voer in adb toolbox het IP-adres, de verbindingspoort, koppelpoort en code in. Houd het koppelvenster in Instellingen open.
7. Tik op **Koppelen** en wacht op **Apparaat gekoppeld. U kunt nu verbinden.** Tik daarna op **Verbinden**.

Bij opnieuw openen kunnen code en koppelpoort veranderen. Gebruik de getallen in het openstaande venster.

<a id="faq-wireless-pairing-port"></a>

### Welke poort voer ik bij het koppelen in?

Vul bij **Verbindingspoort** in adb toolbox het getal na de dubbele punt op het hoofdscherm **Draadloze foutopsporing** in. Gebruik bij **Koppelpoort** het getal na de dubbele punt in **Apparaat koppelen met koppelcode**.

De verbindingspoort kan veranderen na uit- en inschakelen van draadloze foutopsporing. Gebruik bij herverbinden de actuele poort op het hoofdscherm.

**Gebruik je vaste poort 5555?** Is die al ingeschakeld, voer dan `5555` bij **Verbindingspoort** in en zet **Koppelcode** uit. Je hoeft geen koppelpoort of koppelcode in te vullen. Bekijk het [adresvoorbeeld](open-wireless-debugging.md#connect-in-adb-toolbox).

Bekijk voor een andere telefoon of tablet het [voorbeeld van het koppelformulier](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Verbindingsproblemen

<a id="faq-connection-troubleshooting"></a>

### Waarom lukt het niet om verbinding te maken na het koppelen, of herkent mijn computer mijn telefoon niet via USB?

Open bij een gekoppeld maar niet verbonden apparaat het hoofdscherm **Draadloze foutopsporing**. Voer het actuele IP-adres en de verbindingspoort in adb toolbox in en tik op **Verbinden**. Koppel alleen opnieuw als de oude koppeling niet meer werkt.

**Herkent de computer je telefoon niet via USB?** Ontgrendel de telefoon, schakel **USB-foutopsporing** in en tik op **Toestaan** als daarom wordt gevraagd. Sluit de telefoon opnieuw op de computer aan met een USB-kabel die gegevens kan overdragen. Staat de telefoon nog steeds niet in de lijst, volg dan de [stappen om de USB-kabel, het stuurprogramma en de toestemmingen te controleren](open-wireless-debugging.md#computer-usb-problems).

#### Verbinding maken lukt niet

1. Gebruik je de ingebouwde draadloze foutopsporing van Android, controleer dan eerst of de schakelaar nog aanstaat. Gebruik je vaste poort 5555, dan moet je die na een herstart van de telefoon meestal opnieuw inschakelen.
2. Maak je verbinding met een andere telefoon, tablet of tv, verbind dan beide apparaten met hetzelfde wifinetwerk. Gebruik een ander netwerk als het gastnetwerk verbindingen tussen apparaten blokkeert.
3. Gebruik je de ingebouwde draadloze foutopsporing van Android, controleer dan het IP-adres en de verbindingspoort op het hoofdscherm **Draadloze foutopsporing** van het apparaat waarmee je verbinding wilt maken. Gebruik je vaste poort 5555, controleer het adres en de poort dan aan de hand van de [stappen voor verbinding via de vaste poort](open-wireless-debugging.md#connect-in-adb-toolbox).

**Instellen via een computer?** [Schakel draadloze foutopsporing in via een computer](open-wireless-debugging.md#prepare-phone) op ondersteunde telefoons met Android 5.0 of nieuwer, inclusief Android 11 en nieuwer.

**Heeft de computer bevestigd dat foutopsporing aanstaat?** Dan kun je koppelen overslaan. Controleer verbindingstype, IP-adres en poort met de [stappen in adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Ging de schakelaar uit of stopte USB-foutopsporing bij alleen opladen?** Bekijk de [USB-foutopsporingsinstellingen voor je model](device-debugging-restrictions.md#usb-debugging).

Moet je opnieuw koppelen, kies dan hieronder de stappen voor het apparaat waarmee je verbinding wilt maken.

Je eigen telefoon: [koppel via de melding](local-connection.md#section-2).

Een andere telefoon of tablet: [koppel handmatig](remote-connection.md#section-2).

Is je eigen telefoon gekoppeld maar lukt het nog steeds niet om verbinding te maken? Volg dan de [stappen om opnieuw verbinding te maken](local-connection.md#connection-check).

#### Het apparaat is verbonden, maar een hulpmiddel geeft een foutmelding

1. Tik in **Apparaten** op het tandwiel naast het apparaat en kies **Verbinding verbreken**.
2. Verbind opnieuw, open het tandwielmenu en kies **Dit apparaat selecteren**.
3. Open het hulpmiddel met de fout opnieuw.

Blijft de fout optreden, controleer dan op updates op de plek waar je de app hebt gedownload en open de app opnieuw. Heb je de app via Google Play geïnstalleerd, kijk dan op de [Google Play-pagina van adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) of er een update is.

Als je de app verwijdert, kunnen de gegevens in de app verloren gaan. Sla vóór het opnieuw installeren de bestanden en instellingen op die je wilt bewaren en controleer of je de app nog via de oorspronkelijke bron kunt downloaden.

<a id="faq-unauthorized-device"></a>

### Waarom zegt ADB “unauthorized”?

Bij `unauthorized` of `$ADB_VENDOR_KEYS` heeft de doeltelefoon ADB meestal niet geautoriseerd. Ontgrendel bij USB of vaste poort de telefoon en tik desgevraagd op **Toestaan**. Verwijder bij koppeling met code de oude koppeling op die telefoon en koppel opnieuw.

1. Ontgrendel de doeltelefoon. Start bij USB **Open Wireless Debugging** op de computer. Tik bij een vaste poort op **Verbinden** in adb toolbox.
2. Tik op **Toestaan** wanneer de telefoon om toestemming voor foutopsporing vraagt. Controleer bij een verbinding via een vaste poort op de pagina **Apparaten** in adb toolbox of het apparaat nu **Verbonden** is.

Blijft “Unauthorized” na draadloos koppelen staan, open dan **Draadloze foutopsporing** op de doeltelefoon, vergeet de adb toolbox-koppeling en koppel opnieuw.

Je eigen telefoon: [koppel via de melding](local-connection.md#section-2).

Een andere telefoon of tablet: [koppel handmatig](remote-connection.md#section-2).

Blijft het apparaat ongeautoriseerd, dan kun je de ADB-sleutel in adb toolbox resetten. Andere apparaten die je eerder voor deze app hebt geautoriseerd, moet je daarna mogelijk opnieuw koppelen of toestemming geven om verbinding te maken.

#### De ADB-sleutel resetten

1. Tik in adb toolbox-instellingen op **ADB-sleutel resetten**.
2. Koppel opnieuw of sta de verbinding op de telefoon toe wanneer daarom wordt gevraagd.

<a id="faq-pairing-client-error"></a>

### Wat als adb toolbox de koppelclient niet kan starten?

Open op de doeltelefoon **Draadloze foutopsporing → Apparaat koppelen met koppelcode**. Laat het venster open.

1. Zet bij een andere telefoon beide telefoons op hetzelfde wifinetwerk.
2. Schakel op de doeltelefoon **Draadloze foutopsporing** uit en aan en tik op **Apparaat koppelen met koppelcode**.
3. Houd het venster open en probeer opnieuw met de actuele koppelpoort en code.

#### Geen koppelmelding op je eigen telefoon

1. Sta adb toolbox-meldingen toe in Android-instellingen.
2. Ga terug naar de verbindingsgids in de app en tik op **Verbinden**.

Je kunt ook **Universele methode** kiezen en [koppelgegevens handmatig invoeren](#faq-wireless-pairing-code).

Lukt het koppelen nog steeds niet, controleer dan op updates op de plek waar je de app hebt gedownload. Open de app daarna opnieuw en probeer het nog eens. Heb je de app via Google Play geïnstalleerd, kijk dan op de [Google Play-pagina van adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) of er een update is. [Android-handleiding voor draadloos koppelen](https://developer.android.com/tools/adb#wireless)

Je eigen telefoon: [koppel via de melding](local-connection.md#section-2).

Een andere telefoon of tablet: [koppel het andere apparaat handmatig](remote-connection.md#section-2).

Wordt de code direct geweigerd of blijft de app de koppelservice zoeken, volg dan de [stappen voor draadloze koppelproblemen](device-debugging-restrictions.md#wireless-pairing).

Heb je een computer, dan kun je op een ondersteunde telefoon met Android 5.0 of nieuwer ook [draadloze foutopsporing via USB inschakelen](open-wireless-debugging.md#prepare-phone). Zodra dat gelukt is, kun je vanuit adb toolbox verbinding maken zonder opnieuw te koppelen.

<a id="faq-adb-server"></a>

### Wat als de ADB-service niet start of niet reageert?

1. Open **Apparaten** in adb toolbox en tik op **Opnieuw starten** op de kaart **ADB-service**.
2. Wacht totdat de service **Actief** toont en verbind het apparaat.
3. Tik op het tandwiel naast het apparaat en kies **Dit apparaat selecteren**.
4. Wijzig de **ADB-servicepoort** in de instellingen alleen als de foutmelding aangeeft dat de poort al in gebruik is.

De **ADB-servicepoort** hoort bij de service op de telefoon waarop adb toolbox geopend is.

Voer voor een telefoon of tv de verbindingspoort in die dat apparaat toont.

<a id="faq-unstable-connection"></a>

### Wat kan ik doen als de ADB-verbinding steeds wegvalt?

#### Androids ingebouwde draadloze foutopsporing

1. Controleer of de telefoon nog op wifi zit en **Draadloze foutopsporing** aanstaat.
2. Controleer na het wisselen van wifinetwerk of het opnieuw inschakelen van draadloze foutopsporing het IP-adres en de verbindingspoort op het hoofdscherm van **Draadloze foutopsporing**. Vul de bijgewerkte gegevens in adb toolbox in.

**Als vaste poort 5555 al aanstaat.** Gebruik voor je eigen telefoon `127.0.0.1:5555`. Controleer voor een andere telefoon het nieuwe IP-adres na netwerkwisseling en behoud poort `5555`.

#### De verbinding valt weg bij vergrendelen of wanneer de app naar de achtergrond gaat

1. Tik in adb toolbox-instellingen op **Batterijoptimalisatie negeren** om achtergrondgebruik toe te staan.
2. Heeft je telefoon aparte instellingen voor apps op de achtergrond, geef adb toolbox daar dan ook toestemming om op de achtergrond te draaien. Maak daarna opnieuw verbinding.

Bij verbinding met je eigen telefoon en actieve TCP/IP 5555 kun je wifi uitzetten. Bekijk [een vaste poort op je eigen telefoon gebruiken](local-connection.md#tcpip-on-pairing).

Na een herstart van de telefoon moet je de vaste poort meestal opnieuw inschakelen. Heb je die via een computer ingeschakeld, volg dan de [stappen om foutopsporing opnieuw in te schakelen](open-wireless-debugging.md#after-restart). Heb je via een melding gekoppeld, volg dan de [stappen om opnieuw verbinding te maken met je eigen telefoon](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Wat als verbinden of een opdracht vastloopt?

#### De app blijft op “Verbinden” staan

1. Heb je met een code gekoppeld, controleer dan of **Draadloze foutopsporing** aanstaat en of het IP-adres en de verbindingspoort overeenkomen met het hoofdscherm. Gebruik je een vaste poort, controleer dan of die nog actief is. Na een herstart van de telefoon moet je die meestal opnieuw inschakelen.
2. Zet bij een andere telefoon beide telefoons op hetzelfde wifinetwerk en verbind opnieuw.

#### Het apparaat is verbonden, maar een opdracht geeft niets terug

1. Open **Terminal** en kies een sessie waarin geen andere opdracht draait.
2. Voer `pwd` in voor de huidige map.

Toont `pwd` een mappad, dan werkt de verbinding. Je oorspronkelijke opdracht kan nog draaien.

Geeft `pwd` geen resultaat, volg dan de [stappen om opnieuw verbinding te maken en de opdracht nogmaals uit te voeren](#faq-command-not-working).

Opdrachten die veel bestanden scannen of veel uitvoer produceren, kunnen even duren. Opdrachten voor bijvoorbeeld live logboeken blijven draaien totdat je ze handmatig stopt.

<a id="faq-multiple-devices"></a>

### Hoe kies ik tussen meerdere apparaten of emulators?

Gebruik op de pagina **Apparaten** de optie **Dit apparaat selecteren** bij de telefoon, tv of emulator die je wilt bedienen. Wacht op **Apparaat geselecteerd** en ga dan terug naar het hulpmiddel of de terminal om verder te gaan.

1. Open **Apparaten** in adb toolbox. Tik op **Apparatenlijst vernieuwen** als het apparaat ontbreekt.
2. Zoek het apparaat, tik rechts op het tandwiel en kies **Dit apparaat selecteren**.
3. Ga na **Apparaat geselecteerd** terug naar de terminal en voer je opdracht in.

Gebruik bij ADB in een computerterminal het serienummer om aan te geven welk apparaat de opdracht ontvangt.

[Voorbeelden van apparaatselectie](#r7-adb-设备选择命令) · [Android ADB-documentatie](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### ADB-opdrachten voor apparaatselectie

Wil je alleen TCP/IP 5555 inschakelen, open dan [Open Wireless Debugging](open-wireless-debugging.md), selecteer de telefoon en klik op **Enable wireless debugging**. De app bevat ADB. Hieronder staan voorbeelden voor handmatige apparaatselectie.

Voer deze opdrachten op je computer uit. Download zo nodig het pakket voor je computer via de [officiële Platform-Tools-downloadpagina](https://developer.android.com/tools/releases/platform-tools) en pak het uit.

Open een terminal in de uitgepakte map `platform-tools`.

Vervang in Windows PowerShell `adb` aan het begin door `.\adb`. Gebruik op macOS of Linux `./adb`. Laat de rest van de opdracht staan.

1. Voer de volgende opdracht in om je apparaatlijst te bekijken.

   ```sh
   adb devices
   ```

   Dit voorbeeld toont een telefoon, tv en emulator. Gebruik het serienummer op je eigen computer.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Zoek het apparaat en kopieer de ID uit de eerste kolom. In de tweede kolom staat `device` als het apparaat verbonden is. In dit voorbeeld:

   `R58N123ABCD` is een telefoon via USB.

   `192.168.1.50:5555` is een tv via wifi.

   `emulator-5554` is een Android-emulator op je computer.

   Gebruik de ID en poort uit je eigen apparaatlijst.

3. Hieronder staan voorbeelden voor een telefoon en een tv. Vervang in elk voorbeeld de ID na `-s` door de apparaat-ID die je zojuist hebt gekopieerd en voer dan de opdracht uit.

   Controleer de Android-versie van de telefoon

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Controleer de Android-versie van de tv

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Lees het versienummer dat de opdracht teruggeeft.

   Voorbeelduitvoer (niet invoeren):

   ```text
   14
   ```

   Hier betekent `14` Android 14 op het geselecteerde apparaat. Je apparaat kan een andere versie tonen.

`-s` selecteert een apparaat voor één opdracht. Voeg `-s DEVICE_ID` aan elke volgende opdracht toe.

Toont de lijst `unauthorized`, dan heeft het apparaat nog geen toestemming gegeven. Zie [hoe je het apparaat autoriseert](#faq-unauthorized-device).

Toont de lijst `offline`, dan werkt de verbinding niet goed. Volg de [stappen om verbindingsproblemen op te lossen](#faq-connection-troubleshooting) en maak opnieuw verbinding.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problemen met apps en hulpmiddelen

<a id="faq-app-not-working"></a>

### Waarom opent of werkt adb toolbox niet?

#### De app opent niet of crasht steeds

1. Controleer op updates op de plek waar je de app hebt gedownload. Heb je de app via Google Play geïnstalleerd, open dan de [Google Play-pagina van adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Open de app opnieuw.

Helpt bijwerken niet, probeer dan opnieuw te installeren. Verwijderen kan appgegevens wissen. Bewaar eerst benodigde bestanden en instellingen en controleer of de app nog bij dezelfde bron beschikbaar is.

#### De app opent, maar een hulpmiddel werkt niet

1. Open **Apparaten** en controleer of het doelapparaat **Verbonden** toont.
2. Is het apparaat niet verbonden, controleer dan de instellingen voor foutopsporing, het IP-adres en de poort aan de hand van de [voorbereiding voor het verbinden](#faq-connection-setup).
3. Tik op het tandwiel naast het apparaat en kies **Dit apparaat selecteren**.
4. Geeft slechts één hulpmiddel een foutmelding, volg dan de [stappen om dat probleem op te lossen](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Waarom openen de hulpmiddelen niet terwijl het apparaat “Verbonden” toont?

Open op de pagina **Apparaten** het tandwielmenu naast de verbonden telefoon of tv en kies **Dit apparaat selecteren**. Open het hulpmiddel zodra je **Apparaat geselecteerd** ziet. Lukt dat nog steeds niet, maak dan opnieuw verbinding en probeer het nog eens.

1. Tik in **Apparaten** op het tandwiel naast het apparaat en kies **Verbinding verbreken**.
2. Verbind het apparaat opnieuw en kies **Dit apparaat selecteren** via het tandwielmenu.
3. Open het hulpmiddel opnieuw.

Werken opdrachten in de terminal wel, maar kun je één hulpmiddel niet openen? Volg dan de [stappen voor een hulpmiddel dat een foutmelding geeft](#faq-tool-errors).

Sommige hulpmiddelen vereisen apparaatinfo of systeemfuncties. Een werkende verbinding geeft geen toestemming voor elke actie.

Krijg je een foutmelding over ADB-machtigingen, zoek dan de bijbehorende stappen op in de [handleiding voor machtigingen bij foutopsporing](device-debugging-restrictions.md#adb-permissions). Sommige handelingen blijven door het systeem beperkt.

<a id="faq-tool-errors"></a>

### Wat moet ik doen als een hulpmiddel een fout toont?

1. Zoek het doelapparaat in **Apparaten** en controleer of het **Verbonden** toont.
2. Tik rechts op het tandwiel en kies **Dit apparaat selecteren**.
3. Open het hulpmiddel opnieuw en herhaal de actie. Kopieer de volledige fout of maak een screenshot.
4. Gebeurt het opnieuw, noteer dan het telefoonmodel, de Android-versie, de app-versie en wat je vlak vóór de fout aantikte. Voeg de volledige foutmelding toe aan je melding.
5. Bedek koppelcodes en andere privégegevens voordat je een screenshot deelt.
6. Verstuur de melding via **Functie-ideeën · Feedback** in de app of mail naar `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Waarom opent de app steeds Androids App-info?

Controleer op updates op de plek waar je de app hebt gedownload en open de app daarna opnieuw. Heb je de app via Google Play geïnstalleerd, kijk dan op de [Google Play-pagina van adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) of er een update is.

#### App-info opent bij het openen van bestanden of opslaan van screenshots

1. Ga op je telefoon naar **Instellingen → Apps**, zoek adb toolbox en controleer bestandsmachtigingen.
2. Zoek op Android 11 of nieuwer naar **Toegang tot alle bestanden** en sta dit toe voor adb toolbox. Sta op oudere Android-versies opslagtoegang toe.
3. Ga terug naar adb toolbox en probeer het bestand opnieuw te openen of het screenshot op te slaan.

Opent **App-info** elke keer dat je de app start, zonder uitleg over welke machtiging nodig is? Beschrijf dan via de feedbackoptie in de app wat je deed voordat dit scherm verscheen.

<a id="faq-libfs-error"></a>

### Wat als `lib/arm/libfs.so` niet toegankelijk of niet gevonden is?

Lees de volledige foutmelding waarin `lib/arm/libfs.so` wordt genoemd. Kijk of de fout verscheen bij het openen van de app of na het uitvoeren van een opdracht: een apponderdeel dat niet kan worden geladen vraagt om een andere aanpak dan een bestand dat een opdracht niet kan vinden.

1. Controleer op updates op de plek waar je de app hebt gedownload. Heb je de app via Google Play geïnstalleerd, open dan de [Google Play-pagina van adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Open de app na het bijwerken opnieuw en probeer het nog eens.
2. Kwam dit uit een eigen opdracht, controleer dan of die naar een pad uit een oudere app-versie verwijst en of het bestand daar nog bestaat.
3. Blijft dezelfde fout optreden, stuur dan de volledige foutmelding, de app-versie en de stappen die eraan voorafgingen via de feedbackoptie in de app.

<a id="faq-storage-permission"></a>

### Waarom heeft adb toolbox bestandstoegang op mijn telefoon nodig?

adb toolbox heeft toegang tot de opslag op je telefoon nodig om lokale bestanden te bekijken, bestanden van een ander apparaat op je telefoon op te slaan of screenshots te bewaren.

Op Android 11 en nieuwer vraagt Android **Toegang tot alle bestanden**. Sta op oudere versies desgevraagd opslagtoegang toe.

Deze machtiging geldt voor de telefoon waarop adb toolbox draait. Op een andere telefoon hangt bestandstoegang af van diens systeemmachtigingen. Privémappen van andere apps blijven beschermd. [Android-machtigingen voor gedeelde opslag](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Waarom staat adb toolbox op mijn telefoon?

1. Open **Instellingen → Apps**, zoek adb toolbox en open **App-info**.
2. Zoek de installatiebron of **App-details**. Open een eventuele winkelkoppeling en controleer appnaam en ontwikkelaar.

De app kan ook zijn geïnstalleerd toen je gegevens van een andere telefoon overzette of een back-up terugzette. Aan de appnaam alleen kun je niet zien wie de app heeft geïnstalleerd. Heb je de app niet meer nodig, dan kun je die via de Android-instellingen verwijderen.

<a id="faq-group-commands-and-permissions"></a>

## Opdrachten en machtigingen

<a id="faq-command-not-working"></a>

### Het apparaat is verbonden. Waarom werken ADB-opdrachten niet?

#### Controleer eerst de verbinding

1. Open **Apparaten** in adb toolbox en controleer of het doelapparaat **Verbonden** toont.
2. Tik op het tandwiel naast het apparaat en kies **Dit apparaat selecteren**.
3. Open **Terminal**. Tik onder **Apparaatlijst** op de apparaatnaam of wissel naar het bestaande tabblad. Ontbreekt de lijst, tik dan op het huispictogram. Voer `pwd` uit.

Toont `pwd` een mappad, dan reageert de terminal. Controleer spelling, pad en machtigingen in je oorspronkelijke opdracht.

#### Als de opdracht niets teruggeeft

1. Ga terug naar **Apparaten**, tik op het tandwiel en kies **Verbinding verbreken**.
2. Open het tandwielmenu opnieuw, kies **Dit apparaat selecteren** en wacht op **Apparaat geselecteerd**.
3. Ga terug naar de apparaatterminal en voer `pwd` opnieuw in.

Zie bij een fout over ADB-machtigingen de [uitleg over machtigingen voor foutopsporing op je apparaat](device-debugging-restrictions.md#adb-permissions). Meldt de fout dat een bestand niet bestaat, controleer dan eerst of het op het verbonden apparaat staat en of het pad klopt.

<a id="faq-command-errors"></a>

### Waarom mislukte een opdracht of gaf die een verkeerd resultaat?

1. Controleer het geselecteerde apparaat in **Apparaten**. Je eigen telefoon en andere apparaten kunnen andere bestanden, Android-versies en machtigingen hebben.
2. Kan de opdracht een bestand niet vinden, controleer dan eerst of het op het verbonden apparaat staat. Controleer daarna of de bestandsnaam en het volledige pad kloppen.
3. Controleer bij machtigingsfouten of de opdracht privébestanden van een andere app wil lezen of een beschermde instelling wijzigt.

Gebruik het volledige bestandspad op dat apparaat, zoals `"/sdcard/Download/My File.txt"`. Vervang het door je echte pad. Zet bij spaties het hele pad tussen aanhalingstekens.

Sommige opdrachten werken alleen op bepaalde Android-versies of modellen. Controleer vóór uitvoering wat een opdracht doet als die bestanden kan verwijderen of systeeminstellingen wijzigt.

<a id="faq-permission-denied"></a>

### Wat doe ik bij `Permission denied`?

`Permission denied` betekent dat Android de handeling op het verbonden apparaat heeft geblokkeerd. Kijk wat de opdracht probeert te doen: privébestanden van een andere app lezen, een script uitvoeren of een systeeminstelling wijzigen. Volg hieronder de stappen voor die situatie.

#### Privébestanden van een andere app lezen

1. Android beschermt deze bestanden. Open de oorspronkelijke app op het apparaat met de bestanden en zoek **Exporteren** of **Delen**.
2. Bewaar de bestanden zo mogelijk in een gewone map zoals **Downloads** en ga terug naar adb toolbox.

**Een script uitvoeren.** Android staat directe uitvoering vanaf gedeelde opslag (`/sdcard`) niet toe. Bekijk [scripts uitvoeren vanuit de tijdelijke ADB-map](#faq-sdcard-execute-permission).

**Systeeminstellingen wijzigen.** Sommige acties zijn alleen voor Android zelf of apps met specifieke machtigingen beschikbaar.

Heeft de fout te maken met een extra ADB-instelling op je telefoon, controleer dan de [instellingen voor foutopsporing voor je model](device-debugging-restrictions.md#adb-permissions). Ook na het aanpassen van die instellingen blijft de toegang tot privébestanden van andere apps en beschermde systeemfuncties beperkt.

<a id="faq-stdin-error"></a>

### Waarom meldt `sh: <stdin>` dat een bestand ontbreekt of niet kan worden geopend?

1. Controleer de spelling van opdracht en bestandsnaam.
2. Controleer of het bestand op het verbonden apparaat staat.
3. Werkt alleen de naam niet, gebruik dan het volledige pad, bijvoorbeeld `/sdcard/Download/filename`. Vervang dat door de echte locatie.
4. Bestaat het bestand maar is het niet toegankelijk, controleer dan of de opdracht het mag lezen.

`<stdin>` staat voor de standaardinvoer van de shell; hier gaat het om invoer via de terminal. Lees de rest van de foutmelding om te zien of het bestand ontbreekt of dat je geen toestemming hebt om het te lezen.

<a id="faq-sdcard-execute-permission"></a>

### Waarom kan ik een script in `/sdcard` niet uitvoerbaar maken?

`/sdcard` is de gedeelde opslag van de telefoon. Android blokkeert directe uitvoering van scripts en programma’s vanaf deze locatie. `chmod +x` heft die beperking niet op.

#### Een vertrouwd shellscript uitvoeren

1. Open in adb toolbox de terminal voor het apparaat met het script. Dit voorbeeld gebruikt `example.sh` in de map **Downloads** van dat apparaat.
2. Voer `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` in om het script naar de tijdelijke ADB-map te kopiëren. Gebruik het echte scriptpad. Bestaat de doelnaam al, kies dan een andere voordat je opnieuw probeert.
3. Voer na kopiëren `sh "/data/local/tmp/example.sh"` in. Heb je de doelnaam gewijzigd, gebruik die dan ook hier.

Mislukt kopiëren door machtigingen, controleer dan of het script leesbaar is en ADB naar de tijdelijke map mag schrijven. Start het script maar meldt het daarna een machtigingsfout, controleer dan welke opdracht Android blokkeerde.

<a id="faq-slow-commands"></a>

### Waarom zijn mijn opdrachten traag?

1. Voer in **Terminal** `pwd` in een verder vrije sessie in. Dit toont de huidige map.
2. Is `pwd` ook traag, verbreek en herstel dan de verbinding. Controleer bij een andere telefoon of tv ook of beide apparaten een stabiele wifiverbinding hebben.
3. Is één opdracht traag, controleer dan of die veel bestanden scant of veel uitvoer produceert.

Live logopdrachten blijven draaien totdat je ze stopt.

<a id="faq-group-data-recovery"></a>

## Gegevensherstel

<a id="faq-deleted-files"></a>

### Kan ik verwijderde bestanden herstellen?

adb toolbox kan verwijderde bestanden niet herstellen. **Van apparaat ophalen** (Pull) kopieert alleen bestanden die het apparaat nog kan lezen.

Controleer eerst de prullenbak en back-ups. Vraag de telefoonfabrikant waar je back-ups vindt als je dit niet weet.

#### Foto’s en video’s

1. Open **Recent verwijderd** of **Prullenbak** in je galerijapp. Ga in Google Foto’s naar **Collecties → Prullenbak**.
2. Selecteer de gewenste foto’s of video’s en tik op **Herstellen**. [Foto’s herstellen in Google Foto’s](https://support.google.com/photos/answer/9343482)

#### Documenten en downloads

1. Open de app waarmee je het bestand verwijderde en zoek de prullenbak. Open in Files by Google het menu linksboven en tik op **Prullenbak**.
2. Selecteer het bestand en tik op **Herstellen**. Bestanden die je via een terminal verwijdert, komen meestal niet in de prullenbak van de app terecht. [Bestanden herstellen in Files by Google](https://support.google.com/files/answer/10607740)

Kun je het bestand niet in de prullenbak vinden, zoek dan een kopie in een cloudback-up, op een computer of op een geheugenkaart.

Een fabrieksreset wist de huidige telefoongegevens en brengt verwijderde bestanden niet terug.

<a id="faq-sms-and-chat-recovery"></a>

### Kan ik sms- of chatberichten herstellen?

adb toolbox kan verwijderde sms- of chatberichten niet herstellen. Zoek back-ups van Android of de app waarin de berichten stonden.

#### Sms-berichten

1. Vraag de fabrikant waar sms-back-ups voor je model staan en hoe je die herstelt.
2. Heb je Google Back-up gebruikt, zoek dan in de Android-instellingen naar **Back-up** en controleer of sms en mms in de back-up staan.
3. Controleer vóór herstel de inhoud en herstelprocedure van de back-up. [Android-gegevens back-uppen en herstellen](https://support.google.com/android/answer/2819582)

Is voor het herstellen van de back-up een reset nodig, houd er dan rekening mee dat die lokale gegevens wist. Controleer eerst wat er in de back-up staat voordat je besluit te resetten. Reset je telefoon niet alleen om te proberen of je berichten kunt terughalen.

#### Chatberichten

1. Zoek in de oorspronkelijke berichtenapp **Back-up**, **Overdragen** of officiële herstelinstructies.
2. Controleer het gebruikte back-upaccount en wanneer de back-up is gemaakt.
3. Controleer of herstel de huidige berichten vervangt. Bewaar eerst recente berichten die je nodig hebt.

<a id="faq-group-features-and-learning"></a>

## De hulpmiddelen gebruiken

<a id="faq-capabilities"></a>

### Wat kan ik doen met adb toolbox?

Nadat je verbinding hebt gemaakt met een telefoon, tablet of tv en die hebt geselecteerd, kun je opdrachten uitvoeren, logboeken bekijken, apps beheren en bestanden overzetten. Je kunt ook screenshots maken, een tv bedienen, tekst invoeren of de status van de CPU, het geheugen en de batterij bekijken.

Beschikbare hulpmiddelen hangen af van model, Android-versie en toegekende machtigingen.

<a id="faq-photos-and-videos"></a>

### Kan ik foto’s en video’s op een ander apparaat bekijken?

Je kunt video’s direct in je browser afspelen zonder ze eerst te downloaden.

1. Maak op de pagina **Apparaten** verbinding met het apparaat waarop de foto’s of video’s staan en kies **Dit apparaat selecteren**.
2. Open **Apparaatbestanden** en ga naar de map met de foto’s of video’s. De lijst toont miniaturen van afbeeldingen en video’s.
3. Tik op de bestandsnaam van een afbeelding om een voorbeeld te openen. Tik voor een video op de bestandsnaam en daarna op de afspeelknop in de browser.

Speelt een video niet af, controleer dan of je browser het videoformaat ondersteunt. Gebruik **Van apparaat ophalen** om een afbeelding of video op je telefoon te bewaren.

#### Een afbeelding of video op je telefoon bewaren

1. Ga naar **Instellingen → Lokale bestanden → Standaard pull-map**. Open de doelmap en tik op **Instellen als standaard pull-map**.
2. Ga terug naar **Apparaatbestanden**, zoek het bestand, tik op de drie puntjes en kies **Van apparaat ophalen**.
3. Zodra de app bevestigt dat het bestand is opgeslagen, open je de gekozen map in de bestandsbeheerder van je telefoon.

<a id="faq-scheduled-screenshots"></a>

### Kan ik screenshots met vertraging of op vaste intervallen maken?

Ja. Selecteer eerst het apparaat en open **Schermafbeelding**. Kies **Vertraagde screenshot** om één screenshot na een vertraging te maken, of **Herhaalde screenshot** voor screenshots met een vast interval. De afbeeldingen worden opgeslagen in de ingestelde map voor screenshots.

#### Vertraagde screenshot

1. Kies bij Instellingen een **Opslagmap voor screenshots**.
2. Selecteer het doelapparaat en open **Schermafbeelding**. Kies in het menu **Vertraagde screenshot**. Tik op **Toestaan** als Android bestandstoegang vraagt.
3. Voer een vertraging van 1 tot 60 seconden in en tik rechtsboven op het vinkje om de timer te starten. Bekijk na afloop de gekozen map.
4. Bij je eigen telefoon kun je naar de vast te leggen app wisselen. Laat het screenshot-hulpmiddel open.

#### Herhaalde screenshot

1. Tik in het **Schermafbeelding**-menu op **Herhaalde screenshot**. Voer een interval van 1 tot 60 seconden in en tik rechtsboven op het vinkje. Elk beeld wordt in de screenshotmap opgeslagen.
2. Houd het apparaat verbonden. Tik na afloop rechtsonder op het stoppictogram van het screenshot-hulpmiddel.

Vraagt het hulpmiddel je eerst om een map te kiezen, doe dat dan en tik daarna opnieuw op **Vertraagde screenshot** of **Herhaalde screenshot**. Houd het apparaat verbonden en wissel tijdens het aftellen niet van geselecteerd apparaat. Het aftellen gaat door als je naar een andere pagina gaat. Tik op het stoppictogram of sluit het screenshot-hulpmiddel om het aftellen te stoppen.

<a id="faq-shell-profiles"></a>

### Hoe gebruik ik opdrachtgeschiedenis en shellprofielen?

#### Een opdracht opnieuw uitvoeren

1. Tik in de werkbalk van **Terminal** op de klok voor de opdrachtgeschiedenis.
2. Tik op een opdracht om die in het invoerveld te zetten. Die wordt pas na verzenden uitgevoerd.
3. Controleer vóór uitvoering het geselecteerde apparaat en de paden en argumenten.

#### Een opgeslagen profiel gebruiken

1. Bewaar in **Instellingen → Omgevingsvariabelen** variabelen, opdrachtaliassen of `PATH`. `PATH` vertelt de shell in welke mappen opdrachten gezocht worden.
2. Ga terug naar de terminal, vouw de werkbalk uit en tik op het terminalvormige profielpictogram voor **Omgevingsvariabelen toepassen**.
3. Kies het lokale of externe profiel. Wacht op de bevestiging dat het profiel is toegepast en voer daarna je opdracht in.

Controleer na het wisselen van apparaat of de bestandspaden in je opdracht op dat apparaat bestaan.

<a id="faq-apk-backup-and-installation"></a>

### Hoe sla ik een APK op of installeer ik die?

Open appdetails en tik op **Deze app ophalen** om installatiebestanden te kopiëren. Open een losse APK in de bestandsbeheerder van je telefoon om die te installeren.

Tik je op een APK in adb toolbox, dan verschijnt een melding en het bestandsactiemenu. [Google Play-beleid voor installatiemachtigingen](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Een app-installatiebestand bewaren

1. Selecteer in **Apparaten** het apparaat met de app. Open **Apps** en daarna de appdetails.
2. Tik op **Deze app ophalen**. Sta desgevraagd bestandstoegang toe. Kies een opslagmap als die nog niet ingesteld is.
3. Zodra de app bevestigt dat het bestand is opgeslagen, open je het getoonde pad in de bestandsbeheerder van je telefoon.

Een installatiebestand bevat de bestanden om de app te installeren. Chats, accounts en instellingen vereisen een aparte back-up via de oorspronkelijke app of Android. [Android-gegevens back-uppen en herstellen](https://support.google.com/android/answer/2819582)

Sommige apps gebruiken meerdere APK’s. Eén bestand bewaren kan een onvolledige installer opleveren. Installeer vanuit de oorspronkelijke winkel of vraag de uitgever een volledige installer voor je apparaat. [Over Android App Bundles](https://developer.android.com/guide/app-bundle/)

#### Een losse APK installeren

1. Controleer of je de bron vertrouwt. Open de APK in Androids bestandsbeheerder op het apparaat waarop je wilt installeren.
2. Volg de stappen in het Android-installatieprogramma om de installatie af te ronden. Staat de app op Google Play, dan kun je die ook daar installeren.

<a id="faq-battery-simulation"></a>

### Wat kan ik met batterijsimulatie?

Batterijsimulatie wijzigt tijdelijk het door Android gerapporteerde niveau of de laadstatus. Stel bijvoorbeeld een laag niveau in om een waarschuwing te testen. De echte lading verandert niet en opladen start of stopt hierdoor niet.

1. Selecteer het apparaat, open **Batterij** en tik op **Batterijsimulatie starten**.
2. Stel een gesimuleerd niveau of laadstatus in en bekijk hoe Android reageert.
3. Tik na afloop op **Terugzetten naar werkelijke batterijstatus**. De batterijpagina toont weer het actuele niveau en de laadstatus.

<a id="faq-learn-adb"></a>

### Waar vind ik meer informatie over ADB?

Begin met de [officiële Android ADB-gids](https://developer.android.com/tools/adb).

Die beschrijft wifiverbindingen, apparaten weergeven en selecteren en shellopdrachten uitvoeren.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privacy en beveiliging

<a id="faq-suspicious-device"></a>

### Wat moet ik doen als ik vermoed dat mijn telefoon is gehackt, malware bevat of ongewenst wordt gevolgd?

1. Neem contact op met de telefoonfabrikant. Vermeld het telefoonmodel en beschrijf wat je hebt opgemerkt, zodat de fabrikant je kan helpen het apparaat te controleren.
2. Heeft je telefoon Google Play, tik dan op je profielfoto, ga naar **Play Protect → Instellingen** en schakel appscanning in. [Android-beveiligingshulp](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Controleer beveiligingsupdates in Android-instellingen.
4. Gebruik bij onbekende aanmeldingen een ander vertrouwd apparaat om beveiligingsactiviteit en aangemelde apparaten voor het account te controleren. Bekijk voor Google-accounts de beveiligingsinstellingen.

Kun je niet inloggen, volg dan de officiële stappen voor accountherstel van de aanbieder. [Een Google-account beveiligen](https://support.google.com/accounts/answer/6294825)

Moet je de fabrieksinstellingen herstellen, sla dan eerst belangrijke gegevens op. Controleer of je de back-up kunt openen en kunt inloggen op het account dat al op de telefoon staat.

Een fabrieksreset wist lokale gegevens. [Vóór een fabrieksreset](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Kan adb toolbox mijn telefoon ontgrendelen als ik pincode, patroon of wachtwoord vergeten ben?

adb toolbox kan een pincode, patroon of wachtwoord voor schermvergrendeling niet achterhalen of omzeilen. Android controleert die ook wanneer je **Ontgrendel scherm** in de app gebruikt.

Vraag de fabrikant naar officiële stappen voor je model. [Android-hulp voor schermvergrendeling](https://support.google.com/android/answer/7663172)

Adviseert de fabrikant een reset, controleer dan eerst onderstaande punten. Een reset wist lokale gegevens en kan verificatie van het bestaande account vereisen.

#### Voordat je reset

1. Controleer of je een back-up hebt. Om sommige back-ups te herstellen, heb je de oorspronkelijke pincode, het patroon of het wachtwoord voor schermvergrendeling nodig.
2. Controleer op een ander apparaat of je kunt inloggen op het account dat al op de telefoon staat.
3. Heb je recent je Google-wachtwoord gewijzigd, dan adviseert Google 24 uur te wachten vóór een telefoonreset.
4. Controleer eerst je back-up en je account. Beslis daarna of je de stappen van de fabrikant wilt volgen om de telefoon te resetten. [Vóór een fabrieksreset](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Welke gegevens verzamelt adb toolbox?

De app registreert gebruiksinformatie, zoals paginabezoeken. Ook verzamelt de app meldingen over crashes en vastlopers om ons te helpen problemen op te sporen.

Deze diensten kunnen IP-adres, apparaatmodel, Android-versie en app-versie verwerken. Het IP-adres kan voor een globale locatie-inschatting worden gebruikt.

Stuur je feedback, dan bevat het rapport je invoer en bijgevoegde bestanden.

In het [privacybeleid](https://nextaix.com/droidkit/privacy) lees je welke gegevens advertentiediensten en andere externe diensten verwerken, waarvoor ze die gebruiken en hoe je contact met ons kunt opnemen.

<a id="faq-tracking-components"></a>

### Waarom markeerde een scanner trackingcomponenten?

Scanners classificeren advertentie-, analyse- en diagnosecomponenten soms als trackers.

**Advertentiecomponenten** laden en tonen advertenties.

**Analyse** laat zien hoe mensen pagina’s en functies gebruiken.

**Diagnostiek** helpt crashes, vastlopers en niet-reagerende schermen onderzoeken.

Meer over de gegevens die deze diensten verwerken vind je in het [privacybeleid van adb toolbox](https://nextaix.com/droidkit/privacy) en de [Firebase-documentatie over crashes en ANR](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### Is adb toolbox malware?

adb toolbox is een foutopsporingshulpmiddel voor Android-apparaten die je mag beheren. Twijfel je over de geïnstalleerde kopie, controleer dan de herkomst.

1. Open **Instellingen → Apps**, zoek adb toolbox en open **App-info**. Zoek installatiebron of **App-details**.
2. Vergelijk de ontwikkelaar en de appgegevens met de [officiële Google Play-pagina van adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### Kan adb toolbox de telefoon van iemand anders monitoren?

De app heeft geen functie om iemand ongemerkt te volgen. Vraag eerst toestemming aan de eigenaar voordat je verbinding maakt met diens telefoon. Schakel daarna op die telefoon foutopsporing in en geef toestemming voor de verbinding.

<a id="faq-unauthorized-access"></a>

### Kan adb toolbox inbreken op het apparaat van iemand anders?

adb toolbox kan de schermvergrendeling of accountverificatie van anderen niet omzeilen. Je moet op de telefoon toestemming voor foutopsporing geven voordat je verbinding kunt maken. Ben je de toegangscode van je eigen telefoon vergeten, vraag dan de fabrikant om hulp.
