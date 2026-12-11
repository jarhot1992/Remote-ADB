<a id="tutorial-automotive"></a>

# Verbinding maken met een Android-scherm in de auto

Verbind een Android-autoscherm dat ADB via het netwerk ondersteunt met de hotspot van je telefoon. Vul de verbindingsgegevens in adb toolbox in, selecteer het autoscherm en controleer de verbinding in Terminal.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Voordat je begint](#preparation-title)
- [Het autoscherm met je telefoonhotspot verbinden](#section-1)
- [Foutopsporing inschakelen en verbinden](#section-2)
- [De verbinding controleren](#connection-check)

Parkeer voordat je begint. Ondersteunt je Android-autoscherm ADB via het netwerk, verbind het dan met de hotspot van je telefoon. Maak er in adb toolbox verbinding mee en selecteer het. Voer daarna `pwd` uit in **Terminal**. Verschijnt er een mappad, dan reageert het autoscherm en werkt de verbinding.

<a id="preparation-title"></a>

## Voordat je begint

- Controleer in de uitleg van de fabrikant of je autoscherm ADB via het netwerk ondersteunt. Heeft het alleen een schakelaar voor **USB-foutopsporing**, vraag de fabrikant dan of je via het netwerk verbinding kunt maken.
- Verbind het autoscherm met de hotspot en schakel daarna foutopsporing op het scherm in.
- Toont het autoscherm een koppelcode, bekijk dan het adres, de poorten en de code op dat scherm. Vul die op je telefoon in volgens de [stappen voor handmatig koppelen](remote-connection.md#section-2). Staat in de uitleg van de fabrikant dat je rechtstreeks met een IP-adres en poort kunt verbinden, volg dan de stappen hieronder.

Het scherm met instellingen kan er per Android-versie anders uitzien. Gebruik het IP-adres, de poorten en de koppelcode die worden weergegeven op het apparaat waarmee je verbinding wilt maken.

<a id="section-1"></a>

## Het autoscherm met je telefoonhotspot verbinden

1. Zet de wifi-hotspot van je telefoon aan.

2. Selecteer de hotspot in de netwerkinstellingen van het autoscherm, voer het wachtwoord in en verbind.


<a id="section-2"></a>

## Foutopsporing inschakelen en verbinden

1. Volg de uitleg van de fabrikant om op het autoscherm ADB via het netwerk voor een rechtstreekse verbinding in te schakelen.

2. Zodra het autoscherm met de hotspot van je telefoon is verbonden, zoek je het IP-adres in de netwerkinstellingen van het autoscherm. Gebruik de verbindingspoort uit de instellingen of de uitleg van de fabrikant. Poort 5555 komt veel voor.

3. Open **Apparaten** in adb toolbox en tik op **Nieuw apparaat toevoegen**. Kies **Externe verbinding**, **Universele methode** en **Doorgaan**.

4. Zet **Koppelcode** uit in adb toolbox.

5. Voer IP-adres en verbindingspoort van het autoscherm in.

   ![Gebruik adres en poort van je eigen autoscherm.](../assets/tutorials/t20.webp)

   Gebruik adres en poort van je eigen autoscherm.

6. Tik op **Verbinden**.

7. Vraagt het autoscherm om toestemming voor foutopsporing, kies daar dan **Toestaan**.

   Lukt het nog steeds niet om verbinding te maken, controleer dan of het autoscherm nog met de hotspot van je telefoon is verbonden. Controleer het huidige IP-adres en de poort die de fabrikant opgeeft. Wordt de toegang geweigerd, vraag de fabrikant of je beheerder dan of foutopsporing voor dit voertuig beschikbaar is.


### Ontwikkelaarsopties ontbreekt na tikken op het buildnummer

Bij sommige voertuigen met Android Automotive OS moet de fabrikant eerst toestemming geven om Ontwikkelaarsopties te openen.

1. Controleer bij de fabrikant of ontwikkelaarsopties of ADB op je model beperkt zijn.
2. Kan alleen bevoegd personeel dit activeren, vraag dan de fabrikant of een erkend servicecentrum om hulp.

- [Android Automotive-documentatie over beperkte ontwikkelaarsopties](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## De verbinding controleren

1. Ga terug naar **Apparaten** en controleer of het autoscherm **Verbonden** toont.
2. Tik op het tandwiel naast het autoscherm, kies **Dit apparaat selecteren** en wacht op **Apparaat geselecteerd**.
3. Open **Terminal**. Tik onder **Apparaatlijst** op de apparaatnaam of wissel naar het bestaande tabblad. Voer `pwd` uit. Verschijnt een mappad, ook alleen `/`, dan reageert het apparaat.
4. Geeft de opdracht niets terug, bekijk dan [wat te doen als ADB-opdrachten niet werken](FAQ.md#faq-command-not-working).
