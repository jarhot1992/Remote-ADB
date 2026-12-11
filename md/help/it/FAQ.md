<a id="faq"></a>

# Domande frequenti

[README](../../../README.md) · [Centro assistenza](README.md) · [Guide](tutorials.md) · [Languages](../README.md)

## Categorie delle domande frequenti

- [Connessione e associazione](#faq-group-connection-and-pairing)
- [Problemi di connessione](#faq-group-connection-troubleshooting)
- [Problemi con l'app e gli strumenti](#faq-group-app-and-tool-troubleshooting)
- [Comandi e autorizzazioni](#faq-group-commands-and-permissions)
- [Recupero dei dati](#faq-group-data-recovery)
- [Usare e conoscere le funzioni](#faq-group-features-and-learning)
- [Privacy e sicurezza](#faq-group-privacy-and-security)

[Limitazioni di debug per dispositivo](device-debugging-restrictions.md)

Trova i passaggi per risolvere i problemi in base al modello Android o al messaggio: debug USB o wireless assente, dispositivo associato ma non connesso, disconnessioni e autorizzazioni insufficienti.

<a id="faq-group-connection-and-pairing"></a>

## Connessione e associazione

<a id="faq-connection-methods"></a>

### Quale dispositivo vuoi connettere?

In adb toolbox apri «Dispositivi → Aggiungi nuovo dispositivo». Per connettere il telefono su cui stai usando adb toolbox, scegli «Connessione locale». Per un altro dispositivo, scegli «Connessione remota». Se vuoi attivare il debug wireless dal computer, prepara un computer e un cavo USB che consenta di trasferire file.

#### Connettere il proprio telefono · Connessione locale

Apri adb toolbox e scegli «Connessione locale» in «Aggiungi nuovo dispositivo».

[Connettere il proprio telefono](local-connection.md#section-1)

##### Shizuku · Consigliato

Per telefoni con Android 11 o successivo che supportano il debug wireless. Apri la finestra con il codice di associazione, abbassa il pannello delle notifiche e inserisci il codice. Non serve un computer.

[Video sull'associazione wireless sul proprio telefono](https://youtube.com/shorts/5k7PbHxuu_8)

##### Metodo universale

Inserisci l'indirizzo e la porta di questo telefono. Per l'associazione manuale, usa lo schermo diviso per tenere aperta la finestra con il codice.

[Video sulla connessione locale con il metodo universale](https://youtube.com/shorts/ePioznkFEVg)

##### Metodo terminale

Inserisci i comandi ADB nel terminale di adb toolbox per connettere il telefono su cui è in esecuzione.

[Video sulla connessione locale dal terminale](https://youtube.com/shorts/PPmwlESYqkw)

#### Connettere un altro dispositivo · Connessione remota

Per connettere un altro telefono, un tablet o un Android TV, collega prima entrambi i dispositivi allo stesso Wi-Fi. Per un sistema Android per auto che supporta il debug di rete, segui la guida per collegarlo all'hotspot del telefono.

[Connettere un altro telefono o tablet](remote-connection.md#section-1)

[Connettere un Android TV o un TV box](android-tv.md#section-1)

[Connettere un sistema Android per auto](automotive.md#section-1)

##### Metodo universale · Consigliato

Inserisci prima l'indirizzo e la porta di connessione dell'altro dispositivo. Se è necessaria l'associazione, inserisci anche la porta e il codice di associazione.

[Video sulla connessione remota con il metodo universale](https://youtube.com/shorts/zF-EuqXL35c)

##### Metodo terminale

Inserisci i comandi ADB nel terminale di adb toolbox per connettere un altro dispositivo.

[Video sulla connessione remota dal terminale](https://youtube.com/shorts/07cEMJ6YHII)

#### Attivare il debug wireless dal computer

Sui telefoni con Android 5.0 o successivo che supportano ADB e consentono di attivare il debug USB, puoi attivare il debug wireless dal computer. Il metodo funziona anche con Android 11 e versioni successive. Attiva prima «Debug USB», poi collega il telefono al computer con un cavo USB che consenta di trasferire file. Quando sul telefono compare la richiesta di autorizzazione, tocca «Consenti». Attendi che il computer confermi l'attivazione, scollega il cavo e connettiti con il «Metodo universale» di adb toolbox. Se il telefono da connettere usa Android 5 o 6, esegui adb toolbox su un altro telefono con Android 7.0 o successivo.

[Attivare il debug wireless dal computer](open-wireless-debugging.md#download)

**Porta di associazione e porta di connessione:** la porta e il codice di associazione si trovano nella finestra «Associa il dispositivo con un codice di associazione». Quando usi il debug wireless del sistema, l'IP e la porta di connessione si trovano nella pagina principale di «Debug wireless». Inserisci i dati nei rispettivi campi: non usare la porta di associazione come porta di connessione.

**Non trovi il debug wireless:** cerca l'interruttore in «Opzioni sviluppatore». Se il telefono non lo offre, puoi attivare il debug dal computer. Per un televisore, segui la guida Android TV per verificare se supporta il debug di rete.

**Associazione riuscita, ma il dispositivo non si connette:** se usi il debug wireless del sistema, controlla che sia ancora attivo e rileggi la porta di connessione nella pagina principale. Per connettere un altro dispositivo, collega entrambi allo stesso Wi-Fi. Se la rete ospiti impedisce la comunicazione tra dispositivi, riprova su un normale Wi-Fi.

<a id="faq-connection-setup"></a>

### Cosa serve prima di connettere un dispositivo?

Cerca prima l'interruttore «Debug wireless» sul dispositivo da connettere. Per un altro telefono, un tablet o un televisore, collega entrambi i dispositivi allo stesso Wi-Fi. Se colleghi il sistema dell'auto all'hotspot del telefono, segui la guida dedicata all'auto.

**Associazione senza computer:** il telefono deve avere Android 11 o successivo e offrire «Debug wireless». Collegalo al Wi-Fi, poi attiva il debug wireless.

Per il tuo telefono, segui i [passaggi per attivare il debug wireless](local-connection.md#section-1).

Per un altro telefono o tablet, consulta le [impostazioni di debug dell'altro dispositivo](remote-connection.md#section-1).

**Attivazione dal computer:** prepara un computer e un cavo USB che consenta di trasferire file. Puoi provare questo metodo sui telefoni con Android 5.0 o successivo che supportano ADB.

Segui prima i [passaggi per attivare il debug USB sul telefono](open-wireless-debugging.md#prepare-phone): collega il telefono al computer e autorizza la connessione. Poi attiva il debug wireless dall'app per computer. Al termine, inserisci l'indirizzo e la porta seguendo i [passaggi di connessione in adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Televisore o sistema per auto:** verifica prima che il dispositivo offra il debug ADB, poi segui i passaggi per quel tipo di dispositivo. Il solo interruttore del debug USB non garantisce la connessione wireless.

[Connettere un Android TV](android-tv.md#section-1)

[Connettere un dispositivo Android per auto](automotive.md)

<a id="faq-local-connection"></a>

### Come connetto il mio telefono?

Sui telefoni con Android 5.0 o successivo che supportano ADB, puoi attivare la porta fissa 5555 dal computer e connetterti senza inserire un codice di associazione. Questo metodo funziona anche con Android 11 e versioni successive. Se nelle impostazioni del telefono è presente «Debug wireless», puoi anche eseguire l'associazione direttamente sul telefono.

#### Senza computer: se il telefono supporta il debug wireless

1. Apri la pagina «Dispositivi» di adb toolbox e tocca «Aggiungi nuovo dispositivo».
2. Scegli «Connessione locale → Shizuku» e tocca «Continua».

Per attivare il debug, concedere le autorizzazioni e inserire il codice di associazione, segui la guida [Connettere il proprio telefono](local-connection.md).

**Attivazione dal computer:** segui prima i [passaggi sul computer](open-wireless-debugging.md#download). Al termine, sui telefoni con Android 7.0 o successivo segui i [passaggi per la connessione locale](open-wireless-debugging.md#connect-own-phone). Per un telefono con Android 5 o 6, usa un altro telefono per la [connessione remota](open-wireless-debugging.md#connect-another-phone).

Se il telefono è già associato ma non si connette, controlla se sotto il suo nome nella pagina «Dispositivi» compare «Modalità di associazione» o «Modalità wireless TCP/IP», poi segui i [passaggi per riconnettere il proprio telefono](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### Come connetto il mio telefono senza computer?

I telefoni con Android 11 o successivo che supportano «Debug wireless» possono connettersi senza computer.

1. Collega prima il telefono al Wi-Fi.
2. Completa l'associazione seguendo la guida [Connettere il proprio telefono](local-connection.md).

Se il telefono usa Android 10 o precedente, oppure non offre l'interruttore «Debug wireless», per la prima attivazione di solito serve un computer. Segui i [passaggi per attivare il debug wireless dal computer](open-wireless-debugging.md#prepare-phone). Dopo la conferma di attivazione puoi scollegare il cavo e connetterti dal telefono.

Se la porta fissa 5555 è ancora attiva, puoi connetterti direttamente [inserendo l'indirizzo e la porta in adb toolbox](open-wireless-debugging.md#connect-own-phone). Dopo il riavvio del telefono, di solito occorre riattivare la porta fissa.

<a id="faq-wireless-pairing-code"></a>

### Dove trovo il codice di associazione e come lo inserisco?

Sul dispositivo da connettere apri «Opzioni sviluppatore → Debug wireless → Associa il dispositivo con un codice di associazione» per vedere il codice a sei cifre. Per connettere il tuo telefono con «Shizuku», abbassa il pannello delle notifiche, espandi «Associazione wireless» e tocca «Inserisci codice di associazione». Per un altro telefono o tablet, tieni aperta la finestra di associazione e inserisci i dati in adb toolbox sul tuo telefono.

Quando il computer conferma che il debug wireless è attivo, disattiva «Codice di abbinamento» in adb toolbox. Inserisci l'indirizzo e la porta seguendo i [passaggi di connessione](open-wireless-debugging.md#connect-in-adb-toolbox).

[Inserire il codice dal pannello delle notifiche](local-connection.md#section-2)

Per un altro telefono o tablet, [inserisci manualmente i dati di associazione](remote-connection.md#section-2).

Per connettere manualmente il tuo telefono, visualizza Impostazioni e adb toolbox a schermo diviso. Se il telefono non supporta lo schermo diviso, usa l'associazione dalle notifiche.

Per connettere un altro telefono, lascia visibile il codice su quel telefono. Inserisci i dati di associazione sul tuo: non serve lo schermo diviso.

#### Connettere il proprio telefono a schermo diviso

1. In adb toolbox scegli «Connessione locale → Metodo universale» e tocca «Continua».
2. Attiva «Codice di abbinamento» e disattiva «Abilita TCP/IP 5555 (consigliato)». Questa volta usa la porta di connessione mostrata nella pagina del debug wireless.
3. Visualizza Impostazioni e adb toolbox a schermo diviso, mantenendo entrambe le app sullo schermo.
4. Nella pagina principale del debug wireless del telefono, annota l'IP e la porta di connessione.
5. Apri la finestra con il codice di associazione, annota la porta e il codice e tieni aperta la finestra.
6. In adb toolbox, a schermo diviso, inserisci l'IP, la porta di connessione, la porta di associazione e il codice. Tieni aperta la finestra con il codice nelle impostazioni.
7. Tocca «Abbina». Quando compare «Dispositivo associato. Ora puoi connetterti.», tocca «Connetti».

Quando riapri la finestra di associazione, il codice e la porta potrebbero cambiare. Inserisci i valori attualmente mostrati sul telefono.

<a id="faq-wireless-pairing-port"></a>

### Quale porta devo usare per l'associazione wireless?

La porta di connessione è nella pagina principale di «Debug wireless»; quella di associazione è nella finestra «Associa il dispositivo con un codice di associazione». In entrambi gli indirizzi, la porta è il numero a destra dei due punti.

Se disattivi e riattivi «Debug wireless», la porta di connessione potrebbe cambiare. Per riconnetterti, usa la porta attualmente mostrata nella pagina principale.

**Se hai già attivato la porta fissa 5555:** inserisci `5555` come porta di connessione e disattiva «Codice di abbinamento». Non servono porta e codice di associazione. Consulta l'[esempio di indirizzo da inserire](open-wireless-debugging.md#connect-in-adb-toolbox).

Per un altro telefono o tablet, consulta l'[esempio dei dati di associazione](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Problemi di connessione

<a id="faq-connection-troubleshooting"></a>

### L'associazione wireless riesce ma il telefono non si connette, oppure il computer non lo riconosce: cosa fare?

Se l'associazione è riuscita ma la connessione no, apri la pagina principale di «Debug wireless» sul dispositivo da connettere e controlla l'IP e la porta di connessione attuali. Inseriscili in adb toolbox e tocca «Connetti». Se l'associazione precedente è ancora valida, non serve ripeterla.

**Il computer non riconosce il telefono:** sblocca il telefono, attiva «Debug USB» e tocca «Consenti» quando compare la richiesta di autorizzazione. Ricollegalo al computer con un cavo USB che consenta di trasferire file. Se non compare ancora nell'elenco, segui i [controlli su cavo, driver e autorizzazioni](open-wireless-debugging.md#computer-usb-problems).

#### Non riesco ancora a connettermi

1. Se usi il debug wireless del sistema, verifica prima che sia ancora attivo. Se usavi la porta fissa 5555, dopo il riavvio del telefono di solito occorre riattivarla.
2. Per connettere un altro telefono, un tablet o un televisore, collega entrambi allo stesso Wi-Fi. Se la rete ospiti impedisce la comunicazione tra dispositivi, usa un'altra rete.
3. Se usi il debug wireless del sistema, controlla l'IP e la porta nella pagina principale di «Debug wireless» del dispositivo da connettere. Per la porta fissa 5555, verifica l'indirizzo e la porta seguendo i [passaggi per la connessione con porta fissa](open-wireless-debugging.md#connect-in-adb-toolbox).

**Per passare all'attivazione dal computer:** sui telefoni con Android 5.0 o successivo che supportano ADB, compresi quelli con Android 11 e versioni successive, segui la guida [Attivare il debug wireless dal computer](open-wireless-debugging.md#prepare-phone).

**Se il computer conferma già l'attivazione:** non serve ripetere l'associazione. Controlla il tipo di connessione, l'IP e la porta seguendo i [passaggi di connessione in adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**L'interruttore di debug si disattiva da solo o il debug USB si interrompe in modalità solo ricarica:** cerca il tuo modello nelle [impostazioni dei dispositivi per le interruzioni del debug USB](device-debugging-restrictions.md#usb-debugging).

Se devi ripetere l'associazione, scegli i passaggi per il dispositivo da connettere.

Per il tuo telefono: [associazione dalle notifiche](local-connection.md#section-2).

Per un altro telefono o tablet: [associazione manuale](remote-connection.md#section-2).

Se il tuo telefono è già associato ma non si connette: [riconnettere il proprio telefono](local-connection.md#connection-check).

#### Connesso, ma lo strumento segnala un errore

1. Nella pagina «Dispositivi» di adb toolbox, tocca l'ingranaggio a destra del dispositivo e scegli «Disconnetti».
2. Riconnetti il dispositivo, poi scegli «Seleziona questo dispositivo» dal menu dell'ingranaggio a destra.
3. Riapri lo strumento che mostrava l'errore.

Se l'errore persiste, verifica la presenza di aggiornamenti sul canale da cui hai scaricato l'app, poi riaprila. Se l'hai installata da Google Play, controlla la [pagina di adb toolbox su Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

La disinstallazione può cancellare i dati dell'app. Prima di reinstallarla, salva file e configurazioni e verifica che l'app sia ancora disponibile sul canale da cui l'avevi scaricata.

<a id="faq-unauthorized-device"></a>

### Cosa fare se ADB mostra `unauthorized`?

`unauthorized` o `$ADB_VENDOR_KEYS` di solito indica che il telefono da connettere non ha ancora autorizzato il debug. Per una connessione USB o con porta fissa, sblocca quel telefono e concedi l'autorizzazione. Per una connessione con codice di associazione, elimina la vecchia associazione su quel telefono e ripetila.

1. Sblocca prima il telefono da connettere. Per la connessione USB, apri Open Wireless Debugging sul computer. Per la connessione con porta fissa, tocca «Connetti» in adb toolbox.
2. Quando sul telefono compare la richiesta di autorizzazione al debug, tocca «Consenti». Dopo aver autorizzato un dispositivo connesso con porta fissa, verifica che nella pagina «Dispositivi» di adb toolbox compaia «Connesso».

Se dopo l'associazione wireless compare ancora un errore di autorizzazione, apri «Debug wireless» sul telefono da connettere, elimina l'associazione di adb toolbox e ripetila.

Per il tuo telefono: [associazione dalle notifiche](local-connection.md#section-2).

Per un altro telefono o tablet: [associazione manuale](remote-connection.md#section-2).

Se il dispositivo risulta ancora non autorizzato, puoi reimpostare la chiave ADB di adb toolbox. Anche gli altri dispositivi che avevano autorizzato questa app potrebbero richiedere una nuova associazione o autorizzazione alla connessione.

#### Reimpostare la chiave

1. Nelle impostazioni di adb toolbox tocca «Reimposta la chiave ADB».
2. Ripeti l'associazione oppure consenti la connessione sul telefono.

<a id="faq-pairing-client-error"></a>

### Cosa fare se il client di associazione non si avvia?

Quando compare questo messaggio, apri «Debug wireless» sul telefono da connettere, visualizza il codice di associazione e tieni aperta la finestra.

1. Per connettere un altro telefono, collega prima entrambi allo stesso Wi-Fi.
2. Sul telefono da connettere, disattiva e riattiva «Debug wireless», poi tocca «Associa il dispositivo con un codice di associazione».
3. Tieni aperta la finestra e riprova con la porta e il codice di associazione attualmente mostrati.

#### Se non ricevi la notifica per associare il tuo telefono

1. Nelle impostazioni di sistema, consenti ad adb toolbox di inviare notifiche.
2. Torna alla schermata della procedura guidata e tocca «Connetti».

Puoi anche scegliere «Metodo universale» e [inserire manualmente i dati di associazione](#faq-wireless-pairing-code).

Se l'associazione continua a non riuscire, verifica la presenza di aggiornamenti sul canale da cui hai scaricato l'app, poi riaprila e riprova. Se l'hai installata da Google Play, controlla la [pagina di adb toolbox su Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Guida Android all'associazione wireless](https://developer.android.com/tools/adb#wireless)

Per il tuo telefono: [associazione locale dalle notifiche](local-connection.md#section-2).

Per un altro telefono o tablet: [associazione manuale dell'altro dispositivo](remote-connection.md#section-2).

Se il codice viene rifiutato subito o la ricerca del servizio di associazione non termina, consulta i [controlli per l'associazione wireless non riuscita](device-debugging-restrictions.md#wireless-pairing).

Se hai un computer, anche sui telefoni con Android 5.0 o successivo puoi passare all'[attivazione del debug wireless dal computer](open-wireless-debugging.md#prepare-phone). Il debug viene attivato via USB; al termine torni in adb toolbox per connetterti, senza ripetere i tentativi di associazione wireless.

<a id="faq-adb-server"></a>

### Cosa fare se il servizio ADB non si avvia o non risponde?

1. Apri la pagina «Dispositivi» di adb toolbox e tocca «Riavvia» nella scheda «Servizio ADB».
2. Attendi che il servizio mostri «In esecuzione», poi connetti il dispositivo.
3. Tocca l'ingranaggio a destra del dispositivo e scegli «Seleziona questo dispositivo».
4. Modifica «Porta servizio ADB» nelle impostazioni solo se l'errore indica esplicitamente che la porta è occupata.

«Porta servizio ADB» è la porta usata da adb toolbox stesso.

Per connettere un telefono o un televisore, inserisci la porta di connessione mostrata su quel dispositivo.

<a id="faq-unstable-connection"></a>

### Cosa fare se la connessione ADB è instabile?

#### Se usi il normale debug wireless

1. Controlla prima che il telefono sia ancora connesso al Wi-Fi e che «Debug wireless» sia attivo.
2. Dopo aver cambiato Wi-Fi o riattivato il debug wireless, controlla di nuovo l'IP e la porta di connessione nella pagina principale e inseriscili in adb toolbox.

**Se la porta fissa 5555 è già attiva:** per il tuo telefono continua a usare `127.0.0.1:5555`. Per un altro telefono, dopo un cambio di rete controlla di nuovo il suo IP, mantenendo `5555` come porta.

#### La connessione si interrompe solo con lo schermo bloccato o con l'app in background

1. Nelle impostazioni di adb toolbox tocca «Ignora ottimizzazione batteria» e consenti all'app di funzionare in background.
2. Se il sistema offre impostazioni separate per le app in background, consenti ad adb toolbox di funzionare in background, poi riconnettiti.

Quando connetti il tuo telefono, dopo aver attivato TCP/IP 5555 puoi disattivare il Wi-Fi. [Attivare la porta fissa per la connessione locale](local-connection.md#tcpip-on-pairing).

Dopo il riavvio del telefono, di solito occorre riattivare la porta fissa. Se l'hai attivata dal computer, segui i [passaggi per riattivarla dopo il riavvio](open-wireless-debugging.md#after-restart); se l'hai attivata con l'associazione dalle notifiche, segui i [passaggi per ripristinare la connessione dopo il riavvio](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### Cosa fare se il dispositivo non si connette o un comando non restituisce risultati?

#### Rimane su «Connessione...»

1. Se hai usato un codice di associazione, verifica che «Debug wireless» sia attivo e controlla l'IP e la porta di connessione nella pagina principale. Se usi una porta fissa, verifica che sia ancora attiva. Dopo il riavvio del telefono, di solito occorre riattivarla.
2. Per un altro telefono, verifica che entrambi siano connessi allo stesso Wi-Fi, poi riprova la connessione.

#### Connesso, ma il comando non restituisce risultati

1. Apri «Terminale» e trova una finestra in cui non siano in esecuzione altri comandi.
2. Inserisci `pwd` per vedere il percorso della cartella corrente.

**Compare il percorso della cartella:** la connessione funziona. Il comando precedente potrebbe essere ancora impegnato nell'elaborazione di file o dati.

**Non compare alcun risultato:** riconnettiti seguendo i [passaggi per i comandi che non funzionano a connessione attiva](#faq-command-not-working), poi riprova.

I comandi che esaminano molti file o producono molto output possono richiedere un po' di tempo. I comandi come i log in tempo reale rimangono in esecuzione e vanno fermati manualmente.

<a id="faq-multiple-devices"></a>

### Come scelgo il dispositivo se vengono rilevati più dispositivi o emulatori?

Apri «Dispositivi» e tocca «Seleziona questo dispositivo» accanto al telefono, al televisore o all'emulatore da usare. Quando compare «Dispositivo selezionato», torna allo strumento o al terminale per continuare.

1. Apri la pagina «Dispositivi» di adb toolbox. Se il dispositivo da connettere non è nell'elenco, tocca «Aggiorna elenco dispositivi».
2. Trova il dispositivo da usare, tocca l'ingranaggio a destra e scegli «Seleziona questo dispositivo».
3. Quando compare «Dispositivo selezionato», torna al terminale e inserisci il comando.

Se inserisci direttamente comandi ADB, per esempio nel terminale del computer, usa il numero di serie per specificare il dispositivo.

[Esempi di comandi per scegliere un dispositivo](#r7-adb-设备选择命令) · [Documentazione Android ADB](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Comandi ADB per scegliere un dispositivo

Per attivare solo TCP/IP 5555, puoi usare [Open Wireless Debugging](open-wireless-debugging.md): apri l'app, seleziona il telefono e fai clic su «Enable wireless debugging». Non occorre installare ADB separatamente. Sotto trovi esempi per scegliere manualmente un dispositivo.

Esegui i comandi seguenti sul computer. Se non hai ancora ADB, scarica il pacchetto adatto al sistema del computer dalla [pagina ufficiale Platform-Tools](https://developer.android.com/tools/releases/platform-tools), poi estrailo.

Apri la cartella `platform-tools` estratta e avvia un terminale al suo interno.

In Windows PowerShell, sostituisci `adb` all'inizio del comando con `.\adb`; su macOS/Linux usa `./adb`. Lascia invariati i parametri successivi.

1. Inserisci il comando seguente per visualizzare l'elenco dei dispositivi.

   ```sh
   adb devices
   ```

   Nell'elenco seguente ci sono un telefono, un televisore e un emulatore. Usa gli identificativi mostrati sul tuo computer.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Trova il dispositivo da usare e copia l'identificativo nella prima colonna. `device` nella seconda colonna indica che è connesso. Nell'esempio sopra:

   `R58N123ABCD`: telefono connesso tramite cavo USB.

   `192.168.1.50:5555`: televisore connesso via Wi-Fi.

   `emulator-5554`: emulatore Android sul computer.

   Usa gli identificativi e le porte mostrati nel tuo elenco dei dispositivi.

3. Sotto trovi un esempio per il telefono e uno per il televisore. Sostituisci l'identificativo dopo `-s` con quello appena copiato, poi esegui il comando.

   Vedere la versione di Android del telefono

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Vedere la versione di Android del televisore

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Controlla il numero di versione restituito dal comando.

   Esempio di output (non occorre inserirlo):

   ```text
   14
   ```

   L'output `14` indica che il dispositivo selezionato usa Android 14. Il tuo dispositivo potrebbe mostrare un'altra versione.

`-s` specifica il dispositivo solo per quel comando. Anche nei comandi successivi devi includere `-s identificativo_dispositivo`.

Se l'elenco mostra `unauthorized`, il dispositivo non è ancora autorizzato. Segui prima i [passaggi per autorizzare il dispositivo](#faq-unauthorized-device).

Se l'elenco mostra `offline`, la connessione presenta un problema. Riconnettiti seguendo i [controlli per i problemi di connessione](#faq-connection-troubleshooting).

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problemi con l'app e gli strumenti

<a id="faq-app-not-working"></a>

### Cosa fare se adb toolbox non si apre o non funziona?

#### L'app non si apre o si chiude inaspettatamente

1. Verifica la presenza di aggiornamenti sul canale da cui hai scaricato l'app. Se l'hai installata da Google Play, apri la [pagina di adb toolbox su Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Riapri l'app.

Se l'app non si apre neppure dopo l'aggiornamento, puoi provare a reinstallarla. La disinstallazione può cancellare i dati dell'app: salva prima i file e le impostazioni che ti servono e verifica che l'app sia ancora disponibile sul canale da cui l'avevi scaricata.

#### L'app si apre, ma gli strumenti non funzionano

1. Apri «Dispositivi» e verifica che il dispositivo da usare mostri «Connesso».
2. Se il dispositivo non è connesso, controlla le impostazioni di debug, l'IP e la porta seguendo i [preparativi per la connessione](#faq-connection-setup).
3. Tocca l'ingranaggio a destra del dispositivo e scegli «Seleziona questo dispositivo».
4. Se l'errore riguarda un solo strumento, segui i [controlli per gli errori di un singolo strumento](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### Il dispositivo mostra «Connesso», ma gli strumenti non si aprono: cosa fare?

Nella pagina «Dispositivi», apri il menu dell'ingranaggio accanto al telefono o al televisore connesso e tocca «Seleziona questo dispositivo». Attendi «Dispositivo selezionato», poi apri lo strumento. Se non si apre ancora, riconnetti il dispositivo e riprova.

1. Nella pagina «Dispositivi» di adb toolbox, tocca l'ingranaggio a destra del dispositivo e scegli «Disconnetti».
2. Riconnetti il dispositivo e scegli «Seleziona questo dispositivo» dal menu dell'ingranaggio a destra.
3. Riapri lo strumento.

Se il terminale esegue i comandi normalmente ma uno strumento non si apre, segui i [controlli per gli errori di un singolo strumento](#faq-tool-errors).

Alcuni strumenti devono leggere informazioni del dispositivo o accedere a funzioni di sistema. Una connessione attiva non garantisce l'autorizzazione a eseguire ogni operazione.

Se viene segnalata una limitazione delle autorizzazioni ADB, cerca i passaggi per l'errore nelle [autorizzazioni di debug dei dispositivi](device-debugging-restrictions.md#adb-permissions). Il sistema continuerà a limitare alcune operazioni.

<a id="faq-tool-errors"></a>

### Cosa fare se uno strumento segnala un errore?

1. Nella pagina «Dispositivi» di adb toolbox, trova il dispositivo da usare e verifica che mostri «Connesso».
2. Tocca l'ingranaggio a destra e scegli «Seleziona questo dispositivo».
3. Riapri lo strumento, ripeti l'operazione e annota o acquisisci uno screenshot del messaggio di errore completo.
4. Se l'errore persiste, annota il modello del telefono, la versione di Android e quella dell'app, indicando quali pulsanti hai toccato prima dell'errore. Allega il messaggio completo alla segnalazione.
5. Prima di inviare screenshot, oscura i dati privati, come i codici di associazione.
6. Invia la segnalazione da «Idee per funzionalità · Feedback» nell'app oppure scrivi a `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### Cosa fare se l'app continua ad aprire la pagina «Informazioni app» di Android?

Verifica la presenza di aggiornamenti sul canale da cui hai scaricato l'app, poi riaprila. Se l'hai installata da Google Play, controlla la [pagina di adb toolbox su Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Si apre un'altra pagina quando accedi ai file o salvi screenshot

1. In «Impostazioni → App» sul telefono, trova adb toolbox e controlla le autorizzazioni di accesso ai file.
2. Su Android 11 o successivo, cerca «Accesso a tutti i file» nelle impostazioni e abilitalo per adb toolbox. Sulle versioni precedenti di Android, concedi l'autorizzazione di archiviazione.
3. Torna in adb toolbox e riapri il file o salva lo screenshot.

Se a ogni avvio si apre «Informazioni app» senza indicare quale autorizzazione concedere, segnala tramite il feedback dell'app le operazioni eseguite prima del problema.

<a id="faq-libfs-error"></a>

### Cosa fare se `lib/arm/libfs.so` non è accessibile o non viene trovato?

Leggi prima il messaggio completo dopo `lib/arm/libfs.so`. Un componente dell'app che non si carica e un file non trovato in un comando richiedono interventi diversi.

1. Verifica la presenza di aggiornamenti sul canale da cui hai scaricato l'app. Se l'hai installata da Google Play, apri la [pagina di adb toolbox su Google Play](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Dopo l'aggiornamento, riapri l'app e riprova.
2. Se hai inserito tu il comando, controlla se contiene il percorso di un file di una vecchia versione dell'app e se il file si trova ancora lì.
3. Se compare lo stesso errore, invia tramite il feedback dell'app il messaggio completo, la versione dell'app e le operazioni eseguite prima del problema.

<a id="faq-storage-permission"></a>

### Perché serve l'accesso ai file del telefono?

Per visualizzare i file del telefono, salvare sul telefono i file di un altro dispositivo o salvare screenshot, devi consentire ad adb toolbox di accedere alla memoria del telefono.

Su Android 11 o successivo, il sistema richiede «Accesso a tutti i file». Sulle versioni precedenti richiede l'autorizzazione di archiviazione.

Questa autorizzazione riguarda solo la memoria locale. Quando connetti un altro telefono, i file accessibili dipendono dalle autorizzazioni di sistema di quel telefono. Le cartelle private delle altre app rimangono protette. [Autorizzazioni Android per la memoria condivisa](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### Perché questa app è sul mio telefono?

1. Apri «Impostazioni → App» sul telefono, trova adb toolbox e apri «Informazioni app».
2. Controlla l'origine dell'installazione o «Dettagli app». Se è disponibile un collegamento allo store, aprilo e verifica il nome dell'app e lo sviluppatore.

L'app potrebbe essere stata installata durante il trasferimento dei dati da un altro telefono o il ripristino di un backup. Il solo nome dell'app non permette di sapere chi l'ha installata. Se non ti serve più, puoi disinstallarla dalle impostazioni di sistema.

<a id="faq-group-commands-and-permissions"></a>

## Comandi e autorizzazioni

<a id="faq-command-not-working"></a>

### ADB è connesso, ma i comandi non funzionano: cosa fare?

#### Controlla prima la connessione

1. Apri la pagina «Dispositivi» di adb toolbox e verifica che il dispositivo da usare mostri «Connesso».
2. Tocca l'ingranaggio a destra del dispositivo e scegli «Seleziona questo dispositivo».
3. Apri «Terminale» e, in «Elenco dispositivi», tocca la scheda del terminale con il nome del dispositivo. Se il suo terminale è già aperto, usa la scheda esistente. Se non trovi l'elenco, tocca l'icona della casa per tornarci. Inserisci `pwd` e invia.

**Compare il percorso della cartella:** la connessione funziona. Controlla quindi l'ortografia del comando, il percorso del file e le autorizzazioni.

#### Se non compare alcun risultato

1. Torna in «Dispositivi», tocca l'ingranaggio a destra del dispositivo e scegli «Disconnetti».
2. Riapri il menu dell'ingranaggio, tocca «Seleziona questo dispositivo» e attendi «Dispositivo selezionato».
3. Torna al terminale di quel dispositivo e inserisci di nuovo `pwd`.

Se il comando segnala autorizzazioni ADB limitate, consulta le [autorizzazioni di debug dei dispositivi](device-debugging-restrictions.md#adb-permissions). Se segnala un file inesistente, verifica prima che il file sia sul dispositivo attualmente connesso, poi controlla il percorso.

<a id="faq-command-errors"></a>

### Cosa fare se un comando fallisce o restituisce un risultato errato?

1. Controlla prima quale dispositivo è selezionato nella pagina «Dispositivi». Il tuo telefono e un altro dispositivo possono avere percorsi, versioni di sistema e autorizzazioni diversi.
2. Se compare «File non trovato», verifica che il file sia sul dispositivo connesso e che il nome e il percorso completo siano corretti.
3. Se mancano le autorizzazioni, controlla se il comando tenta di leggere file privati di altre app o di modificare impostazioni protette dal sistema.

Usa il percorso completo del file su quel dispositivo, per esempio `"/sdcard/Download/My File.txt"`. Sostituisci l'esempio con il percorso reale. Se il nome contiene spazi, racchiudi tutto il percorso tra virgolette.

Alcuni comandi funzionano solo su determinate versioni di Android o modelli. Prima di eseguire comandi che eliminano file o modificano impostazioni di sistema, assicurati di sapere cosa fanno.

<a id="faq-permission-denied"></a>

### Cosa fare se un comando restituisce `Permission denied`?

`Permission denied` indica che Android, sul dispositivo connesso, ha bloccato il comando. Controlla cosa tenta di fare e segui i passaggi per il caso corrispondente.

#### Lettura di file privati di altre app

1. Questi file sono protetti dal sistema. Apri l'app originale sul dispositivo che contiene i file e cerca «Esporta» o «Condividi».
2. Se disponibili, salva i file che ti servono in una normale cartella, come «Download», poi torna in adb toolbox.

**Esecuzione di script:** Android impedisce l'esecuzione diretta di file dalla memoria condivisa `/sdcard`. Segui i [passaggi per eseguire uno script nella cartella temporanea ADB](#faq-sdcard-execute-permission).

**Modifica di impostazioni di sistema:** alcune operazioni sono consentite solo al sistema o ad app con autorizzazioni specifiche.

Se l'errore dipende da impostazioni ADB aggiuntive del telefono, controlla le [impostazioni di debug aggiuntive per il modello](device-debugging-restrictions.md#adb-permissions). Anche dopo averle modificate, l'accesso ai file privati di altre app e alle funzioni di sistema protette rimane limitato.

<a id="faq-stdin-error"></a>

### Cosa fare se `sh: <stdin>` segnala un file non accessibile o non trovato?

1. Controlla l'ortografia del comando e il nome del file.
2. Verifica che il file sia sul dispositivo attualmente connesso.
3. Se il solo nome del file non basta, usa il percorso completo, per esempio `/sdcard/Download/nome_file`. Sostituiscilo con il percorso reale del file.
4. Se il file esiste ma non è accessibile, controlla se il comando è autorizzato a leggerlo.

`<stdin>` è l'input standard della shell; qui indica ciò che inserisci nel terminale. Leggi il resto dell'errore per capire se il file non è stato trovato o se manca l'autorizzazione di lettura.

<a id="faq-sdcard-execute-permission"></a>

### Perché non riesco a dare il permesso di esecuzione agli script in `/sdcard`?

`/sdcard` è la memoria condivisa del telefono. Android impedisce di eseguire direttamente script o programmi da qui, e `chmod +x` non rimuove questa limitazione.

#### Eseguire uno script shell di cui ti fidi

1. In adb toolbox apri il terminale del dispositivo che contiene lo script. L'esempio seguente usa `example.sh` nella cartella «Download» di quel dispositivo.
2. Inserisci `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` per copiare lo script nella cartella temporanea ADB. Usa il percorso reale dello script. Se nella cartella temporanea esiste già un file con quel nome, scegli un altro nome di destinazione e ripeti la copia.
3. Dopo la copia, inserisci `sh "/data/local/tmp/example.sh"`. Se prima hai cambiato il nome di destinazione, cambialo anche qui.

Se la copia restituisce un errore di autorizzazione, verifica che lo script sia leggibile e che il dispositivo consenta ad ADB di scrivere nella cartella temporanea. Se l'errore compare solo dopo l'avvio dello script, controlla quale comando è stato bloccato dal sistema.

<a id="faq-slow-commands"></a>

### Cosa fare se un comando è troppo lento?

1. Apri «Terminale» e, in una finestra senza altri comandi in esecuzione, inserisci `pwd` per vedere il percorso della cartella corrente.
2. Se anche `pwd` è lento, disconnetti il dispositivo e riconnettilo. Per un altro telefono o televisore, controlla anche che il Wi-Fi di entrambi i dispositivi sia stabile.
3. Se è lento solo un comando, verifica se sta esaminando molti file o producendo molto output.

I comandi come i log in tempo reale rimangono in esecuzione e di solito vanno fermati manualmente.

<a id="faq-group-data-recovery"></a>

## Recupero dei dati

<a id="faq-deleted-files"></a>

### Posso recuperare file eliminati?

adb toolbox non può recuperare file già eliminati. «Estrai» copia solo i file ancora leggibili sul dispositivo.

Dopo un'eliminazione accidentale, controlla prima il cestino e i backup precedenti. Se non sai dove siano i backup, chiedi al produttore del telefono.

#### Foto e video

1. Apri «Eliminati di recente» o il cestino della galleria del telefono. In Google Foto, vai in «Raccolte → Cestino».
2. Seleziona le foto o i video da recuperare e tocca «Ripristina». [Guida al ripristino di Google Foto](https://support.google.com/photos/answer/9343482)

#### Documenti e file scaricati

1. Apri l'app con cui hai eliminato il file e cerca il cestino. In Files by Google, apri il menu in alto a sinistra e scegli «Cestino».
2. Seleziona il file e tocca «Ripristina». I file eliminati dal terminale di solito non finiscono nei cestini di queste app. [Guida al ripristino di Files by Google](https://support.google.com/files/answer/10607740)

Se non trovi il file nel cestino, cerca una copia nei backup cloud, sul computer o sulla scheda di memoria.

Il ripristino delle impostazioni di fabbrica cancella i dati locali esistenti e non serve a recuperare file eliminati per errore.

<a id="faq-sms-and-chat-recovery"></a>

### Posso recuperare SMS o cronologie delle chat?

adb toolbox non può recuperare SMS o chat eliminati. Questi dati sono salvati dal sistema o dall'app di messaggistica: per recuperarli, controlla i loro backup precedenti.

#### SMS

1. Chiedi prima al produttore del telefono dove si trovano i backup degli SMS per quel modello e come ripristinarli.
2. Se hai usato il backup di Google, cerca «Backup» nelle impostazioni di sistema e verifica se include SMS e MMS.
3. Prima di procedere, controlla cosa contiene il backup e come ripristinarlo. [Backup e ripristino Android](https://support.google.com/android/answer/2819582)

Se per ripristinare gli SMS serve reimpostare il telefono, l'operazione cancellerà i dati locali. Non reimpostarlo solo per tentare un recupero.

#### Cronologia delle chat

1. Nell'app di messaggistica originale, cerca «Backup», «Trasferisci» o la guida ufficiale al ripristino.
2. Controlla l'account usato per il backup e la data del backup.
3. Verifica se il ripristino sovrascrive la cronologia esistente e salva prima i messaggi importanti più recenti.

<a id="faq-group-features-and-learning"></a>

## Usare e conoscere le funzioni

<a id="faq-capabilities"></a>

### Cosa posso fare con adb toolbox?

Dopo aver connesso e selezionato un telefono, un tablet o un televisore, puoi eseguire comandi, leggere log, gestire app e trasferire file. Tra gli altri strumenti più usati ci sono screenshot, telecomando TV, inserimento di testo e visualizzazione dello stato di CPU, memoria e batteria.

Le funzioni disponibili dipendono anche dalla versione di Android, dal modello e dalle autorizzazioni concesse dal sistema.

<a id="faq-photos-and-videos"></a>

### Posso vedere foto e video su un altro dispositivo?

I video si possono riprodurre direttamente nel browser, senza scaricarli prima.

1. Nella pagina «Dispositivi», connetti e seleziona il dispositivo che contiene le foto o i video.
2. Apri «File del dispositivo» e vai nella cartella delle foto o dei video. Nell'elenco compaiono le miniature.
3. Tocca il nome del file per aprire l'anteprima. Per un video, premi il pulsante di riproduzione nel browser.

Se il video non parte, verifica prima che il browser ne supporti il formato. Per salvare foto o video sul telefono, usa «Estrai dal dispositivo» seguendo i passaggi sotto.

#### Salvare foto o video sul telefono

1. Apri «Impostazioni → File locali → Cartella predefinita per l'estrazione». Entra nella cartella di destinazione e tocca «Imposta come directory predefinita per l'estrazione».
2. Torna in «File del dispositivo», trova il file da salvare, tocca i tre puntini a destra e scegli «Estrai dal dispositivo».
3. Quando compare «Salvato con successo», apri la cartella appena scelta con il gestore file del telefono.

<a id="faq-scheduled-screenshots"></a>

### Posso fare screenshot con un ritardo o a intervalli?

Sì. Seleziona il dispositivo e apri «Screenshot». Per un solo screenshot scegli «Screenshot ritardato»; per acquisizioni a intervalli scegli «Screenshot a ciclo». Le immagini vengono salvate nella cartella configurata per gli screenshot.

#### Screenshot ritardato

1. Nelle «Impostazioni» di adb toolbox scegli la «Cartella screenshot».
2. Seleziona il dispositivo, apri «Screenshot» e scegli «Screenshot ritardato» dal menu delle azioni. Se il sistema chiede l'accesso ai file, tocca «Consenti».
3. Inserisci un ritardo da 1 a 60 secondi e tocca il segno di spunta in alto a destra per avviare il conto alla rovescia. Al termine, cerca lo screenshot nella cartella appena scelta.
4. Se stai connettendo il tuo telefono, puoi passare all'app da acquisire, ma non chiudere lo strumento Screenshot.

#### Screenshot a ciclo

1. Nel menu delle azioni di «Screenshot», tocca «Screenshot a ciclo», inserisci un intervallo da 1 a 60 secondi e tocca il segno di spunta in alto a destra. Ogni immagine viene salvata nella «Cartella screenshot».
2. Mantieni il dispositivo connesso. Per terminare, tocca l'icona di arresto in basso a destra nello strumento Screenshot.

Se lo strumento ti chiede prima di scegliere una cartella, selezionala e tocca di nuovo «Screenshot ritardato» o «Screenshot a ciclo». Mantieni il dispositivo connesso e non cambiare il dispositivo selezionato mentre il timer è attivo. Il timer continua anche se passi a un'altra pagina. Per fermarlo, tocca l'icona di arresto o chiudi lo strumento Screenshot.

<a id="faq-shell-profiles"></a>

### Come uso la cronologia dei comandi e le configurazioni shell?

#### Eseguire di nuovo un comando precedente

1. Nella barra degli strumenti di «Terminale», tocca l'icona della cronologia a forma di orologio per vedere i comandi eseguiti in precedenza.
2. Tocca un comando della cronologia per copiarlo nel campo di input. Non viene eseguito subito.
3. Prima di eseguirlo, controlla il dispositivo selezionato, i percorsi e i parametri del comando.

#### Usare una configurazione salvata

1. Salva le variabili, gli alias dei comandi o `PATH` in «Impostazioni → Variabili d'ambiente» di adb toolbox. `PATH` indica in quali cartelle cercare i comandi.
2. Torna al terminale, espandi la barra degli strumenti e tocca l'icona di configurazione a forma di terminale per aprire «Applica variabili d'ambiente».
3. Scegli la configurazione locale o remota da usare. Quando compare «Variabili d'ambiente applicate», inserisci il comando.

Dopo aver cambiato dispositivo, verifica prima che i percorsi del comando esistano anche su quel dispositivo.

<a id="faq-apk-backup-and-installation"></a>

### Dove posso salvare o installare un APK?

Per salvare il pacchetto di un'app installata, tocca «Estrai questa app» nella pagina dei dettagli dell'app. Se ottieni un APK installabile da solo, puoi aprirlo con il gestore file del sistema.

Quando tocchi un APK nello strumento File di adb toolbox, compare prima un avviso, poi il menu delle operazioni sul file. [Autorizzazioni di installazione di Google Play](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Salvare il pacchetto di installazione

1. Nella pagina «Dispositivi», seleziona il dispositivo su cui è installata l'app. Apri «App» e vai nei dettagli dell'app.
2. Tocca «Estrai questa app». Se il telefono chiede l'accesso ai file, concedilo. Se non hai ancora impostato una cartella di salvataggio, scegline una quando richiesto.
3. Quando compare «Salvato con successo», apri il percorso indicato nel messaggio con il gestore file del telefono.

Il pacchetto contiene solo i file necessari a installare l'app, non le chat, gli account o le impostazioni. Salva questi dati separatamente dall'app originale o tramite il backup di Android. [Backup e ripristino Android](https://support.google.com/android/answer/2819582)

Alcune app sono composte da più APK. Salvarne uno solo potrebbe non bastare per reinstallarle. In questo caso, installa l'app dallo store originale oppure chiedi allo sviluppatore un pacchetto completo adatto al dispositivo. [Pacchetti di app Android](https://developer.android.com/guide/app-bundle/)

#### Installare un APK utilizzabile da solo

1. Verifica prima che il pacchetto provenga da una fonte affidabile, poi apri l'APK con il gestore file del sistema sul dispositivo in cui vuoi installare l'app.
2. Completa l'installazione con il programma di installazione del sistema. Se l'app è disponibile su Google Play, puoi anche installarla direttamente dallo store.

<a id="faq-battery-simulation"></a>

### A cosa serve la simulazione della batteria?

La simulazione modifica temporaneamente il livello della batteria o lo stato di ricarica mostrato dal sistema. Per esempio, puoi abbassare il livello per verificare se compare l'avviso di batteria scarica. La simulazione non cambia la carica reale e non avvia né interrompe la ricarica.

1. Seleziona prima il dispositivo da usare, apri «Batteria» e tocca «Avvia simulazione batteria».
2. Imposta il livello della batteria sul valore da verificare oppure cambia lo stato di ricarica, poi controlla gli avvisi sul telefono.
3. Per terminare, tocca «Ripristina stato reale della batteria». La pagina Batteria tornerà a mostrare il livello e lo stato di ricarica reali.

<a id="faq-learn-adb"></a>

### Dove posso imparare a usare ADB?

Puoi iniziare dalla [guida ufficiale Android ad ADB](https://developer.android.com/tools/adb).

La guida spiega come connettersi via Wi-Fi, visualizzare l'elenco dei dispositivi, scegliere un dispositivo ed eseguire comandi shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privacy e sicurezza

<a id="faq-suspicious-device"></a>

### Cosa fare se sospetto che il telefono sia stato compromesso, contenga malware o sia sorvegliato?

1. Contatta prima il produttore del telefono, indica il modello e le anomalie riscontrate e chiedi assistenza per i controlli.
2. Se sul telefono è presente Google Play, tocca l'immagine del profilo nello store, apri «Play Protect → Impostazioni» e attiva la scansione delle app. [Controlli di sicurezza Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Controlla gli aggiornamenti di sicurezza nelle impostazioni di sistema.
4. Se noti un accesso che non riconosci, usa un altro dispositivo affidabile per controllare gli eventi di sicurezza dell'account interessato e i dispositivi connessi. Per un account Google, trovi queste informazioni nelle impostazioni di sicurezza dell'account.

Se non riesci ad accedere, usa la procedura ufficiale di recupero del fornitore dell'account. [Guida alla sicurezza dell'account Google](https://support.google.com/accounts/answer/6294825)

Se il ripristino delle impostazioni di fabbrica è davvero necessario, salva prima i dati importanti e verifica che i backup si aprano e che tu riesca ad accedere all'account originale.

Il ripristino cancella i dati locali del telefono. [Prepararsi al ripristino delle impostazioni di fabbrica](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### Ho dimenticato il codice di blocco: posso sbloccare il telefono con adb toolbox?

adb toolbox non può recuperare né aggirare il PIN, la sequenza o la password del blocco schermo. La verifica è gestita da Android e anche «Sblocca schermo» nell'app richiede questa verifica.

Contatta prima il produttore del telefono e consulta la soluzione ufficiale per il tuo modello. [Guida Android allo sblocco](https://support.google.com/android/answer/7663172)

Se il produttore consiglia un ripristino, esegui prima i controlli sotto. Il ripristino cancella i dati locali e in seguito potrebbe richiedere la verifica dell'account originale.

#### Controlli prima del ripristino

1. Controlla se esistono backup precedenti. Per ripristinare alcuni backup serve anche il vecchio codice di blocco schermo.
2. Da un altro dispositivo, verifica di riuscire ad accedere all'account originale del telefono.
3. Se hai cambiato di recente la password dell'account Google, Google consiglia di attendere 24 ore prima di reimpostare il telefono.
4. Dopo aver verificato i backup e l'account, decidi se seguire la procedura di ripristino del produttore. [Prepararsi al ripristino delle impostazioni di fabbrica](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### Quali dati raccoglie adb toolbox?

L'app registra informazioni d'uso, come le visite alle pagine, e raccoglie segnalazioni di arresti anomali o mancata risposta per aiutarci a risolvere i problemi.

I servizi coinvolti possono anche elaborare dati come indirizzo IP, modello del dispositivo e versioni del sistema e dell'app, oppure ricavare una posizione approssimativa dall'IP.

Quando invii volontariamente un feedback, vengono inviati anche il testo che inserisci e i file che alleghi.

Per sapere quali dati trattano i servizi pubblicitari e gli altri servizi di terze parti, a quali scopi e come contattarci, consulta l'[informativa sulla privacy](https://nextaix.com/droidkit/privacy).

<a id="faq-tracking-components"></a>

### Perché gli strumenti di analisi segnalano dei «tracker»?

Gli strumenti di analisi possono classificare come «tracker» i componenti per la pubblicità, le statistiche d'uso e la diagnostica degli errori.

**Componenti pubblicitari:** caricano e mostrano gli annunci.

**Statistiche d'uso:** aiutano a capire come vengono usate le pagine e le funzioni.

**Diagnostica degli errori:** serve a individuare le cause di arresti anomali, blocchi e mancate risposte.

Per sapere quali dati vengono trattati, consulta l'[informativa sulla privacy di adb toolbox](https://nextaix.com/droidkit/privacy) e le [informazioni Firebase su arresti anomali e ANR](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### adb toolbox è un malware?

adb toolbox è uno strumento di debug per gestire dispositivi Android che hanno autorizzato la connessione. Se hai dubbi sulla versione installata sul telefono, controlla prima da dove proviene.

1. Apri «Impostazioni → App», trova adb toolbox e apri «Informazioni app». Controlla l'origine dell'installazione o «Dettagli app».
2. Confronta lo sviluppatore e le informazioni dell'app con la pagina ufficiale dello store. [Pagina ufficiale di adb toolbox sullo store](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox)

<a id="faq-phone-monitoring"></a>

### adb toolbox può sorvegliare il telefono di un'altra persona?

adb toolbox non offre funzioni di sorveglianza nascosta. Prima di connettere il telefono di un'altra persona, devi ottenere il consenso del proprietario, poi attivare il debug e autorizzare la connessione sul telefono da connettere.

<a id="faq-unauthorized-access"></a>

### adb toolbox può accedere abusivamente ai dispositivi altrui?

adb toolbox non può aggirare il blocco schermo o la verifica dell'account di un'altra persona. Prima di connettere un telefono, occorre autorizzare il debug sul telefono stesso. Se hai dimenticato la password del tuo telefono, chiedi al produttore come procedere.
