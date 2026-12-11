<a id="tutorial-open-wireless-debugging"></a>

# Attivare il debug wireless dal computer (Android 5.0 e successivi)

Usa Open Wireless Debugging e un cavo USB dati per attivare la porta fissa 5555 sui telefoni con Android 5.0 o successivo che supportano ADB, poi connettiti da adb toolbox.

[README](../../../README.md) · [Centro assistenza](README.md) · [Domande frequenti](FAQ.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Sezioni della guida

- [Prima di iniziare](#preparation-title)
- [Scarica l'app ed estrai l'archivio](#download)
- [Attiva il debug USB sul telefono](#prepare-phone)
- [Attiva il debug wireless dal computer](#run-tool)
- [Connetti il telefono con adb toolbox](#connect-in-adb-toolbox)
  - [Connettere il proprio telefono](#connect-own-phone)
  - [Connettere un altro telefono](#connect-another-phone)
- [Verificare la connessione](#connection-check)
- [Domande frequenti](#common-problems)
  - [Il computer non apre l'app o non riconosce il telefono](#computer-usb-problems)
  - [Il debug wireless non si attiva](#enable-problems)
  - [Il debug è attivo, ma la connessione non riesce o si interrompe](#connection-problems)
  - [Dispositivi particolari](#device-debugging-restrictions)

Collega prima il telefono al computer con un cavo USB dati, poi attiva la porta ADB `5555` con Open Wireless Debugging. Dopo aver scollegato il cavo, puoi connettere il telefono da adb toolbox. Il telefono deve usare Android 5.0 o successivo, supportare ADB e consentire l'attivazione del debug USB.

1. [Scegli la versione per il computer](#download), scarica Open Wireless Debugging ed estrai l'archivio.

   [Scarica v1.0.6 da GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Apri il progetto GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Collega il telefono con un cavo USB dati, [attiva il debug USB e autorizza il computer](#prepare-phone).

3. Quando compare «Ready» in «USB devices», seleziona il telefono e fai clic su «Enable wireless debugging». Attendi la conferma di attivazione nell'app prima di scollegare il cavo.

4. In adb toolbox scegli se [connettere il tuo telefono](#connect-own-phone) o [un altro telefono](#connect-another-phone) e inserisci `5555` come porta.


adb toolbox richiede Android 7.0 o successivo. Per connettere un telefono con Android 5 o 6, installa adb toolbox su un altro telefono e segui i [passaggi di connessione remota](#connect-another-phone).

<a id="preparation-title"></a>

## Prima di iniziare

- Prepara un computer e un cavo USB che consenta di trasferire file.
- Mantieni il telefono sbloccato e controlla le richieste di autorizzazione al debug USB.

<a id="download"></a>

## Scarica l'app ed estrai l'archivio

1. Per Windows scegli x64. Su Mac scegli la versione per chip Apple o Intel in base al processore; su Linux scegli x64 o ARM64. Dopo il download, estrai tutti i file del pacchetto ZIP o .tar.xz nella stessa cartella.


[Scarica v1.0.6 da GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Apri il progetto GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Scarica v1.0.6 dal sito ufficiale

- [Scarica per Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Per computer x64 con Windows 10 e 11. Su Windows 11 ARM64 puoi provare la modalità di compatibilità x64. · 17.0 MiB

  Estrai l'archivio e apri `Open Wireless Debugging.exe`

- [Scarica per macOS con chip Apple](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Per Mac con chip Apple e macOS 12 o successivo. · 13.6 MiB

  Estrai l'archivio e apri `Open Wireless Debugging.app`

- [Scarica per macOS Intel](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Per Mac Intel con macOS 12 o successivo. · 14.8 MiB

  Estrai l'archivio e apri `Open Wireless Debugging.app`

- [Scarica per Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Richiede un ambiente desktop Linux, GTK 3 e l'autorizzazione ad accedere ai dispositivi USB. · 10.5 MiB

  Estrai l'archivio e apri `open-wireless-debugging`

- [Scarica per Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Richiede un ambiente desktop Linux, GTK 3 e l'autorizzazione ad accedere ai dispositivi USB. · 9.2 MiB

  Estrai l'archivio e apri `open-wireless-debugging`

<a id="prepare-phone"></a>

## Attiva il debug USB sul telefono

1. Apri «Impostazioni → Informazioni sul telefono» e cerca «Numero build» (Build number), chiamato «Numero di build» su alcuni telefoni. Sui Samsung Galaxy si trova di solito in «Informazioni sul telefono → Informazioni software → Versione build». Se non lo trovi, cerca «Numero build» nelle impostazioni.

   ![«Numero build» (Build number) si trova in fondo alla pagina Informazioni sul telefono.](../assets/tutorials/t2.webp)

   «Numero build» (Build number) si trova in fondo alla pagina Informazioni sul telefono.

2. Tocca «Numero build» sette volte di seguito e inserisci il PIN o la password del blocco schermo quando richiesto. Quando compare «Ora sei uno sviluppatore» o un messaggio simile, torna nelle impostazioni.

3. Torna in «Impostazioni» e apri «Opzioni sviluppatore» (Developer options). Questa voce si trova di solito in «Sistema»; puoi anche cercarla direttamente nelle impostazioni.

   ![Apri «Opzioni sviluppatore» (Developer options) in «Sistema».](../assets/tutorials/t3.webp)

   Apri «Opzioni sviluppatore» (Developer options) in «Sistema».

4. Scorri fino a «Debug» e attiva «Debug USB» (USB debugging). Quando compare la richiesta di conferma, tocca «Ok».

   ![L'interruttore «Debug USB» (USB debugging) nelle opzioni sviluppatore è attivo.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   L'interruttore «Debug USB» (USB debugging) nelle opzioni sviluppatore è attivo.

5. Sblocca il telefono e collegalo al computer con un cavo USB dati. Sul computer apri Open Wireless Debugging dalla cartella appena estratta.

6. Quando il telefono chiede «Consentire debug USB?» e mostra l'impronta della chiave RSA del computer, verifica che si tratti del computer appena collegato e tocca «Consenti».

   Se hai già autorizzato questo computer, il telefono potrebbe non chiedertelo di nuovo. Se il telefono non compare nell'elenco o viene ancora richiesta l'autorizzazione, consulta i [controlli quando il computer non riconosce il telefono](#computer-usb-problems).


- Se la connessione non è ancora attiva, puoi [controllare l'autorizzazione USB e lo stato della connessione](usb-debugging.md#connection-check).
- Se l'interruttore Debug USB manca o non è selezionabile, [cerca le impostazioni di debug per marca](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Attiva il debug wireless dal computer

1. Avvia l'app dalla cartella estratta. Su Windows apri `Open Wireless Debugging.exe`, su macOS apri `Open Wireless Debugging.app`, su Linux esegui `open-wireless-debugging`. Per l'autorizzazione sul telefono, segui i passaggi per [attivare il debug USB e autorizzare il computer](#prepare-phone).

   ![L'app mostra «Plug in your Android device» mentre attende la connessione USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   L'app mostra «Plug in your Android device» mentre attende la connessione USB.

2. Trova il telefono in «USB devices» (Dispositivi USB). Attendi «Ready» (Pronto), seleziona il telefono e fai clic su «Enable wireless debugging» (Attiva debug wireless). Se sono collegati più telefoni, seleziona solo quelli su cui vuoi attivarlo.

   Se il telefono non passa a «Ready», consulta i [controlli quando il computer non riconosce il telefono](#computer-usb-problems).

   ![Dopo aver selezionato il telefono, fai clic su «Enable wireless debugging» in basso a destra.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Dopo aver selezionato il telefono, fai clic su «Enable wireless debugging» in basso a destra.

3. Quando compare «Enabling…», non scollegare il cavo dati: attendi la conferma di attivazione sul computer.

   ![«Enabling…» indica che il debug wireless è in fase di attivazione.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   «Enabling…» indica che il debug wireless è in fase di attivazione.

4. Quando accanto al telefono compare in verde «Wireless debugging is on», puoi scollegare il cavo dati. Alcune versioni mostrano «Wireless debugging enabled».

   Poi usa adb toolbox per [connettere il tuo telefono](#connect-own-phone) o [un altro telefono](#connect-another-phone).

   ![L'IP e la porta del telefono compaiono sotto il messaggio verde.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   L'IP e la porta del telefono compaiono sotto il messaggio verde.


<a id="connect-in-adb-toolbox"></a>

## Connetti il telefono con adb toolbox


<a id="connect-own-phone"></a>

### Connettere il proprio telefono

1. Apri adb toolbox sul telefono su cui hai appena attivato il debug wireless. In «Dispositivi», tocca «Aggiungi nuovo dispositivo» e scegli «Connessione locale».

2. Scegli «Metodo universale» e tocca «Continua». Se compare la «Guida per principianti», tocca «Ok» e scorri all'inizio della pagina. Disattiva «Codice di abbinamento» (Pairing code).

3. Inserisci `127.0.0.1` come IP e `5555` come porta di connessione, poi tocca «Connetti». Per connettere il tuo telefono non serve attivare il Wi-Fi.


<a id="connect-another-phone"></a>

### Connettere un altro telefono

1. Collega prima i due telefoni allo stesso Wi-Fi.

2. Nell'app per computer, annota l'IP dell'altro telefono. Se non compare, controllalo nelle impostazioni Wi-Fi di quel telefono.

3. Sul tuo telefono apri adb toolbox, vai in «Dispositivi», tocca «Aggiungi nuovo dispositivo» e scegli «Connessione remota».

4. Scegli «Metodo universale» e tocca «Continua». Se compare la «Guida per principianti», tocca «Ok» e scorri all'inizio della pagina. Disattiva «Codice di abbinamento» (Pairing code).

5. Inserisci l'IP appena annotato in «Indirizzo IP o dominio» (IP address or domain), `5555` in «Porta di connessione» (Connection port), poi tocca «Connetti» (Connect). `192.0.2.10:5555` nell'immagine è un esempio: usa l'IP reale del telefono da connettere.

   ![Inserisci l'IP dell'altro telefono e 5555 come porta di connessione.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Inserisci l'IP dell'altro telefono e 5555 come porta di connessione.


<a id="connection-check"></a>

## Verificare la connessione

1. Torna nella pagina «Dispositivi» di adb toolbox e verifica che il telefono mostri «Connesso».

2. Tocca l'ingranaggio a destra del nome del telefono, poi «Seleziona questo dispositivo». Quando compare «Dispositivo selezionato», apri il terminale.

3. Apri «Terminale» e tocca la scheda con il nome di questo dispositivo in «Elenco dispositivi». Se il terminale del dispositivo è già aperto, passa alla sua scheda. Inserisci `pwd` e invia. Se compare un percorso di cartella, anche solo `/`, il terminale del dispositivo risponde.

   Se il comando non restituisce risultati, segui i controlli per [connessione attiva ma comandi non funzionanti](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Domande frequenti


<a id="computer-usb-problems"></a>

### Il computer non apre l'app o non riconosce il telefono

#### Il Mac non riesce a verificare lo sviluppatore

1. Prova prima ad aprire l'app, poi vai in «Impostazioni di Sistema → Privacy e sicurezza», fai clic su «Apri comunque» e conferma. Se il Mac è gestito dalla tua organizzazione, puoi contattare l'amministratore.

- [Istruzioni Apple per aprire un'app](https://support.apple.com/102445)

#### Il telefono non compare nell'elenco o viene chiesto di consentire il debug USB

1. Sblocca prima il telefono e verifica che Debug USB sia attivo. Se compare «Consenti debug USB», tocca «Consenti».
2. Se il telefono non compare ancora, scollega e ricollega il cavo dati. Puoi anche provare un altro cavo che consenta di trasferire file o un'altra porta USB.


#### Windows non riconosce ancora il telefono o Linux segnala l'assenza di autorizzazioni USB

1. Su Windows installa il [driver USB del produttore del telefono](https://developer.android.com/studio/run/oem-usb). Windows su ARM richiede un driver compatibile con ARM64.
2. Se Linux segnala un problema di autorizzazioni USB, segui i [passaggi Android per configurare il debug USB](https://developer.android.com/studio/run/device#setting-up) e concedi all'account attuale del computer l'accesso USB.
3. Dopo aver installato il driver o configurato le autorizzazioni, scollega e ricollega il cavo dati e riapri l'app.


#### L'elenco dei dispositivi si aggiorna continuamente o il telefono scompare all'improvviso

1. Se sul computer sono aperti altri strumenti di debug per telefoni, chiudili prima di riaprire Open Wireless Debugging. Se il telefono continua a disconnettersi, controlla gli aggiornamenti degli strumenti di debug sul computer.


<a id="samsung-older-adb-detection"></a>

#### Una vecchia versione di ADB sul computer non riconosce il telefono Samsung

1. Se lo strumento di debug sul computer include ADB, aggiorna prima lo strumento e riprova. Se hai installato Google Platform-Tools separatamente, aggiorna alla versione 36.0.2 o successiva.

- [Note di rilascio di Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### Il debug wireless non si attiva

#### Il pulsante di attivazione non è selezionabile

1. Se compare «Enabling…», attendi il completamento. Se il pulsante non è ancora selezionabile, verifica di aver selezionato un telefono che mostra «Ready».


#### L'attivazione fallisce dopo il clic sul pulsante

1. Leggi prima l'errore accanto al dispositivo. Se manca l'autorizzazione, tocca «Consenti» sul telefono. Se la connessione è stata interrotta, scollega e ricollega il cavo dati.
2. Poi fai clic su «Retry» (Riprova) accanto al dispositivo. Se l'operazione fallisce su più telefoni, fai clic su «Retry failed devices» (Riprova sui dispositivi con errori) per riprovare insieme.
3. Sui telefoni con Android 11 o successivo che offrono «Debug wireless» nelle impostazioni, puoi anche [eseguire l'associazione direttamente sul telefono](local-connection.md).


<a id="connection-problems"></a>

### Il debug è attivo, ma la connessione non riesce o si interrompe

#### Il computer conferma l'attivazione, ma adb toolbox non si connette

1. Per il tuo telefono, controlla indirizzo e porta seguendo i [passaggi di connessione locale](#connect-own-phone) e verifica che «Codice di abbinamento» sia disattivato.
2. Per un altro telefono, controlla il suo IP e la porta seguendo i [passaggi di connessione remota](#connect-another-phone). Collega i due telefoni allo stesso Wi-Fi. Le reti ospiti possono impedire la comunicazione tra dispositivi.


<a id="after-restart"></a>

#### Il telefono è stato riavviato o ha cambiato Wi-Fi

1. Dopo il riavvio del telefono, di solito devi ricollegarlo al computer con un cavo USB dati e usare la stessa app per [riattivare il debug wireless](#run-tool).
2. Se è cambiato solo il Wi-Fi, collega prima i due telefoni alla stessa rete, poi riconnettiti usando il nuovo IP dell'altro telefono e la porta precedente. Se la porta fissa è ancora attiva, non serve riattivarla dal computer.


<a id="device-debugging-restrictions"></a>

### Dispositivi particolari

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Dopo l'aggiornamento del Chromebook non trovo «Sviluppa app Android»

1. Controlla gli aggiornamenti in «Impostazioni → Informazioni su ChromeOS», poi cerca «Sviluppa app Android» nelle impostazioni dell'ambiente di sviluppo Linux.


<a id="managed-chromebook-adb"></a>

#### ADB non si attiva su un Chromebook gestito da una scuola o un'azienda

1. Se il Chromebook è gestito da una scuola o un'azienda, chiedi all'amministratore se è possibile attivare il debug ADB.

- [Limitazioni del debug ADB su ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Un altro computer non trova il Chromebook tramite USB

1. Cerca prima il modello del Chromebook nell'elenco dei dispositivi supportati per verificare se consente il debug USB e quale porta usare per il cavo. Se devi passare alla rete, segui i passaggi di ChromeOS per il debug di rete.

- [Modelli e porte per il debug USB di Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Passaggi di ChromeOS per il debug di rete](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### Il computer si connette a Waydroid, ma il telefono no

1. Con la rete predefinita di Waydroid, il telefono non può accedere direttamente all'IP mostrato. Connettiti dal computer Linux su cui è in esecuzione Waydroid seguendo i [passaggi ufficiali Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid).

- [Passaggi ufficiali Waydroid per la connessione ADB](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Se non trovi l'interruttore di debug o non riesci a connetterti con il codice di associazione, cerca il tuo modello nelle [limitazioni di debug dei dispositivi](device-debugging-restrictions.md).
- Se la connessione funziona ma un comando segnala autorizzazioni insufficienti, consulta [cosa fare per Permission denied](FAQ.md#faq-permission-denied).
