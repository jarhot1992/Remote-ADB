<a id="tutorial-automotive"></a>

# Ein Android-Autosystem verbinden

Verbinden Sie ein Android-Autosystem, das ADB-Netzwerk-Debugging unterstützt, mit dem Smartphone-Hotspot. Tragen Sie die Verbindungsdaten in adb toolbox ein, wählen Sie das Autosystem aus und prüfen Sie die Verbindung im Terminal.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Vorbereitung](#preparation-title)
- [Autosystem mit dem Smartphone-Hotspot verbinden](#section-1)
- [Debugging aktivieren und verbinden](#section-2)
- [Verbindung überprüfen](#connection-check)

Bedienen Sie die App erst nach dem Parken. Unterstützt das Autosystem Netzwerk-Debugging, verbinden Sie es mit Ihrem Smartphone-Hotspot und wählen Sie es nach dem Verbinden in adb toolbox aus. Ein vom Autosystem im „Terminal“ zurückgegebener Ordnerpfad bestätigt die Verbindung.

<a id="preparation-title"></a>

## Vorbereitung

- Prüfen Sie zuerst anhand der Herstellerangaben, ob das Autosystem Netzwerk-Debugging unterstützt. Bietet es nur einen Schalter für „USB-Debugging“, fragen Sie zuerst den Fahrzeughersteller, ob eine Verbindung über das Netzwerk möglich ist.
- Sobald das Autosystem mit dem Hotspot verbunden ist, müssen Sie dort auch den Debugging-Schalter aktivieren.
- Bietet das Autosystem einen Kopplungscode, lesen Sie dort Adresse, Ports und Code ab und geben Sie die Angaben auf dem Smartphone nach den [Schritten zur manuellen Kopplung](remote-connection.md#section-2) ein. Erlaubt der Hersteller eine direkte Verbindung über IP-Adresse und Port, folgen Sie den Schritten unten.

Die Einstellungen können je nach Systemversion abweichen. Verwenden Sie für IP-Adresse, Port und Kopplungscode immer die Angaben auf dem Zielgerät.

<a id="section-1"></a>

## Autosystem mit dem Smartphone-Hotspot verbinden

1. Aktivieren Sie den WLAN-Hotspot auf dem Smartphone.

2. Wählen Sie in den Netzwerkeinstellungen des Autosystems den Smartphone-Hotspot aus, geben Sie das Passwort ein und stellen Sie die Verbindung her.


<a id="section-2"></a>

## Debugging aktivieren und verbinden

1. Aktivieren Sie nach Herstelleranleitung Netzwerk-Debugging mit Unterstützung für direkte Verbindungen.

2. Sobald das Autosystem mit dem Smartphone-Hotspot verbunden ist, lesen Sie seine IP-Adresse in den Netzwerkeinstellungen des Autosystems ab. Verwenden Sie den Verbindungsport aus den Einstellungen des Autosystems oder den Herstellerangaben. Häufig ist dies Port 5555.

3. Tippen Sie in adb toolbox unter „Geräte“ auf „Neues Gerät hinzufügen“, wählen Sie „Remote-Verbindung“ und „Universelle Methode“ und tippen Sie auf „Weiter“.

4. Deaktivieren Sie in adb toolbox „Pairing-Code“.

5. Geben Sie IP-Adresse und Verbindungsport des Autosystems ein.

   ![Tragen Sie die IP-Adresse und den Verbindungsport des Autosystems ein.](../assets/tutorials/t20.webp)

   Tragen Sie die IP-Adresse und den Verbindungsport des Autosystems ein.

6. Tippen Sie auf „Verbinden“.

7. Wenn auf dem Autosystem eine Debugging-Autorisierungsabfrage erscheint, wählen Sie dort „Zulassen“.

   Lässt sich weiterhin keine Verbindung herstellen, prüfen Sie zuerst, ob das Autosystem noch mit dem Smartphone-Hotspot verbunden ist. Kontrollieren Sie dann seine aktuelle IP-Adresse und den vom Hersteller angegebenen Port. Wird eine fehlende Berechtigung gemeldet, fragen Sie den Fahrzeughersteller oder Administrator, ob Debugging für dieses Modell freigegeben ist.


### Entwickleroptionen am Autosystem lassen sich trotz wiederholtem Antippen der Build-Nummer nicht öffnen

Manche Android-Automotive-OS-Systeme benötigen eine Freigabe des Fahrzeugherstellers für die Entwickleroptionen.

1. Prüfen Sie in den Herstellerangaben, ob dieses Fahrzeugmodell Entwickleroptionen oder ADB einschränkt.
2. Ist Debugging nur autorisiertem Personal erlaubt, fragen Sie den Hersteller oder einen autorisierten Servicepartner nach Unterstützung.

- [Android Automotive: Debugging mit Herstellerfreigabe](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Verbindung überprüfen

1. Kehren Sie in adb toolbox zu „Geräte“ zurück und prüfen Sie, ob das Autosystem „Verbunden“ anzeigt.
2. Tippen Sie rechts neben dem Autosystem auf das Zahnrad, wählen Sie „Dieses Gerät auswählen“ und warten Sie auf „Gerät ausgewählt“.
3. Öffnen Sie „Terminal“ und tippen Sie unter „Geräteliste“ auf die Terminalkarte mit dem Namen dieses Geräts. Ist bereits ein Terminal dafür geöffnet, wechseln Sie zu dessen Tab. Geben Sie `pwd` ein und senden Sie den Befehl. Ein angezeigter Ordnerpfad, auch nur `/`, bestätigt, dass das Terminal dieses Geräts reagiert.
4. Liefert der Befehl kein Ergebnis, siehe [Verbunden, aber Befehle funktionieren nicht](FAQ.md#faq-command-not-working).
