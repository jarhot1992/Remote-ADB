<a id="tutorial-usb-debugging"></a>

# USB-Debugging auf Android aktivieren

Finden Sie Build-Nummer und Entwickleroptionen, aktivieren Sie USB-Debugging und autorisieren Sie Ihren Computer. Mit vollständigen Screenshots und Hilfe bei fehlender Autorisierung oder Geräteerkennung.

[README](../../../README.md) · [Hilfe-Center](README.md) · [Häufige Fragen](FAQ.md) · [Anleitungen](tutorials.md) · [Languages](../README.md)

## Abschnitte der Anleitung

- [Vorbereitung](#preparation-title)
- [Entwickleroptionen aktivieren](#enable-developer-options)
- [USB-Debugging aktivieren](#turn-on-usb-debugging)
- [Computer verbinden und autorisieren](#authorize-computer)
- [Verbindung überprüfen](#connection-check)
- [USB-Debugging-Probleme beheben](#troubleshoot-usb-debugging)

Um ein Android-Smartphone vom Computer per ADB zu bedienen, aktivieren Sie zuerst USB-Debugging und autorisieren Sie anschließend den Computer.

<a id="preparation-title"></a>

## Vorbereitung

- Ein USB-Kabel zur Datenübertragung.
- Ein Android-Smartphone und ein vertrauenswürdiger Computer.

<a id="enable-developer-options"></a>

## Entwickleroptionen aktivieren

1. Öffnen Sie „Einstellungen → Über das Telefon“ und suchen Sie nach der Build-Nummer (Build number, interne Versionsnummer). Bei Samsung Galaxy steht sie meist unter „Telefoninfo → Softwareinformationen → Buildnummer“. Finden Sie den Eintrag nicht, suchen Sie in den Einstellungen nach „Build-Nummer“.

   ![„Build number“ (Build-Nummer) steht unten auf der Seite „Über das Telefon“.](../assets/tutorials/t2.webp)

   „Build number“ (Build-Nummer) steht unten auf der Seite „Über das Telefon“.

2. Tippen Sie siebenmal auf „Build-Nummer“ und geben Sie bei Aufforderung Ihre Sperrbildschirm-PIN oder Ihr Passwort ein. Nach „Sie sind jetzt Entwickler“ oder einer ähnlichen Meldung kehren Sie zu den Einstellungen zurück.


- Die [offizielle Android-Anleitung zu Entwickleroptionen](https://developer.android.com/studio/debug/dev-options) nennt die Position der Build-Nummer für weitere Modelle.

<a id="turn-on-usb-debugging"></a>

## USB-Debugging aktivieren

1. Kehren Sie zu den Einstellungen zurück und öffnen Sie „Entwickleroptionen“ (Developer options). Der Eintrag befindet sich meist unter „System“. Sie können auch direkt in den Einstellungen danach suchen.

   ![Öffnen Sie unter „System“ die „Developer options“ (Entwickleroptionen).](../assets/tutorials/t3.webp)

   Öffnen Sie unter „System“ die „Developer options“ (Entwickleroptionen).

2. Scrollen Sie nach unten zum Abschnitt „Debugging“ und aktivieren Sie „USB-Debugging“ (USB debugging). Erscheint eine Bestätigungsabfrage, tippen Sie auf „OK“.

   ![Der Schalter „USB debugging“ (USB-Debugging) in den Entwickleroptionen ist aktiviert.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Der Schalter „USB debugging“ (USB-Debugging) in den Entwickleroptionen ist aktiviert.


<a id="authorize-computer"></a>

## Computer verbinden und autorisieren

1. Entsperren Sie das Smartphone und verbinden Sie es über ein USB-Datenkabel mit dem Computer. Öffnen Sie dort Open Wireless Debugging. Bei bereits installiertem ADB können Sie auch `adb devices` im Terminal ausführen.

2. Wenn „USB-Debugging zulassen?“ mit dem RSA-Fingerabdruck des Computers erscheint, prüfen Sie, ob es der gerade verbundene Computer ist, und tippen Sie auf „Zulassen“.


<a id="connection-check"></a>

## Verbindung überprüfen

1. Suchen Sie das Smartphone in Open Wireless Debugging unter „USB devices“ (USB-Geräte). „Ready“ (Bereit) bestätigt eine funktionierende USB-Verbindung. Anschließend können Sie [den festen Port 5555 über den Computer aktivieren](open-wireless-debugging.md#run-tool).

2. Mit installierten Android Platform Tools führen Sie `adb devices` aus. Wird der Befehl nicht gefunden, öffnen Sie ein Terminal im Platform-Tools-Ordner. Verwenden Sie in Windows PowerShell `.\adb.exe devices`, unter macOS oder Linux `./adb devices`. `device` neben der Seriennummer bestätigt die Verbindung. Die [offizielle Android-ADB-Dokumentation](https://developer.android.com/tools/adb) erklärt die Zustände der Geräteliste.


<a id="troubleshoot-usb-debugging"></a>

## USB-Debugging-Probleme beheben


- **Schalter fehlt oder ist ausgegraut.** Prüfen Sie zuerst, ob die Entwickleroptionen aktiviert sind, und suchen Sie dann [nach Marke oder System](device-debugging-restrictions.md#device-brands).
- **Keine Autorisierungsabfrage.** Entsperren Sie das Smartphone, öffnen Sie die Computeranwendung und stecken Sie das Kabel neu ein. Bei „Ready“ oder `device` können Sie fortfahren.
- **ADB zeigt `unauthorized`.** Bestätigen Sie die Autorisierungsabfrage auf dem Smartphone mit „Zulassen“. Bleibt der Status unverändert, tippen Sie in den Entwickleroptionen auf „USB-Debugging-Autorisierungen widerrufen“. Dadurch werden die Autorisierungen aller Computer gelöscht. Stellen Sie die Verbindung erneut her und tippen Sie auf „Zulassen“.
- **Computer erkennt das Smartphone nicht.** Verwenden Sie ein anderes USB-Datenkabel oder schließen Sie das Kabel direkt an einen anderen USB-Anschluss des Computers an. Wird das Gerät weiterhin nicht gefunden, prüfen Sie [USB-Treiber und Berechtigungen](open-wireless-debugging.md#computer-usb-problems).
