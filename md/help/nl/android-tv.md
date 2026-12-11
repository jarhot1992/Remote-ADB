<a id="tutorial-android-tv"></a>

# Verbinding maken met een Android TV

Maak verbinding met een Android TV of tv-box die ADB via het netwerk ondersteunt. Schakel foutopsporing in, voer op je telefoon de koppelcode of het adres en de poort van de tv in en open daarna TV-afstandsbediening.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Voordat je begint](#preparation-title)
- [Foutopsporing op de tv inschakelen](#section-1)
- [Een tv met code koppelen](#section-2)
- [Een tv via IP-adres en poort verbinden](#section-3)
- [De verbinding controleren](#connection-check)

Met adb toolbox kun je een Android TV of streamingbox bedienen die ADB via het netwerk ondersteunt. Toont de tv een koppelcode, gebruik die dan om vanaf je telefoon te koppelen. Ondersteunt de fabrikant rechtstreeks verbinden met een adres en poort, vul die gegevens dan in adb toolbox in. Maak verbinding, selecteer de tv en open **TV-afstandsbediening**. Druk op een richtingstoets: de selectie op de tv hoort dan te bewegen.

<a id="preparation-title"></a>

## Voordat je begint

- Zet telefoon en tv op hetzelfde wifinetwerk en houd de tv-afstandsbediening bij de hand.
- De standaard zescijferige koppelmethode op Android TV vereist Android 13 of nieuwer. Biedt de tv **Apparaat koppelen met koppelcode**, volg dan de [tv-koppelstappen](#section-2). Zie [Androids gids voor draadloze foutopsporing](https://developer.android.com/tools/adb#wireless).
- Is ADB via het netwerk al ingeschakeld en heeft je tv alleen een IP-adres en poort nodig om verbinding te maken, volg dan [Verbinding maken met een adres en poort](#section-3).
- Heeft je tv alleen een schakelaar voor **USB-foutopsporing**, raadpleeg dan de uitleg van de fabrikant om te controleren of dit model ADB via het netwerk ondersteunt.
- Na verbinden kun je [de tv-verbinding in Terminal controleren](#connection-check).
- Meldt je TCL-tv na een herstart dat het adres en de poort niet beschikbaar zijn, bekijk dan [je TCL-tv opnieuw verbinden](#tcl-google-tv-debug-port-unavailable).
- Toont je Fire TV poort 5555, maar lukt het niet om verbinding te maken? [Controleer dan of die op Fire OS of Vega OS draait](#fire-tv-vega-os).

Het scherm met instellingen kan er per Android-versie anders uitzien. Gebruik het IP-adres, de poorten en de koppelcode die worden weergegeven op het apparaat waarmee je verbinding wilt maken.

<a id="section-1"></a>

## Foutopsporing op de tv inschakelen

1. Open met de afstandsbediening de tv-instellingen en ga naar **Apparaatvoorkeuren → Over**.

   ![Open Over (About) om het buildnummer te vinden.](../assets/tutorials/t101.webp)

   Open Over (About) om het buildnummer te vinden.

2. Selecteer **Android TV OS-build** en druk herhaaldelijk op de bevestigingsknop van de afstandsbediening totdat Ontwikkelaarsopties is ingeschakeld.

   ![Selecteer Android TV OS-build (Android TV OS build) en druk meerdere keren op de bevestigingsknop van de afstandsbediening.](../assets/tutorials/t102.webp)

   Selecteer Android TV OS-build (Android TV OS build) en druk meerdere keren op de bevestigingsknop van de afstandsbediening.

3. Ga terug naar **Apparaatvoorkeuren** en open **Ontwikkelaarsopties**.

   ![Open Ontwikkelaarsopties (Developer options).](../assets/tutorials/t103.webp)

   Open Ontwikkelaarsopties (Developer options).

4. Zet **USB-foutopsporing** of de **ADB-foutopsporing** van je tv aan.

   ![Zoek USB-foutopsporing (USB debugging) of ADB-foutopsporing (ADB debugging) in Ontwikkelaarsopties.](../assets/tutorials/t104.webp)

   Zoek USB-foutopsporing (USB debugging) of ADB-foutopsporing (ADB debugging) in Ontwikkelaarsopties.

5. Heeft de tv **Draadloze foutopsporing**, open die dan en zet die aan.

   ![Kies Enabled (ingeschakeld) om draadloze foutopsporing aan te zetten.](../assets/tutorials/t105.webp)

   Kies Enabled (ingeschakeld) om draadloze foutopsporing aan te zetten.


<a id="sony-bravia-developer-options"></a>

### Ontwikkelaarsopties is niet te vinden na zeven keer op het buildnummer drukken op een Sony BRAVIA

Deze stappen gelden voor de zakelijke schermen Sony BRAVIA BZ40P, BZ35P en BZ30P.

1. Druk op **Options** op de afstandsbediening. Ga naar **Instellingen → Over** en markeer **Android TV OS-build**.
2. Druk tien keer op bevestigen, ga naar **Instellingen → Systeem → Ontwikkelaarsopties** en schakel draadloze foutopsporing in.

- [Handleiding voor zakelijke Sony BRAVIA-schermen](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### De computer vindt SHIELD TV niet ondanks USB-foutopsporing

Heeft je SHIELD TV twee USB-A-poorten en geen Micro-USB-poort voor foutopsporing, volg dan deze stappen om die op een computer aan te sluiten.

1. Zet **Ontwikkelaarsopties → USB-foutopsporing** aan. Volg daarna NVIDIA’s instructies en verbind de computer met de USB-poort die het verst van HDMI zit.
2. Zet de poort na foutopsporing terug naar de standaard USB-modus voordat je een USB-stick, toetsenbord of accessoire aansluit.

- [NVIDIA SHIELD TV-gids voor MTP- en ADB-poorten](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL toont IP-adres en poort maar geen koppelcodeoptie

Dit kan voorkomen op TCL 85Q9M Pro en 75Q9L Pro met V8-0015T11-LF1V487.

1. Open **Instellingen → Over** op de tv en controleer model en firmwareversie.
2. Zie je na het inschakelen van ADB alleen een IP-adres en poort, zonder de optie **Apparaat koppelen met koppelcode**? Geef dan het model en de firmwareversie van je tv door aan de klantenservice van TCL en vraag hoe je op deze tv toestemming voor de verbinding geeft.


<a id="insignia-f30-developer-options-sign-in"></a>

### Ontwikkelaarsopties is niet te vinden na zeven keer op de tv-naam drukken op een Insignia F30

Draait je Insignia F30 op Fire OS en ben je niet bij Amazon aangemeld, meld je dan eerst aan.

1. Meld je op de tv aan bij je Amazon-account.
2. Ga naar **Instellingen → My Fire TV → Over**. Markeer de tv-naam en druk zeven keer op bevestigen. Ga één scherm terug en zoek **Ontwikkelaarsopties**.

- [Uitleg van Home Assistant voor het instellen van Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Amazon-gids voor Fire TV ADB-configuratie](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV heeft ontwikkelaarsopties, maar ADB verbindt niet

Dit geldt voor Fire TV-modellen met Vega OS, zoals Fire TV Stick 4K Select (2025).

1. Controleer het systeem onder **Instellingen → My Fire TV → Over** of zoek je model in Amazons apparaatlijst.
2. Gebruik bij Vega OS Amazons VDA-instructies. Poort 5555 kan verschijnen terwijl de ADB-stappen in deze gids niet van toepassing zijn.

- [Amazon Fire TV-modellen en besturingssystemen](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Amazon-gids voor Vega OS-foutopsporing](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### De computer vindt een Fire TV-smart-tv niet via USB

Amazons ADB-instructies voor tv’s met ingebouwd Fire OS gebruiken wifi.

1. Zet op de tv **ADB-foutopsporing** aan in **Ontwikkelaarsopties**.
2. Verbind de tv en het apparaat waarop adb toolbox draait met hetzelfde vertrouwde wifinetwerk. [Maak daarna verbinding met het adres en de poort van de tv](#section-3).

- [Amazon-gids voor foutopsporing op Fire TV-smart-tv’s](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Een USB-stick of toetsenbord werkt niet meer na inschakelen van USB-foutopsporing

Dit geldt voor Fire OS-apparaten met een aparte schakelaar **USB-foutopsporing**.

1. Zet na het debuggen **USB-foutopsporing** uit in **Ontwikkelaarsopties** op je Fire TV.
2. Sluit de USB-stick of het toetsenbord opnieuw aan en controleer de werking.

- [Amazon-gids voor Fire TV USB-foutopsporing](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Een tv met code koppelen

1. Noteer het IP-adres en de verbindingspoort op het hoofdscherm van **Draadloze foutopsporing** op de tv.

   ![Voer het IP-adres van het hoofdscherm bij het adresveld in en de poort bij Verbindingspoort.](../assets/tutorials/t106.webp)

   Voer het IP-adres van het hoofdscherm bij het adresveld in en de poort bij Verbindingspoort.

2. Open het koppelvenster op de tv, noteer koppelpoort en code en laat het venster open.

3. Open adb toolbox op je telefoon. Kies in **Apparaten** **Nieuw apparaat toevoegen → Externe verbinding → Universele methode → Doorgaan**.

4. Zet **Koppelcode** aan en **TCP/IP 5555 inschakelen (aanbevolen)** uit.

5. Voer op je telefoon het IP-adres en de **Verbindingspoort** in die op het hoofdscherm van **Draadloze foutopsporing** op de tv staan. Vul de **Koppelpoort** en de zescijferige **Koppelcode** uit het koppelvenster op de tv in.

   ![Vul Koppelpoort en Koppelcode in met de getallen uit het tv-koppelvenster.](../assets/tutorials/t107.webp)

   Vul Koppelpoort en Koppelcode in met de getallen uit het tv-koppelvenster.

6. Tik op je telefoon op **Koppelen** en wacht op **Apparaat gekoppeld. U kunt nu verbinden.**

7. Tik op **Verbinden**. Is de tv gekoppeld maar lukt het niet om verbinding te maken, controleer dan het huidige IP-adres en de verbindingspoort op het hoofdscherm van **Draadloze foutopsporing** op de tv. Is de tv met een ander wifinetwerk verbonden, verbind je telefoon dan met datzelfde netwerk.


### Draadloos koppelen loopt vast bij Chromecast via Ethernet

Draait Chromecast with Google TV op Android 14 en loopt koppelen via Ethernet vast, probeer dan wifi.

1. Trek de Ethernetkabel los en zet Chromecast en telefoon op hetzelfde vertrouwde wifinetwerk.
2. Zet **Draadloze foutopsporing** opnieuw aan en haal een nieuwe koppelcode op.


<a id="section-3"></a>

## Een tv via IP-adres en poort verbinden

1. Controleer of ADB via het netwerk op de tv is ingeschakeld. Ontbreekt de schakelaar, vraag dan eerst aan de fabrikant of je model dit ondersteunt.

2. Zoek het IP-adres en de poort in de tv-instellingen of de instructies van de fabrikant. Veel tv’s gebruiken 5555; voer de poort voor je model in.

3. Kies op je telefoon **Nieuw apparaat toevoegen → Externe verbinding → Universele methode** en tik op **Doorgaan**.

4. Zet **Koppelcode** uit.

5. Voer IP-adres en verbindingspoort van de tv in.

   ![Vul het IP-adres en de poort in die je eigen tv gebruikt.](../assets/tutorials/t20.webp)

   Vul het IP-adres en de poort in die je eigen tv gebruikt.

6. Tik op **Verbinden**.

7. Vraagt de tv om toestemming voor foutopsporing, kies dan Toestaan met de afstandsbediening.


<a id="philips-tpm191e-network-adb"></a>

### Een Philips-tv heeft geen koppeloptie en is ongeautoriseerd

Bij Philips-modellen 55OLED705/12, 43PUS7304/12 en 55PUS7334/12 met Android TV 12 (STT2.230526.001, 4215) kan de eerste ADB-verbinding worden geweigerd als ongeautoriseerd wanneer de tv via Ethernet met het netwerk is verbonden.

1. Zet **USB-foutopsporing** aan in **Ontwikkelaarsopties** en zoek het tv-IP-adres in de netwerkinstellingen.
2. Zet de telefoon op het thuisnetwerk van de tv en verbind met het tv-IP-adres en poort 5555. Bevestig **USB-foutopsporing toestaan?** met de afstandsbediening en probeer opnieuw.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant kan een TCL-tv bedienen, maar adb toolbox verbindt niet

Pauzeer Home Assistants **Android Debug Bridge**-integratie als die je TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110) bedient en probeer opnieuw.

1. Pauzeer de **Android Debug Bridge**-integratie van de tv in Home Assistant.
2. Ga terug naar adb toolbox en verbind opnieuw met de tv.

- [Home Assistant ADB-probleemoplossing](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### De USB-Ethernetadapter van de tv-box valt uit bij USB-foutopsporing

Verliest Xiaomi TV Box S (3rd Gen, MiTV-AFMU0, Google TV 14) direct de USB-netwerkverbinding bij **USB-foutopsporing**, gebruik dan wifi.

1. Zet de box op een vertrouwd wifinetwerk om verder te debuggen. Verbind met het actuele IP-adres uit de netwerkinstellingen.
2. Zet na afloop **USB-foutopsporing** uit en controleer of de USB-Ethernetadapter opnieuw verbindt.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Een Xiaomi- of REDMI-tv verbindt niet na herstart

Controleer op Xiaomi of REDMI MiTV-ASTP0 (mulan, Android 9) of **ADB-foutopsporing** na herstart uitstaat.

1. Ga terug naar de ontwikkelaarsopties van de tv en zet **ADB-foutopsporing** opnieuw aan.
2. Controleer het actuele tv-IP-adres in netwerkinstellingen en verbind opnieuw in adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### De ADB-verbinding met Insignia F30 valt weg als het scherm uitgaat

Dit geldt voor Insignia F30-tv’s met Fire OS die de optie **Voice Commands When TV Screen Is Off** (spraakopdrachten als het tv-scherm uitstaat) hebben.

1. Activeer de tv met de afstandsbediening en verbind opnieuw in adb toolbox.
2. Wil je verbonden blijven terwijl het scherm uitstaat, ga dan naar **Instellingen → Beeld en geluid → Energiebeheer** en zet **Voice Commands When TV Screen Is Off** (spraakopdrachten als het tv-scherm uitstaat) aan.
3. Zet het scherm uit en probeer opnieuw. Deze instelling verbruikt meer standby-energie.

- [Home Assistant-notities over Insignia F30-verbindingsverlies](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Amazon-gids voor Fire TV-energiebesparing](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Koppeling werkt na herstart, maar IP-adres en poort zijn niet beschikbaar

Dit probleem kan voorkomen op de TCL 65Q7D Pro (V8-T653T01-LF1V641) en TCL 65T8C (V8-T653T01-LF1V643) met Google TV (Android 14, UTT2.250416.001 AU02).

1. Wacht totdat de tv weer met wifi is verbonden. Zet daarna **Draadloze foutopsporing** uit en weer aan.
2. Blijven adres en poort op de 65T8C onbeschikbaar, controleer dan of geen update wordt geïnstalleerd. Sluit de tv normaal af, haal de stekker eruit en zet weer aan.
3. Gebruik de nieuwe waarden in adb toolbox zodra **IP-adres en poort** beschikbaar zijn.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### De projector geeft aan dat foutopsporing is ingeschakeld, maar weigert de netwerkverbinding

Op een Aurzen BOOM air (Google TV, Android 11, RTMA.250416.043) kan **USB-foutopsporing** nog als ingeschakeld worden weergegeven nadat je ADB met een opdracht hebt uitgeschakeld. Zet de schakelaar uit en weer aan om ADB opnieuw in te schakelen.

1. Zet in Ontwikkelaarsopties op de projector **USB-foutopsporing** uit en weer aan. Start de projector daarna opnieuw op.
2. Zet telefoon en projector op hetzelfde vertrouwde wifinetwerk en [verbind via adres en poort](#section-3). Probeer op deze versie eventueel poort 5555.

- [Officiële BOOM air-hulp](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## De verbinding controleren

1. Controleer in adb toolbox of de tv in **Apparaten** **Verbonden** toont.
2. Tik op het tandwiel naast de tv, kies **Dit apparaat selecteren** en wacht op **Apparaat geselecteerd**.
3. Open **Terminal**. Tik onder **Apparaatlijst** op de apparaatnaam of wissel naar het bestaande tabblad. Voer `pwd` uit. Verschijnt een mappad, ook alleen `/`, dan reageert het apparaat.
4. Geeft de opdracht niets terug, bekijk dan [wat te doen als ADB-opdrachten niet werken](FAQ.md#faq-command-not-working).
5. Open **TV-afstandsbediening** en druk op een richtingstoets. Controleer of de selectie op de tv verschuift.
