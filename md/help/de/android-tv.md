<a id="tutorial-android-tv"></a>

# Android TV verbinden

Aktivieren Sie Debugging auf einem Android TV oder einer TV-Box mit ADB-Netzwerkunterstützung. Geben Sie auf dem Smartphone den Kopplungscode des Fernsehers oder dessen Adresse und Port ein. Nach der Verbindung können Sie den Fernseher vom Smartphone aus steuern.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Vorbereitung](#preparation-title)
- [Debugging auf dem Fernseher aktivieren](#section-1)
- [Wenn der Fernseher einen Kopplungscode anbietet](#section-2)
- [Wenn der Fernseher nur IP-Adresse und Port anbietet](#section-3)
- [Verbindung überprüfen](#connection-check)

Diese Anleitung gilt für Android TV und TV-Boxen mit ADB-Netzwerk-Debugging. Bietet der Fernseher einen Kopplungscode, koppeln Sie zuerst über das Smartphone. Unterstützt der Hersteller direkte Verbindungen, tragen Sie die TV-Adresse und den Port in adb toolbox ein. Sobald Sie den Fernseher verbunden und ausgewählt haben, können Sie „TV-Fernbedienung“ öffnen und ausprobieren, ob sich damit die Markierung auf dem Fernseher bewegen lässt.

<a id="preparation-title"></a>

## Vorbereitung

- Verbinden Sie Smartphone und Fernseher mit demselben WLAN und halten Sie die Fernbedienung bereit.
- Die Standardmethode zur Kopplung von Android TV über einen sechsstelligen Code erfordert Android 13 oder neuer. Bietet der Fernseher „Gerät mit Kopplungscode koppeln“, folgen Sie der [TV-Kopplungsanleitung](#section-2). Siehe [Android-Hinweise zu drahtlosem Debugging](https://developer.android.com/tools/adb#wireless).
- Ist Netzwerk-Debugging bereits aktiv und reichen IP-Adresse und Port aus, folgen Sie den [Schritten zum Eingeben von Adresse und Port](#section-3).
- Bietet der Fernseher nur „USB-Debugging“, prüfen Sie zuerst anhand der Herstellerangaben, ob dieses Modell Netzwerkverbindungen unterstützt.
- Nach dem Verbinden können Sie [die TV-Verbindung im Terminal prüfen](#connection-check).
- Zeigt ein TCL-Fernseher nach einem Neustart Adresse und Port als nicht verfügbar an, siehe [TCL-Fernseher erneut verbinden](#tcl-google-tv-debug-port-unavailable).
- Fire TV zeigt 5555 an, stellt aber keine Verbindung her? [Prüfen Sie zuerst, ob Fire OS oder Vega OS installiert ist](#fire-tv-vega-os).

Die Einstellungen können je nach Systemversion abweichen. Verwenden Sie für IP-Adresse, Port und Kopplungscode immer die Angaben auf dem Zielgerät.

<a id="section-1"></a>

## Debugging auf dem Fernseher aktivieren

1. Öffnen Sie mit der Fernbedienung die TV-Einstellungen, dann „Geräteeinstellungen“ (Device Preferences) und „Info“ (About).

   ![Öffnen Sie über „About“ (Info) die Versionsinformationen.](../assets/tutorials/t101.webp)

   Öffnen Sie über „About“ (Info) die Versionsinformationen.

2. Wählen Sie die Build-Nummer und drücken Sie wiederholt die Bestätigungstaste, bis die Entwickleroptionen aktiviert sind.

   ![Wählen Sie „Android TV OS build“ und drücken Sie wiederholt die Bestätigungstaste der Fernbedienung.](../assets/tutorials/t102.webp)

   Wählen Sie „Android TV OS build“ und drücken Sie wiederholt die Bestätigungstaste der Fernbedienung.

3. Kehren Sie zu den Geräteeinstellungen zurück und öffnen Sie „Entwickleroptionen“.

   ![Öffnen Sie „Developer options“ (Entwickleroptionen).](../assets/tutorials/t103.webp)

   Öffnen Sie „Developer options“ (Entwickleroptionen).

4. Aktivieren Sie USB-Debugging oder die vom Fernseher angebotene ADB-Debugging-Option.

   ![Suchen Sie den Schalter für USB-Debugging oder ADB-Debugging in den Entwickleroptionen.](../assets/tutorials/t104.webp)

   Suchen Sie den Schalter für USB-Debugging oder ADB-Debugging in den Entwickleroptionen.

5. Falls „Drahtloses Debugging“ vorhanden ist, öffnen und aktivieren Sie es.

   ![Wählen Sie „Enabled“, um drahtloses Debugging einzuschalten.](../assets/tutorials/t105.webp)

   Wählen Sie „Enabled“, um drahtloses Debugging einzuschalten.


<a id="sony-bravia-developer-options"></a>

### Sony BRAVIA: Keine Entwickleroptionen nach siebenmaligem Drücken auf die Build-Nummer

Gilt für professionelle Sony-BRAVIA-Displays der Serien BZ40P, BZ35P und BZ30P.

1. Drücken Sie auf der Fernbedienung „Optionen“, öffnen Sie „Einstellungen → Info“ und wählen Sie „Android TV OS Build“.
2. Drücken Sie die Bestätigungstaste zehnmal und aktivieren Sie dann unter „Einstellungen → System → Entwickleroptionen“ drahtloses Debugging.

- [Handbuch für professionelle Sony-BRAVIA-Displays](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### SHIELD TV: USB-Debugging aktiv, aber der Computer findet kein Gerät

Hat Ihr SHIELD TV zwei USB-A-Anschlüsse und keinen Micro-USB-Debugging-Anschluss, verbinden Sie es wie folgt mit dem Computer.

1. Stellen Sie sicher, dass „Entwickleroptionen → USB-Debugging“ eingeschaltet ist. Verwenden Sie für die Verbindung zum Computer laut Herstellerhandbuch den USB-Anschluss, der am weitesten vom HDMI-Anschluss entfernt ist.
2. Stellen Sie nach dem Debugging den Standard-USB-Modus wieder her, bevor Sie dort USB-Sticks, Tastaturen oder andere Peripheriegeräte verwenden.

- [NVIDIA SHIELD TV: MTP- und ADB-Anschlüsse](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL-Fernseher zeigt IP-Adresse und Port, aber keine Option für einen Kopplungscode

Dieses Problem kann TCL 85Q9M Pro und 75Q9L Pro mit TV-Version V8-0015T11-LF1V487 betreffen.

1. Prüfen Sie Modell und Firmware unter „Einstellungen → Info“ am Fernseher.
2. Werden nach dem Aktivieren von ADB nur die IP-Adresse und der Port angezeigt und fehlt „Gerät mit Kopplungscode koppeln“, nennen Sie dem TCL-Support Ihr TV-Modell und die Version. Fragen Sie, wie die Verbindung bei diesem Fernseher autorisiert wird.


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30: Keine Entwickleroptionen nach siebenmaligem Drücken

Wenn Ihr Insignia F30 Fire OS verwendet und noch kein Amazon-Konto angemeldet ist, melden Sie sich zuerst an und suchen Sie danach die Entwickleroptionen.

1. Melden Sie sich auf dem Fernseher bei Ihrem Amazon-Konto an.
2. Öffnen Sie „Einstellungen → Mein Fire TV → Info“ und wählen Sie den Namen des Fernsehers aus. Drücken Sie siebenmal die Bestätigungstaste der Fernbedienung. Kehren Sie dann eine Ebene zurück und prüfen Sie, ob „Entwickleroptionen“ angezeigt wird.

- [Home Assistant: Insignia F30 vorbereiten](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Amazon: ADB-Debugging auf Fire TV aktivieren](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV: Entwickleroptionen vorhanden, aber keine ADB-Verbindung

Gilt für Fire-TV-Geräte mit Vega OS, etwa Fire TV Stick 4K Select (2025).

1. Prüfen Sie das System unter „Einstellungen → Mein Fire TV → Info“ oder suchen Sie das Modell in Amazons Gerätetabelle.
2. Verwenden Sie bei Vega OS Amazons VDA-Debugging-Anleitung. Auch bei angezeigtem Port 5555 können Sie diese ADB-Schritte nicht verwenden.

- [Amazon: Fire-TV-Modelle und Betriebssysteme](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Amazon: Debugging mit Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Fire-TV-Smart-TV: USB-Anschluss vorhanden, aber kein ADB-Gerät am Computer

Bei Fernsehern mit integriertem Fire OS sieht Amazon eine ADB-Verbindung über WLAN vor.

1. Aktivieren Sie am Fernseher unter „Entwickleroptionen“ die Option „ADB-Debugging“.
2. Verbinden Sie Fernseher und das Gerät mit adb toolbox mit demselben vertrauenswürdigen WLAN und folgen Sie den [Schritten zum Eingeben von Adresse und Port](#section-3).

- [Amazon: Debugging für Fire-TV-Smart-TVs](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Fire TV: USB-Stick oder Tastatur funktioniert nach Aktivierung von USB-Debugging nicht

Auf dem Fire-TV-Gerät läuft Fire OS und der separate Schalter „USB-Debugging“ ist eingeschaltet.

1. Deaktivieren Sie nach dem USB-Debugging in den Entwickleroptionen von Fire TV „USB-Debugging“.
2. Schließen Sie USB-Stick oder Tastatur erneut an und prüfen Sie die Funktion.

- [Amazon: USB-Debugging auf Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Wenn der Fernseher einen Kopplungscode anbietet

1. Notieren Sie auf der TV-Hauptseite für drahtloses Debugging IP-Adresse und Verbindungsport.

   ![Tragen Sie die IP-Adresse der Hauptseite ins Adressfeld und den Port unter „Verbindungsport“ ein.](../assets/tutorials/t106.webp)

   Tragen Sie die IP-Adresse der Hauptseite ins Adressfeld und den Port unter „Verbindungsport“ ein.

2. Öffnen Sie am Fernseher den Kopplungsdialog, notieren Sie Kopplungsport und Code und lassen Sie den Dialog geöffnet.

3. Öffnen Sie adb toolbox auf dem Smartphone, wechseln Sie zu „Geräte“ und tippen Sie auf „Neues Gerät hinzufügen → Remote-Verbindung → Universelle Methode → Weiter“.

4. Aktivieren Sie „Pairing-Code“ und deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“.

5. Tragen Sie auf dem Smartphone die TV-IP-Adresse und den „Verbindungsport“ von der TV-Hauptseite „Drahtloses Debugging“ sowie den „Pairing-Port“ und sechsstelligen „Pairing-Code“ aus dem TV-Kopplungsfenster ein.

   ![Tragen Sie den Port aus dem Dialog unter „Pairing-Port“ und die sechs Ziffern unter „Pairing-Code“ ein.](../assets/tutorials/t107.webp)

   Tragen Sie den Port aus dem Dialog unter „Pairing-Port“ und die sechs Ziffern unter „Pairing-Code“ ein.

6. Tippen Sie auf dem Smartphone auf „Koppeln“ und warten Sie auf „Gerät gekoppelt. Sie können jetzt eine Verbindung herstellen.“

7. Tippen Sie auf „Verbinden“. Bei erfolgreicher Kopplung ohne Verbindung prüfen Sie IP-Adresse und Verbindungsport erneut auf der TV-Hauptseite „Drahtloses Debugging“. Hat der Fernseher das WLAN gewechselt, verbinden Sie auch das Smartphone mit diesem Netz.


### Chromecast: Drahtlose Kopplung bleibt bei Ethernet-Verbindung hängen

Wenn ein Chromecast with Google TV unter Android 14 per Netzwerkkabel verbunden ist und die Kopplung nicht abgeschlossen wird, versuchen Sie stattdessen eine WLAN-Verbindung.

1. Trennen Sie zuerst das Netzwerkkabel und verbinden Sie Chromecast und Smartphone mit demselben vertrauenswürdigen WLAN.
2. Öffnen Sie auf Chromecast „Drahtloses Debugging“ erneut und rufen Sie einen neuen Kopplungscode ab.


<a id="section-3"></a>

## Wenn der Fernseher nur IP-Adresse und Port anbietet

1. Prüfen Sie, ob Netzwerk-Debugging am Fernseher aktiv ist. Fehlt der Schalter, fragen Sie zuerst den Hersteller nach der Unterstützung für dieses Modell.

2. Suchen Sie IP-Adresse und Port in den TV-Einstellungen oder Herstellerangaben. Häufig wird 5555 verwendet; maßgeblich ist der tatsächliche TV-Port.

3. Wählen Sie in adb toolbox auf dem Smartphone „Neues Gerät hinzufügen → Remote-Verbindung → Universelle Methode“ und tippen Sie auf „Weiter“.

4. Deaktivieren Sie „Pairing-Code“.

5. Geben Sie IP-Adresse und Verbindungsport des Fernsehers ein.

   ![Geben Sie die tatsächliche IP-Adresse und den Port des Fernsehers ein.](../assets/tutorials/t20.webp)

   Geben Sie die tatsächliche IP-Adresse und den Port des Fernsehers ein.

6. Tippen Sie auf „Verbinden“.

7. Bestätigen Sie eine Debugging-Autorisierungsabfrage am Fernseher mit der Fernbedienung.


<a id="philips-tpm191e-network-adb"></a>

### Philips: Keine Option für einen Kopplungscode und bei erster Verbindung nicht autorisiert

Bei Ethernet-Verbindung kann die erste Verbindung auf diesen Philips-Modellen als nicht autorisiert erscheinen: 55OLED705/12, 43PUS7304/12 und 55PUS7334/12 mit Android TV 12 (STT2.230526.001, 4215).

1. Aktivieren Sie am Fernseher „Entwickleroptionen → USB-Debugging“ und lesen Sie die TV-IP-Adresse in den Netzwerkeinstellungen ab.
2. Verbinden Sie das Smartphone mit dem Heimnetz des Fernsehers. Stellen Sie dann mit der IP-Adresse des Fernsehers und Port 5555 eine Verbindung her. Wenn am Fernseher „USB-Debugging zulassen“ erscheint, bestätigen Sie die Abfrage mit der Fernbedienung und verbinden Sie sich erneut.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant steuert TCL, aber adb toolbox stellt keine Verbindung her

Wenn Ihr TCL 55C61B (Google TV 12, Firmware V8-0008T01-LF1V548.002110) über Home Assistants „Android Debug Bridge“ gesteuert wird, pausieren Sie diese Verbindung und versuchen Sie es erneut.

1. Pausieren Sie in Home Assistant die Integration „Android Debug Bridge“ für diesen Fernseher.
2. Kehren Sie zu adb toolbox zurück und verbinden Sie den Fernseher erneut.

- [Home Assistant: ADB-Verbindungsprobleme beheben](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### USB-Netzwerkadapter der TV-Box trennt sich nach Aktivierung von USB-Debugging

Wenn Ihre Xiaomi TV Box S der 3. Generation (MiTV-AFMU0, Google TV 14) mit USB-Netzwerkadapter bei Aktivierung von „USB-Debugging“ die Verbindung verliert, wechseln Sie zunächst zu WLAN.

1. Wenn Sie weiter debuggen möchten, verbinden Sie die TV-Box zuerst mit einem vertrauenswürdigen WLAN. Stellen Sie anschließend mit der aktuellen IP-Adresse aus den Netzwerkeinstellungen die Verbindung her.
2. Deaktivieren Sie nach dem Debugging „USB-Debugging“ und prüfen Sie, ob der USB-Netzwerkadapter wieder verbunden ist.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Xiaomi- oder REDMI-Fernseher lässt sich nach dem Neustart nicht mehr verbinden

Prüfen Sie bei Xiaomi oder REDMI MiTV-ASTP0 (mulan, Android 9), ob „ADB-Debugging“ nach dem Neustart deaktiviert wurde.

1. Öffnen Sie die Entwickleroptionen des Fernsehers und aktivieren Sie ADB-Debugging erneut.
2. Prüfen Sie in den Netzwerkeinstellungen die aktuelle IP-Adresse des Fernsehers und stellen Sie in adb toolbox die Verbindung erneut her.


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30: ADB trennt sich bei ausgeschaltetem Bildschirm

Gilt für Insignia F30 mit Fire OS. Die folgenden Einstellungen setzen voraus, dass „Sprachbefehle bei ausgeschaltetem Bildschirm“ verfügbar ist.

1. Wecken Sie den Fernseher mit der Fernbedienung auf und verbinden Sie ihn erneut in adb toolbox.
2. Soll die Verbindung bei ausgeschaltetem Bildschirm bestehen bleiben, öffnen Sie „Einstellungen → Anzeige und Töne → Energiesteuerung“ und aktivieren Sie „Sprachbefehle bei ausgeschaltetem Bildschirm“.
3. Prüfen Sie die Verbindung erneut bei ausgeschaltetem Bildschirm. Diese Einstellung erhöht den Standby-Stromverbrauch.

- [Home Assistant: Verbindungsabbrüche bei Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Amazon: Energiesparmodus bei Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### Kopplung nach Neustart möglich, aber „IP-Adresse und Port“ nicht verfügbar

Dieses Problem kann TCL 65Q7D Pro (V8-T653T01-LF1V641) und TCL 65T8C (V8-T653T01-LF1V643) mit Google TV (Android 14, UTT2.250416.001 AU02) betreffen.

1. Warten Sie am Fernseher auf die WLAN-Verbindung und schalten Sie „Drahtloses Debugging“ aus und wieder ein.
2. Zeigt 65T8C weiterhin „nicht verfügbar“ und läuft kein Update, fahren Sie den Fernseher regulär herunter, trennen Sie ihn vom Strom und starten Sie ihn neu.
3. Sobald „IP-Adresse und Port“ Werte anzeigt, stellen Sie in adb toolbox die Verbindung mit der neuen Adresse und dem neuen Verbindungsport her.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### Projektor: Debugging aktiv, aber Netzwerkverbindung wird abgelehnt

Wenn Sie auf Aurzen BOOM air (Google TV, Android 11, Build RTMA.250416.043) ADB zuvor per Befehl deaktiviert haben, die Einstellungen aber weiterhin aktives „USB-Debugging“ anzeigen, können Sie versuchen, den Schalter erneut einzuschalten.

1. Schalten Sie unter den Entwickleroptionen des Projektors „USB-Debugging“ aus und wieder ein und starten Sie den Projektor neu.
2. Verbinden Sie Smartphone und Projektor mit demselben vertrauenswürdigen WLAN und folgen Sie den [Schritten zum Eingeben von Adresse und Port](#section-3). Bei dieser Version können Sie Port 5555 versuchen.

- [Offizielle Hilfe zu BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Verbindung überprüfen

1. Prüfen Sie in adb toolbox unter „Geräte“, ob der Fernseher „Verbunden“ anzeigt.
2. Tippen Sie rechts neben dem Fernseher auf das Zahnrad, wählen Sie „Dieses Gerät auswählen“ und warten Sie auf „Gerät ausgewählt“.
3. Öffnen Sie „Terminal“ und tippen Sie unter „Geräteliste“ auf die Terminalkarte mit dem Namen dieses Geräts. Ist bereits ein Terminal dafür geöffnet, wechseln Sie zu dessen Tab. Geben Sie `pwd` ein und senden Sie den Befehl. Ein angezeigter Ordnerpfad, auch nur `/`, bestätigt, dass das Terminal dieses Geräts reagiert.
4. Liefert der Befehl kein Ergebnis, siehe [Verbunden, aber Befehle funktionieren nicht](FAQ.md#faq-command-not-working).
5. Öffnen Sie „TV-Fernbedienung“ und drücken Sie eine Richtungstaste. Prüfen Sie, ob sich die Auswahl im TV-Menü bewegt.
