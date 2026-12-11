<a id="tutorial-open-wireless-debugging"></a>

# Drahtloses Debugging über einen Computer aktivieren (ab Android 5.0)

Aktivieren Sie mit Open Wireless Debugging und einem USB-Datenkabel den festen Port 5555 auf ADB-fähigen Smartphones ab Android 5.0. Stellen Sie anschließend mit adb toolbox eine Verbindung zum Smartphone her.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Vorbereitung](#preparation-title)
- [Anwendung herunterladen und entpacken](#download)
- [USB-Debugging auf dem Smartphone aktivieren](#prepare-phone)
- [Drahtloses Debugging am Computer aktivieren](#run-tool)
- [Smartphone mit adb toolbox verbinden](#connect-in-adb-toolbox)
  - [Das eigene Smartphone verbinden](#connect-own-phone)
  - [Ein anderes Smartphone verbinden](#connect-another-phone)
- [Verbindung überprüfen](#connection-check)
- [Häufige Fragen](#common-problems)
  - [Computeranwendung startet nicht oder erkennt das Smartphone nicht](#computer-usb-problems)
  - [Aktivierung von drahtlosem Debugging fehlgeschlagen](#enable-problems)
  - [Keine Verbindung oder Abbrüche nach erfolgreicher Aktivierung](#connection-problems)
  - [Besondere Geräte](#device-debugging-restrictions)

Verbinden Sie das Smartphone zuerst per USB-Datenkabel mit dem Computer und aktivieren Sie mit Open Wireless Debugging den ADB-Port `5555`. Nach dem Abziehen des Kabels können Sie mit adb toolbox eine Verbindung zum Smartphone herstellen. Es benötigt Android 5.0 oder neuer, muss ADB unterstützen und USB-Debugging zulassen.

1. [Wählen Sie die Computerversion](#download), laden Sie Open Wireless Debugging herunter und entpacken Sie es.

   [v1.0.6 von GitHub herunterladen](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub-Projekt öffnen](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Verbinden Sie das Smartphone per USB-Datenkabel, [aktivieren Sie USB-Debugging und autorisieren Sie den Computer](#prepare-phone).

3. Warten Sie unter „USB devices“ auf „Ready“, markieren Sie das Smartphone und klicken Sie auf „Enable wireless debugging“. Ziehen Sie das Kabel erst nach der Erfolgsmeldung ab.

4. Wählen Sie in adb toolbox [das eigene Smartphone verbinden](#connect-own-phone) oder [ein anderes Smartphone verbinden](#connect-another-phone) und geben Sie Port `5555` ein.


adb toolbox benötigt Android 7.0 oder neuer. Zum Verbinden eines Smartphones mit Android 5 oder 6 installieren Sie adb toolbox auf einem anderen Smartphone und folgen den [Schritten zur Remote-Verbindung](#connect-another-phone).

<a id="preparation-title"></a>

## Vorbereitung

- Halten Sie einen Computer und ein USB-Kabel zur Dateiübertragung bereit.
- Lassen Sie das Smartphone entsperrt und achten Sie auf die USB-Debugging-Autorisierungsabfrage.

<a id="download"></a>

## Anwendung herunterladen und entpacken

1. Wählen Sie für Windows x64. Wählen Sie beim Mac je nach Chip Apple Silicon oder Intel und bei Linux je nach Prozessor x64 oder ARM64. Entpacken Sie nach dem Download alle Dateien des ZIP- oder .tar.xz-Pakets in denselben Ordner.


[v1.0.6 von GitHub herunterladen](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub-Projekt öffnen](https://github.com/jarhot1992/adb-usb-to-wifi)

v1.0.6 von der offiziellen Website herunterladen

- [Für Windows x64 herunterladen](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Für x64-Computer mit Windows 10 und 11. Unter Windows 11 ARM64 können Sie versuchen, die Anwendung im x64-Kompatibilitätsmodus auszuführen. · 17.0 MiB

  Entpacken und öffnen `Open Wireless Debugging.exe`

- [Für macOS Apple Silicon herunterladen](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Für Macs mit Apple-Chip und macOS 12 oder neuer. · 13.6 MiB

  Entpacken und öffnen `Open Wireless Debugging.app`

- [Für macOS Intel herunterladen](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Für Intel-Macs mit macOS 12 oder neuer. · 14.8 MiB

  Entpacken und öffnen `Open Wireless Debugging.app`

- [Für Linux x64 herunterladen](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Benötigt eine Linux-Desktopumgebung, GTK 3 und die Berechtigung zum Zugriff auf USB-Geräte. · 10.5 MiB

  Entpacken und öffnen `open-wireless-debugging`

- [Für Linux ARM64 herunterladen](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Benötigt eine Linux-Desktopumgebung, GTK 3 und die Berechtigung zum Zugriff auf USB-Geräte. · 9.2 MiB

  Entpacken und öffnen `open-wireless-debugging`

<a id="prepare-phone"></a>

## USB-Debugging auf dem Smartphone aktivieren

1. Öffnen Sie „Einstellungen → Über das Telefon“ und suchen Sie nach der Build-Nummer (Build number, interne Versionsnummer). Bei Samsung Galaxy steht sie meist unter „Telefoninfo → Softwareinformationen → Buildnummer“. Finden Sie den Eintrag nicht, suchen Sie in den Einstellungen nach „Build-Nummer“.

   ![„Build number“ (Build-Nummer) steht unten auf der Seite „Über das Telefon“.](../assets/tutorials/t2.webp)

   „Build number“ (Build-Nummer) steht unten auf der Seite „Über das Telefon“.

2. Tippen Sie siebenmal auf „Build-Nummer“ und geben Sie bei Aufforderung Ihre Sperrbildschirm-PIN oder Ihr Passwort ein. Nach „Sie sind jetzt Entwickler“ oder einer ähnlichen Meldung kehren Sie zu den Einstellungen zurück.

3. Kehren Sie zu den Einstellungen zurück und öffnen Sie „Entwickleroptionen“ (Developer options). Der Eintrag befindet sich meist unter „System“. Sie können auch direkt in den Einstellungen danach suchen.

   ![Öffnen Sie unter „System“ die „Developer options“ (Entwickleroptionen).](../assets/tutorials/t3.webp)

   Öffnen Sie unter „System“ die „Developer options“ (Entwickleroptionen).

4. Scrollen Sie nach unten zum Abschnitt „Debugging“ und aktivieren Sie „USB-Debugging“ (USB debugging). Erscheint eine Bestätigungsabfrage, tippen Sie auf „OK“.

   ![Der Schalter „USB debugging“ (USB-Debugging) in den Entwickleroptionen ist aktiviert.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Der Schalter „USB debugging“ (USB-Debugging) in den Entwickleroptionen ist aktiviert.

5. Entsperren Sie das Smartphone, verbinden Sie es per USB-Datenkabel mit dem Computer und öffnen Sie dort das gerade entpackte Open Wireless Debugging.

6. Wenn „USB-Debugging zulassen?“ mit dem RSA-Fingerabdruck des Computers erscheint, prüfen Sie, ob es der gerade verbundene Computer ist, und tippen Sie auf „Zulassen“.

   Wurde dieser Computer bereits autorisiert, erscheint eventuell keine neue Abfrage. Fehlt das Smartphone in der Liste oder ist weiterhin eine Autorisierung erforderlich, folgen Sie den [Schritten zur Fehlerbehebung bei fehlender Geräteerkennung](#computer-usb-problems).


- Besteht noch keine Verbindung, prüfen Sie [USB-Autorisierung und Verbindungsstatus](usb-debugging.md#connection-check).
- Fehlt der USB-Debugging-Schalter oder ist er ausgegraut, suchen Sie die [Debugging-Einstellungen nach Marke](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Drahtloses Debugging am Computer aktivieren

1. Starten Sie die Anwendung im entpackten Ordner: unter Windows `Open Wireless Debugging.exe`, unter macOS `Open Wireless Debugging.app`, unter Linux `open-wireless-debugging`. Die Schritte am Smartphone stehen unter [USB-Debugging aktivieren und Computer autorisieren](#prepare-phone).

   ![Während die Anwendung auf eine USB-Verbindung wartet, zeigt sie „Plug in your Android device“ (Android-Gerät anschließen).](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   Während die Anwendung auf eine USB-Verbindung wartet, zeigt sie „Plug in your Android device“ (Android-Gerät anschließen).

2. Suchen Sie das Smartphone unter „USB devices“ (USB-Geräte). Warten Sie auf „Ready“ (Bereit), markieren Sie es und klicken Sie auf „Enable wireless debugging“ (Drahtloses Debugging aktivieren). Bei mehreren Smartphones markieren Sie nur das gewünschte.

   Erscheint „Ready“ nicht, siehe [Computer erkennt Smartphone nicht](#computer-usb-problems).

   ![Markieren Sie das Smartphone und klicken Sie unten rechts auf „Enable wireless debugging“.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Markieren Sie das Smartphone und klicken Sie unten rechts auf „Enable wireless debugging“.

3. Ziehen Sie bei „Enabling…“ das Kabel noch nicht ab. Warten Sie, bis der Computer die erfolgreiche Aktivierung meldet.

   ![„Enabling…“ bedeutet, dass drahtloses Debugging gerade aktiviert wird.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   „Enabling…“ bedeutet, dass drahtloses Debugging gerade aktiviert wird.

4. Sobald neben dem Smartphone die grüne Meldung „Wireless debugging is on“ erscheint, können Sie das Kabel abziehen. Manche Versionen zeigen „Wireless debugging enabled“.

   Verbinden Sie anschließend mit adb toolbox [Ihr eigenes Smartphone](#connect-own-phone) oder [ein anderes Smartphone](#connect-another-phone).

   ![IP-Adresse und Port des Smartphones stehen unter der grünen Meldung.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   IP-Adresse und Port des Smartphones stehen unter der grünen Meldung.


<a id="connect-in-adb-toolbox"></a>

## Smartphone mit adb toolbox verbinden


<a id="connect-own-phone"></a>

### Das eigene Smartphone verbinden

1. Öffnen Sie adb toolbox auf dem Smartphone, auf dem Sie gerade drahtloses Debugging aktiviert haben. Tippen Sie unter „Geräte“ auf „Neues Gerät hinzufügen“ und wählen Sie „Lokale Verbindung“.

2. Wählen Sie „Universelle Methode“ und tippen Sie auf „Weiter“. Erscheint die Anleitung „Erste Schritte“, tippen Sie auf „OK“ und scrollen Sie zum Seitenanfang. Deaktivieren Sie „Pairing-Code“ (Pairing code).

3. Tragen Sie als IP-Adresse `127.0.0.1` und als Verbindungsport `5555` ein und tippen Sie auf „Verbinden“. Für das eigene Smartphone ist WLAN nicht erforderlich.


<a id="connect-another-phone"></a>

### Ein anderes Smartphone verbinden

1. Verbinden Sie zuerst beide Smartphones mit demselben WLAN.

2. Notieren Sie die IP-Adresse des anderen Smartphones in der Computeranwendung. Fehlt sie, lesen Sie sie in dessen WLAN-Einstellungen ab.

3. Öffnen Sie adb toolbox auf Ihrem Smartphone, tippen Sie unter „Geräte“ auf „Neues Gerät hinzufügen“ und wählen Sie „Remote-Verbindung“.

4. Wählen Sie „Universelle Methode“ und tippen Sie auf „Weiter“. Erscheint die Anleitung „Erste Schritte“, tippen Sie auf „OK“ und scrollen Sie zum Seitenanfang. Deaktivieren Sie „Pairing-Code“ (Pairing code).

5. Tragen Sie die notierte IP unter „IP-Adresse oder Domain“ (IP address or domain) und `5555` unter „Verbindungsport“ (Connection port) ein. Tippen Sie auf „Verbinden“ (Connect). `192.0.2.10:5555` im Bild ist ein Beispiel; verwenden Sie die tatsächliche IP des Zielsmartphones.

   ![Geben Sie die IP-Adresse des anderen Smartphones und den Verbindungsport 5555 ein.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Geben Sie die IP-Adresse des anderen Smartphones und den Verbindungsport 5555 ein.


<a id="connection-check"></a>

## Verbindung überprüfen

1. Kehren Sie in adb toolbox zu „Geräte“ zurück und prüfen Sie, ob das Smartphone „Verbunden“ anzeigt.

2. Tippen Sie rechts neben dem Smartphone auf das Zahnrad und auf „Dieses Gerät auswählen“. Öffnen Sie nach „Gerät ausgewählt“ das Terminal.

3. Öffnen Sie „Terminal“ und tippen Sie unter „Geräteliste“ auf die Terminalkarte mit dem Namen dieses Geräts. Ist bereits ein Terminal dafür geöffnet, wechseln Sie zu dessen Tab. Geben Sie `pwd` ein und senden Sie den Befehl. Ein angezeigter Ordnerpfad, auch nur `/`, bestätigt, dass das Terminal dieses Geräts reagiert.

   Liefert der Befehl kein Ergebnis, siehe [Verbunden, aber Befehle funktionieren nicht](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Häufige Fragen


<a id="computer-usb-problems"></a>

### Computeranwendung startet nicht oder erkennt das Smartphone nicht

#### Mac meldet, dass der Entwickler nicht verifiziert werden kann

1. Versuchen Sie zuerst, die App zu öffnen. Öffnen Sie dann „Systemeinstellungen → Datenschutz & Sicherheit“, klicken Sie auf „Dennoch öffnen“ und bestätigen Sie. Bei einem verwalteten Mac wenden Sie sich an die Administration.

- [Apple: Apps öffnen](https://support.apple.com/102445)

#### Smartphone fehlt in der Liste oder USB-Debugging muss erlaubt werden

1. Entsperren Sie das Smartphone und prüfen Sie, ob USB-Debugging aktiv ist. Bestätigen Sie „USB-Debugging zulassen“ mit „Zulassen“.
2. Fehlt das Smartphone weiterhin, stecken Sie das Kabel neu ein. Versuchen Sie auch ein anderes Datenkabel oder einen anderen USB-Anschluss.


#### Windows erkennt das Smartphone weiterhin nicht oder Linux meldet fehlende USB-Berechtigung

1. Installieren Sie unter Windows den [USB-Treiber des Smartphone-Herstellers](https://developer.android.com/studio/run/oem-usb). Windows auf ARM benötigt einen ARM64-kompatiblen Treiber.
2. Fehlt unter Linux die USB-Berechtigung, folgen Sie der [Android-Anleitung zur Einrichtung von USB-Debugging](https://developer.android.com/studio/run/device#setting-up), um Ihrem aktuellen Benutzerkonto auf dem Computer USB-Zugriff zu gewähren.
3. Stecken Sie nach Treiberinstallation oder Berechtigungskonfiguration das Kabel erneut ein und öffnen Sie die Anwendung.


#### Geräteliste aktualisiert sich ständig oder das Smartphone verschwindet plötzlich

1. Schließen Sie andere Smartphone-Debugging-Werkzeuge auf dem Computer und öffnen Sie Open Wireless Debugging erneut. Bei weiteren Abbrüchen prüfen Sie diese Werkzeuge auf Updates.


<a id="samsung-older-adb-detection"></a>

#### Älteres ADB auf dem Computer erkennt Samsung-Smartphone nicht

1. Enthält das Debugging-Tool auf Ihrem Computer eine eigene ADB-Version, aktualisieren Sie zuerst das Tool und versuchen Sie es erneut. Haben Sie Googles Platform-Tools separat installiert, aktualisieren Sie diese auf Version 36.0.2 oder neuer.

- [Versionshinweise zu Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Aktivierung von drahtlosem Debugging fehlgeschlagen

#### Aktivierungsschaltfläche nicht anklickbar

1. Warten Sie bei „Enabling…“ zunächst auf den Abschluss. Bleibt die Schaltfläche deaktiviert, prüfen Sie, ob ein Smartphone mit „Ready“ markiert ist.


#### Fehler nach dem Aktivieren

1. Lesen Sie zuerst den Fehler neben dem Gerät. Bei fehlender Autorisierung tippen Sie auf dem Smartphone auf „Zulassen“. Bei Verbindungsabbruch stecken Sie das Kabel erneut ein.
2. Klicken Sie anschließend neben dem Gerät auf „Retry“ (Erneut versuchen). Ist die Aktivierung auf mehreren Smartphones fehlgeschlagen, klicken Sie auf „Retry failed devices“ (Fehlgeschlagene Geräte erneut versuchen), um es auf allen zusammen erneut zu versuchen.
3. Bei Smartphones ab Android 11 mit „Drahtloses Debugging“ können Sie auch [direkt auf dem Smartphone koppeln](local-connection.md).


<a id="connection-problems"></a>

### Keine Verbindung oder Abbrüche nach erfolgreicher Aktivierung

#### Computer meldet Erfolg, aber adb toolbox kann keine Verbindung herstellen

1. Prüfen Sie für das eigene Smartphone Adresse und Port anhand der [lokalen Verbindungsschritte](#connect-own-phone) und deaktivieren Sie „Pairing-Code“.
2. Prüfen Sie für ein anderes Smartphone dessen IP-Adresse und Port anhand der [Remote-Verbindungsschritte](#connect-another-phone). Beide Smartphones müssen im selben WLAN sein. Gastnetze können Verbindungen zwischen Geräten blockieren.


<a id="after-restart"></a>

#### Smartphone neu gestartet oder WLAN gewechselt

1. Nach einem Neustart müssen Sie das Smartphone normalerweise wieder per USB mit dem Computer verbinden und mit derselben Anwendung [drahtloses Debugging erneut aktivieren](#run-tool).
2. Haben Sie nur das WLAN gewechselt, verbinden Sie zuerst beide Smartphones mit demselben Netzwerk. Stellen Sie die Verbindung anschließend mit der neuen IP-Adresse des Zielsmartphones und dem bisherigen Port erneut her. Ist der feste Port noch aktiv, müssen Sie ihn nicht erneut über den Computer aktivieren.


<a id="device-debugging-restrictions"></a>

### Besondere Geräte

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook: „Android-Apps entwickeln“ nach Update nicht auffindbar

1. Prüfen Sie unter „Einstellungen → Über ChromeOS“, ob Systemupdates verfügbar sind. Suchen Sie anschließend in den Einstellungen der Linux-Entwicklungsumgebung nach „Android-Apps entwickeln“.


<a id="managed-chromebook-adb"></a>

#### ADB auf einem schulisch oder betrieblich verwalteten Chromebook nicht aktivierbar

1. Fragen Sie bei einem von Schule oder Unternehmen verwalteten Chromebook die Administration, ob ADB-Debugging aktiviert werden darf.

- [ChromeOS: ADB-Debugging-Einschränkungen](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Anderer Computer findet Chromebook nicht über USB

1. Prüfen Sie in der Unterstützungsliste, ob Ihr Chromebook-Modell USB-Debugging unterstützt und welcher Anschluss vorgesehen ist. Falls eine Netzwerkverbindung erforderlich ist, folgen Sie den ChromeOS-Schritten für Netzwerk-Debugging.

- [Chromium: Modelle und Anschlüsse für USB-Debugging](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS: Netzwerk-Debugging einrichten](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Der Computer kann sich mit Waydroid verbinden, das Smartphone aber nicht

1. Im Standardnetz von Waydroid kann das Smartphone die angezeigte IP-Adresse nicht direkt erreichen. Stellen Sie die Verbindung auf dem Linux-Computer, auf dem Waydroid läuft, nach der [offiziellen Waydroid-Anleitung](https://docs.waydro.id/faq/using-adb-with-waydroid) her.

- [Waydroid: Offizielle ADB-Verbindungsanleitung](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Wenn ein Debugging-Schalter fehlt oder die Codekopplung scheitert, suchen Sie Ihr Modell unter [Debugging-Einschränkungen nach Gerät](device-debugging-restrictions.md).
- Bei erfolgreicher Verbindung und fehlender Befehlsberechtigung siehe [Was tun bei Permission denied?](FAQ.md#faq-permission-denied).
