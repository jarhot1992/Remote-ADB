<a id="tutorial-local-connection"></a>

# Das eigene Smartphone verbinden

Auf Smartphones ab Android 11, die drahtloses Debugging unterstützen, können Sie direkt auf dem Gerät koppeln. Die Anleitung zeigt, wie Sie den Code in der Benachrichtigung eingeben, das Gerät verbinden und auswählen und die Verbindung nach einem Abbruch wiederherstellen.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Vorbereitung](#preparation-title)
- [Drahtloses Debugging aktivieren](#section-1)
- [Kopplungscode eingeben](#section-2)
- [Optional: Verbindungsport bei der Kopplung festlegen](#tcpip-on-pairing)
- [Optional: Port für ein verbundenes Gerät festlegen](#tcpip-connected-device)
- [Verbindung nach einem Neustart wiederherstellen](#tcpip-reconnect)
- [Verbindung überprüfen](#connection-check)

Mit Android 11 oder neuer und dem Schalter „Drahtloses Debugging“ können Sie direkt auf dem Smartphone koppeln und verbinden. Sobald es in adb toolbox unter „Geräte“ als „Verbunden“ erscheint, wählen Sie es aus und öffnen Sie Werkzeuge oder führen Sie Befehle aus.

Fehlt der Schalter oder möchten Sie einen Computer verwenden, folgen Sie der Anleitung [Drahtloses Debugging aktivieren](open-wireless-debugging.md). Für einen gleichbleibenden Verbindungsport lesen Sie unten die Einstellungen zum festen Port.

<a id="preparation-title"></a>

## Vorbereitung

- Das Smartphone benötigt Android 11 oder neuer und „Drahtloses Debugging“.
- Verbinden Sie das Smartphone zuerst mit dem WLAN.
- Erlauben Sie adb toolbox Benachrichtigungen. Der Kopplungscode wird über die Benachrichtigungsleiste eingegeben.

Die Einstellungen können je nach Systemversion abweichen. Verwenden Sie für IP-Adresse, Port und Kopplungscode immer die Angaben auf dem Zielgerät.

<a id="section-1"></a>

## Drahtloses Debugging aktivieren

1. Öffnen Sie die Smartphone-Einstellungen und „Über das Telefon“.

   ![Suchen Sie in den Einstellungen „Über das Telefon“.](../assets/tutorials/t1.webp)

   Suchen Sie in den Einstellungen „Über das Telefon“.

2. Suchen Sie die Build-Nummer (interne Versionsnummer) und tippen Sie wiederholt darauf, bis das System meldet, dass die Entwickleroptionen aktiviert sind.

   ![Tippen Sie wiederholt auf „Build number“, die Build-Nummer im Bild.](../assets/tutorials/t2.webp)

   Tippen Sie wiederholt auf „Build number“, die Build-Nummer im Bild.

3. Kehren Sie zu den Einstellungen zurück und öffnen Sie „System → Entwickleroptionen“. Bei manchen Smartphones liegt der Eintrag woanders; suchen Sie dann in den Einstellungen nach „Entwickleroptionen“.

   ![Öffnen Sie „Developer options“ (Entwickleroptionen).](../assets/tutorials/t3.webp)

   Öffnen Sie „Developer options“ (Entwickleroptionen).

4. Verlangt das Smartphone „USB-Debugging“ oder „ADB-Debugging im reinen Lademodus zulassen“, aktivieren Sie die angeforderte Option. Aktivieren Sie im nächsten Schritt „Drahtloses Debugging“.

   ![Der USB-Debugging-Schalter befindet sich im Abschnitt für Debugging-Einstellungen.](../assets/tutorials/t4.webp)

   Der USB-Debugging-Schalter befindet sich im Abschnitt für Debugging-Einstellungen.

5. Öffnen Sie „Drahtloses Debugging“ und aktivieren Sie den Schalter.

   ![Aktivieren Sie „Wireless debugging“ (Drahtloses Debugging).](../assets/tutorials/t5.webp)

   Aktivieren Sie „Wireless debugging“ (Drahtloses Debugging).


<a id="section-2"></a>

## Kopplungscode eingeben

1. Öffnen Sie in adb toolbox die Seite „Geräte“ und tippen Sie auf „Neues Gerät hinzufügen“.

2. Wählen Sie „Lokale Verbindung“ und „Shizuku“ und tippen Sie auf „Weiter“.

3. Tippen Sie auf der Einrichtungsseite auf „Verbinden“. „TCP/IP 5555 aktivieren (empfohlen)“ ist standardmäßig eingeschaltet. Nach erfolgreicher Kopplung und Verbindung versucht die App, den Port auf 5555 festzulegen.

4. Erscheint eine Abfrage zum lokalen Netzwerk, tippen Sie auf „Zugriff erlauben“ und erlauben Sie den Zugriff im Systemdialog. Nach Rückkehr zur App wird automatisch fortgefahren; Sie müssen nicht erneut auf „Verbinden“ tippen.

5. Fragt adb toolbox nach Benachrichtigungen, tippen Sie auf „OK“ und im Systemdialog auf „Zulassen“. Kehren Sie zur Einrichtungsseite zurück und tippen Sie erneut auf „Verbinden“.

6. Tippen Sie in den Kopplungshinweisen auf „OK“, um die Einstellungen für drahtloses Debugging zu öffnen.

7. Tippen Sie auf „Gerät mit Kopplungscode koppeln“ und lassen Sie den Dialog geöffnet.

   ![Die sechsstellige Zahl im Dialog ist der einzugebende Kopplungscode.](../assets/tutorials/t6.webp)

   Die sechsstellige Zahl im Dialog ist der einzugebende Kopplungscode.

8. Ziehen Sie die Benachrichtigungsleiste herunter und klappen Sie die Benachrichtigung „Drahtlose Kopplung“ von adb toolbox auf. Tippen Sie auf „Pairing-Code eingeben“, tragen Sie die sechs Ziffern ein und tippen Sie auf das Sendesymbol.

   Fehlt die Benachrichtigung, siehe [Kopplungscode vorhanden, aber keine Benachrichtigung](device-debugging-restrictions.md#pairing-notification-missing). Wenn die Kopplung direkt nach der Codeeingabe fehlschlägt, [rufen Sie zuerst einen neuen Kopplungscode ab](device-debugging-restrictions.md#pairing-code-fails).

   ![Geben Sie den Kopplungscode in der Benachrichtigung ein und tippen Sie auf das Sendesymbol.](../assets/tutorials/t7.webp)

   Geben Sie den Kopplungscode in der Benachrichtigung ein und tippen Sie auf das Sendesymbol.

9. Kehren Sie nach „Kopplung erfolgreich“ zu „Geräte“ in adb toolbox zurück und warten Sie, bis das Smartphone „Verbunden“ anzeigt.

   Wenn die Kopplung erfolgreich war, aber keine Verbindung besteht, folgen Sie dem Abschnitt [Verbindung überprüfen](#connection-check). Wählen Sie dort die Schritte für den Modus, der auf der Seite „Geräte“ angezeigt wird.

10. Tippen Sie auf das Zahnrad rechts neben dem Smartphone und auf „Dieses Gerät auswählen“. Nach „Gerät ausgewählt“ können Sie [die Verbindung mit einem Befehl prüfen](#connection-check).


<a id="tcpip-on-pairing"></a>

## Optional: Verbindungsport bei der Kopplung festlegen

1. Tippen Sie unter „Geräte“ auf „Neues Gerät hinzufügen“ und wählen Sie „Lokale Verbindung → Shizuku → Weiter“.

2. Prüfen Sie, ob „TCP/IP 5555 aktivieren (empfohlen)“ auf der Einrichtungsseite eingeschaltet ist. Die Option ist standardmäßig aktiviert.

3. Tippen Sie auf „Verbinden“ und folgen Sie den [Schritten zur Kopplung über die Benachrichtigung](#section-2). Nach erfolgreicher Verbindung versucht die App, zum Modus mit festem Port zu wechseln.


- Nach Festlegung auf 5555 können Sie denselben Port erneut verwenden. Nach einem Neustart muss er normalerweise erneut aktiviert werden. Die Option ist bei der Kopplung über Benachrichtigungen standardmäßig eingeschaltet.

<a id="tcpip-connected-device"></a>

## Optional: Port für ein verbundenes Gerät festlegen

1. Suchen Sie unter „Geräte“ das Zielgerät, tippen Sie rechts auf das Zahnrad und wählen Sie „Dieses Gerät auswählen“.

2. Öffnen Sie das Zahnradmenü erneut und tippen Sie auf „TCP/IP-Debugport aktivieren/zurücksetzen“.

3. Tragen Sie `5555` als Port ein und bestätigen Sie.

4. Warten Sie nach der Bestätigung auf die automatische Wiederverbindung.

5. Wenn „Verbunden“ erscheint, wählen Sie im Zahnradmenü rechts erneut „Dieses Gerät auswählen“.


<a id="tcpip-reconnect"></a>

## Verbindung nach einem Neustart wiederherstellen

1. War zuvor Port 5555 aktiv, muss er nach einem Neustart normalerweise erneut aktiviert werden. Unterstützt das Smartphone drahtloses Debugging, können Sie sich nach den [Schritten zur Kopplung über die Benachrichtigung](#section-2) erneut verbinden. Alternativ verbinden Sie es per USB-Datenkabel mit dem Computer und folgen den [Aktivierungsschritten am Computer](open-wireless-debugging.md#run-tool).

2. Schlägt der Wechsel zum festen Port fehl, deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“ in der Einrichtung und verbinden Sie sich über die [Benachrichtigungskopplung](#section-2). Lassen Sie danach WLAN und drahtloses Debugging aktiv und verwenden Sie den aktuell auf der Hauptseite angezeigten Verbindungsport.

   ![Unter „IP address & Port“ ist die Zahl rechts vom Doppelpunkt der Verbindungsport.](../assets/tutorials/t21.webp)

   Unter „IP address & Port“ ist die Zahl rechts vom Doppelpunkt der Verbindungsport.


<a id="connection-check"></a>

## Verbindung überprüfen

1. Öffnen Sie „Terminal“ und tippen Sie unter „Geräteliste“ auf die Terminalkarte mit dem Namen dieses Geräts. Ist bereits ein Terminal dafür geöffnet, wechseln Sie zu dessen Tab. Geben Sie `pwd` ein und senden Sie den Befehl. Ein angezeigter Ordnerpfad, auch nur `/`, bestätigt, dass das Terminal dieses Geräts reagiert.
2. Liefert der Befehl kein Ergebnis, siehe [Verbunden, aber Befehle funktionieren nicht](FAQ.md#faq-command-not-working).

### Wenn die Verbindung fehlschlägt

#### Wenn auf der Geräteseite „Kopplungsmodus“ steht

1. Lassen Sie WLAN und drahtloses Debugging aktiviert und notieren Sie IP-Adresse und Verbindungsport auf der Hauptseite „Drahtloses Debugging“ Ihres Smartphones.
2. Wählen Sie in adb toolbox „Neues Gerät hinzufügen → Lokale Verbindung → Universelle Methode → Weiter“.
3. Lassen Sie „Pairing-Code“ aktiviert und deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“. Die bestehende Kopplungsautorisierung wird verwendet; eine erneute Codeeingabe ist nicht nötig.
4. Tragen Sie die notierte IP-Adresse und den Verbindungsport ein und tippen Sie auf „Verbinden“, ohne erneut auf „Koppeln“ zu tippen.
5. Bei fehlender Autorisierung lesen Sie zuerst [ADB-Gerät nicht autorisiert](FAQ.md#faq-unauthorized-device) und [geben Sie dann den Kopplungscode erneut ein](#section-2).

#### Wenn „TCP/IP drahtloser Modus“ mit Port 5555 angezeigt wird

1. Tippen Sie in adb toolbox unter „Geräte“ auf „Neues Gerät hinzufügen“ und wählen Sie „Lokale Verbindung → Universelle Methode → Weiter“.
2. Deaktivieren Sie „Pairing-Code“.
3. Tragen Sie als IP-Adresse `127.0.0.1` und als Verbindungsport `5555` ein.
4. Tippen Sie auf „Verbinden“.

#### Wechsel zu TCP/IP 5555 fehlgeschlagen

1. Kehren Sie zur Shizuku-Einrichtung zurück und deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“.
2. Lassen Sie WLAN und drahtloses Debugging aktiviert und stellen Sie die Verbindung wie unter [Kopplungscode eingeben](#section-2) beschrieben erneut her.

#### Automatische Wiederverbindung nach Festlegung des Ports fehlgeschlagen

1. Tippen Sie auf „Neues Gerät hinzufügen“. Wählen Sie für das eigene Smartphone „Lokale Verbindung“, für andere Geräte „Remote-Verbindung“.
2. Wählen Sie „Universelle Methode“, tippen Sie auf „Weiter“ und deaktivieren Sie „Pairing-Code“.
3. Geben Sie für das eigene Smartphone `127.0.0.1` ein. Für andere Geräte verwenden Sie deren in den WLAN-Einstellungen angezeigte IP-Adresse.
4. Geben Sie als Verbindungsport `5555` ein und tippen Sie auf „Verbinden“.
