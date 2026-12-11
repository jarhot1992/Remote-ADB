<a id="tutorial-local-connection"></a>

# Verbinding maken met je eigen telefoon

Maak zonder computer verbinding met je eigen telefoon via draadloze foutopsporing op een ondersteund apparaat met Android 11 of nieuwer. Lees hoe je de koppelcode via de melding invoert, verbinding maakt, het apparaat selecteert en na een onderbreking opnieuw verbindt.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Voordat je begint](#preparation-title)
- [Draadloze foutopsporing inschakelen](#section-1)
- [De koppelcode invoeren](#section-2)
- [Optioneel: een vaste poort bij het koppelen gebruiken](#tcpip-on-pairing)
- [Optioneel: een vaste poort op een verbonden apparaat instellen](#tcpip-connected-device)
- [Opnieuw verbinden na een herstart](#tcpip-reconnect)
- [De verbinding controleren](#connection-check)

Draait je telefoon op Android 11 of nieuwer en heeft die een schakelaar voor **Draadloze foutopsporing**, dan kun je op de telefoon zelf koppelen en verbinding maken, zonder computer. Zodra de telefoon op de pagina **Apparaten** in adb toolbox **Verbonden** toont, selecteer je die om een opdracht uit te voeren of een hulpmiddel te openen.

Ontbreekt de schakelaar of gebruik je liever een computer, volg dan de stappen voor [Draadloze foutopsporing via een computer inschakelen](open-wireless-debugging.md). Wil je bij volgende verbindingen dezelfde poort gebruiken, volg dan hieronder de stappen om een vaste poort in te stellen.

<a id="preparation-title"></a>

## Voordat je begint

- Je telefoon moet Android 11 of nieuwer hebben en **Draadloze foutopsporing** ondersteunen.
- Verbind je telefoon met wifi.
- Sta adb toolbox-meldingen toe om de koppelcode via het meldingenscherm in te voeren.

Het scherm met instellingen kan er per Android-versie anders uitzien. Gebruik het IP-adres, de poorten en de koppelcode die worden weergegeven op het apparaat waarmee je verbinding wilt maken.

<a id="section-1"></a>

## Draadloze foutopsporing inschakelen

1. Open **Over de telefoon** in je telefooninstellingen.

   ![Zoek Over de telefoon (About phone) in Instellingen.](../assets/tutorials/t1.webp)

   Zoek Over de telefoon (About phone) in Instellingen.

2. Tik herhaaldelijk op **Buildnummer** totdat Android meldt dat Ontwikkelaarsopties is ingeschakeld.

   ![Tik meerdere keren op het gemarkeerde Buildnummer (Build number).](../assets/tutorials/t2.webp)

   Tik meerdere keren op het gemarkeerde Buildnummer (Build number).

3. Ga terug naar **Instellingen → Systeem → Ontwikkelaarsopties**. Staat dit niet onder **Systeem**, zoek dan in Instellingen naar **Ontwikkelaarsopties**.

   ![Open Ontwikkelaarsopties (Developer options).](../assets/tutorials/t3.webp)

   Open Ontwikkelaarsopties (Developer options).

4. Vraagt je telefoon je om **USB-foutopsporing** of **ADB-foutopsporing toestaan in alleen-opladenmodus** in te schakelen, doe dat dan eerst. Zet daarna draadloze foutopsporing aan.

   ![Zoek de schakelaar USB-foutopsporing (USB debugging) bij de instellingen voor foutopsporing.](../assets/tutorials/t4.webp)

   Zoek de schakelaar USB-foutopsporing (USB debugging) bij de instellingen voor foutopsporing.

5. Open **Draadloze foutopsporing** en schakel die in.

   ![Schakel Draadloze foutopsporing (Wireless debugging) in.](../assets/tutorials/t5.webp)

   Schakel Draadloze foutopsporing (Wireless debugging) in.


<a id="section-2"></a>

## De koppelcode invoeren

1. Open **Apparaten** in adb toolbox en tik op **Nieuw apparaat toevoegen**.

2. Kies **Lokale verbinding** en **Shizuku** en tik op **Doorgaan**.

3. Tik op **Verbinden** in het instelscherm. **TCP/IP 5555 inschakelen (aanbevolen)** staat standaard aan. Na koppeling en verbinding probeert de app vaste poort 5555 te gebruiken.

4. Vraagt de app lokale netwerktoegang, tik dan op **Toegang verlenen** en keur de Android-melding goed. De procedure gaat bij terugkeer automatisch verder; opnieuw op **Verbinden** tikken is niet nodig.

5. Toont adb toolbox **Meldingen toestaan**, tik dan op **OK**, in Android op **Toestaan** en daarna op het instelscherm opnieuw op **Verbinden**.

6. Toont adb toolbox **Koppel het apparaat met een koppelcode**, tik dan op **OK** om **Draadloze foutopsporing** in Instellingen te openen.

7. Tik op **Apparaat koppelen met koppelcode** en laat het venster open.

   ![Het zescijferige getal in het venster is de koppelcode.](../assets/tutorials/t6.webp)

   Het zescijferige getal in het venster is de koppelcode.

8. Veeg vanaf de bovenkant van het scherm omlaag en vouw de melding **Draadloos koppelen** van adb toolbox uit. Tik op **Koppelcode invoeren**, vul de zes cijfers in die je zojuist zag en tik op het verzendpictogram.

   Ontbreekt de melding, [controleer dan de meldingstoestemming](device-debugging-restrictions.md#pairing-notification-missing). Mislukt het koppelen direct na het invoeren van de code, [haal dan een nieuwe code op](device-debugging-restrictions.md#pairing-code-fails).

   ![Typ de code in de melding en tik op verzenden.](../assets/tutorials/t7.webp)

   Typ de code in de melding en tik op verzenden.

9. Ga na **Koppelen gelukt** terug naar **Apparaten** en wacht totdat deze telefoon **Verbonden** toont.

   Gekoppeld maar nog offline? Controleer onder **Apparaten** of **Koppelmodus** of **TCP/IP draadloze modus** staat en volg de [stappen voor die modus](#connection-check).

10. Tik op het tandwiel naast de telefoon en kies **Dit apparaat selecteren**. [Voer na **Apparaat geselecteerd** een opdracht uit](#connection-check) om de verbinding te testen.


<a id="tcpip-on-pairing"></a>

## Optioneel: een vaste poort bij het koppelen gebruiken

1. Tik in **Apparaten** op **Nieuw apparaat toevoegen** en kies **Lokale verbinding → Shizuku → Doorgaan**.

2. Laat **TCP/IP 5555 inschakelen (aanbevolen)** aan. Dit is de standaard.

3. Tik op **Verbinden** en volg de [koppelstappen via meldingen](#section-2). Na verbinding probeert de app naar de vaste poort over te schakelen.


- Zodra het overschakelen naar poort 5555 is gelukt, kun je die poort bij de volgende verbinding blijven gebruiken. Na een herstart van de telefoon moet je die meestal opnieuw inschakelen. Deze optie staat standaard aan in de stappen voor koppelen via de melding.

<a id="tcpip-connected-device"></a>

## Optioneel: een vaste poort op een verbonden apparaat instellen

1. Zoek op de pagina **Apparaten** het apparaat dat je wilt instellen. Tik op het tandwiel rechts ervan en kies **Dit apparaat selecteren**.

2. Open het tandwielmenu opnieuw en tik op **TCP/IP-debugpoort inschakelen/resetten**.

3. Voer `5555` als poort in en bevestig.

4. Wacht totdat adb toolbox automatisch opnieuw verbindt.

5. Open bij **Verbonden** het tandwielmenu en tik opnieuw op **Dit apparaat selecteren**.


<a id="tcpip-reconnect"></a>

## Opnieuw verbinden na een herstart

1. Heb je vaste poort 5555 gebruikt, dan moet je die na een herstart van de telefoon meestal opnieuw inschakelen. Ondersteunt je telefoon draadloze foutopsporing, volg dan de [stappen voor koppelen via de melding](#section-2). Je kunt de telefoon ook met een USB-datakabel op een computer aansluiten en de [stappen voor het instellen via een computer](open-wireless-debugging.md#run-tool) volgen.

2. Lukt het overschakelen naar een vaste poort niet, zet dan **TCP/IP 5555 inschakelen (aanbevolen)** op het koppelscherm uit en volg de [stappen voor koppelen via de melding](#section-2). Houd wifi en draadloze foutopsporing ingeschakeld en gebruik de huidige verbindingspoort op het hoofdscherm van Draadloze foutopsporing.

   ![Onder IP address & Port is het getal na de dubbele punt de verbindingspoort.](../assets/tutorials/t21.webp)

   Onder IP address & Port is het getal na de dubbele punt de verbindingspoort.


<a id="connection-check"></a>

## De verbinding controleren

1. Open **Terminal**. Tik onder **Apparaatlijst** op de apparaatnaam of wissel naar het bestaande tabblad. Voer `pwd` uit. Verschijnt een mappad, ook alleen `/`, dan reageert het apparaat.
2. Geeft de opdracht niets terug, bekijk dan [wat te doen als ADB-opdrachten niet werken](FAQ.md#faq-command-not-working).

### Als verbinden niet lukt

#### Apparaten toont “Koppelmodus”

1. Houd wifi en draadloze foutopsporing ingeschakeld. Noteer het IP-adres en de verbindingspoort op het hoofdscherm van Draadloze foutopsporing op je telefoon.
2. Kies in adb toolbox **Nieuw apparaat toevoegen → Lokale verbinding → Universele methode → Doorgaan**.
3. Houd **Koppelcode** aan en zet **TCP/IP 5555 inschakelen (aanbevolen)** uit. De bestaande koppeling wordt gebruikt; je hoeft geen code in te voeren.
4. Voer IP-adres en verbindingspoort in en tik op **Verbinden**. **Koppelen** kun je overslaan.
5. Bekijk bij `unauthorized` de [ADB-autorisatiestappen](FAQ.md#faq-unauthorized-device) en [voer daarna een nieuwe koppelcode in](#section-2).

#### Apparaten toont “TCP/IP draadloze modus” op poort 5555

1. Tik in **Apparaten** op **Nieuw apparaat toevoegen** en kies **Lokale verbinding → Universele methode → Doorgaan**.
2. Zet **Koppelcode** uit.
3. Gebruik IP-adres `127.0.0.1` en verbindingspoort `5555`.
4. Tik op **Verbinden**.

#### Overschakelen naar TCP/IP 5555 mislukt

1. Ga terug naar het Shizuku-instelscherm en zet **TCP/IP 5555 inschakelen (aanbevolen)** uit.
2. Houd wifi en draadloze foutopsporing aan en volg [De koppelcode invoeren](#section-2) om opnieuw te verbinden.

#### De app verbindt niet opnieuw na het instellen van een vaste poort

1. Tik op **Nieuw apparaat toevoegen**. Kies **Lokale verbinding** voor je eigen telefoon of **Externe verbinding** voor een ander apparaat.
2. Kies **Universele methode**, tik op **Doorgaan** en zet **Koppelcode** uit.
3. Voer voor je eigen telefoon `127.0.0.1` in. Gebruik voor een ander apparaat het IP-adres uit diens wifi-instellingen.
4. Voer verbindingspoort `5555` in en tik op **Verbinden**.
