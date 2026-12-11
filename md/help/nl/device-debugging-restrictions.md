<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# ADB-verbindings- en machtigingsproblemen oplossen

Zoek je apparaat op merk of model, of zoek de getoonde fout op. Hulp bij ontbrekende schakelaars voor USB- of draadloze foutopsporing, mislukte koppeling, geen verbinding na het koppelen, verbindingsverlies en machtigingsfouten.

[README](../../../README.md) · [Helpcentrum](README.md) · [Veelgestelde vragen](FAQ.md) · [Handleidingen](tutorials.md) · [Languages](../README.md)

## Inhoud van de handleiding

- [Vind je apparaat](#device-brands)
  - [Kies een merk](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [Kies een besturingssysteem](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Problemen met draadloos koppelen](#wireless-pairing)
  - [Draadloze foutopsporing ontbreekt](#wireless-setting-missing)
  - [adb toolbox blijft naar een koppelservice zoeken](#pairing-service-search)
  - [De koppelcode is zichtbaar, maar er is geen melding](#pairing-notification-missing)
  - [De koppelcode verloopt of wordt direct na het invoeren geweigerd](#pairing-code-fails)
- [Als de verbinding wegvalt](#reconnect-adb)
  - [Het apparaat valt weg bij schermvergrendeling of als de app naar de achtergrond gaat](#adb-background-disconnect)
  - [Je wisselde van wifinetwerk of herstartte de telefoon](#adb-reconnect-after-network)
  - [Het apparaat is gekoppeld maar verbindt niet](#adb-paired-no-connection)
- [ADB-machtigingsproblemen](#adb-permissions)
  - [De foutopsporingsschakelaar is grijs](#debugging-switch-blocked)
  - [Het apparaat is verbonden, maar een handeling wordt geweigerd](#adb-operation-denied)
  - [Bestanden openen niet of screenshots zijn zwart](#adb-files-and-screenshots)
  - [Een APK kan niet worden geïnstalleerd of bijgewerkt](#adb-apk-installation)
    - [Handtekeningen komen niet overeen](#apk-signature-mismatch)
    - [Onverenigbare Android-versie](#apk-android-version)
    - [Onvolledige installer](#apk-missing-split)
    - [Een oudere APK kan de geïnstalleerde versie niet vervangen](#apk-version-downgrade)
    - [Installatieverificatie mislukt](#apk-verification-failed)
    - [Installatie geweigerd](#apk-install-confirmation-cancelled)
- [USB-foutopsporing werkt niet meer](#usb-debugging)
  - [Geen melding “USB-foutopsporing toestaan?”](#usb-authorization-missing)
  - [De telefoon laadt alleen op als die vergrendeld is](#usb-locked-charge-only)
  - [De verbinding valt weg na wijziging van USB-modus](#usb-mode-disconnect)

Kun je de schakelaar voor USB-foutopsporing of Draadloze foutopsporing niet vinden? Bekijk dan de [uitleg voor het merk van je telefoon of tablet](#device-brands). Lukt verbinden niet, begin dan met de [stappen voor draadloos koppelen](#wireless-pairing). Valt de verbinding daarna [regelmatig weg](#reconnect-adb) of krijg je [een fout over machtigingen](#adb-permissions), ga dan direct naar de bijbehorende stappen.

<a id="device-brands"></a>

## Vind je apparaat


<a id="choose-debugging-brand"></a>

### Kies een merk

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### De computer vindt een Fire-tablet niet ondanks USB-foutopsporing

Fire OS 7 met USB ingesteld op **Camera (PTP)** of een andere modus.

1. Open het meldingenscherm, tik op de USB-melding en kies **Bestandsoverdracht**. Ontbreekt die, ga dan naar **Instellingen → Apparaatopties → Ontwikkelaarsopties → USB-computerverbinding**.
2. Controleer bij **USB-foutopsporing toestaan?** of het om je eigen computer gaat voordat je toestemming geeft.

- [Amazon-handleiding voor ADB-verbindingen met Fire-tablets](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### De computer ziet de telefoon niet met een accessoire in de zijpoort

Bij gebruik van beide USB-C-poorten krijgt de zijpoort meestal voorrang. De onderste poort kan beperkt werken.

1. Koppel het accessoire los van de USB-C-poort aan de zijkant. Laat alleen de datakabel naar de computer in de onderste poort aangesloten.
2. Controleer of de telefoon nu in de apparaatlijst van de computer verschijnt.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [ASUS-gids voor dubbele USB-C-poorten](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Tikken op het buildnummer ontgrendelt ontwikkelaarsopties niet

Android 14, systeemversie 2.4.8.

1. Ga in de Bigme-appwinkel naar **System → Settings** (systeem → instellingen) en werk de app Instellingen bij.
2. Ga terug naar **Over de telefoon**, tik opnieuw op het buildnummer en controleer of **Ontwikkelaarsopties** verschijnt.

- Bigme HiBreak Pro

- [HiBreak Pro-systeemspecificaties](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### Het zoeken naar een koppelservice stopt zodra je adb toolbox verlaat

Android 14, firmware 3.0.6, met de optie **Background App Refresh** (apps op de achtergrond vernieuwen) in Instellingen.

1. Ga naar **Instellingen → Background App Refresh** (apps op de achtergrond vernieuwen) en geef adb toolbox toestemming om op de achtergrond te draaien. Open adb toolbox opnieuw en koppel nogmaals.

- Bigme HiBreak Pro Color

- [HiBreak Pro Color-systeemspecificaties](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Wifi valt weg als de e-reader slaapt

Android 12.

1. Ga naar **Instellingen → Energie** en verleng de wachttijd voordat wifi tijdens de slaapstand wordt uitgeschakeld. Je kunt het scherm ook ingeschakeld houden terwijl je debugt.
2. Haal de e-reader uit de slaapstand. Controleer of wifi is verbonden en **Draadloze foutopsporing** is ingeschakeld voordat je opnieuw verbinding maakt in adb toolbox.

- Note Air3 C

- [BOOX-energie- en slaapinstellingen](https://help.boox.com/653d4/bf180/f6bee)
- [Officiële BOOX-specificaties](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox herstart bij terugkeer uit Instellingen

Android 15 met een build ouder dan FP5.VT2P.C.089.

1. Ga naar **Instellingen → Systeem → Systeemupdate** en installeer FP5.VT2P.C.089 of nieuwer.
2. Koppel na de telefoonherstart opnieuw in adb toolbox.

- Fairphone 5

- [Versie-informatie van Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Draadloze foutopsporing verbindt niet op 6GHz-wifi

Fairphone 5 met standaard Android 15 en een build ouder dan FP5.VT31.C.114. Die build lost het probleem op.

1. Verbind beide apparaten met hetzelfde vertrouwde wifinetwerk op 2,4 GHz of 5 GHz en koppel daarna opnieuw.
2. Installeer voor 6 GHz via **Instellingen → Systeem → Systeemupdate** FP5.VT31.C.114 of nieuwer.

- [Fairphone 5-oplossing voor 6GHz-wifi](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### USB-foutopsporing staat aan, maar de telefoon laadt alleen op

Op /e/OS 4.2 staat **USB beperken** onder **Trust** ingesteld om USB-verbindingen altijd te weigeren.

1. Ga naar **Instellingen → Beveiliging en privacy → Meer beveiliging en privacy → Trust** en controleer **USB beperken**.
2. Op je eigen telefoon kun je de instelling tijdelijk wijzigen zodat USB-verbindingen alleen zijn toegestaan wanneer de telefoon ontgrendeld is. Ontgrendel de telefoon en kijk of de computer die herkent. Herstel na het debuggen de oorspronkelijke instelling.

- Fairphone 5

- [Fairphone 5 /e/OS-ondersteuning](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Geen USB-foutopsporingsmelding na kiezen van Bestandsoverdracht

Android 15.

1. Ga naar **Ontwikkelaarsopties → Standaard USB-configuratie** en kies **Geen gegevensoverdracht**.
2. Houd de telefoon ontgrendeld. Controleer bij **USB-foutopsporing toestaan?** of het om je eigen computer gaat voordat je toestemming geeft.

- Fairphone 6 (The Fairphone Gen. 6)

- [Ondersteunde Android-versies voor Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### De koppelmelding verdwijnt na geheugenopruiming

De au-versie met Android 16.

1. Heropen adb toolbox en begin opnieuw met koppelen.
2. Laat **メモリクリーナー** (geheugenreiniger) gesloten totdat je de koppelcode hebt ingevoerd.

- arrows We2

- [arrows We2-gebruikershandleiding](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### De telefoon staat in Fastboot en ADB ziet die niet

1. Markeer **Start** met de volumetoetsen en druk op de aan/uit-knop.
2. Zodra Android is gestart, ontgrendel je de telefoon. Controleer de schakelaars voor foutopsporing en maak opnieuw verbinding.

- [Android-gids voor Fastboot-modus](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### De koppelmelding verschijnt niet met extreme batterijbesparing

Een Pixel 3 of nieuwer met ondersteuning voor extreme batterijbesparing.

1. Ga naar **Instellingen → Batterij → Batterijbesparing → Extreme batterijbesparing**.
2. Sta adb toolbox toe te blijven draaien en start het koppelen.

- [Pixel-instellingen voor extreme batterijbesparing](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Het toetsenbord sluit direct bij tikken op de koppelmelding

De telefoon draait Android 14 en heeft Edge Gestures geïnstalleerd.

1. Pauzeer Edge Gestures. Vouw de adb toolbox-koppelmelding uit en voer de zes cijfers in het tekstveld in.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Koppelen mislukt na het invoeren van de code op wifi 7

Android 15 met wifi 7 op zowel de 5 GHz-band als de 6 GHz-band.

1. Verbind de telefoon met het vertrouwde 2,4 GHz-netwerk van dezelfde router. Koppel je vanaf een ander apparaat, verbind dat dan met hetzelfde netwerk.
2. Open een nieuw koppelvenster en gebruik de nieuwe zescijferige code.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### De telefoon is gekoppeld maar verbindt niet

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Controleer het buildnummer onder **Instellingen → Over de telefoon**.
2. Komt de build overeen, installeer dan een beschikbare systeemupdate en koppel opnieuw.

- [Versie-informatie van Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Foutopsporing valt weg na tikken op de wifi-snelinstelling

Op Android 17 (CP3A.261005.005) kan de telefoon het vorige netwerk verliezen terwijl wifi aanblijft.

1. Houd de wifi-snelinstelling ingedrukt om de netwerklijst te openen.
2. Maak opnieuw verbinding met het vertrouwde wifinetwerk dat je eerder voor foutopsporing gebruikte. Zodra er **Verbonden** staat, controleer je het adres bij **Draadloze foutopsporing** opnieuw.

- Google Pixel 10a

- [Wifi-instellingen voor verbindingen op Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Je apps of bestanden verdwijnen in reparatiemodus

Een ondersteunde Pixel met de Android 14-update van december 2023 of nieuwer.

1. Na de reparatie kan de eigenaar de reparatiemodus verlaten via **Instellingen → Systeem → Reparatiemodus** en de eigen identiteit bevestigen wanneer daarom wordt gevraagd.
2. Open na herstart adb toolbox en controleer de oorspronkelijke apps of bestanden.

- [Handleiding voor de reparatiemodus van Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### Een 32-bits APK kan niet worden geïnstalleerd

Deze twee Pixel-modellen ondersteunen sinds de oorspronkelijke Android 13-release alleen 64-bits apps. Een 32-bits APK kan INSTALL_FAILED_NO_MATCHING_ABIS geven.

1. Vraag de uitgever om een 64-bits versie en installeer die.

- Google Pixel 7
- Google Pixel 7 Pro

- [Android-compatibiliteit met 64-bits apps](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Een vloeistof- of vuilwaarschuwing verschijnt en de computer ziet de telefoon niet

1. Trek de USB-kabel los. Zet bij een natte poort de telefoon uit en laat die op kamertemperatuur drogen.
2. Sluit de telefoon pas weer aan op de computer als Android meldt dat je de USB-poort veilig kunt gebruiken.

- [Pixel-hulp bij USB-poortwaarschuwingen](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Nieuwe USB-verbindingen mislukken bij vergrendeling

Android 16 of nieuwer met **USB-beveiliging** onder geavanceerde beveiliging ingeschakeld.

1. Ontgrendel je telefoon en sluit die opnieuw aan op je computer.

- [Pixel-modellen en releasedatums](https://support.google.com/pixelphone/answer/15738422)
- [Android-versies met USB-beveiliging (USB Protection)](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB-beveiliging](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Over de telefoon heeft geen aantikbaar buildnummer

Hisenses standaard Android 11.

1. Ga naar **Instellingen → Over de telefoon** en tik herhaaldelijk op **Kernelversie** totdat ontwikkelaarsmodus aanstaat.
2. Ga terug en open **Ontwikkelaarsopties** voor de foutopsporingsschakelaars.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Ontwikkelaarsopties ontbreekt als het apparaat voor een kind is ingesteld

Magic UI 4–6 of MagicOS 7–11 met kindermodus in Digitale balans op telefoon of tablet.

1. Open **Digitale balans** in Instellingen en controleer kindermodus.
2. Vraag de ouder of foutopsporing is toegestaan. Gebruik een ander apparaat als kinderbescherming aan moet blijven.

- [Beperkingen en ondersteunde versies van de kindermodus op HONOR](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Apparaatbeperkingen van HONOR Digital Balance](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Draadloze foutopsporing ontbreekt in ontwikkelaarsopties

HONOR 50 met Magic UI 5.0 of HONOR X30 met Magic UI 6.1 (Android 12).

1. Controleer de versie bij **Instellingen → Over de telefoon**. Zoek op HONOR 50 naar MagicOS 7.0 of nieuwer onder **Systeem en updates → Software-update**.
2. Ontbreekt de schakelaar na bijwerken nog, [schakel draadloze foutopsporing dan via een computer in](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### De eerste verbinding toont “Unauthorized” na koppelen

Android 14 met een automatisch ontdekt adres.

1. Controleer of de vermelding nog bij **Gekoppelde apparaten** staat. Noteer in **Draadloze foutopsporing** het actuele IP-adres en de verbindingspoort.
2. Voer adres en poort handmatig in adb toolbox in. Is de eerste verbinding ongeautoriseerd, probeer dan dezelfde gegevens opnieuw.
3. Lukt het niet, [schakel draadloze foutopsporing via een computer in](open-wireless-debugging.md) en gebruik een vaste poort.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### Wifi valt weg als het scherm uitgaat

Magic UI 4–6 of MagicOS 7–11 met **Verbonden blijven tijdens slaap** in Instellingen.

1. Zoek **Verbonden blijven tijdens slaap**, zet dit aan en verbind opnieuw in adb toolbox.

- [HONOR-instellingen bij wegvallende wifi en ondersteunde versies](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR-netwerktoegang tijdens slaap](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Android sluit de app bij uitgeschakeld scherm of op de achtergrond

MagicOS met **App starten**, waarbij adb toolbox nog automatisch beheerd wordt.

1. Zoek **App starten**, vind adb toolbox en zet **Automatisch beheren** uit.
2. Zet **Uitvoeren op achtergrond** aan. Open adb toolbox opnieuw en vergrendel het scherm nogmaals om te controleren of de app blijft draaien.

- [HONOR-instellingen voor apps op de achtergrond](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Draadloze foutopsporing staat na herstart aan, maar de telefoon verbindt niet

MagicOS 11 (Android 17).

1. Ontgrendel de telefoon en maak opnieuw verbinding met het vertrouwde wifinetwerk dat je eerder voor foutopsporing gebruikte.
2. Zet **Ontwikkelaarsopties → Draadloze foutopsporing** uit en aan. Verbind in adb toolbox met het actuele adres en de poort.

- HONOR Magic8 Pro (BKQ-N49)

- [HONOR Magic8 Pro-modellen en updates](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Bestanden ontbreken in onderhoudsmodus

Ondersteunde Magic UI- of MagicOS-versies verbergen persoonlijke gegevens van de eigenaar tijdens reparatie in onderhoudsmodus.

1. Na reparatie kan de eigenaar naar **My HONOR → Services → Meer → Apparaatreparatie → Onderhoudsmodus** gaan.
2. Maak eerst een back-up van bestanden die tijdens de reparatie zijn gemaakt en die je wilt bewaren. Schakel Onderhoudsmodus uit, voer de code voor schermvergrendeling in wanneer daarom wordt gevraagd en maak daarna opnieuw verbinding in adb toolbox.

- [HONOR-onderhoudsmodus: afsluiten en ondersteunde versies](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Hoe HONOR-onderhoudsmodus persoonlijke gegevens beschermt](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB is verbonden, maar de foutopsporingsmelding ontbreekt

MagicOS 7.0 met USB op **Alleen opladen**.

1. Controleer of **USB-foutopsporing** is ingeschakeld. Is **Audiobron** beschikbaar onder **Ontwikkelaarsopties → USB-configuratie selecteren**, selecteer die optie dan tijdelijk.
2. Controleer bij de melding of het je eigen computer is en tik op **Toestaan**. Bekijk de apparaatlijst en herstel na afloop de oorspronkelijke USB-modus.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### USB-foutopsporing gaat uit na verlaten van ontwikkelaarsopties of inactiviteit

1. Zet in **Ontwikkelaarsopties** **ADB-foutopsporing toestaan in alleen-opladenmodus** aan.
2. Zet **USB-foutopsporing** opnieuw aan en controleer of de computer de telefoon vindt.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### Draadloze foutopsporing ontbreekt in ontwikkelaarsopties

Sommige releases van EMUI 10–13, EMUI 15.0 en HarmonyOS 2–4, plus EMUI 14.2 op Mate X3.

1. Noteer het volledige buildnummer onder **Instellingen → Over de telefoon** en vergelijk het met de Huawei-gidsen hieronder.
2. Heeft die versie geen draadloze koppelschakelaar, dan adviseert Huawei USB-foutopsporing met een datakabel en computer.

- [Huawei-versies zonder schakelaar voor Draadloze foutopsporing](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Huawei Mate X3-informatie voor EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Ontwikkelaarsopties of USB-foutopsporing zijn niet beschikbaar in kindermodus

Kindermodus staat aan in Digitale balans op de Huawei-telefoon of -tablet.

1. Vraag de ouder of foutopsporing op dit apparaat is toegestaan.

- [Huawei-hulp bij problemen met de schakelaar voor USB-foutopsporing](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT toont geen Android-koppelcode

adb toolbox kan niet via ADB verbinden met HarmonyOS NEXT-telefoons. Deze apparaten gebruiken HDC voor foutopsporing.

1. Controleer de systeemversie bij **Instellingen → Over de telefoon**.
2. Gebeurt er niets als je in Zhuoyitong op **Ontwikkelaarsopties** tikt en is er geen zescijferige code, gebruik dan een Android-apparaat dat ADB ondersteunt.

- [Modellen en systeemversies](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modellen en productversies](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB- en HDC-ondersteuning per besturingssysteem](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC-foutopsporingsgids](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Huawei-gids voor HarmonyOS-appcompatibiliteit](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Het zoeken naar een koppelservice stopt als je naar Instellingen gaat

EMUI 9.0 of nieuwer met **App starten** in systeembeheer.

1. Open **Optimizer → App starten** en zoek adb toolbox.
2. Beheer de app handmatig en sta achtergrondgebruik toe. Ga terug naar adb toolbox en koppel.

- [Huawei-instellingen voor apps op de achtergrond](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### De telefoon schakelt bij zwakke wifi over op mobiele data en verbreekt de verbinding voor foutopsporing

De telefoon heeft **Wi-Fi+** in Instellingen.

1. Open meer opties onder **Instellingen → Wifi** en zoek **Wi-Fi+**.
2. Zet **Wi-Fi+** tijdelijk uit en maak opnieuw verbinding met het vertrouwde wifinetwerk dat je voor foutopsporing gebruikte. Zie zo nodig [hoe je opnieuw verbindt na het wisselen van wifi of een herstart](#adb-reconnect-after-network).

- [Huawei Wi-Fi+-gids](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Ontwikkelaarsopties werkt, maar apps en bestanden ontbreken

Onderhoudsmodus is actief op een Huawei-telefoon of -tablet. Sommige EMUI 12–15-apparaten bieden dit.

1. Na reparatie kan de eigenaar de melding **Onderhoudsmodus** openen en **Sluiten** kiezen. Een andere route is **My HUAWEI → Ondersteuning → Snelle services → Meer → Onderhoudsmodus**.
2. Maak vóór het verlaten van Onderhoudsmodus een back-up van bestanden die je wilt bewaren. Voer de pincode, het patroon of het wachtwoord voor schermvergrendeling in wanneer daarom wordt gevraagd en maak na het afsluiten van de modus opnieuw verbinding.

- [Beperkingen voor apps en bestanden in de onderhoudsmodus van Huawei](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Huawei-onderhoudsmodus en ondersteunde EMUI-versies](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite verbindt, maar de ADB-tool op de computer vindt de telefoon niet

Dit geldt als HiSuite via HDB is verbonden en de telefoon ook USB-foutopsporing ondersteunt.

1. HiSuites HDB-instelling staat los van **USB-foutopsporing**. Zet op de telefoon **USB-foutopsporing** aan in **Ontwikkelaarsopties**.
2. Controleer bij **USB-foutopsporing toestaan?** of het je eigen vertrouwde computer is en tik op **Toestaan**.

- [Huawei HiSuite-gids voor HDB- en ADB-verbindingen](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB werkt niet in alleen-opladenmodus

De telefoon draait op een versie van EMUI of HarmonyOS 4.x die ADB ondersteunt. Zoek in **Ontwikkelaarsopties** naar de instelling waarmee je ADB-foutopsporing toestaat wanneer de telefoon alleen oplaadt.

1. Zet in **Ontwikkelaarsopties** ADB-foutopsporing in **Alleen opladen** aan.
2. Controleer of **USB-foutopsporing** aanstaat.

- [Modellen en systeemversies](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [ADB-foutopsporing in alleen-opladenmodus](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### De telefoon vraagt toestemming bij de eerste APK-installatie via ADB

XOS 16 (Android 16).

1. Lees de melding **Installeren via USB** op de doeltelefoon. Controleer of je zelf de installatie startte.
2. Vertrouw je de APK-bron, bevestig dan op de telefoon. Ga terug naar adb toolbox voor het resultaat.

- Infinix HOT 60 Pro+ (X6886)

- [Beschikbaarheid van XOS 16 voor Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB is verbonden, maar de telefoon weigert APK-installatie

Model X678B met Android 14.

1. Controleer of de app in de appwinkel staat.
2. Is alleen een APK beschikbaar, haal die dan bij de uitgever. Open die in de bestandsbeheerder op de doeltelefoon. Blijft die geblokkeerd, lees dan de melding en vraag een geschikte versie aan de uitgever.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### De app stopt met zoeken naar een koppelservice als je naar Instellingen gaat

Stopt het zoeken zodra je naar Instellingen gaat, kijk dan in de batterijinstellingen of je **Hoog achtergrondenergieverbruik** of een instelling voor energiebeheer op de achtergrond kunt vinden. Sommige OriginOS 6-apparaten hebben deze optie ook.

1. Ga naar **Instellingen → Batterij** en open de instelling voor energiegebruik op de achtergrond. Geef adb toolbox toestemming om op de achtergrond te draaien en begin daarna opnieuw met koppelen.


<a id="iqoo-usb-simulated-touch"></a>

##### Gesimuleerde tikken via USB hebben geen effect

Sommige OriginOS- of Funtouch OS-telefoons hebben in **Ontwikkelaarsopties** een optie om tikken via USB te simuleren.

1. Zet **Gesimuleerde USB-aanrakingen** aan in **Ontwikkelaarsopties** en probeer opnieuw.
2. Herstel na afloop de oorspronkelijke instelling.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Ontwikkelaarsopties of USB-foutopsporing zijn niet beschikbaar op een beheerde telefoon

Wordt je telefoon beheerd met Kyocera Device Control 6.0, dan kan de beheerder Ontwikkelaarsopties of USB-foutopsporing uitschakelen. Dit kan ook gelden voor een DuraForce EX met Android 13–15.

1. Kun je **Ontwikkelaarsopties** helemaal niet openen, vraag de beheerder dan om **Foutopsporingsfuncties uitschakelen** (デバッグ機能の無効化) in Device Control te controleren.
2. Kun je alleen USB-foutopsporing niet inschakelen, vraag de beheerder dan om **USB-foutopsporing uitschakelen** (USB デバッグの無効化) onder USB-beperkingen te controleren.

- [Kyocera Device Control: ondersteunde apparaten en systemen](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kyocera Device Control 6.0-foutopsporingsbeleid](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### De computer ziet de tablet niet bij gebruik van beide USB-C-poorten

Zijn beide USB-C-poorten bezet, dan geeft de tablet voorrang aan de 10Gbps-zijpoort.

1. Koppel het accessoire van de andere USB-C-poort los. Laat alleen de computerkabel aangesloten.
2. Is de kabel naar de computer op de onderste poort aangesloten, sluit die dan aan op de USB-C-poort van 10 Gbps aan de zijkant. Controleer daarna of de tablet in de apparaatlijst van de computer staat.

- Lenovo Legion Tab (TB320FC)

- [Lenovo Legion Tab: USB-C-schema en poortvoorrang](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Een Flyme-telefoon verbindt, maar een actie wordt geweigerd

Zoek **Flyme-betalingsbeveiliging** in **Ontwikkelaarsopties**.

1. Blokkeert betalingsbeveiliging de actie, noteer dan de instelling en zet die tijdelijk uit. Betalingsbeveiliging is dan gepauzeerd.
2. Verbind opnieuw en herhaal de geblokkeerde actie. Herstel na afloop de oorspronkelijke instelling.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Ontwikkelaarsmodus staat aan, maar USB-foutopsporing ontbreekt

Android 11, systeemversie MAS_EPD305_L81B804_T44_V09.

1. Open op de e-reader **Instellingen → Appbeheer** en zet daar **USB-foutopsporing** aan.
2. Controleer of het apparaat op de computer verschijnt. Is het nog steeds niet te vinden, zie dan [USB-foutopsporing werkt niet meer](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Draadloze foutopsporing toont na herstart IP-adres maar geen poort

Dit kan op Android 15 gebeuren als je de telefoon opnieuw opstart nadat je USB-foutopsporing hebt gebruikt.

1. Zet op de doeltelefoon **Draadloze foutopsporing** uit en aan in **Ontwikkelaarsopties**.
2. Wacht tot adres en poort bij **IP-adres en poort** staan en verbind met de nieuwe poort.

- motorola edge 40 neo

- [Motorola Edge 40 Neo Android 15-handleiding](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### De app in Veilige map toont geen koppelmelding

Staat adb toolbox op Android 13, 14 of 16 in **Veilige map** van Moto Secure, controleer dan of die map meldingen verbergt.

1. Je kunt met een adb toolbox-kopie buiten Veilige map koppelen.
2. Wil je binnen Veilige map koppelen, ontgrendel die dan en open **Meldingsbeheer** via het menu. Open op nieuwere versies eerst **Meer instellingen**. Sta meldingen toe en koppel opnieuw.

- [Moto Secure-meldingen op Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Moto Secure-meldingen op Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Moto Secure-meldingen op Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### De koppelmelding ontbreekt met Moto Unplugged aan

Moto Unplugged verbergt meldingen op Android 14 en 16 uit het meldingenscherm.

1. Beëindig Moto Unplugged via snelle instellingen of de startschermwidget.
2. Heropen adb toolbox, koppel opnieuw en zoek de koppelmelding in het meldingenscherm.

- [Moto Unplugged-gids voor Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged-gids voor Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Batterijbesparing maakt het pictogram van adb toolbox grijs en verbergt de koppelmelding

Op Android 16 met **Maximale batterijbesparing** aan.

1. Houd in snelle instellingen **Batterijbesparing** ingedrukt. Kies **Standaard** of zet batterijbesparing tijdelijk uit.
2. Wacht totdat het app-pictogram weer normaal is, open adb toolbox en koppel.

- [Motorola Maximale batterijbesparing op Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### De verbinding valt alleen weg als het scherm uitgaat

Android 16.

1. Ga naar **Instellingen → Batterij → App-standbyoptimalisatie** en kies adb toolbox.
2. Zet automatische appoptimalisatie uit en **Standby-slaapoptimalisatie** op **Niet optimaliseren**. Zet het scherm uit en probeer opnieuw.

- moto g35 5G

- [Moto G35 5G-standbyoptimalisatie](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### De koppelmelding opent niet tijdens schermdelen

Model CPH2451 met OxygenOS 15.0.0.203.

1. Stop schermdelen en koppel opnieuw. Zie zonder melding [Code zichtbaar maar geen melding](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Foutopsporing valt kort weg bij vergrendelen of ontgrendelen

Android 16 met vaste poort 5555.

1. Wacht totdat de telefoon weer online is en ga dan verder met de onderbroken handeling.
2. Blijft die offline, verbind dan opnieuw in adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB-machtigingsproblemen

Op OnePlus Nord CE5 (OxygenOS 16.0.0) wordt een actie ondanks verbinding geweigerd. Op OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) kan **Machtigingscontrole** ontbreken.

1. Zoek in **Ontwikkelaarsopties** de onderstaande schakelaar en noteer de oorspronkelijke instelling.
2. Zet **Machtigingscontrole** uit of **Machtigingscontrole uitschakelen** of **Systeemoptimalisatie uitschakelen** tijdelijk aan, afhankelijk van het label.
3. Verbind opnieuw en herhaal de actie. Herstel na afloop de oorspronkelijke schakelaarstand.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Bestandsoverdracht werkt, maar de computer vindt geen USB-debugapparaat

De telefoon draait OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) en de computer Windows 10.

1. Zet zo mogelijk **Machtigingscontrole uitschakelen** tijdelijk aan in ontwikkelaarsopties. Herstart de telefoon en kies USB-modus **Bestandsoverdracht**.
2. Controleer de apparaatlijst. Herstel na autorisatie **Machtigingscontrole uitschakelen** naar de oorspronkelijke stand en controleer de verbinding.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Ontwikkelaarsopties ontbreekt na optimalisatie in Telefoonbeheer

1. Ga naar **Instellingen → Over het apparaat → Versie** en tik zeven keer op **Buildnummer**.
2. Ga terug naar **Ontwikkelaarsopties** en controleer of **Draadloze foutopsporing** is ingeschakeld.

- [OPPO-gids voor ontwikkelaarsopties](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### adb toolbox bereikt ondanks wifi geen ander apparaat

ColorOS 7 of nieuwer met netwerktoegang per app.

1. Ga naar **Instellingen → Mobiel netwerk** of **Simkaart en mobiele data**. Zoek vervolgens onder **Datagebruik** naar de instellingen voor netwerktoegang per app.
2. Zoek adb toolbox en geef de app toestemming om wifi te gebruiken. Kan de app het apparaat nog steeds niet vinden, zie dan [wat je kunt doen als de app naar een koppelservice blijft zoeken](#pairing-service-search).

- [OPPO-instellingen voor netwerktoegang per app](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP kan uitvallen na het verbreken van de verbinding of als het scherm uitgaat

Op sommige OPPO-telefoons kan de TCP/IP-poort uitvallen als de verbinding wordt verbroken of het scherm uitgaat. Als je daarna geen verbinding meer kunt maken, schakel TCP/IP dan opnieuw in.

1. Sluit de telefoon met een USB-kabel aan op de computer. Schakel TCP/IP opnieuw in via de stappen in [Draadloze foutopsporing inschakelen via een computer](open-wireless-debugging.md).
2. Ga terug naar adb toolbox en maak opnieuw verbinding met het apparaat.


<a id="oppo-adb-permissions"></a>

##### ADB-machtigingsproblemen

Wordt een handeling geweigerd, zoek dan **Machtigingscontrole** in **Ontwikkelaarsopties**.

1. Noteer de oorspronkelijke instelling. Zet **Machtigingscontrole** uit of **Machtigingscontrole uitschakelen** aan, afhankelijk van het label.
2. Verbind opnieuw en herhaal de geblokkeerde actie. Herstel na afloop de oorspronkelijke instelling.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Ontwikkelaarsopties verdwijnt na een scan door de beveiligingsapp

1. Open **Over de telefoon** en tik meerdere keren op de OS- of MIUI-versie.
2. Ga naar **Aanvullende instellingen → Ontwikkelaarsopties** en controleer **USB-foutopsporing**.
3. Wacht met opnieuw scannen of optimaliseren tot je klaar bent met foutopsporing.

- [Ontwikkelaarsopties verdwijnt na optimalisatie in de beveiligingsapp](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Koppelen mislukt direct na code-invoer

Controleer of MIUI-meldingsinstellingen **Weergavestijl van meldingen** bevatten.

1. Ga in de meldingsinstellingen naar **Weergavestijl van meldingen** en kies **Android** of de standaardstijl van Android.
2. Open het koppelvenster opnieuw en voer de nieuwe zes cijfers in de koppelmelding in.
3. Verbind in adb toolbox zodra een nieuwe vermelding onder **Draadloze foutopsporing → Gekoppelde apparaten** verschijnt.


<a id="poco-adb-permissions"></a>

##### De telefoon verbindt, maar Android blokkeert een actie

Zoek **USB-foutopsporing (beveiligingsinstellingen)** in **Ontwikkelaarsopties**.

1. Zet zowel **USB-foutopsporing** als **USB-foutopsporing (beveiligingsinstellingen)** aan.
2. Volg eventuele account- of simverificatiemeldingen.
3. Verbind opnieuw en herhaal de actie. Android kan privébestanden van andere apps nog steeds blokkeren.


<a id="poco-miui-debugging-account"></a>

##### De telefoon vraagt je om in te loggen of een simkaart te plaatsen

Sommige MIUI- of HyperOS-telefoons vragen je om in te loggen op een Xiaomi-account of een simkaart te plaatsen wanneer je **USB-foutopsporing (beveiligingsinstellingen)** of **Installeren via USB** inschakelt.

1. Houd de telefoon online. Volg de melding om je bij je Xiaomi-account aan te melden of controleer of de simkaart wordt herkend.
2. Ga terug naar **Ontwikkelaarsopties** en probeer dezelfde schakelaar opnieuw in te schakelen. Lukt dat nog steeds niet of blijft de melding over een tijdelijke beperking verschijnen, neem dan contact op met de klantenservice van Xiaomi.

- [Xiaomi-simbeperkingen voor USB-installatie](https://privacy.mi.com/security-pad-global/en_US/)

##### Gesimuleerde toetsaanslagen vanuit adb toolbox werken niet

Android 12 met **USB-foutopsporing (beveiligingsinstellingen)** in ontwikkelaarsopties.

1. Zet in ontwikkelaarsopties **USB-foutopsporing** en **USB-foutopsporing (beveiligingsinstellingen)** aan.
2. Voltooi gevraagde account- of simverificatie.
3. Herstart de telefoon, verbind in adb toolbox opnieuw en probeer de toets.

- POCO F3

- [Android-gids voor apparaatfoutopsporing](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Draadloze foutopsporing verbindt, maar een actie wordt geweigerd

Android 13 (realme UI 4.0) met **Machtigingscontrole uitschakelen** in ontwikkelaarsopties.

1. Blader in **Ontwikkelaarsopties** naar **Apps** en zet onderaan **Machtigingscontrole uitschakelen** aan.
2. Ga terug naar adb toolbox en probeer opnieuw. Herstel de oorspronkelijke instelling na afloop.

- realme GT 2 Pro

- [realme GT 2 Pro Android 13-notities](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### De telefoon laadt na een update alleen via USB op

Op REDMAGICOS10.0.6MR1_EU kan dit met USB-foutopsporing aan gebeuren zonder USB-moduskeuze.

1. Bewaar je werk, schakel de telefoon volledig uit en zet die met de aan/uit-knop weer aan.
2. Blijft dit gebeuren, controleer dan bij **Systeemupdate** of er een nieuwere versie beschikbaar is.

- REDMAGIC 9S Pro (NX769J)

- [Officiële versie-informatie van REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Het zoeken naar apparaten stopt als het scherm uitgaat en werkt weer zodra het scherm aan is

HyperOS OS4.0.5 (Android 16).

1. Activeer de doeltelefoon en controleer actueel IP-adres en verbindingspoort op het hoofdscherm **Draadloze foutopsporing**.
2. Is het apparaat nog gekoppeld, voer die gegevens dan in adb toolbox in en verbind opnieuw.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Gepland afsluiten onderbreekt foutopsporing

Valt de verbinding elke dag op dezelfde tijd weg, controleer dan gepland afsluiten.

1. Ga naar **Instellingen → Batterij → Aanvullende functies → Gepland in-/uitschakelen** en bekijk de afsluittijd.
2. Stel de uitschakeltijd in op een tijdstip nadat je klaar bent met foutopsporing. Staat de telefoon al uit, zet die dan aan en ontgrendel die. Controleer **Draadloze foutopsporing** en maak opnieuw verbinding.

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G-probleemoplossing voor gepland uitschakelen](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Gesimuleerde toetsaanslagen vanuit adb toolbox werken niet

Android 12 met **USB-foutopsporing (beveiligingsinstellingen)** in ontwikkelaarsopties.

1. Zet in ontwikkelaarsopties **USB-foutopsporing** en **USB-foutopsporing (beveiligingsinstellingen)** aan.
2. Voltooi gevraagde account- of simverificatie.
3. Herstart de telefoon, verbind in adb toolbox opnieuw en probeer de toets.

- Redmi K40

- [Android-gids voor apparaatfoutopsporing](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### De telefoon vraagt je om in te loggen of een simkaart te plaatsen

Sommige MIUI- of HyperOS-telefoons vragen je om in te loggen op een Xiaomi-account of een simkaart te plaatsen wanneer je **USB-foutopsporing (beveiligingsinstellingen)** of **Installeren via USB** inschakelt.

1. Houd de telefoon online. Volg de melding om je bij je Xiaomi-account aan te melden of controleer of de simkaart wordt herkend.
2. Ga terug naar **Ontwikkelaarsopties** en probeer dezelfde schakelaar opnieuw in te schakelen. Lukt dat nog steeds niet of blijft de melding over een tijdelijke beperking verschijnen, neem dan contact op met de klantenservice van Xiaomi.

- [Xiaomi-simbeperkingen voor USB-installatie](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Ontwikkelaarsopties opent helemaal niet

Een door een organisatie beheerde Samsung-telefoon met Android 11 of nieuwer.

1. Vraag de beheerder of Knox Guard ADB en ontwikkelaarsmodus heeft uitgeschakeld.

- [Samsung Knox Guard-foutopsporingsbeleid](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Auto Blocker verhindert foutopsporing

One UI 6.0 of nieuwer. Controleer Auto Blocker op Galaxy S23 Ultra als beide foutopsporingsschakelaars grijs zijn.

1. Open **Instellingen → Beveiliging en privacy → Auto Blocker** en controleer of die aanstaat.
2. Zet **Auto Blocker** alleen op je eigen apparaat uit en gebruik een vertrouwd netwerk met vertrouwde apparaten. Zet in **Ontwikkelaarsopties** de benodigde foutopsporing aan. Zet Auto Blocker na afloop weer aan.
3. Werkte foutopsporing eerst wel, maar wordt die later geblokkeerd, controleer dan of **Automatisch inschakelen** aanstaat. Op One UI 8.5 of nieuwer kan Auto Blocker zichzelf na ongeveer 30 minuten opnieuw inschakelen als deze instelling aanstaat.
4. Kun je de schakelaar op een school- of bedrijfsapparaat niet wijzigen, vraag dan de beheerder de Auto Blocker-instellingen te controleren.

- [Modellen en One UI-versies](https://www.samsung.com/us/support/answer/ANS10001639/)
- [One UI-updateaankondiging en ondersteunde modellen](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Auto Blocker en USB-beperkingen](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Samsung Auto Blocker: automatisch herinschakelen na 30 minuten](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Samsung Auto Blocker-beleid voor beheerde apparaten](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### De telefoon toont een koppelcode, maar de melding heeft geen invoerveld

1. Ga naar **Instellingen → Meldingen → Geavanceerde instellingen** en zet **Meldingscategorieën voor elke app beheren** aan.
2. Ga naar **Instellingen → Apps → adb toolbox → Meldingen → Meldingscategorieën** en zet **Ontdek draadloos koppelen** aan. Koppel opnieuw. Zie zo nodig [Code zichtbaar maar geen melding](#pairing-notification-missing).

- [Samsung-meldingscategorie-instellingen](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox in Veilige map toont geen koppelmelding

adb toolbox is in Samsungs **Veilige map** geïnstalleerd.

1. Ga naar **Veilige map → Meer opties → Instellingen → Meldingen → App-meldingen** en controleer of adb toolbox meldingen mag tonen.
2. Verdwijnen meldingen alleen bij een vergrendelde map, ontgrendel die dan, open adb toolbox daarbinnen en koppel opnieuw.

- [Samsung Veilige map-meldingsproblemen](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Door Niet storen verschijnt de koppelmelding niet in het meldingenscherm

**Niet storen** staat op **Alles verbergen** of verbergt meldingen uit het paneel.

1. Houd **Niet storen** ingedrukt in snelle instellingen en open **Toegestaan tijdens Niet storen → App-meldingen**.
2. Voeg adb toolbox toe aan de apps die meldingen mogen tonen en begin daarna met koppelen.

- [Samsung Niet storen-meldingsinstellingen](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox stopt met zoeken naar apparaten als je naar Instellingen gaat

1. Ga naar **Instellingen → Batterij → Limieten achtergrondgebruik → Apps in diepe slaap**.
2. Staat adb toolbox in die lijst, haal de app er dan uit en open die opnieuw om te koppelen. Kan de app het apparaat nog steeds niet vinden, zie dan [wat je kunt doen als de app naar een koppelservice blijft zoeken](#pairing-service-search).

- [Samsung-instellingen voor apps in diepe slaap](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### De telefoon start opnieuw op als die niet wordt gebruikt en verbreekt de verbinding voor foutopsporing

Controleer bij spontane herstarts **Herstarten indien nodig** of **Gepland herstarten** onder apparaatonderhoud.

1. Open **Instellingen → Apparaatonderhoud → Automatische optimalisatie → Automatisch herstarten**.
2. Zet **Herstarten indien nodig** tijdelijk uit tijdens foutopsporing of plan de herstart later.
3. Ontgrendel na een herstart de telefoon, controleer **Draadloze foutopsporing** en verbind opnieuw.

- [Samsung-gids voor automatische optimalisatie en herstart](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Foutopsporing valt weg na invoer van de schermpincode

Android 16 via USB of een vaste wifipoort.

1. Ontgrendel de telefoon en wacht totdat het startscherm verschijnt. Maak daarna opnieuw verbinding in adb toolbox.
2. Ga verder zodra het apparaat weer online is.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Samsung Galaxy S21 FE-modellen en Android 16-handleiding](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Apps of bestanden ontbreken in onderhoudsmodus

One UI 5 of nieuwer.

1. Na de reparatie kan de eigenaar naar **Instellingen → Apparaatonderhoud → Onderhoudsmodus** gaan en kiezen om de modus te verlaten en de telefoon opnieuw op te starten. Bevestig je identiteit wanneer daarom wordt gevraagd.
2. Keer na herstart terug naar het eigenaarsaccount en controleer de oorspronkelijke apps en bestanden in adb toolbox.

- [Handleiding voor de onderhoudsmodus van Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Bestanden uit een tweede exemplaar van een chatapp zijn niet te vinden in adb toolbox

Op Galaxy Note10+ met Android 11 worden via **Dual Messenger** gedownloade bestanden apart opgeslagen.

1. Ga op de telefoon naar **Mijn bestanden → Interne opslag → DualApp → DCIM** en open de map van de chatapp.
2. Kun je met Mijn bestanden kopiëren of delen, bewaar de items dan in een gewone map zoals **Download** onder het eigenaarsaccount en controleer adb toolbox.

- Samsung Galaxy Note10+

- [Samsung Dual Messenger-gids](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Screenshots mislukken in meerdere apps op een beheerd Samsung-apparaat

Android 8 of nieuwer met Knox Manage, waarbij de beheerder het maken van screenshots heeft uitgeschakeld.

1. Open enkele gewone schermen op de telefoon of in het werkprofiel en probeer Androids ingebouwde screenshotcombinatie.
2. Meldt de telefoon dat de beheerder screenshots heeft beperkt, vraag de beheerder dan om de instelling voor screenshots in Knox Manage te controleren.

- [Samsung Knox Manage-instellingen voor screenshots](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Foutopsporing valt weg bij USB aansluiten of moduswijziging

Op een Galaxy S20 (One UI 5.1, Android 13) kan de verbinding wegvallen wanneer je de telefoon op een computer aansluit. Op een Galaxy S23 (One UI 9, Android 17) kan dit gebeuren wanneer je de USB-modus op **Bestandsoverdracht** zet.

1. Wacht totdat de telefoon in de apparaatlijst terugkomt.
2. Verbind opnieuw voordat je verdergaat.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Samsung One UI 9-versie-informatie](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX sluit als je een computer aansluit voor foutopsporing

De telefoon gebruikt DeX op een DeX Station-dock.

1. Wil je DeX blijven gebruiken, verbind de telefoon en het apparaat waarmee je debugt dan met hetzelfde vertrouwde netwerk.
2. Ga via wifi verder als de telefoon draadloze foutopsporing ondersteunt.

- [Samsung DeX Station-foutopsporingsgids](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### De telefoon laadt na een uur vergrendeling alleen via USB op

One UI 7 met **USB-verbindingen blokkeren bij vergrendeling** aan. Deze instelling beperkt nieuwe USB-verbindingen na een uur vergrendeling.

1. Ontgrendel eerst als Android vraagt te ontgrendelen en opnieuw te verbinden.
2. Sluit de telefoon opnieuw aan op de computer en controleer of USB-foutopsporing weer werkt.

- [Samsung One UI 7-USB-beperkingen bij vergrendeling](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Het zoeken naar een koppelservice stopt in de energiebesparingsmodus

De energiebesparingsinstelling **長エネスイッチ** staat aan.

1. Zet **長エネスイッチ** tijdelijk uit en blijf op hetzelfde wifinetwerk.
2. Ga terug naar adb toolbox en koppel opnieuw.

- AQUOS sense8

- [AQUOS sense8-energiebesparingsinstellingen](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### De telefoon schakelt uit na verwijderen uit het laaddock

Android 14, met **USB Power Saving** (USB-energiebesparing) ingesteld om de telefoon automatisch uit te schakelen nadat de externe voeding is losgekoppeld.

1. Zet de telefoon aan en ontgrendel die. Ga naar **Instellingen → Batterij → USB Power Saving** (USB-energiebesparing).
2. Controleer de instelling **Automatic power OFF** (automatisch uitschakelen) voor na het loskoppelen van de voeding. Heb je die zelf ingesteld, verleng dan de wachttijd of schakel die uit. Maak daarna opnieuw verbinding in adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro USB Power Saving-gids](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal USB Power Saving-gids](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Het zoeken naar een koppelservice stopt als je naar Instellingen gaat terwijl STAMINA aanstaat

Deze stappen gelden als STAMINA aanstaat en je batterijinstellingen per app kunt aanpassen.

1. Ga naar **Instellingen → Apps → adb toolbox → Batterijgebruik van app**.
2. Zet **Achtergrondgebruik toestaan** aan, kies **Onbeperkt** en keer terug om te koppelen.

- [Sony STAMINA-instellingen](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony-instellingen voor batterijgebruik per app](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### De telefoon vraagt welke USB-modus je wilt gebruiken

1. Behoud de huidige modus en sluit het venster.
2. Controleer bij **USB-foutopsporing toestaan?** of het om je eigen computer gaat voordat je toestemming geeft.
3. Controleer of de telefoon nog in de apparaatlijst van de computer staat.

- [Xperia USB-verbindingsgids](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Geen buildnummer en bevestigen opent ontwikkelaarsopties niet

Android 11 met **SVN** onder **Softwaregegevens**.

1. Ga naar **Instellingen → Over de telefoon → Softwaregegevens** en markeer **SVN**.
2. Druk herhaaldelijk op de linker schermtoets tot ontwikkelaarsmodus aanstaat. Ga terug en zoek **Ontwikkelaarsopties**.

- TCL FLIP Go (4058W)

- [Officiële TCL FLIP Go-modellen en ondersteuning](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Het zoeken naar een koppelservice stopt als het scherm uitgaat

Jelly 2 (Android 11) of Jelly Star (Android 13). Hielp batterijoptimalisatie niet, controleer dan de twee onderstaande instellingen.

1. Ga naar **Instellingen → DuraSpeed** en sta adb toolbox op de achtergrond toe.
2. Controleer onder **Instellingen → Slimme assistentie → Appblokkering** of adb toolbox niet geblokkeerd is en koppel opnieuw.

- [Handleiding voor apps op de achtergrond in Android 11](https://www.unihertz.com/products/jelly-2)
- [Handleiding voor apps op de achtergrond in Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Het zoeken naar apparaten stopt als je Instellingen opent of het scherm uitgaat

OriginOS met achtergrondenergiebeheer onder Batterij.

1. Stopt adb toolbox met zoeken, ga dan naar **Instellingen → Batterij → Achtergrondenergiebeheer**, kies adb toolbox en sta hoger achtergrondverbruik toe.
2. Verbreekt **Slaapmodus** ook de wifiverbinding, zet die modus dan tijdelijk uit onder **Instellingen → Batterij**. Maak opnieuw verbinding met wifi en verbind daarna opnieuw in adb toolbox.

- [vivo-achtergrondenergie- en netwerkinstellingen](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo-wifiverlies in slaapmodus](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Foutopsporing valt weg bij wisselen naar mobiele data

OriginOS met **Automatisch datanetwerk wisselen** aan in **Netwerkassistent**.

1. Zet onder **Instellingen → WLAN → Netwerkassistent** de optie **Automatisch datanetwerk wisselen** tijdelijk uit. Maak opnieuw verbinding met het oorspronkelijke wifinetwerk en verbind daarna opnieuw in adb toolbox.

- [vivo-probleemoplossing voor automatisch netwerkwisselen](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Screenshots van het wachtwoordscherm zijn zwart

OriginOS 4 (Android 14) met beveiligde invoer of screenshot- en opnamebescherming aan.

1. Voer het wachtwoord op de telefoon in. Maak pas een screenshot nadat je het wachtwoordscherm hebt verlaten.

- vivo S18

- [vivo S18-systeemspecificaties](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### Gesimuleerde tikken via USB hebben geen effect

Sommige OriginOS- of Funtouch OS-telefoons hebben in **Ontwikkelaarsopties** een optie om tikken via USB te simuleren.

1. Zet **Gesimuleerde USB-aanrakingen** aan in **Ontwikkelaarsopties** en probeer opnieuw.
2. Herstel na afloop de oorspronkelijke instelling.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Ontwikkelaarsopties verdwijnt na een scan door de beveiligingsapp

1. Open **Over de telefoon** en tik meerdere keren op de OS- of MIUI-versie.
2. Ga naar **Aanvullende instellingen → Ontwikkelaarsopties** en controleer **USB-foutopsporing**.
3. Wacht met opnieuw scannen of optimaliseren tot je klaar bent met foutopsporing.

- [Modellen en systeemversies](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Functies van de Xiaomi-beveiligingsapp](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Ontwikkelaarsopties is na optimalisatie verborgen](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Ontwikkelaarsopties vinden](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Koppelen mislukt direct na code-invoer

Controleer of MIUI-meldingsinstellingen **Weergavestijl van meldingen** bevatten.

1. Ga in de meldingsinstellingen naar **Weergavestijl van meldingen** en kies **Android** of de standaardstijl van Android.
2. Open het koppelvenster opnieuw en voer de nieuwe zes cijfers in de koppelmelding in.
3. Verbind in adb toolbox zodra een nieuwe vermelding onder **Draadloze foutopsporing → Gekoppelde apparaten** verschijnt.


<a id="xiaomi-network-switching"></a>

##### Foutopsporing valt weg bij netwerkwisseling

Controleer **Netwerkwisseling** als de verbinding bij netwerkwisseling wegviel.

1. Ga naar **Instellingen → Wifi → Netwerkversnelling** en zoek **Netwerkwisseling**.
2. Zet **Netwerkwisseling** tijdelijk uit en maak opnieuw verbinding met het vertrouwde wifinetwerk dat je voor foutopsporing gebruikt. Lukt verbinden nog steeds niet, zie dan [hoe je opnieuw verbindt na het wisselen van wifi of een herstart](#adb-reconnect-after-network).

- [Xiaomi-gids voor netwerkwisseling](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Gesimuleerde toetsaanslagen vanuit adb toolbox werken niet

Android 12 met **USB-foutopsporing (beveiligingsinstellingen)** in ontwikkelaarsopties.

1. Zet in ontwikkelaarsopties **USB-foutopsporing** en **USB-foutopsporing (beveiligingsinstellingen)** aan.
2. Voltooi gevraagde account- of simverificatie.
3. Herstart de telefoon, verbind in adb toolbox opnieuw en probeer de toets.

- Mi 11X

- [Android-gids voor apparaatfoutopsporing](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### De telefoon verbindt, maar Android blokkeert een actie

Zoek **USB-foutopsporing (beveiligingsinstellingen)** in **Ontwikkelaarsopties**.

1. Zet zowel **USB-foutopsporing** als **USB-foutopsporing (beveiligingsinstellingen)** aan.
2. Volg eventuele account- of simverificatiemeldingen.
3. Verbind opnieuw en herhaal de actie. Android kan privébestanden van andere apps nog steeds blokkeren.
4. Werken gesimuleerde toetsen nog niet, herstart dan de telefoon, verbind opnieuw en probeer nogmaals.


<a id="miui-debugging-sim-account"></a>

##### De telefoon vraagt je om in te loggen of een simkaart te plaatsen

Sommige MIUI- of HyperOS-telefoons vragen je om in te loggen op een Xiaomi-account of een simkaart te plaatsen wanneer je **USB-foutopsporing (beveiligingsinstellingen)** of **Installeren via USB** inschakelt.

1. Houd de telefoon online. Volg de melding om je bij je Xiaomi-account aan te melden of controleer of de simkaart wordt herkend.
2. Ga terug naar **Ontwikkelaarsopties** en probeer dezelfde schakelaar opnieuw in te schakelen. Lukt dat nog steeds niet of blijft de melding over een tijdelijke beperking verschijnen, neem dan contact op met de klantenservice van Xiaomi.

- [Xiaomi-simbeperkingen voor USB-installatie](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Openen van een dubbele app start de oorspronkelijke app

MIUI of HyperOS met **Dubbele apps** aan.

1. Tik op het startscherm van de telefoon op het apppictogram met de markering voor Dubbele apps.
2. Controleer voordat je verdergaat of je in het tweede exemplaar bij het juiste account bent aangemeld.

- [Xiaomi Dubbele apps-gids](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Hoe Android apps voor verschillende gebruikers start](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB is verbonden, maar USB-installatie wordt geblokkeerd

MIUI met aparte **Installeren via USB**-schakelaar in **Ontwikkelaarsopties** en INSTALL_FAILED_USER_RESTRICTED.

1. Controleer of je de bron van de APK vertrouwt. Ontgrendel de telefoon en kijk of er een installatieverzoek op bevestiging wacht.
2. Zet **Installeren via USB** zo nodig aan en probeer opnieuw. Installeren vanuit de oorspronkelijke winkel kan ook.
3. Vraagt de telefoon je bij het inschakelen van **Installeren via USB** om in te loggen of je simkaart te verifiëren, zie dan [De telefoon vraagt je om in te loggen of een simkaart te plaatsen](#miui-debugging-sim-account).

- [Xiaomi-beperkingen voor USB-installatie](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Kies een besturingssysteem

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### De firewall blokkeert de draadloze verbinding

Controleer **Firewall** als je wifi- of achtergrondnetwerktoegang voor adb toolbox hebt beperkt.

1. Open de CalyxOS-firewall, sta het huidige netwerk voor adb toolbox toe en koppel opnieuw.

- [Apps netwerktoegang geven in de CalyxOS-firewall](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### USB-foutopsporing start niet bij vergrendeling

Standaard USB-instellingen beperken nieuwe USB-apparaten bij vergrendeling. Accepteert een vergrendelde Fairphone 5 ze toch, werk dan bij naar CalyxOS 6.4.1 of nieuwer.

1. Ontgrendel de telefoon en sluit die opnieuw aan op je computer.
2. Laadt die ontgrendeld nog alleen op, controleer dan onder **Instellingen → Beveiliging en privacy → USB beperken** of verbindingen altijd worden geweigerd. Zijn verbindingen toegestaan maar ontbreekt een melding, zie dan [Geen melding “USB-foutopsporing toestaan?”](#usb-authorization-missing).

- [Standaard CalyxOS-USB-beperkingen](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5-USB-verbindingsbeperkingen](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### De snelle instelling voor draadloze foutopsporing is verdwenen

De tegel kan na bijwerken naar Android 17 verdwijnen.

1. Ga naar **Instellingen → Systeem → Ontwikkelaarsopties** en zet **Draadloze foutopsporing** aan.

- [Android-instellingen voor draadloze foutopsporing](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### adb toolbox vindt het apparaat niet na uitschakelen van de netwerkmachtiging

Zonder de machtiging **Netwerk** kan adb toolbox zelfs via een lokaal adres geen verbinding maken met je eigen telefoon.

1. Open in de Android-instellingen **App-info** voor adb toolbox, schakel **Netwerk** in en koppel opnieuw. Kan de app het apparaat nog steeds niet vinden, zie dan [wat je kunt doen als de app naar een koppelservice blijft zoeken](#pairing-service-search).

- [GrapheneOS-netwerkmachtiging](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### De telefoon laadt ook na het ontgrendelen alleen op via USB

Controleer of **USB-C-poort** op **Alleen opladen** staat.

1. Controleer de modus onder **Instellingen → Beveiliging → Exploitbescherming → USB-C-poort**.
2. Kies voor USB-foutopsporing de standaardoptie **Alleen opladen bij vergrendeling**. Ontgrendel de telefoon voordat je die op je eigen computer aansluit. Verschijnt er geen verzoek om toestemming, zie dan [Geen melding “USB-foutopsporing toestaan?”](#usb-authorization-missing).

- [GrapheneOS USB-C-poortinstellingen](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## Problemen met draadloos koppelen


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### Draadloze foutopsporing ontbreekt

1. Koppelen met code vereist Android 11 of nieuwer op een telefoon. Controleer de versie bij **Instellingen → Over de telefoon** en zoek **Draadloze foutopsporing** in **Ontwikkelaarsopties**.
2. Deelt je telefoon alleen een hotspot of gebruikt die Ethernet, verbind dan eerst met een vertrouwd wifinetwerk. Is de schakelaar zichtbaar maar onbruikbaar, bekijk dan [De foutopsporingsschakelaar is grijs](#debugging-switch-blocked).
3. Heeft je telefoon deze schakelaar niet, [schakel draadloze foutopsporing dan via een computer in](open-wireless-debugging.md).

- [Android-gids voor draadloze foutopsporing](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### adb toolbox blijft naar een koppelservice zoeken

1. Open op het apparaat waarmee je verbinding wilt maken **Apparaat koppelen met koppelcode** en laat het venster open. Ga op de telefoon waarop adb toolbox draait naar Instellingen en geef de app toestemming om op de achtergrond te draaien. Tik op Android 17 of nieuwer op **Toestaan** als Android om toegang tot het lokale netwerk vraagt. Heb je die toegang eerder geweigerd, schakel die dan in bij **Machtigingen** voor adb toolbox in Instellingen.
2. Maak je verbinding met een ander apparaat, verbind beide apparaten dan met hetzelfde vertrouwde wifinetwerk. Blokkeert het gastnetwerk verbindingen tussen apparaten, kies dan een ander netwerk.
3. Staat adb toolbox al onder **Gekoppelde apparaten**, bekijk dan [opnieuw verbinden zonder koppelen](#adb-paired-no-connection).

- [Android-gids voor draadloze foutopsporing](https://developer.android.com/tools/adb#wireless)
- [Android-machtigingen voor lokale netwerken](https://developer.android.com/privacy-and-security/local-network-permission)
- [Routergids voor clientisolatie](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### De koppelcode is zichtbaar, maar er is geen melding

1. Ontgrendel de telefoon en trek het meldingenscherm omlaag om de koppelmelding van adb toolbox te zoeken. Staat **Afkoelperiode voor meldingen** aan, dan verschijnt de melding mogelijk alleen in het meldingenscherm.
2. Ga op Android 13 of nieuwer naar **Instellingen → Apps → adb toolbox → Meldingen**, sta meldingen toe en koppel opnieuw.
3. Open adb toolbox opnieuw als je die zojuist stopte. Ontgrendel de privéruimte of hervat het werkprofiel als de app daarin staat. Stop schermdelen als dat de melding verbergt en koppel opnieuw.

- [Android 13-meldingsmachtigingen](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Schermdelen in Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### De koppelcode verloopt of wordt direct na het invoeren geweigerd

1. Ga terug naar **Draadloze foutopsporing** en open het koppelvenster opnieuw.
2. Laat het venster open. Voer bij koppelen van je eigen telefoon de nieuwe zes cijfers in de melding in. Ontbreekt die, bekijk dan [Code zichtbaar maar geen melding](#pairing-notification-missing). Werk bij een ander apparaat code en koppelpoort in het adb toolbox-formulier bij.
3. Verdwijnt het koppelvenster wanneer je Instellingen sluit of verlaat, open het dan opnieuw en volg de stappen voor [je eigen telefoon](local-connection.md#section-2) of [een ander apparaat](remote-connection.md#section-2).

- [Android-instructies voor draadloos koppelen](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Als de verbinding wegvalt


<a id="adb-background-disconnect"></a>

### Het apparaat valt weg bij schermvergrendeling of als de app naar de achtergrond gaat

1. Ontgrendel de telefoon. Controleer of die met wifi is verbonden en of **Draadloze foutopsporing** is ingeschakeld. Maak daarna opnieuw verbinding.
2. Valt de verbinding direct weg zodra je adb toolbox verlaat, sta de app dan toe om op de achtergrond te draaien via de batterijinstellingen.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Je wisselde van wifinetwerk of herstartte de telefoon

1. Ontgrendel bij Androids ingebouwde draadloze foutopsporing het apparaat en verbind met wifi. Open **Draadloze foutopsporing** en verbind met het actuele IP-adres en de verbindingspoort.
2. Gebruik je vaste poort 5555 om verbinding te maken met een ander apparaat, controleer dan na het wisselen van wifinetwerk het nieuwe IP-adres van dat apparaat. Na een herstart moet je de poort meestal opnieuw inschakelen. Heb je de poort via koppelen met een melding ingeschakeld, zie dan [opnieuw verbinding maken met je eigen telefoon](local-connection.md#tcpip-reconnect). Heb je een computer gebruikt, volg dan de [stappen voor het inschakelen via een computer](open-wireless-debugging.md#after-restart).

- [Android-probleemoplossing voor draadloze foutopsporing](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Het apparaat is gekoppeld maar verbindt niet

1. Staat adb toolbox nog onder **Gekoppelde apparaten**, gebruik dan het huidige IP-adres en de verbindingspoort uit **Draadloze foutopsporing**. Bekijk [je eigen telefoon opnieuw verbinden](local-connection.md#connection-check) of [een ander apparaat opnieuw verbinden](remote-connection.md#already-paired).
2. Mislukt het alleen met VPN, controleer dan of de VPN lokale netwerktoegang toestaat.
3. Koppel opnieuw als je een autorisatiefout ziet of de oude koppeling ontbreekt. Heb je de appgegevens van adb toolbox gewist, verwijder dan eerst de oude koppeling op de doeltelefoon voordat je opnieuw koppelt.

- [Android-probleemoplossing voor draadloze foutopsporing](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## ADB-machtigingsproblemen


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### De foutopsporingsschakelaar is grijs

1. Ga vanuit een gast- of ander gebruikersprofiel terug naar het eigenaarsprofiel voordat je **Ontwikkelaarsopties** opent.
2. Wordt de telefoon beheerd door een ouder, school of bedrijf, vraag dan de ouder of beheerder of foutopsporing mag worden ingeschakeld.

- [Beperkingen voor apparaatbeheer in Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Family Link-instellingen voor Android-apparaten](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Het apparaat is verbonden, maar een handeling wordt geweigerd

1. Kun je alleen apps met een aktetaspictogram niet bedienen, vraag je beheerder dan of foutopsporing in het werkprofiel is toegestaan.
2. Kun je een systeemapp niet uitschakelen of verwijderen, zoek dan **Uitschakelen** of **Verwijderen** onder **Instellingen → Apps**. Zie bij bestands- of screenshotproblemen [Bestanden openen niet of screenshots zijn zwart](#adb-files-and-screenshots).
3. Werken cijfers maar geen Chinese tekens of emoji, ga dan terug naar **Tekstinvoermodus (standaard)** in adb toolbox en voer de tekst opnieuw in.

- [Android-werkprofielbeperkingen voor foutopsporing](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Bestanden openen niet of screenshots zijn zwart

1. Heb je de telefoon net opnieuw opgestart, ontgrendel die dan één keer voordat je gedeelde opslag probeert te openen. Staan de bestanden bij een andere gebruiker of in een werkprofiel, open dan in dat profiel de app waarin de bestanden zijn gemaakt en deel of exporteer ze als het systeem dat toestaat. Wisselen van gebruiker geeft ADB niet automatisch toegang tot de bestanden van die gebruiker.
2. Op Android 11 of nieuwer kan **Lokale bestanden** in adb toolbox de map `Android/data` van een andere app niet openen. Exporteer benodigde bestanden vanuit de oorspronkelijke app.
3. Maak bij een zwart screenshot een screenshot van het startscherm ter controle. Treft het alleen één scherm, gebruik dan zo mogelijk de deel- of exportoptie van die app.

- [Android-screenshotbeperkingen voor beveiligde vensters](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android-opslagbeperkingen tussen gebruikersprofielen](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### Een APK kan niet worden geïnstalleerd of bijgewerkt

1. Zoek hieronder de foutcode die adb toolbox toont. Vraagt de telefoon je om de installatie te bevestigen, controleer dan eerst de appnaam en waar de APK vandaan komt.

<a id="apk-signature-mismatch"></a>

#### Handtekeningen komen niet overeen

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

De APK heeft een andere handtekening dan de geïnstalleerde app. Werk de app bij via de oorspronkelijke appwinkel of vraag de uitgever om een APK met dezelfde handtekening. Moet je de app eerst verwijderen, maak dan vooraf een back-up van de appgegevens.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Onverenigbare Android-versie

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK betekent dat het installatiebestand een nieuwere Android-versie vereist. Kies een versie die het huidige systeem op je telefoon ondersteunt. DEPRECATED_SDK_VERSION betekent dat Android een app blokkeert die voor een oudere Android-versie is gemaakt. Haal een nieuwere versie bij de uitgever van de app.

<a id="apk-missing-split"></a>

#### Onvolledige installer

- `INSTALL_FAILED_MISSING_SPLIT`

De app vereist meerdere installatiebestanden en er ontbreekt minstens één. Installeer vanuit de oorspronkelijke winkel of vraag een complete installer aan de uitgever.

<a id="apk-version-downgrade"></a>

#### Een oudere APK kan de geïnstalleerde versie niet vervangen

- `INSTALL_FAILED_VERSION_DOWNGRADE`

De APK is ouder dan de geïnstalleerde versie. Gebruik dezelfde of een nieuwere versie.

<a id="apk-verification-failed"></a>

#### Installatieverificatie mislukt

- `INSTALL_FAILED_VERIFICATION_FAILURE`

De installer kwam niet door Android-verificatie. Lees de telefoonmelding en haal de APK uit de oorspronkelijke winkel of bij de uitgever.

<a id="apk-install-confirmation-cancelled"></a>

#### Installatie geweigerd

- `INSTALL_FAILED_ABORTED: User rejected permissions`

De installatie is op de telefoon geweigerd. Ontgrendel de telefoon en probeer het opnieuw. Controleer de appnaam voordat je de installatie bevestigt.

- [Android-regels voor app-updates](https://developer.android.com/google/play/app-updates)
- [Minimale Android-versie voor een app](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14-beperkingen voor oudere apps](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Vereisten voor split-APK’s van Android App Bundles](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect](https://support.google.com/googleplay/answer/2812853)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## USB-foutopsporing werkt niet meer


<a id="usb-authorization-missing"></a>

### Geen melding “USB-foutopsporing toestaan?”

1. Ontgrendel de telefoon en zet **USB-foutopsporing** aan in **Ontwikkelaarsopties**. Een al geautoriseerde computer geeft mogelijk geen nieuwe melding. Toont Open Wireless Debugging op de computer **Ready**, dan kun je doorgaan.
2. Koppel USB-accessoires zoals sticks of toetsenborden los. Vraag bij een beheerde telefoon en grijze schakelaar de beheerder of USB-gegevensoverdracht toegestaan is.


<a id="usb-locked-charge-only"></a>

### De telefoon laadt alleen op als die vergrendeld is

1. Ontgrendel de telefoon en controleer of de computer die ziet.


<a id="usb-mode-disconnect"></a>

### De verbinding valt weg na wijziging van USB-modus

1. Ontgrendel de telefoon en stel de USB-modus weer in zoals die stond voordat de verbinding wegviel.
2. Controleer bij de autorisatiemelding of het je eigen computer is en tik op **Toestaan**. Zie zonder melding [Geen melding “USB-foutopsporing toestaan?”](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Bekijk [de stappen voor probleemoplossing in de tv-gids](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Bekijk [de stappen voor probleemoplossing bij het instellen via een computer](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Bekijk [de stappen voor probleemoplossing in de tv-gids](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Bekijk [de stappen voor probleemoplossing bij het instellen via een computer](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Bekijk [de stappen voor probleemoplossing bij het instellen via een computer](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Bekijk [de stappen voor probleemoplossing bij het instellen via een computer](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Bekijk [de stappen voor probleemoplossing bij het instellen via een computer](open-wireless-debugging.md#chromebook-usb-debugging-port).
