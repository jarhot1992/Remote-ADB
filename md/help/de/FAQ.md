<a id="faq"></a>

# Häufige Fragen

[README](../../../README.md) · [Hilfe-Center](README.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Fragen nach Thema

- [Verbindung und Kopplung](#faq-group-connection-and-pairing)
- [Verbindungsprobleme](#faq-group-connection-troubleshooting)
- [Probleme mit App und Werkzeugen](#faq-group-app-and-tool-troubleshooting)
- [Befehle und Berechtigungen](#faq-group-commands-and-permissions)
- [Datenwiederherstellung](#faq-group-data-recovery)
- [Funktionen und Anleitungen](#faq-group-features-and-learning)
- [Datenschutz und Sicherheit](#faq-group-privacy-and-security)

[Debugging-Einschränkungen nach Gerät](device-debugging-restrictions.md)

Finden Sie anhand Ihres Android-Modells oder der angezeigten Meldung die passenden Schritte zur Fehlerbehebung: bei fehlendem USB- oder drahtlosem Debugging, ausbleibender Verbindung trotz erfolgreicher Kopplung, Verbindungsabbrüchen und fehlenden Berechtigungen.

<a id="faq-group-connection-and-pairing"></a>

## Verbindung und Kopplung

<a id="faq-connection-methods"></a>

### Welches Gerät möchten Sie verbinden?

Öffnen Sie in adb toolbox „Geräte → Neues Gerät hinzufügen“. Wählen Sie „Lokale Verbindung“, um das Smartphone zu verbinden, auf dem adb toolbox läuft. Für ein anderes Gerät wählen Sie „Remote-Verbindung“. Wenn Sie drahtloses Debugging über einen Computer aktivieren möchten, benötigen Sie einen Computer und ein USB-Kabel zur Dateiübertragung.

#### Das eigene Smartphone verbinden · Lokale Verbindung

Öffnen Sie adb toolbox und wählen Sie unter „Neues Gerät hinzufügen“ die Option „Lokale Verbindung“.

[Das eigene Smartphone verbinden](local-connection.md#section-1)

##### Shizuku · Empfohlen

Für Smartphones ab Android 11 mit Unterstützung für drahtloses Debugging. Öffnen Sie das Kopplungsfenster, ziehen Sie die Benachrichtigungsleiste herunter und geben Sie den Kopplungscode ein. Ein Computer ist nicht erforderlich.

[Video zur drahtlosen Kopplung des eigenen Smartphones](https://youtube.com/shorts/5k7PbHxuu_8)

##### Universelle Methode

Geben Sie die Adresse und den Port dieses Smartphones ein. Nutzen Sie beim manuellen Koppeln den geteilten Bildschirm, damit das Fenster mit dem Kopplungscode geöffnet bleibt.

[Video zur lokalen Verbindung mit der universellen Methode](https://youtube.com/shorts/ePioznkFEVg)

##### Terminal-Methode

Geben Sie im Terminal von adb toolbox ADB-Befehle ein, um eine Verbindung zu diesem Smartphone herzustellen.

[Video zur lokalen Verbindung über das Terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Ein anderes Gerät verbinden · Remote-Verbindung

Verbinden Sie beide Geräte zunächst mit demselben WLAN, wenn Sie ein anderes Smartphone, Tablet oder Android TV verbinden möchten. Folgen Sie bei einem Android-Autosystem mit Netzwerk-Debugging der Anleitung zur Verbindung mit dem Smartphone-Hotspot.

[Ein anderes Smartphone oder Tablet verbinden](remote-connection.md#section-1)

[Android TV oder eine TV-Box verbinden](android-tv.md#section-1)

[Ein Android-Autosystem verbinden](automotive.md#section-1)

##### Universelle Methode · Empfohlen

Geben Sie zuerst die Adresse und den Verbindungsport des anderen Geräts ein. Falls eine Kopplung erforderlich ist, tragen Sie zusätzlich den Kopplungsport und den Kopplungscode ein.

[Video zur Remote-Verbindung mit der universellen Methode](https://youtube.com/shorts/zF-EuqXL35c)

##### Terminal-Methode

Geben Sie im Terminal von adb toolbox ADB-Befehle ein, um eine Verbindung zu einem anderen Gerät herzustellen.

[Video zur Remote-Verbindung über das Terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Drahtloses Debugging über einen Computer aktivieren

Auf Smartphones ab Android 5.0, die ADB unterstützen und auf denen sich USB-Debugging aktivieren lässt, können Sie drahtloses Debugging über einen Computer aktivieren. Das gilt auch für Android 11 und neuer. Aktivieren Sie zuerst „USB-Debugging“ und verbinden Sie das Smartphone über ein USB-Datenkabel mit dem Computer. Tippen Sie bei der Autorisierungsabfrage auf dem Smartphone auf „Zulassen“. Ziehen Sie das Kabel erst ab, wenn der Computer die erfolgreiche Aktivierung meldet. Stellen Sie anschließend über die „Universelle Methode“ in adb toolbox eine Verbindung her. Soll ein Smartphone mit Android 5 oder 6 verbunden werden, verwenden Sie adb toolbox auf einem anderen Smartphone mit Android 7.0 oder neuer.

[Anleitung zur Aktivierung über einen Computer](open-wireless-debugging.md#download)

**Kopplungsport und Verbindungsport**: Kopplungsport und Kopplungscode stehen im Dialog „Gerät mit Kopplungscode koppeln“. Bei drahtlosem Debugging über die Systemeinstellungen finden Sie IP-Adresse und Verbindungsport auf der Hauptseite „Drahtloses Debugging“. Tragen Sie die Angaben für Kopplung und Verbindung getrennt ein. Verwenden Sie den Kopplungsport nicht als Verbindungsport.

**Drahtloses Debugging nicht auffindbar**: Suchen Sie den Schalter zunächst in den „Entwickleroptionen“. Fehlt er auf dem Smartphone, können Sie die Funktion über einen Computer aktivieren. Prüfen Sie bei einem Fernseher anhand der Android-TV-Anleitung, ob Netzwerk-Debugging unterstützt wird.

**Gekoppelt, aber keine Verbindung**: Wenn Sie „Drahtloses Debugging“ in den Android-Einstellungen verwenden, prüfen Sie, ob die Funktion noch eingeschaltet ist, und lesen Sie den aktuellen Verbindungsport auf der Hauptseite ab. Wenn Sie ein anderes Gerät verbinden, müssen beide Geräte im selben WLAN sein. Verhindert ein Gastnetz Verbindungen zwischen den Geräten, versuchen Sie es in einem normalen WLAN.

<a id="faq-connection-setup"></a>

### Was muss ich vor dem Verbinden vorbereiten?

Suchen Sie zunächst auf dem Zielgerät nach „Drahtloses Debugging“. Verbinden Sie beim Zugriff auf ein anderes Smartphone, Tablet oder einen Fernseher beide Geräte mit demselben WLAN. Für ein Autosystem über den Smartphone-Hotspot folgen Sie der entsprechenden Anleitung.

**Kopplung ohne Computer**: Das Smartphone benötigt Android 11 oder neuer und die Funktion „Drahtloses Debugging“. Stellen Sie zuerst eine WLAN-Verbindung her und aktivieren Sie dann drahtloses Debugging.

Für das eigene Smartphone: [Drahtloses Debugging aktivieren](local-connection.md#section-1).

Für ein anderes Smartphone oder Tablet: [Debugging auf dem anderen Gerät einrichten](remote-connection.md#section-1).

**Über einen Computer aktivieren**: Halten Sie einen Computer und ein USB-Kabel zur Dateiübertragung bereit. Diese Methode können Sie auf ADB-fähigen Smartphones ab Android 5.0 versuchen.

Folgen Sie zunächst den [Schritten zum Aktivieren von USB-Debugging](open-wireless-debugging.md#prepare-phone) und verbinden Sie das Smartphone mit dem Computer. Erlauben Sie die Verbindung auf dem Smartphone und aktivieren Sie drahtloses Debugging anschließend mit der Computeranwendung. Tragen Sie nach erfolgreicher Aktivierung Adresse und Port wie unter [Verbindung in adb toolbox herstellen](open-wireless-debugging.md#connect-in-adb-toolbox) beschrieben ein.

**Fernseher oder Autosystem**: Prüfen Sie zuerst, ob das Gerät ADB-Debugging anbietet, und folgen Sie dann der passenden Anleitung. Ein Schalter für USB-Debugging allein bedeutet nicht, dass bereits eine drahtlose Verbindung möglich ist.

[Android TV verbinden](android-tv.md#section-1)

[Ein Android-Autosystem verbinden](automotive.md)

<a id="faq-local-connection"></a>

### Wie verbinde ich mein eigenes Smartphone?

Bei ADB-fähigen Smartphones ab Android 5.0 können Sie über einen Computer den festen Port 5555 aktivieren und sich anschließend ohne Kopplungscode verbinden. Das funktioniert auch ab Android 11. Bieten die Einstellungen „Drahtloses Debugging“, können Sie die Kopplung auch direkt auf dem Smartphone durchführen.

#### Ohne Computer: wenn das Smartphone drahtloses Debugging unterstützt

1. Öffnen Sie in adb toolbox die Seite „Geräte“ und tippen Sie auf „Neues Gerät hinzufügen“.
2. Wählen Sie „Lokale Verbindung → Shizuku“ und tippen Sie auf „Weiter“.

Die vollständigen Schritte zum Aktivieren, Autorisieren und Eingeben des Kopplungscodes finden Sie unter [Das eigene Smartphone verbinden](local-connection.md).

**Über einen Computer aktivieren**: Folgen Sie zunächst der [Computeranleitung](open-wireless-debugging.md#download). Nach erfolgreicher Aktivierung können Smartphones ab Android 7.0 über die [lokale Verbindung](open-wireless-debugging.md#connect-own-phone) verbunden werden. Bei Smartphones mit Android 5 oder 6 müssen Sie die [Remote-Verbindung von einem anderen Smartphone aus herstellen](open-wireless-debugging.md#connect-another-phone).

Prüfen Sie bei erfolgreicher Kopplung ohne Verbindung auf der Seite „Geräte“ unter dem Gerätenamen, ob „Kopplungsmodus“ oder „TCP/IP drahtloser Modus“ angezeigt wird. Folgen Sie dann den [Schritten zur erneuten lokalen Verbindung](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Wie verbinde ich mein Smartphone ohne Computer?

Smartphones ab Android 11 mit „Drahtloses Debugging“ können ohne Computer verbunden werden.

1. Verbinden Sie das Smartphone zuerst mit dem WLAN.
2. Folgen Sie zum Koppeln der Anleitung [Das eigene Smartphone verbinden](local-connection.md).

Bei Android 10 oder älter sowie Smartphones ohne „Drahtloses Debugging“ benötigen Sie zur ersten Aktivierung normalerweise einen Computer. Folgen Sie der [Anleitung zur Aktivierung über einen Computer](open-wireless-debugging.md#prepare-phone). Sobald die erfolgreiche Aktivierung angezeigt wird, können Sie das Datenkabel abziehen und die Verbindung auf dem Smartphone herstellen.

Ist der feste Port 5555 noch aktiv, können Sie sich direkt verbinden, indem Sie [Adresse und Port in adb toolbox eintragen](open-wireless-debugging.md#connect-own-phone). Nach einem Neustart muss der feste Port normalerweise erneut aktiviert werden.

<a id="faq-wireless-pairing-code"></a>

### Wo finde ich den Kopplungscode und wie gebe ich ihn ein?

Öffnen Sie auf dem Zielgerät „Entwickleroptionen → Drahtloses Debugging → Gerät mit Kopplungscode koppeln“. Dort steht der sechsstellige Code. Bei einer lokalen Verbindung mit „Shizuku“ ziehen Sie die Benachrichtigungsleiste herunter, klappen die Benachrichtigung „Drahtlose Kopplung“ auf und tippen auf „Pairing-Code eingeben“. Bei einem anderen Smartphone oder Tablet lassen Sie dessen Kopplungsfenster geöffnet und geben die Angaben in adb toolbox auf Ihrem Smartphone ein.

Wenn der Computer die Aktivierung meldet, schalten Sie in adb toolbox „Pairing-Code“ aus. Geben Sie Adresse und Port gemäß den [Verbindungsschritten](open-wireless-debugging.md#connect-in-adb-toolbox) ein.

[Kopplungscode in der Benachrichtigungsleiste eingeben](local-connection.md#section-2)

Für ein anderes Smartphone oder Tablet: [Kopplungsdaten manuell eingeben](remote-connection.md#section-2).

Bei manueller Verbindung mit dem eigenen Smartphone müssen Einstellungen und adb toolbox im geteilten Bildschirm geöffnet bleiben. Unterstützt das Gerät keinen geteilten Bildschirm, verwenden Sie die Kopplung über die Benachrichtigung.

Wenn Sie ein anderes Smartphone verbinden, lassen Sie dort das Fenster mit dem Kopplungscode geöffnet. Geben Sie die Kopplungsdaten auf Ihrem Smartphone ein; ein geteilter Bildschirm ist nicht erforderlich.

#### Das eigene Smartphone im geteilten Bildschirm verbinden

1. Wählen Sie in adb toolbox „Lokale Verbindung → Universelle Methode“ und tippen Sie auf „Weiter“.
2. Aktivieren Sie „Pairing-Code“ und deaktivieren Sie „TCP/IP 5555 aktivieren (empfohlen)“. Verwenden Sie diesmal den Verbindungsport auf der Seite für drahtloses Debugging.
3. Öffnen Sie die Einstellungen und adb toolbox im geteilten Bildschirm, sodass beide Apps sichtbar bleiben.
4. Notieren Sie IP-Adresse und Verbindungsport auf der Hauptseite „Drahtloses Debugging“.
5. Öffnen Sie den Kopplungsdialog, notieren Sie Kopplungsport und Kopplungscode und lassen Sie den Dialog geöffnet.
6. Tragen Sie im geteilten Bildschirm in adb toolbox IP-Adresse, Verbindungsport, Kopplungsport und Kopplungscode ein. Lassen Sie den Kopplungsdialog in den Einstellungen geöffnet.
7. Tippen Sie auf „Koppeln“. Wenn „Gerät gekoppelt. Sie können jetzt eine Verbindung herstellen.“ erscheint, tippen Sie auf „Verbinden“.

Nach erneutem Öffnen des Kopplungsdialogs können sich Code und Port ändern. Verwenden Sie die aktuell auf dem Smartphone angezeigten Werte.

<a id="faq-wireless-pairing-port"></a>

### Welchen Port muss ich beim drahtlosen Koppeln eingeben?

Den Verbindungsport finden Sie auf der Hauptseite „Drahtloses Debugging“, den Kopplungsport im Dialog „Gerät mit Kopplungscode koppeln“. Der Port ist jeweils die Zahl rechts vom Doppelpunkt der Adresse.

Nach Aus- und Einschalten von „Drahtloses Debugging“ kann sich der Verbindungsport ändern. Tragen Sie beim erneuten Verbinden den aktuell auf der Hauptseite angezeigten Port ein.

**Wenn der feste Port 5555 erfolgreich aktiviert wurde**: Geben Sie als Verbindungsport `5555` ein und deaktivieren Sie „Pairing-Code“. Kopplungsport und Code sind dann nicht erforderlich. Siehe [Beispiel zur Adresseingabe](open-wireless-debugging.md#connect-in-adb-toolbox).

Für ein anderes Smartphone oder Tablet siehe [Beispiel zur Eingabe der Kopplungsdaten](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Verbindungsprobleme

<a id="faq-connection-troubleshooting"></a>

### Was tun, wenn die Kopplung gelingt, aber keine Verbindung entsteht oder der Computer das Smartphone nicht erkennt?

Öffnen Sie nach erfolgreicher Kopplung ohne Verbindung auf dem Zielgerät die Hauptseite „Drahtloses Debugging“. Lesen Sie die aktuelle IP-Adresse und den Verbindungsport ab, tragen Sie beides in adb toolbox ein und tippen Sie auf „Verbinden“. Ist die bisherige Kopplung noch gültig, müssen Sie nicht erneut koppeln.

**Computer erkennt das Smartphone nicht**: Entsperren Sie es, aktivieren Sie „USB-Debugging“ und bestätigen Sie die Autorisierungsabfrage mit „Zulassen“. Verbinden Sie es dann erneut mit einem USB-Kabel zur Dateiübertragung. Fehlt es weiterhin in der Liste, prüfen Sie [Kabel, Treiber und Berechtigungen](open-wireless-debugging.md#computer-usb-problems).

#### Wenn die Verbindung weiterhin fehlschlägt

1. Wenn Sie die Android-Funktion „Drahtloses Debugging“ verwenden, prüfen Sie zuerst, ob sie noch eingeschaltet ist. Wenn Sie bisher den festen Port 5555 verwendet haben, muss dieser nach einem Neustart normalerweise erneut aktiviert werden.
2. Verbinden Sie beim Zugriff auf ein anderes Smartphone, Tablet oder einen Fernseher beide Geräte mit demselben WLAN. Verhindert ein Gast-WLAN Verbindungen zwischen Geräten, wechseln Sie das Netz.
3. Wenn Sie die Android-Funktion „Drahtloses Debugging“ nutzen, öffnen Sie auf dem Zielgerät deren Hauptseite und prüfen Sie die IP-Adresse und den Verbindungsport. Bei festem Port 5555 prüfen Sie Adresse und Port gemäß den [Verbindungsschritten für den festen Port](open-wireless-debugging.md#connect-in-adb-toolbox).

**Aktivierung über einen Computer als Alternative**: Auf ADB-fähigen Smartphones ab Android 5.0, einschließlich Android 11 und neuer, können Sie [drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md#prepare-phone).

**Computer meldet bereits erfolgreiche Aktivierung**: Sie müssen nicht erneut koppeln. Prüfen Sie Verbindungstyp, IP-Adresse und Port wie unter [Verbindung in adb toolbox herstellen](open-wireless-debugging.md#connect-in-adb-toolbox) beschrieben.

**Debugging schaltet sich selbst aus oder USB-Debugging bricht im Lademodus ab**: Prüfen Sie die [gerätespezifischen Einstellungen bei USB-Debugging-Abbrüchen](device-debugging-restrictions.md#usb-debugging).

Falls eine erneute Kopplung nötig ist, wählen Sie unten die Schritte für das Zielgerät.

Eigenes Smartphone: [Kopplung über die Benachrichtigung](local-connection.md#section-2).

Anderes Smartphone oder Tablet: [Manuelle Kopplung](remote-connection.md#section-2).

Das eigene Smartphone ist gekoppelt, verbindet sich aber weiterhin nicht: [Erneute lokale Verbindung](local-connection.md#connection-check).

#### Verbunden, aber das Werkzeug meldet einen Fehler

1. Tippen Sie in adb toolbox auf der Seite „Geräte“ rechts neben dem Gerät auf das Zahnrad und wählen Sie „Verbindung trennen“.
2. Verbinden Sie das Gerät erneut und wählen Sie dann im Zahnradmenü rechts „Dieses Gerät auswählen“.
3. Öffnen Sie das Werkzeug erneut, das den Fehler angezeigt hat.

Bleibt der Fehler bestehen, suchen Sie an der ursprünglichen Downloadquelle nach Updates und öffnen Sie die App erneut. Bei Installation über Google Play prüfen Sie die [Google-Play-Seite von adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Eine Deinstallation kann App-Daten löschen. Sichern Sie vor einer Neuinstallation Dateien und Konfigurationen und prüfen Sie, ob Sie die App weiterhin über die ursprüngliche Quelle herunterladen können.

<a id="faq-unauthorized-device"></a>

### Was tun bei nicht autorisiertem ADB-Gerät (`unauthorized`)?

`unauthorized` oder `$ADB_VENDOR_KEYS` bedeutet meist, dass die Debugging-Verbindung auf dem Zielsmartphone noch nicht erlaubt wurde. Bei einer Verbindung über USB oder einen festen Port entsperren Sie das Smartphone und bestätigen Sie dort die Autorisierung. Löschen Sie bei einer Verbindung per Kopplungscode die alte Kopplung auf dem Zielgerät und koppeln Sie erneut.

1. Entsperren Sie zuerst das Zielsmartphone. Öffnen Sie bei USB-Verbindung Open Wireless Debugging auf dem Computer. Tippen Sie bei festem Port in adb toolbox auf „Verbinden“.
2. Tippen Sie bei der Debugging-Autorisierungsabfrage auf dem Smartphone auf „Zulassen“. Wenn Sie über einen festen Port verbinden, prüfen Sie nach der Autorisierung auf der Seite „Geräte“ in adb toolbox, ob „Verbunden“ angezeigt wird.

Wird nach drahtloser Kopplung weiterhin fehlende Autorisierung gemeldet, öffnen Sie auf dem Zielsmartphone „Drahtloses Debugging“, löschen Sie den Eintrag für adb toolbox und koppeln Sie erneut.

Eigenes Smartphone: [Kopplung über die Benachrichtigung](local-connection.md#section-2).

Anderes Smartphone oder Tablet: [Manuelle Kopplung](remote-connection.md#section-2).

Wird weiterhin eine fehlende Autorisierung gemeldet, können Sie die ADB-Schlüssel von adb toolbox zurücksetzen. Bei anderen Geräten, auf denen Sie adb toolbox bereits eine Verbindung erlaubt haben, müssen Sie danach möglicherweise ebenfalls erneut koppeln oder die Verbindung wieder zulassen.

#### Schlüssel zurücksetzen

1. Tippen Sie in den Einstellungen von adb toolbox auf „ADB-Schlüssel zurücksetzen“.
2. Koppeln Sie erneut oder erlauben Sie die Verbindung auf dem Smartphone.

<a id="faq-pairing-client-error"></a>

### Was tun, wenn der Kopplungsclient nicht gestartet werden kann?

Öffnen Sie bei dieser Meldung auf dem Zielsmartphone „Drahtloses Debugging“, rufen Sie den Kopplungscode auf und lassen Sie das Codefenster geöffnet.

1. Verbinden Sie beim Zugriff auf ein anderes Smartphone zunächst beide Smartphones mit demselben WLAN.
2. Schalten Sie auf dem Zielsmartphone „Drahtloses Debugging“ aus und wieder ein und tippen Sie auf „Gerät mit Kopplungscode koppeln“.
3. Lassen Sie den Dialog geöffnet und versuchen Sie es mit dem aktuell angezeigten Kopplungsport und Code erneut.

#### Keine Kopplungsbenachrichtigung beim eigenen Smartphone

1. Erlauben Sie adb toolbox in den Systemeinstellungen das Senden von Benachrichtigungen.
2. Kehren Sie zur Einrichtungsseite zurück und tippen Sie auf „Verbinden“.

Sie können auch „Universelle Methode“ wählen und die [Kopplungsdaten selbst eingeben](#faq-wireless-pairing-code).

Schlägt die Kopplung weiterhin fehl, suchen Sie an der ursprünglichen Downloadquelle nach Updates. Öffnen Sie anschließend die App erneut und versuchen Sie es noch einmal. Haben Sie die App über Google Play installiert, suchen Sie auf der [Google-Play-Seite von adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox) nach Updates. [Android-Anleitung zur drahtlosen Kopplung](https://developer.android.com/tools/adb#wireless)

Eigenes Smartphone: [Lokale Kopplung über die Benachrichtigung](local-connection.md#section-2).

Anderes Smartphone oder Tablet: [Manuelle Kopplung des anderen Geräts](remote-connection.md#section-2).

Wenn die Kopplung direkt nach der Codeeingabe fehlschlägt oder die Suche nach dem Kopplungsdienst nicht endet, siehe [Fehlerbehebung bei drahtloser Kopplung](device-debugging-restrictions.md#wireless-pairing).

Wenn Sie einen Computer haben, können Sie auf Smartphones ab Android 5.0 alternativ [drahtloses Debugging über einen Computer aktivieren](open-wireless-debugging.md#prepare-phone). Nach Aktivierung über USB verbinden Sie sich wieder in adb toolbox, statt die drahtlose Kopplung wiederholt zu versuchen.

<a id="faq-adb-server"></a>

### Was tun, wenn der ADB-Dienst nicht startet oder nicht reagiert?

1. Öffnen Sie in adb toolbox „Geräte“ und tippen Sie auf der Karte „ADB-Dienst“ auf „Neu starten“.
2. Warten Sie, bis „Läuft“ angezeigt wird, und verbinden Sie dann das Gerät.
3. Tippen Sie rechts neben dem Gerät auf das Zahnrad und wählen Sie „Dieses Gerät auswählen“.
4. Ändern Sie den „ADB-Dienstport“ in den Einstellungen nur, wenn die Fehlermeldung ausdrücklich einen belegten Port nennt.

Der „ADB-Dienstport“ wird von adb toolbox selbst verwendet.

Geben Sie beim Verbinden eines Smartphones oder Fernsehers den auf diesem Gerät angezeigten Verbindungsport ein.

<a id="faq-unstable-connection"></a>

### Was tun bei instabiler ADB-Verbindung?

#### Bei normalem drahtlosem Debugging

1. Prüfen Sie zuerst, ob das Smartphone noch mit dem WLAN verbunden ist und „Drahtloses Debugging“ aktiviert bleibt.
2. Lesen Sie nach einem WLAN-Wechsel oder erneuter Aktivierung IP-Adresse und Verbindungsport auf der Hauptseite erneut ab und tragen Sie diese in adb toolbox ein.

**Bei aktiviertem festem Port 5555**: Verwenden Sie für das eigene Smartphone weiterhin `127.0.0.1:5555`. Prüfen Sie für ein anderes Smartphone nach einem Netzwechsel dessen neue IP-Adresse; der Port bleibt `5555`.

#### Verbindung bricht nur bei gesperrtem Bildschirm oder im Hintergrund ab

1. Tippen Sie in den Einstellungen von adb toolbox auf „Batterieoptimierung ignorieren“ und erlauben Sie die Ausführung im Hintergrund.
2. Wenn das System weitere Einstellungen zur Hintergrundverwaltung bietet, erlauben Sie dort ebenfalls die Hintergrundausführung von adb toolbox und stellen Sie die Verbindung erneut her.

Bei Verbindung mit dem eigenen Smartphone können Sie WLAN nach erfolgreicher Aktivierung von TCP/IP 5555 ausschalten. [Festen Port bei lokaler Verbindung aktivieren](local-connection.md#tcpip-on-pairing).

Nach einem Neustart muss der feste Port normalerweise erneut aktiviert werden. Bei Aktivierung über den Computer siehe [Erneut aktivieren nach einem Neustart](open-wireless-debugging.md#after-restart), bei Kopplung über die Benachrichtigung siehe [Verbindung nach einem Neustart wiederherstellen](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Was tun, wenn keine Verbindung entsteht oder Befehle lange kein Ergebnis liefern?

#### Dauerhafte Anzeige „Verbindung wird hergestellt“

1. Prüfen Sie bei einem zuvor per Code gekoppelten Gerät zuerst, ob „Drahtloses Debugging“ eingeschaltet ist. Kontrollieren Sie dann auf der Hauptseite die IP-Adresse und den Verbindungsport. Wenn Sie einen festen Port verwenden, prüfen Sie zuerst, ob er noch aktiv ist. Nach einem Neustart muss er normalerweise erneut aktiviert werden.
2. Prüfen Sie beim Zugriff auf ein anderes Smartphone, ob beide Smartphones mit demselben WLAN verbunden sind. Stellen Sie anschließend die Verbindung erneut her.

#### Verbunden, aber ein Befehl liefert kein Ergebnis

1. Öffnen Sie „Terminal“ und suchen Sie ein Fenster, in dem kein anderer Befehl läuft.
2. Geben Sie `pwd` ein, um den aktuellen Ordnerpfad anzuzeigen.

**Der Ordnerpfad erscheint**: Die Verbindung funktioniert. Der ursprüngliche Befehl verarbeitet möglicherweise noch Dateien oder Daten.

**Kein Ergebnis**: Stellen Sie die Verbindung wie unter [Verbunden, aber Befehle funktionieren nicht](#faq-command-not-working) beschrieben erneut her und versuchen Sie es noch einmal.

Befehle, die viele Dateien durchsuchen oder große Ausgaben erzeugen, können länger dauern. Echtzeitprotokolle laufen fortlaufend und müssen manuell beendet werden.

<a id="faq-multiple-devices"></a>

### Wie wähle ich bei mehreren Geräten oder Emulatoren das richtige aus?

Öffnen Sie „Geräte“ und tippen Sie beim gewünschten Smartphone, Fernseher oder Emulator auf „Dieses Gerät auswählen“. Warten Sie auf „Gerät ausgewählt“ und kehren Sie zum Werkzeug oder Terminal zurück.

1. Öffnen Sie in adb toolbox „Geräte“. Fehlt das Zielgerät, tippen Sie auf „Geräteliste aktualisieren“.
2. Suchen Sie das Zielgerät, tippen Sie rechts auf das Zahnrad und wählen Sie „Dieses Gerät auswählen“.
3. Kehren Sie nach „Gerät ausgewählt“ zum Terminal zurück und geben Sie den Befehl ein.

Wenn Sie ADB-Befehle direkt eingeben, etwa im Computerterminal, wählen Sie das Zielgerät über dessen Seriennummer.

[Befehlsbeispiele zur Geräteauswahl](#r7-adb-设备选择命令) · [Android-ADB-Dokumentation](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### ADB-Befehle zur Geräteauswahl

Wenn Sie nur TCP/IP 5555 aktivieren möchten, verwenden Sie [Open Wireless Debugging](open-wireless-debugging.md). Öffnen Sie die Anwendung, wählen Sie das Smartphone und klicken Sie auf „Enable wireless debugging“. Eine zusätzliche ADB-Installation ist nicht nötig. Unten folgen Beispiele zur manuellen Geräteauswahl.

Führen Sie die folgenden Befehle auf dem Computer aus. Falls ADB fehlt, laden Sie auf der [offiziellen Platform-Tools-Seite](https://developer.android.com/tools/releases/platform-tools) das Paket für Ihr Betriebssystem herunter und entpacken Sie es.

Öffnen Sie den entpackten Ordner `platform-tools` und dort ein Terminal.

Ersetzen Sie am Befehlsanfang in Windows PowerShell `adb` durch `.\adb`, unter macOS/Linux durch `./adb`. Die restlichen Parameter bleiben gleich.

1. Geben Sie den folgenden Befehl ein, um die Geräteliste anzuzeigen.

   ```sh
   adb devices
   ```

   Die folgende Liste enthält ein Smartphone, einen Fernseher und einen Emulator. Verwenden Sie die Kennungen, die Ihr Computer tatsächlich anzeigt.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Suchen Sie das Zielgerät und kopieren Sie die Kennung aus der ersten Spalte. `device` in der zweiten Spalte bedeutet „verbunden“. Im obigen Beispiel:

   `R58N123ABCD`: per USB verbundenes Smartphone.

   `192.168.1.50:5555`: per WLAN verbundener Fernseher.

   `emulator-5554`: Android-Emulator auf dem Computer.

   Verwenden Sie die Kennung und den Port aus Ihrer eigenen Geräteliste.

3. Die folgenden Beispiele verwenden Smartphone und Fernseher. Ersetzen Sie die Beispielkennung hinter `-s` durch die zuvor kopierte Gerätekennung und führen Sie den Befehl aus.

   Android-Version des Smartphones prüfen

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Android-Version des Fernsehers prüfen

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Lesen Sie die vom Befehl zurückgegebene Versionsnummer.

   Beispielausgabe (nicht eingeben):

   ```text
   14
   ```

   `14` bedeutet, dass das ausgewählte Gerät Android 14 verwendet. Ihr Gerät kann eine andere Versionsnummer anzeigen.

`-s` legt das Zielgerät nur für diesen einen Befehl fest. Auch spätere Befehle müssen `-s Gerätekennung` enthalten.

`unauthorized` bedeutet, dass die Autorisierung fehlt. Siehe [Nicht autorisiertes Gerät](#faq-unauthorized-device).

`offline` weist auf eine gestörte Verbindung hin. Stellen Sie sie wie unter [Verbindungsprobleme beheben](#faq-connection-troubleshooting) beschrieben erneut her.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Probleme mit App und Werkzeugen

<a id="faq-app-not-working"></a>

### Was tun, wenn adb toolbox nicht startet oder nicht funktioniert?

#### App startet nicht oder stürzt ab

1. Suchen Sie an der ursprünglichen Downloadquelle nach Updates. Bei Installation über Google Play öffnen Sie die [Google-Play-Seite von adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Öffnen Sie die App erneut.

Startet die App auch nach einem Update nicht, können Sie sie neu installieren. Eine Deinstallation kann App-Daten löschen. Sichern Sie vorher benötigte Dateien und Einstellungen und prüfen Sie, ob Sie die App weiterhin über die ursprüngliche Quelle herunterladen können.

#### App startet, aber Werkzeuge funktionieren nicht

1. Öffnen Sie „Geräte“ und prüfen Sie, ob das Zielgerät als „Verbunden“ angezeigt wird.
2. Ist das Gerät nicht verbunden, prüfen Sie Debugging-Einstellungen, IP-Adresse und Port wie unter [Vorbereitung der Verbindung](#faq-connection-setup) beschrieben.
3. Tippen Sie rechts neben dem Gerät auf das Zahnrad und wählen Sie „Dieses Gerät auswählen“.
4. Meldet nur ein Werkzeug einen Fehler, folgen Sie der [Fehlerbehebung für einzelne Werkzeuge](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Was tun, wenn das Gerät verbunden ist, sich die Werkzeuge aber nicht öffnen lassen?

Öffnen Sie auf der Seite „Geräte“ das Zahnradmenü neben dem verbundenen Smartphone oder Fernseher und tippen Sie auf „Dieses Gerät auswählen“. Sobald „Gerät ausgewählt“ angezeigt wird, öffnen Sie das Werkzeug. Lässt es sich weiterhin nicht öffnen, stellen Sie die Verbindung erneut her und versuchen Sie es noch einmal.

1. Tippen Sie in adb toolbox auf der Seite „Geräte“ rechts neben dem Gerät auf das Zahnrad und wählen Sie „Verbindung trennen“.
2. Verbinden Sie das Gerät erneut und wählen Sie im Zahnradmenü rechts „Dieses Gerät auswählen“.
3. Öffnen Sie das Werkzeug erneut.

Wenn Befehle im Terminal funktionieren, sich aber ein einzelnes Werkzeug nicht öffnen lässt, folgen Sie der [Fehlerbehebung für einzelne Werkzeuge](#faq-tool-errors).

Einige Werkzeuge lesen Geräteinformationen aus oder greifen auf Systemfunktionen zu. Eine Verbindung bedeutet nicht, dass sämtliche Aktionen erlaubt sind.

Bei eingeschränkten ADB-Berechtigungen suchen Sie unter [Debugging-Berechtigungen des Geräts](device-debugging-restrictions.md#adb-permissions) nach den Schritten zur Fehlermeldung. Manche Aktionen bleiben durch das System eingeschränkt.

<a id="faq-tool-errors"></a>

### Was tun bei einer Fehlermeldung in einem Werkzeug?

1. Suchen Sie in adb toolbox auf „Geräte“ das Zielgerät und prüfen Sie, ob „Verbunden“ angezeigt wird.
2. Tippen Sie rechts auf das Zahnrad und wählen Sie „Dieses Gerät auswählen“.
3. Öffnen Sie das betroffene Werkzeug erneut, wiederholen Sie die Aktion und notieren Sie die vollständige Fehlermeldung oder machen Sie einen Screenshot davon.
4. Notieren Sie bei erneutem Fehler Smartphone-Modell, Android-Version, App-Version und die zuvor betätigten Schaltflächen. Fügen Sie Ihrer Rückmeldung die vollständige Fehlermeldung bei.
5. Decken Sie vor dem Senden eines Screenshots private Angaben wie Kopplungscodes ab.
6. Melden Sie das Problem über „Vorschläge und Feedback“ in der App oder per E-Mail an `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Was tun, wenn die App ständig zu Androids „App-Info“ wechselt?

Suchen Sie an der ursprünglichen Downloadquelle nach Updates und öffnen Sie die App erneut. Bei Installation über Google Play prüfen Sie die [Google-Play-Seite von adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Weiterleitung beim Öffnen von Dateien oder Speichern von Screenshots

1. Suchen Sie adb toolbox unter „Einstellungen → Apps“ und prüfen Sie die Dateizugriffsberechtigungen.
2. Suchen Sie ab Android 11 in den Einstellungen nach „Zugriff auf alle Dateien“ und erlauben Sie diesen für adb toolbox. Erteilen Sie bei älteren Android-Versionen die Speicherberechtigung.
3. Kehren Sie zu adb toolbox zurück und öffnen Sie die Datei oder speichern Sie den Screenshot erneut.

Wenn bei jedem Start „App-Info“ erscheint, ohne dass eine benötigte Berechtigung genannt wird, beschreiben Sie über das App-Feedback die Schritte vor Auftreten des Problems.

<a id="faq-libfs-error"></a>

### Was tun, wenn `lib/arm/libfs.so` nicht gefunden wird oder nicht zugänglich ist?

Lesen Sie zuerst die vollständige Meldung nach `lib/arm/libfs.so`. Ein Fehler beim Laden einer App-Komponente erfordert andere Schritte als eine fehlende Datei in einem Befehl.

1. Suchen Sie an der ursprünglichen Downloadquelle nach Updates. Bei Installation über Google Play öffnen Sie die [Google-Play-Seite von adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Öffnen Sie die App nach dem Update erneut und wiederholen Sie die Aktion.
2. Prüfen Sie bei selbst eingegebenen Befehlen, ob ein Dateipfad einer älteren App-Version verwendet wird und ob die Datei noch dort liegt.
3. Senden Sie bei unverändertem Fehler über das App-Feedback die vollständige Fehlermeldung, App-Version und vorausgegangenen Schritte.

<a id="faq-storage-permission"></a>

### Warum benötigt die App Zugriff auf Dateien des Smartphones?

Um lokale Dateien anzuzeigen, Dateien eines anderen Geräts auf dem Smartphone zu speichern oder Screenshots zu sichern, benötigt adb toolbox Zugriff auf den Smartphone-Speicher.

Ab Android 11 fordert das System „Zugriff auf alle Dateien“ an. Ältere Android-Versionen verlangen eine Speicherberechtigung.

Diese Berechtigung gilt nur für den lokalen Speicher. Welche Dateien eines anderen Smartphones lesbar sind, hängt von dessen Systemberechtigungen ab. Private Ordner anderer Apps bleiben geschützt. [Android-Berechtigungen für gemeinsamen Speicher](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Warum ist diese App auf meinem Smartphone installiert?

1. Öffnen Sie „Einstellungen → Apps“, suchen Sie adb toolbox und öffnen Sie „App-Info“.
2. Prüfen Sie die Installationsquelle oder „App-Details“. Öffnen Sie einen vorhandenen Store-Link und vergleichen Sie App-Namen und Entwickler.

Die App kann auch bei der Datenübertragung auf ein neues Smartphone oder beim Wiederherstellen eines Backups installiert worden sein. Der App-Name allein zeigt nicht, wer sie installiert hat. Wenn Sie sie nicht mehr benötigen, können Sie sie in den Systemeinstellungen deinstallieren.

<a id="faq-group-commands-and-permissions"></a>

## Befehle und Berechtigungen

<a id="faq-command-not-working"></a>

### Was tun, wenn ADB verbunden ist, aber keine Befehle ausführt?

#### Zuerst die Verbindung prüfen

1. Öffnen Sie in adb toolbox „Geräte“ und prüfen Sie, ob das Zielgerät als „Verbunden“ angezeigt wird.
2. Tippen Sie rechts neben dem Gerät auf das Zahnrad und wählen Sie „Dieses Gerät auswählen“.
3. Öffnen Sie „Terminal“ und tippen Sie unter „Geräteliste“ auf die Terminalkarte mit dem Gerätenamen. Ist bereits ein Terminal für dieses Gerät geöffnet, verwenden Sie dessen Tab. Fehlt die Liste, kehren Sie über das Haussymbol dorthin zurück. Geben Sie `pwd` ein und senden Sie den Befehl.

**Der Ordnerpfad erscheint**: Die Verbindung funktioniert. Prüfen Sie Schreibweise, Dateipfad und Berechtigungen des ursprünglichen Befehls.

#### Wenn kein Ergebnis erscheint

1. Kehren Sie zu „Geräte“ zurück, tippen Sie rechts neben dem Gerät auf das Zahnrad und wählen Sie „Verbindung trennen“.
2. Öffnen Sie das Zahnradmenü erneut, tippen Sie auf „Dieses Gerät auswählen“ und warten Sie auf „Gerät ausgewählt“.
3. Kehren Sie zum Terminal dieses Geräts zurück und geben Sie erneut `pwd` ein.

Bei eingeschränkten ADB-Berechtigungen siehe [Debugging-Berechtigungen des Geräts](device-debugging-restrictions.md#adb-permissions). Wird eine Datei nicht gefunden, prüfen Sie zuerst, ob sie auf dem aktuell verbundenen Gerät liegt, und kontrollieren Sie dann den Pfad.

<a id="faq-command-errors"></a>

### Was tun, wenn ein Befehl fehlschlägt oder ein falsches Ergebnis liefert?

1. Prüfen Sie zuerst auf „Geräte“, welches Gerät ausgewählt ist. Dateipfade, Systemversionen und Berechtigungen können auf Ihrem Smartphone und einem anderen Gerät unterschiedlich sein.
2. Prüfen Sie bei „Datei nicht gefunden“, ob die Datei auf dem aktuell verbundenen Gerät liegt und ob Dateiname und vollständiger Pfad stimmen.
3. Prüfen Sie bei fehlender Berechtigung, ob der Befehl private Dateien anderer Apps lesen oder geschützte Systemeinstellungen ändern soll.

Verwenden Sie den vollständigen Pfad auf diesem Gerät, etwa `"/sdcard/Download/My File.txt"`. Ersetzen Sie das Beispiel durch den tatsächlichen Pfad. Enthält der Dateiname Leerzeichen, setzen Sie den gesamten Pfad in Anführungszeichen.

Manche Befehle gelten nur für bestimmte Android-Versionen oder Modelle. Klären Sie vor dem Ausführen, was Befehle zum Löschen von Dateien oder Ändern von Systemeinstellungen bewirken.

<a id="faq-permission-denied"></a>

### Was tun bei `Permission denied`?

`Permission denied` bedeutet, dass Android auf dem verbundenen Gerät den Befehl blockiert hat. Prüfen Sie zuerst, was der Befehl bewirken soll, und folgen Sie den untenstehenden Schritten für Ihren Fall.

#### Beim Lesen privater Dateien anderer Apps

1. Diese Dateien sind systemgeschützt. Öffnen Sie die ursprüngliche App auf dem Gerät und suchen Sie nach „Exportieren“ oder „Teilen“.
2. Speichern Sie benötigte Dateien gegebenenfalls in einem normalen Ordner wie „Downloads“ und greifen Sie danach mit adb toolbox darauf zu.

**Beim Ausführen eines Skripts**: Android erlaubt keine direkte Ausführung von Dateien im gemeinsamen Speicher `/sdcard`. Siehe [Skripte im temporären ADB-Verzeichnis ausführen](#faq-sdcard-execute-permission).

**Beim Ändern von Systemeinstellungen**: Manche Aktionen sind dem System oder Apps mit bestimmten Berechtigungen vorbehalten.

Bezieht sich der Fehler auf zusätzliche ADB-Einstellungen des Smartphones, prüfen Sie die [zusätzlichen Debugging-Einstellungen Ihres Modells](device-debugging-restrictions.md#adb-permissions). Auch nach deren Änderung bleiben private App-Dateien und geschützte Systemfunktionen eingeschränkt.

<a id="faq-stdin-error"></a>

### Was tun, wenn `sh: <stdin>` einen fehlenden oder nicht zugänglichen Pfad meldet?

1. Prüfen Sie die Schreibweise des Befehls und den Dateinamen.
2. Vergewissern Sie sich, dass die Datei auf dem aktuell verbundenen Gerät liegt.
3. Wird die Datei allein über ihren Namen nicht gefunden, verwenden Sie den vollständigen Pfad, etwa `/sdcard/Download/Dateiname`. Ersetzen Sie das Beispiel durch den tatsächlichen Speicherort.
4. Ist die Datei vorhanden, aber nicht zugänglich, prüfen Sie, ob der Befehl sie lesen darf.

`<stdin>` bezeichnet die Standardeingabe der Shell, hier die Terminaleingabe. Lesen Sie die anschließende Fehlermeldung, um zwischen fehlender Datei und fehlender Leseberechtigung zu unterscheiden.

<a id="faq-sdcard-execute-permission"></a>

### Warum kann ich Skripten unter `/sdcard` keine Ausführungsberechtigung geben?

`/sdcard` ist der gemeinsame Smartphone-Speicher. Android verbietet dort die direkte Ausführung von Skripten und Programmen. `chmod +x` hebt diese Beschränkung nicht auf.

#### Ein vertrauenswürdiges Shell-Skript ausführen

1. Öffnen Sie in adb toolbox das Terminal des Geräts, auf dem das Skript liegt. Das folgende Beispiel verwendet `example.sh` im Downloadordner dieses Geräts.
2. Geben Sie `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` ein, um das Skript in das temporäre ADB-Verzeichnis zu kopieren. Verwenden Sie den tatsächlichen Skriptpfad. Wird eine gleichnamige Zieldatei gemeldet, wählen Sie einen anderen Zieldateinamen und kopieren Sie erneut.
3. Geben Sie nach erfolgreichem Kopieren `sh "/data/local/tmp/example.sh"` ein. Haben Sie zuvor den Zieldateinamen geändert, passen Sie ihn auch hier an.

Wird beim Kopieren eine Berechtigung verweigert, prüfen Sie, ob das Skript lesbar ist und das Gerät ADB Schreibzugriff auf das temporäre Verzeichnis erlaubt. Tritt der Fehler erst im laufenden Skript auf, prüfen Sie, welchen Befehl das System blockiert.

<a id="faq-slow-commands"></a>

### Was tun bei sehr langsamen Befehlen?

1. Öffnen Sie „Terminal“ und geben Sie in einem Fenster ohne laufenden Befehl `pwd` ein, um den aktuellen Ordnerpfad anzuzeigen.
2. Ist auch `pwd` langsam, trennen Sie die Verbindung und stellen Sie sie erneut her. Prüfen Sie bei einem anderen Smartphone oder Fernseher zusätzlich die WLAN-Stabilität beider Geräte.
3. Ist nur ein bestimmter Befehl langsam, prüfen Sie, ob er viele Dateien durchsucht oder große Ausgaben erzeugt.

Befehle wie Echtzeitprotokolle laufen fortlaufend und müssen normalerweise manuell beendet werden.

<a id="faq-group-data-recovery"></a>

## Datenwiederherstellung

<a id="faq-deleted-files"></a>

### Kann ich gelöschte Dateien wiederherstellen?

adb toolbox kann gelöschte Dateien nicht zurückholen. Beim Abrufen können nur Dateien kopiert werden, die auf dem Gerät noch lesbar sind.

Prüfen Sie nach versehentlichem Löschen zuerst Papierkorb und frühere Backups. Fragen Sie den Smartphone-Hersteller, wenn Sie nicht wissen, wo Backups liegen.

#### Fotos und Videos

1. Öffnen Sie „Zuletzt gelöscht“ oder den Papierkorb Ihrer Galerie. In Google Fotos öffnen Sie „Sammlungen → Papierkorb“.
2. Wählen Sie die Fotos oder Videos und tippen Sie auf „Wiederherstellen“. [Wiederherstellung in Google Fotos](https://support.google.com/photos/answer/9343482)

#### Dokumente und heruntergeladene Dateien

1. Öffnen Sie die App, mit der Sie die Dateien gelöscht haben, und suchen Sie deren Papierkorb. In Files by Google erreichen Sie ihn über das Menü oben links.
2. Wählen Sie die Dateien und tippen Sie auf „Wiederherstellen“. Im Terminal gelöschte Dateien landen normalerweise nicht in diesen Papierkörben. [Wiederherstellung in Files by Google](https://support.google.com/files/answer/10607740)

Fehlen die Dateien im Papierkorb, suchen Sie nach Kopien in Cloud-Backups, auf dem Computer oder einer Speicherkarte.

Ein Zurücksetzen auf Werkseinstellungen löscht vorhandene lokale Daten und stellt versehentlich gelöschte Dateien nicht wieder her.

<a id="faq-sms-and-chat-recovery"></a>

### Kann ich SMS oder Chatverläufe wiederherstellen?

adb toolbox kann gelöschte SMS oder Chatverläufe nicht wiederherstellen. Diese werden vom System oder der Chat-App verwaltet. Prüfen Sie deren ursprüngliche Backups.

#### SMS

1. Fragen Sie zuerst den Smartphone-Hersteller, wo SMS-Backups für Ihr Modell liegen und wie sie wiederhergestellt werden.
2. Wenn Sie Google-Backups verwendet haben, suchen Sie in den Systemeinstellungen nach „Sicherung“ und prüfen Sie, ob SMS und MMS enthalten sind.
3. Prüfen Sie vor der Wiederherstellung, was das Backup enthält und welche Schritte dafür nötig sind. [Android sichern und wiederherstellen](https://support.google.com/android/answer/2819582)

Erfordert die SMS-Wiederherstellung ein Zurücksetzen, werden dabei lokale Daten gelöscht. Setzen Sie das Smartphone nicht versuchsweise zurück.

#### Chatverläufe

1. Suchen Sie in der ursprünglichen Chat-App nach „Sicherung“, „Übertragen“ oder der offiziellen Wiederherstellungsanleitung.
2. Prüfen Sie das verwendete Konto und den Sicherungszeitpunkt.
3. Klären Sie, ob die Wiederherstellung vorhandene Verläufe überschreibt, und sichern Sie vorher wichtige aktuelle Nachrichten.

<a id="faq-group-features-and-learning"></a>

## Funktionen und Anleitungen

<a id="faq-capabilities"></a>

### Was kann adb toolbox?

Sobald Sie ein Smartphone, Tablet oder einen Fernseher verbunden und ausgewählt haben, können Sie Befehle eingeben, Protokolle ansehen, Apps verwalten und Dateien übertragen. Zu den weiteren Werkzeugen gehören Screenshot, TV-Fernbedienung und Texteingabe sowie Anzeigen für CPU, Arbeitsspeicher und Akku.

Welche Funktionen verfügbar sind, hängt von Android-Version, Modell und den vom System erlaubten Berechtigungen ab.

<a id="faq-photos-and-videos"></a>

### Kann ich Fotos und Videos eines anderen Geräts ansehen?

Videos lassen sich direkt im Browser abspielen, ohne sie vorher herunterzuladen.

1. Verbinden Sie unter „Geräte“ das Gerät, auf dem die Fotos oder Videos liegen, und wählen Sie es aus.
2. Öffnen Sie „Gerätedateien“ und den Ordner mit den Medien. Die Liste zeigt Vorschaubilder von Fotos und Videos.
3. Tippen Sie auf den Dateinamen, um die Vorschau zu öffnen. Starten Sie Videos über die Wiedergabetaste im Browser.

Prüfen Sie bei Wiedergabefehlern zuerst, ob der Browser das Videoformat unterstützt. Zum Speichern auf dem Smartphone verwenden Sie „Vom Gerät abrufen“ wie unten beschrieben.

#### Fotos oder Videos auf dem Smartphone speichern

1. Öffnen Sie „Einstellungen → Lokale Dateien → Standard-Pull-Ordner“. Öffnen Sie den gewünschten Ordner und tippen Sie auf „Als Standard-Pull-Verzeichnis festlegen“.
2. Kehren Sie zu „Gerätedateien“ zurück, suchen Sie die Datei, tippen Sie rechts auf die drei Punkte und dann auf „Vom Gerät abrufen“.
3. Öffnen Sie nach „Erfolgreich gespeichert“ den gewählten Ordner im Dateimanager des Smartphones.

<a id="faq-scheduled-screenshots"></a>

### Sind zeitverzögerte oder wiederholte Screenshots möglich?

Ja. Wählen Sie zuerst das Gerät und öffnen Sie „Screenshot“. Für eine einzelne Aufnahme wählen Sie „Verzögerter Screenshot“, für regelmäßige Aufnahmen „Wiederholter Screenshot“. Die Bilder werden im eingestellten Screenshot-Ordner gespeichert.

#### Verzögerter Screenshot

1. Legen Sie in den Einstellungen von adb toolbox den „Screenshot-Speicherordner“ fest.
2. Wählen Sie das Gerät aus, von dem Sie einen Screenshot erstellen möchten. Öffnen Sie „Screenshot“ und wählen Sie im Aktionsmenü „Verzögerter Screenshot“. Fragt das System nach Dateizugriff, tippen Sie auf „Zulassen“.
3. Geben Sie 1 bis 60 Sekunden ein und starten Sie den Countdown über das Häkchen oben rechts. Danach finden Sie das Bild im ausgewählten Ordner.
4. Bei Verbindung mit dem eigenen Smartphone können Sie zur gewünschten App wechseln. Schließen Sie das Screenshot-Werkzeug dabei nicht.

#### Wiederholte Screenshots

1. Wählen Sie im Screenshot-Aktionsmenü „Wiederholter Screenshot“, geben Sie ein Intervall von 1 bis 60 Sekunden ein und tippen Sie auf das Häkchen oben rechts. Jedes Bild wird im „Screenshot-Speicherordner“ gespeichert.
2. Lassen Sie das Gerät verbunden. Tippen Sie zum Beenden unten rechts im Screenshot-Werkzeug auf das Stoppsymbol.

Fordert das Werkzeug zuerst eine Ordnerauswahl, wählen Sie den Ordner und tippen Sie erneut auf „Verzögerter Screenshot“ oder „Wiederholter Screenshot“. Halten Sie die Verbindung aufrecht und wechseln Sie während des Timers nicht das ausgewählte Gerät. Beim Wechsel auf andere Seiten läuft der Timer weiter. Tippen Sie auf das Stoppsymbol oder schließen Sie das Screenshot-Werkzeug, um den Timer zu beenden.

<a id="faq-shell-profiles"></a>

### Wie verwende ich Befehlsverlauf und Shell-Konfigurationen?

#### Frühere Befehle erneut ausführen

1. Tippen Sie in der Terminal-Werkzeugleiste auf das uhrförmige Verlaufssymbol, um frühere Befehle anzuzeigen.
2. Tippen Sie auf einen Verlaufseintrag, um ihn ins Eingabefeld zu übernehmen. Er wird noch nicht ausgeführt.
3. Prüfen Sie das ausgewählte Gerät sowie Pfade und Parameter, bevor Sie den Befehl ausführen.

#### Gespeicherte Konfiguration verwenden

1. Speichern Sie häufig verwendete Variablen, Befehlsaliase oder `PATH` unter „Einstellungen → Umgebungsvariablen“. `PATH` legt fest, in welchen Ordnern nach Befehlen gesucht wird.
2. Kehren Sie zum Terminal zurück, klappen Sie die Werkzeugleiste auf und tippen Sie auf das Konfigurationssymbol in Form eines Terminals. Damit öffnen Sie „Umgebungsvariablen anwenden“.
3. Wählen Sie die gewünschte lokale oder entfernte Konfiguration. Geben Sie nach „Umgebungsvariablen angewendet“ den Befehl ein.

Prüfen Sie nach einem Gerätewechsel, ob die im Befehl verwendeten Dateipfade auf dem neuen Gerät existieren.

<a id="faq-apk-backup-and-installation"></a>

### Wo kann ich APKs speichern oder installieren?

Zum Sichern des Installationspakets einer installierten App tippen Sie in deren Detailansicht auf „Diese App abrufen“. Eine eigenständig installierbare APK können Sie mit dem Systemdateimanager öffnen.

Beim Antippen einer APK in den Dateiwerkzeugen von adb toolbox erscheint zunächst ein Hinweis und anschließend das Dateiaktionsmenü. [Google-Play-Regeln zur Installationsberechtigung](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Installationspaket speichern

1. Wählen Sie unter „Geräte“ das Gerät aus, auf dem die App installiert ist. Öffnen Sie anschließend „Apps“ und die Detailansicht dieser App.
2. Tippen Sie auf „Diese App abrufen“. Wenn das Smartphone Dateizugriff anfordert, erlauben Sie ihn zuerst. Falls noch kein Speicherordner festgelegt ist, wählen Sie nach Aufforderung einen aus.
3. Öffnen Sie nach „Erfolgreich gespeichert“ den angezeigten Pfad im Dateimanager des Smartphones.

Das Installationspaket enthält nur die zur Installation benötigten Dateien, keine Chatverläufe, Konten oder Einstellungen. Sichern Sie diese Daten separat über die ursprüngliche App oder die Android-Sicherungsfunktion. [Android sichern und wiederherstellen](https://support.google.com/android/answer/2819582)

Manche Apps bestehen aus mehreren APK-Dateien. Eine einzelne davon reicht nicht unbedingt zur Neuinstallation. Installieren Sie dann aus dem ursprünglichen Store oder bitten Sie den Herausgeber um ein vollständiges Paket für Ihr Gerät. [Android-App-Pakete](https://developer.android.com/guide/app-bundle/)

#### Eine eigenständig installierbare APK installieren

1. Prüfen Sie zuerst die Vertrauenswürdigkeit der Paketquelle. Öffnen Sie die APK anschließend auf dem Zielgerät mit dem Systemdateimanager.
2. Schließen Sie die Installation mit dem Systeminstallationsprogramm ab. Ist die App auf Google Play verfügbar, können Sie sie auch direkt aus dem Store installieren.

<a id="faq-battery-simulation"></a>

### Wozu dient die Akkusimulation?

Die Akkusimulation ändert vorübergehend den vom System gemeldeten Ladestand oder Ladestatus. Wenn Sie zum Beispiel einen niedrigen Ladestand einstellen, können Sie prüfen, ob das System eine Warnung bei niedrigem Akkustand anzeigt. Sie verändert weder den tatsächlichen Ladestand noch startet oder stoppt sie den Ladevorgang.

1. Wählen Sie zuerst das Zielgerät, öffnen Sie „Akku“ und tippen Sie auf „Akkusimulation starten“.
2. Stellen Sie den gewünschten Ladestand ein oder ändern Sie den Ladestatus und prüfen Sie die Meldungen auf dem Smartphone.
3. Tippen Sie zum Beenden auf „Echten Akkustatus wiederherstellen“. Die Akkuseite zeigt dann wieder den tatsächlichen Ladestand und Ladestatus.

<a id="faq-learn-adb"></a>

### Wo kann ich ADB lernen?

Beginnen Sie mit der [offiziellen Android-ADB-Anleitung](https://developer.android.com/tools/adb).

Sie erklärt WLAN-Verbindungen, Gerätelisten, Geräteauswahl und das Ausführen von Shell-Befehlen.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Datenschutz und Sicherheit

<a id="faq-suspicious-device"></a>

### Was tun, wenn ich vermute, dass mein Smartphone gehackt wurde, Schadsoftware enthält oder überwacht wird?

1. Wenden Sie sich zuerst mit Modell und beobachteten Auffälligkeiten an den Smartphone-Hersteller und bitten Sie um Unterstützung.
2. Ist Google Play vorhanden, tippen Sie dort auf Ihr Profilbild, öffnen Sie „Play Protect → Einstellungen“ und aktivieren Sie den App-Scan. [Android-Sicherheitsprüfung](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Prüfen Sie in den Systemeinstellungen auf Sicherheitsupdates.
4. Prüfen Sie bei unbekannten Anmeldungen von einem anderen vertrauenswürdigen Gerät aus die Sicherheitsereignisse und angemeldeten Geräte des betroffenen Kontos. Bei Google finden Sie diese in den Sicherheitseinstellungen des Kontos.

Verwenden Sie bei fehlendem Kontozugriff das offizielle Wiederherstellungsverfahren des Anbieters. [Sicherheitsanleitung für Google-Konten](https://support.google.com/accounts/answer/6294825)

Wenn ein Zurücksetzen auf Werkseinstellungen wirklich nötig ist, sichern Sie vorher wichtige Daten. Prüfen Sie, ob sich die Sicherung öffnen lässt und die Anmeldung beim ursprünglichen Konto funktioniert. Setzen Sie das Smartphone erst danach zurück.

Beim Zurücksetzen werden lokale Smartphone-Daten gelöscht. [Vorbereitung auf das Zurücksetzen](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Kann adb toolbox mein Smartphone entsperren, wenn ich das Passwort vergessen habe?

adb toolbox kann Sperrbildschirm-PIN, Muster oder Passwort weder wiederherstellen noch umgehen. Android prüft die Bildschirmsperre; auch „Bildschirm entsperren“ in der App erfordert diese Prüfung.

Fragen Sie zuerst den Smartphone-Hersteller nach dem offiziellen Vorgehen für Ihr Modell. [Android-Anleitung zum Entsperren](https://support.google.com/android/answer/7663172)

Empfiehlt der Hersteller ein Zurücksetzen, führen Sie vorher die folgenden Prüfungen durch. Lokale Daten werden gelöscht; anschließend kann die Verifizierung des ursprünglichen Kontos nötig sein.

#### Prüfungen vor dem Zurücksetzen

1. Prüfen Sie vorhandene Backups. Manche Sicherungen erfordern zur Wiederherstellung das frühere Sperrbildschirmpasswort.
2. Prüfen Sie auf einem anderen Gerät, ob Sie sich beim ursprünglichen Konto des Smartphones anmelden können.
3. Haben Sie kürzlich Ihr Google-Passwort geändert, empfiehlt Google, vor dem Zurücksetzen 24 Stunden zu warten.
4. Entscheiden Sie erst nach Prüfung von Backups und Konto, ob Sie nach Herstelleranleitung zurücksetzen möchten. [Vorbereitung auf das Zurücksetzen](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Welche Daten erfasst adb toolbox?

Die App erfasst Nutzungsinformationen wie Seitenaufrufe sowie Berichte über Abstürze oder nicht reagierende Apps, damit wir Fehler untersuchen können.

Die zugehörigen Dienste können außerdem IP-Adresse, Gerätemodell, System- und App-Version verarbeiten oder aus der IP-Adresse eine ungefähre Region ableiten.

Wenn Sie Feedback senden, werden Ihre Eingaben und angehängten Dateien mitgesendet.

Welche Daten Werbe- und andere Drittanbieterdienste verarbeiten, wozu diese Daten verwendet werden und wie Sie uns erreichen, steht in der [Datenschutzerklärung](https://nextaix.com/droidkit/privacy).

<a id="faq-tracking-components"></a>

### Warum melden Prüfprogramme „Tracking-Komponenten“?

Prüfprogramme können Komponenten für Werbung, Nutzungsstatistiken und Fehlerdiagnose als „Tracking-Komponenten“ einstufen.

**Werbekomponenten**: Laden Anzeigen und zeigen sie an.

**Nutzungsstatistiken**: Zeigen, wie Seiten und Funktionen verwendet werden.

**Fehlerdiagnose**: Hilft dabei, Abstürze und eingefrorene oder nicht reagierende Apps zu untersuchen.

Informationen zur Datenverarbeitung finden Sie in der [Datenschutzerklärung von adb toolbox](https://nextaix.com/droidkit/privacy) und den [Firebase-Hinweisen zu Abstürzen und ANRs](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### Ist adb toolbox Schadsoftware?

adb toolbox ist ein Debugging-Werkzeug zur Verwaltung autorisierter Android-Geräte. Wenn Sie Zweifel an Ihrer installierten Version haben, prüfen Sie zuerst die Installationsquelle.

1. Öffnen Sie „Einstellungen → Apps → adb toolbox → App-Info“ und prüfen Sie Installationsquelle oder „App-Details“.
2. Vergleichen Sie Entwickler- und App-Angaben mit der offiziellen Store-Seite. [Offizielle Store-Seite von adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### Kann adb toolbox fremde Smartphones überwachen?

Die App bietet keine versteckte Überwachung. Holen Sie vor einer Verbindung die Zustimmung des Eigentümers ein. Aktivieren Sie anschließend auf dem Zielsmartphone Debugging und erlauben Sie dort die Verbindung.

<a id="faq-unauthorized-access"></a>

### Kann adb toolbox in fremde Geräte eindringen?

adb toolbox kann fremde Bildschirmsperren und Kontoverifizierungen nicht umgehen. Vor einer Verbindung muss Debugging auf dem Smartphone erlaubt werden. Haben Sie das Passwort Ihres eigenen Smartphones vergessen, wenden Sie sich an den Hersteller.
