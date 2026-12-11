<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Debugging-Einschränkungen nach Gerät

Finden Sie anhand Ihres Android-Modells oder der angezeigten Meldung die passenden Schritte zur Fehlerbehebung: bei fehlendem USB- oder drahtlosem Debugging, ausbleibender Verbindung trotz erfolgreicher Kopplung, Verbindungsabbrüchen und fehlenden Berechtigungen.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Nach Modell suchen](#device-brands)
  - [Marke auswählen](#choose-debugging-brand)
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
  - [System auswählen](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Drahtlose Kopplung fehlgeschlagen](#wireless-pairing)
  - [„Drahtloses Debugging“ nicht auffindbar](#wireless-setting-missing)
  - [Suche nach Kopplungsdienst läuft endlos](#pairing-service-search)
  - [Kopplungscode vorhanden, aber keine Benachrichtigung](#pairing-notification-missing)
  - [Kopplungscode abgelaufen oder sofortiger Fehler nach Eingabe](#pairing-code-fails)
- [Verbindung nach einem Abbruch wiederherstellen](#reconnect-adb)
  - [Verbindung bricht bei Bildschirmsperre oder im Hintergrund ab](#adb-background-disconnect)
  - [WLAN gewechselt oder Smartphone neu gestartet](#adb-reconnect-after-network)
  - [Gekoppelt, aber keine Verbindung](#adb-paired-no-connection)
- [Eingeschränkte ADB-Berechtigungen](#adb-permissions)
  - [Debugging-Schalter ausgegraut oder blockiert](#debugging-switch-blocked)
  - [Verbunden, aber Aktionen werden wegen fehlender Berechtigung abgelehnt](#adb-operation-denied)
  - [Einige Dateien nicht lesbar oder Screenshots schwarz](#adb-files-and-screenshots)
  - [APK-Installation oder Update fehlgeschlagen](#adb-apk-installation)
    - [Signaturen stimmen nicht überein](#apk-signature-mismatch)
    - [Systemversion nicht kompatibel](#apk-android-version)
    - [Installationspaket unvollständig](#apk-missing-split)
    - [Eine ältere Version lässt sich nicht über die installierte Version installieren](#apk-version-downgrade)
    - [Installationsprüfung fehlgeschlagen](#apk-verification-failed)
    - [Installationsbestätigung abgebrochen](#apk-install-confirmation-cancelled)
- [USB-Debugging unterbrochen](#usb-debugging)
  - [Keine Abfrage „USB-Debugging zulassen“](#usb-authorization-missing)
  - [Nach Bildschirmsperre nur noch Laden möglich](#usb-locked-charge-only)
  - [Verbindung nach Wechsel des USB-Verwendungszwecks getrennt](#usb-mode-disconnect)

Fehlt der Schalter für USB-Debugging oder drahtloses Debugging, lesen Sie die [Hinweise zu Ihrer Gerätemarke](#device-brands) für Ihr Smartphone oder Tablet. Lässt sich keine Verbindung herstellen, folgen Sie den [Schritten zur Fehlerbehebung bei drahtloser Kopplung](#wireless-pairing). Bei [häufigen Verbindungsabbrüchen](#reconnect-adb) oder [fehlenden Berechtigungen](#adb-permissions) nach erfolgreicher Verbindung können Sie direkt die entsprechenden Schritte aufrufen.

<a id="device-brands"></a>

## Nach Modell suchen


<a id="choose-debugging-brand"></a>

### Marke auswählen

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### Fire-Tablet: USB-Debugging aktiv, aber Computer findet es nicht

Fire OS 7 mit USB-Modus „Kamera“ (PTP) oder einem anderen Modus.

1. Öffnen Sie die USB-Benachrichtigung in der Benachrichtigungsleiste und wählen Sie „Dateiübertragung“. Fehlt sie, ändern Sie den Modus unter „Einstellungen → Geräteoptionen → Entwickleroptionen → USB-Computerverbindung“.
2. Prüfen Sie bei „USB-Debugging zulassen“, ob es Ihr Computer ist, und erlauben Sie den Zugriff.

- [Amazon: ADB-Verbindung für Fire-Tablets](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### Computer erkennt Smartphone bei seitlich angeschlossenem Zubehör nicht

Bei gleichzeitiger Verwendung beider USB-C-Ports hat der seitliche normalerweise Vorrang. Der untere Anschluss kann eingeschränkt sein.

1. Trennen Sie zuerst das seitliche USB-C-Zubehör und lassen Sie nur das Datenkabel zum Computer am unteren Anschluss eingesteckt.
2. Prüfen Sie, ob das Smartphone in der Geräteliste des Computers erscheint.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [ASUS: Zwei USB-C-Anschlüsse](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Antippen der Build-Nummer ohne Wirkung, Entwickleroptionen nicht aktivierbar

Android 14, Systemversion 2.4.8.

1. Öffnen Sie den Bigme App Store, suchen Sie „System → Einstellungen“ und aktualisieren Sie die Einstellungen-App.
2. Kehren Sie danach zu „Über das Telefon“ zurück, tippen Sie erneut auf die Build-Nummer und prüfen Sie, ob die Entwickleroptionen erscheinen.

- Bigme HiBreak Pro

- [HiBreak Pro: Systemspezifikationen](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### Kopplungssuche stoppt beim Verlassen von adb toolbox

Android 14, Firmware 3.0.6 mit „Background App Refresh“ (Hintergrundaktualisierung) in den Einstellungen.

1. Erlauben Sie adb toolbox unter „Einstellungen → Background App Refresh“ die Hintergrundausführung. Öffnen Sie adb toolbox und koppeln Sie erneut.

- Bigme HiBreak Pro Color

- [HiBreak Pro Color: Systemspezifikationen](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### WLAN trennt sich im Ruhezustand des E-Readers

Android 12.

1. Verlängern Sie unter „Einstellungen → Energie“ die Wartezeit bis zur Netztrennung im Ruhezustand. Beim Debugging können Sie den Bildschirm auch wach halten.
2. Wecken Sie den E-Reader auf und prüfen Sie, ob er mit dem WLAN verbunden und „Drahtloses Debugging“ aktiviert ist. Stellen Sie anschließend mit adb toolbox erneut eine Verbindung her.

- Note Air3 C

- [BOOX: Energie- und Ruhezustandseinstellungen](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX: Offizielle Systemspezifikationen](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox startet nach Rückkehr aus den Einstellungen neu

Android 15 mit Systemversion vor FP5.VT2P.C.089.

1. Installieren Sie unter „Einstellungen → System → Systemupdate“ FP5.VT2P.C.089 oder neuer.
2. Koppeln Sie nach dem Neustart erneut in adb toolbox.

- Fairphone 5

- [Fairphone 5: Versionsverlauf](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### Keine Verbindung zum 6-GHz-WLAN für drahtloses Debugging

Fairphone 5 mit dem vom Hersteller bereitgestellten Android 15 und einer Systemversion vor FP5.VT31.C.114. Das Problem wurde mit FP5.VT31.C.114 behoben.

1. Verbinden Sie beide Geräte zunächst mit demselben vertrauenswürdigen 2,4- oder 5-GHz-WLAN und koppeln Sie erneut.
2. Für 6 GHz installieren Sie unter „Einstellungen → System → Systemupdate“ FP5.VT31.C.114 oder neuer.

- [Fairphone 5: Fehlerbehebung für 6-GHz-WLAN](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### USB-Debugging aktiv, Smartphone lädt aber nur

/e/OS 4.2 mit „Restrict USB“ in Trust auf dauerhafte Ablehnung von USB-Verbindungen eingestellt.

1. Prüfen Sie „Restrict USB“ unter „Einstellungen → Sicherheit und Datenschutz → Weitere Sicherheits- und Datenschutzeinstellungen → Trust“.
2. Auf Ihrem eigenen Smartphone können Sie USB-Verbindungen vorübergehend nur im entsperrten Zustand erlauben. Entsperren Sie es und prüfen Sie die Erkennung am Computer. Stellen Sie nach dem Debugging die ursprüngliche Einstellung wieder her.

- Fairphone 5

- [Fairphone 5: Unterstützte /e/OS-Versionen](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### Keine USB-Autorisierungsabfrage trotz „Dateiübertragung“

Android 15.

1. Öffnen Sie „Entwickleroptionen → Standard-USB-Konfiguration“ und wählen Sie „Keine Datenübertragung“.
2. Lassen Sie das Smartphone entsperrt. Erscheint „USB-Debugging zulassen“, prüfen Sie zuerst, ob es Ihr eigener Computer ist, und erlauben Sie erst dann die Verbindung.

- Fairphone 6（The Fairphone Gen. 6）

- [Fairphone 6: Unterstützte Android-Versionen](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### Kopplungsbenachrichtigung nach Speicherbereinigung verschwunden

au-Version, Android 16.

1. Öffnen Sie adb toolbox erneut und starten Sie die Kopplung.
2. Tippen Sie vor Codeeingabe nicht auf „メモリクリーナー“ (Speicherbereinigung).

- arrows We2

- [arrows We2: Benutzerhandbuch](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### Smartphone steht auf „Fastboot mode“, ADB findet es nicht

1. Wählen Sie mit den Lautstärketasten „Start“ und bestätigen Sie mit der Ein/Aus-Taste.
2. Prüfen Sie nach dem Start von Android und dem Entsperren des Smartphones erneut die Debugging-Schalter. Stellen Sie anschließend die Verbindung wieder her.

- [Android: Fastboot-Modus](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### Keine Kopplungsbenachrichtigung im Extrem-Energiesparmodus

Pixel 3 oder neuer mit Unterstützung für den Extrem-Energiesparmodus.

1. Öffnen Sie „Einstellungen → Akku → Energiesparmodus → Extrem-Energiesparmodus“.
2. Wählen Sie adb toolbox in der Liste der Apps aus, die weiter ausgeführt werden dürfen. Starten Sie anschließend die Kopplung.

- [Pixel: Extrem-Energiesparmodus einrichten](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### Tastatur verschwindet sofort nach Antippen der Kopplungsbenachrichtigung

Android 14 mit installierter App Edge Gestures.

1. Pausieren Sie zunächst Edge Gestures. Klappen Sie dann die Kopplungsbenachrichtigung von adb toolbox auf, tippen Sie auf das Eingabefeld und geben Sie den sechsstelligen Kopplungscode ein.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Kopplungsfehler nach Codeeingabe mit Wi-Fi 7

Android 15 mit Wi-Fi 7, das gleichzeitig 5 und 6 GHz verwendet.

1. Verbinden Sie das Smartphone mit einem vertrauenswürdigen 2,4-GHz-Netz desselben Routers. Bei Kopplung über ein anderes Gerät verbinden Sie auch dieses damit.
2. Öffnen Sie ein neues Codefenster auf dem Smartphone und koppeln Sie mit dem neuen sechsstelligen Code.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### Smartphone zeigt eine Kopplung an, aber es lässt sich keine Verbindung herstellen

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Prüfen Sie die Build-Nummer unter „Einstellungen → Über das Telefon“.
2. Installieren Sie bei dieser Version verfügbare Systemupdates und koppeln Sie erneut.

- [Android 17 QPR1 Beta 4: Versionshinweise](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Debugging-Verbindung nach Antippen der WLAN-Schnelleinstellung getrennt

Android 17 (CP3A.261005.005). Auch bei aktivem WLAN-Schalter kann die Verbindung zum bisherigen Netz getrennt sein.

1. Halten Sie die WLAN-Schnelleinstellung gedrückt, um die Netzwerkliste zu öffnen.
2. Verbinden Sie das Smartphone erneut mit dem zuvor zum Debuggen verwendeten vertrauenswürdigen WLAN. Sobald „Verbunden“ angezeigt wird, kehren Sie zu „Drahtloses Debugging“ zurück und lesen Sie die Adresse ab.

- Google Pixel 10a

- [Pixel: WLAN-Verbindung einrichten](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Ursprüngliche Apps oder Dateien im Reparaturmodus nicht auffindbar

Pixel mit Reparaturmodus und Android 14 mit Update vom Dezember 2023 oder neuer.

1. Nach der Reparatur beendet der Eigentümer unter „Einstellungen → System → Reparaturmodus“ den Modus und bestätigt seine Identität.
2. Warten Sie den Neustart ab und prüfen Sie die ursprünglichen Apps oder Dateien erneut in adb toolbox.

- [Pixel: Reparaturmodus](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32-Bit-APK lässt sich nicht installieren

Diese beiden Pixel-Modelle unterstützen seit dem ab Werk installierten Android 13 nur 64-Bit-Apps. Eine 32-Bit-APK kann INSTALL_FAILED_NO_MATCHING_ABIS auslösen.

1. Fordern Sie vom App-Herausgeber eine 64-Bit-Version an und installieren Sie diese.

- Google Pixel 7
- Google Pixel 7 Pro

- [Android: Kompatibilität von 64-Bit-Apps](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### USB-Warnung wegen Flüssigkeit oder Fremdkörpern, Computer findet Smartphone nicht

1. Trennen Sie das USB-Kabel. Ist der Anschluss feucht, schalten Sie das Smartphone aus und lassen Sie ihn bei Raumtemperatur trocknen.
2. Verbinden Sie den Computer erst wieder, wenn das System den USB-Anschluss als verwendbar meldet.

- [Pixel: USB-Anschlusswarnungen beheben](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Keine neue USB-Verbindung bei gesperrtem Bildschirm

Android 16 oder neuer mit aktiviertem „USB-Schutz“ im erweiterten Schutz.

1. Entsperren Sie das Smartphone und verbinden Sie dann Ihren Computer.

- [Pixel-Modelle und Veröffentlichungstermine](https://support.google.com/pixelphone/answer/15738422)
- [Android-Versionen mit USB-Schutz](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB-Schutz](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### Keine antippbare Build-Nummer unter „Über das Telefon“

Originales Hisense-System mit Android 11.

1. Öffnen Sie „Einstellungen → Über das Telefon“ und tippen Sie wiederholt auf „Kernel-Version“, bis der Entwicklermodus gemeldet wird.
2. Kehren Sie zu den Einstellungen zurück und suchen Sie unter „Entwickleroptionen“ die Debugging-Schalter.

- Hisense A9（HLTE556N）


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### Keine Entwickleroptionen nach Aktivierung des Kindermodus

Magic UI 4–6 oder MagicOS 7–11 mit aktiviertem Minderjährigenmodus unter „Digital Balance“ für Smartphone oder Tablet.

1. Öffnen Sie „Digital Balance“ in den Einstellungen und prüfen Sie, ob der Minderjährigenmodus aktiv ist.
2. Lassen Sie die Eltern entscheiden, ob Debugging erlaubt ist. Soll der Schutz aktiv bleiben, verwenden Sie ein Gerät mit erlaubtem Debugging.

- [HONOR: ADB-Einschränkungen im Minderjährigenmodus und betroffene Systeme](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR Digital Balance: Geräteeinschränkungen](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### Keine Option „Drahtloses Debugging“ in den Entwickleroptionen

HONOR 50 mit Magic UI 5.0 oder HONOR X30 mit Magic UI 6.1 (Android 12).

1. Prüfen Sie die Systemversion unter „Einstellungen → Über das Telefon“. Suchen Sie beim HONOR 50 unter „System & Aktualisierungen → Softwareaktualisierung“ nach MagicOS 7.0 oder neuer.
2. Fehlt der Schalter nach dem Update weiterhin, können Sie [drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md).

- HONOR 50 5G（荣耀 50）
- HONOR X30（荣耀 X30）


<a id="honor-70-wireless-auth-retry"></a>

##### Bereits gekoppelt, aber erste Verbindung nicht autorisiert

Android 14 bei Verbindung mit einer automatisch gefundenen Adresse.

1. Prüfen Sie, ob der Eintrag unter „Gekoppelte Geräte“ noch vorhanden ist. Notieren Sie auf „Drahtloses Debugging“ die aktuelle IP-Adresse und den Verbindungsport.
2. Tragen Sie Adresse und Port manuell in adb toolbox ein. Wird die erste Verbindung nicht autorisiert, versuchen Sie es mit denselben Angaben erneut.
3. Bei weiterem Fehlschlag können Sie [drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md) und den festen Port verwenden.

- HONOR 70（荣耀 70，FNE-AN00）


<a id="honor-stay-connected-while-asleep"></a>

##### Verbindung und WLAN brechen bei ausgeschaltetem Bildschirm ab

Magic UI 4–6 oder MagicOS 7–11 mit „Im Ruhezustand verbunden bleiben“.

1. Suchen Sie in den Einstellungen nach „Im Ruhezustand verbunden bleiben“ und aktivieren Sie die Option. Stellen Sie anschließend in adb toolbox die Verbindung erneut her.

- [HONOR: WLAN-Abbrüche und betroffene Systeme](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR: Netzwerkverbindung im Ruhezustand](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### System beendet App bei ausgeschaltetem Bildschirm oder im Hintergrund

MagicOS mit „App-Startverwaltung“, in der adb toolbox noch automatisch verwaltet wird.

1. Suchen Sie in den Einstellungen „App-Startverwaltung“, finden Sie adb toolbox und deaktivieren Sie dessen automatische Verwaltung.
2. Aktivieren Sie „Hintergrundaktivität zulassen“. Öffnen Sie adb toolbox erneut und sperren Sie den Bildschirm noch einmal, um zu prüfen, ob das Problem weiterhin auftritt.

- [HONOR: Apps im Hintergrund ausführen](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### Drahtloses Debugging nach Neustart als aktiv angezeigt, aber keine Verbindung

MagicOS 11 (Android 17).

1. Entsperren Sie das Smartphone und verbinden Sie es mit dem bisherigen vertrauenswürdigen Debugging-WLAN.
2. Öffnen Sie „Entwickleroptionen → Drahtloses Debugging“ und schalten Sie die Option aus und wieder ein. Stellen Sie anschließend in adb toolbox mit der auf dieser Seite angezeigten aktuellen Adresse und dem Port erneut eine Verbindung her.

- HONOR Magic8 Pro（BKQ-N49）

- [HONOR Magic8 Pro: Modell und Updates](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Ursprüngliche Daten im Reparaturmodus nicht auffindbar

Bei Magic UI oder MagicOS mit Reparaturmodus werden persönliche Daten des Eigentümers während der Reparatur ausgeblendet.

1. Nach der Reparatur öffnet der Eigentümer „My HONOR → Service → Mehr → Gerätereparatur → Reparaturmodus“.
2. Wenn Sie während der Reparatur neu erstellte Dateien behalten möchten, sichern Sie diese zuerst. Beenden Sie den Reparaturmodus, geben Sie das Sperrbildschirmpasswort ein und stellen Sie anschließend in adb toolbox erneut eine Verbindung her.

- [HONOR: Reparaturmodus beenden und unterstützte Systeme](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [HONOR: Schutz persönlicher Daten im Reparaturmodus](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB verbunden, aber auf dem Smartphone erscheint keine Debugging-Autorisierungsabfrage

MagicOS 7.0 mit USB-Verwendungszweck „Nur laden“.

1. Prüfen Sie, ob „USB-Debugging“ aktiviert ist. Falls unter „Entwickleroptionen → USB-Konfiguration auswählen“ die Option „Audioquelle“ vorhanden ist, können Sie diese vorübergehend auswählen.
2. Prüfen Sie bei der Autorisierungsabfrage, ob es Ihr Computer ist, und tippen Sie auf „Zulassen“. Prüfen Sie danach die Geräteliste. Nach dem Debugging können Sie den ursprünglichen USB-Modus wiederherstellen.

- HONOR 80 GT（荣耀 80 GT，AGT-AN00）


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### USB-Debugging deaktiviert sich nach Verlassen der Entwickleroptionen oder bei Inaktivität

1. Aktivieren Sie in den Entwickleroptionen „ADB-Debugging im reinen Lademodus zulassen“.
2. Aktivieren Sie anschließend „USB-Debugging“ und prüfen Sie die Erkennung am Computer.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### „Drahtloses Debugging“ fehlt in den Entwickleroptionen

Einige Versionen von EMUI 10–13, EMUI 15.0 und HarmonyOS 2–4 sowie EMUI 14.2 auf Mate X3.

1. Notieren Sie unter „Einstellungen → Über das Telefon“ die vollständige Build-Nummer und vergleichen Sie sie mit den HUAWEI-Hinweisen unten.
2. Fehlt in dieser Version die drahtlose Kopplung, empfiehlt HUAWEI das Debugging über ein USB-Datenkabel am Computer.

- [HUAWEI: Systemversionen ohne drahtloses Debugging](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [HUAWEI Mate X3: Modellangaben zu EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Entwickleroptionen oder USB-Debugging im Minderjährigenmodus nicht aktivierbar

Auf dem HUAWEI-Smartphone oder -Tablet ist der Minderjährigenmodus von „Digital Balance“ aktiviert.

1. Lassen Sie die Eltern entscheiden, ob Debugging auf diesem Gerät erlaubt ist.

- [HUAWEI: USB-Debugging-Schalter prüfen](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### Kein Android-Kopplungscode unter HarmonyOS NEXT

adb toolbox kann Smartphones mit HarmonyOS NEXT nicht über ADB verbinden. Diese Geräte verwenden HDC-Debugging.

1. Prüfen Sie zuerst unter „Einstellungen → Über das Telefon“ die Systemversion.
2. Reagiert „Entwickleroptionen“ innerhalb von 卓易通 nicht und fehlt ein sechsstelliger Kopplungscode, verwenden Sie ein ADB-fähiges Android-Gerät.

- [Modelle und Systemversionen](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modelle und Produktversionen](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [ADB- und HDC-Unterstützung nach Betriebssystem](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC-Debugging-Anleitung](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [HUAWEI: Kompatible Apps unter HarmonyOS](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### Kopplungssuche stoppt beim Wechsel zu den Einstellungen

EMUI ab 9.0 mit „App-Startverwaltung“ im Telefonmanager.

1. Öffnen Sie „Telefonmanager → App-Startverwaltung“ und suchen Sie adb toolbox.
2. Wählen Sie manuelle Verwaltung, erlauben Sie Hintergrundaktivität und kehren Sie zur Kopplung in adb toolbox zurück.

- [HUAWEI: Hintergrundausführung einrichten](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Bei schwachem WLAN automatischer Wechsel zu mobilen Daten und Debugging-Abbruch

„Wi-Fi+“ ist in den Smartphone-Einstellungen vorhanden.

1. Öffnen Sie unter „Einstellungen → WLAN“ die weiteren Optionen und suchen Sie „Wi-Fi+“.
2. Deaktivieren Sie „Wi-Fi+“ vorübergehend und verbinden Sie das Smartphone erneut mit dem zuvor zum Debuggen verwendeten vertrauenswürdigen WLAN. Falls Sie die Verbindung wiederherstellen müssen, folgen Sie den Hinweisen unter [WLAN-Wechsel oder Smartphone-Neustart](#adb-reconnect-after-network).

- [HUAWEI: Wi-Fi+](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Entwickleroptionen funktionieren, aber Apps und Dateien fehlen

Das HUAWEI-Smartphone oder -Tablet ist im Reparaturmodus. Manche Smartphones mit EMUI 12–15 bieten diese Einstellung.

1. Nach der Reparatur öffnet der Eigentümer den Hinweis „Reparaturmodus“ in der Benachrichtigungsleiste und wählt „Deaktivieren“. Alternativ kann er den Modus unter „My HUAWEI → Service → Schnellservices → Mehr → Reparaturmodus“ beenden.
2. Geben Sie bei Aufforderung das Sperrbildschirmpasswort ein und stellen Sie nach dem Beenden des Reparaturmodus die Verbindung erneut her. Sichern Sie während der Reparatur neu erstellte Dateien vor dem Beenden, falls Sie diese behalten möchten.

- [HUAWEI: App- und Dateibeschränkungen im Reparaturmodus](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [HUAWEI: EMUI-Versionen mit Reparaturmodus](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite stellt eine Verbindung her, aber ADB-Tools auf dem Computer finden das Smartphone nicht

Für Smartphones, die über HiSuites HDB verbunden sind und USB-Debugging unterstützen.

1. HiSuites HDB und „USB-Debugging“ sind getrennte Schalter. Aktivieren Sie „USB-Debugging“ in den Entwickleroptionen des Smartphones.
2. Prüfen Sie bei „USB-Debugging zulassen“, ob es Ihr vertrauenswürdiger Computer ist, und tippen Sie auf „Zulassen“.

- [HUAWEI HiSuite: HDB- und ADB-Verbindungen](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB im reinen Lademodus nicht verfügbar

Das Smartphone verwendet eine ADB-fähige Version von EMUI oder HarmonyOS 4.x. Suchen Sie zuerst in den Entwickleroptionen nach dem Schalter, der ADB-Debugging im Modus „Nur laden“ erlaubt.

1. Erlauben Sie in den Entwickleroptionen ADB-Debugging im Modus „Nur laden“.
2. Prüfen Sie, ob „USB-Debugging“ aktiviert ist.

- [Modelle und Systemversionen](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [ADB-Debugging im reinen Lademodus](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Smartphone fragt bei erster APK-Installation per ADB nach USB-Installation

XOS 16 (Android 16).

1. Lesen Sie die Meldung auf dem Zielsmartphone und prüfen Sie, ob sie zu Ihrer gerade gestarteten Installation gehört.
2. Bestätigen Sie auf dem Smartphone nur bei vertrauenswürdiger Paketquelle und prüfen Sie danach das Ergebnis in adb toolbox.

- Infinix HOT 60 Pro+（X6886）

- [Infinix HOT 60 Pro+: XOS-16-Updateumfang](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB verbunden, aber APK-Installation abgelehnt

Modell X678B mit Android 14.

1. Prüfen Sie zuerst, ob die App im App-Store verfügbar ist.
2. Wird die App nur als APK angeboten, prüfen Sie, ob die Datei vom App-Herausgeber stammt. Öffnen Sie sie anschließend auf dem Smartphone, auf dem Sie die App installieren möchten, mit dem Dateimanager. Wird die Installation weiterhin blockiert, lesen Sie die Meldung genau und fragen Sie den Herausgeber nach einer passenden Version.

- Infinix NOTE 30 Pro（X678B）


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### App stoppt Kopplungssuche beim Wechsel zu den Einstellungen

Prüfen Sie bei Abbruch nach dem Einstellungswechsel, ob die Akkueinstellungen „Hoher Energieverbrauch im Hintergrund“ oder „Hintergrundverbrauch verwalten“ anbieten. Das gilt auch für einige OriginOS-6-Geräte.

1. Öffnen Sie „Einstellungen → Akku → Hoher Energieverbrauch im Hintergrund“ oder „Hintergrundverbrauch verwalten“, erlauben Sie adb toolbox die Hintergrundausführung und starten Sie die Kopplung erneut.


<a id="iqoo-usb-simulated-touch"></a>

##### USB verbunden, aber simulierte Berührungen ohne Wirkung

Manche OriginOS- oder Funtouch-OS-Smartphones bieten in den Entwickleroptionen „Simulierte USB-Berührungen“.

1. Aktivieren Sie „Simulierte USB-Berührungen“ in den Entwickleroptionen und versuchen Sie anschließend erneut, eine Berührung zu simulieren.
2. Stellen Sie die ursprüngliche Einstellung nach dem Debugging wieder her.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Entwickleroptionen oder USB-Debugging auf verwaltetem Smartphone blockiert

Bei Verwaltung durch Kyocera Device Control 6.0 kann die Administration Entwickleroptionen oder USB-Debugging deaktivieren. Auch DuraForce EX mit Android 13–15 kann betroffen sein.

1. Sind die gesamten Entwickleroptionen blockiert, lassen Sie die Administration „Debugging-Funktionen deaktivieren“ (デバッグ機能の無効化) in Device Control prüfen.
2. Ist nur der Schalter für USB-Debugging blockiert, bitten Sie die Administration, unter den USB-Einschränkungen „USB-Debugging deaktivieren“ (USB デバッグの無効化) zu prüfen.

- [Kyocera Device Control: Unterstützte Geräte und Systeme](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kyocera Device Control 6.0: Debugging-Richtlinien](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### Computer erkennt Tablet bei gleichzeitiger Verwendung beider USB-C-Ports nicht

Sind an beiden USB-C-Ports Zubehör oder Kabel angeschlossen, bevorzugt das Tablet den seitlichen 10-Gbit/s-Anschluss.

1. Trennen Sie zuerst das Zubehör am anderen USB-C-Port. Lassen Sie nur das Computerkabel angeschlossen.
2. Ist der Computer unten angeschlossen, wechseln Sie zum seitlichen 10-Gbit/s-Port und prüfen Sie die Erkennung.

- Lenovo Legion Tab（TB320FC）

- [Lenovo Legion Tab: USB-C-Anschlüsse und Priorität](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Flyme-Smartphone verbunden, aber fehlende Berechtigung

Suchen Sie in den Entwickleroptionen nach „Flyme-Zahlungsschutz“.

1. Blockiert tatsächlich der Flyme-Zahlungsschutz die Aktion, notieren Sie seinen Zustand und deaktivieren Sie ihn vorübergehend. Währenddessen ist der Zahlungsschutz ausgesetzt.
2. Stellen Sie die Verbindung erneut her und wiederholen Sie die zuvor blockierte Aktion. Stellen Sie nach dem Debugging den ursprünglichen Zustand des Schalters wieder her.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### Entwicklermodus aktiv, aber USB-Debugging-Schalter fehlt

Android 11, Systemversion MAS_EPD305_L81B804_T44_V09.

1. Öffnen Sie die eigenen Einstellungen des E-Readers unter „Einstellungen → App-Verwaltung“ und aktivieren Sie dort USB-Debugging.
2. Prüfen Sie am Computer, ob das Gerät erscheint. Falls nicht, siehe [USB-Debugging unterbrochen](#usb-debugging).

- Moaan InkPalm Plus（墨案迷你阅 Plus）


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Drahtloses Debugging zeigt nach USB-Debugging und Neustart nur IP-Adresse ohne Port

Android 15 nach Verwendung von USB-Debugging und anschließendem Neustart.

1. Schalten Sie auf dem Zielsmartphone unter „Entwickleroptionen“ die Option „Drahtloses Debugging“ aus und wieder ein.
2. Warten Sie, bis sowohl IP-Adresse als auch Port angezeigt werden. Stellen Sie anschließend in adb toolbox mit dem neuen Port eine Verbindung her.

- motorola edge 40 neo

- [motorola edge 40 neo: Android-15-Handbuch](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### Keine Kopplungsbenachrichtigungen im sicheren Ordner

Wenn adb toolbox unter Android 13, 14 oder 16 im „Sicheren Ordner“ von Moto Secure installiert ist, prüfen Sie, ob dieser Benachrichtigungen ausblendet.

1. Sie können die Kopplung direkt mit adb toolbox außerhalb des sicheren Ordners durchführen.
2. Wenn Sie innerhalb des sicheren Ordners koppeln möchten, entsperren Sie ihn zuerst. Öffnen Sie anschließend im Menü die Benachrichtigungsverwaltung. Bei neueren Versionen müssen Sie dafür zuerst auf „Weitere Einstellungen“ tippen. Erlauben Sie die Anzeige von Benachrichtigungen und starten Sie dann die Kopplung.

- [Moto Secure: Benachrichtigungen unter Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Moto Secure: Benachrichtigungen unter Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Moto Secure: Benachrichtigungen unter Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Keine Kopplungsbenachrichtigung bei aktivem Moto Unplugged

Unter Android 14 und 16 blendet Moto Unplugged Benachrichtigungen in der Benachrichtigungsleiste aus.

1. Beenden Sie Moto Unplugged über die Schnelleinstellungen oder das Startbildschirm-Widget.
2. Öffnen Sie adb toolbox erneut, starten Sie die Kopplung und prüfen Sie in der Benachrichtigungsleiste den Kopplungshinweis.

- [Moto Unplugged: Android-14-Handbuch](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Moto Unplugged: Android-16-Handbuch](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### adb-toolbox-Symbol ausgegraut und Kopplungsbenachrichtigung im Energiesparmodus verschwunden

Android 16 mit aktiviertem „Maximum battery saver“ (Maximaler Energiesparmodus).

1. Öffnen Sie die Schnelleinstellungen und halten Sie „Energiesparmodus“ gedrückt. Wechseln Sie zurück zum normalen Energiesparmodus oder schalten Sie den Energiesparmodus vorübergehend aus.
2. Warten Sie, bis das App-Symbol wieder aktiv ist, und öffnen Sie die App zum Koppeln.

- [Motorola Android 16: Maximaler Energiesparmodus](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### Verbindung bei eingeschaltetem Bildschirm stabil, bei ausgeschaltetem Bildschirm getrennt

Android 16.

1. Öffnen Sie „Einstellungen → Akku → App-Standby-Optimierung“ und wählen Sie adb toolbox.
2. Deaktivieren Sie die automatische Optimierung dieser App und setzen Sie „Standby sleep optimization“ auf „Nicht optimieren“. Testen Sie erneut bei ausgeschaltetem Bildschirm.

- moto g35 5G

- [moto g35 5G: Standby-Optimierung](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### Kopplungsbenachrichtigung bei Bildschirmfreigabe nicht bedienbar

Modell CPH2451 mit OxygenOS 15.0.0.203.

1. Beenden Sie zuerst die Bildschirmfreigabe und koppeln Sie erneut. Fehlt die Benachrichtigung weiterhin, siehe [Kopplungscode vorhanden, aber keine Benachrichtigung](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### Kurzer Debugging-Abbruch beim Sperren oder Entsperren

Android 16 bei Verbindung über festen Port 5555.

1. Warten Sie, bis das Gerät wieder online ist, und setzen Sie die unterbrochene Aktion fort.
2. Bleibt das Gerät offline, verbinden Sie es erneut in adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Eingeschränkte ADB-Berechtigungen

Diese Schritte gelten, wenn das OnePlus Nord CE5 (OxygenOS 16.0.0) verbunden ist, aber bei einer Aktion eine fehlende Berechtigung meldet, oder wenn Sie auf dem OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)) die „Berechtigungsüberwachung“ nicht finden.

1. Suchen Sie in den Entwickleroptionen den unten genannten Schalter. Notieren Sie vor Änderungen, ob er ein- oder ausgeschaltet war.
2. Deaktivieren Sie „Berechtigungsüberwachung“. Heißt die Option „Berechtigungsüberwachung deaktivieren“ oder „Disable system optimization“ (Systemoptimierung deaktivieren), aktivieren Sie sie vorübergehend.
3. Stellen Sie in adb toolbox die Verbindung erneut her und prüfen Sie, ob die zuvor blockierte Aktion jetzt funktioniert. Stellen Sie nach dem Debugging den ursprünglichen Zustand des Schalters wieder her.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### Dateiübertragung funktioniert, aber der Computer findet kein USB-Debugging-Gerät

OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) mit Windows 10 am Computer.

1. Falls die Entwickleroptionen „Berechtigungsüberwachung deaktivieren“ anbieten, können Sie diese Option vorübergehend einschalten. Starten Sie anschließend das Smartphone neu und wählen Sie „Dateiübertragung“ als USB-Verwendungszweck.
2. Prüfen Sie die Geräteliste. Sobald das Smartphone wieder autorisiert ist, setzen Sie den Schalter „Berechtigungsüberwachung deaktivieren“ auf seinen ursprünglichen Zustand zurück und prüfen Sie, ob die Verbindung weiterhin funktioniert.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### Entwickleroptionen nach Optimierung durch Telefonmanager verschwunden

1. Öffnen Sie „Einstellungen → Über das Gerät → Version“ und tippen Sie siebenmal auf „Build-Nummer“.
2. Kehren Sie zu den Entwickleroptionen zurück und prüfen Sie, ob „Drahtloses Debugging“ aktiviert ist.

- [OPPO: Entwickleroptionen](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Smartphone im WLAN, aber nur adb toolbox erreicht kein anderes Gerät

ColorOS ab 7 mit individuellen Netzwerkberechtigungen für Apps.

1. Öffnen Sie „Einstellungen → Mobilfunknetz“ oder „SIM-Karte und mobile Daten“ und dann „Datennutzung → Netzwerkberechtigungen“.
2. Erlauben Sie adb toolbox WLAN-Zugriff. Wird das Gerät weiterhin nicht gefunden, siehe [Endlose Suche nach Kopplungsdienst](#pairing-service-search).

- [OPPO: Netzwerkberechtigungen](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP kann nach dem Trennen der Verbindung oder bei ausgeschaltetem Bildschirm ausfallen

Bei manchen OPPO-Smartphones kann der TCP/IP-Port ausfallen, wenn die Verbindung getrennt wird oder der Bildschirm ausgeht. Lässt sich die Verbindung danach nicht wiederherstellen, aktivieren Sie TCP/IP erneut.

1. Schließen Sie das Smartphone per USB-Kabel an den Computer an. Aktivieren Sie TCP/IP erneut, wie in [Drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md) beschrieben.
2. Wechseln Sie zurück zu adb toolbox und verbinden Sie das Gerät erneut.


<a id="oppo-adb-permissions"></a>

##### Eingeschränkte ADB-Berechtigungen

Suchen Sie bei fehlender Berechtigung in den Entwickleroptionen nach „Berechtigungsüberwachung“.

1. Notieren Sie den ursprünglichen Zustand. Deaktivieren Sie „Berechtigungsüberwachung“ beziehungsweise aktivieren Sie „Berechtigungsüberwachung deaktivieren“, falls der Schalter so heißt.
2. Stellen Sie die Verbindung erneut her und wiederholen Sie die zuvor blockierte Aktion. Stellen Sie nach dem Debugging den ursprünglichen Zustand des Schalters wieder her.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Entwickleroptionen nach Scan der Sicherheits-App verschwunden

1. Öffnen Sie „Über das Telefon“ und tippen Sie wiederholt auf die OS- oder MIUI-Version.
2. Öffnen Sie unter „Weitere Einstellungen“ die Entwickleroptionen und prüfen Sie „USB-Debugging“.
3. Führen Sie Scans oder Optimierungen der Sicherheits-App erst nach dem Debugging durch.

- [Entwickleroptionen nach Optimierung der Sicherheits-App verschwunden](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### Sofortiger Fehler nach Eingabe des Kopplungscodes

Prüfen Sie, ob MIUI unter „Benachrichtigungsverwaltung“ die „Benachrichtigungsanzeige“ anbietet.

1. Öffnen Sie „Benachrichtigungsverwaltung → Benachrichtigungsanzeige“ und wählen Sie den nativen Stil.
2. Öffnen Sie das Codefenster erneut und geben Sie den neuen sechsstelligen Code in der Kopplungsbenachrichtigung ein.
3. Sobald unter „Drahtloses Debugging → Gekoppelte Geräte“ ein neuer Eintrag erscheint, stellen Sie mit adb toolbox eine Verbindung her.


<a id="poco-adb-permissions"></a>

##### Smartphone verbunden, aber Aktion wegen fehlender Berechtigung abgelehnt

Prüfen Sie, ob „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen vorhanden ist.

1. Aktivieren Sie in den Entwickleroptionen sowohl „USB-Debugging“ als auch „USB-Debugging (Sicherheitseinstellungen)“.
2. Fordert das Smartphone eine Bestätigung Ihres Kontos oder Ihrer SIM-Karte, folgen Sie den Anweisungen auf dem Bildschirm.
3. Stellen Sie die Verbindung erneut her und wiederholen Sie die Aktion, für die zuvor eine fehlende Berechtigung gemeldet wurde. Private Dateien anderer Apps sind möglicherweise weiterhin nicht lesbar.


<a id="poco-miui-debugging-account"></a>

##### Smartphone verlangt beim Aktivieren von Debugging eine Kontoanmeldung oder SIM-Karte

Diese Meldung kann bei einigen MIUI- oder HyperOS-Smartphones beim Aktivieren von „USB-Debugging (Sicherheitseinstellungen)“ oder „Über USB installieren“ erscheinen.

1. Lassen Sie das Smartphone mit dem Internet verbunden. Folgen Sie den Anweisungen auf dem Bildschirm und melden Sie sich bei Ihrem eigenen Xiaomi-Konto an oder prüfen Sie, ob das Smartphone Ihre eigene SIM-Karte erkennt.
2. Kehren Sie zu den Entwickleroptionen zurück und versuchen Sie erneut, den Schalter zu aktivieren. Erscheint weiterhin „Vorübergehend eingeschränkt“, wenden Sie sich an den Xiaomi-Kundendienst.

- [Xiaomi: SIM-Einschränkungen bei USB-Installation](https://privacy.mi.com/security-pad-global/en_US/)

##### Smartphone verbunden, aber simulierte Tastendrücke ohne Wirkung

Android 12 mit „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen.

1. Aktivieren Sie „USB-Debugging“ und „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen.
2. Fordert das System eine Bestätigung Ihres Kontos oder Ihrer SIM-Karte, schließen Sie diese zuerst anhand der Anweisungen auf dem Smartphone ab.
3. Starten Sie das Smartphone neu und stellen Sie in adb toolbox die Verbindung erneut her. Prüfen Sie anschließend, ob die simulierten Tastendrücke jetzt eine Wirkung haben.

- POCO F3

- [Android: Offizielle Einrichtung für Geräte-Debugging](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### Drahtlos verbunden, aber Aktionen wegen fehlender Berechtigung abgelehnt

Android 13 (realme UI 4.0) mit „Berechtigungsüberwachung deaktivieren“ in den Entwickleroptionen.

1. Suchen Sie in den Entwickleroptionen den Abschnitt „Apps“ und aktivieren Sie dort ganz unten „Berechtigungsüberwachung deaktivieren“.
2. Wiederholen Sie in adb toolbox die zuvor abgelehnte Aktion. Stellen Sie die ursprüngliche Einstellung nach dem Debugging wieder her.

- realme GT 2 Pro

- [realme GT 2 Pro: Android-13-Systeminformationen](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Nach Update nur USB-Laden ohne Auswahl des Verwendungszwecks

REDMAGICOS10.0.6MR1_EU mit aktivem USB-Debugging, aber nur Ladefunktion.

1. Sichern Sie laufende Arbeiten. Schalten Sie das Smartphone vollständig aus und starten Sie es mit der Ein/Aus-Taste neu.
2. Tritt das Problem immer wieder auf, öffnen Sie „Systemupdate“ und prüfen Sie, ob ein Update verfügbar ist.

- REDMAGIC 9S Pro（NX769J）

- [REDMAGIC 9S Pro: Offizieller Updateverlauf](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### Gerät bei ausgeschaltetem Bildschirm nicht auffindbar, nach Aufwecken wieder verfügbar

HyperOS OS4.0.5 (Android 16).

1. Wecken Sie das Zielsmartphone auf und lesen Sie auf „Drahtloses Debugging“ aktuelle IP-Adresse und Verbindungsport ab.
2. Ist der ursprüngliche Kopplungseintrag noch vorhanden, stellen Sie in adb toolbox mit dieser Adresse und diesem Port erneut eine Verbindung her.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### Geplantes Ausschalten beendet Debugging

Prüfen Sie bei Abbrüchen zur immer gleichen Zeit, ob automatisches Ausschalten eingerichtet ist.

1. Öffnen Sie „Einstellungen → Akku → Weitere Funktionen → Geplantes Ein-/Ausschalten“ und prüfen Sie die Ausschaltzeit.
2. Verschieben Sie die Ausschaltzeit auf einen Zeitpunkt nach dem Debugging. Ist das Smartphone bereits ausgeschaltet, schalten Sie es zuerst ein und entsperren Sie es. Prüfen Sie anschließend „Drahtloses Debugging“ und stellen Sie die Verbindung erneut her.

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G: Automatisches Ein-/Ausschalten prüfen](https://www.mi.com/global/support/faq/details/KA-569519/)

##### Smartphone verbunden, aber simulierte Tastendrücke ohne Wirkung

Android 12 mit „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen.

1. Aktivieren Sie „USB-Debugging“ und „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen.
2. Fordert das System eine Bestätigung Ihres Kontos oder Ihrer SIM-Karte, schließen Sie diese zuerst anhand der Anweisungen auf dem Smartphone ab.
3. Starten Sie das Smartphone neu und stellen Sie in adb toolbox die Verbindung erneut her. Prüfen Sie anschließend, ob die simulierten Tastendrücke jetzt eine Wirkung haben.

- Redmi K40

- [Android: Offizielle Einrichtung für Geräte-Debugging](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Smartphone verlangt beim Aktivieren von Debugging eine Kontoanmeldung oder SIM-Karte

Diese Meldung kann bei einigen MIUI- oder HyperOS-Smartphones beim Aktivieren von „USB-Debugging (Sicherheitseinstellungen)“ oder „Über USB installieren“ erscheinen.

1. Lassen Sie das Smartphone mit dem Internet verbunden. Folgen Sie den Anweisungen auf dem Bildschirm und melden Sie sich bei Ihrem eigenen Xiaomi-Konto an oder prüfen Sie, ob das Smartphone Ihre eigene SIM-Karte erkennt.
2. Kehren Sie zu den Entwickleroptionen zurück und versuchen Sie erneut, den Schalter zu aktivieren. Erscheint weiterhin „Vorübergehend eingeschränkt“, wenden Sie sich an den Xiaomi-Kundendienst.

- [Xiaomi: SIM-Einschränkungen bei USB-Installation](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### Entwickleroptionen vollständig blockiert

Ein von einer Organisation verwaltetes Samsung-Smartphone mit Android 11 oder neuer.

1. Lassen Sie die Administration prüfen, ob Knox Guard ADB und Entwicklermodus deaktiviert hat.

- [Samsung Knox Guard: Debugging-Richtlinien](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### Debugging durch automatische Sperre blockiert

One UI 6.0 oder neuer. Sind beim Galaxy S23 Ultra beide Debugging-Schalter ausgegraut, prüfen Sie ebenfalls die automatische Sperre.

1. Prüfen Sie unter „Einstellungen → Sicherheit und Datenschutz → Automatische Sperre“, ob sie aktiv ist.
2. Prüfen Sie, ob es Ihr eigenes Gerät ist und Geräte und Netzwerk in Ihrer Umgebung vertrauenswürdig sind. Deaktivieren Sie dann vorübergehend die automatische Sperre und aktivieren Sie die benötigten Debugging-Schalter in den Entwickleroptionen. Schalten Sie den Schutz nach dem Debugging wieder ein.
3. Wird Debugging nach einiger Zeit erneut blockiert, obwohl es zuvor funktioniert hat, prüfen Sie, ob die automatische Aktivierung eingeschaltet ist. Ist diese Einstellung unter One UI 8.5 oder neuer aktiviert, schaltet sich die automatische Sperre nach etwa 30 Minuten selbst wieder ein.
4. Lässt sich der Schalter auf einem verwalteten Gerät nicht ändern, bitten Sie die Administration, die Einstellung zu prüfen.

- [Modelle und One-UI-Versionen](https://www.samsung.com/us/support/answer/ANS10001639/)
- [One-UI-Updateankündigung und Modelle](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Automatische Sperre und USB-Einschränkungen](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Samsung: Automatische Sperre nach 30 Minuten](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Samsung: Richtlinien zur automatischen Sperre auf verwalteten Geräten](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### Kopplungscode vorhanden, aber kein Eingabefeld in der Benachrichtigung

1. Öffnen Sie „Einstellungen → Benachrichtigungen → Erweiterte Einstellungen“ und aktivieren Sie „Benachrichtigungskategorien für jede App verwalten“.
2. Aktivieren Sie unter „Einstellungen → Apps → adb toolbox → Benachrichtigungen → Benachrichtigungskategorien“ die Kategorie „Drahtlose Kopplung erkennen“. Koppeln Sie erneut. Fehlt der Hinweis weiterhin, siehe [Code vorhanden, aber keine Benachrichtigung](#pairing-notification-missing).

- [Samsung: Benachrichtigungskategorien einrichten](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox im sicheren Ordner erhält keine Kopplungsbenachrichtigungen

adb toolbox ist im „Sicheren Ordner“ von Samsung installiert.

1. Öffnen Sie „Sicherer Ordner → Weitere Optionen → Einstellungen → Benachrichtigungen → App-Benachrichtigungen“ und erlauben Sie adb toolbox Benachrichtigungen.
2. Fehlen Hinweise nur bei gesperrtem sicheren Ordner, entsperren Sie ihn und öffnen Sie adb toolbox darin zur erneuten Kopplung.

- [Samsung: Benachrichtigungen im sicheren Ordner prüfen](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### Keine Kopplungsbenachrichtigung im Benachrichtigungsfeld bei „Nicht stören“

In „Nicht stören“ ist „Alle ausblenden“ oder „Im Benachrichtigungsfeld ausblenden“ gewählt.

1. Halten Sie in den Schnelleinstellungen „Nicht stören“ gedrückt und öffnen Sie „Während Nicht stören zulassen → App-Benachrichtigungen“.
2. Fügen Sie adb toolbox zur Liste der Apps hinzu, deren Benachrichtigungen zugelassen sind. Starten Sie anschließend die Kopplung.

- [Samsung: Benachrichtigungen bei Nicht stören](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox stoppt Suche beim Wechsel zu den Einstellungen

1. Öffnen Sie „Einstellungen → Akku → Grenzen der Hintergrundnutzung → Apps im tiefen Standby“.
2. Entfernen Sie adb toolbox gegebenenfalls aus der Liste und öffnen Sie die App zum Koppeln. Bleibt die Suche erfolglos, siehe [Endlose Suche nach Kopplungsdienst](#pairing-service-search).

- [Samsung: Apps im tiefen Standby](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### Smartphone startet bei Inaktivität selbst neu, die Debugging-Verbindung bricht ab

Prüfen Sie bei selbstständigen Neustarts, ob unter „Gerätewartung“ „Bei Bedarf neu starten“ oder „Nach Zeitplan neu starten“ aktiv ist.

1. Öffnen Sie „Einstellungen → Gerätewartung → Automatische Optimierung → Automatischer Neustart“.
2. Deaktivieren Sie „Bei Bedarf neu starten“ während des Debuggings vorübergehend oder verschieben Sie den geplanten Neustart.
3. Ist das Smartphone bereits neu gestartet, entsperren Sie es zuerst. Prüfen Sie anschließend „Drahtloses Debugging“ und stellen Sie die Verbindung erneut her.

- [Samsung: Automatische Optimierung und Neustarts](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### Debugging-Verbindung nach Eingabe der Sperrbildschirm-PIN getrennt

Android 16 bei Verbindung über festen WLAN-Port oder USB.

1. Entsperren Sie das Smartphone und warten Sie, bis der Startbildschirm erscheint. Stellen Sie anschließend mit adb toolbox erneut eine Verbindung her.
2. Setzen Sie die unterbrochene Aktion fort, sobald das Gerät online ist.

- Samsung Galaxy S21 FE 5G（SM-G990B）

- [Samsung Galaxy S21 FE: Modell und Android-16-Handbuch](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### Ursprüngliche Apps oder Dateien im Wartungsmodus nicht auffindbar

One UI 5 oder neuer.

1. Nach der Reparatur öffnet der Eigentümer „Einstellungen → Gerätewartung → Wartungsmodus“, wählt die Option zum Beenden und Neustarten und bestätigt bei Aufforderung seine Identität.
2. Kehren Sie nach dem Neustart zum eigenen Konto zurück und prüfen Sie Apps oder Dateien erneut in adb toolbox.

- [Samsung: Wartungsmodus](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### Dateien aus einer geklonten Chat-App in adb toolbox nicht auffindbar

Auf Galaxy Note10+ mit Android 11 werden Downloads von „Dual Messenger“ getrennt gespeichert.

1. Öffnen Sie auf dem Smartphone „Eigene Dateien → Interner Speicher → DualApp → DCIM“ und dann den Ordner der Chat-App.
2. Wenn „Eigene Dateien“ Kopieren oder Teilen erlaubt, speichern Sie die Dateien in einem normalen Ordner des Eigentümerkontos wie „Download“ und prüfen Sie sie dann in adb toolbox.

- Samsung Galaxy Note10+

- [Samsung: Dual Messenger](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### Mehrere Apps auf verwaltetem Samsung-Gerät erlauben keine Screenshots

Android 8 oder neuer mit Knox Manage und administrativ deaktivierter Screenshot-Berechtigung.

1. Öffnen Sie auf dem Smartphone oder im Arbeitsprofil mehrere normale Seiten und testen Sie die integrierte Screenshot-Funktion.
2. Meldet das Smartphone eine administrative Sperre, lassen Sie die Administration die Screenshot-Berechtigung in Knox Manage prüfen.

- [Samsung Knox Manage: Screenshot-Berechtigung](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### Verbindung beim Computeranschluss oder Wechsel des USB-Verwendungszwecks getrennt

Die Verbindung bricht ab, wenn ein Galaxy S20 (One UI 5.1, Android 13) an den Computer angeschlossen wird oder bei einem Galaxy S23 (One UI 9, Android 17) der USB-Verwendungszweck auf „Dateiübertragung“ wechselt.

1. Warten Sie, bis das Smartphone wieder in der Geräteliste erscheint.
2. Setzen Sie die unterbrochene Aktion nach erneuter Verbindung fort.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Samsung One UI 9: Systemversion](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### Computer-Debugging beendet DeX auf DeX Station

Das Smartphone führt DeX über die Dockingstation DeX Station aus.

1. Um DeX weiterzuverwenden, verbinden Sie Smartphone und Debugging-Gerät mit demselben vertrauenswürdigen Netzwerk.
2. Unterstützt das Smartphone drahtloses Debugging, können Sie drahtlos weiterarbeiten.

- [Samsung DeX Station: Debugging](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### Nach einer Stunde Bildschirmsperre lädt das Smartphone am Computer nur

One UI 7 mit „USB-Verbindungen bei Sperre blockieren“. Nach einer Stunde Sperre werden neu angeschlossene USB-Geräte eingeschränkt.

1. Fordert das System Entsperren und erneutes Verbinden, entsperren Sie zuerst das Smartphone.
2. Verbinden Sie den Computer erneut und prüfen Sie, ob USB-Debugging wieder funktioniert.

- [Samsung One UI 7: USB-Einschränkungen bei Bildschirmsperre](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### Kopplungsdienst im Energiesparmodus nicht auffindbar

Bei aktiviertem „長エネスイッチ“ (Energiesparschalter).

1. Deaktivieren Sie „長エネスイッチ“ vorübergehend und bleiben Sie mit demselben WLAN verbunden.
2. Kehren Sie zu adb toolbox zurück und koppeln Sie erneut.

- AQUOS sense8

- [AQUOS sense8: Energiespareinstellungen](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### Smartphone schaltet sich kurz nach dem Entfernen aus der Ladeschale automatisch aus

Android 14 mit USB-Energiesparen und automatischem Ausschalten nach Trennung der Stromversorgung.

1. Starten und entsperren Sie das Smartphone und suchen Sie unter „Einstellungen → Akku“ nach „USB Power Saving“ (USB-Energiesparen).
2. Prüfen Sie die Einstellung zum automatischen Ausschalten nach dem Trennen der Stromversorgung („Automatic power OFF“). Haben Sie diese selbst eingerichtet, können Sie die Wartezeit verlängern oder das automatische Ausschalten deaktivieren. Stellen Sie anschließend in adb toolbox die Verbindung erneut her.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro: USB-Energiesparen](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal: USB-Energiesparen](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### Kopplungsdienst nach Wechsel zu Einstellungen bei aktivem STAMINA nicht auffindbar

Prüfen Sie zuerst, ob STAMINA aktiviert ist und das System separate Einstellungen für den Akkuverbrauch von Apps im Hintergrund bietet.

1. Öffnen Sie „Einstellungen → Apps → adb toolbox → Akkuverbrauch der App“.
2. Aktivieren Sie „Hintergrundnutzung zulassen“, wählen Sie „Uneingeschränkt“ und kehren Sie zur Kopplung zurück.

- [Sony: STAMINA-Einstellungen](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony: Akkueinstellungen für Apps](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### USB-Verbindung öffnet Auswahl des Verwendungszwecks

1. Behalten Sie den aktuellen Verwendungszweck bei und schließen Sie den Dialog.
2. Erscheint zusätzlich „USB-Debugging zulassen“, prüfen Sie zuerst, ob es Ihr eigener Computer ist, und erlauben Sie erst dann die Verbindung.
3. Prüfen Sie am Computer, ob das Smartphone noch in der Geräteliste steht.

- [Xperia: USB-Verbindungen](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### Build-Nummer fehlt, Bestätigungstaste aktiviert keine Entwickleroptionen

Android 11 mit „SVN“ unter den Softwareinformationen.

1. Öffnen Sie „Einstellungen → Über das Telefon → Softwareinformationen“ und bewegen Sie den Cursor auf „SVN“.
2. Drücken Sie wiederholt die linke Softkey-Taste unter dem Bildschirm, bis die Meldung erscheint, dass der Entwicklermodus aktiviert ist. Kehren Sie zu den Einstellungen zurück und prüfen Sie, ob „Entwickleroptionen“ angezeigt wird.

- TCL FLIP Go（4058W）

- [TCL FLIP Go: Offizielles Modell und Support](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### Kopplungssuche stoppt bei ausgeschaltetem Bildschirm

Jelly 2 (Android 11) und Jelly Star (Android 13). Stoppt die Suche trotz geänderter Akkuoptimierung weiterhin bei ausgeschaltetem Bildschirm, prüfen Sie diese beiden Einstellungen.

1. Erlauben Sie adb toolbox unter „Einstellungen → DuraSpeed“ die Hintergrundausführung.
2. Öffnen Sie „Einstellungen → Intelligente Unterstützung → App blocker“ und stellen Sie sicher, dass adb toolbox nicht blockiert wird. Koppeln Sie anschließend erneut.

- [Android 11: Hintergrundausführung](https://www.unihertz.com/products/jelly-2)
- [Android 13: Hintergrundausführung](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### Suche stoppt beim Einstellungswechsel oder ausgeschaltetem Bildschirm

OriginOS mit Verwaltung des Hintergrundverbrauchs in den Akkueinstellungen.

1. Stoppt nur die Suche in adb toolbox, wählen Sie unter „Einstellungen → Akku → Hintergrundverbrauch verwalten“ die App adb toolbox aus und aktivieren Sie „Hohen Energieverbrauch im Hintergrund zulassen“.
2. Wird bei aktiviertem „Schlafmodus“ auch die WLAN-Verbindung getrennt, deaktivieren Sie diesen vorübergehend unter „Einstellungen → Akku“. Verbinden Sie das Smartphone wieder mit dem WLAN und stellen Sie anschließend in adb toolbox die Verbindung erneut her.

- [vivo: Hintergrundverbrauch und Netzwerkzugriff](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo: WLAN-Abbrüche im Schlafmodus](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### Smartphone wechselt bei Debugging-Abbruch zu mobilen Daten

OriginOS mit Netzwerkassistent und aktiviertem automatischem Datennetzwechsel.

1. Deaktivieren Sie vorübergehend unter „Einstellungen → WLAN → Netzwerkassistent“ die Option „Automatisch zum Datennetz wechseln“. Verbinden Sie das Smartphone wieder mit dem bisherigen WLAN. Öffnen Sie anschließend adb toolbox und stellen Sie die Verbindung erneut her.

- [vivo: Automatischen Datennetzwechsel prüfen](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Screenshot auf Passwortseite ist schwarz

OriginOS 4 (Android 14) mit sicherer Eingabe oder Screenshot-/Bildschirmaufnahmeschutz.

1. Geben Sie das Passwort auf dem Smartphone ein und erstellen Sie den Screenshot erst nach Verlassen der Passwortseite.

- vivo S18

- [vivo S18: Systemspezifikationen](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB verbunden, aber simulierte Berührungen ohne Wirkung

Manche OriginOS- oder Funtouch-OS-Smartphones bieten in den Entwickleroptionen „Simulierte USB-Berührungen“.

1. Aktivieren Sie „Simulierte USB-Berührungen“ in den Entwickleroptionen und versuchen Sie anschließend erneut, eine Berührung zu simulieren.
2. Stellen Sie die ursprüngliche Einstellung nach dem Debugging wieder her.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Entwickleroptionen nach Scan der Sicherheits-App verschwunden

1. Öffnen Sie „Über das Telefon“ und tippen Sie wiederholt auf die OS- oder MIUI-Version.
2. Öffnen Sie unter „Weitere Einstellungen“ die Entwickleroptionen und prüfen Sie „USB-Debugging“.
3. Führen Sie Scans oder Optimierungen der Sicherheits-App erst nach dem Debugging durch.

- [Modelle und Systemversionen](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Funktionen des Telefonmanagers](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Entwickleroptionen nach Optimierung ausgeblendet](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Entwickleroptionen öffnen](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### Sofortiger Fehler nach Eingabe des Kopplungscodes

Prüfen Sie, ob MIUI unter „Benachrichtigungsverwaltung“ die „Benachrichtigungsanzeige“ anbietet.

1. Öffnen Sie „Benachrichtigungsverwaltung → Benachrichtigungsanzeige“ und wählen Sie den nativen Stil.
2. Öffnen Sie das Codefenster erneut und geben Sie den neuen sechsstelligen Code in der Kopplungsbenachrichtigung ein.
3. Sobald unter „Drahtloses Debugging → Gekoppelte Geräte“ ein neuer Eintrag erscheint, stellen Sie mit adb toolbox eine Verbindung her.


<a id="xiaomi-network-switching"></a>

##### Debugging-Abbruch nach automatischem Netzwerkwechsel

Hat das Smartphone beim Abbruch das Netz gewechselt, suchen Sie in den Einstellungen nach „Netzwerkwechsel“.

1. Öffnen Sie „Einstellungen → WLAN → Netzwerkbeschleunigung“ und suchen Sie „Netzwerkwechsel“.
2. Deaktivieren Sie „Netzwerkwechsel“ vorübergehend und verbinden Sie das Smartphone wieder mit dem zum Debuggen verwendeten vertrauenswürdigen WLAN. Besteht weiterhin keine Debugging-Verbindung, lesen Sie die Hinweise unter [WLAN-Wechsel oder Smartphone-Neustart](#adb-reconnect-after-network).

- [Xiaomi: Netzwerkwechsel](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### Smartphone verbunden, aber simulierte Tastendrücke ohne Wirkung

Android 12 mit „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen.

1. Aktivieren Sie „USB-Debugging“ und „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen.
2. Fordert das System eine Bestätigung Ihres Kontos oder Ihrer SIM-Karte, schließen Sie diese zuerst anhand der Anweisungen auf dem Smartphone ab.
3. Starten Sie das Smartphone neu und stellen Sie in adb toolbox die Verbindung erneut her. Prüfen Sie anschließend, ob die simulierten Tastendrücke jetzt eine Wirkung haben.

- Mi 11X

- [Android: Offizielle Einrichtung für Geräte-Debugging](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### Smartphone verbunden, aber Aktion wegen fehlender Berechtigung abgelehnt

Prüfen Sie, ob „USB-Debugging (Sicherheitseinstellungen)“ in den Entwickleroptionen vorhanden ist.

1. Aktivieren Sie in den Entwickleroptionen sowohl „USB-Debugging“ als auch „USB-Debugging (Sicherheitseinstellungen)“.
2. Fordert das Smartphone eine Bestätigung Ihres Kontos oder Ihrer SIM-Karte, folgen Sie den Anweisungen auf dem Bildschirm.
3. Stellen Sie die Verbindung erneut her und wiederholen Sie die Aktion, für die zuvor eine fehlende Berechtigung gemeldet wurde. Private Dateien anderer Apps sind möglicherweise weiterhin nicht lesbar.
4. Reagieren simulierte Tasten weiterhin nicht, starten Sie das Smartphone neu. Prüfen Sie die Funktion nach erneuter Verbindung.


<a id="miui-debugging-sim-account"></a>

##### Smartphone verlangt beim Aktivieren von Debugging eine Kontoanmeldung oder SIM-Karte

Diese Meldung kann bei einigen MIUI- oder HyperOS-Smartphones beim Aktivieren von „USB-Debugging (Sicherheitseinstellungen)“ oder „Über USB installieren“ erscheinen.

1. Lassen Sie das Smartphone mit dem Internet verbunden. Folgen Sie den Anweisungen auf dem Bildschirm und melden Sie sich bei Ihrem eigenen Xiaomi-Konto an oder prüfen Sie, ob das Smartphone Ihre eigene SIM-Karte erkennt.
2. Kehren Sie zu den Entwickleroptionen zurück und versuchen Sie erneut, den Schalter zu aktivieren. Erscheint weiterhin „Vorübergehend eingeschränkt“, wenden Sie sich an den Xiaomi-Kundendienst.

- [Xiaomi: SIM-Einschränkungen bei USB-Installation](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Statt der geklonten App öffnet sich die Original-App

MIUI oder HyperOS mit aktivierten „Dual-Apps“.

1. Tippen Sie auf dem Startbildschirm des Zielsmartphones auf das App-Symbol mit der Dual-App-Markierung.
2. Arbeiten Sie erst weiter, wenn das Konto der geklonten App sichtbar ist.

- [Xiaomi: Dual-Apps](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android: Apps für einen bestimmten Benutzer starten](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB verbunden, aber APK-Installation über USB blockiert

MIUI mit eigenem Schalter „Über USB installieren“ in den Entwickleroptionen und Fehler INSTALL_FAILED_USER_RESTRICTED.

1. Prüfen Sie zuerst die Vertrauenswürdigkeit der Paketquelle. Entsperren Sie das Smartphone und suchen Sie nach einer offenen Installationsbestätigung.
2. Aktivieren Sie „Über USB installieren“, falls ausgeschaltet, und installieren Sie die APK erneut. Alternativ installieren Sie aus dem ursprünglichen App-Store.
3. Wird beim Aktivieren eine Kontoanmeldung oder SIM-Erkennung verlangt, siehe [Smartphone verlangt Kontoanmeldung oder SIM-Karte](#miui-debugging-sim-account).

- [Xiaomi: Einschränkungen bei USB-Installation](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### System auswählen

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### Firewall blockiert drahtlose Verbindung

Prüfen Sie die Firewall-Einstellungen, falls Sie dort WLAN- oder Hintergrundnetzwerkzugriff für adb toolbox eingeschränkt haben.

1. Erlauben Sie adb toolbox in der CalyxOS-Firewall Zugriff auf das aktuelle Netzwerk und koppeln Sie erneut.

- [CalyxOS: Netzwerkzugriff in der Firewall erlauben](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### USB-Debugging bei gesperrtem Bildschirm nicht startbar

Die Standard-USB-Einstellung beschränkt neue USB-Geräte bei Bildschirmsperre. Erlaubt Ihr Fairphone 5 trotzdem neue Geräte im gesperrten Zustand, aktualisieren Sie auf CalyxOS 6.4.1 oder neuer.

1. Entsperren Sie zuerst das Smartphone und verbinden Sie Ihren Computer erneut.
2. Ist nach dem Entsperren weiterhin nur Laden möglich, prüfen Sie unter „Einstellungen → Sicherheit und Datenschutz → USB einschränken“, ob Verbindungen immer abgelehnt werden. Sind Verbindungen bereits erlaubt, aber es erscheint keine Abfrage, lesen Sie [Keine Abfrage „USB-Debugging zulassen“](#usb-authorization-missing).

- [CalyxOS: Standard-USB-Einschränkungen](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5: USB-Verbindungseinschränkungen](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### „Drahtloses Debugging“ fehlt in den Schnelleinstellungen

Nach einem Upgrade von einer älteren Version auf Android 17 kann die Schnellschaltfläche verschwinden.

1. Aktivieren Sie „Drahtloses Debugging“ unter „Einstellungen → System → Entwickleroptionen“.

- [Android: Drahtloses Debugging einrichten](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### Gerät nach Entzug der Netzwerkberechtigung nicht auffindbar

Ohne Netzwerkberechtigung kann adb toolbox auch über die lokale Adresse keine Verbindung zu diesem Smartphone herstellen.

1. Aktivieren Sie in der App-Info von adb toolbox die Netzwerkberechtigung und koppeln Sie erneut. Bleibt die Suche erfolglos, siehe [Endlose Suche nach Kopplungsdienst](#pairing-service-search).

- [GrapheneOS: Netzwerkberechtigung](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### Auch nach Entsperren nur Laden möglich

Prüfen Sie, ob der USB-C-Port auf „Nur laden“ eingestellt ist.

1. Öffnen Sie „Einstellungen → Sicherheit → Exploit-Schutz → USB-C-Port“ und prüfen Sie den Portmodus.
2. Wählen Sie für USB-Debugging die Standardeinstellung „Nur laden bei Sperre“. Entsperren Sie das Smartphone und verbinden Sie es anschließend mit Ihrem eigenen Computer. Erscheint keine Autorisierungsabfrage, lesen Sie [Keine Abfrage „USB-Debugging zulassen“](#usb-authorization-missing).

- [GrapheneOS: USB-C-Porteinstellungen](https://grapheneos.org/faq#file-transfer)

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

## Drahtlose Kopplung fehlgeschlagen


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### „Drahtloses Debugging“ nicht auffindbar

1. Die Kopplung per Code benötigt Android 11 oder neuer. Prüfen Sie die Version unter „Einstellungen → Über das Telefon“ und suchen Sie in den Entwickleroptionen „Drahtloses Debugging“.
2. Ist auf dem Smartphone nur der Hotspot aktiv oder nur ein Netzwerkkabel angeschlossen, verbinden Sie es zuerst mit einem vertrauenswürdigen WLAN. Ist der Schalter sichtbar, lässt sich aber nicht betätigen, folgen Sie den Hinweisen unter [Debugging-Schalter ausgegraut oder blockiert](#debugging-switch-blocked).
3. Fehlt der Schalter, können Sie [drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md).

- [Android: Drahtloses Debugging](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### Suche nach Kopplungsdienst läuft endlos

1. Öffnen Sie zuerst auf dem Zielgerät „Gerät mit Kopplungscode koppeln“ und lassen Sie das Fenster geöffnet. Erlauben Sie adb toolbox in den Smartphone-Einstellungen die Hintergrundausführung. Erscheint ab Android 17 eine Abfrage zum lokalen Netzwerk, tippen Sie auf „Zulassen“. Haben Sie zuvor abgelehnt, aktivieren Sie die Berechtigung für das lokale Netzwerk in den App-Berechtigungen von adb toolbox.
2. Verbinden Sie beim Zugriff auf ein anderes Gerät beide mit demselben vertrauenswürdigen WLAN. Blockiert ein Gastnetz Verbindungen zwischen Geräten, wechseln Sie das Netzwerk.
3. Existiert bereits eine Kopplung auf dem Smartphone, siehe [Gekoppelt, aber keine Verbindung](#adb-paired-no-connection).

- [Android: Drahtloses Debugging](https://developer.android.com/tools/adb#wireless)
- [Android: Berechtigung für lokale Netzwerke](https://developer.android.com/privacy-and-security/local-network-permission)
- [Client-Isolierung am Router](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Kopplungscode vorhanden, aber keine Benachrichtigung

1. Entsperren Sie das Smartphone und suchen Sie in der Benachrichtigungsleiste nach der Kopplungsbenachrichtigung von adb toolbox. Bei aktiviertem Benachrichtigungs-Cooldown kann sie nur dort erscheinen.
2. Erlauben Sie ab Android 13 unter „Einstellungen → Apps → adb toolbox → Benachrichtigungen“ Benachrichtigungen und koppeln Sie erneut.
3. Wurde adb toolbox gerade beendet, öffnen Sie es erneut. Ist die App im privaten Bereich oder im Arbeitsprofil installiert, entsperren Sie zuerst den privaten Bereich beziehungsweise aktivieren Sie das Arbeitsprofil wieder. Öffnen Sie anschließend die App. Werden Benachrichtigungsinhalte beim Teilen des Bildschirms ausgeblendet, beenden Sie die Bildschirmfreigabe und koppeln Sie erneut.

- [Android 13: Benachrichtigungsberechtigung](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15: Bildschirmfreigabe](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### Kopplungscode abgelaufen oder sofortiger Fehler nach Eingabe

1. Kehren Sie zu „Drahtloses Debugging“ zurück und öffnen Sie das Codefenster erneut.
2. Lassen Sie das Codefenster geöffnet. Geben Sie für das eigene Smartphone den neuen sechsstelligen Code in der Kopplungsbenachrichtigung ein. Fehlt diese, siehe [Code vorhanden, aber keine Benachrichtigung](#pairing-notification-missing). Aktualisieren Sie für ein anderes Gerät Code und Kopplungsport im Kopplungsformular von adb toolbox.
3. Verschwindet das Codefenster nach dem Schließen oder Verlassen der Einstellungen, öffnen Sie es erneut und folgen Sie den [Schritten zur lokalen Kopplung](local-connection.md#section-2) oder den [Schritten zur Remote-Kopplung](remote-connection.md#section-2).

- [Android: Drahtlose Kopplung](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Verbindung nach einem Abbruch wiederherstellen


<a id="adb-background-disconnect"></a>

### Verbindung bricht bei Bildschirmsperre oder im Hintergrund ab

1. Entsperren Sie das Smartphone und prüfen Sie, ob es mit dem WLAN verbunden und „Drahtloses Debugging“ aktiviert ist. Stellen Sie anschließend die Verbindung erneut her.
2. Bricht die Verbindung beim Verlassen von adb toolbox ab, erlauben Sie Hintergrundausführung in den Akkueinstellungen der App.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### WLAN gewechselt oder Smartphone neu gestartet

1. Entsperren Sie bei Geräten mit systemseitigem drahtlosem Debugging zuerst das Gerät und verbinden Sie es mit dem WLAN. Öffnen Sie anschließend die Seite „Drahtloses Debugging“ und stellen Sie mit der dort aktuell angezeigten IP-Adresse und dem Verbindungsport die Verbindung erneut her.
2. Wenn Sie ein anderes Gerät über den festen Port 5555 verbinden und das WLAN gewechselt haben, prüfen Sie die IP-Adresse dieses Geräts. Nach einem Neustart muss der feste Port normalerweise erneut aktiviert werden. Haben Sie ihn durch Kopplung über die Benachrichtigung aktiviert, folgen Sie den [Schritten zur Wiederherstellung auf dem eigenen Smartphone](local-connection.md#tcpip-reconnect). Haben Sie ihn über einen Computer aktiviert, folgen Sie der [Anleitung zum erneuten Aktivieren über einen Computer](open-wireless-debugging.md#after-restart).

- [Android: Drahtlose Verbindungsprobleme beheben](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### Gekoppelt, aber keine Verbindung

1. Besteht die Kopplung noch, verwenden Sie die aktuelle IP-Adresse und den Verbindungsport auf „Drahtloses Debugging“. Für das eigene Smartphone siehe [Lokale Wiederverbindung](local-connection.md#connection-check), für andere Geräte [Erneute Remote-Verbindung](remote-connection.md#already-paired).
2. Scheitert die Verbindung nur bei aktivem VPN, prüfen Sie, ob das VPN lokalen Netzwerkzugriff erlaubt.
3. Bei fehlender Autorisierung oder fehlendem Kopplungseintrag koppeln Sie erneut. Haben Sie gerade den App-Speicher von adb toolbox gelöscht, entfernen Sie zuerst auf dem Zielsmartphone den alten Kopplungseintrag und koppeln Sie anschließend erneut.

- [Android: Drahtlose Verbindungsprobleme beheben](https://developer.android.com/tools/adb#wireless)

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

## Eingeschränkte ADB-Berechtigungen


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### Debugging-Schalter ausgegraut oder blockiert

1. Wechseln Sie bei aktivem Gast- oder anderem Benutzer zum Eigentümerkonto zurück und öffnen Sie dann die Entwickleroptionen.
2. Wird das Smartphone von Eltern, Schule oder Unternehmen verwaltet, fragen Sie die zuständige Person, ob Debugging erlaubt ist.

- [Android-Verwaltungsrichtlinien](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Family Link: Android-Geräteeinstellungen](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### Verbunden, aber Aktionen werden wegen fehlender Berechtigung abgelehnt

1. Sind nur Apps mit Aktentaschensymbol betroffen, fragen Sie die Administration, ob das Arbeitsprofil Debugging erlaubt.
2. Können Sie System-Apps nicht deaktivieren oder deinstallieren, suchen Sie unter „Einstellungen → Apps“ die entsprechenden Schaltflächen. Bei Datei- oder Screenshot-Problemen siehe [Dateien unlesbar oder Screenshots schwarz](#adb-files-and-screenshots).
3. Funktionieren Ziffern, aber keine chinesischen Zeichen oder Emojis, wechseln Sie in adb toolbox zurück zu „Texteingabemodus (Standard)“ und geben Sie den Text erneut ein.

- [Android: Debugging-Richtlinien für Arbeitsprofile](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### Einige Dateien nicht lesbar oder Screenshots schwarz

1. Entsperren Sie das Smartphone nach einem Neustart einmal, bevor Sie auf gemeinsamen Speicher zugreifen. Liegt die Datei bei einem anderen Benutzer oder im Arbeitsprofil, öffnen Sie die ursprüngliche App dort und verwenden Sie erlaubte Teilen- oder Exportfunktionen. Ein Benutzerwechsel gewährt ADB nicht automatisch Dateizugriff auf dessen Speicher.
2. Ab Android 11 kann „Lokale Dateien“ in adb toolbox nicht auf `Android/data` anderer Apps zugreifen. Exportieren Sie benötigte Dateien aus der ursprünglichen App.
3. Erstellen Sie bei schwarzem Screenshot zunächst eine Aufnahme des Startbildschirms. Funktioniert diese, prüfen Sie in der ursprünglichen App, ob sich die gewünschten Inhalte teilen oder exportieren lassen.

- [Android: Screenshot-Sperren für geschützte Fenster](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android: Speicherzugriff bei mehreren Benutzern](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### APK-Installation oder Update fehlgeschlagen

1. Suchen Sie unten den von adb toolbox angezeigten Fehlercode. Prüfen Sie bei Installationsabfragen auf dem Smartphone zuerst App-Namen und Paketquelle.

<a id="apk-signature-mismatch"></a>

#### Signaturen stimmen nicht überein

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

Die Signatur des neuen Installationspakets stimmt nicht mit der Signatur der bereits installierten App überein. Aktualisieren Sie die App über den ursprünglichen Store oder fordern Sie vom Herausgeber ein Paket mit derselben Signatur an. Muss die App zuvor deinstalliert werden, sichern Sie zuerst die App-Daten.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Systemversion nicht kompatibel

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK bedeutet, dass das Paket eine neuere Android-Version benötigt. Verwenden Sie eine mit Ihrem System kompatible Version. DEPRECATED_SDK_VERSION bedeutet, dass das System eine für ein altes Android entwickelte App blockiert. Laden Sie eine neue Version vom Herausgeber herunter.

<a id="apk-missing-split"></a>

#### Installationspaket unvollständig

- `INSTALL_FAILED_MISSING_SPLIT`

Die App besteht aus mehreren Installationsdateien, von denen einige fehlen. Installieren Sie aus dem ursprünglichen Store oder fordern Sie das vollständige Paket beim Herausgeber an.

<a id="apk-version-downgrade"></a>

#### Eine ältere Version lässt sich nicht über die installierte Version installieren

- `INSTALL_FAILED_VERSION_DOWNGRADE`

Ihr Paket ist älter als die installierte App. Verwenden Sie dieselbe oder eine neuere Version.

<a id="apk-verification-failed"></a>

#### Installationsprüfung fehlgeschlagen

- `INSTALL_FAILED_VERIFICATION_FAILURE`

Das Paket hat die Systemprüfung nicht bestanden. Lesen Sie zuerst den Hinweis auf dem Smartphone und beziehen Sie das Paket dann aus dem ursprünglichen Store oder vom Herausgeber.

<a id="apk-install-confirmation-cancelled"></a>

#### Installationsbestätigung abgebrochen

- `INSTALL_FAILED_ABORTED: User rejected permissions`

Die Installationsanfrage wurde auf dem Smartphone abgelehnt. Entsperren Sie es, starten Sie die Installation erneut, prüfen Sie beim Hinweis den App-Namen und bestätigen Sie.

- [Android: Regeln für App-Updates](https://developer.android.com/google/play/app-updates)
- [Android: Erforderliche Betriebssystemversion für Apps](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14: Einschränkungen für alte Apps](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle: Einschränkungen bei der Installation mehrteiliger Pakete](https://developer.android.com/guide/app-bundle#other_considerations)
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

## USB-Debugging unterbrochen


<a id="usb-authorization-missing"></a>

### Keine Abfrage „USB-Debugging zulassen“

1. Entsperren Sie das Smartphone und prüfen Sie, ob „USB-Debugging“ in den Entwickleroptionen aktiviert ist. Bereits autorisierte Computer lösen eventuell keine neue Abfrage aus. Zeigt Open Wireless Debugging am Computer in der Geräteliste „Ready“ (Bereit), können Sie direkt fortfahren.
2. Entfernen Sie angeschlossene USB-Sticks, Tastaturen oder andere Zubehörgeräte. Ist der Schalter bei verwalteten Smartphones ausgegraut, lassen Sie die Administration prüfen, ob USB-Datenübertragung erlaubt ist.


<a id="usb-locked-charge-only"></a>

### Nach Bildschirmsperre nur noch Laden möglich

1. Entsperren Sie zuerst das Smartphone und prüfen Sie, ob der Computer es erkennt.


<a id="usb-mode-disconnect"></a>

### Verbindung nach Wechsel des USB-Verwendungszwecks getrennt

1. Entsperren Sie das Smartphone und wählen Sie wieder den USB-Verwendungszweck, der vor dem Verbindungsabbruch eingestellt war.
2. Prüfen Sie bei der Autorisierungsabfrage, ob es Ihr Computer ist, und tippen Sie auf „Zulassen“. Erscheint keine Abfrage, siehe [Keine Abfrage „USB-Debugging zulassen“](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Siehe [Fehlerbehebung in der TV-Verbindungsanleitung](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Siehe [Fehlerbehebung in der Computeranleitung](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Siehe [Fehlerbehebung in der TV-Verbindungsanleitung](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Siehe [Fehlerbehebung in der Computeranleitung](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Siehe [Fehlerbehebung in der Computeranleitung](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Siehe [Fehlerbehebung in der Computeranleitung](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Siehe [Fehlerbehebung in der Computeranleitung](open-wireless-debugging.md#chromebook-usb-debugging-port).
