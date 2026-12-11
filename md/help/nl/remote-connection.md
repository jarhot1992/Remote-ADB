<a id="tutorial-remote-connection"></a>

# Verbinding maken met een andere telefoon of tablet

Maak via wifi verbinding met een andere Android-telefoon of tablet. Bekijk bij de eerste verbinding de koppelcode en poorten op het andere apparaat. Is de eerdere koppeling nog geldig, dan kun je direct opnieuw verbinding maken.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Voordat je begint](#preparation-title)
- [Draadloze foutopsporing op Android 11 of nieuwer inschakelen](#section-1)
- [Koppelgegevens invoeren en verbinden](#section-2)
  - [Een al gekoppeld apparaat opnieuw verbinden](#already-paired)
- [Draadloze foutopsporing via een computer inschakelen (Android 5.0 of nieuwer)](#section-3)
- [De verbinding controleren](#connection-check)

Schakel eerst foutopsporing in op de andere Android-telefoon of tablet. Maak er vervolgens via wifi verbinding mee in adb toolbox op je eigen telefoon. Zodra het andere apparaat **Verbonden** toont, open je het tandwielmenu ernaast en kies je **Dit apparaat selecteren**.

Heeft het andere apparaat een schakelaar voor **Draadloze foutopsporing**, dan kun je [verbinding maken met een koppelcode](#section-1). Ontbreekt de schakelaar of wil je een computer gebruiken, zie dan [Draadloze foutopsporing via een computer inschakelen](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Voordat je begint

- Verbind beide apparaten met hetzelfde wifinetwerk. Gastnetwerken kunnen onderlinge verbindingen blokkeren.
- Open op het andere apparaat **Instellingen → Over de telefoon** of **Over de tablet** om de Android-versie te controleren. Controleer ook of het apparaat **Draadloze foutopsporing** heeft.

Het scherm met instellingen kan er per Android-versie anders uitzien. Gebruik het IP-adres, de poorten en de koppelcode die worden weergegeven op het apparaat waarmee je verbinding wilt maken.

<a id="section-1"></a>

## Draadloze foutopsporing op Android 11 of nieuwer inschakelen

1. Open op de andere telefoon of tablet Instellingen en daarna **Over de telefoon** of **Over de tablet**.

   ![Open Over de telefoon (About phone) op de telefoon waarmee je verbinding wilt maken.](../assets/tutorials/t1.webp)

   Open Over de telefoon (About phone) op de telefoon waarmee je verbinding wilt maken.

2. Tik herhaaldelijk op **Buildnummer** totdat Android ontwikkelaarsopties activeert.

   ![Tik meerdere keren op Buildnummer (Build number).](../assets/tutorials/t2.webp)

   Tik meerdere keren op Buildnummer (Build number).

3. Ga terug naar Instellingen en open **Ontwikkelaarsopties**. Zoek ernaar als je het niet ziet.

   ![Open Ontwikkelaarsopties (Developer options).](../assets/tutorials/t3.webp)

   Open Ontwikkelaarsopties (Developer options).

4. Open **Draadloze foutopsporing**. Zet ook **USB-foutopsporing** aan als de telefoon dat vraagt.

   ![USB-foutopsporing (USB debugging) en Draadloze foutopsporing (Wireless debugging) staan beide in Ontwikkelaarsopties.](../assets/tutorials/t4.webp)

   USB-foutopsporing (USB debugging) en Draadloze foutopsporing (Wireless debugging) staan beide in Ontwikkelaarsopties.

5. Zet draadloze foutopsporing aan en noteer IP-adres en verbindingspoort op het hoofdscherm.

   ![Gebruik IP-adres en verbindingspoort onder IP address & Port.](../assets/tutorials/t5.webp)

   Gebruik IP-adres en verbindingspoort onder IP address & Port.


<a id="section-2"></a>

## Koppelgegevens invoeren en verbinden


### Voor het eerst koppelen of opnieuw koppelen als de oude koppeling niet meer werkt

1. Tik op de andere telefoon of tablet op **Apparaat koppelen met koppelcode**. Noteer koppelpoort en code en laat het venster open.

2. Open op je eigen telefoon adb toolbox, ga naar **Apparaten** en tik op **Nieuw apparaat toevoegen**.

3. Kies **Externe verbinding** en **Universele methode** en tik op **Doorgaan**.

4. Zet **Koppelcode** aan en **TCP/IP 5555 inschakelen (aanbevolen)** uit. Gebruik de zojuist genoteerde verbindingspoort.

5. Voer in adb toolbox op jouw telefoon IP-adres en **Verbindingspoort** van het scherm **Draadloze foutopsporing** van het andere apparaat in. Vul daarna **Koppelpoort** en de zes cijfers uit het koppelvenster in. Houd dat venster op het andere apparaat open terwijl je het formulier invult.

   ![Gebruik de verbindingspoort op het hoofdscherm van Draadloze foutopsporing en de koppelpoort in het venster met de koppelcode.](../assets/tutorials/t9.webp)

   Gebruik de verbindingspoort op het hoofdscherm van Draadloze foutopsporing en de koppelpoort in het venster met de koppelcode.

6. Tik op je eigen telefoon op **Koppelen** en wacht op **Apparaat gekoppeld. U kunt nu verbinden.** Tik daarna op hetzelfde scherm op **Verbinden**.

   Mislukt koppelen, [open het koppelvenster dan opnieuw voor een nieuwe code](device-debugging-restrictions.md#pairing-code-fails).

7. Controleer in **Apparaten** of het andere apparaat **Verbonden** toont. Zo niet, bekijk [opnieuw verbinden met een gekoppeld apparaat](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Een al gekoppeld apparaat opnieuw verbinden

1. Controleer op het hoofdscherm **Draadloze foutopsporing** van het andere apparaat het actuele IP-adres en de verbindingspoort.

2. Kies in adb toolbox **Nieuw apparaat toevoegen → Externe verbinding → Universele methode → Doorgaan**.

3. Houd **Koppelcode** aan en zet **TCP/IP 5555 inschakelen (aanbevolen)** uit. Vul IP-adres en verbindingspoort in. Een nieuwe code is niet nodig.

4. Tik op **Verbinden**. Volg bij `unauthorized` eerst de [ADB-autorisatiestappen](FAQ.md#faq-unauthorized-device) voordat je opnieuw koppelt.


- Verbind na netwerkwisseling of herstart van het andere apparaat opnieuw met [het huidige adres en de poort](device-debugging-restrictions.md#adb-reconnect-after-network).
- Bekijk bij ongeautoriseerde status [hoe je het apparaat autoriseert](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Draadloze foutopsporing via een computer inschakelen (Android 5.0 of nieuwer)

1. Zorg dat je een USB-datakabel bij de hand hebt en volg [Draadloze foutopsporing via een computer inschakelen](open-wireless-debugging.md) om de computerapp te downloaden, de verbinding te autoriseren en foutopsporing in te schakelen. Maak daarna verbinding in adb toolbox. Dit werkt ook op telefoons met Android 11 of nieuwer die ADB ondersteunen. De computerapp bevat ADB, dus je hoeft ADB niet apart te installeren of opdrachten in te voeren.


[Handleidingen](open-wireless-debugging.md)


<a id="connection-check"></a>

## De verbinding controleren

1. Zoek in **Apparaten** de zojuist verbonden telefoon of tablet.
2. Tik op het tandwiel en **Dit apparaat selecteren**. Wacht op **Apparaat geselecteerd** voordat je een hulpmiddel opent.
3. Open **Terminal**. Tik onder **Apparaatlijst** op de apparaatnaam of wissel naar het bestaande tabblad. Voer `pwd` uit. Verschijnt een mappad, ook alleen `/`, dan reageert het apparaat.
4. Geeft de opdracht niets terug, bekijk dan [wat te doen als ADB-opdrachten niet werken](FAQ.md#faq-command-not-working).
5. Wil je een video op het andere apparaat bekijken, [zoek die dan in Apparaatbestanden en speel die af in je browser](FAQ.md#faq-photos-and-videos). Je hoeft de video niet eerst te downloaden.

### Als verbinden niet lukt

#### Het apparaat verbindt niet na opnieuw inschakelen van draadloze foutopsporing

1. Controleer de verbindingspoort opnieuw op het hoofdscherm **Draadloze foutopsporing**; die kan gewijzigd zijn.
2. Voer de actuele verbindingspoort in adb toolbox in en tik op **Verbinden**. Is de koppeling nog geldig, dan hoef je niet opnieuw te koppelen.

#### De via de computer ingestelde draadloze verbinding werkt niet meer na telefoonherstart

1. Verbind de telefoon opnieuw met een USB-datakabel met de computer.
2. Open op de computer [Open Wireless Debugging](open-wireless-debugging.md#run-tool) opnieuw. Sta foutopsporing op de telefoon toe, selecteer die in de computerapp en klik op **Enable wireless debugging**.
