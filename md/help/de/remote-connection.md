<a id="tutorial-remote-connection"></a>

# Ein anderes Smartphone oder Tablet verbinden

Verbinden Sie ein anderes Android-Smartphone oder Tablet per WLAN mit adb toolbox. Lesen Sie beim ersten Mal Code und Ports am Zielgerät ab. Ist die bisherige Kopplung noch gültig, können Sie sich direkt erneut verbinden.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Vorbereitung](#preparation-title)
- [Ab Android 11: Drahtloses Debugging aktivieren](#section-1)
- [Kopplungsdaten eingeben und verbinden](#section-2)
  - [Bereits gekoppelt: nur erneut verbinden](#already-paired)
- [Drahtloses Debugging über einen Computer aktivieren (ab Android 5.0)](#section-3)
- [Verbindung überprüfen](#connection-check)

Aktivieren Sie zuerst Debugging auf dem anderen Android-Smartphone oder Tablet. Stellen Sie anschließend über WLAN mit adb toolbox auf Ihrem eigenen Smartphone eine Verbindung zu diesem Gerät her. Sobald das andere Gerät als „Verbunden“ angezeigt wird, tippen Sie daneben auf das Zahnrad und dann auf „Dieses Gerät auswählen“.

Bietet das Zielgerät den Schalter „Drahtloses Debugging“, können Sie [per Kopplungscode eine Verbindung herstellen](#section-1). Fehlt der Schalter oder möchten Sie die Einrichtung am Computer vornehmen, folgen Sie der Anleitung [Drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Vorbereitung

- Verbinden Sie beide Geräte mit demselben WLAN. Gastnetze können Verbindungen zwischen Geräten verhindern.
- Prüfen Sie auf dem anderen Smartphone oder Tablet unter „Einstellungen → Über das Telefon / Über das Tablet“ die Systemversion und ob „Drahtloses Debugging“ vorhanden ist.

Die Einstellungen können je nach Systemversion abweichen. Verwenden Sie für IP-Adresse, Port und Kopplungscode immer die Angaben auf dem Zielgerät.

<a id="section-1"></a>

## Ab Android 11: Drahtloses Debugging aktivieren

1. Öffnen Sie auf dem anderen Smartphone oder Tablet die Einstellungen und „Über das Telefon“ beziehungsweise „Über das Tablet“.

   ![Öffnen Sie auf dem Zielsmartphone „Über das Telefon“.](../assets/tutorials/t1.webp)

   Öffnen Sie auf dem Zielsmartphone „Über das Telefon“.

2. Tippen Sie wiederholt auf die Build-Nummer, bis die Entwickleroptionen aktiviert sind.

   ![Tippen Sie wiederholt auf die Build-Nummer.](../assets/tutorials/t2.webp)

   Tippen Sie wiederholt auf die Build-Nummer.

3. Kehren Sie zu den Einstellungen zurück und öffnen Sie „Entwickleroptionen“. Suchen Sie bei Bedarf in den Einstellungen danach.

   ![Öffnen Sie „Developer options“ (Entwickleroptionen).](../assets/tutorials/t3.webp)

   Öffnen Sie „Developer options“ (Entwickleroptionen).

4. Öffnen Sie „Drahtloses Debugging“. Verlangt das Smartphone zusätzlich USB-Debugging, aktivieren Sie auch diesen Schalter.

   ![USB-Debugging und drahtloses Debugging befinden sich in den Entwickleroptionen.](../assets/tutorials/t4.webp)

   USB-Debugging und drahtloses Debugging befinden sich in den Entwickleroptionen.

5. Aktivieren Sie drahtloses Debugging und notieren Sie IP-Adresse und Verbindungsport auf der Hauptseite.

   ![Unter „IP address & Port“ stehen die IP-Adresse und der Verbindungsport. Übernehmen Sie diese Angaben in die Verbindungsfelder.](../assets/tutorials/t5.webp)

   Unter „IP address & Port“ stehen die IP-Adresse und der Verbindungsport. Übernehmen Sie diese Angaben in die Verbindungsfelder.


<a id="section-2"></a>

## Kopplungsdaten eingeben und verbinden


### Erste Kopplung oder bisherige Kopplung nicht mehr gültig

1. Tippen Sie auf dem anderen Smartphone oder Tablet auf „Gerät mit Kopplungscode koppeln“. Notieren Sie Kopplungsport und Code und lassen Sie den Dialog geöffnet.

2. Öffnen Sie adb toolbox auf Ihrem Smartphone, wechseln Sie zu „Geräte“ und tippen Sie auf „Neues Gerät hinzufügen“.

3. Wählen Sie „Remote-Verbindung“ und „Universelle Methode“ und tippen Sie auf „Weiter“.

4. Aktivieren Sie „Pairing-Code“ und deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“. Verwenden Sie den zuvor notierten Verbindungsport.

5. Geben Sie auf Ihrem Smartphone IP-Adresse, Verbindungsport, Kopplungsport und sechsstelligen Code ein. Die ersten beiden Angaben stehen auf der Hauptseite „Drahtloses Debugging“ des anderen Geräts, die letzten beiden im Kopplungsfenster. Lassen Sie das Kopplungsfenster geöffnet, bis Sie alle Angaben eingetragen haben.

   ![Der Verbindungsport steht auf der Hauptseite für drahtloses Debugging, der Kopplungsport im Codefenster.](../assets/tutorials/t9.webp)

   Der Verbindungsport steht auf der Hauptseite für drahtloses Debugging, der Kopplungsport im Codefenster.

6. Tippen Sie auf Ihrem Smartphone auf „Koppeln“. Nach „Gerät gekoppelt. Sie können jetzt eine Verbindung herstellen.“ tippen Sie auf derselben Seite auf „Verbinden“.

   Schlägt die Kopplung fehl, [öffnen Sie zuerst das Kopplungsfenster erneut, um einen neuen Kopplungscode abzurufen](device-debugging-restrictions.md#pairing-code-fails).

7. Kehren Sie zu „Geräte“ zurück und prüfen Sie, ob das andere Gerät als „Verbunden“ erscheint. Wird nur eine Kopplung angezeigt, siehe [Gekoppelt, aber keine Verbindung](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Bereits gekoppelt: nur erneut verbinden

1. Lesen Sie auf der Hauptseite „Drahtloses Debugging“ des anderen Smartphones oder Tablets die aktuelle IP-Adresse und den Verbindungsport ab.

2. Wählen Sie in adb toolbox „Neues Gerät hinzufügen → Remote-Verbindung → Universelle Methode → Weiter“.

3. Lassen Sie „Pairing-Code“ aktiviert und deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“. Geben Sie IP-Adresse und Verbindungsport ein; der Code ist nicht erneut erforderlich.

4. Tippen Sie auf „Verbinden“. Bei fehlender Autorisierung siehe zuerst [ADB-Gerät nicht autorisiert](FAQ.md#faq-unauthorized-device) und koppeln Sie danach erneut.


- Stellen Sie nach einem WLAN-Wechsel oder einem Neustart des Zielgeräts die Verbindung mit der [aktuell angezeigten Adresse und dem aktuellen Port](device-debugging-restrictions.md#adb-reconnect-after-network) erneut her.
- Bei fehlender Autorisierung siehe [Nicht autorisiertes Gerät](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Drahtloses Debugging über einen Computer aktivieren (ab Android 5.0)

1. Die Methode über den Computer können Sie auch für ADB-fähige Smartphones ab Android 11 verwenden. Halten Sie ein USB-Datenkabel bereit und folgen Sie der Anleitung [Drahtloses Debugging aktivieren](open-wireless-debugging.md). Laden Sie die Computeranwendung herunter, erlauben Sie die Debugging-Verbindung auf dem Smartphone und aktivieren Sie drahtloses Debugging. Kehren Sie danach zu adb toolbox zurück und verbinden Sie das Smartphone. Sie müssen weder ADB zusätzlich installieren noch Befehle eingeben.


[Anleitungen](open-wireless-debugging.md)


<a id="connection-check"></a>

## Verbindung überprüfen

1. Suchen Sie auf der Seite „Geräte“ in adb toolbox das gerade verbundene Smartphone oder Tablet.
2. Tippen Sie rechts neben dem Gerätenamen auf das Zahnrad und auf „Dieses Gerät auswählen“. Öffnen Sie Werkzeuge erst nach „Gerät ausgewählt“.
3. Öffnen Sie „Terminal“ und tippen Sie unter „Geräteliste“ auf die Terminalkarte mit dem Namen dieses Geräts. Ist bereits ein Terminal dafür geöffnet, wechseln Sie zu dessen Tab. Geben Sie `pwd` ein und senden Sie den Befehl. Ein angezeigter Ordnerpfad, auch nur `/`, bestätigt, dass das Terminal dieses Geräts reagiert.
4. Liefert der Befehl kein Ergebnis, siehe [Verbunden, aber Befehle funktionieren nicht](FAQ.md#faq-command-not-working).
5. Videos auf dem anderen Gerät können Sie [in den Gerätedateien finden und direkt im Browser abspielen](FAQ.md#faq-photos-and-videos), ohne vorherigen Download.

### Wenn die Verbindung fehlschlägt

#### Keine Verbindung nach erneuter Aktivierung von drahtlosem Debugging

1. Prüfen Sie den Verbindungsport auf der Hauptseite erneut. Er kann sich geändert haben.
2. Tragen Sie den aktuellen Verbindungsport in adb toolbox ein und tippen Sie auf „Verbinden“. Ist die Kopplungsautorisierung noch gültig, müssen Sie nicht erneut koppeln.

#### Die über den Computer aktivierte drahtlose Verbindung funktioniert nach einem Neustart nicht mehr

1. Verbinden Sie das Smartphone erneut per USB-Datenkabel mit dem Computer.
2. Öffnen Sie [Open Wireless Debugging](open-wireless-debugging.md#run-tool) erneut auf dem Computer. Erlauben Sie Debugging auf dem Smartphone, wählen Sie es auf dem Computer aus und klicken Sie auf „Enable wireless debugging“.
